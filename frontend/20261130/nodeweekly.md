# Node Weekly Issue 649 まとめ (November 26, 2026)

> 出典: [Node Weekly Issue #649: node:sqlite marked stable](https://nodeweekly.com/issues/649)
>
> 取得方法: nodeweekly.com への直接アクセスは 403/DNS 拒否のため、WebSearch でアーカイブ番号（最大 = #649）と各項目の概要を特定し、リンク先は GitHub 上の一次情報（Node.js 公式ドキュメント・Changelog、各リポジトリの README / CHANGELOG）で詳細を確認した。
> 検索結果のスニペットから取得できた主要項目のみを扱っている。号の全項目（短信・リリース一覧など）は網羅できていない可能性がある。スポンサー記事は除外。

## 目次

1. [node:sqlite が Stable に（Node 27.0.0-alpha.0.2.0）](#1-nodesqlite-が-stable-にnode-2700-alpha020)
2. [Node 27 alpha.0.2.0 のその他の注目変更](#2-node-27-alpha020-のその他の注目変更)
3. [vendoring で npm audit をすり抜ける問題と Prototype Pollution Report](#3-vendoring-で-npm-audit-をすり抜ける問題と-prototype-pollution-report)
4. [Jimp 2：Pure JavaScript の画像処理（2.0 / 2.1 / 2.2）](#4-jimp-2pure-javascript-の画像処理20--21--22)
5. [AWS Lambda が Node.js 26 を正式サポート](#5-aws-lambda-が-nodejs-26-を正式サポート)

---

## 1. node:sqlite が Stable に（Node 27.0.0-alpha.0.2.0）

リンク: [Node.js v27.0.0-alpha.0.2.0 リリース](https://github.com/nodejs/node/releases/tag/v27.0.0-alpha.0.2.0) / [sqlite ドキュメント](https://github.com/nodejs/node/blob/main/doc/api/sqlite.md) / PR [#67654](https://github.com/nodejs/node/pull/67654)

### ① 目的・問題意識

- Node で SQLite を使うには、これまで `better-sqlite3` や `sqlite3` などの**ネイティブアドオン**が必要だった。ネイティブアドオンには、プラットフォームごとのビルド、`node-gyp`、Node のメジャー更新のたびの ABI 再ビルドといった面倒がつきまとう。
- `node:sqlite` は Node 本体に SQLite を同梱して、**追加インストールもネイティブビルドもなし**で組み込み DB を使えるようにするモジュール。
- 経緯（ドキュメントの YAML 変更履歴より）:
  - v22.5.0: 実験的機能として追加（`--experimental-sqlite` が必要）
  - v23.4.0 / v22.13.0: フラグ不要になったが、まだ Experimental
  - v25.7.0 / v24.15.0: Release Candidate（Stability 1.2）
  - **v27.0.0-alpha.0.2.0（2026-11-26）: `Stability: 2 - Stable`**（PR #67654）
  - main（次リリース予定）: `--no-experimental-sqlite` フラグでは無効化できなくなる（PR #67698）
- 最初の実験的リリースから 2 年以上かけて Stable に到達した。

### ② 具体的なコード・技術詳細

#### 基本的な使い方（同期 API）

```mjs
import { Database } from 'node:sqlite';
const database = new Database(':memory:');

// Execute SQL statements from strings.
database.exec(`
  CREATE TABLE data(
    key INTEGER PRIMARY KEY,
    value TEXT
  ) STRICT
`);
// Create a prepared statement to insert data into the database.
const insert = database.prepare('INSERT INTO data (key, value) VALUES (?, ?)');
// Execute the prepared statement with bound values.
insert.run(1, 'hello');
insert.run(2, 'world');
// Finalize the prepared statement once it is no longer needed.
insert.close();
// Create a prepared statement to read data from the database.
const query = database.prepare('SELECT * FROM data ORDER BY key');
// Execute the prepared statement and log the result set.
console.log(query.all());
// Prints: [ { key: 1, value: 'hello' }, { key: 2, value: 'world' } ]
query.close();
```

- クラス名は `Database`。旧名の `DatabaseSync` は後方互換のための **非推奨エイリアス**として残っている（[DEP0210](https://github.com/nodejs/node/blob/main/doc/api/deprecations.md)）。
- API はすべて**同期実行**。
- `node:` スキームでのみ読み込める。SQLite なしでビルドされた Node では `ERR_NO_SQLITE` を投げる（今回の alpha で追加、PR #67727）。

#### コンストラクタのオプション（`new Database(path[, options])`）

| オプション | 既定値 | 内容 |
|---|---|---|
| `open` | `true` | `false` のときは `open()` で明示的に開く |
| `readOnly` | `false` | 読み取り専用で開く（DB が存在しなければ失敗） |
| `enableForeignKeyConstraints` | `true` | 外部キー制約を有効化 |
| `enableDoubleQuotedStringLiterals` | `false` | ダブルクォートの文字列リテラルを許可（レガシー互換用） |
| `allowExtension` | `false` | `loadExtension()` を許可 |
| `timeout` | `0` | busy timeout（ms）。ロック解放を待つ最大時間 |
| `readBigInts` | `false` | INTEGER を `BigInt` で読む |
| `returnArrays` | `false` | 行をオブジェクトではなく配列で返す |
| `allowBareNamedParameters` | `true` | `:foo` ではなく `foo` で名前付きパラメータをバインド可能 |
| `allowUnknownNamedParameters` | `false` | 未知の名前付きパラメータを無視する |
| `defensive` | `true`（v25.5.0 以降） | 通常の SQL で DB ファイルを意図的に壊せる機能を無効化 |
| `limits` | SQLite 既定 | `length`, `sqlLength`, `column`, `exprDepth`, `compoundSelect`, `vdbeOp`, `functionArg`, `attach`, `likePatternLength`, `variableNumber`, `triggerDepth` などの実行時上限。悪意ある入力によるリソース枯渇を防ぐ |

`path` には `string` / `Buffer` / `URL` を渡せる。Permission Model が有効な場合、`URL` オブジェクトと `file:` で始まる URI ファイル名は例外になる。

#### JS ⇔ SQLite の型変換

| ストレージクラス | JS → SQLite | SQLite → JS |
|---|---|---|
| `NULL` | `null` / `undefined` | `null` |
| `INTEGER` | `bigint` / `boolean` | `number` または `bigint`（設定で切替） |
| `REAL` | `number` | `number` |
| `TEXT` | `string` | `string` |
| `BLOB` | TypedArray / DataView / ArrayBuffer / SharedArrayBuffer | `Uint8Array` |

要注意点: **`number` は小数部がなくても常に `REAL` として書き込まれる**（JS の number はすべて double のため）。`INTEGER` として書くには `bigint` を使う。

```js
const database = new Database(':memory:');

console.log(database.prepare('SELECT typeof(?) AS type').get(3));
// Prints: [Object: null prototype] { type: 'real' }
console.log(database.prepare('SELECT typeof(?) AS type').get(3n));
// Prints: [Object: null prototype] { type: 'integer' }
```

カラムの型アフィニティが効かない場合（`TEXT` 列、型なし列、式など）は結果が変わる:

```js
const database = new Database(':memory:');
database.exec('CREATE TABLE users(id TEXT, name TEXT)');
database.exec("INSERT INTO users VALUES ('3', 'Alice')");

const query = database.prepare('SELECT name FROM users WHERE id = ?');

// The number 3 is REAL, so it compares as '3.0' and does not match.
console.log(query.get(3));
// Prints: undefined
console.log(query.get(3n));
// Prints: [Object: null prototype] { name: 'Alice' }
```

- この仕様のおかげで、`3.0`（REAL）と `3`（INTEGER）を区別して書き込める。
- 安全な整数範囲を超える INTEGER を `readBigInts` なしで読むと `ERR_OUT_OF_RANGE`。符号付き 64bit に収まらない `bigint` を書くと `ERR_INVALID_ARG_VALUE`。
- 今回の alpha で、空の `ArrayBuffer` は空の BLOB としてバインドされるよう修正された（PR #67657）。

#### 新 API: `statement.columnCount`（alpha.0.2.0 で追加, PR #67658）

```js
const db = new Database(':memory:');
db.exec('CREATE TABLE t(a, b, c)');
console.log(db.prepare('SELECT a, b FROM t').columnCount);   // 2
console.log(db.prepare('INSERT INTO t VALUES (1, 2, 3)').columnCount); // 0
console.log(db.prepare('INSERT INTO t VALUES (1, 2, 3) RETURNING a').columnCount); // 1
```

- 結果セットの列数を返すゲッターで、`sqlite3_column_count()` のラッパー。
- `RETURNING` のない `INSERT` / `UPDATE` / `DELETE` では `0` になる。`statement.columns()` で列メタデータを作らずに「行を返す文かどうか」を判定できる。

#### SQLTagStore（タグ付きテンプレートとプリペアドステートメントの LRU キャッシュ）

```mjs
import { Database } from 'node:sqlite';

const db = new Database(':memory:');
const sql = db.createTagStore();

db.exec('CREATE TABLE users (id INT, name TEXT)');

// Using the 'run' method to insert data.
// The tagged literal is used to identify the prepared statement.
sql.run`INSERT INTO users VALUES (1, 'Alice')`;
sql.run`INSERT INTO users VALUES (2, 'Bob')`;

// Using the 'get' method to retrieve a single row.
const name = 'Alice';
const user = sql.get`SELECT * FROM users WHERE name = ${name}`;
console.log(user); // { id: 1, name: 'Alice' }

// Using the 'all' method to retrieve all rows.
const allUsers = sql.all`SELECT * FROM users ORDER BY id`;
console.log(allUsers);
// [
//   { id: 1, name: 'Alice' },
//   { id: 2, name: 'Bob' }
// ]
```

- `${value}` は文字列連結ではなく**パラメータのバインド**になるので、SQL インジェクションを防げる。

```js
// 安全: パラメータとしてバインドされる
sqlTagStore.run`INSERT INTO t1 (id) VALUES (${id})`;
// 危険: 通常のテンプレート文字列は文字列展開される → SQL インジェクションの恐れ
db.exec(`INSERT INTO t1 (id) VALUES (${id})`);
```

- キャッシュのキーは「プレースホルダ位置を含むクエリ文字列」で、大文字小文字も区別する。既定の最大 1000 件を LRU で保持する。
- 同じ SQL を毎回 `prepare` し直すパース・コンパイルのコストをなくせる。

#### ユーザー定義関数・集約関数

```js
const { Database } = require('node:sqlite');

const db = new Database(':memory:');
db.exec(`
  CREATE TABLE t3(x, y);
  INSERT INTO t3 VALUES ('a', 4),
                        ('b', 5),
                        ('c', 3),
                        ('d', 8),
                        ('e', 1);
`);

db.aggregate('sumint', {
  start: 0,
  step: (acc, value) => acc + value,
});

using query = db.prepare('SELECT sumint(y) as total FROM t3');
query.get(); // { total: 21 }
```

- `database.function(name[, options], fn)`: スカラー関数を登録する（`sqlite3_create_function_v2()` のラッパー）。`deterministic` / `directOnly` / `useBigIntArguments` / `varargs` を指定できる。
- `database.aggregate(name, { start, step, result, inverse })`: 集約関数を登録する。`inverse` を渡すと**ウィンドウ関数**としても動く。
- `using`（明示的リソース管理）に対応しており、スコープを抜けると Statement / Database が自動で close される（`[Symbol.dispose]`）。

#### Session / Changeset（差分レプリケーション）

```mjs
import { Database } from 'node:sqlite';

const sourceDb = new Database(':memory:');
const targetDb = new Database(':memory:');

sourceDb.exec('CREATE TABLE data(key INTEGER PRIMARY KEY, value TEXT)');
targetDb.exec('CREATE TABLE data(key INTEGER PRIMARY KEY, value TEXT)');

const session = sourceDb.createSession();

using insert = sourceDb.prepare('INSERT INTO data (key, value) VALUES (?, ?)');
insert.run(1, 'hello');
insert.run(2, 'world');

const changeset = session.changeset();
targetDb.applyChangeset(changeset);
// Now that the changeset has been applied, targetDb contains the same data as sourceDb.
```

- `applyChangeset` の `onConflict` で `SQLITE_CHANGESET_DATA / NOTFOUND / CONFLICT / FOREIGN_KEY / CONSTRAINT` を受け取り、`OMIT / REPLACE / ABORT` を返して衝突時の処理を決める。`filter(tableName)` でテーブル単位の適用可否を決められる。

#### オンラインバックアップ

```mjs
import { backup, Database } from 'node:sqlite';

const sourceDb = new Database('source.db');
const totalPagesTransferred = await backup(sourceDb, 'backup.db', {
  rate: 1, // Copy one page at a time.
  progress: ({ totalPages, remainingPages }) => {
    console.log('Backup in progress', { totalPages, remainingPages });
  },
});

console.log('Backup completed', totalPagesTransferred);
```

- 使用中の DB をページ単位でコピーする。同じ接続からの変更はバックアップに即座に反映され、別接続からの変更があるとバックアップは最初からやり直しになる。

#### その他の API（ドキュメントの見出しから）

`database.setAuthorizer(callback)`（SQL 操作ごとの認可）、`database.serialize()` / `deserialize()`、`database.createModule()`（仮想テーブル, v26.11.0〜）、`database.limits`、`database.isTransaction`、`statement.iterate()`、`statement.expandedSQL` / `sourceSQL`、`statement.stat(counter)`、`setReturnArrays` / `setReadBigInts`。SQL のトレースは `diagnostics_channel` の `'sqlite.db.query'` で監視できる。

#### Stable 化と同時に入った修正（alpha.0.2.0）

- `sqlite: enforce permission model in Database`（#62957）: Permission Model（`--permission`）下で、`--allow-fs-read/write` の許可がない DB ファイルは開けなくなった。
- `guard re-entrant reset of a virtual table cursor`（#67540）、`finalize statements prepared during close`（#67539）、`skip query trace while an exception is pending`（#67538）など、安定性の修正。

### ③ なぜ効果的か

- **依存ゼロ**: ネイティブアドオンのビルド失敗、プリビルドバイナリの取得、Node 更新時の再コンパイルがなくなる。CLI ツール、テスト用 DB、ローカルキャッシュ、SEA（単一実行ファイル）での利用に向く。
- **Stable = 互換性の保証**: Stability 2 になったので、今後は SemVer に従った破壊的変更のルールが適用され、本番コードで安心して依存できる。
- **同期 API**: SQLite はインプロセスで高速なので、多くのクエリは非同期にしないほうがオーバーヘッドが少ない。
- **安全側の既定値**: `defensive: true`、外部キー有効、ダブルクォートの文字列リテラル無効、`limits` による入力制限、Permission Model との統合など、既定のままで安全に使える。
- 注意: 今回はまだ **Node 27 の alpha** での Stable 化。本番では 26.x（LTS）を使い続けるのが推奨されている。

---

## 2. Node 27 alpha.0.2.0 のその他の注目変更

リンク: [CHANGELOG_V27.md](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V27.md#27.0.0-alpha.0.2.0)

### ① 目的・問題意識

Node 27 は alpha チャネルで段階的に変更を入れている。SQLite 以外の Notable Changes は、運用時の診断（ハングしたプロセスの原因究明）、セキュリティ（TLS 再ネゴシエーション）、HTTP/2 互換 API の穴埋めが中心。

### ② 具体的な変更とコード

#### `--process-timeout` が Stable に（#67506）＋ Worker のスタックも出力（#67712）

```console
$ node --process-timeout=5s server.js
(node:25418) Process timed out after 5s (--process-timeout). Exiting with code 124.
Main thread was not executing JavaScript.
Resources keeping the event loop alive:
    TCPServerWrap (listening on [::]:3000, fd 20)
    Timeout x2 (next due in 2931ms)
```

- プロセス開始から `duration`（`500ms` / `30s` / `5m` / `1h`）経っても終わらなければ、**終了コード 124**（`timeout(1)` コマンドと同じ）で終了する。
- 終了前に「メインスレッドが何を実行していたか（JS 実行中ならスタックトレース）」と「イベントループを生かしているリソース」を stderr に出す。
- `'beforeExit'` / `'exit'` イベントは発火しない（JS 自体がハングの原因かもしれないため）。`NODE_V8_COVERAGE` や `--cpu-prof` の出力は書き出される。
- 新しく追加された `--process-timeout-worker-stacks` は、Worker スレッド（Worker が作った Worker も含む）のスタックとリソースも出力する:

```console
$ node --process-timeout=5s --process-timeout-worker-stacks app.js
(node:25418) Process timed out after 5s (--process-timeout). Exiting with code 124.
Main thread was not executing JavaScript.
Resources keeping the event loop alive:
    Worker (thread 2, name 'WorkerThread')
    Worker (thread 1, name 'compute')
Worker thread 1 (name 'compute') was executing JavaScript:
    at spin (/home/user/compute.js:3:3)
    at /home/user/compute.js:6:1
    ...
No resources keeping its event loop alive were found.
Worker thread 2 (name 'WorkerThread') was not executing JavaScript.
Resources keeping its event loop alive:
    Timeout (next due in 28ms)
```

- 2 秒以内に応答しない Worker（`execSync` などで同期ブロック中）は、スタックなしで一覧にだけ載る。
- **効果**: CI でテストやスクリプトが終わらないとき、外部の `timeout` で SIGKILL すると何も情報が残らない。このフラグなら「なぜ終わらなかったか」（開きっぱなしのサーバー、タイマー、無限ループ中の Worker）が一度でわかる。

#### TLS 再ネゴシエーションの docs-deprecate と `allowRenegotiation` オプトイン（#67532）

- `tls.createServer()` / `tls.connect()` に `allowRenegotiation` オプションが追加された。main ではすでに**既定値を `false` に変える**変更が入っている。

```js
import tls from 'node:tls';
// 再ネゴシエーションが必要なレガシー環境だけ明示的に有効化
const socket = tls.connect({ host: 'legacy.example', port: 443, allowRenegotiation: true });
```

- TLS 1.2 の再ネゴシエーションは、DoS（CPU 消費）や過去の脆弱性の温床になってきた。TLS 1.3 には存在しない機能なので、オプトインに変えて攻撃面を減らす。

#### `os.guessFileDescriptorType(fd)`（#58060）

```js
import os from 'node:os';
const type = os.guessFileDescriptorType(0); // stdin
if (type === 'TTY') {
  // 対話的にプロンプトを出せる
} else if (type === 'FILE' || type === 'PIPE') {
  // パイプ/リダイレクトでデータが渡されている → 読み取る（プロンプトは出さない）
}
```

- 戻り値は `'TCP' | 'TTY' | 'UDP' | 'FILE' | 'PIPE' | 'UNKNOWN'`。不正な fd を渡すと `ERR_INVALID_FD`、開いていない fd なら `'UNKNOWN'`。
- CLI で「stdin がパイプか端末か」を判定する処理を、内部 API や `fs.fstatSync` を使ったハックなしで書ける。

#### HTTP/2 互換 API の追加

- `http2` の compat レスポンスに `writeProcessing()`（#67728）と、抜けていた `setHeaders()`（#67597）を追加。informational header メソッド（`writeEarlyHints` など）にコールバックを追加（#67470）。`node:http` と同じコードを HTTP/2 でも動かしやすくなる。

#### その他

- `util.TextDecoder` / `util.TextEncoder` を docs-deprecate（グローバルの `TextDecoder` / `TextEncoder` を使う）（#67461）。
- TTY の状態は変更されていた場合だけ終了時に復元する（#66753）。
- 依存更新: npm 12.2.3、undici 8.13.1、V8 15.6.75.60、simdjson 5.2.0、zstd 1.6.0 など。
- CVE-2026-105481 の pending-read 修正を forward-port（#67073）。
- `node:bench` に GC オプションやシステム情報レポートを追加。SEA が VFS 利用時のソースマップに対応（#67503）。inspector がプローブモードで実行中のプロセスにアタッチできるようになった（#67201）。

### ③ なぜ効果的か

- `--process-timeout` は「ハングの診断」を本体に標準で持たせ、CI の不安定なテストの原因究明時間を大きく減らす。
- TLS の既定値を安全側に倒す変更は、メジャーリリース（27）のタイミングで入れることで、互換性への影響を管理しやすくしている。

---

## 3. vendoring で npm audit をすり抜ける問題と Prototype Pollution Report

リンク: [Prototype Pollution Report](https://ppr.zachleat.dev/) / [GitHub: zachleat/prototype-pollution-report](https://github.com/zachleat/prototype-pollution-report)

### ① 目的・問題意識

- 作ったばかりの Next.js アプリで `npm audit` を実行すると「0 vulnerabilities」と表示される。しかし Next.js は多くの依存パッケージを `dist/compiled` に**事前コンパイルして同梱（vendoring）**している。そのため、それらは `package.json` の依存ツリーに現れず、`npm audit` の対象外になる。
- Zach（Leatherman、11ty の作者）はこれを「Next.js は vendoring で audit の結果を**ラグの下に掃き隠している（sweep audits under the rug）**」と指摘した。
- 同じ問題は Vite（`LICENSE.md` に列挙された同梱パッケージ）にもある。同梱された依存に既知の脆弱性（Prototype Pollution など）があっても、利用者からは見えない。

### ② 具体的な技術詳細

Prototype Pollution Report は、各フレームワークの公式パッケージ群に対する `npm audit` の結果を**時系列で比較**するダッシュボード。

#### 使い方（README より）

```bash
# Node 24+ / npm 11+ が必要
npm install
node collect.js                 # 今日のスナップショットを data/snapshots.json に追加
node collect.js --months 12     # 過去 12 か月の各月 1 日分をバックフィル
node collect.js 2025-06-01      # 日付を直接指定
node collect.js --only 11ty,astro  # 対象フレームワークを限定
node render.js                  # index.html を生成
```

#### 集計方法のポイント

- **エコシステムの定義**: `frameworks.js` で npm org（必要なら `match` パターンで絞り込み）と `include` / `exclude` リストを指定する。非推奨パッケージ、`0.0.0` のプレースホルダ、nightly/edge/canary、プラットフォーム別バイナリは除外する。
- **過去日付の再現性**: `npm install --before <date>` でその日時点の依存解決を再現し、その日までに公開された advisory だけをカウントする（公開日は OSV.dev から取得し `data/advisories.json` にキャッシュ）。
- **peer 依存の衝突**: 公式パッケージ同士の peer 範囲が衝突するので `--legacy-peer-deps` でインストールする。コアパッケージは必要な peer と一緒に単独でも audit する。
- **vendoring の可視化（核心部分）**:
  - Next.js の `dist/compiled` 配下の事前コンパイル済みパッケージは、**通常の依存と同じように audit する**。バージョンは GitHub のリリースタグにある各 `package.json` から読む。
  - Vite の同梱パッケージ（`LICENSE.md` に記載）は、インストールツリー中で Vite が現れるすべての場所で audit する。バージョンはリリースタグの `pnpm-lock.yaml` から読む。

#### `collect.js` の実装抜粋

```js
import { execFile } from "node:child_process";
import { mkdtemp, mkdir, readFile, rm, writeFile } from "node:fs/promises";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { setTimeout as sleep } from "node:timers/promises";
import { parseArgs, promisify } from "node:util";
import frameworks from "./frameworks.js";

const REGISTRY = "https://registry.npmjs.org";
const OSV = "https://api.osv.dev/v1/vulns";
const GITHUB = "https://raw.githubusercontent.com";

// レート制限時は Retry-After か指数バックオフで最大 6 回リトライ
async function request(url) {
	for (let attempt = 1; ; attempt++) {
		let res = await fetch(url);
		if (res.ok) {
			return res;
		}
		if (res.status === 404 || attempt === 6) {
			throw new Error(`${res.status} ${url}`);
		}
		await sleep((Number(res.headers.get("retry-after")) || 2 ** attempt) * 1000);
	}
}

// 並列度を制限した map（依存なしの簡易 p-limit）
async function mapLimit(items, limit, fn) {
	let results = new Array(items.length);
	let index = 0;
	await Promise.all(Array.from({ length: limit }, async () => {
		while (index < items.length) {
			let i = index++;
			results[i] = await fn(items[i]);
		}
	}));
	return results;
}

// 非推奨・プレースホルダ・canary 系・プラットフォームバイナリ・インストール不能なものを除外
function isEligible(packument) {
	let latest = packument.versions?.[packument["dist-tags"]?.latest];
	return Boolean(latest)
		&& !latest.deprecated
		&& !latest.os
		&& !latest.cpu
		&& !latest.version.startsWith("0.0.0")
		&& !/-(edge|nightly|canary)$/.test(packument.name)
		&& isInstallable(latest);
}

// pnpm 以外で publish すると `catalog:` / `workspace:` 指定が残り npm で解決できない
function isInstallable(manifest) {
	return !Object.values({ ...manifest.dependencies, ...manifest.optionalDependencies, ...manifest.peerDependencies })
		.some(spec => /^(catalog|workspace):/.test(spec));
}

// 指定日に存在した latest、なければその日までに公開された最大の安定版
function versionAt(packument, date, fits = () => true) {
	let latest = packument["dist-tags"].latest;
	let cutoff = new Date(date).getTime();
	let publishedBy = v => date === today || new Date(packument.time[v]).getTime() < cutoff;
	if (publishedBy(latest) && fits(latest)) {
		return latest;
	}
	return Object.keys(packument.versions)
		.filter(v => !parseVersion(v).pre && packument.time[v] && publishedBy(v) && fits(v) && isInstallable(packument.versions[v]))
		.sort(compareVersions)
		.pop();
}
```

- `node:util` の `parseArgs`、`node:timers/promises` の `sleep`、グローバル `fetch` だけを使い、外部の CLI ライブラリに依存しない Node 標準機能だけの作りになっている。
- 同梱依存のバージョン特定のために、pnpm ロックファイル（ブロック形式の YAML）を自前の簡易パーサで読んでいる（`parseLockfile`）。

#### レポートで示された数字（検索結果より・未検証）

- Next.js: 公式パッケージ 27 件中 8 件（30%）、同梱パッケージ 139 件中 26 件（19%）が影響を受けている。

### ③ なぜ効果的か

- `npm audit` は **package-lock のツリーしか見ない**ので、vendoring された（コピーされた・事前バンドルされた）コードは構造的に見えない。このレポートは同梱物を「仮想的な依存」として audit に含め、その盲点を数値で可視化する。
- 時系列スナップショットと `--before` による再現で、「どのフレームワークが脆弱な依存を長く放置しているか」を公平に比較できる。
- 利用者側の教訓: 「audit が 0 件」は安全の証明にならない。フレームワークが何を同梱しているか（`dist/compiled`、`LICENSE.md`、`vendor/` の `.min.js` など）を把握し、SCA ツールやこの種のレポートで補う必要がある。

---

## 4. Jimp 2：Pure JavaScript の画像処理（2.0 / 2.1 / 2.2）

リンク: [GitHub: jimp-dev/jimp](https://github.com/jimp-dev/jimp) / [ドキュメント](https://jimp-dev.github.io/jimp/) / [v2 移行ガイド](https://jimp-dev.github.io/jimp/guides/migrate-to-v2/)

### ① 目的・問題意識

- Node の画像処理の定番 `sharp` は libvips の**ネイティブバイナリ**に依存するので、エッジランタイム、ブラウザ、制限のあるサーバーレス環境、ビルド困難なプラットフォームでは使いにくい。
- Jimp は「**ネイティブ依存ゼロ、すべて JavaScript**」で Node とブラウザの両方で動く画像処理ライブラリ。今週 2.0（11/23）、2.1（11/24）、2.2（11/25）、2.2.1（11/27）が立て続けにリリースされ、昔からの癖（ピクセル計算のバグなど）を直し、描画 API を追加した。
- 号内では、より軽量な代替として **ImageScript 4.0**（WASM なしで WebP / AVIF / JPEG XL を読み書きできると紹介）にも触れている（詳細未確認）。

### ② 具体的なコード・技術詳細

#### 基本

```bash
npm install jimp   # Jimp 2.0 は Node.js 22 以上が必要
```

```js
import { Jimp } from "jimp";

const image = await Jimp.read("test.png");

image.resize({ w: 256 });

await image.write("test-small.png");
```

- `resize` などはメモリ上の画像を変更するだけなので、保存には `write` / `getBuffer` を呼ぶ。
- 空の画像は `new Jimp({ width, height, color })`、メモリ上のデータからは `await Jimp.fromBuffer(buffer)` で作る。

#### 新機能: `@jimp/plugin-draw`（2.0, #1530）— アンチエイリアス付きベクター描画

```ts
import { Jimp } from "jimp";

const image = new Jimp({ width: 300, height: 200, color: "white" });

image
  .drawRect({ x: 20, y: 20, w: 120, h: 80, radius: 12, fill: "#a8dadc" })
  .drawEllipse({
    cx: 220,
    cy: 60,
    rx: 40,
    ry: 40,
    stroke: "#1d3557",
    strokeWidth: 4,
  })
  .drawLine({
    x1: 20,
    y1: 150,
    x2: 280,
    y2: 180,
    color: "#e63946",
    width: 6,
    cap: "round",
  })
  .drawPath({ path: "M 150 190 Q 200 110 250 190 Z", fill: "gold" });
```

（視覚的な説明）300×200 の白いキャンバスに、左上の角丸の水色矩形、右上の紺の輪郭円、下部を斜めに横切る太い赤線（丸い端）、下中央の金色の二次ベジェ曲線の山型を描く。

描画モデル（README より）:
- 座標はピクセル単位で小数も使える。ピクセル (x, y) は (x, y)〜(x+1, y+1) の正方形を表す。
- エッジは「各ピクセルをどれだけ覆うか」でアンチエイリアスされる。整数座標の矩形はくっきり描かれる。
- 合成は `composite` と同じ source-over。
- 画像外は自動でクリップされ、例外にならない。
- ストロークは SVG / canvas と同じく輪郭の中央に描かれる。1px の線を整数座標に描くと 2 行にまたがってぼけるので、0.5 足すとくっきりする。
- `fill` と `stroke` の両方があれば fill → stroke の順に描く。どちらもなければ黒で塗る。
- `NaN` / `Infinity` や不正な色は例外になる。
- `drawPolygon`、`floodFill`、グラデーション（色を指定できる箇所すべてで使える）にも対応。

#### その他の 2.0 の変更

- **TrueType / OpenType / WOFF フォントで文字を描画**できるようになった（#1539）。以前は BMFont だけだった。
- **破壊的変更**: Node 22 以上が必須（#1504）。color / threshold / quantize プラグインのピクセル計算を修正（#1500）。範囲外の領域は画像内にクランプ（#1501）。blur 半径、cover/contain の整列、resize のアルファ、autocrop、displace、circle、shadow、compareHashes を修正（#1499）。不正な CSS 色は例外にする（#1497）。画像外への `setPixelColor` で端のピクセルを塗らない（#1506）。印字テキストの空行を保持（#1505）。異なる Jimp クラス間の composite、`Uint8Array` / `Blob` の読み込み、拡張子ごとの `write()` オプションの型付け（#1503）。

#### 2.1（11/24）

- メンテされなくなった依存を**自前のフォークに置き換え**: `@jimp/pngjs`（pngjs のフォーク, #1552）、`@jimp/jpeg-js`（jpeg-js のフォーク, #1554）。GIF は omggif をやめて自前のリーダーでデコード（#1553）。

#### 2.2（11/25）— 機能の大量追加

- `@jimp/layout`: **flexbox 風レイアウト**で OG 画像を描く（#1559）。JSX で書ける（React は不要）:

```tsx
import { Jimp } from "jimp";
import { loadTTF } from "jimp/load-ttf";
import { Box, Text, render } from "@jimp/layout";

const regular = await loadTTF("Inter-Regular.otf");
const bold = await loadTTF("Inter-Bold.otf");

function Tag({ label }: { label: string }) {
  return (
    <Box padding={[10, 22]} radius={999} background="#ffd83a">
      <Text font={bold} fontSize={24} color="#1b1840">
        #{label}
      </Text>
    </Box>
  );
}

const card = await render(
  <Box
    padding={72}
    justify="space-between"
    background={{ type: "linear", angle: 135, stops: ["#1b1840", "#3a2d7a"] }}
    font={regular}
    color="white"
  >
    <Text fontSize={28}>jimp-dev.github.io</Text>
    <Text font={bold} fontSize={72} maxLines={2}>
      Generating Open Graph images with plain JavaScript
    </Text>
    <Box direction="row" wrap gap={12}>
      {["jimp", "layout"].map((label) => (
        <Tag key={label} label={label} />
      ))}
    </Box>
  </Box>,
  { width: 1200, height: 630, Jimp },
);

await card.write("og-card.png");
```

  `tsconfig.json` に `"jsx": "react-jsx"` と `"jsxImportSource": "@jimp/layout"` を設定する。JSX ではなくプレーンなオブジェクトツリーでも書ける。（視覚的な説明）1200×630 の濃紺→紫の 135° 線形グラデーション背景に、上部の小さなドメイン名、中央の最大 2 行の大きな太字タイトル、下部の黄色い丸ピル型タグ（#jimp, #layout）が横に並ぶ OG カード。ブラウザ、SVG、WASM を使わずに描く。

- `colorGrade()`（`@jimp/plugin-lut`, #1570）: `.cube` ファイルや Hald CLUT 画像による **3D LUT カラーグレーディング**（四面体補間）。

```ts
import { readFile } from "node:fs/promises";
import { Jimp, parseCubeLut } from "jimp";

const image = await Jimp.read("photo.jpg");
const lut = parseCubeLut(await readFile("teal-orange.cube", "utf8"));

image.colorGrade(lut);

// A Hald CLUT image, blended half way with the original
const hald = await Jimp.read("kodachrome.png");

image.colorGrade(hald, { strength: 0.5 });
```

- `@jimp/worker`: Jimp を**メインスレッド外で実行**する（#1561）。
- `@jimp/server`: エッジランタイム向けの画像変換ハンドラ（#1560）。
- `apply()`: データとして保存した編集リストを順に適用する（#1558）。
- `blurhash`（BlurHash プレースホルダの生成とデコード, #1567）、`palette()` / `dominantColor()`（主要色の抽出, #1569）、`median()` / `bilateral()`（ノイズ除去, #1571）、`gradientMap()`（デュオトーン, #1564）、`grain()` とグラデーションのディザリング（バンディング対策, #1568）、W3C のブレンドモードをすべてサポート（#1565）、cover のスマートクロップ（`"entropy"` / `"attention"`, #1566）。

#### 2.2.1（11/27）

- PNG の iCCP プロファイルの展開サイズを制限（**圧縮爆弾対策**, #1572）。opentype.js でシェーピングできないフォントで例外を投げないように修正（#1573）。

### ③ なぜ効果的か

- **ポータビリティ**: ネイティブバイナリがないので、`npm install` だけで Node / ブラウザ / Worker / Bun / エッジのどこでも同じコードが動く。CI のプラットフォーム差やバイナリ取得の失敗が起きない。
- **OG 画像生成の完結**: 以前は Satori（SVG）＋ resvg（WASM）や Puppeteer が必要だったが、`@jimp/layout` だけで済む。
- **正確さの改善**: 2.0 の破壊的変更の多くはピクセル計算のバグ修正で、出力の正確さが上がった。
- **メンテナンス性**: 放置気味だった pngjs / jpeg-js / omggif を自前で管理するようになり、サプライチェーンのリスクと脆弱性対応の遅れを減らした。
- トレードオフ: 純 JS は sharp より遅いので、大量・高解像度の処理には `@jimp/worker` でメインスレッドから逃がすのが前提になる。

---

## 5. AWS Lambda が Node.js 26 を正式サポート

リンク: [AWS What's New: AWS Lambda adds support for Node.js 26](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-nodejs-26/) / [Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html) / [aws-lambda-nodejs-runtime](https://github.com/aws/aws-lambda-nodejs-runtime)

### ① 目的・問題意識

- AWS は 2026 年 8 月に「パブリックプレビューランタイム」の仕組みを導入し、Node.js 26 を先行提供していた。プレビューは Lambda の SLA や AWS サポートの対象外で、「Node 26 が Active LTS になるまで GA にしない」方針だった。
- Node 26 の Active LTS 移行を受けて、2026 年 11 月（11/20 頃）に **GA** になった。

### ② 技術詳細

- ランタイム識別子: **`nodejs26.x`**。非推奨化予定日は **2029-04-30**。
- Web Functions と Event Functions の両方で使える。Event Functions は Node.js 26 のベースコンテナイメージからも作れる。
- 提供リージョン: Web Functions / Event Functions が使えるすべてのリージョン。
- マネージドランタイムとベースイメージは自動更新される。
- 使える機能: Temporal API、Fetch API の改善など Node 26 の新機能。Powertools for AWS Lambda（TypeScript）に対応。

設定例（AWS SAM）:

```yaml
Resources:
  HelloFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: nodejs26.x
      Handler: index.handler
      CodeUri: src/
```

```js
// index.mjs — Node 26 の Temporal を Lambda で利用
export const handler = async () => {
  const now = Temporal.Now.zonedDateTimeISO('Asia/Tokyo');
  return { statusCode: 200, body: JSON.stringify({ now: now.toString() }) };
};
```

（※ SAM とコードはランタイム識別子をもとにした一般的な例で、AWS の告知に載っているものではない）

### ③ なぜ効果的か

- LTS に合わせた GA で、本番ワークロードを SLA の対象で最新 LTS に移せる。2029 年まで約 2 年半のサポートがあるので、移行コストの元が取れる。
- `node:sqlite`（26 では RC）、Temporal、組み込みの各種 API が使えるので、Lambda のデプロイパッケージから依存を減らせる（コールドスタートの短縮にもつながる）。

---

### 参考ソース

- [Node Weekly Issue #649](https://nodeweekly.com/issues/649)
- [Node Weekly アーカイブ ミラー（ChanceYu/front-end-rss）](https://raw.githubusercontent.com/ChanceYu/front-end-rss/master/details/Node-Weekly.md)
- [nodejs/node doc/api/sqlite.md](https://github.com/nodejs/node/blob/main/doc/api/sqlite.md)
- [nodejs/node CHANGELOG_V27.md](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V27.md)
- [nodejs/node doc/api/cli.md (--process-timeout)](https://github.com/nodejs/node/blob/main/doc/api/cli.md)
- [zachleat/prototype-pollution-report](https://github.com/zachleat/prototype-pollution-report) / [ppr.zachleat.dev](https://ppr.zachleat.dev/)
- [jimp-dev/jimp CHANGELOG](https://github.com/jimp-dev/jimp/blob/main/CHANGELOG.md)
- [AWS Lambda adds support for Node.js 26](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-nodejs-26/)
- [Introducing public preview runtimes on AWS Lambda](https://aws.amazon.com/blogs/compute/introducing-public-preview-runtimes-on-aws-lambda-starting-with-node-js-26-and-python-3-15/)

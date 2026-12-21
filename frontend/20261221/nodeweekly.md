# Node Weekly まとめ（2026-12-21 実行分）

> 対象: [Node Weekly Issue #652（2026-12-17）「What happened to Node in 2026」](https://nodeweekly.com/issues/652)
> 最新号の特定: `site:nodeweekly.com/issues` の検索と、ミラー [ChanceYu/front-end-rss Node-Weekly.md](https://raw.githubusercontent.com/ChanceYu/front-end-rss/master/details/Node-Weekly.md) の一覧を照合し、最大番号 **#652**（2026-12-17）を最新号と判断しました。nodeweekly.com 公式トップの「652 issues and counting」という表記とも一致します。

## ⚠️ 取得状況（重要）

- **#652 の記事一覧と本文は取得できませんでした。**
  - nodeweekly.com と daily.dev は、このクラウドセッションのネットワーク設定で許可されていません（DNS 解決エラー `ENOTFOUND`）。
  - WebSearch（standard / extended）を 8 回実行しましたが、#652 の掲載記事はまだインデックスされていませんでした。確認できたのは、ミラーにあるタイトル「What happened to Node in 2026」だけです。
- 未確認の記事を記載すると誤情報になるため、各記事の要約は載せていません。
- 次回以降に取得するには、どちらかが必要です。
  1. 環境のネットワーク許可リストに `nodeweekly.com`（ミラーの daily.dev も使う場合は `daily.dev`）を追加する。
  2. 検索インデックスへの反映を待って再実行する（ミラーでは数日遅れて反映されることが多い）。

---

## 参考: 2026 年の Node.js 主要トピック（#652 の掲載内容としては未確認）

タイトル「What happened to Node in 2026」から、#652 は年間ふりかえり号だと考えられます。以下は、検索で確認できた 2026 年の主要トピックを一次情報（nodejs.org など）で裏付けたものです。#652 の実際の構成とは異なる場合があります。

### 1. リリースモデルの変更（年 1 回のメジャー化、Node.js 27 から）

**① 目的・問題意識**
- 10 年以上にわたって、メジャー版は年 2 回（4 月・10 月）リリースされ、奇数版は短命、偶数版が LTS という運用でした。このため、利用者が「どの版を使えばよいか」の判断が複雑になり、メンテナの負担も重くなっていました。

**② 技術詳細**
- 出典: [Evolving the Node.js Release Schedule（公式ブログ）](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule) / [Node.js Releases](https://nodejs.org/about/releases/) / [InfoQ](https://infoq.com/news/2026/06/nodejs-release-changes)
- Node.js 27 から、メジャーリリースは **年 1 回（4 月）**、LTS への昇格は 10 月になります。奇数版と偶数版の区別はなくなります。
- **Alpha フェーズ**: 10 月から翌 3 月までの 6 か月間で、semver-major の変更も許可されます。バージョン表記は `27.0.0-alpha.1` のような prerelease 形式です。ライブラリ作者や CI での互換性検証を目的としており、本番利用は想定されていません。
- 27 系の予定: Alpha 開始 2026 年 10 月 → 27.0.0 リリース 2027 年 4 月 → LTS 入り 2027 年 10 月 → EOL 2030 年 4 月
- バージョン番号は、最初に Current になる年と一致します（2027 年に 27、2028 年に 28）。
- Node.js 26（2026 年 4 月）が、旧モデルで出る最後のメジャー版です。

```bash
# CI で Alpha 版を試す例（nvm の場合。ビルドが提供されているかは事前に確認すること）
nvm install 27.0.0-alpha.1
node -v
npm test
```

**③ なぜ効果的か**
- すべてのメジャー版が LTS になるため、版選びのルールが「最新の LTS を使う」だけで済みます。
- Alpha 期間があることで、破壊的変更を正式リリースの半年前からエコシステムで検証できます。

### 2. LTS の移行と EOL

- Node 20: 2026-04-30 に EOL
- Node 25: 2026-06-01 に EOL
- Node 24: 2026-10-20 にメンテナンスフェーズへ移行
- Node 26: 2026-10-28 に Active LTS（26.13.0）

### 3. `node:ffi`（Node 26.1 で追加。ミラーの号一覧には「Node 26.9 で FFI がデフォルト有効化」とある）

**① 目的・問題意識**
- これまで C の共有ライブラリを呼ぶには、ネイティブアドオン（node-gyp や N-API）のビルドか、サードパーティの `ffi-napi` が必要でした。ビルド環境への依存とメンテナンスの負担が大きいことが課題でした。

**② 技術詳細**（出典: [Node.js docs ffi](https://nodejs.org/dist/latest/docs/api/ffi.html)）
- 安定度は Stability 1（Experimental）です。最新のドキュメントでは、`--no-experimental-ffi` で無効化できます（初期の版では `--experimental-ffi` での有効化が必要でした）。
- Permission Model の下では、`--allow-ffi` を付けないと使えません。
- 主な API: `dlopen`, `DynamicLibrary`, `dlsym`, `dlclose`, `suffix`
- 型は `'int32'`, `'uint64'`, `'pointer'`, `'string'` などの文字列で指定します（`ffi.types` にも定数があります）。
- シグネチャのキー名が版によって異なります。初期のナイトリー版では `parameters` / `result`、v26.13.1 のドキュメントでは `arguments` / `return` です。
- `using` 宣言でライブラリハンドルを管理し、スコープを抜けたときに自動で close できます。

```js
// ドキュメントのパターンに沿った例（未検証。mylib が add_i32 をエクスポートしている前提）
import { dlopen, suffix } from 'node:ffi';

const { lib, functions } = dlopen(`./mylib.${suffix}`, {
  add_i32: { arguments: ['int32', 'int32'], return: 'int32' },
});

console.log(functions.add_i32(20, 22)); // 42
```

**③ なぜ効果的か**
- ビルド工程を挟まずに、JavaScript から既存のネイティブライブラリを直接呼べます。
- 一方で、ドキュメントは「unsafe」と明記しています。不正なポインタ、誤ったシグネチャ、解放済みメモリへのアクセスは、プロセスのクラッシュやメモリ破壊につながります。

### 4. `node:sqlite`（ミラーの号一覧では #649「node:sqlite marked stable」、2026-11-26）

**① 目的・問題意識**
- 外部依存（better-sqlite3 などのネイティブアドオン）なしで、組み込みの SQLite を使えるようにすることが狙いです。

**② 技術詳細**（出典: [Node.js v26.10.0 docs sqlite](https://nodejs.org/download/release/v26.10.0/docs/api/sqlite.html)）
- v26.10.0 時点の安定度は「1.2 - Release candidate」です。その後の版で Stable になったと考えられますが、検索では確認できませんでした。
- `DatabaseSync` の API はすべて同期的に動作します。
- コンストラクタのオプションに `readOnly` や `allowExtension` などがあります。
- 安全な整数範囲を超える INTEGER を、BigInt 読み取りを有効にせずに読むと、`ERR_OUT_OF_RANGE` になります。

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:'); // ファイルパスも指定可
db.exec(`CREATE TABLE data(key INTEGER PRIMARY KEY, value TEXT) STRICT`);

const insert = db.prepare('INSERT INTO data (key, value) VALUES (?, ?)');
insert.run(1, 'hello');
insert.run(2, 'world');

console.log(db.prepare('SELECT * FROM data ORDER BY key').all());
db.close();
```

**③ なぜ効果的か**
- `npm install` やネイティブビルドが不要なので、CLI ツール、テスト、小規模サービスでの永続化が簡単になります。
- 準備済みステートメントのため、SQL インジェクション対策と再利用による性能向上も同時に得られます。

### 5. Temporal のデフォルト有効化（Node 26.0）
- Node 26.0 で `Temporal` が標準で使えるようになりました。経緯は [nodejs/node#57127](https://github.com/nodejs/node/issues/57127) と [PR #61806](https://github.com/nodejs/node/pull/61806) を参照してください（Issue #620 のまとめでも扱っています）。

### 6. セキュリティリリース
- 2026-10-21: 22.23.4 / 24.22.1 / 26.12.1 をリリース。主な修正は **CVE-2026-111497**（Brotli デコーダの境界外書き込み。アドバイザリはリモートコード実行が可能になると記載）です（[devops-daily](https://devops-daily.com/posts/node-october-2026-security-release-find-every-node)）。
- その後、`JSON.parse` の脆弱性 **CVE-2026-143945**（Node 26.0.0〜26.15.0 が影響）が報告されています（[DEV Community](https://dev.to/keshrisuman24/nodejs-jsonparse-vulnerability-your-nodelts-is-node-26-5doj)）。`node:lts` イメージを使っている場合は Node 26 系が対象になるため、パッチ版への更新を確認してください。

### 7. その他（2026 年の Node Weekly 号タイトルより）
- #629 Extending Node instead of replacing it（2026-06-18）
- #632 npm v12 and TypeScript 7 released（2026-07-09）
- #642 12 Node built-ins that replace npm packages（2026-09-24）
- #643 When worker threads beat processes for Node efficiency
- #644 The NodeConf EU 2026 talks are online
- #648 Time-travel debugging for Node

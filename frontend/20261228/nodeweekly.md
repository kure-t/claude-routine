# Node Weekly Issue 651 まとめ (December 10, 2026)

> 出典: [Node Weekly Issue 651: A proposal that could double Node HTTP server throughput](https://nodeweekly.com/issues/651)

## この資料の前提（取得できた範囲）

- **対象号**: WebSearch に出てきた号別 URL の最大番号は **651**。ただし、その後に **[Issue 652](https://nodeweekly.com/issues/652)（2026-12-17、"What happened to Node in 2026"）** が出ていることを第三者の RSS ミラーの見出しで確認した。652 の本文は WebSearch に未収録で読めなかったため、本資料には含まれない。
- **項目の網羅性**: nodeweekly.com に直接アクセスできず、651 の全文は取得していない。以下は複数回の検索で確認できた項目で、「Code & Tools」の後半などに**漏れがある可能性がある**。
- **リンク先**: nodejs.org の記事と npm パッケージの中身は直接確認した。GitHub、TypeScript 公式ブログ、octri.dev、hono.dev は WebSearch の抜粋による確認にとどまる。
- **コード**: 「実行確認済み」と書いたものは、この資料の作成時に実際に動かした。それ以外は未実行。記事中のコード全文を取得できなかった箇所は、こちらで書いた例であることを明記した。

| # | 項目 | 種別 |
|---|---|---|
| 1 | Node HTTP サーバーの `batched` モード提案 | トップ記事 |
| 2 | Node 26.15.0 / 24.24.0 / 22.24.0 セキュリティリリース | リリース |
| 3 | `response.clone()` がダウンロード全体をメモリに溜める問題 | 記事 |
| 4 | Hono 5.0 | リリース |
| 5 | tui: TypeScript で書きネイティブにコンパイルする TUI | Code & Tools |
| 6 | 組み込み YAML パーサー `node:formats/yaml` | In brief |
| 7 | TypeScript 7.1 RC | In brief |
| 8 | Fastify 6 RC の予告 | In brief |
| 9 | アップグレード後の `socket hang up` | In brief |

**先に対応すべきこと**: Node 26 を使っている場合は、651 で紹介された 26.15.0 ではなく **26.15.1 以降**へ更新する（651 の発行後に重大な脆弱性が公表された。2 章の末尾を参照）。

---

## 1. HTTP サーバーのスループットを倍増させうる `batched` モード

**リンク:** [nodejs/node PR #68139 "http: add experimental batched server option"](https://github.com/nodejs/node/pull/68139)（Matteo Collina）

### ① 目的・問題意識

通常の `node:http` サーバーは、ソケットの読み込みやパースの節目ごとに C++ から JavaScript を呼び出す。1 リクエストの処理が軽いサーバーほど、この境界の往復と、接続ごとの JS オブジェクト（`net.Socket` など）の管理コストが相対的に大きくなる。この PR はその部分をネイティブ側へまとめる提案である。

### ② 具体的な技術詳細

オプションを 1 つ加えるだけで、返ってくるのは引き続き `http.Server` である。

```js
// PR の提案 API。リリース版の Node では使えない（未実行）
import http from 'node:http';

const server = http.createServer({ batched: true }, (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('hello world');
});

server.listen(3000);
```

`https.createServer({ batched: true, key, cert }, handler)` も対象。

処理の流れ:

1. ソケット、TLS、HTTP パース（llhttp）を C++ の新しいトランスポートが担当する
2. イベントループ 1 周の間にパースが済んだ**すべてのリクエスト**を、**1 回の呼び出し**で JS に渡す
3. `lib/internal/http/batched_server.js` がバッチを展開し、通常の `http.IncomingMessage` / `http.ServerResponse` を作る

PR に掲載されたベンチマーク（著者の計測値。独立検証はしていない）:

| 構成 | 既定 | `batched: true` | 倍率 |
|---|---:|---:|---:|
| HTTP（req/s, 中央値） | 36.0k | 83.1k | 約 2.3 倍 |
| HTTPS（req/s） | 19.4k | 49.0k | 約 2.5 倍 |
| HTTP p99 レイテンシ | 95〜428 ms | 4.0〜4.5 ms | — |

**制限事項:**

- `req.socket` が本物の `net.Socket` ではない
- 接続が個別の非同期リソースにならない（`async_hooks` 系の観測に影響しうる）
- HTTPS では `newSession` / `resumeSession` イベント、PSK、OCSP、`secureContext` オプションが非対応

### ③ なぜ効果的か

- JS への呼び出し回数が「リクエスト数」ではなく「ループの周回数」に比例する。**負荷が高いほど 1 回に載る件数が増え、境界コストが薄まる**
- 公開される `req` / `res` の形を保つため既存コードを流用できる。Node Weekly によれば Express と Fastify のテストは既に通っている
- 一方で `req.socket` の違いは外から観測できる箇所が多く、これが既定ではなくオプトインにされた理由である。Collina 氏は、将来既定にできればエコシステム全体を速くできると期待している

確認時点でマージ済みとの情報は得られなかった。実験的な提案として扱うのが妥当。

---

## 2. Node.js 26.15.0 / 24.24.0 / 22.24.0 セキュリティリリース

**リンク:** [Wednesday, December 9, 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)

### ① 目的・問題意識

17 件の脆弱性（high 4、medium 12、low 1）を修正する。過去の CVE の**修正が不完全だったもの**が多いのが特徴で、以前のセキュリティ更新を適用済みでも今回の更新が必要になる。

### ② 具体的な技術詳細

#### High の 4 件

**CVE-2026-143941: `respondWithFD()` の use-after-free によるリモートクラッシュ**

ファイル読み込みは libuv のスレッドプールに渡されるが、`FileHandle` への参照が生ポインタだけだった。読み込み中にクライアントが `RST_STREAM` を送ると JS 側のオブジェクトが到達不能になって GC され、libuv が解放済みメモリに触れて segfault する。認証不要、既定設定で成立する。次のような構成が該当する。

```js
// 影響を受ける使い方の例（説明用・未実行）
import http2 from 'node:http2';
import { openSync } from 'node:fs';

const fd = openSync('./large.bin', 'r');
const server = http2.createServer();
server.on('stream', (stream) => {
  stream.respondWithFD(fd, { 'content-type': 'application/octet-stream' });
});
server.listen(8080);
```

**CVE-2026-143942: TLS 1.2 再ネゴシエーション後も `authorized` が `true` のまま**

クライアントが再ネゴシエーションで信頼されない証明書へ切り替えても、`socket.authorized` が `true` のまま残る。mTLS の判定をこの値に頼るサーバーに影響する。

**CVE-2026-143943: 角括弧付き IPv6 で IP SAN の照合が省かれる**

`new URL('https://[::1]/').hostname` は `[::1]` を返すが、`net.isIP('[::1]')` は IP と認識しない。その結果、IP の SAN ではなく DNS 名として照合され、`[::1]` という DNS 名だけを持つ証明書が受理される。逆に正しい IP SAN を持つ証明書は拒否されていた。

```js
import net from 'node:net';
const { hostname } = new URL('https://[::1]/');
console.log(hostname);             // [::1]
console.log(net.isIP(hostname));   // 0（IP と認識されない）
console.log(net.isIP('::1'));      // 6
```

**CVE-2026-143948: 細工した PEM 公開鍵でイベントループが停止**

`Proc-Type: 4,ENCRYPTED` と `DEK-Info` ヘッダを持つ公開鍵を渡すと、OpenSSL がパスフレーズを stdin / TTY から**同期的に**読もうとして戻らない。例外にならないので `try/catch` も効かない。`crypto.createPublicKey()`、`crypto.verify()`、`crypto.publicEncrypt()` などに外部入力の鍵を渡すアプリが対象。stdin がアイドルなパイプ（`child_process.spawn()` の既定）の場合や、端末が接続されている場合に成立する。

#### Medium / Low の 13 件

| CVE | 分野 | 内容 |
|---|---|---|
| 2026-143884 | HTTP/2 | GOAWAY 後のプロトコルエラーを検知できず、セッションとソケットがリーク |
| 2026-143936 | HTTP/2 | `maxSessionMemory` を超えて受信データを保持させられる（26.x / 24.x） |
| 2026-144275 | プロキシ | `ERR_PROXY_INVALID_CONFIG` などのエラーメッセージにプロキシ認証情報が残る |
| 2026-143937 | TLS-PSK | `SecureContext` を共有する別サービスへセッションを再開し、PSK 検査を回避 |
| 2026-143938 | mTLS / SNI | `addContext(host, { ca: [] })` が「誰も信頼しない」にならず既定の CA を継承 |
| 2026-143940 | mTLS / SNI | `crl` だけを指定した SNI コンテキストで失効リストが適用されない |
| 2026-143946 | Permission Model | `Buffer` のパスを検査後に書き換える競合で、許可範囲外を読み書き（26.x） |
| 2026-144276 | HTTPS | `http.request()` と `https.Agent` の併用時、リクエスト単位の `checkServerIdentity` が飛ばされる |
| 2026-144277 | TLS | 検証に失敗した接続のセッションを再開するとホスト名検証が省かれる |
| 2026-143947 | mTLS / SNI | 外部セッションキャッシュ経由で、別テナントの mTLS の認可を流用できる |
| 2026-143949 | net | `net.Server` を Worker に転送すると `blockList` が黙って失われる（26.x / 24.x） |
| 2026-144283 | HTTPS / HTTP2 | `secureConnection` で `socket.destroy()` しても、同じ読み込みに含まれたリクエストが処理される |
| 2026-123873 (low) | Permission Model | ヒープスナップショットを `--allow-fs-write` の範囲外へ書ける |

表に系統の注記がないものは 26.x / 24.x / 22.x すべてが対象。依存ライブラリの llhttp、openssl、undici、zstd も更新された。

### ③ なぜこの修正が効果的か / 読み取れる教訓

- **use-after-free** は JS の例外処理では防げない。ランタイム側で、読み込み中のオブジェクトの寿命を保証する必要がある
- **TLS の件**の多くは「最初の接続で検証した結果を、条件の違う別の接続に流用してしまう」という同じ型の問題である。セッション再開、keep-alive、SNI を組み合わせている構成は優先して更新したい
- アプリ側の回避策を個別に積むより、ランタイムの更新のほうが確実

### 【651 発行後の続報】Node 26 は 26.15.1 以降が必須

**リンク:** [Node.js 26.15.1 fixes a critical vulnerability in JSON.parse](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)（2026-12-17）

これは 651 の掲載項目ではないが、重要度が高いので付記する。

- **CVE-2026-143945（Critical）**: V8 14.6 の `JSON.parse()` が、深くネストした不正な JSON を拒否する際に内部状態を壊す
- `SyntaxError` は投げられるが、メモリが壊れたままプロセスが動き続ける。**`try/catch` では防げない**
- クラッシュに加え、公式の 26.15.0 バイナリに対するリモートコード実行の実証が Node のセキュリティチームで再現された。nginx の背後ではその RCE は動かなかったが、クラッシュは起こせる
- 影響: 26.15.0 までの 26.x と、27.0.0-alpha.0.3.0 までの 27 alpha。**24 と 22 は影響なし**
- 対処は更新のみ。更新後は常駐プロセスと古いベースイメージのコンテナも再起動・再ビルドする

```bash
node --version   # v26.x で v26.15.1 未満なら直ちに更新
```

---

## 3. `response.clone()` の「プレビュー」がダウンロード全体を溜め込む

**リンク:** [How a tiny HTTP response preview ended up buffering a 64 MB download](https://octri.dev/blog/how-a-response-preview-buffered-an-entire-download)（Emad Khair）

### ① 目的・問題意識

ログやデバッグのために「レスポンスの先頭 4 KB だけ」見たいとき、`response.clone()` を使いがちである。ところが複製側を読み切らずに放置すると、**本体の全データがメモリに残る**。

### ② 具体的な技術詳細

#### 原因

`clone()` は内部で `ReadableStream.tee()` と同じ分岐を行う。アプリが片方を読み進めると、もう片方の未読側にも同じチャンクが積まれる。このキューには**上限がない**。

```js
// 問題のあるパターン
const response = await fetch(url);
const copy = response.clone();       // tee で 2 本に分岐
await saveToDisk(response.body);     // こちらだけ読む
// copy.body は未読のまま → 全チャンクがキューに残る
```

#### 記事の計測結果（Node v22.16.0、各 3 回）

| 方法 | 64 MB ファイルでの `arrayBuffers` 増加 |
|---|---:|
| プレビューなし | 約 0.07 MB |
| `clone()` して未読のまま | **64.07 MB** |
| `clone()` から早めに読んで `cancel()` | 約 0.26 MB |
| `TransformStream` | 約 0.07 MB |

16 MB のファイルでは 16.07 MB で、ファイルサイズにほぼ比例する。`heapUsed` は約 6.69 → 6.91 MB しか動かず、**`heapUsed` だけの監視では気付けない**。`arrayBuffers` を見る（`external` に含まれる値なので足し合わせない）。

#### 解決策: 流れるデータを横から写し取る

記事の手法を元に書いた、単体で動く完全な例（実行確認済み）:

```js
// preview.mjs — 実行: node --expose-gc preview.mjs clone | ts
import http from 'node:http';
import { once } from 'node:events';

const SIZE = 64 * 1024 * 1024;
const CHUNK = Buffer.alloc(64 * 1024, 'x');

const server = http.createServer(async (_, res) => {
  for (let i = 0; i < SIZE / CHUNK.length; i++) {
    if (!res.write(CHUNK)) await once(res, 'drain');
  }
  res.end();
}).listen(0);
await once(server, 'listening');
const url = `http://127.0.0.1:${server.address().port}`;

const mb = () => {
  gc();
  return (process.memoryUsage().arrayBuffers / 1048576).toFixed(1);
};
async function drain(stream) {
  let n = 0;
  for await (const chunk of stream) n += chunk.byteLength;
  return n;
}

function withPreview(response, limit) {
  const parts = [];
  let size = 0;
  const { promise, resolve } = Promise.withResolvers();
  const done = () => resolve(Buffer.concat(parts));

  const body = response.body.pipeThrough(new TransformStream({
    transform(chunk, controller) {
      if (size < limit) {
        // subarray は元バッファを参照し続けるため、必ずコピーする
        const part = Buffer.from(chunk.subarray(0, limit - size));
        parts.push(part);
        size += part.length;
        if (size >= limit) done();
      }
      controller.enqueue(chunk); // 本体は無加工で流す
    },
    flush: done, // limit より短い本文にも対応
  }));
  return { body, preview: promise };
}

if (process.argv[2] === 'clone') {
  const response = await fetch(url);
  const copy = response.clone();
  await drain(response.body);
  await new Promise((r) => setTimeout(r, 100));
  console.log('clone unread:', mb(), 'MB');
  await copy.body.cancel();
} else {
  const response = await fetch(url);
  const { body, preview } = withPreview(response, 4096);
  const bytes = await drain(body);
  console.log('preview bytes:', (await preview).length, 'total:', bytes);
  await new Promise((r) => setTimeout(r, 100));
  console.log('TransformStream:', mb(), 'MB');
}
process.exit();
```

手元（Node v22.24.0）での結果は、`clone` が **64.2 MB**、`TransformStream` が **0.1 MB** で、記事の傾向を再現した。

### ③ なぜ効果的か

- ストリームを分岐させないので「遅い側のキュー」がそもそも存在しない
- バックプレッシャーがそのまま上流へ伝わる
- 保持するのは最大 4 KB のコピーだけ

**注意点:**

- 写し取れるのは**アプリが実際に読んだ分だけ**。本文を読まなければプレビューも得られない（上の例はエラー終了時の `preview` を扱っていないので、本番では別途処理が必要）
- `new Response(body, …)` で包み直すと `url` や `redirected` は引き継がれない
- `clone()` 側を `cancel()` する方法では、もう片方が終わるまで `cancel()` の Promise が解決しないことがある。本体を読む前に `await` しない

---

## 4. Hono 5.0: サイズ半減、ESM のみ、「Agent-First」

**リンク:** [Hono v5.0.0 リリースノート](https://github.com/honojs/hono/releases/tag/v5.0.0) / [移行ガイド](https://hono.dev/docs/guides/migrating-to-v5)

### ① 目的・問題意識

Hono は複数ランタイムで動く軽量フレームワークだが、CommonJS と ESM の二重ビルドや全ランタイム分のアダプターを 1 パッケージに抱えていた。5.0 は配布物を整理し、入出力の検証と型付けをハンドラー定義に統合した。

### ② 具体的な技術詳細

#### 4-1. パッケージの軽量化

- ESM のみになった。必要環境は **Node.js 22.12 以上**（`package.json` の `engines` で確認）
- 展開後のサイズは 1.32 MB から 0.71 MB へ減少（npm の実物でも 4.13.28 が 1,322,815 バイト、5.0.0 が 714,471 バイト）
- Node 22.12 以降は `require()` で ESM を読めるため、CommonJS からも引き続き使える（実行確認済み）

```js
// cjs.cjs
const { Hono } = require('hono');
```

#### 4-2. ランタイムアダプターの分離

| v4 | v5 |
|---|---|
| `hono/bun` | `@hono/bun` |
| `hono/vercel` | `@hono/vercel` |
| `hono/aws-lambda`、`hono/deno`、`hono/netlify`、`hono/cloudflare-workers`、`hono/lambda-edge`、`hono/service-worker` | 同名の `@hono/*` |
| `hono/cloudflare-pages` | 廃止（Workers の静的アセットを推奨） |

新パッケージは Hono 4.13.9 以降でも動くので、**先に import を置き換えてから本体を上げる**段階移行ができる。

#### 4-3. `defineHandler()`（実験的）

`param` / `query` / `header` / `cookie` / `form` / `json` / `body` と `response` を、[Standard Schema](https://standardschema.dev/) 対応ライブラリ（Zod、Valibot、ArkType など）で検証する。**オプションを渡すと関数が返り、そこへハンドラーを渡す**二段構えである。

```js
// app.mjs（実行確認済み: hono 5 + valibot）
import { Hono } from 'hono';
import { defineHandler, defineMiddleware, composeHandlers } from 'hono/handler';
import * as v from 'valibot';

const app = new Hono();

const createPost = defineHandler({
  param: v.object({ userId: v.pipe(v.string(), v.toNumber()) }),
  json: v.object({ title: v.pipe(v.string(), v.minLength(1)) }),
  response: v.object({ id: v.number(), userId: v.number(), title: v.string() }),
})((c, { param, json }) => ({
  id: 1,
  userId: param.userId,
  title: json.title,
}));

app.post('/users/:userId/posts', createPost);

// ミドルウェアとハンドラーを 1 つにまとめる
const auth = defineMiddleware(async (c, next) => {
  c.set('user', 'alice');
  await next();
});
app.get('/me', composeHandlers(auth, (c) => c.json({ user: c.var.user })));

const post = (body) => app.request('/users/42/posts', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(body),
});
for (const res of [
  await post({ title: 'Hello' }),
  await post({ title: '' }),
  await app.request('/me'),
]) console.log(res.status, await res.text());
```

出力:

```text
200 {"id":1,"userId":42,"title":"Hello"}
400 {"error":"Validation failed","issues":[{"slot":"json","issues":[{"message":"Invalid length: Expected >=1 but received 0","path":"title"}]}]}
200 {"user":"alice"}
```

実装から読み取れる挙動:

- リクエストの検証失敗は **400**。複数ターゲットの失敗をまとめて返し、入力値そのものは応答に含めない
- レスポンスの検証失敗は **500**。詳細はクライアントに返さず `cause` に入る
- 戻り値は、`Response` ならそのまま、`null` / `undefined` は 204、文字列は HTML、それ以外は JSON になる。`response` を指定した場合は `Response` 以外を JSON で返す

#### 4-4. JSX の Signals（実験的）

`hono/jsx/signal` が `signal` / `computed` / `effect` / `batch` / `untracked` を提供する。

```js
// 実行確認済み
import { signal, computed, effect, batch } from 'hono/jsx/signal';

const count = signal(0);
const double = computed(() => count.value * 2);

effect(() => console.log('double =', double.value));
count.value = 1;
batch(() => { count.value = 2; count.value = 3; });
// double = 0
// double = 6   （連続した更新はまとめられ、最後の値だけが通知された）
```

`hono/jsx/dom` で signal を子要素や属性に渡すと、コンポーネントを再レンダリングせず該当のテキストノードや属性だけを更新する。サーバー側でモジュール直下に作った signal は**全リクエストで共有される**ため、書き込みはブラウザ側に限る。

#### 4-5. Agent-First

コーディングエージェント向けに Hono CLI 1.0 と `AGENTS.md` 入りのテンプレートが用意された。

```bash
npx @hono/cli agent-init   # 既存プロジェクトの AGENTS.md に使い方を追記
npx hono request /         # サーバーを起動せずアプリへリクエストし、結果を JSON で表示
```

#### 4-6. 主な破壊的変更

| 廃止・変更 | 移行先 |
|---|---|
| `app.mount()` | `hono/mount` の `mount()` |
| `app.fire()` | `@hono/service-worker` の `fire()` |
| `c.req.routePath` / `c.req.matchedRoutes` | `hono/route` の `routePath(c)` など |
| `c.req.json()` の型 | `unknown` を返すため、検証か型の絞り込みが必要 |
| `c.json()` | シリアライズできない値で例外 |
| `moduleResolution: "node"` | `bundler` / `node16` / `nodenext` |

### ③ なぜ効果的か

- 使わないビルドとアダプターが消え、インストール量が減る
- 検証と型の出どころがスキーマ 1 つになり、「型は合うが実データが違う」ずれを防げる。レスポンスも検証するので、不要なフィールドの漏れにも気付きやすい
- Standard Schema という共通インターフェースのおかげで、特定の検証ライブラリに縛られない

---

## 5. tui: TypeScript で書き、ネイティブにコンパイルするターミナルアプリ

**リンク:** [vercel-labs/tui](https://github.com/vercel-labs/tui)

### ① 目的・問題意識

Node 製の TUI は開発しやすい反面、配布先に Node が必要で起動も遅い。tui は**開発中は Node で動かし、配布時は同じファイルを scriptc で単体の実行ファイルにする**。実行時に Node は不要。Vercel Labs の実験的プロジェクトで、1.0 までに API は変わると明記されている。

### ② 具体的な技術詳細

必要環境は Node.js 24 以上。ネイティブビルドには clang とリンカーも必要。

```ts
// app.ts（README の例。ネイティブビルドまで確認済み: tui 0.5.3）
import { Listbox, runApp, split, text } from "tui"

const fruits = ["Apple", "Banana", "Cherry", "Grape"].map((value) => ({ value, label: value }))
let picked = "nothing yet"

runApp({
  view: (frame) => {
    const [list, footer] = split(frame.rect, "rows", [-1, 1])
    Listbox.Root(frame, { items: fruits, onValueChange: (value) => (picked = value) }, (root) =>
      Listbox.Content(root, list),
    )
    text(frame, 0, footer.y, `Picked: ${picked}`, frame.theme.muted)
  },
})
```

```bash
npm install tui
node app.ts          # 開発中は Node でそのまま実行
npx tui check        # 型検査とネイティブ化できるかの検査
npx tui build        # 単体の実行ファイル ./app を生成
npx tui              # サンプル集を起動
npx tui init my-app  # 雛形を作成
```

手元の Linux でこの例をビルドすると、実行ファイルは約 1.65 MB だった。

- **描画モデル**: JSX も hooks もない。`view(frame)` が状態から画面全体を毎回描き、ライブラリが差分だけを端末へ送る。`split(..., [-1, 1])` は「残り全部」と「1 行」への分割
- **部品**: `Listbox`、`Tabs`、`Table`、`Tree`、`Input`、`Textarea`、`Dialog`、`ScrollArea` など。Markdown、チャート、シェーダー、画像、ばねアニメーションも描ける
- **テストと自動化**: `createTestApp` は端末なしでキー入力と画面の読み取りができる。`tui/agent` は、エージェントが実行中のアプリを `snapshot` / `act` で操作する MCP サーバー

**デモの内容**: README の GIF には、街並みの上に上がる花火、池を泳ぐ鯉、リクエスト遅延の稜線グラフ、Markdown の回答を流すチャット、石造りの部屋の一人称シューティング、デプロイ先リージョンを示す地球儀の 6 つが順に映る。`npx tui` では左に例の一覧が並び、幅 96 桁以上なら右側で選択中の例が動く。

### ③ なぜ効果的か

README の公称値では、起動が約 2 ms（最初の描画まで Node 比で最大 80 倍速い）、バイナリは約 2.2 MB（Node ランタイムの約 1/50）、メモリは約 4 MB（Node 版は約 93 MB）。JS エンジンの起動と JIT の準備を省けることが主な要因と考えられる。これらは公称値で、起動時間とメモリは手元では計測していない。

---

## 6. 組み込み YAML パーサー `node:formats/yaml`

**リンク:** [PR #67157](https://github.com/nodejs/node/pull/67157) / [API 設計の議論 #67347](https://github.com/nodejs/node/issues/67347)

### ① 目的・問題意識

CI 設定や Kubernetes マニフェストなど YAML を読む機会は多いが、Node では外部パッケージが必須だった。10 月に `node:yaml` として提案されたパーサーが `node:formats/yaml` に改名され、main ブランチに入った。

### ② 具体的な技術詳細

`--experimental-yaml` が必要。安定度は 1.0（Early development）。

```js
// yaml.mjs（Node 28 nightly 20261228 で実行確認済み）
import yaml from 'node:formats/yaml';

console.log(yaml.parse(`
name: app
ports:
  - 8080
tls: true
answer: no
`));
// { name: 'app', ports: [ 8080 ], tls: true, answer: 'no' }

// 例外を投げず undefined を返す
console.log(yaml.parse('a: [1, 2', { throwIfInvalid: false })); // undefined

try {
  yaml.parse('a: 1\na: 2');
} catch (err) {
  console.log(err.code, err.message);
  // ERR_INVALID_YAML Duplicate mapping key "a" (line 2, column 1)
}
```

```bash
node --experimental-yaml yaml.mjs
```

- **YAML 1.2 の core schema** に従う。`no` は `false` ではなく文字列 `'no'`、`0777` は 10 進数の 777
- 重複キーはエラー。ネストは 1000 段まで
- エイリアスは同じオブジェクトを指すため、結果が循環参照になりうる
- `parse()` が読むのは 1 ドキュメントのみ。`---` 区切りの複数ドキュメントはエラー
- 上記 nightly に `stringify()` はない（[PR #68137](https://github.com/nodejs/node/pull/68137) で提案中）
- 同じ系統として、コメントと末尾カンマを許す `node:formats/jsonc`（`--experimental-jsonc`）も nightly に入っている

### ③ なぜ効果的か

設定ファイルを読むだけなら依存を 1 つ減らせる。`throwIfInvalid: false` はエラーオブジェクトの生成を避けるので、YAML かどうかを試す用途に向く。ただし**信頼できる入力を前提とした設計**と明記されており、外部入力ではサイズ制限と検証を利用側で行う必要がある。

---

## 7. TypeScript 7.1 RC

**リンク:** [Announcing TypeScript 7.1 RC](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-rc/)（2026-12-04）

> 651 では「安定版はクリスマス前の見込み」と紹介された。その後 [7.1 正式版](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/)が出ており、npm の `latest` は 7.1.2（12 月 17 日公開）。以下のコードも 7.1.2 で確認した。

### ① 目的・問題意識

ネイティブ実装に移った 7.0 では、リンターやフレームワークのツールが頼ってきた**コンパイラ API が欠けていた**。7.1 の最大の進展は、その API を新しい形で提供したことにある。

### ② 具体的な技術詳細

#### 7-1. 新しいコンパイラ API

`typescript/sync`、`typescript/async`、`typescript/ast`、`typescript/fs`、実験的な `typescript/wasm` などに分かれた。

```ts
// sample.ts
const n: number = "oops";
export const x = n;
```

```js
// check.mjs（実行確認済み）
import { API } from 'typescript/sync';
import path from 'node:path';

const api = new API();
try {
  const program = api.createProgram(
    [path.resolve('sample.ts')],
    { strict: true, noEmit: true },
  );
  for (const d of program.getSemanticDiagnostics()) {
    console.log(`TS${d.code} (line ${d.startPosition.line + 1}): ${d.text}`);
  }
} finally {
  api.close();
}
// TS2322 (line 1): Type 'string' is not assignable to type 'number'.
```

API は「スナップショット」を単位に差分更新する設計。ファイル監視は内蔵されず、変更は利用側から通知する。`createProgram` は `tsconfig.json` を自動では読まない。

#### 7-2. Content Mappers

`.vue` や `.mdx` のような非 TypeScript ファイルを仮想的な TypeScript に変換し、位置情報を元ファイルへ対応付ける拡張点。

```jsonc
// tsconfig.json
{
  "compilerOptions": { "strict": true },
  "contentMappers": [
    { "package": "@vue/content-mapper", "extensions": [".vue"] }
  ]
}
```

```bash
npx tsc --runExternalCode
```

マッパーは外部コードなので `--runExternalCode` による明示的な許可が必要。上の `@vue/content-mapper` は公式記事の説明用の名前で、RC 時点では npm に未公開だった。

#### 7-3. ambient module 宣言での import 属性

```ts
// text.d.ts
declare module '*.txt' with { type: 'text' } {
  const content: string;
  export default content;
}
```

```ts
// main.ts
import ok from './a.txt' with { type: 'text' }; // OK: string 型
import ng from './a.txt';                       // エラー TS2307
```

属性の付け忘れを型検査で検出できる（実行確認済み）。

#### 7-4. その他

- `--target es2026` / `--lib es2026` が安定オプションに
- `.wasm` 向けの source phase imports（`import source mod from './x.wasm'`）で、コンパイル済みの `WebAssembly.Module` を直接得られる
- `--disableDynamicImportExtensionRewriting`: 動的 import の拡張子書き換え用ヘルパーの出力を止める
- 実験的な WASM ビルド `@typescript/typescript-wasip1-wasm`

### ③ なぜ効果的か

- 公式の案内では、プロジェクトのビルドが 7.0 比で約 25% 高速、メモリも約 25% 減。mui-docs の `--noEmit` は 19.1 秒から 8.77 秒になったと報じられている（二次情報）
- Content Mappers により、フレームワークごとに `tsc` を包む独自ツールを保守する負担が減りうる。`tsc` とエディターで同じ仕組みを共有できる

---

## 8. Fastify 6 リリース候補

**リンク:** [V6 Planning #6834](https://github.com/fastify/fastify/issues/6834) / [v6.0.0-rc.0](https://github.com/fastify/fastify/releases/tag/v6.0.0-rc.0)

### ① 目的・問題意識

新機能よりも、古い Node と非推奨 API を整理する「大掃除」のメジャー版。651 では「RC は翌週月曜の見込み、**Node 24 以上が必須**」と紹介され、依存パッケージが Node 20/22 のサポートを一斉に落とし始めた。実際の `6.0.0-rc.0` は 12 月 23 日に npm へ公開された。安定版の `latest` はまだ 5.12.10。

### ② 具体的な技術詳細

RC 同梱の移行ガイドに載っているのは、content スキーマのキー正規化である。

```js
// v6: 小文字の type/subtype で書く（ガイドの例を補完したもの・未実行）
import Fastify from 'fastify';

const fastify = Fastify();
const bodySchema = {
  type: 'object',
  required: ['name'],
  properties: { name: { type: 'string' } },
};
const responseSchema = {
  type: 'object',
  properties: { hello: { type: 'string' } },
};

fastify.post('/', {
  schema: {
    body: {
      content: { 'application/json': { schema: bodySchema } },
    },
    response: {
      200: { content: { 'application/json': { schema: responseSchema } } },
    },
  },
}, async (request) => ({ hello: request.body.name }));

await fastify.listen({ port: 3000 });
```

- `Application/JSON` や `application/json; charset=utf-8` は `application/json` に正規化される
- `json` のような不正なキー、大文字小文字違いの重複、body の `*/*` は**起動時に** `FST_ERR_SCH_CONTENT_INVALID_MEDIA_TYPE` で失敗する。response の `*/*` は引き続き使える

リリースノートなどの検索抜粋で確認した、その他の変更:

- `serializerOpts` は `schemaController.serializerOptions` へ移動
- `routerOptions.compile` が既定で有効
- スキーマにない body の Content-Type は拒否
- 2xx に該当するレスポンススキーマがない場合は安全側に倒して失敗

### ③ なぜ効果的か

v5 までは、表記揺れのあるキーが実行時の Content-Type と一致せず、**body 検証が黙って飛ばされる**ことがあった。起動時エラーにすれば、設定ミスが本番で検証漏れになる前に見つかる。

---

## 9. アップグレード後の `socket hang up`（プロキシ経由の HTTPS）

**リンク:** [nodejs/node Issue #68144](https://github.com/nodejs/node/issues/68144)

### ① 目的・問題意識

2 章のセキュリティ更新（26.15.0 / 24.24.0 / 22.24.0）を適用した後、外向きの HTTPS リクエストが時々 `socket hang up` になるという報告。CONNECT プロキシ用エージェントのように、**接続済みソケットの上に TLS を張る**構成で起きる。

### ② 具体的な技術詳細

1. [PR #67606](https://github.com/nodejs/node/pull/67606) で、リクエスト送信直前に「ソケットに未読データがあれば失敗させる」検査が加わった（使い回したソケットに残る不正なデータへの対策）
2. この検査が、使い回しではない**新規の**ソケットにも働く
3. 既存の接続に載せた TLS ソケットは `connecting` が `false` なので、検査を抜ける条件にも当たらない
4. 検査は OS レベルで生のバイトを覗くため、TLS 層がこれから読む **ServerHello などのハンドシェイクのバイト**を「残ったデータ」と誤認する
5. リクエストは送信されないまま `socket hang up` になる

よく使われている緩和策は、ハンドシェイク完了後にソケットを渡すこと。

```js
// tunnel-agent.mjs（v22.24.0 で動作確認済み。不具合自体の再現はできていない）
import http from 'node:http';
import https from 'node:https';
import tls from 'node:tls';

export class TunnelAgent extends https.Agent {
  constructor({ proxyHost, proxyPort, ...options }) {
    super(options);
    this.proxy = { host: proxyHost, port: proxyPort };
  }

  createConnection(options, callback) {
    const target = `${options.host}:${options.port ?? 443}`;
    const connect = http.request({
      ...this.proxy, method: 'CONNECT', path: target, agent: false,
    });
    connect.once('error', callback);
    connect.once('connect', (res, socket) => {
      if (res.statusCode !== 200) {
        socket.destroy();
        callback(new Error(`Proxy CONNECT failed: ${res.statusCode}`));
        return;
      }
      const secure = tls.connect({
        ...options, socket, servername: options.servername ?? options.host,
      });
      secure.once('error', callback);
      secure.once('secureConnect', () => {
        secure.off('error', callback);
        callback(null, secure); // ハンドシェイク完了後に渡す
      });
    });
    connect.end();
  }
}
```

### ③ なぜ効果的か / 限界

- 完了まで待てば、ServerHello を残データと誤認されなくなる
- ただし**完全ではない**。TLS 1.3 のサーバーはハンドシェイク直後に `NewSessionTicket` を送ることがあり、それが別に届くと同じ誤検知が起きる
- 本来の修正は「検査を使い回しソケットに限る」こと。[PR #68513](https://github.com/nodejs/node/pull/68513) が出ているが、確認時点でマージやリリースの情報は見つからなかった。26.15.1 にも修正は入っていないと報告されている
- 手元の v22.24.0 で CONNECT プロキシを立てて試したが、`socket hang up` は再現しなかった。タイミングに依存する不具合とみられる
- 影響を避けるために旧版へ戻すと 2 章の脆弱性が再び有効になるため、**ダウングレードより緩和策を優先**したい

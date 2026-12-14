# Node Weekly Issue 651 まとめ (December 10, 2026)

> 出典: [Node Weekly Issue 651 — "A proposal that could double Node HTTP server throughput"](https://nodeweekly.com/issues/651)
>
> **取得上の注意:** nodeweekly.com はこの実行環境のネットワーク設定でブロックされ（プロキシ 403）、WebSearch でも Issue 本文（各記事の見出し・リンク一覧）は取得できなかった。
> 最新号の判定は WebSearch で見つかったアーカイブ一覧（[front-end-rss の Node-Weekly.md](https://raw.githubusercontent.com/ChanceYu/front-end-rss/master/details/Node-Weekly.md)）による。#651（2026-12-10、見出し "A proposal that could double Node HTTP server throughput"）が最大番号だった。
> 以下は、この号の対象期間（2026年12月3日〜10日）に Node.js 本体で起きた主要トピックを、一次情報（GitHub の PR と nodejs.org）から確認してまとめたもの。号に掲載されたと推定される記事であり、Node Weekly の実際の掲載リストとは一致しない可能性がある。

---

## 1. 新しい HTTP サーバー API の提案 — Fetch Server API（`http.fetchServer` / `serve()`）

**原文リンク:** [nodejs/node PR #67447 "http: add experimental Fetch Server API prototype"（jasnell）](https://github.com/nodejs/node/pull/67447) / [proposal-fetch-server（仕様リポジトリ）](https://github.com/jasnell/proposal-fetch-server) / [仕様ページ](https://proposal-fetch-server.jasnell.me/)

> 号の見出し「HTTP サーバーのスループットを倍にしうる提案」に最も近い同時期の HTTP サーバー提案はこれである。ただし PR 内のベンチマーク（後述）では、現時点の速度は `node:http` を下回っており、「2倍」を示す数値は PR にも仕様 README にも見当たらなかった。

### ① 目的・問題意識

- 現在の JS ランタイム（Node / Deno / Bun / Cloudflare Workers など）は、サーバー側でも Fetch の `Request` / `Response` を使っている。しかしハンドラのシグネチャ、WebSocket アップグレード、ライフサイクル管理などはランタイムごとにバラバラである。
- Fetch はもともとクライアント用 API なので、サーバーに必要な次の機能をモデル化していない。
  - トレイラー（trailers）
  - 1xx 情報レスポンス（103 Early Hints など）
  - Extended CONNECT（WebSocket over HTTP/2・HTTP/3、WebTransport）
  - HTTP Datagrams / Capsule Protocol（RFC 9297）
  - 優先度（RFC 9218）
- jasnell は PR で「WHATWG fetch ベースは遅すぎ、最適化の余地がない」と述べている。そこでサーバー専用の型を定義し、実装側が最適化できる余地を残すことを狙っている。
- HTTP のバージョンに依存しない（HTTP/1.1・HTTP/2・HTTP/3 を同じモデルで扱う）API を目指す。WinterTC（ECMA TC55）での標準化を想定し、Node 固有の API にしない方針である。

### ② 技術詳細とコード

#### 設計原則（P1〜P6）

| 原則 | 内容 |
|---|---|
| P1 サーバー用メッセージ型 | ハンドラは `ServerRequest` を受け取り、`ServerResponse` を返す |
| P2 メッセージと環境の分離 | 接続メタデータ・ライフサイクル・機能（capabilities）は `ServerContext` に置き、リクエストには載せない |
| P3 全 HTTP バージョン共通モデル | ハンドラは HTTP/1.1・2・3 のどれで来たかを意識しなくてよい |
| P4 段階的導入 | `ctx.request` を読んで `ServerResponse` を返すだけのハンドラは、それ以上の知識が不要 |
| P5 可搬性 | ハンドラオブジェクトが移植の単位。宣言的な `export default` と命令的な `serve()` の両方で動く |
| P6 拡張性 | Extended CONNECT の `:protocol` 値を増やすことで新しいプロトコルを載せられる |

#### Fetch の `Request` / `Response` との違い

- `ServerRequest` / `ServerResponse` / `ServerHeaders` は Fetch と同じ形・振る舞いを踏襲するが、Fetch のインターフェースには依存しない。
- クライアント専用の状態（`mode`, `credentials`, `cache`, `redirect`）を持たない。
- ブラウザのヘッダー制限（禁止ヘッダー）がない。
- ボディは「`Uint8Array` のバッチ」を返す async iterable である（Iterable Streams API）。チャンクを1つずつではなく配列単位で受け取るので、イテレーションのオーバーヘッドが小さい。レスポンスボディには `ReadableStream` も渡せる。

#### 仕様 README のサンプル（完全版）

```js
export default {
  [Symbol.for('wintertc.server.protocol')]: 1,

  async fetch(ctx) {
    const { request } = ctx;
    const url = new URL(request.url);

    // Send 103 Early Hints
    if (url.pathname === '/') {
      ctx.sendInformational(103, {
        "Link": '</style.css>; rel=preload; as=style'
      });
    }

    // Read the body: a ServerRequest is an async iterable of Uint8Array batches
    if (request.method === 'POST' && url.pathname === '/upload') {
      let size = 0;
      for await (const chunks of request) {
        for (const chunk of chunks) size += chunk.byteLength;
      }
      return ServerResponse.json({ received: size });
    }

    // Background work after response
    ctx.waitUntil(logRequest(request));

    return new ServerResponse("Hello!");
  },

  async connect(ctx) {
    switch (ctx.connectProtocol) {
      case 'websocket': {
        const ws = ctx.upgradeWebSocket();
        ws.addEventListener('message', e => ws.send(`Echo: ${e.data}`));
        return;
      }
      case 'webtransport': {
        const session = await ctx.upgradeWebTransport();
        for await (const stream of session.incomingBidirectionalStreams) {
          handleBidiStream(stream);
        }
        return;
      }
      default:
        return new ServerResponse(null, { status: 501 });
    }
  },
};
```

サンプルの読み方:
- `[Symbol.for('wintertc.server.protocol')]: 1` — このオブジェクトが Fetch Server プロトコル v1 のハンドラであることをランタイムに宣言する。
- `fetch(ctx)` — 通常の HTTP リクエストを処理する。
  - `ctx.sendInformational(103, …)` で本レスポンスの前に Early Hints を送り、ブラウザに CSS をプリロードさせる。
  - アップロードは `for await` でバッチごとに読み、バイト数だけを数える（全体をメモリに溜めない）。
  - `ctx.waitUntil()` はレスポンス送信後もバックグラウンド処理（ログ送信など）を継続させる。
- `connect(ctx)` — CONNECT / Extended CONNECT を処理する。`ctx.connectProtocol` で WebSocket と WebTransport を振り分け、非対応なら 501 を返す。

#### 準拠レイヤー

- **Core（MUST）:** `ServerContext`, `ServerRequest`, `ServerResponse`, `ServerHeaders`, `ConnectContext`、ハンドラオブジェクトのパターン、コールバックのシグネチャ
- **Infrastructure（MAY）:** `serve()`, `Server`, `Listener`, `Closeable`、オプション辞書

サーバーをプラットフォームが所有する環境（Workers など）は Core だけ実装すればよい。自前でサーバーを立てるアプリ（Node など）は両方を使う。

#### Node での実装（PR #67447）

- `http.fetchServer` として公開され、`--experimental-http-serve` フラグが必要。
- 実装される API: `serve()`, `Server`, `Listener`, `ServerResponse`, `ServerHeaders`, `ServerRequest`, `ServerContext`, `ConnectContext`, `error()` ハンドラ, `deny()`, `waitUntil()`, `completed`, `upgradeWebSocket()` / `upgradeWebSocketStream()`（HTTP/1.1 Upgrade と HTTP/2 Extended CONNECT）, CONNECT トンネル, capsule。
- HTTP/3・QUIC・WebTransport・HTTP/3 Datagram は現状 `NotSupportedError` を投げる。
- 作者自身が「極めて実験的で流動的」「実装は一時的なもの」と明記している。

#### コミットログのベンチマーク（小さいレスポンス）

| 指標 | 改善前 | 改善後 | 参考: `node:http` |
|---|---|---|---|
| HTTP/1.1 req/s | 約 69k | 約 93k（llhttp を直接駆動するパーサー変更後） | 約 99k |
| HTTP/1.1 ユーザー CPU / req | 7.9 µs | 4.8 µs → 4.3 µs（バッファプール）→ 3.9 µs（URL 処理改善） | — |
| HTTP/2 req/s | 約 72k | 約 81k（stream 処理の改善） | — |
| HTTP/2 ユーザー CPU / req | 17.3 µs | 15.1 µs → 14.8 µs | — |

#### レビューでの議論

- **pimterry（変更要求）:** コアに入れるべきか、undici か独立パッケージにすべきかを問うた。独自の WebSocket サーバー（`ws` で足りるのでは）や、2つ目の HTTP/1 実装を持つことにも疑問を出した。既存の内部実装を再利用する、より小さな H1/H2 統一 API から始めるよう提案している。
- **jasnell:** `node:http` の上にすべてを載せると目的（オーバーヘッドの除去）が損なわれると反論した。今議論すべきは API の形であり、実装詳細はプレースホルダーだとしている。
- **marco-ippolito:** undici 側で持つ案を支持した。
- capsule パーサーは別 PR [#68256 "capsules: implement capsule protocol"](https://github.com/nodejs/node/pull/68256) に切り出されつつある。

### ③ なぜ効果的か

- `IncomingMessage` / `ServerResponse`（Node の Stream ベース）や Fetch の `Request` / `Response` を経由しないので、リクエストごとのオブジェクト生成・ヘッダーの正規化・ストリーム変換のコストを削れる余地がある。コミットログでも、パーサー直結だけで HTTP/1.1 のスループットが 69k から 93k req/s（約 35% 増）、リクエストあたりの CPU が半分以下（7.9→3.9 µs）になっている。
- ボディをバッチ化した async iterable にすると、チャンクごとの Promise 解決回数が減り、スループットに効く。
- HTTP/1.1・2・3 を同じモデルで扱えるので、ハンドラを書き直さずにプロトコルを切り替えられる。
- WinterTC で標準化されれば、同じハンドラが Node・Deno・Bun・Workers で動くようになる。

---

## 2. Node.js 2026年12月9日のセキュリティリリース（17件の脆弱性修正）

**原文リンク:** [Node.js — Wednesday, December 9, 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)

### ① 目的・問題意識

- 26.x / 24.x / 22.x のすべてに影響し、最高深刻度は HIGH。EOL バージョンは常に影響を受ける扱いになる。
- 17件のうち多くは、過去の CVE に対する「不完全な修正」をもう一度直すもの。7週間で3回目のセキュリティリリースにあたる。
- 修正版: **v26.15.0 / v24.24.0 / v22.24.0**。llhttp・OpenSSL・undici・zstd も更新された（undici は 8.14.1 / 7.30.4 / 6.29.2 を同梱）。

### ② 技術詳細

#### HIGH（4件）

| CVE | 内容 | 仕組み |
|---|---|---|
| CVE-2026-143941 | HTTP/2 `respondWithFD()` の use-after-free（リモートからのクラッシュ） | 実行中の libuv read が `FileHandle` を生ポインタでしか参照していない。読み込み中にクライアントが `RST_STREAM` を送ると、JS ラッパーが到達不能になって GC で解放され、`uv_fs_t` も解放される。read 完了時に解放済みメモリを参照して segfault する。認証なし・デフォルト設定で、TLS でも平文 HTTP/2 でも発生する。 |
| CVE-2026-143942 | TLS 再ネゴシエーション後も `authorized: true` が残る | `requestCert` + `ca` + `rejectUnauthorized: false` で `socket.authorized` と識別情報を見て認証するサーバーが対象。最初に正規証明書で認証し、再ネゴシエーションで信頼されない別人の証明書を出すと、その別人として扱われてしまう。 |
| CVE-2026-143943 | 角括弧付き IPv6（`[::1]`）で IP SAN の照合がスキップされる | `net.isIP('[::1]')` が IP と判定しないため、DNS SAN として照合される。`new URL().hostname` は角括弧付きの形を返すので、それをそのまま `https.request()` / `tls.connect()` に渡すクライアントが影響を受ける。CVE-2026-106072 の不完全修正。 |
| CVE-2026-143948 | PEM 公開鍵でイベントループがブロックされる | `PUBLIC KEY` などの PEM に `Proc-Type: 4,ENCRYPTED` / `DEK-Info` ヘッダーが付いていると、OpenSSL が `PEM_def_callback()` で stdin/TTY からパスフレーズを同期的に読もうとして固まる。`crypto.createPublicKey()`, `crypto.verify()`, `publicEncrypt/Decrypt()`, `crypto.encapsulate()` などが該当する。`try/catch` では防げず、小さなリクエスト1つでプロセスがハングする。 |

攻撃に使われる PEM の形（概念図）:

```text
-----BEGIN PUBLIC KEY-----
Proc-Type: 4,ENCRYPTED
DEK-Info: AES-128-CBC,0123456789ABCDEF0123456789ABCDEF

MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...
-----END PUBLIC KEY-----
```

```js
// 修正前は、ユーザーから受け取った PEM をそのまま渡すとここでプロセス全体が停止しうる
const key = crypto.createPublicKey(untrustedPem); // stdin のパスフレーズ入力待ちでブロック
```

#### MEDIUM（12件）の要点

- **HTTP/2:**
  - CVE-2026-143884: GOAWAY 後のプロトコルエラーが報告されず、セッションとソケットがリークする。
  - CVE-2026-143936: `maxSessionMemory` をすり抜けて小さな DATA フレームを大量に溜めさせ、メモリを枯渇させられる（26/24 のみ）。
- **TLS / mTLS:**
  - CVE-2026-143937: PSK チケットが認証領域をまたいで再開できる。
  - CVE-2026-143938: `server.addContext(host, { ca: [] })` がデフォルト CA を継承してしまう。
  - CVE-2026-143940: CRL だけを持つ SNI コンテキストで CRL が無視される。
  - CVE-2026-144277: `rejectUnauthorized: false` で作ったセッションを再開すると、ホスト名検証がスキップされる。
  - CVE-2026-143947: 外部セッションキャッシュ経由で、別テナントの SNI に対して認証済みとして再開できる。
- **HTTPS エージェント:** CVE-2026-144276。`http.request({ protocol: 'https:', agent, checkServerIdentity })` の形だと、keep-alive ソケットの再利用時にピン留め用のコールバックが実行されない。
- **プロキシ:** CVE-2026-144275。`ERR_PROXY_INVALID_CONFIG` などのエラーメッセージに、プロキシの認証情報が伏せられずに出る（`/`・`?`・`#` を含むパスワード、`http:/` 形式など）。
- **Permission Model:**
  - CVE-2026-143946: Buffer パスを使った `fs.readFile` / `writeFile` に TOCTOU があり、許可範囲外のファイルを読み書きできる（26 のみ）。
  - CVE-2026-123873（LOW）: `v8.setHeapSnapshotNearHeapLimit()` が `--allow-fs-write` の範囲外に書き込める。
- **net:** CVE-2026-143949。`worker.postMessage(..., [server])` でサーバーを Worker に転送すると、`blockList` が失われる。
- **HTTPS / HTTP/2 サーバー:** CVE-2026-144283。`secureConnection` リスナーで `socket.destroy()` しても、同じ read で届いたリクエストはハンドラに渡されてしまう。

### ③ なぜ重要か / 対応

- 特に CVE-2026-143941 と 143948 は、認証なしでリモートからプロセスを落とす・止めることができるので最優先で対応する。
- `server.addContext()`、`pskCallback`、外部セッションキャッシュ、`rejectUnauthorized: false` を使う mTLS 構成は、アップグレード後に設定を見直す。
- プロキシ利用環境では、過去のログに認証情報が出ていないか確認する。
- 公式 Docker イメージはリリース時点で 24.24.0 タグが遅れていたという報告がある。イメージのタグを確認すること。

---

## 3. 実験的な `node:formats/yaml` モジュールがマージされた

**原文リンク:** [nodejs/node PR #67157 "lib: add experimental node:formats/yaml module"](https://github.com/nodejs/node/pull/67157)（2026-12-09 マージ、`semver-minor` / `notable-change`）

### ① 目的・問題意識

- Node の設定ファイル（`.noderc` / `--experimental-config-file`）の議論（#53787）で、コアに YAML パーサーがないために JSON しか選べなかった。
- `js-yaml` や `yaml` パッケージに頼らず、標準で YAML を読めるようにする。

### ② 技術詳細とコード

最初の提案は `node:yaml` だったが、のちに `node:formats/yaml` に移動した（今後 TOML など他のフォーマットを追加することを見越した命名）。

```js
const yaml = require('node:yaml'); // 最終的なモジュール名は node:formats/yaml
yaml.parse('name: app\nports: [8080, 8443]\n');
// { name: 'app', ports: [ 8080, 8443 ] }
```

- **Bun 互換:** `Bun.YAML.parse()` と同じ挙動なので、Bun 向けコードがそのまま動く。
  - 入力は文字列か、バイナリ（`ArrayBuffer`、TypedArray、`DataView`。UTF-8 としてデコード）。
  - ドキュメントが1つなら値を、複数ドキュメントのストリームなら配列を、空なら `null` を返す。
  - 不正な入力では、行と列を含む `SyntaxError`（`code: 'ERR_INVALID_YAML'`）を投げる。
  - アンカーとエイリアスは同一オブジェクトになる（循環参照もありうる）。
  - `!!str` / `!!int` などコアスキーマのタグを適用する。
- **YAML 1.2 コアスキーマ準拠:**
  - `%YAML 1.1` ディレクティブは受け付けるが、1.2 のルールで読む。`%YAML 2.x` は拒否する。
  - 1.1 互換モード（`yes`/`no` のブール値、8進数、タイムスタンプ、マージキー）はない。
- **テスト:** 公式 YAML Test Suite 402 ケースのうち 400 が通る。失敗する 2 件（2JQS, X38W）は重複キーで、1.2 の仕様どおり `Duplicate mapping key` を投げている。
- **ベンチマーク（332 KiB の入力）:**

| パーサー | 時間 |
|---|---|
| `node:yaml`（JS 実装） | 6.49 ms |
| rapidyaml（C++ アドオン） | 3.54 ms |
| yaml-rust2（Wasm） | 7.81 ms |
| `JSON.parse` | 1.26 ms |

- `yaml` パッケージを vendoring する案は、コード量が数倍になるうえ GitHub Actions 風のドキュメントで約 15 倍遅いため見送った。ネイティブ化しても 17 KiB の入力で約 0.2 ms しか縮まらないので、JS 実装のままにした（その後のコミットでは `igname` 依存と C++ バインディングが追加されている）。
- **今後の予定:**
  1. `yaml.stringify(value, replacer, space)` — [PR #68137](https://github.com/nodejs/node/pull/68137)
  2. `import data from './config.yaml' with { type: 'yaml' }`
  3. `--experimental-config-file` での YAML サポート
  4. フラグなしでの提供
- 関連: `--without-yaml` configure フラグ（[PR #68254](https://github.com/nodejs/node/pull/68254)）。

### ③ なぜ効果的か

- 依存パッケージなしで設定ファイルや CI 定義（GitHub Actions の YAML など）を読めるので、サプライチェーンのリスクとインストールサイズを減らせる。
- Bun と同じ API なので、ランタイム間でコードを移植しやすい。
- YAML 1.2 に厳密に従うことで、1.1 の暗黙の型変換（`no` が `false` になる「ノルウェー問題」など）を避けられる。

---

## 4. 実験的なグリーンスレッド（`node:green_threads`）の PR

**原文リンク:** [nodejs/node PR #67288 "src: experimental green threads implementation"（jasnell）](https://github.com/nodejs/node/pull/67288)

### ① 目的・問題意識

- プラグイン、テナントごとのハンドラ、ユーザーが投稿したスクリプトなど、「小さく信頼できないコード」を大量に、安く隔離して動かしたい。
- Worker は1インスタンスあたり約 6 MB で起動も重い。`vm` はセキュリティ境界にならない。

### ② 技術詳細とコード

- グリーンスレッドごとに独立した V8 isolate を持ち、Node API は使えない。ホストが渡したもの（メッセージ、RPC、モジュールの exports）しか使えない。
- 少数の OS スレッドプールで共有して実行する。デフォルトは `availableParallelism()`（上限 8）で、`NODE_GREEN_THREADS_POOL_SIZE` で最大 1024 まで増やせる。
- `resourceLimits: { maxTaskCpuTimeMs, maxMemoryMb }` でテナントごとに CPU 時間とメモリを制限できる。`setWarmPoolSize(n)` で isolate を事前に作っておける。バイナリ内蔵のスナップショットから起動するので速い。
- Permission Model では `--allow-green-threads` で許可する。
- Web 互換 API（EventTarget, AbortController, MessageChannel, BroadcastChannel など）が使える。`SharedArrayBuffer` は共有されるが、`Atomics.wait()` は投げる。

```js
const { GreenThread } = require('node:green_threads');

const greenThread = new GreenThread(`
  onmessage = ({ data }) => postMessage(data * 2);
`);
greenThread.on('message', (value) => {
  console.log(value);  // Prints: 42
  greenThread.terminate();
});
greenThread.postMessage(21);
```

プラグインホストの例（PR からの抜粋。Worker で書くと 155 行、グリーンスレッドでは 43 行）:

```js
const plugin = new GreenThread(source, {
  type: 'module',
  filename: `file:///plugins/${name}/index.js`,
  modules: plugins.shared,
  env: {
    async config(key) { return plugins.config[key]; },
    log(...args) { console.log(`[${name}]`, ...args); },
  },
  resourceLimits: { maxTaskCpuTimeMs: 100, maxMemoryMb: 32 },
});
const { transform } = await plugin.exports;
console.log(await transform('hello world'));
```

**ベンチマーク（1000 テナント、50,000 リクエスト）:**

| 方式 | req/s | 全起動完了 | PSS 合計 |
|---|---|---|---|
| グリーンスレッド | 201,834 | 271 ms | 1,415 MB |
| Worker | 157,475 | 1,025 ms | 6,216 MB |

**アイドル状態 1000 インスタンス:**

| 方式 | 起動数/秒 | 1インスタンスあたり PSS |
|---|---|---|
| グリーンスレッド | 3,739 | 1.36 MB |
| グリーンスレッド（ウォームプール） | 80,778 | 1.38 MB |
| Worker | 977 | 6.17 MB |

- **暴走テナント:** グリーンスレッドは `maxTaskCpuTimeMs` で 52 ms 後に停止した（Worker はタイマー + `terminate()` で 65 ms）。その間、他のテナントは 46,332 リクエスト（Worker では 36,135）を処理できた。
- **Worker + `vm` プールとの比較:**
  - 密度（vm は約 0.25 MB/テナント）と起動速度では vm が優る。
  - 呼び出しごとに `timeout` を付けると、vm はスループットが約半分（80,415 req/s）に落ちる。
  - マイクロタスクの無限ループやヒープ枯渇が起きると、vm では同じ Worker 上の 13 テナントが巻き添えになる。グリーンスレッドでは問題のテナントだけが落ちる。

**注意点:**
- V8 のバグで、一部の JIT 済みループは終了要求を無視する。そうした isolate は放棄され、メモリが解放されない。
- RPC やメッセージのレート制限はない。
- 同じプロセス・アドレス空間なので、タイミングサイドチャネルは防げない（`SharedArrayBuffer` が高精度タイマーになる）。

レビューでは mcollina が「良い第一歩」として承認している。

### ③ なぜ効果的か

- isolate 単位の隔離で、Worker の約 1/4.5 のメモリで同等以上のスループットが出る。同時に、テナント単位で CPU とメモリの暴走を止められる。
- Node API を持たない capability ベースの設計なので、ホストが明示的に渡した機能しか使えず、権限の最小化が自然にできる。

---

## 5. その他、この週に動いた Node.js コアの変更

| 項目 | リンク | 要点 |
|---|---|---|
| inspector で組み込み `http` のリクエストボディを表示 | [PR #64369](https://github.com/nodejs/node/pull/64369)（12/9 マージ） | Chrome DevTools の Network タブで、`node:http` のリクエストボディを確認できるようになる |
| HTTP の 1xx 情報レスポンスを先に送る | [PR #67959](https://github.com/nodejs/node/pull/67959) | キューに溜まった 103 Early Hints などを本レスポンスより先に送出する |
| HTTP ベンチマークにレイテンシのパーセンタイルを追加 | [PR #67001](https://github.com/nodejs/node/pull/67001) | スループットだけでなく p50 / p99 も計測し、HTTP 最適化の評価に使う |
| `Buffer.poolSize` の増加でメモリ保持量が増える問題 | [Issue #67235](https://github.com/nodejs/node/issues/67235) | 24.18.0 でのデフォルト値引き上げ（#63597）が、長時間稼働する HTTP サーバーの定常メモリを押し上げると報告されている |
| capsule プロトコルの実装 | [PR #68256](https://github.com/nodejs/node/pull/68256) | RFC 9297。Fetch Server API の Datagram / トンネルの基盤になる |
| samccone による性能改善 PR 群（12/12） | [#68200](https://github.com/nodejs/node/pull/68200), [#68202](https://github.com/nodejs/node/pull/68202), [#68204](https://github.com/nodejs/node/pull/68204) | WebCrypto の小さな処理のインライン化、zlib の小さなチャンクをスレッドプールに投げず同期処理、Blob 読み込み時のコピー削減 |

---

### 参考ソース

- [Node Weekly Archive](https://nodeweekly.com/issues)
- [front-end-rss: Node-Weekly.md（号一覧）](https://raw.githubusercontent.com/ChanceYu/front-end-rss/master/details/Node-Weekly.md)
- [nodejs/node PR #67447](https://github.com/nodejs/node/pull/67447)
- [jasnell/proposal-fetch-server](https://github.com/jasnell/proposal-fetch-server)
- [Node.js December 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)
- [nodejs/node PR #67157](https://github.com/nodejs/node/pull/67157)
- [nodejs/node PR #67288](https://github.com/nodejs/node/pull/67288)

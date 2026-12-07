# Node Weekly Issue 650 まとめ (2026-12-03)

> 出典: [Node Weekly Issue 650](https://nodeweekly.com/issues/650) — 見出し「Why Node's event loop monitor can miss a 3-second stall」
>
> **取得状況について:** 最新号は WebSearch とアーカイブミラー（[front-end-rss](https://raw.githubusercontent.com/ChanceYu/front-end-rss/master/details/Node-Weekly.md)）で **#650（2026-12-03）** と確認した。
> ただし今回のクラウド実行環境では nodeweekly.com の名前解決がネットワーク許可リストで遮断され（`ENOTFOUND`）、
> 検索結果にも号の本文が含まれなかった。そのため **#650 の見出し以外の記事リストは取得できていない**。
> 本ファイルでは見出しテーマを、GitHub 上の一次ソース（nodejs/node の Issue/PR とソースコード）から詳しく再構成した。
> 号全体の網羅には、環境のネットワーク設定で `nodeweekly.com` を許可する必要がある。

---

## 1. Node のイベントループ監視（`monitorEventLoopDelay`）が 3 秒の停止を見落とす理由

**関連一次ソース:**
- [nodejs/node#67978 — (perf_hooks) monitorEventLoopDelay stats are skewed towards small measurements over time (reopened)](https://github.com/nodejs/node/issues/67978)（2026-12-02 起票、Node v26.13.1）
- [nodejs/node#34661 — 元の報告（2020年）](https://github.com/nodejs/node/issues/34661)
- [nodejs/node#67649 — Event Loop Additional Metrics to make event-loop stalls more visible](https://github.com/nodejs/node/issues/67649)（2026-11-20 起票）
- [nodejs/node#66115 — perf_hooks: add options to monitorEventLoopDelay()](https://github.com/nodejs/node/pull/66115)（Node 26.11.0 で出荷）
- [src/histogram-inl.h](https://github.com/nodejs/node/blob/main/src/histogram-inl.h)

### ① 目的・問題意識

`perf_hooks.monitorEventLoopDelay()` は、`resolution` ミリ秒ごとにタイマーを発火させ、
「予定より何ナノ秒遅れて発火したか」を HdrHistogram に記録する、Node 標準の「イベントループ遅延（ELD）」計測 API である。
多くの APM／ダッシュボードはこの p50/p99 を「イベントループが詰まっていないか」の主指標にしている。

ところが **同期処理でループが止まっている間はサンプリング用タイマー自体が発火できない**。
3 秒止まっても記録されるのは「3 秒遅れたサンプル 1 個」だけで、本来その 3 秒間に取られるはずだった
（resolution=10ms なら）約 300 個のサンプルは**存在しなかったことになる**。
その結果、パーセンタイルは平常時の大量の小さいサンプルに支配され、p99 は数 ms のまま —
**「3 秒止まったのに p99 は正常」** という状況が起きる。これが今号見出しの問題。

この現象は負荷試験の世界で Gil Tene が名付けた **Coordinated Omission（協調的欠落）** と同じ構造で、
#67978 の起票者もそう指摘している。

### ② 具体的な技術詳細・コード

#### 再現コード（#34661 に掲載されたもの・完全版）

```js
import { monitorEventLoopDelay } from 'perf_hooks';

const resolution = 50;
const eventLoopDelayReportFreqInMs = 60000;

const doSomeSyncWorkFor30s = () => {
    setTimeout(() => {
        const s = Date.now();
        while (true) {
            const arr = new Array(1000);
            arr.fill('hello');
            if (Date.now() - s > 30000) {
                break;
            }
        }
    }, 150);
};

export const startEventLoopDelayMonitor = () => {
    const monitorHistogram = monitorEventLoopDelay({ resolution });
    monitorHistogram.enable();

    setInterval(() => {
        // Values are returned in nanoseconds. We transform them to milliseconds
        // We subtract the resolution from the values to get a more meaningful metric
        // However, sometimes the internal timer gets trigger in less time than the
        // "resolution" value. This is way during idle times we may get negative
        // "min" values
        const percentile25 = monitorHistogram.percentile(25) / 1000000 - resolution;
        const percentile50 = monitorHistogram.percentile(50) / 1000000 - resolution;
        const percentile75 = monitorHistogram.percentile(75) / 1000000 - resolution;
        const percentile95 = monitorHistogram.percentile(95) / 1000000 - resolution;
        const percentile99 = monitorHistogram.percentile(99) / 1000000 - resolution;
        const min = monitorHistogram.min / 1000000 - resolution;
        const max = monitorHistogram.max / 1000000 - resolution;
        const mean = monitorHistogram.mean / 1000000 - resolution;
        const stddev = monitorHistogram.stddev / 1000000;

        console.log({
            percentile25, percentile50, percentile75, percentile95,
            percentile99, min, max, mean, stddev
        });
    }, eventLoopDelayReportFreqInMs);
};

startEventLoopDelayMonitor();
doSomeSyncWorkFor30s();
```

**実際の出力（60 秒窓のうち約 30 秒ブロックしたのに）:**

```js
{
  percentile25: 0.3971829999999983,
  percentile50: 1.8717430000000022,
  percentile75: 3.477375000000002,
  percentile95: 5.050238999999998,
  percentile99: 5.115774999999999,
  min: 0.003968000000000416,
  max: 30014.771071,
  mean: 54.257005300869565,
  stddev: 1250.17883463233
}
```

`max` 以外は「健康そのもの」。30 秒ブロック中のサンプルは 1 個、残り 30 秒の正常サンプルは約 600 個なので、
停止サンプルの比率は 1/601 ≈ **0.17%** にすぎず、p99 にすら現れない。

**補正していた場合の想定値（起票者が NumPy で算出）:** ブロック中に「30000, 29950, … 50ms 遅れのサンプル」が
本来あったとして補うと:

```js
{
  percentile25: 1.8,
  percentile50: 25.9,
  percentile75: 15012.5,
  percentile95: 27002.5,
  percentile99: 29400.5,
  min: 1.8,
  max: 30000,
  mean: 7513.4,
  stddev: 9691.441089607537
}
```

p75 以上が十数秒〜30秒となり、「時間の半分はループが止まっていた」という実態がそのまま見える。

#### 見落としが起きる追加の要因（関連 Issue/PR で議論されているもの）

| 要因 | 内容 |
| --- | --- |
| Coordinated Omission | ブロック中はサンプルが取られず、欠落分が数に入らない（本題） |
| `enable()` / `reset()` 直後の盲点 | 最初のタイマー tick 前に起きた停止は記録されない。定期的に `reset()` する実装では、停止が窓の境界をまたぐと前の窓からも次の窓からも落ちうる |
| resolution のオフセット | 記録値は「resolution + 遅延」。`resolution` を引かずに見ると誤読する。逆に引くと負値（min）が出ることも |
| p99 しか見ない運用 | 停止は `max` にしか現れないため、ダッシュボードが p99 だけなら「見えない」 |

#### 提案されている修正：HdrHistogram の補正記録（#67978）

Node が vendoring している HdrHistogram（Gil Tene の Java 版を Michael Barker が C に移植）には、
Coordinated Omission 補正用の `hdr_record_corrected_value()` が元々ある。Node 側にもラッパーが既に存在する:

```cpp
// src/histogram-inl.h（要旨）
bool Histogram::Record(int64_t value) {
  // write lock
  bool recorded = hdr_record_value(histogram_.get(), value);
  if (!recorded) exceeds_++;
  else { /* snapshot 無効化 */ UpdateEwma(value); }
  return recorded;
}

bool Histogram::RecordCorrected(int64_t value, int64_t expected_interval) {
  // write lock
  bool recorded =
      hdr_record_corrected_value(histogram_.get(), value, expected_interval);
  ...
}
```

`hdr_record_corrected_value(h, value, expected_interval)` は、`value > expected_interval` のとき
`value - expected_interval`, `value - 2*expected_interval`, … と、欠落したはずのサンプルを自動で補完記録する。
#67978 の提案は **ELD モニタの記録を `Record` から `RecordCorrected(delay, resolution)` に切り替える** だけ、というもの。
（2026-12-02 時点で Backlog ラベル、メンテナ未回答。2020 年の #34661 は stale bot により「not planned」で自動クローズされていた）

2020 年時点で jasnell も以下 2 案を示していた:
- (a) 各サンプル時点で「スキップされたサンプル数」を記録する（例: resolution 10ms で 100ms かかったら 9 個欠落）— 逐次的に補正できる
- (b) 期待サンプル総数を計算し、クエリ時に調整する
- さらに「実サンプル数 / 期待サンプル数」の比率メトリクス追加

#### もう一つの提案：超過率メトリクス（#67649）

p99 は大量の短いタスクに埋もれ、`max` は「大惨事検出器」にしかならない、という問題意識から:

- `okIntervalCounter` / `exceededIntervalCounter` → **超過率 = exceeded / (ok + exceeded)**
- `exceededIntervalDelay` → 遅れたプローブが「どれだけ遅れたか」の分布

起票者のデモ（10ms 間隔サンプリング、CPU ブロッキング負荷を yield あり/なしで 3 パターン実行）の結果:

| 指標 | 値 |
| --- | --- |
| 標準 ELD p99 | 約 12 ms |
| `custom_eventloop_sample_ok` | 1884 |
| `custom_eventloop_sample_exceeded` | 1001 |
| 超過遅延 p99 | 約 4.9 s |
| 不健全サンプル比率 | 約 34.69% |

**標準 p99 = 12ms と、実態「3 分の 1 以上のサンプルが超過、超過時は約 5 秒遅れ」との乖離**がこの問題の核心をよく示す。

#### 今すぐ使える回避策（ユーザーランドでの補正モニタ例）

以下は上記議論（RecordCorrected 案と超過率案）をユーザーランドで実装したサンプル（筆者作成・説明用）:

```js
import { createHistogram, performance } from 'node:perf_hooks';

const RESOLUTION_MS = 10;
const hist = createHistogram({ lowest: 1, highest: 60_000, figures: 3 }); // ms 単位
let ok = 0, exceeded = 0;
let expected = performance.now() + RESOLUTION_MS;

function tick() {
  const now = performance.now();
  const delay = Math.max(0, now - expected);     // 予定時刻からの遅れ
  if (delay > RESOLUTION_MS) {
    exceeded++;
    // Coordinated Omission 補正: 欠落したはずのサンプルを補完
    for (let d = delay; d > 0; d -= RESOLUTION_MS) {
      hist.record(Math.max(1, Math.round(d)));
    }
  } else {
    ok++;
    hist.record(Math.max(1, Math.round(delay)));
  }
  expected = now + RESOLUTION_MS;
  setTimeout(tick, RESOLUTION_MS).unref();
}
setTimeout(tick, RESOLUTION_MS).unref();

setInterval(() => {
  console.log({
    p50: hist.percentile(50),
    p99: hist.percentile(99),
    max: hist.max,
    exceededRatio: exceeded / Math.max(1, ok + exceeded),
    elu: performance.eventLoopUtilization().utilization,
  });
  hist.reset(); ok = 0; exceeded = 0;
}, 60_000);
```

ポイント:
- `max` と **超過率** を必ず併せてアラート対象にする
- `performance.eventLoopUtilization()`（ELU）を併用する。jasnell の説明では「ELD はループがどれだけ速く回るか、ELU はその遅延中にどれだけ仕事をしているか」で、互いを補完する
- 外部プロセスからのヘルスチェックはループに依存するため、停止中は応答できない点にも注意（ループ非依存のウォッチドッグ／IPC ハートビートが有効）

#### 関連：PR #66115（Node 26.11.0）の `monitorEventLoopDelay()` 改善

- `createHistogram()` と同じ **`lowest` / `highest` / `figures`** オプションを受け付けるようになった（デフォルト値は不変、1 ヒストグラム最大 432 KiB）
- `resolution` を `int32_t` で保持していたため 2^31-1 ms を超える値がラップアラウンドしていたバグを修正（例: `resolution: 2 ** 32 + 1` で 1ms ごとにサンプリングされていた）
- `histogram.exceeds` は全ヒストグラム型で「記録可能最大値を超えた値の数」を数える、とドキュメントを修正。ELD ヒストグラムの「1 時間上限」も撤廃

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';
// Node 26.11+ : レンジ指定が可能に（単位はナノ秒）
const h = monitorEventLoopDelay({
  resolution: 10,
  lowest: 1,
  highest: 60e9,   // 60 秒
  figures: 3,
});
h.enable();
```

### ③ なぜ効果的か

- **計測の欠落を「数として」取り戻す** — 停止時間に比例した数のサンプルを補えば、パーセンタイルが「時間のうち何％が遅延していたか」を正しく反映し、利用者が実際に体験する遅延（1 秒 1 リクエストなら約半数が遅延）に近づく。
- **既存資産の活用** — HdrHistogram の補正関数も Node 側ラッパー `RecordCorrected` も既に存在するため、変更は小さく、計測コストもほぼ増えない。
- **多面的な指標** — p99 ／ max ／ 超過率 ／ ELU を組み合わせることで、「短い停止が頻発」「まれに長い停止」「CPU 飽和」を区別して検出できる。

---

## 2. 関連ニュース：Node.js 12 月セキュリティリリース予告

**リンク:** [Node.js — Wednesday, December 9, 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)（2026-12-02 更新）

- 対象: **26.x / 24.x / 22.x** の全アクティブリリースライン、2026-12-09（水）以降に公開
- 各ラインで修正される最高深刻度は **HIGH**
- CVE・詳細は公開時に告知。EOL バージョンは常に影響を受けるため、サポート中バージョンへの更新を推奨
- 告知は nodejs-sec メーリングリストで受け取れる

（#650 本文で取り上げられたかは未確認。発行直前に出た予告なので関連情報として掲載）

---

## 補足：直近号の見出し（アーカイブミラーより）

| # | 日付 | 見出し |
| --- | --- | --- |
| 650 | 2026-12-03 | Why Node's event loop monitor can miss a 3 second stall |
| 649 | 2026-11-26 | node:sqlite marked stable |
| 648 | 2026-11-19 | Time travel debugging for Node |
| 647 | 2026-11-12 | 22 Node, Bun and Deno stacks benchmarked |
| 646 | 2026-11-05 | Node 27's first alpha brings breaking changes |

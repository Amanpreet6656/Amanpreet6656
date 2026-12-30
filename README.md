# Amanpreet Singh

**Software Developer (C++17, TypeScript, JavaScript, Python) | Sirsa, India**  
[English](#english) | [日本語](#japanese)

---

<details open>
<summary><b>English</b></summary>

### Overview

I am a software developer focused on building reliable systems from first principles rather than relying on unnecessary abstractions. My work spans systems-level C++17, deterministic TypeScript developer tooling, and zero-framework, offline-capable web applications in Vanilla JavaScript. As a prospective international Computer Science student, I combine an interest in systems engineering, testing, and performance with ongoing study of the Japanese language and computational tools.

### Technical Stack

- **Primary Languages:** C++17, TypeScript, JavaScript (ES6+), HTML5, CSS3, Python 3
- **Tooling & Verification:** Node.js, pnpm, Vitest, ESLint, GNU Make, Git, GitHub Actions (multi-compiler, ASan / UBSan CI)
- **Web Platform & Libraries:** React, Vite, Web Storage API (`localStorage`), HTML5 Canvas 2D, Leaflet, GSAP / Anime.js, Tailwind CSS

### Featured Projects

- **[Faultline](https://github.com/Amanpreet6656/faultline):** Deterministic stateful API fuzzer and `ddmin` crash minimizer for OpenAPI 3.x specs (TypeScript monorepo, `pnpm`, Vitest, React/Vite console). Features a 64-bit `xoshiro256**` PRNG, producer-consumer dependency graphs, loopback safety guards, standalone Vitest regression exports, and automated daily benchmarks.
- **[Infer-C](https://github.com/Amanpreet6656/Infer-C):** Zero-dependency, header-only C++17 feed-forward neural network inference library for hosted edge CPUs (`Tensor`, `DenseLayer`, ReLU, Softmax) featuring `i-k-j` cache-conscious GEMM with 4-way K-unrolling, aliasing/overflow guards, numerical tolerance tests, and multi-compiler GitHub Actions CI (ASan / UBSan).
- **[HexCore](https://github.com/Amanpreet6656/HexCore):** A virtual 16-bit-register 4KB CPU, two-pass assembler, live hardware debugger, and 32x32 memory-mapped pixel display built in zero-dependency HTML, CSS, and Vanilla JavaScript — complete with Matrix Rain, Pixel Painter, playable Snake, URL sharing, and self-tests ([Live Demo](https://amanpreet6656.github.io/HexCore/)).
- **[Nihongo Syntax Matrix](https://github.com/Amanpreet6656/Nihongo-syntax-matrix):** An offline-first, dependency-free JavaScript application for Japanese verb conjugation (Godan, Ichidan, Suru, Kuru), *onbin* euphonic rules, Hepburn romanization, and temporal calendar grammar constraints ([Live Demo](https://nihongo-syntax-matrix.vercel.app)).
- **[Japan Seismic & Weather Dashboard](https://github.com/Amanpreet6656/Japan-seismic-weather-dashboard):** A client-side monitoring dashboard integrating USGS GeoJSON earthquake feeds, Open-Meteo (`jma_seamless`) forecasts, and Wolfx JMA EEW telemetry with Midorikawa (1999) Shindo estimation, WBGT heat-stress calculation, and Leaflet mapping ([Live Demo](https://amanpreet6656.github.io/Japan-seismic-weather-dashboard/)).
- **[Smart Kanji Analyzer](https://github.com/Amanpreet6656/smart-kanji-analyzer):** A client-side Japanese character analysis and JLPT study tool built with Vanilla JavaScript, Unicode range extraction, `kanjiapi.dev` lookups with local caching and offline fallbacks, and interactive flashcards ([Live Demo](https://smart-kanji-analyzer.vercel.app)).
- **[Portfolio Website](https://github.com/Amanpreet6656/My-Portfolio):** Multi-page zero-dependency portfolio ([amanpreet-singh.vercel.app](https://amanpreet-singh.vercel.app)) built with semantic HTML5, CSS Grid/variables, a custom Canvas 2D particle simulation, and GSAP/Anime.js motion choreography.

### Additional Projects

- **[BuildLedger Pro](https://github.com/Amanpreet6656/BuildLedger-Pro):** Bilingual (English/Hindi) offline-capable construction payroll and attendance tracker ([Live Demo](https://amanpreet6656.github.io/BuildLedger-Pro/)).
- **[Habit Tracker](https://github.com/Amanpreet6656/Habit-Tracker):** Minimal, forgiving daily habit tracker built with Vanilla JavaScript and `localStorage` ([Live Demo](https://amanpreet6656.github.io/Habit-Tracker/)).

### Engineering & Academic Interests

- Systems Programming, Memory Safety, and CPU Cache-Conscious Algorithms
- Deterministic Testing, Fuzzing, and Developer Tooling
- Offline-First Client Software Architecture
- Japanese Language Acquisition and Computational Linguistics Tools

### Contact Information

- **Email:** amanpreetsingh21605@gmail.com
- **Portfolio:** [amanpreet-singh.vercel.app](https://amanpreet-singh.vercel.app)

</details>

<br>

<details open>
<summary><b>日本語 (Japanese)</b></summary>

### 概要

過度な抽象化や不要なフレームワークに依存せず、基本原理から信頼性の高いソフトウェアを設計・実装することに関心を持つ開発者です。C++17を用いたシステムプログラミング、TypeScriptによる決定論的な開発者ツール、そしてVanilla JavaScriptによるオフライン対応のクライアントアプリケーション開発に取り組んでいます。海外でのコンピュータサイエンス進学を目指しており、システム工学・ソフトウェア検証と日本語学習・言語処理ツールの開発を組み合わせて活動しています。

### 技術スタック

- **主要言語:** C++17, TypeScript, JavaScript (ES6+), HTML5, CSS3, Python 3
- **ツール・検証基盤:** Node.js, pnpm, Vitest, ESLint, GNU Make, Git, GitHub Actions（マルチコンパイラ・ASan / UBSan CI）
- **Web技術・ライブラリ:** React, Vite, Web Storage API (`localStorage`), HTML5 Canvas 2D, Leaflet, GSAP / Anime.js, Tailwind CSS

### 主なプロジェクト

- **[Faultline](https://github.com/Amanpreet6656/faultline):** OpenAPI 3.x仕様向けの決定論的ステートフルAPIファザーおよび`ddmin`クラッシュ最小化ツール（TypeScriptモノレポ, `pnpm`, Vitest, React/Viteコンソール）。`xoshiro256**` PRNG、プロデューサ・コンシューマ依存グラフ、ループバック限定ガード、Vitest回帰テスト出力、日次自動ベンチマークを備えています。
- **[Infer-C](https://github.com/Amanpreet6656/Infer-C):** 外部ライブラリに依存しないヘッダオンリーのC++17順伝播型ニューラルネットワーク推論ライブラリ（ホスト環境エッジCPU向け: `Tensor`, `DenseLayer`, ReLU, Softmax）。`i-k-j`ループ順序と4段アンローリングによるキャッシュ効率を意識した行列積、エイリアシング・オーバーフロー保護、数値許容誤差テスト、マルチコンパイラCI（ASan / UBSan）を実装しています。
- **[HexCore](https://github.com/Amanpreet6656/HexCore):** 外部依存ゼロのHTML/CSS/Vanilla JavaScriptで構築した16ビットレジスタ・4KB仮想CPU、2パスアセンブラ、ライブデバッガ、および32x32メモリマップドVRAMディスプレイ。Matrix Rain、Pixel Painter、プレイ可能なSnake、URL共有、自己テストを搭載しています（[デモ](https://amanpreet6656.github.io/HexCore/)）。
- **[Nihongo Syntax Matrix](https://github.com/Amanpreet6656/Nihongo-syntax-matrix):** 外部ライブラリ不要・オフライン対応の日本語動詞活用（五段・一段・サ変・カ変）・音便規則・ヘボン式ローマ字・暦日助詞制約の学習アプリケーション（[デモ](https://nihongo-syntax-matrix.vercel.app)）。
- **[Japan Seismic & Weather Dashboard](https://github.com/Amanpreet6656/Japan-seismic-weather-dashboard):** USGS地震データ、Open-Meteo（`jma_seamless`）気象予報、Wolfx JMA EEWストリームを統合し、翠川ほか（1999）の距離減衰式に基づく推定震度、WBGT暑さ指数計算、Leaflet地図表示を行う監視ダッシュボード（[デモ](https://amanpreet6656.github.io/Japan-seismic-weather-dashboard/)）。
- **[Smart Kanji Analyzer](https://github.com/Amanpreet6656/smart-kanji-analyzer):** Unicode文字範囲判定によって入力文から漢字を抽出し、`kanjiapi.dev`（ローカルキャッシュ・オフラインフォールバック付き）と連携してJLPTレベル別分類とフラッシュカードを生成する日本語学習ツール（[デモ](https://smart-kanji-analyzer.vercel.app)）。
- **[Portfolio Website](https://github.com/Amanpreet6656/My-Portfolio):** セマンティックHTML5、CSS Grid、Canvas 2D粒子物理シミュレーション、GSAP / Anime.jsを用いたマルチページ・ポートフォリオサイト（[amanpreet-singh.vercel.app](https://amanpreet-singh.vercel.app)）。

### その他のプロジェクト

- **[BuildLedger Pro](https://github.com/Amanpreet6656/BuildLedger-Pro):** 建設現場向けの英語・ヒンディー語対応オフライン給与・勤怠管理ツール（[デモ](https://amanpreet6656.github.io/BuildLedger-Pro/)）。
- **[Habit Tracker](https://github.com/Amanpreet6656/Habit-Tracker):** Vanilla JavaScriptと`localStorage`によるシンプルな習慣トラッカー（[デモ](https://amanpreet6656.github.io/Habit-Tracker/)）。

### 関心領域

- システムプログラミング、メモリ安全性、CPUキャッシュを意識したアルゴリズム設計
- 決定論的テスト、ファジング、開発者ツール設計
- オフラインファーストのクライアントアプリケーション設計
- 日本語学習支援および計算言語学ツール

### 連絡先

- **Email:** amanpreetsingh21605@gmail.com
- **ポートフォリオ:** [amanpreet-singh.vercel.app](https://amanpreet6656.vercel.app)

</details>
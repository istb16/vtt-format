# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## コマンド

```bash
npm run dev          # 開発サーバー起動 (http://localhost:5173)
npm run build        # 本番ビルド → build/ に出力
npm run preview      # 本番ビルドをローカルでプレビュー
npm run check        # Svelte / TypeScript 型チェック (svelte-check)
npm run check:watch  # 型チェック（ウォッチモード）
npm run lint         # Prettier + ESLint チェック
npm run format       # Prettier 自動整形
npm test             # Vitest でテスト実行
```

型チェック・テスト・Lint・ビルドが品質確認の主な手段。

型の確かめ（`npm run check`）は TypeScript 7.1 で行う。`typescript-eslint` 8.x が `typescript <6.1.0` しか受け付けないため、`typescript` は 6.0 系を残し、7 系は `@typescript/native` という別名で並べて入れている（`svelte-check --tsgo` が 7 系を使う）。`.svelte` は `@sveltejs/ts-content-mapper` が読む（`tsconfig.json` の `contentMappers`）。

`typescript-eslint` の peerDependencies が 7 系を含んだら（`npm view typescript-eslint peerDependencies`）、`typescript` を 7 系に上げ、`@typescript/native`と `--tsgo` と、Dependabot の `typescript >=6.1` の除外を外す。

## アーキテクチャ

**単一ページの静的サイト**。SvelteKit の `adapter-static` でビルドし、`main` ブランチへのプッシュで GitHub Actions が Firebase Hosting へデプロイする。

SvelteKit 3 では `src/app.html` の `%sveltekit.env.XXX%` は `src/env.ts` の `defineEnvVars` で宣言した変数しか置換されない。GA の `PUBLIC_GA_MEASUREMENT_ID` もそこで宣言している。

### データフロー

```
ユーザー入力 (VTT テキスト or ファイルドロップ)
  → +page.svelte (状態管理・イベントハンドラ)
  → src/lib/vtt.ts の convert() を呼び出し
  → 変換結果を出力パネルに表示
```

### コンポーネント構成

`+page.svelte` がルートで、状態 (`$state`) とハンドラのみを持つ。UI は 3 つのコンポーネントに分割されている。

- **`AppHeader`** — 共通の土台の `.tk-header`（アイコン＋アプリ名「VTT TEXT FORMATTER」）と説明文。プロパティで文言を受け取る
- **`TextPanel`** — 入力・出力両方に使う汎用パネル。`bind:value` で双方向バインド、`onFileDrop` コールバックでファイルドロップを処理、`action` スニペットでヘッダー右側のボタンを差し込む。ドラッグ状態 (`dragging`) はコンポーネント内部に閉じている
- **`ConvertButton`** — ラッパー `div` 込みで自己完結した変換ボタン（`.tk-btn` の色で、形だけを縦長に変える）

### VTT 変換ロジック (`src/lib/vtt.ts`)

公開 API は `convert(text: string): string` の 1 関数のみ。内部処理の順序：

1. 改行コード正規化
2. `WEBVTT` ヘッダー判定（先頭の BOM・空白は許容。非 VTT テキストはそのまま返す）
3. タイムスタンプ付きキューをパース（時刻は整数ミリ秒。HTML タグ除去・文字参照デコード含む）
4. 開始時刻順にソート
5. ロールアップ字幕の除去（次のキューが現在のキューのテキストで始まる場合スキップ。単語の途中での一致は除く）
6. 1.5 秒以上のギャップで段落分け
7. 段落末尾に句読点補完（CJK 文字があれば `。`、なければ `.`）

### CSS 設計

tk3.biz から公開しているアプリで共通の見た目の土台（tk3 apps base）を使う。

- `src/styles/tk-base.css` — 共通の土台。色（明暗）・フォント・角丸・影の変数（`--tk-*`）と、`.tk-header`・`.tk-footer`・`.tk-panel`・`.tk-btn` の部品。**正本の写しなので手を加えない**（Prettier の対象からも外している）。直すときは tk3-biz-html の `design/tk3-apps/tk-base.css` を直して写し直す
- `src/styles/app.css` — アプリ全体の CSS。アクセント（`--tk-accent: var(--tk-blue)`）と、アプリ固有の色（`--vtt-drop-bg`）を明暗の両方で持つ
- 2 つとも `src/routes/+layout.svelte` で、土台 → アプリの順に読み込む

色は `--tk-*` を使い、コンポーネントに色の値を直に書かない。入力欄の枠は `--tk-line-strong`（地との差 3:1 以上。`TextPanel` のパネルの枠はテキストエリアの枠を兼ねるのでこちら）、区切り線は `--tk-line` にする。アプリ固有の色が要るときは `app.css` に変数を足し、`@media (prefers-color-scheme: dark)` で暗い配色の値も持たせる（`light-dark()` は使わない）。ダークモードは端末の設定に従い、切り替えボタンは置かない。文字と背景のコントラストは明暗どちらでも 4.5:1 以上にする。

`TextPanel` の action スニペット内ボタンのスタイル (`btn-ghost`) は、スニペット定義元である `+page.svelte` のスコープが適用されるため、そこで定義している。

アイコンは `static/icon.svg`（`icon-32.png`・`apple-touch-icon.png` も）で、`src/app.html` から参照する。

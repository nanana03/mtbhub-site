# Design — MTB Hub 公開ページ

このサイト（index / privacy / terms）で共有する設計。ページを足す・直すときは先にここを読む。
色と書体はアプリから引き継いでいる（正本＝`MTBHub/src/theme.js` と `MTBHub/design/theme_variants.html`）。

## 考え方
- 製品の核＝**走った場所の座標を記録しない**（里山のトレイルを守る）。
- ページ全体を「山の記録帳（Field Journal）」として組み、**座標の欄だけが空いている**ことを見せる。
  表紙の記録票（投稿1件に残る項目／残さない項目）と、手で組んだ等高線（実在の地形ではない）がその表現。
- 主張には必ず実画面を添える（Split Studio：主張｜スクリーンショット）。
- アプリと同じく OS の外観モードに連動：昼＝D. Field Journal（クリーム紙×明朝×アースカラー）、
  夜＝B. Night Ride（濃紺×ゴシック×ライム）。夜はアプリと同じく見出しもゴシック（`serif:false`）。

## Genre / 構造
- genre: editorial ／ theme: custom（アプリの配色をそのまま使う）
- index: 表紙（見出し＋記録票）→ 場所を守る設計（主張3つ×実画面、左右交互）→ できること（実画面3枚の帯）→ Pro（無料と Pro の表）→ 結び（Ft6）
- nav: N9（ワードマーク＋App Store への1リンク）／ footer: Ft6 letter close
- 法務ページ: **本文は一字も変えない**。包み（CSS・class・見出し上の `MTB HUB` をトップへのリンクにする）だけ変える。
  見た目は 46rem の1段組、条ごとに罫線、表は帳面の罫。上端に等高線（`img/topo.svg` をマスクにしてトークン色で塗る）。

## Theme（tokens.css が正本）
| token | 昼 Field Journal | 夜 Night Ride |
|---|---|---|
| `--color-paper` | oklch(96% .015 90) | oklch(19% .015 260) |
| `--color-paper-2` | oklch(98.5% .008 90) | oklch(24% .018 260) |
| `--color-ink` | oklch(28% .02 60) | oklch(93% .005 260) |
| `--color-ink-2` | oklch(45% .025 68) | oklch(76% .015 260) |
| `--color-rule` | oklch(85% .02 85) | oklch(35% .02 260) |
| `--color-accent` | oklch(48% .09 55) ブラウン | oklch(84% .2 130) ライム |
| `--color-forest` | oklch(45% .07 140) | oklch(78% .11 200) |
| `--color-focus` | = accent | = accent |

アクセントは「Hub」「座標」「保存しません」・リンク・フォーカスだけ。面を塗らない。

## Typography
- Display: Shippori Mincho 800（強調文は 600）。Google Fonts の `text=` で**使う字だけ**を配信（約200字・2ウェイト）。
  見出しの字を変えたら `_site_redesign_2026-10/mtbhub/build.py` を回して URL を作り直す。
- Body: 端末の日本語ゴシック（Hiragino Sans → Noto Sans JP → Yu Gothic UI → Meiryo）。Web フォントは読み込まない。
- 明朝は `font-feature-settings: "palt"`。斜体は使わない。日本語の折り返しは `word-break: auto-phrase`＋`.nb`。
- 表紙の見出しは1行8字。列幅から字の大きさを決める（`min(var(--text-display), 11.6cqi)`・`nowrap`）。

## Spacing / Motion
- 4pt 基準の名前付きスケール（`--space-*`）。節の上下は `clamp(4.5rem, 9vw, 7rem)`。
- 動き：等高線を一度だけ引く（2.4s）＋表紙の文字が 10px 浮き上がる。スクロール連動の演出はしない。
- `prefers-reduced-motion: reduce` では動きを全部止める（等高線は最初から描かれている）。

## CTA
- 主：Apple 公式の App Store バッジ（`img/appstore-badge-ja.svg`、onikore のサイトにあるものと同一ファイル）。自作バッジ禁止。
- 副：「App Store で見る」の文字リンク（下線は罫線色→ホバーでアクセント）。

## 画像
- 実スクリーンショットだけ。出典＝`MTBHub/_store/screenshots/1.1.0/`（App Store 掲載中のもの）と
  `MTBHub/docs/審査用スクショ/`（1.0／1.0.1 の審査用）。ステータスバーを落として WebP に縮小。どの版の画面かをキャプションに書く。
- 偽のスマホ枠・ブラウザ枠は描かない。画像は角丸＋髪の毛の罫だけ。

## Exports
### tokens.css
`tokens.css` をそのまま使う（`:root` と `@media (prefers-color-scheme: dark)` の2ブロック）。

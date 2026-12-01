# AGENTS.md

このファイルは、このリポジトリで作業するコーディングエージェント向けのガイドラインです。

## プロジェクト概要

**HTML Energy** の精神と、1998〜2000年頃の静かな個人サイトの空気感にインスパイアされた、純粋な手書き HTML / CSS 静的個人サイトです。静的サイトジェネレータやフレームワーク、JavaScript を使用せず、軽量で保守しやすい構成を維持しています。

### 目標

- 自己紹介・リンク集（TOPページ `index.html`：扉ページ＋縦長1カラム構成）
- 静的な記事・メモページ（`articles/`）
- ゼロJS・軽量構成
- 見た目は90年代後半〜2000年頃の素朴で静かな個人サイト、中身はモダンで保守しやすい標準 HTML / CSS

## 技術スタック・コーディング指針

- **ホスティング**: GitHub Pages (`junohm410.github.io`)
- **JavaScript**: 不使用（カラーモード切替も `:has()` + `light-dark()` の純 CSS で実装）
- **HTML**:
  - セマンティック要素（`header`, `nav`, `main`, `section`, `figure`, `article`, `footer`）を使用
  - パスはすべて相対パス（ローカル直開き・ローカルサーバー・GitHub Pages のすべてで動作させる）
  - 自身のSNSリンクには `rel="me"` を付与
- **CSS**:
  - `@layer reset, tokens, layout, components;` で構造を分離
  - `color-scheme` + `light-dark()` でダーク（漆黒スレート）とライト（低輝度の落ち着いた灰）を一元管理（非対応ブラウザ向け `@supports` フォールバック付き）
  - Native CSS Nesting、Media Query Range Syntax（`width < 32rem` 等）、論理プロパティを使用
- **画像・アイコン**:
  - TOP画像は無加工のモノクロ港写真（`assets/images/harbor.jpg`、960×720 グレースケール・プログレッシブ JPEG、EXIF 除去済）
  - ファビコン（`favicon.svg`）・リンクアイコンは16×16ドット絵の軽量SVG（`shape-rendering="crispEdges"`）、バナー（`banner.svg`）は88×31ドット絵＋テキストの軽量SVG
  - 外部サービスの公式ブランドロゴを独自改変・再描画しない（汎用アイコンを使うか、使う場合は各社ガイドラインに従い公式アセットを無改変で利用）

## リポジトリ構造

```
junohm410.github.io/
├── AGENTS.md                   # エージェント向けガイドライン
├── index.html                  # メインページ（扉＋自己紹介・好きなこと・リンク）
├── articles/                   # 記事ページ
│   └── test.html               # サンプル記事
└── assets/
    ├── css/
    │   └── style.css           # メインCSS（純CSSテーマ切替・扉＆1カラム構成）
    └── images/
        ├── harbor.jpg          # TOP画像（モノクロ写真）
        ├── favicon.svg         # 電柱ドット絵ファビコン
        ├── banner.svg          # 88x31 電柱ドット絵バナー
        └── articles/           # 記事用画像
            └── IMG_0586.JPG
```

## ローカル確認・デプロイ

```bash
# 直接ブラウザで開く（相対パスのためそのまま動作）
open index.html

# ローカルサーバー（自動リロードしたい場合）
npx live-server .
# または Python 標準サーバー
python3 -m http.server 8000
```

`main` ブランチへのプッシュで GitHub Pages に自動デプロイされます。

## 新しい記事の作成テンプレート

`articles/` に以下の構成で HTML ファイルを作成します：

```html
<!doctype html>
<html lang="ja">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="color-scheme" content="dark" />
    <title>記事タイトル - shodan</title>
    <meta name="description" content="記事の説明" />
    <link rel="icon" type="image/svg+xml" href="../assets/images/favicon.svg" />
    <link rel="stylesheet" href="../assets/css/style.css" />
  </head>
  <body>
    <div class="article-shell">
      <header class="article-top">
        <div class="top-left">
          <a class="site-title" href="../index.html">shodan</a>
          <nav class="top-nav" aria-label="ページ遷移">
            <a href="../index.html" aria-label="トップページへ戻る">..</a>
          </nav>
        </div>
        <div class="theme-switch">
          <input type="checkbox" id="theme" class="theme-toggle" />
          <label for="theme" class="theme-label"
            ><span class="theme-glyph" aria-hidden="true"></span>light<span
              class="sr-only"
            >
              mode</span
            ></label
          >
        </div>
      </header>

      <main>
        <article>
          <time datetime="YYYY-MM-DD">YYYY-MM-DD</time>
          <h1>記事タイトル</h1>
          <!-- 記事内容 -->
        </article>
      </main>

      <footer>
        <span
          ><a href="../index.html" aria-label="トップページへ戻る">..</a></span
        >
        <img
          src="../assets/images/banner.svg"
          alt="shodan"
          width="88"
          height="31"
          class="banner"
        />
      </footer>
    </div>
  </body>
</html>
```

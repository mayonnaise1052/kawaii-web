# Kawaii Chord Maker — Landing Page

公式サイト用のランディングページです。

公開中のサイト: <https://kawaiichordmaker.com/>

## アプリについて

**Kawaii Chord Maker** は、歌詞にコードを乗せてコード譜をかんたんに作れるデスクトップアプリです。

### 主な機能

- 歌詞フレーズごとにコードを配置
- リアルタイムプレビューでコード譜を確認
- コードビルダー内蔵（ルート音＋コードタイプで選択）
- トランスポーズ（移調）機能
- ランダマイズ機能
- マイパレット（よく使うコードを保存）
- フォントサイズ・余白・行間・2カラム表示のレイアウト調整
- `.kcm` 形式でファイル保存

## このリポジトリについて

| ファイル | 説明 |
|---|---|
| `index.html` | ランディングページ本体（CSS・JSもこの中に書いてある） |
| `images/icon.png` | アプリアイコン（元画像・1024px）。ページでは使っていない |
| `images/icon-288.webp` | ページ上部のロゴ用（144px表示×2倍） |
| `images/icon-180.png` | iPhoneのホーム画面用アイコン |
| `images/favicon-32.png` | ブラウザのタブ用アイコン |
| `images/screenshot.webp` | ページに表示するスクリーンショット |
| `images/screenshot.png` | スクリーンショットの元画像。WebP非対応ブラウザ用と、SNSで共有したときのプレビュー画像（`og:image`）に使う |
| `robots.txt` | 検索エンジンへの案内（すべて許可・サイトマップの場所） |
| `sitemap.xml` | サイトのページ一覧（検索エンジン用） |
| `CNAME` | 独自ドメイン `kawaiichordmaker.com` の設定。**消すとドメインが外れる** |
| `.nojekyll` | GitHub PagesにJekyllの変換をさせないための目印（中身は不要） |

インストーラー本体（`.exe`）はこのリポジトリの [Releases](https://github.com/mayonnaise1052/kawaii-web/releases) に置いています。

## 手元で確認する

`index.html` をブラウザで直接開けば確認できます。
本番に近い形で見たいときは、このフォルダで次を実行して <http://localhost:8000> を開きます。

```sh
python -m http.server 8000
```

## 新しいバージョンを出すとき

1. Releasesに新しいタグ（例: `v1.2.0`）を作り、インストーラー `KawaiiChordMaker_Setup_1.2.0.exe` をアップロードする
2. `index.html` のバージョンを書きかえる（`1.1.0` で検索すると全部見つかる）
   - ダウンロードボタンのリンク：2か所（ヒーローと、ページ下部のCTA）
   - 「バージョン 1.1.0 ・ インストーラー（.exe）」の表示：2か所
   - 英語の文言 `"download.meta"`（ページ下部の `<script>` 内）：1か所
3. アプリの見た目が変わった場合は、`images/screenshot.png` と `images/screenshot.webp` を両方とも差しかえる（サイズは 1917×1018 のまま。変える場合は `index.html` の `width`/`height` と `og:image:width`/`og:image:height` も直す）
4. 手元で確認してから公開する（下の「デプロイ」）

## デプロイ

GitHub Pages が `main` ブランチを公開しています。`main` に push（またはPRをマージ）すると、数分で本番サイトに反映されます。

`main` への反映はそのまま本番公開になるので、変更は別ブランチで作ってPR経由でマージするのがおすすめです。

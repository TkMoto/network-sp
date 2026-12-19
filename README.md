# ネットワークスペシャリスト

ネットワークスペシャリストの勉強内容を、1テーマずつ図と自分の言葉でまとめるWEBサイトです。

公開URL: https://tkmoto.github.io/network-sp/

GitHub Pages標準のJekyllで、Markdown記事をHTMLへ自動変換しています。

## 記事

### 第1章 ネットワーク基礎とOSI参照モデル

- [ネットワークとは](https://tkmoto.github.io/network-sp/network.html)
- [ネットワークストレージ](https://tkmoto.github.io/network-sp/storage.html)

### 第3章 Ethernet LAN

- [ルーターの仕組み](https://tkmoto.github.io/network-sp/router.html)
- [PoE / PoE+ / PoE++](https://tkmoto.github.io/network-sp/poe.html)

## ファイル構成

- `index.md`：トップページ
- `network.md`：記事「ネットワークとは」
- `storage.md`：記事「ネットワークストレージ」
- `router.md`：記事「ルーターの仕組み」
- `poe.md`：記事「PoE / PoE+ / PoE++」
- `_layouts/article.html`：記事ページの共通レイアウト
- `_layouts/home.html`：トップページの共通レイアウト
- `style.css`：サイト全体の見た目
- `template.md`：新しい記事を作るときのひな形
- `_config.yml`：Jekyllの設定

## VS Codeでの編集方法

1. このリポジトリをクローンし、VS Codeでフォルダを開く
2. 文章を直すときは各Markdownファイル（`.md`）、見た目を直すときは `style.css` を編集する
3. 記事の先頭にある `title` / `lead` / `key1_title` などで、タイトルや冒頭のポイントを変更できる
4. 新しい記事は `template.md` をコピーして、ファイル名と本文を変更する
   - 例：`lldp.md` を作ると、公開URLは `lldp.html` になる
5. トップページ `index.md` の記事カードから新しい記事へリンクする
6. `main` にpushすると、GitHub PagesがMarkdownをHTMLへ変換して公開する

図・表・カード・確認問題のような特殊な部分は、Markdownの中にHTMLをそのまま書いています。本文の段落はMarkdownで書けます。

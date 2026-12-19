# ネットワークスペシャリスト

ネットワークスペシャリストの勉強内容を、1テーマずつ図と自分の言葉でまとめるWEBサイトです。

公開URL: https://tkmoto.github.io/network-sp/

## 記事

### 第1章 ネットワーク基礎とOSI参照モデル

- [ネットワークとは](https://tkmoto.github.io/network-sp/network.html)

### 第3章 Ethernet LAN

- [ルーターの仕組み](https://tkmoto.github.io/network-sp/router.html)
- [PoE / PoE+ / PoE++](https://tkmoto.github.io/network-sp/poe.html)

## ファイル構成

- `index.html`：トップページ
- `network.html`：記事「ネットワークとは」
- `router.html`：記事「ルーターの仕組み」
- `poe.html`：記事「PoE / PoE+ / PoE++」
- `style.css`：サイト全体の見た目（色・余白・カード・図など）
- `template.html`：新しい記事を作るときのひな形

## VS Codeでの編集方法

1. このリポジトリをクローンし、VS Codeでフォルダを開く
2. 拡張機能「Live Server」を入れる
3. `index.html` を開き、右下の「Go Live」または右クリックの「Open with Live Server」でプレビューする
4. 文章を直すときは各HTMLファイル、見た目を直すときは `style.css` を編集する
5. 新しい記事は `template.html` をコピーして、ファイル名と本文を変更する
6. トップページの記事カードから新しい記事へリンクする

## 公開方法

GitHub Pages（Branch: `main` / `(root)`）で公開しています。`main` にpushすると、少し待ってから公開ページへ反映されます。

# TechShare - 技術記事共有アプリ

## 概要
技術記事を投稿・閲覧・編集・検索できるWebアプリです。
学んだ技術をMarkdown形式でアウトプットし、整理・共有する場として作成しました。

## デモ
- **公開URL**: https://tech-share-app-gamma.vercel.app
- **バックエンドAPI**: https://tech-share-app-mvkr.onrender.com/articles
  （※Renderの無料プランを利用しているため、初回アクセス時は読み込みに30秒ほどかかる場合があります）

## 画面
<img width="1169" height="787" alt="アプリ画面スクリーンショット" src="https://github.com/user-attachments/assets/075e331b-d412-4ffe-8b71-d8ce860d44c3" />


## 技術スタック

| 技術 | 選定理由 |
| :--- | :--- |
| React | 画面をボタンやカードなどの部品に分けて作りたかったため |
| Vite | 高速な開発サーバーとビルド環境を構築するため |
| Tailwind CSS | JSXに直接スタイルを書けて、見た目の調整がしやすいため |
| React Router | トップページ・詳細ページ・作成ページの画面移動をスムーズにするため |
| react-markdown | 技術記事をMarkdown形式で分かりやすくレンダリングするため |
| json-server | 手軽にAPIの練習が出来るため |
| Vercel / Render | フロントエンドとバックエンドを役割ごとに分離して本番公開するため |

## 主な機能
- 記事の一覧表示・詳細表示（Markdown形式でのレンダリング）
- 記事の新規作成・編集・削除（CRUD操作）
- ログイン／ログアウト（投稿者本人のみ編集・削除が可能）
- キーワードによるリアルタイム検索

## 実装で意識した点・難しかった点
- **意識した点**
  - 検索の処理を `useSearch.js` というカスタムフックに分けて、画面のコードが見やすくなるようにしました。
  - ログイン状態は `AuthContext.jsx` でまとめて管理し、ログインしていない人が `/create` を開いたらトップページに戻るようにしました。
- **難しかった点・つまずいたこと**
  - 本番公開後に `/create` などを直接開くと 404 エラーになり、プロジェクト直下に `vercel.json` を置いて設定を足すことで解決しました。
  - プレビュー画面で `- リスト` と打っても箇条書きの「・」が出ず、Tailwind CSS の影響だとわかったので `index.css` に `.markdown-body` のスタイルを追加して直しました。
  - `.env` ファイルが GitHub に上がらないよう、`.gitignore` に追記して管理から外す手順を学びました。

## ローカルでの起動方法

```bash
# リポジトリをクローン
git clone [https://github.com/watanabemichiru-0000/tech-share-app.git](https://github.com/watanabemichiru-0000/tech-share-app.git)
cd tech-share-app

# 依存パッケージをインストール
npm install

# プロジェクト直下に .env ファイルを作成してAPIのURLを設定
# VITE_API_URL=http://localhost:3000

# バックエンドサーバーを起動（別ターミナル）
npm run server

# フロントエンド開発サーバーを起動
npm run dev
```

## 今後追加したい機能
- **タグ・カテゴリでの検索**: `useSearch` を少しずつ手直しして、技術ごとのタグでも記事を探せるようにしたいです。
- **本格的なログイン機能とデータベース**: 今は簡易的なログインと `json-server` で動かしているので、今後はちゃんとしたバックエンドやデータベースにつなげて、セキュリティ面も強化してみたいです。

## 開発を通じて学んだこと
- **コードを分けて整理することの大切さ**: Atomic Designで画面の部品を分けたり、検索の処理を `useSearch`（`useMemo`）にまとめたりすることで、後から見返したときに分かりやすく、直しやすいコードになることを実感しました。
- **エラーが出たときの調べ方**: Vercelで最初に公開しようとしたとき、`react-router-dom` や `react-markdown` が入っていなくてエラーになりました。ログを読んで原因を見つけることや、公開前に `npm run build` で試しておくことが大事だと学びました。
- **公開環境ごとの設定**: フロントエンド（Vercel）とバックエンド（Render）を別々に公開し、環境変数（`VITE_API_URL`）で接続先を切り替える仕組みを体験できてよかったです。

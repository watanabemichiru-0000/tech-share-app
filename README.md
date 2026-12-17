# TechShare - 技術記事共有アプリ

## 概要
技術記事を投稿・閲覧・編集・検索できるWebアプリです。
学んだ技術をMarkdown形式でアウトプットし、整理・共有する場として開発しました。

## デモ
- **公開URL**: https://tech-share-app-gamma.vercel.app
- **バックエンドAPI**: https://tech-share-app-mvkr.onrender.com/articles
  （※Render無料プランのため、初回アクセス時は読み込みに30秒ほどかかる場合があります）

## 画面
![トップ画面のスクリーンショット]

## 技術スタック

| 技術 | 選定理由 |
| :--- | :--- |
| React | コンポーネント単位でUIを整理し、Atomic Designに沿って再利用性を高めるため |
| Vite | 高速な開発サーバーとビルド環境を構築するため |
| Tailwind CSS | ユーティリティクラスで素早くスタイリングし、開発速度を上げるため |
| React Router | SPA（シングルページアプリケーション）での自然なページ遷移を実現するため |
| react-markdown | 技術記事をMarkdown形式で分かりやすくレンダリングするため |
| json-server | バックエンド構築コストを抑え、フロントエンドからのREST API設計・通信に集中するため |
| Vercel / Render | フロントエンドとバックエンドを役割ごとに分離して本番公開するため |

## 工夫したポイント

- **Atomic Design によるコンポーネント設計**
  `atoms / molecules / organisms / templates` にコンポーネントを分類し、`Layout.jsx` を共通テンプレートとして切り出しました。これにより、全ページで統一感のあるヘッダーを効率よく適用できました。
- **カスタムフック (`useSearch`) へのロジック分離と最適化**
  検索ロジックを `src/hooks/useSearch.js` に分離し、`useMemo` で記事一覧や検索ワードが変わらない限り再計算しないよう最適化しました。画面表示（`Home.jsx`）と計算処理の役割が明確になり、保守性と再利用性が高まりました。
- **Context API によるグローバル状態管理**
  ログイン状態を `AuthContext` で一元管理することで、Prop Drilling（バケツリレー）を防ぎ、ヘッダーや各ページ間で安全に認証状態を共有できるようにしました。
- **環境変数による開発・本番環境の切り替え**
  APIの接続先URLを `.env`（`VITE_API_URL`）で管理し、ローカル（`localhost:3000`）と本番（Render）をコード変更なしで切り替えられるようにしました。

## ローカルでの起動方法

```bash
# リポジトリをクローン
git clone [https://github.com/watanabemichiru-0000/tech-share-app.git](https://github.com/watanabemichiru-0000/tech-share-app.git)
cd tech-share-app

# 依存パッケージをインストール
npm install

# .env ファイルを作成してAPIのURLを設定
# VITE_API_URL=http://localhost:3000

# バックエンドサーバーを起動（別ターミナル）
npm run server

# フロントエンド開発サーバーを起動
npm run dev
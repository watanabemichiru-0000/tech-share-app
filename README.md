# TechShare - 技術記事共有アプリ

## 概要
技術記事を投稿・閲覧・編集・検索できるWebアプリです。
学んだ技術をMarkdown形式でアウトプットし、整理・共有する場として開発しました。

## デモ
- **公開URL**: https://tech-share-app-gamma.vercel.app
- **バックエンドAPI**: https://tech-share-app-mvkr.onrender.com/articles
  （※Renderの無料プランを利用しているため、初回アクセス時は読み込みに30秒ほどかかる場合があります）

## 画面
<img width="1169" height="787" alt="アプリ画面スクリーンショット" src="https://github.com/user-attachments/assets/075e331b-d412-4ffe-8b71-d8ce860d44c3" />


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

## 主な機能
- 記事の一覧表示・詳細表示（Markdown形式でのレンダリング）
- 記事の新規作成・編集・削除（CRUD操作）
- ログイン／ログアウト（投稿者本人のみ編集・削除が可能）
- キーワードによるリアルタイム検索

## 工夫したポイント
- **Atomic Design によるコンポーネント設計**
  `atoms / molecules / organisms / templates` にコンポーネントを分類し、`Layout.jsx` を共通テンプレートとして切り出しました。これにより、全ページで統一感のあるヘッダーを効率よく適用できました。
- **カスタムフック (`useSearch`) へのロジック分離と最適化**
  検索ロジックを `src/hooks/useSearch.js` に分離し、`useMemo` で記事一覧や検索ワードが変わらない限り再計算しないよう最適化しました。画面表示（`Home.jsx`）と計算処理の役割が明確になり、保守性と再利用性が高まりました。
- **Context API によるグローバル状態管理**
  ログイン状態を `AuthContext` で一元管理することで、Prop Drilling（バケツリレー）を防ぎ、ヘッダーや各ページ間で認証状態を共有できるようにしました。
- **環境変数による開発・本番環境の切り替え**
  APIの接続先URLを `.env`（`VITE_API_URL`）で管理し、ローカル（`localhost:3000`）と本番（Render）をコード変更なしで切り替えられるようにしました。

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
- **タグ・カテゴリ検索機能**: `useSearch` フックを拡張し、技術スタックごとに記事を探せるようにする
- **エディタのリアルタイムプレビュー**: Markdown記述中に画面上で仕上がりを確認できるUIを追加する
- **認証機能とデータベースの本格導入**: 現在は簡易ログイン・`json-server` を使用しているため、今後はバックエンド・DB・JWT認証を組み合わせた構成へ発展させる

## 開発を通じて学んだこと
- **設計と役割分担の重要性**: Atomic DesignによるUI整理や、検索ロジックのカスタムフック分離（`useSearch` + `useMemo`）を通じて、保守性・再利用性を意識したコード設計の基礎を身につけました。
- **本番デプロイ時のトラブル解決**: Vercelでの初回ビルド時に依存パッケージ（`react-router-dom` / `react-markdown`）不足でエラーが出た経験から、ビルドログを読んで原因を特定する力と、`npm run build` での事前確認の大切さを学びました。
- **環境に応じた構成管理**: フロントエンド（Vercel）とバックエンド（Render）を分離して公開し、環境変数（`VITE_API_URL`）で開発・本番の接続先を切り替える実践的な流れを理解できました。

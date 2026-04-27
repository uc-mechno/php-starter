# Copilot Instructions

## プロジェクト概要
簡易的なPHP Webサイト開発用のスターターテンプレート。BrowserSyncによるライブリロードに対応。

## 開発環境

### パッケージ管理
- browser-sync は**ローカルインストール**で運用する（グローバルインストール不要）
- 初回セットアップ: `npm install`

### 開発サーバーの起動
npm スクリプトを使用する:
- `npm run dev` — PHPサーバー + BrowserSync を同時起動（推奨）
- `npm run php` — PHPサーバーのみ起動（localhost:3000）
- `npm run bs` — BrowserSyncのみ起動（localhost:4000）

VSCodeタスク（推奨）: `Start PHP + BrowserSync (Auto Reload + No Cache)`

### ポート
- PHP サーバー: `localhost:3000`
- BrowserSync（開発サーバー）: `localhost:4000`

## ファイル構成
- `config/` — 設定ファイル（config.php, functions.php）
- `includes/` — インクルード用PHPパーツ
- `development/` — CSS / JS / 画像などのアセット

## 注意事項
- アセットパスは `asset()` 関数、インクルードパスは `include_path()` 関数を使用する
- サブディレクトリ内のページでも両関数が自動的に適切な相対パスを生成する

## 静的HTML書き出し
- `npm run export` — PHP サーバーが起動中の状態で実行し、`localhost:3000/` ディレクトリに静的HTML を生成する
- 事前に `npm run php` または `npm run dev` でサーバーを起動しておくこと
- `wget` が必要（macOS: `brew install wget`）

# コントリビューションガイドライン

sken_training_materials への貢献ありがとうございます。このガイドラインは、講習資料や技術ドキュメントを追加 / 更新する際の手順とルールをまとめたものです。

## リポジトリの構成

- `docs/training_materials/` : 講習資料や技術ドキュメントの本体を配置するディレクトリ
- `mkdocs.yml` : サイトのナビゲーションやテーマ、Markdown 拡張機能の設定ファイル
- `.github/workflows/deploy.yml` : `main` ブランチへのプッシュ時に GitHub Pages へ自動デプロイするワークフロー
- `.github/workflows/notify_changes.yml` : 変更内容を検知して Discord へ通知するワークフロー

## 貢献の方法

基本的にはリポジトリへの直接編集を推奨しています。

### 直接編集を行う場合（推奨）

直接リポジトリを編集したい場合は、[こちら](https://x.com/Flying___eagle) まで連絡してください。確認後、Collaborators に追加します。

Collaborators に追加された後は、オリジナルのリポジトリをクローンし、作業用ブランチを作成して変更を加えてください。

```bash
git clone https://github.com/Altairu/sken_training_materials.git
cd sken_training_materials
git checkout -b docs/add-new-material
```

### フォークからプルリクエストを送る場合

Collaborators に参加せず変更を提案する場合は、GitHub 上でこのリポジトリをフォークし、フォークしたリポジトリをローカル環境にクローンして作業用ブランチを作成します。

```bash
git clone https://github.com/<あなたのGitHubユーザー名>/sken_training_materials.git
cd sken_training_materials
git checkout -b docs/add-new-material
```

## 資料の作成と反映手順

### 資料の作成と配置

`docs/training_materials/` 配下の該当カテゴリ（機械班 / 講習資料 / 共有 / 特訓課題など）に Markdown ファイルを作成します。

- 画像や添付ファイルは、資料と同じディレクトリまたは専用の画像フォルダに整理して配置します
- 相対パスを使用してリンクを記述します

### ナビゲーションの更新

新しくページを追加した場合は、`mkdocs.yml` の `nav` セクションに該当ページへのパスを追記します。既存のページを修正するだけの場合は、この手順は不要です。

```yaml
nav:
  - カテゴリ名:
      - ページタイトル: training_materials/パス/ファイル名.md
```

### ローカルでの表示確認

変更が正しくレンダリングされるか、ローカルで Zensical サーバーを起動して確認します。

```bash
zensical serve
```

uv を利用している場合はインストール不要で `uvx zensical serve` を実行できます。

ブラウザで `http://127.0.0.1:8000` にアクセスし、レイアウト崩れやリンク切れ、数式 / Mermaid 図の表示に問題がないかを確認してください。

### コミットとプルリクエスト

変更内容が分かりやすいコミットメッセージでコミットし、フォークしたリポジトリからオリジナルのリポジトリに対してプルリクエストを作成します。

```bash
git add .
git commit -m "資料の追加: 〇〇についての講習資料"
git push origin docs/add-new-material
```

プルリクエストでは、変更した目的や確認した内容を簡潔に記載してください。作成後はレビューと承認を待ち、必要に応じて修正を行います。

## 執筆ルールとスタイル

- 日本語で記述し、専門用語や略語は初出時に簡単な説明を添えます
- 見出しの階層（`#` / `##` / `###`）を飛ばさず、論理的な構造を保ちます
- コードブロックには言語名（`bash` / `python` / `cpp` / `yaml` など）を指定します
- 数式やダイアグラムが必要な場合は、設定済みの MathJax や Mermaid 記法を利用します
- 既存のコメントや他者が作成した資料の意図を尊重し、無関係な箇所の不要な書き換えは避けます

## ライセンス

このリポジトリのライセンスは `LICENSE` ファイルに従います。
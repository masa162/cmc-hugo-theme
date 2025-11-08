# CMC Hugo Theme

[![Hugo](https://img.shields.io/badge/hugo-0.146-blue.svg)](https://gohugo.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

### Hugoテーマ for マンガ・コミックプロジェクト管理

**Creative Media Collection (CMC)** の共通Hugoテーマ - [hugo-book](https://github.com/alex-shpak/hugo-book) をベースにマンガプロジェクト管理に特化

## 概要

このテーマはマンガ・コミックプロジェクトの制作管理用ドキュメントサイトを構築するためのものです。エピソード管理、キャラクター管理、設定資料の整理に特化しています。

## 特徴

- 📖 **シンプルなBook形式のレイアウト**
- 📱 **レスポンシブ対応**（モバイル・タブレット・デスクトップ）
- 🔍 **検索機能**（エピソード・キャラクターを素早く検索）
- 🌐 **多言語対応**
- 🎨 **マンガプロジェクト用の構造**（エピソード・キャラクター管理）
- 🤖 **AIエディタ連携**（Cursor等のローカルAIエディタと協業可能）
- 🌙 **ダークモード対応**

## 必要要件

- Hugo 0.146 以上
- Hugo extended version（[インストール方法](https://gohugo.io/installation/)）

## 使用方法

### 1. 新規プロジェクトでの利用

```bash
# 新規Hugoサイトを作成
hugo new site my-manga-project
cd my-manga-project

# Git初期化
git init

# テーマをsubmoduleとして追加
git submodule add https://github.com/masa162/cmc-hugo-theme.git themes/cmc-hugo-theme
```

### 2. 既存プロジェクトでの利用

```bash
cd your-project
git submodule add https://github.com/masa162/cmc-hugo-theme.git themes/cmc-hugo-theme
```

### 3. 開発サーバーの起動

```bash
hugo server -D
```

ブラウザで `http://localhost:1313` にアクセス

## 推奨ディレクトリ構造

```
your-manga-project/
├── content/
│   ├── _index.md
│   ├── episodes/
│   │   ├── _index.md
│   │   ├── episode-01.md
│   │   └── episode-02.md
│   ├── characters/
│   │   ├── _index.md
│   │   ├── character-01.md
│   │   └── character-02.md
│   └── settings/
│       └── world-setting.md
├── themes/
│   └── cmc-hugo-theme/    # このテーマ（submodule）
├── hugo.toml
├── Makefile                # ビルドスクリプト（推奨）
└── .gitignore
```

## 設定例

### hugo.toml の基本設定

```toml
baseURL = '/'
languageCode = 'ja'
title = 'My Manga Project'
theme = "cmc-hugo-theme"

[params]
  # 全セクションをメニューに表示
  BookSection = "*"
  
  # GitHubリポジトリ設定
  BookRepo = "https://github.com/yourusername/your-project"
  BookEditPath = "edit/main/content"
  
  # 検索機能を有効化
  BookSearch = true
  
  # 目次を表示
  BookToC = true

# メニュー設定（オプション）
[[menu.main]]
  name = "エピソード"
  pageRef = "/episodes"
  weight = 10

[[menu.main]]
  name = "キャラクター"
  pageRef = "/characters"
  weight = 20
```

## エピソード・キャラクターのフロントマター

### エピソード例

```yaml
---
title: "第1話：タイトル"
date: 2024-01-01
draft: false
tags: ["act1", "第1話"]
categories: ["エピソード"]
episode_number: 1
weight: 10
---
```

### キャラクター例

```yaml
---
title: "キャラクター名"
date: 2024-01-01
draft: false
tags: ["メインキャラクター"]
categories: ["キャラクター"]
character_type: "main"
weight: 10
---
```

## ビルド・デプロイ

### ローカルビルド

```bash
# ビルド（public/に出力）
hugo --minify

# 開発サーバー（ドラフト含む）
hugo server -D
```

### Makefile 例

```makefile
.PHONY: build serve clean

build:
	hugo --minify

serve:
	hugo server -D

clean:
	rm -rf public/ resources/
```

### .gitignore 例

```
/public/
/resources/_gen/
.hugo_build.lock
.DS_Store
```

## カスタマイズ

このテーマを直接編集せず、プロジェクト側の `layouts/` ディレクトリでオーバーライドすることを推奨します。

```
your-project/
├── layouts/
│   ├── _default/
│   │   └── single.html    # テーマのレイアウトをオーバーライド
│   └── partials/
│       └── custom-header.html
```

詳細なカスタマイズ方法は [オリジナルのhugo-bookドキュメント](https://github.com/alex-shpak/hugo-book) を参照してください。

## ライセンス

MIT License

このテーマは [hugo-book](https://github.com/alex-shpak/hugo-book) by Alex Shpak をベースにしています。

## クレジット

- **Original Theme**: [hugo-book](https://github.com/alex-shpak/hugo-book) by Alex Shpak
- **Customized for**: Creative Media Collection (CMC) manga projects
- **Maintainer**: Masayuki Nakayama ([@masa162](https://github.com/masa162))

## 関連リンク

- [Hugo Documentation](https://gohugo.io/documentation/)
- [Original hugo-book Theme](https://github.com/alex-shpak/hugo-book)
- [CMC Project](https://github.com/masa162/cmc)

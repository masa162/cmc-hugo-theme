# CMC Hugo Theme - Templates

このディレクトリには、新しいマンガタイトルのリポジトリを作成する際のテンプレートファイルが含まれています。

## テンプレートファイル一覧

| ファイル名 | 説明 | コピー先 |
|-----------|------|---------|
| `template.gitignore` | Git除外設定 | `.gitignore` |
| `template.Makefile` | ビルドスクリプト | `Makefile` |
| `template.hugo.toml` | Hugo設定ファイル | `hugo.toml` |
| `template.archetypes.episode.md` | エピソードテンプレート | `archetypes/episode.md` |
| `template.archetypes.character.md` | キャラクターテンプレート | `archetypes/character.md` |
| `template.README.md` | プロジェクトREADME | `README.md` |

## 新規タイトルリポジトリの作成手順

### 1. GitHubで新しいリポジトリを作成

例: `blue-moon-madness`

### 2. ローカルで初期化

```bash
# 新しいHugoサイトを作成
hugo new site blue-moon-madness
cd blue-moon-madness

# Git初期化
git init

# テーマをsubmoduleとして追加
git submodule add https://github.com/masa162/cmc-hugo-theme.git themes/cmc-hugo-theme
```

### 3. テンプレートファイルをコピー

```bash
# .gitignore
cp themes/cmc-hugo-theme/docs/template.gitignore .gitignore

# Makefile
cp themes/cmc-hugo-theme/docs/template.Makefile Makefile

# hugo.toml（既存のhugo.tomlを上書き）
cp themes/cmc-hugo-theme/docs/template.hugo.toml hugo.toml

# archetypes
cp themes/cmc-hugo-theme/docs/template.archetypes.episode.md archetypes/episode.md
cp themes/cmc-hugo-theme/docs/template.archetypes.character.md archetypes/character.md

# README
cp themes/cmc-hugo-theme/docs/template.README.md README.md
```

### 4. 設定ファイルを編集

`hugo.toml` を編集してタイトル名やGitHubリポジトリURLを設定：

```toml
title = 'Blue Moon Madness'
[params]
  BookRepo = "https://github.com/masa162/blue-moon-madness"
```

`README.md` を編集してプロジェクト名を置換。

### 5. 既存コンテンツを移行（該当する場合）

既存のcmcリポジトリからコンテンツをコピー：

```bash
# 例: Blue Moon Madness の場合
cp -r ../cmc/content/blue-moon-madness/* content/
```

コンテンツ内のディレクトリ構造を整理：
- `blue-moon-madness/episodes/` → `episodes/`
- `blue-moon-madness/characters/` → `characters/`
- その他のファイルは適切な場所へ配置

### 6. 初回コミット

```bash
git add .
git commit -m "feat: Initialize project with CMC Hugo Theme"
git branch -M main
git remote add origin https://github.com/masa162/blue-moon-madness.git
git push -u origin main
```

### 7. 動作確認

```bash
make serve
```

ブラウザで `http://localhost:1313` にアクセスして確認。

## コンテンツ構造の推奨

```
content/
├── _index.md          # プロジェクトトップページ
├── episodes/
│   ├── _index.md      # エピソード一覧ページ
│   ├── episode-01.md
│   └── episode-02.md
├── characters/
│   ├── _index.md      # キャラクター一覧ページ
│   ├── character-1.md
│   └── character-2.md
└── settings/
    ├── _index.md      # 設定一覧ページ
    └── world.md       # 世界観設定
```

## 新しいコンテンツの作成

### エピソード

```bash
hugo new episodes/episode-03.md
```

### キャラクター

```bash
hugo new characters/new-character.md
```

### 通常ページ

```bash
hugo new settings/new-setting.md
```

## トラブルシューティング

### テーマが読み込まれない

```bash
# submoduleを更新
git submodule update --init --recursive
```

### ビルドエラー

```bash
# キャッシュをクリア
make clean
make build
```

## 参考リンク

- [CMC Hugo Theme README](../README.md)
- [Hugo Documentation](https://gohugo.io/documentation/)
- [hugo-book Original Theme](https://github.com/alex-shpak/hugo-book)

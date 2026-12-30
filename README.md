# dotfiles

開発環境のセットアップに使う設定ファイル群。

## 構成

```
dotfiles/
├── common/              # 共通設定（Windows / WSL 両環境）
│   ├── git/             # Git 設定
│   ├── lib.sh           # リンク配置の共通処理
│   └── setup.sh         # 共通設定の配置
├── windows/             # Windows 専用設定
│   ├── powershell/      # PowerShell 7
│   ├── terminal/        # Windows Terminal
│   ├── sakura/          # Sakura Editor
│   └── setup.sh         # Windows 設定の配置
├── wsl/                 # WSL 専用設定
│   ├── ai/              # Claude Code / Codex 共通のカスタム指示
│   ├── bash/            # Bash（.bashrc / .bash_aliases）
│   ├── claude/          # Claude Code（権限・通知・設定）
│   ├── codex/           # Codex（権限・通知・設定）
│   ├── herdr/           # Herdr 設定
│   ├── install.sh       # WSL ツール導入
│   └── setup.sh         # WSL 設定の配置
├── docs/                # ドキュメント
│   ├── ai/              # Claude Code / Codex
│   └── setup/           # 環境構築
└── .gitignore
```

## クイックスタート

**Windows（Git Bash）:**
```bash
bash windows/setup.sh
```

**WSL（Ubuntu、初回）:**
```bash
bash wsl/install.sh
bash wsl/setup.sh
```

設定だけを再適用する場合は `bash wsl/setup.sh` を実行する。ツールの導入・更新は `wsl/install.sh` に分離している。

各設定ファイルが `~` 以下にシンボリックリンクで配置される。Git 設定は両環境に、Claude Code / Codex の設定は WSL に適用される。

スクリプト実行後、`~/.gitconfig.local` を作成して Git のユーザー情報（name / email）を設定すること。新しいブランチの初回 push は追跡先を自動設定し、fetch 時は削除済みのリモート追跡ブランチを整理する。詳細は各セットアップガイドを参照。

> 前提条件やトラブルシューティングは各セットアップガイドを参照。

## ドキュメント

- [Windows セットアップガイド](docs/setup/windows-setup.md) — 前提条件・インストール手順・注意点
- [WSL セットアップガイド](docs/setup/wsl-setup.md) — WSL ツール導入・設定配置・Herdr
- [Claude Code 運用ガイド](docs/ai/claude.md) — 設定ファイルの役割と運用方法
- [Codex 運用ガイド](docs/ai/codex.md) — 設定ファイルの役割と適用方法

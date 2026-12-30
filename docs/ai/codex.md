# Codex 運用ガイド

## 配置

| 管理元 | 配置先 | 内容 |
|--------|--------|------|
| `wsl/ai/AGENTS.md` | `~/.codex/AGENTS.md` | 共通のカスタム指示（方針・安全の境界） |
| `wsl/codex/config.toml` | `~/.codex/config.toml` | 承認・アクセス権・通知 |

`CODEX_HOME` を指定すると設定の配置先が変わります。認証情報や履歴を含むディレクトリ全体は置き換えません。
カスタムスキルはこのリポジトリでは管理しません。廃止した `commit`・`new-branch`・`review-pr`・`create-pr`・`simplify` は、`~/.agents/skills/` 配下でこのリポジトリを指すリンクだけを setup 時に削除します。

WSL で `bash wsl/install.sh` を実行して Codex CLI を導入し、ログインしたうえで設定を適用します。

```bash
bash wsl/setup.sh
```

Git と Claude Code の設定も適用します。既存の設定ファイルはリンクに置き換わるため、必要ならバックアップしてください。
実ディレクトリとの衝突は内容を削除せずエラーにします。設定変更後は Codex を再起動します。

## 運用

モデルと推論レベルは Codex の既定値を使用し、タスクに応じて選択します。
常時読む指示は全プロジェクト共通の基本方針と安全の境界だけに絞り、`wsl/ai/AGENTS.md` で Claude Code と共有します。
プロジェクト固有の構成や検証方法は各リポジトリの `AGENTS.md` に記述します。

## アクセス権

`default_permissions = "development"` で、通常はルートの読み取り、ワークスペースと一時ディレクトリの書き込みを許可します。
ワークスペースの `.env`、`.env.*`、`secrets/` へのアクセスは deny で拒否します。追加権限は `on-request` で要求します。

設定の読み込みは Codex CLI `0.159.0-alpha.3` で確認しています。名前付き権限プロファイルに対応する Codex が必要です。古いバージョンで認識されない場合は更新してください。
Linux などでの再帰 glob 展開は `glob_scan_max_depth = 8` に制限しています。深い階層や実行中に新しく作られた対象への適用は、プラットフォームとバージョンに依存するため完全な秘密情報の隔離とは扱わないでください。
サンドボックスを回避する起動オプションや承認した権限拡張でも保護範囲が変わります。

設定の定義は [公式スキーマ](https://github.com/openai/codex/blob/main/codex-rs/core/config.schema.json) を参照してください。

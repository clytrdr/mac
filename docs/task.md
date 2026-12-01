# Tasks

macOS環境構築（Ansible）のタスク。アイデアは[Ideas](idea.md)に

## Routine

- `/dependabot`実行

## Active

- Zed の日常開発向け設定を調整し、`roles/zed/files/zed/` に随時コミット

### PyCharm 完全移行（期限: 2026-12-06）

参考: `../back/docs/zed_marimo_migration.md`

- `roles/homebrew/vars/main.yml` から `pycharm` を削除し、ローカルの PyCharm をアンインストール（`brew uninstall --cask pycharm`）
- `roles/ai/files/global_instructions.md` の IDE 記載を PyCharm から Zed へ更新
- `roles/ai/vars/main.yml` から `pycharm` MCP サーバーを削除（各 AI CLI 側からも削除）
- `roles/ai/files/skills/pycharm/` を削除（`opendiff` へ一本化）
- `roles/ai/files/skills/clearcache/SKILL.md` の JetBrains キャッシュ掃除手順を見直し（必要に応じて Zed キャッシュを対象に追加）
- `roles/ghostty/` のテーマ（`JetBrains Darcula`）やコメントの PyCharm 参照を Zed に合わせるか検討
- `roles/git/templates/gitignore_global.j2` の JetBrains 除外設定を残すか整理するか判断
- `roles/zed/tasks/main.yml` の配布方式（シンボリックリンク維持 or `ghostty` と同じ `copy`/`template` 方式）を確定

## Waiting

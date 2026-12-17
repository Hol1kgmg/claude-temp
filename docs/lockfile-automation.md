# lockfile の自動更新 — セットアップ手順

lockfile の更新は Dependabot（[.github/dependabot.yml](../.github/dependabot.yml)）が担う。`flake.lock` は `nix` ecosystem が input ごとに、skill / rules の取得元（`apm.yml`）と `apm.lock.yaml` は `apm` ecosystem が取得元ごとに更新する（[ADR 0009](../adr/from-template/0009-declare-all-skill-sources-in-root-apm-yml.md)）。

skill / rules の取得元を更新する PR（`apm.yml` / `apm.lock.yaml` を変える PR）は auto-merge しない。`dependabot-review` スキルで差分をレビューし、`just apm-fix-lock <PR 番号>` で lock を直してから、`ci.yaml` の `check` が通ったものを手動でマージする。それ以外の PR（ツール系 input、GitHub Actions）は `dependabot-auto-merge.yaml` が auto-merge を設定し、`check` が通ればメジャー更新も含めてマージされる（[ADR 0004](../adr/from-template/0004-auto-merge-non-skill-dependabot-prs.md)）。auto-merge はテンプレートリポジトリでだけ動く。派生リポジトリにも `dependabot.yml` と workflow はそのまま降るが、auto-merge は動かず、すべての PR を `dependabot-review` スキルでレビューして手動でマージする。派生側で止める場合は各 `updates` エントリに `open-pull-requests-limit: 0` を書く。ファイルは同期対象なので削除しない。

閉じた Dependabot PR のブランチは `dependabot-branch-cleanup.yaml` が消す。PR が閉じたときに加え、週 1 回（月曜 09:00 JST）残りを掃除する。auto-merge のマージは `GITHUB_TOKEN` が行うため、closed では workflow が起動せず、リポジトリ設定のブランチ自動削除も働かないことがあるからだ。

**なぜこの構成なのかは [adr/from-template/0003](../adr/from-template/0003-update-skill-sources-via-dependabot.md) にある。**

## ブランチ保護

main を保護し、必須チェックに `check` を指定する。

設定しないと `nix flake check` が落ちている PR もマージできてしまう。Dependabot の PR は `pull_request` トリガーで `ci.yaml` を起動するため、必須チェックにしておけば検証を経ないマージは起きない。

## 手動更新

Dependabot を待たずに更新したいときは `just update` を使う。`nix flake update` の後に `nix flake check` が走る。1 つの input だけ進めるなら `nix flake update <input名>`。skill / rules は `apm update` で更新する。

## 既知の弱点

**Dependabot の `nix` 対応は 2026-04 に追加されたもので、plain git input の追従実績が少ない。** PR が立たない input があれば `just update` で補う。

**Dependabot の `apm` 対応は 2026-11 に追加されたもので、更新するのは ref 付きで直接書いた依存だけである。** ref のない依存、ローカルパス、`git:` 形式、別の `apm.yml` 経由の推移的な依存は更新しない。`cooldown` も効かないため、取得元の最新の commit で PR が立つ。

**Dependabot が使う apm が 0.34.0 で、手元と CI の 0.35.0 と lock の書き方がずれる。** ローカルパッケージの `content_hash` が消え、`deployed_files` も更新されないため、`just apm-fix-lock <PR 番号>` で直す。[dependabot-core#16792](https://github.com/dependabot/dependabot-core/pull/16792) がマージされれば不要になる。

`ci.yaml` は PR が持ち込んだ flake を `nix flake check` で評価する。secrets を持たず token も読み取り専用なので漏洩経路にはならず、公開リポジトリの GitHub-hosted runner には課金も発生しない。見知らぬ相手の初回 PR は GitHub 既定の first-time contributor 承認で止まるため、追加の設定は要らない。外部コントリビュータが実際に現れたら Settings → Actions の `Require approval for all external contributors` を検討する。

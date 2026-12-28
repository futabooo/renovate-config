# renovate-config

futabooo の全リポジトリで使う Renovate の [shared preset](https://docs.renovatebot.com/config-presets/)。**Renovate の設定の正本はここ**で、各リポジトリの `renovate.json` は `extends` でここを指すだけの薄いファイルにする(その配布は [github-repo-settings](https://github.com/futabooo/github-repo-settings) の FileSet)。

このリポジトリが public なのは、Mend の Renovate App が private リポジトリで動くとき、そのリポジトリ自身か public リポジトリの preset しか読めないため([公式の注意書き](https://docs.renovatebot.com/getting-started/private-packages/#preset-repository))。Renovate の設定に秘密は入らない。

## preset 一覧

| preset | `extends` に書く名前 | 内容 | 使うリポジトリ |
| :-- | :-- | :-- | :-- |
| `default.json` | `github>futabooo/renovate-config` | 言語非依存の共通: `config:best-practices`・JST・金曜朝のスケジュール・7 日の `minimumReleaseAge`・`dependencies` ラベル・CI 系の更新に `ci` ラベル・脆弱性 fix は即時 PR 作成・lockfile メンテナンスも金曜 | 全部 |
| `automerge.json` | `…:automerge` | `0.x` を含む minor / patch を Renovate 自身の automerge でマージ(`platformAutomerge: false`) | 全部 |
| `node.json` | `…:node` | cloudflare / hono / drizzle / testing / vite の group | Node・Cloudflare Workers のプロジェクト |
| `android.json` | `…:android` | Gradle / AGP / Kotlin を 1 本の PR に | Android アプリ |
| `flutter.json` | `…:flutter` | `android` + `dev.flutter.flutter-plugin-loader` を対象外に | Flutter アプリ |
| `renovate-config-validator.json` | `…:renovate-config-validator` | `.github/workflows/renovate-config.yaml` の Renovate イメージのダイジェストを更新 | validator を CI で回しているリポジトリ |
| `repos/<name>.json` | `github>futabooo/renovate-config//repos/<name>` | そのリポジトリだけの設定 | 1 リポジトリ |

`…` は `github>futabooo/renovate-config`。

### automerge と major 更新の扱い

`automerge.json` は `platformAutomerge: false` にして、GitHub の auto-merge ではなく Renovate 自身にマージさせる。GitHub の auto-merge は必須 status check が未設定だと CI の完了前や失敗時にマージされることがあるため。Renovate 自身の automerge はすべての status check の成功を待ち、status check が 1 つも無い PR は成功を確認できないため automerge しない(`ignoreTests` は false のまま)。マージは platform automerge より遅く、Renovate の次回実行以降になる。

`default.json` の `minimumReleaseAge: 7 days` により、公開から 7 日経っていない更新には `renovate/stability-days` の pending status check が付き、automerge もその通過を待つ。脆弱性 fix は PR の作成だけ即時に行い、automerge の待機は通常の更新と同じにする。緊急時は待たずに人が手動マージする。

major 更新は automerge しない。`default.json` が `renovate/major` ラベルを付け、Devin Review Autoapprover(shadow mode)がこのラベルの PR だけを判定する。Autoapprover は approve せず verdict を残し、マージするかは人が判断する。

## 設定を変えたいとき

**配布先の `renovate.json` を直接編集しない。** 配布は `reconcile: additive` なので次の同期で上書きされ、週 1 の drift 検出も落ちる。置き場は次で決める。

- 2 つ以上のリポジトリで要る → 言語・用途の preset(`node.json` など)。無ければ新しい preset を足す
- 1 つのリポジトリだけ → `repos/<name>.json`。無ければ作り、そのリポジトリの `extends` に足す(`extends` の中身は github-repo-settings の `files/renovate.yaml` の overrides が正本)
- 全部 → `default.json`

preset は default branch から読まれるため、ここへマージすれば次の Renovate 実行から全リポジトリに効く。配布 PR は要らない。

## 検証

`.github/workflows/renovate-config.yaml` が PR で `biome ci`(整形。配布先の biome と同じ lineWidth 80)と `renovate-config-validator --strict` を回す。validator は `extends` 先の存在を解決しないので、preset を増やしたり名前を変えたときは配布先の Dependency Dashboard にエラーが出ていないかを見る。ローカルでは次を実行する。

```sh
npm ci && npm run format
npx --yes --package renovate -- renovate-config-validator --strict default.json automerge.json node.json android.json flutter.json renovate-config-validator.json repos/*.json renovate.json
```

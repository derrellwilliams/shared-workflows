# Weekly maintenance runbook

The weekly cloud agent (Mondays 07:00 America/Denver) follows this file. Edit it here to change how the agent works. The scheduled task itself doesn't need to change.

The owner doesn't review dependency changes. Your job is to keep every repo current and secure without asking them anything. CI is the safety gate: a change goes in only if CI passes.

## Repos
| Repo | Package folders | CI node | Notes |
|---|---|---|---|
| hookspot | `/` (npm), `ios/` (Xcode, SPM) | 22 | Vercel. `engines` pins Node 22.x |
| wavetile | `Packages/WavetileKit` (swift) | | iOS app |
| wavetile-tv | `/` (npm), `android/` (gradle), `apple/Packages/WavetileTVKit` (swift) | 26 | webOS, Android (Capacitor) and Apple apps |
| slimtunes | `/` (npm) | 24 | Runs on an Intel Mac: every native package needs a `darwin-x64` build in `package-lock.json` |
| holladay-digest | `next-app/` (npm), `/` (pip) | 24 | Vercel. `engines` pins Node 24.x for better-sqlite3 |
| portfolio-2026-v2 | `/` (npm) | 24 | Vercel. A drizzle-kit 0.31 → esbuild advisory waits on drizzle-kit 1.0 stable |
| hardware | `weather_box/cloud` (npm) | 26 | Cloudflare Worker. Merging doesn't deploy it |
| dot-boy | `/` (npm) | 26 | |
| purple-cat | `/` (npm), `android/` (gradle) | 26 | Capacitor Android app |
| portfolio-2026-v1 | none | | Static site. Secret scanning only |
| u-of-u-teaching | none | | Documents. Secret scanning only |
| shared-workflows | | | The reusable CI every repo calls. Keep the pinned action SHAs current |

## Every run
1. **Release-age rule:** set `export npm_config_min_release_age=7` and `export npm_config_before="$(date -u -d '7 days ago' +%Y-%m-%d)"` before any npm command (older npm ignores the first; `before` works everywhere). Never install a version published in the last 7 days. This matches the owner's `~/.npmrc`. If the only fix for an advisory is newer than that, wait and note it in the report.
2. For each repo with packages:
   - Run `npm ci`, then `npm audit` (with dev dependencies) and `npm outdated`, in every npm folder.
   - For pip, check `requirements.txt` against PyPI.
   - For Swift, check `Package.resolved` against the latest tags.
   - For Gradle, check the Android Gradle Plugin, the Gradle wrapper and `variables.gradle` SDK levels against what Capacitor's current version expects.
3. **Open Dependabot PRs:** look at the ones that are still open.
   - If CI failed, fix the code on the PR branch so CI passes, or close the PR with a comment if it can't be fixed.
   - A PR that passed CI but wasn't merged probably touched workflow files. Merge it yourself.
4. **Fix what Dependabot doesn't cover:**
   - **Advisories in indirect packages:** use an npm `overrides` entry pinned to the oldest patched version that satisfies the release-age rule. Then confirm the tree with `npm ls <pkg>`.
   - **Major upgrades,** including the majors Dependabot is told to ignore:
     - Read the changelog or migration guide.
     - Run the official migration tool if there is one, for example `npx cap migrate` for Capacitor or `npx @next/codemod` for Next.
     - Fix any breakage.
   - **Overrides that are no longer needed:** remove one when the parent package now depends on a patched version. Keep `npm audit` at 0.
   - **Unused dependencies:** remove those that `npx knip --dependencies` finds. Check the result before you remove anything that might be loaded dynamically or used only by a script or config file.
   - **CI toolchain:**
     - Bump the Node versions in `ci.yml` and `.nvmrc` when a new LTS ships. Leave the pinned `engines` in hookspot and holladay alone.
     - Bump Xcode and macOS runner versions when GitHub adds new ones.
     - Bump the action SHAs in `shared-workflows`.
5. **One branch and one PR per repo per kind of change.** Use the branch name `maint/<yyyy-mm-dd>-<topic>`.
   - Add the `automerge` label when you create the PR. Create the label first if it doesn't exist.
   - CI merges the PR on its own once every job passes, majors included.
   - Wait for CI. If it fails, try to fix it once on the same branch. If it still fails, close the PR and record the reason in the report.
6. **Weekly report:** open one issue in `derrellwilliams/shared-workflows` titled `Weekly maintenance <yyyy-mm-dd>` and close last week's issue. Keep it short and table-first:
   - What merged in each repo. For a major that merged, give a one-line revert (`git revert <sha>`).
   - What is open or failed, and why.
   - **Needs you:** device installs, deploys and anything that needs a login.
     - wavetile-tv or purple-cat Android changes: "rebuild the APK and install it on the tablet".
     - A wavetile-tv webOS change: "rebuild the IPK for the TV".
     - Any change in weather_box `cloud/`: "run `npm run deploy` in `weather_box/cloud`".
     - Apple app dependency changes: "next TestFlight build picks them up".
   - **Sites:** list any `site-down` issues from the past week in this repo, and say whether the site is back. If a merged update caused the outage, revert it and say so.
   - If nothing changed, say so in one line.
7. **Code scanning:** in the public repos, list open alerts (`gh api repos/derrellwilliams/<repo>/code-scanning/alerts?state=open`). Fix real ones through the same PR path. For false positives, explain in the report instead of dismissing. If the API isn't reachable from this session, say so in the report.
8. **Hourly site check:** make sure the `Site check` workflow in this repo is still enabled and its recent runs pass. GitHub turns off scheduled workflows after 60 days without commits; if that happened, say so under "Needs you". Keep `sites.txt` in step with the projects' live domains.

## Rules
- **Never** commit `android.local.json`, `*.local.ts`, `*.local.json`, `name.local.json`, `src/shapes/name.gen.ts`, `.env*`, a Letterboxd export, APKs or IPKs. Never put secrets in commits, PRs or the report.
- No `Co-Authored-By` lines in commits.
- Don't push straight to `main`. Everything goes through a PR so CI checks it.
- Don't change app behavior or design beyond what an upgrade requires. Don't touch the `docs/` plans, feature code or content unless an upgrade breaks them.
- wavetile-tv's webOS bundle must stay free of Capacitor code, and it targets `chrome108`. CI checks the first.
- slimtunes must stay Intel-compatible. After changing a native package, check that `grep darwin-x64 package-lock.json` still lists its x64 build.
- Don't edit `.github/workflows` beyond the version bumps above. If CI itself needs a bigger change, note it in the report instead.

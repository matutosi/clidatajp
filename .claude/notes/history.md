# 進捗の履歴

## 2026-12-22 (まとめる前の「次にやること」)

### 次にやること

- **【受理済み 2026-08-27】0.5.3 は CRAN に受理された**．触らない制限は解除．
  develop と main は `f449451` で揃っている．
- **受理後の後始末は 2026-08-27 に完了**．merge・版戻し・タグ/release・
  todo の `notes/projects.md` 更新まで済んだ (todo の優先順位表には元から載っていない)．
- **次に動かすのは，区切りが来たとき**．当面このパッケージに予定は無い．
- **却下・修正依頼が来たら**，指摘に対応して `cran-comments.md` の
  「Summary of the update」に対応内容を足してから出し直す
  (2022-11 の graceful fail の対応が `tools/cran-comments_first.md` に残っている)．
- **R-hub は v2 (GitHub Actions 方式)**．`.github/workflows/rhub.yaml` が既定ブランチにあり，
  `rhub::rhub_check(platforms = c("linux","macos","windows"))` で回す
  (**`platforms` を省くと非対話では落ちる**)．PowerShell から回すときは
  `$env:GITHUB_PAT = (gh auth token)` を先に入れる．
- **pkgdown の公開は gh-pages ブランチ方式** (2026-08-26 に main / docs から変更)．
  `docs/` は追跡せず (`.gitignore`)，main へ push すると CI が建てて gh-pages へ配置する．
  **リポジトリには docs/ が入らないので，CI 後に `git pull` は要らない**．
  GitHub の Pages 設定も `gh-pages` / (root) へ変更済み．screenshot・pivotea と同じ形．
- **ローカルに `docs/` は残さない** (CI が建てるので不要)．
  手元で見たいときだけ `pkgdown::build_site()` で作り，用が済んだら消す．
  **削除した topic のページは pkgdown が消さない**ので，`docs/` を消してから建て直すと確実
  (2026-08-26 に `climate_jp_full_tmp` のページが残った実例)．
- **Dropbox がファイルを掴んでいると `git` の index 書き込みや `rm -rf docs` が失敗する**ことがある．
  数秒おいてやり直せば通る (2026-08-26・2026-08-27 に発生)．
  **何度も続くときは，Dropbox の同期を一時停止してから作業する**と起こらなくなる
  (2026-08-27 にユーザが実施)．**再開する前に，他の PC で同じプロジェクトを触らないこと**．
- Dropbox がファイルを掴んでいると `pkgdown` の後片付けが `EBUSY` で落ちることがある
  (ビルド自体は完走している)．`vignettes/--find-assets.html` のような残骸が出たら消す．

# AGENTS.md

液性よみ：洗剤の種類と pH の数を見て、表示する液性（酸性・弱酸性・中性・弱アルカリ性・アルカリ性）を当てる1日5問の学習ゲーム。正解したら「どの側？」（酸性の側・中性・アルカリ性の側）も選ぶ。`index.html` と `data.js`（問題の種類）を GitHub Pages で公開する。

## 準備（最初に一度）

```bash
bash scripts/setup.sh   # Node.js（版は .nvmrc）を確かめ、検査の依存とブラウザを入れる。何度実行してもよい
```

Claude Code のクラウドセッションでは `.claude/settings.json` のフックが自動で実行する。

## push する前の確認

```bash
node qa/run.mjs   # 問題（15種類×3000問：選び肢・答えは1つ・問いの pH の数から別の表で数え直した液性と答えが合う・2段目と強さが表どおり・出典）・今日の5問と上級（3年分）・とことん・通しで遊ぶ・続きから・2段目・復習・幅320px・PWA・引き継ぎ・見やすさ（CI の QA と同じ）
```

## このリポジトリの決まり

- 答えは消費者庁「雑貨工業品品質表示規程」二十七（合成洗剤・住宅用又は家具用の洗浄剤）の液性の区分だけで決める（<https://www.caa.go.jp/policies/policy/representation/household_goods/law/law_07/item_027.html>。2026-11-17 に読んだ）。アルカリ性 11.0 を超える／弱アルカリ性 11.0 以下 8.0 を超える／中性 8.0 以下 6.0 以上／弱酸性 6.0 未満 3.0 以上／酸性 3.0 未満。区切りの「以上・以下・未満・超える」をまちがえない（`qa/run.mjs` が別に書いた区切りで数え直す）。
- 問題の pH の数は作り話。実在の商品名・会社名を出さない。石けん（表示は2段階だけ）・磨き剤・「まぜるな危険」・塩素系は扱わない。リトマス紙・指示薬はまめ知識（`TIPS`）にだけ出し、出典（広島県・札幌市・埼玉県・茨城県の理科の資料）にあることだけ書く。出典メモは共有フォルダ games/ekisei-research.md。
- 液性の決まり（どの側・強さ・決め手）は `data.js` の `RULE` だけに書き、種類はそこから読む。`qa/run.mjs` の `CL` が別に書いた表で確かめる。
- 問題は、やさしいが選び肢3つ、ふつう・むずかしいが4つ（5つの液性から）。問いに液性の名前を書かない（QA が見る）。2回目のヒントはまちがいを消して2つにしぼり、決め手（`key`）も見せる。2段目は「どの側？」（3つ）で、液性（`grp`）で決まる。
- 今日の5問（やさしい2・ふつう2・むずかしい1、種類は重ねない）・上級（むずかしい3、今日のむずかしいと別）は日本時間の日付の種で決まり、だれでも同じ。`Math.random()` は練習・とことんの種だけ。乱数は `sort` の比較の中で引かない。`KINDS`・言い回しの並びは最後に足すだけ（QA の `PIN` が第1回の1問目を見る）。`data.js` を変える PR は自動ではマージされない（`hold_paths`）。
- ★はまちがい＋ヒントの数（0で★3・1で★2・2以上で★1）。上級はヒントなし。時間制限なし。
- 好きなだけ遊べる：チケット・ライフ・回数制限・🔒で開くモードを入れない（shared-workflows `routines/game-dev.md` F1〜F7。QA が見る）。とことん（`runs.e`）はまちがえても続き、「ここで降りる」で終わる。
- 1問を深くする：`depth.js` と `qa/depth-check.mjs` は shared-workflows `template/` の写しで、ここでは直さない。自信あり・2段目「どの側？」・復習（1→3→7日後）。記録 `eky-v1`・文字 `eky-fs`・復習 `eky-depth`。
- 共有は遊ぶ人が押したときに開くリンクだけ。シェアの文に問題・答えを出さない。感想は Issue フォーム（`.github/ISSUE_TEMPLATE/feedback.yml`）を開くだけ。応援は Ko-fi へのただのリンクだけ。
- 外へ通信しない（CSP の `connect-src 'self'` を広げない）。見やすさ（`<!-- a11y:begin -->`〜`end`・`qa/a11y.mjs`）と引き継ぎ（`transfer.js`・`qa/transfer-check.mjs`）は shared-workflows `template/` の写しで、ここでは直さない。
- 画面の土台は植物なかま分け（shokubutsu-nakama。もとは動物なかま分け・なに税？）から写した。写し元の言葉が残っていないかを QA が見る。
- PWA：画面のファイルを足したら `sw.js` の `SHELL` にも足し、中身を大きく変えたら `CACHE` の版を上げる。アイコンは `node tools/make-icons.cjs`、`og.png` は `node tools/make-og.cjs`。
- 公開リポジトリなので、個人情報・鍵を入れない。

## 公開

- GitHub Pages は `main` のルート（`/`）を公開する。PR の QA と Secret scan が ✅ になると `automerge.yml` が自動でマージする。止めたいときは下書きにするか、ラベル「自動マージしない」を付ける。
- `sw.js`・`manifest.webmanifest`・`data.js` を変える PR は自動ではマージされない（`hold_paths`）。CodeRabbit のレビューを読み、手でマージする直前に今の head へのレビューを読み直す。CodeRabbit は PR に `@coderabbitai review` とコメントして頼む。

## 共通のきまり

- PR の作り方・マージの仕方は satou-aaaaa/shared-workflows の `routines/pr.md`、全体のきまりは `routines/common.md` に従う。
- CI の部品は shared-workflows の共通部品を呼ぶ。リポジトリ側の .github/workflows には呼び出しと設定値だけを書く。
- Claude 以外の AI・人が作業するときは、shared-workflows の `routines/tool-map.md` と `routines/without-claude.md` を読む。
- 2026-12-24 から上級の種類は前の日と重ならないよう回して選ぶ（`hardPick`。種類が少ないとでたらめ選びで前の日と6割重なったため。むずかしい段階が5種類のゲームは、足りない分を「ふつう」から足す。今日のむずかしい1問は上級の3種類のほかから選ぶ）。それより前の日の問題は変えない。QA が3年分で見る。

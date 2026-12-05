# 自動で動いているもの一覧

増やす・止める・時刻を変えるときは、このファイルも直す。最終確認：2026-12-05（11/29〜12/5：PC の同期・AddOn エージェント・朝のブリーフは7日とも動いた。週次振り返り 11/29 は動いた）

## 毎日

| 時刻 | 名前 | どこで動く | やること | 結果の置き場所 |
|---|---|---|---|---|
| 6:00 | AddOn広報リサーチ | Grok Bot（ルーティン） | `to-grok/` の依頼を読み、X の公開情報から募集・集客の材料と投稿の下書き。投稿・いいね・DM はしない | Grok Bot のチャットと、ドライブ `00_AI_Hub/exchange/to-claude/`（docs/exchange.md） |
| 6:10 | life-os-google-health | PC（タスク スケジューラ） | Pixel Watch のデータを取得し、日次ログに睡眠・就寝/起床・歩数・安静時心拍・HRV・SpO2・体重・運動を書く（2026-11-20 から健康は通常の記録）。続けて募集掲載のページと YouTube の数字を取る。動いた記録を残す | `logs/daily/`、`domains/addon/agent/obs/listings.json`・`youtube.json`、`status/pc-sync.json` |
| 6:23 | AddOn エージェント | Claude 定期実行（クラウド） | 募集・本番・発信の点検と判断。応募への返信の下書き、期限の段階分け、打ち手の準備。月曜は3つの立場のAIで検討会。通知は最優先のときだけ（ふだんは 6:47 のブリーフにまとめる） | `domains/addon/agent/status.md`、`status/approvals.md` |
| 6:47 | life-os 朝のブリーフ | Claude 定期実行（クラウド） | 受信箱の整理（要返信・返事待ちのラベル、返信の下書き）、カレンダー・Gmail・記録から今日のブリーフ（AddOn の最優先・警告を含む）、続けて現状まとめ | `logs/daily/今日.md`、`status/inbox.md`、Gmail のラベル「life-os/要返信」「life-os/返事待ち」、`status/now.md`、スマホの画面（Claude Docs）、司令室（artifact、2026-12-05 から）、通知 |


## 毎週

| 時刻 | 名前 | どこで動く | やること | 結果の置き場所 |
|---|---|---|---|---|
| 土曜 20:13 | life-os 仕組みの点検 | Claude 定期実行（クラウド） | 各仕事が動いたか、うるさい・足りない・壊れているところを見つけ、直せるものは直す。大きな変更はブランチを作って承認待ちへ | `reviews/system/`、`docs/backlog.md`、通知 |
| 日曜 20:47 | life-os 週次振り返り | Claude 定期実行（クラウド） | 1週間の数字・AddOn・来週の山場とフォーカス候補 | `reviews/weekly/`、通知 |

## 本番ごと（1回だけ）

| 時刻 | 名前 | どこで動く | やること | 結果の置き場所 |
|---|---|---|---|---|
| 12/25（金）20:13 | AddOn 本番前日パック（12/26 ハートフル） | Claude 定期実行（クラウド、1回だけ。11/28 の分は終了） | 本番の時間・集合・天気・足・会場の返事・残りの準備・持ち物を1枚に。スキル concert-eve は main に無く、枝 claude/project-thread-7hbcwi から読む（この枝は消さない） | `domains/addon/events/本番.md` の「前日パック」 |

## 自分で送ると動くもの

| 送り方 | どこ | やること |
|---|---|---|
| 「記録 ◯◯」、食事の写真 | スマホの Claude Code（life-os） | inbox に保存（quick-log） |
| 「恋愛記録 苗字」＋【記録】 | スマホの Claude Code（**love-coach** リポジトリを開く） | love-coach の `profiles/苗字/記録.md` に追記 |
| 「A1 OK」「A1,A3 OK」「A1 なし」 | スマホの Claude Code（life-os） | 承認待ちを実行・取り下げ（approve） |
| 「D1 外す」など | スマホの Claude Code（life-os） | AddOn の決めてほしいことを決定として反映（approve） |
| 「期限 ◯◯ 日付」 | スマホの Claude Code（life-os） | 生活の期限の台帳（domains/life/deadlines.yaml）に足す |
| 「改善 ◯◯」 | スマホの Claude Code（life-os） | 改善の一覧（docs/backlog.md）に足す |
| 「grok」＋Grok の結果を貼る | スマホの Claude Code（life-os） | inbox に保存。AddOn エージェントが翌朝読む |
| LINE のトーク履歴を添付 | Claude アプリの「恋愛コーチ」プロジェクト | 相手の気持ちの読み取りと次の一手 |
| 「記録 健康 ◯◯」（体調・通院・薬・検査値） | life-os_総合 プロジェクト／スマホの Claude Code（life-os） | `domains/health/log.md` と日次ログに記録（quick-log） |
| 「体どう？」「何食べよう」、食事の写真 | life-os_総合 プロジェクト | 体の数字と食事から今日の提案（health-coach） |

## life-os 以外で動いている定期実行（参考）

| 時刻 | 名前 |
|---|---|
| 6:46・21:46 | 金のなる木 |
| 7:47 | 競馬：前日の振り返りと線の点検 |
| 14:13 | 競馬：研究を1つ進める |
| 9〜21時の毎時37分（14時を除く） | 競馬：手紙の返事を見る |
| 毎月1日 | Mac ストレージ月次点検 |

## 止めたもの

- 2026-12-02 停止：競馬研究の一歩（8:33・21:33）。7:47・14:13・毎時の3つに分けた（life-os 以外）

- 2026-11-18 削除：毎朝のブリーフィング（5:50）、AddOn 募集チェック（7:00）、AddOn AI強化策チーム 朝会議（6:47）。朝のブリーフと重複していたため。募集チェックの点検項目は `domains/addon/agent-notes.md` に移した

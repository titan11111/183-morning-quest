# 183-morning-quest 設計書（SPEC）

作成: 2026-07-06 ｜ 4段ゲート: 批評✅→設計書(この文書)→実装→learnings

## コンセプト

ポケカ風カード収集の射幸性を「朝の習慣化」に転用した子ども向けスマホWebアプリ。
チェックフォームではなく「毎朝ログインしたくなるゲーム」。iPhone Safari・縦画面・親指操作。

## 批評ゲートでの決定事項

| 論点 | 決定 |
|---|---|
| Slack連携 | 受信(応援コメント)はv1ローカル登録制。送信はIncoming Webhook対応 — URLは設定画面入力→localStorage保存。**コードにトークン・URLを埋めない**（公開リポジトリ安全） |
| ポケカIP | 実在カードは使わない。オリジナル「モーニングモンスター」60種（絵文字アート＋CSSホロ演出）。レア度表記のみ踏襲(N/R/RR/SR/SAR) |
| 時間ゲート | チェックは終日可能。**時間内(7:30-8:30)ボーナス⭐+1**方式で「間に合わなかった日に全部無駄」を回避。親用「じかんフリーモード」あり |

## ゲームループ（経済設計）

- タスク3種（🏫学校/📚自習室/✏️漢検勉強）: 各チェック=⭐1＋EXP20
- 全達成ボーナス: ⭐1＋EXP20 ／ 時間内開始ボーナス: ⭐1
- **⭐3でパック1個に自動変換**（最短で毎日1パック＝日次報酬が途切れない）
- パック=カード5枚。排出率 N60% R25% RR10% SR4% SAR1%。5枚目はR以上確定（天井）
- レベル: 次レベル必要EXP = Lv×100
- 連続日数🔥: 1タスク以上達成した日が連続

## 画面構成（タブ5つ・1画面完結・スクロール最小）

1. **ホーム**: ヘッダー(日付/時計/受付時間/カウントダウン)・プレイヤー(Lv/EXPバー/🔥)・⭐表示・チャレンジ開始→チェックリスト・パック開封・家族応援コメント・Slack送信📮
2. **ずかん**: 60種グリッド。未所持はシルエット。所持数・コレクション率
3. **カレンダー**: 当月 ○(全達成)/△(一部)/×(未達成)・連続記録
4. **じっせき**: ミッション(学校4日/自習室2回/漢検合格/30日連続)＋実績バッジ7種
5. **せってい**: ニックネーム・効果音・ダークモード・じかんフリーモード・家族コメント管理・Webhook URL・漢検バッジ付与(親用)・データリセット(二重確認)

## ios-game-base 鉄則の適用と例外（DOMアプリ型のため）

- 適用: viewport meta(user-scalable=no/viewport-fit=cover)・tap-highlight透明・dblclick/contextmenu防止・WebAudio unlock(pointerdown once)・safe-area(タブバー)・index.html名・3MB鉄則
- **例外**: `touch-action: none` は使わない → `touch-action: manipulation`（ダブルタップズーム防止と図鑑スクロールを両立）。global touchstart preventDefault も同理由で不使用
- 音: 音声ファイルゼロ。効果音は全てWebAudio合成（タップ/スター/レベルアップ/パック/レア）→ 合計サイズはHTML1ファイルのみ

## データ設計（localStorage `mq-save-v1`）

```
{ nick, level, exp, starsBank, starsTotal, packs, packsOpened,
  cards: {id: 枚数}, records: {"YYYY-MM-DD": {done:[ids], full:bool, inWindow:bool}},
  streak, bestStreak, kanken: {challenged, passed}, achievements:[...],
  comments:[...], webhookUrl, notifLog:[...],
  settings:{sound, dark, freeTime}, today, checkedToday:[ids], startedAt }
```

## v2候補（今回はやらない）

- 141-morning-challenge方式のVercel APIで家族コメント双方向化
- titans-core.js完成後の共通処理差し替え
- カード絵の差し替え（絵文字→ドット絵）

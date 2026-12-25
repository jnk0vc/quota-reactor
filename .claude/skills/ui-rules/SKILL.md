---
name: ui-rules
description: UIを作る時の必須ルール。画面の新規作成、UIの修正、見た目のレビューのときに必ず読む。AIっぽい量産UIを避けるための10項目。
---

# UIを作る時の必須ルール

画面を新しく作るとき、既存のUIを直すとき、見た目をレビューするときは、次の10項目を必ず守る。

出典: gokhan（@gkurttech）の動画「How to unslop your UI, part 1」
https://x.com/gkurttech/status/2136014514784989589

動画は、インターフェースがAI生成っぽく見える10個の癖と、それぞれの直し方を、修正前と修正後の画面で見せている。以下はその内容を、このリポジトリでUIを作るときのルールとしてまとめたもの。動画にナレーションはなく、見出しと画面の変化から読み取っている。

## 1. 色付きの左ボーダーを付けない

一覧の各行の左端に、青・黄・緑・紫・赤のような色付きの縦線を付けない。動画の修正前は、パン屋の注文一覧で、行ごとに違う色の左ボーダーが付いている。修正後は、その線がなくなり、行は背景と余白で区切られている。

## 2. 余計な説明文を消す

見出し、ラベル、ボタンの下に、書いてあることを言い換えただけの説明を置かない。動画の修正前は、取引のエクスポート画面に、次のような文が付いている。

- 「Exporting lets you take your transactions out of Fernway and save them to a file that you can open in other tools.」
- 「Choose the account you would like to export transactions from.」
- 「Only transactions inside this range will be included in your file.」
- 「CSV works best for spreadsheets. PDF works best for printing.」
- 「Clicking this button will start your export. Your file will download automatically when it is ready.」

修正後は、見出し「Export transactions」、ラベル（Account / Dates / Format）、入力、ボタンだけが残る。ラベルと入力で足りる説明は消す。

## 3. モーダルを重ねない

モーダルの上に、さらにモーダルを出さない。動画の修正前は、予定の作成モーダルから「Add guests」、その上に「Create group」、さらにその上に「Discard this group?」と、モーダルが重なっている。修正後は、ゲストは同じモーダルの入力欄にチップとして入り、候補もその下に出る。補助の操作は、別のモーダルを重ねず、今開いているモーダルの中で済ませる。

## 4. 文言は平易に書く

雰囲気だけの見出しやボタンにしない。動画の修正前は、ファイル画面に次の文言がある。

- 見出し「Your files, finally free」、ボタン「Let's go!」
- 「Room to breathe」
- 「Sleep well tonight」
- 「Better together, not apart」
- 「Goodbye, clutter!」

修正後は「Files」（Upload files）、「Storage」、「Backups」（Back up now）、「Shared folders」（Share folder）、「Deleted files」（Delete forever）になっている。その場所が何で、ボタンを押すと何が起きるかを、そのまま書く。

## 5. 一度批評して、さらに削る

作ったあとにもう一度見て、判断に要らない要素を削る。動画の修正前は、予約一覧に次のものが付いている。

- あいさつ「Welcome back, Sam. Here is what is happening today.」
- 件数・稼働率・評価の数字カード（128 Bookings、94% Occupancy、4.8 Rating）
- 「All / Upcoming / Past / Cancelled」のフィルタ
- 各行の「Booked 3 days ago on the website」

修正後は、これらがすべて消え、予約者、場所、日付と「Add booking」だけが残る。

## 6. バッジは例外だけに付ける

普通の状態にまでバッジを付けない。動画の修正前は、配送一覧のすべての行に「Delivered」「On time」「Delayed」の色付きバッジが付いている。修正後は、例外である「Delayed」だけがバッジで残り、配達済みや予定どおりの行は、日付の文字だけで状態を示している。

## 7. 読み込みでレイアウトをずらさない

画像や、あとから出る要素のために、場所を先に確保する。動画の修正前は、部屋の写真が表示されたあと、その下に細い帯が現れ、見出し、料金、日付、予約ボタンが押し下げられる。修正後は、写真の領域が最初から確保されていて、下の内容の位置が動かない。

## 8. 行全体をクリックできるようにする

一覧の行は、端にある小さな「View」だけを押させるのではなく、行全体を押せるようにする。動画の修正前は、患者一覧の右端に枠付きの「View」ボタンがある。修正後は「View」がなくなり、行の右端にシェブロンが付き、ホバーした行全体に薄い背景が付く。

## 9. 実際のアプリを見て、並びを合わせる

同じ種類の画面を、実際によく使われているアプリで確かめてから並べる。動画では、スマホ画面のワイヤーフレームを並べ、下のほうの操作位置を見比べている。修正前のチェックアウトは、合計金額が画面の上のほう、入力欄より前にある。修正後は、合計が入力欄のあと、注文ボタン「Place order」の直前に移っている。

## 10. スケルトンは1種類にして、本番の形に合わせる

読み込み中の表示を、途中で別の形に切り替えない。動画の修正前は、メッセージ一覧の読み込み中に、まず四角いカードが格子状に並び、次に「No messages yet」が出てから、実際の一覧が表示される。修正後は、実際の行と同じ骨格、つまり丸いアバター、名前の行、本文の行、右端の時刻、を並べたスケルトンを1つだけ出してから、一覧が表示される。

## 出す前の確認

- 行の左に色付きボーダーがないか
- ラベルやボタンの言い換えにすぎない説明文が残っていないか
- モーダルの上にモーダルが重なっていないか
- 見出しとボタンが、雰囲気ではなく中身を言っているか
- あいさつ、数字カード、使わないフィルタ、補足文が残っていないか
- 普通の状態にまでバッジが付いていないか
- 読み込みの前後でレイアウトが動かないか
- 一覧の行全体が押せるか
- 同じ種類の実際のアプリと、情報の並びがずれていないか
- 読み込み中のスケルトンが1種類で、本番の行と同じ形か

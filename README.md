# Ta Thai Kitchen 開催日データ

ホームページ（ta-thai-kitchen.com）が読み込む開催日のファイルです。

- `events.json` … 開催日の一覧。毎朝、RESERVA予約サイト（reserva.be/tathaikitchen）の各メニューの日程カレンダーから、予約できる日を読み取って更新します。
- `reserva-map.json` … RESERVAのメニューとホームページのレッスンの対応表。

## events.json の形

```json
{"updated": "2026-12-20T19:30:00+09:00", "source": "RESERVA",
 "events": [{"lesson": "296003", "date": "2027-02-03", "start": "10:00", "end": "13:30"}]}
```

- `lesson` はホームページのレッスン番号（reserva-map.json の lesson）。
- `url` はRESERVAの「その日程の予約画面」のURL（2026-12-22から）。ホームページの日付ボタンはここに直接飛びます。無い日はレッスンの予約ページに飛びます。

## 読み取り方（2026-12-22から）

RESERVAのトップ画面表示が「日程一覧」になったので、reserva.be/tathaikitchen を開き、表示単位を「月」にして、今月から日程が無くなる月まで「次の月」を押して読みます。
各日程のリンクは `https://reserva.be/tathaikitchen/reserve?mode=event&evt_no=…&evt_sub_no=…&evt_date=YYYY-MM-DD&num=1` の形です。
`evt_no` を reserva-map.json で lesson に直し、`date`・`start`・`end`・`url` を events.json に入れます。`evt_sub_no` は日程ごとに違うので、必ずリンクからそのまま取ります。
- RESERVAで満席になった日は予約できる日に出ないため、一覧から消えます。

## 注意

このリポジトリは公開にしておく必要があります（ホームページがログインなしで読むため）。中身は開催日だけで、個人情報は入れません。

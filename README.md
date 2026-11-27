# 仙台の空

仙台の今の空を、時刻・天気・季節に合わせて描く小さなウィジェットです。
Notion の埋め込みブロック（幅 300〜450px、高さ 200〜300px 程度）に置く想定で作っています。

- `index.html` 1ファイルで完結（外部ライブラリなし、Canvas で描画）
- 構図は「少し高い場所から望遠で見た仙台」で統一（手前にケヤキ並木の梢、その奥に街、いちばん奥に山並み）
- 雲や山の稜線はノイズから生成し、霞・陰影・フィルムの粒子感で写真に近い質感にしています
- APIキー・個人情報は含みません
- `preview.html` は見た目をまとめて確認するためのページで、ウィジェット本体ではありません

## 描いているもの

| | |
|---|---|
| 空 | 日の出・日の入りを基準に、夜明け／昼／夕焼け／夜のグラデーションが滑らかに変化 |
| 太陽と月 | 時刻に応じた位置。月は当日の月齢を計算して形を描く |
| 夜 | 瞬く星、たまに流れ星、街の窓の灯り |
| 天気 | 晴れ／くもり／雨／雪／霧 |
| 地上 | 霞む山並み（冬は雪）、ビル群、手前のケヤキ並木 |
| 季節 | 春（3〜5月）桜の花びら／夏（6〜8月）濃い緑／秋（9〜11月）紅葉／12月はイルミネーション |
| 左下 | 現在時刻、日付、天気のひとことと気温 |

時刻は見る人の端末の設定にかかわらず、常に日本時間（Asia/Tokyo）で表示します。

## 天気データ

[Open-Meteo](https://open-meteo.com/) の Forecast API をブラウザから直接呼んでいます（仙台：北緯38.27、東経140.87）。

- APIキー不要。**非商用利用**が条件です（1日1万回未満などの上限あり）。広告や課金のあるページに載せる場合は有料プランが必要です。詳細は [利用規約](https://open-meteo.com/en/terms) を確認してください
- データは CC BY 4.0 で提供されているため、右上に小さくクレジット「Weather data by Open-Meteo.com」を表示しています。消さないでください
- CORS：APIのレスポンスに `access-control-allow-origin: *` が付いていることを確認済みです（2026-11-27 時点）
- 15分ごとに再取得します。取得に失敗した場合はエラーを出さず、時刻と計算で求めた日の出・日の入りだけで描画を続けます

## 確認用のURLパラメータ

| パラメータ | 例 | 内容 |
|---|---|---|
| `time` | `18:30` | 時刻（日本時間）。そこから時計が進みます |
| `date` | `2026-12-20` | 日付。季節・月齢・日の出日の入りが変わります |
| `weather` | `clear` `cloudy` `rain` `snow` `fog` | 天気 |
| `temp` | `-2` | 気温（℃） |

例：`index.html?time=18:30&weather=snow&date=2026-12-20`

`date` を指定したときは、その日の気温がわからないので気温は表示しません（`temp` で指定できます）。

## 手元で見る

```bash
python3 -m http.server 8768
```

- ウィジェット：<http://localhost:8768/>
- 一覧（朝昼夕夜 × 晴雨雪、四季など）：<http://localhost:8768/preview.html>

## GitHub Pages で公開する

このフォルダの中身だけを入れた公開リポジトリを作ります（親フォルダごと公開しないよう注意）。

1. GitHub で新しい **Public** リポジトリを作る（例：`sendai-sky`）
2. このフォルダでリポジトリを初期化して push する

   ```bash
   git init -b main
   git add index.html preview.html README.md
   git commit -m "仙台の空"
   git remote add origin https://github.com/<ユーザー名>/sendai-sky.git
   git push -u origin main
   ```

3. GitHub のリポジトリ画面で **Settings → Pages** を開き、
   **Source: Deploy from a branch**、**Branch: `main` / `/ (root)`** を選んで Save
4. 1〜2分待つと `https://<ユーザー名>.github.io/sendai-sky/` で表示されます

## Notion に埋め込む

1. Notion のページで `/embed` と入力して「埋め込み」を選ぶ
2. 公開URL（`https://<ユーザー名>.github.io/sendai-sky/`）を貼って「リンクを埋め込む」
3. ブロックの端をドラッグして大きさを調整（幅 280px まで崩れません）

## 構造（レイヤーの足し方）

描画は 1レイヤー＝1関数に分かれていて、`index.html` の `layers` 配列に奥から手前の順で並んでいます。

```
sky → stars → sunMoon → clouds → mountains → city → trees → lights → season → precipitation → fog → finish
```

各レイヤーは `draw(ctx, s)` を受け取ります。`s`（シーン）には幅 `W`・高さ `H`、経過秒 `t`、
時刻 `hour`、明るさ `day` / `night`、`season`、`weather`、空の色 `sky` などが入っています。

`cache` を付けたレイヤー（空・太陽と月・山・街・木）は動かない層で、1枚の画像に保存して15秒ごと、または天気が変わったときだけ描き直します。
星・雲・雨雪など動く層は `cache` なしで毎フレーム描きます。

新しいレイヤー（例：右下の「ストリークの炎」）を足すときは、関数を書いて配列に1行追加するだけです。

```js
function streakLayer(ctx, s) {
  // 例：fetch しておいた data.json の値に応じて s.W - 30, s.H - 20 あたりに炎を描く
}
// layers の末尾に追加
{ name: 'streak', draw: streakLayer },
```

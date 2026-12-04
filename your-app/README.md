# アプリ名

## このアプリは何か
対象者と困りごとを1〜3文で書く。

## 使い方
質問の例を3つと、どんな答えが返るかを書く。

## 起動手順
1. ターミナルで `export OPENAI_API_KEY=sk-********`（キーはファイルに書かない）
2. `cd your-app/keyword-app`
3. `python init_db.py`（keyword-app・vector-appのとき。資料を変えたら毎回）
4. `python main.py` を実行し、「ポート」タブから8001番を開く

## 出発点にした sample-app と狙ったレベル
keyword-app（`your-app/keyword-app/` を書き換えた）。レベル1（→ 2を目指す）
## 変えた場所
| ファイル | 変えたこと | 理由 |
|---|---|---|
|static/index.html|タイトルを「マニュアル検索アプリ」に改名|もともとのでは作るものに合わないため|
|static/index.html|「授業資料」を「参考資料」に変更|題材に合わないため|

## 評価と限界
評価用質問10問の結果（第8回の evaluation.md と同じ形）。
できないこと、公開しない理由。

## 資料の出典（keyword-app・vector-appの場合）
入手方法と利用許可。

## 調べて入れたこと（さらに発展の場合）
何を調べ、どこに入れたか。
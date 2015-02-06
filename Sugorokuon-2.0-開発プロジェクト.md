
# Sugorokuon 1.xの機能一覧

1. ラジオ局一覧をradikoよりダウンロード
  - アイコンをstorageへ保存
  - ラジオ局情報をdatabaseへ保存
2. 番組表を一週間に一度ダウンロード
  - 月曜の朝にタイマーを張る
    - boot complete時に張る
  - ラジオ局一覧の情報をdatabaseから取得して、1週間分の番組表をDLし、DBへ保存
    - 番組HPのURL
    - 番組紹介の本文
3. エリアの設定
  - preferenceにしまう
4. 気になるキーワードの設定
  - preferenceにしまう
5. リマインド 
  - リマインドを行うnotificationなどの設定をpreferenceにしまう
  - タイマーを張る
    - boot complete時に張る
    - 週一の番組表更新のタイミングで張る
6. onAir曲の取得
  - ただしonAir曲を公開している局のみ
7. 番組表表示画面
8. Android2.3対応

# Sugorokuon 2.0に入れたい機能

1. onAir曲を自動収集して、世の中でどんな曲がかかっているかを記録
2.
3. マテリアルデザイン
  - Android4.0以降をターゲットにしてしまう
4. Drawerメニュー
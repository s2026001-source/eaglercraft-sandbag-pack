# Eaglercraft 26.3 土嚢（どのう）リソースパック

Eaglercraft 26.3 向けに作成した、土嚢（どのう）のカスタムモデル／アイテムを追加するリソースパックです。
建築のバリケード、陣地作成、PvPマップの装飾などに使用できます。

## 対応バージョン
* Eaglercraft 26.3（Java版 1.21.4+ 形式準拠）

## 導入方法（ZIPバグ回避手順）
Eaglercraftの仕様上、GitHubからダウンロードしたZIPをそのまま入れるとフォルダ階層がズレて読み込めない場合があります。以下の手順で導入してください。

1. このページの緑色のボタン **「<> Code」** ＞ **「Download ZIP」** をクリックしてダウンロードします。
2. ダウンロードした `eaglercraft-sandbag-pack-main.zip` を解凍（展開）します。
3. Eaglercraftを起動し、**「設定（Options）」** ＞ **「リソースパック（Resource Packs）」** を開きます。
4. 解凍して出てきた **`eaglercraft-sandbag-pack-main` フォルダごと** 選択して読み込みます。
5. 利用可能なパック一覧に表示されたら、右側に移動して「完了」を押します。

## ゲーム内での出し方（コマンド例）
チャット欄で以下のコマンドを実行すると、土嚢の見た目をしたアイテムを入手できます。

```mcfunction
/give @p minecraft:paper[minecraft:item_model="minecraft:sandbag"]
```
*(※ベースアイテムは `paper` 以外の好きなアイテムに変更可能です)*


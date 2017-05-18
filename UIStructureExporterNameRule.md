# UI structure exporterのレイヤーの名前付けルール

出力対象は

    {わかりやすい名前(日本語可)@{ファイル名}

    例:削除ボタン@delete_button
    グラデーションレイヤー@gradation_layer


の名前の付いたレイヤーだけになります。
また、名前から多くの情報を取得するので、丁寧にレイヤー名をつけて下さい。<br />
名前は全て英数字で、スネークケース(_で区切った名前)にしてください。<br />
また、以下のようにtypeのオプションでComponentの種類の指定も可能です。

    同意@agree?type=Button

※TextLayerには、名前をつける必要は無いです。VarTextにしたいものには付けてもらえると助かります。

## Componentの種類

レイヤーの名前などから、構造のComponentの種類の推測が行われます。Componentの種類は以下の通りです。

|種類|説明|推奨名前末尾|
|:--|:--|:--|
|Image|画像||
|Text|固定文字|(そもそも@すら付けるなくて大丈夫です)|
|Button|ボタン|_button|
|VarImage|変数画像。ユーザーサムネイルなど、表示の際に切り替わる画像|_thumb|
|VarText|変数文字。ユーザー名など、表示の際に切り替わる文字||
|ListView|リストの表示部分|_list_view|
|ListViewItem|リスト表示の際の、１要素|_list_view_item|
|InputText|ユーザーが編集可能なテキスト|_input|
|Checkbox|チェックボックス|_checkbox|
|Prefab|共有Prefabを読み込む|_prefab|
|Panel|表示には影響しない、グルーピングのためのComponent|_panel,_group|

## 推測ルール

[structure_loader.jsx](https://github.com/geishatokyo/photoshop-scripts/blob/master/Stack%20Scripts%20Only/structure_loader.jsx)のTypeGuesserクラスに定義されています。

### Image

特に推測ルールに該当しないArtLayerとLayerSet

### Text

他に推測ルールに該当しないTextLayer


### Button

名前が、button, ボタン, btnいずれかで終わる


### VarImage

以下の3つのルールのいずれかを満たす場合ImageコンポーネントがVarImageになります。

* 名前が、thumb, thumbnailのいずれかで終わる
* １辺が概ね画面の縦の15分の1以上の、正方形のImageコンポーネント

### VarText

以下の3つのルールのいずれかを満たす場合TextコンポーネントがVarTextになります。

* 横に連続で並んだTextコンポーネントの内、右側のTextコンポーネント
* 名前が、name, 名前, 名のいずれかで終わる

### ListView

レイヤーの名前に、listview, list_view, list, リストのいずれかで終わる

### ListViewItem

以下の2つのルールのいずれかを満たす場合

* 名前がlistitem, list_item, list_view_item, listviewitemのいずれかで終わる

### InputText

名前が input, inputtext, input_text, textarea, text_area, 入力 のいずれかを含む

### Checkbox

名前が checkbox,チェックボックス のいずれかで終わる。

### Panel

名前が panel,パネル,groupのいずれかで終わる


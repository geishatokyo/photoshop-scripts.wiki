# UI structure exporterのレイヤーの名前付けルール

出力対象は

    {わかりやすい名前(日本語可)@{ファイル名}

の名前の付いたレイヤーだけになります。
また、名前から多くの情報を取得するので、丁寧にレイヤー名をつけて下さい。<br />
また、以下のようにtypeのオプションでComponentの種類の指定も可能です。

    同意@agree?type=Button

※TextLayerには、名前をつける必要は無いです。VarTextにしたいものには付けてもらえると助かります。

## Componentの種類

レイヤーの名前などから、構造のComponentの種類の推測が行われます。Componentの種類は以下の通りです。

|種類|説明|推奨名前末尾|
|:--|:--|:--|
|Image|画像||
|Text|固定文字||
|Button|ボタン|Button|
|VarImage|変数画像。ユーザーサムネイルなど、表示の際に切り替わる画像|Thumbnail|
|VarText|変数文字。ユーザー名など、表示の際に切り替わる文字|Name|
|ListView|リストの表示部分|ListView|
|ListViewItem|リスト表示の際の、１要素|ListViewItem|
|InputText|ユーザーが編集可能なテキスト|Input|
|Checkbox|チェックボックス|Checkbox|
|Panel|表示には影響しない、グルーピングのためのComponent|Panel|

## 推測ルール

[structure_loader.jsx](https://github.com/geishatokyo/photoshop-scripts/blob/master/Stack%20Scripts%20Only/structure_loader.jsx)のTypeGuesserクラスに定義されています。

### Image

特に推測ルールに該当しないArtLayerとLayerSet

### Text

他に推測ルールに該当しないTextLayer


### Button

レイヤーの名前に、button, ボタン, btnいずれかが含まれている場合にButtonになります。


### VarImage

以下の3つのルールのいずれかを満たす場合ImageコンポーネントがVarImageになります。

* レイヤーの名前が、thumb, thumbnailのいずれかで終わる
* １辺が概ね画面の縦の15分の1以上の、正方形のImageコンポーネント
* レイヤーの名前に、varimage, var_image, variable, 変数のいずれかの文字列が含まれる

### VarText

以下の3つのルールのいずれかを満たす場合TextコンポーネントがVarTextになります。

* レイヤーの名前が、name, 名前, 名のいずれかで終わる
* 横に連続で並んだTextコンポーネントの内、右側のTextコンポーネント
* レイヤーの名前に、vartext, var_text, variable, 変数のいずれかの文字列が含まれる

### ListView

レイヤーの名前に、listview, list_view, list, リストのいずれかの文字列が含まれる

### ListViewItem

以下の2つのルールのいずれかを満たす場合

* レイヤー名に, listitem, list_item, list_view_item, listviewitemのいずれかを含む
* ListViewの子要素のPanelコンポーネントの一番最初のPanel(ListViewItem以外のPanelコンポーネントは削除されます)

### InputText

レイヤー名に input, inputtext, input_text, textarea, text_area, 入力 のいずれかを含む

### Checkbox

レイヤー名に checkbox,チェックボックス のいずれかを含む

### Panel

レイヤー名に panel,パネルのいずれかを含む


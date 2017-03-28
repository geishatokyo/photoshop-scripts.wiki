# 共通のレイヤー名ルール

    {わかりやすい名前}@{ファイル名}?{key}={value}&{key2}={value2}

例

    購入ボタン@purchaseButton
    キャラクターの顔(右向き)@face_r?size=200
    ユーザー名の入るところ@username?type=InputText

基本的には、@マークを付けたArtLayer,LayerSetのみ、出力されます。<br />
@マーク以降はファイル名になります。<br />
また、スクリプトごとに、GetParameterの形式で追加設定も可能です。追加設定の情報は各スクリプトの詳細説明を確認してください。
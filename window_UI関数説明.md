# window

## 変数
### menubar_list
メニューバーに登録するものを記録します

### window_size
ウインドウサイズを記録します

### window_name
ウインドウの名前を記録します

### main_window
メインのウインドウを受け取ります 実際には使用せず、橋渡しの役割をします

### operation
内部処理リストです

### all_data
os情報から動画編集記録まで保存します。このソフトにおいて一番重要です

### all_UI_data
UIの処理補助ファイルです マウス情報からUIの補助まで行います

### common_control
all_UI_dataをインスタンス化します

### GUI_base_color
この編集ソフトにおいてベースとなる色です

### GUI_alpha_color
透明色です

### window
この先のファイルにおいて、windowを保管します

### UI_parts
UIのパーツたちです

### UI_auxiliary
UI操作データです　色を変更したり、座標やサイズなどを変更します　すべてのUIパーツに渡されます

### canvas_data
canvasを格納します　連想配列で、中に入るのはcanvasを管理するクラスです

### window_event
windowにたいするイベントを保存します

## 関数
### window_open_close
入力：真偽<br/>
返却：<br/>

windowを開いたり閉じたりします

### add_window_event
入力：イベント名,関数<br/>
返却：<br/>
イベントを登録します

### del_windows_event
入力：イベント名,関数<br/>
返却：<br/>
イベントを削除します

### all_add_window_event
入力：<br/>
返却：<br/>
配列内に入ってるイベントデータをもとにイベント登録します

### all_del_window_event
入力：<br/>
返却：<br/>
配列内に入っているイベントデータをもとにイベントをを削除します　また、イベントデータも削除します

### get_window_event
入力:<br/>
返却:ウインドウイベントデータ<br/>
イベントデータを返却します

### new_canvas
入力:canvas名<br/>
返却:<br/>
canvasを追加します 追加されるのはクラスで、クラスの中に__init__から生成されたcanvasがはいっています

### del_canvas
入力：canvas名<br/>
返却：<br/>
canvasを削除します

### edit_canvas_size
入力：canvas名,x,y<br/>
返却：<br/>
canvasサイズを変更します

### edit_canvas_position
入力：canvas名,x,y<br/>
返却：<br/>
canvas座標を変更します

### get_canvas_contact
入力：canvas名<br/>
返却：マウス座標,辺接触情報,対象範囲情報<br/>

### add_canvas_event
入力:canvas名,イベント名,関数<br/>
返却:<br/>

### del_canvas_event
入力:canvas名,イベント名,関数<br/>
返却:<br/>

### all_add_canvas_event
入力:canvas名<br/>
返却:<br/>

### all_del_canvas_event
入力:canvas名<br/>
返却:<br/>

### get_window_event
入力:canvas名<br/>
返却:canvasイベントデータ<br/>

### new_parts
入力：canvas名,UIパーツ名<br/>
返却：新しいUIパーツ<br/>

### display_size_get
入力：<br/>
返却：ディスプレイサイズ<br/>

### window_size_set
入力：ウインドウサイズ[配列]<br/>
返却：<br/>

### window_title_set
入力：ウィンドウタイトル<br/>
返却：<br/>

### menubar_set
入力：メニューバー追加配列<br/>
返却：<br/>

# UI
## 変数
(window変数を参照)<br/>

## 関数
### event_not_func
入力：tkinter event<br/>
返却：<br/>

### new_territory
入力：<br/>
返却：<br/>
仮想領域を生成します　この仮想領域は旧canvasの役割をはたし、diagramのグループ化の役割をします<br/>
また仮想領域を生成した時点で,diagram "base"が作成されます<br/>
そのため仮想領域においてあらたに"base"の名前を使用することは避けるべきです<br/>

### del_territory
入力：<br/>
返却：<br/>
仮想領域を削除されます　以下diagramも削除されます<br/>
この時点で仮想領域は削除され、以後使用ができなくなるので 各ウインドウ側のパーツ変数も del 等で削除することをお勧めします

### edit_territory_size
入力：x,y<br/>
返却：x,y<br/>
仮想領域のサイズを変更します ただちにdiagramに影響はありません<br/>

### edit_territory_position
入力：x,y<br/>
返却：x,y<br/>
仮想領域の座標を変更します ただちにdiagramに影響はありません<br/>

### get_territory_contact
入力：<br/>
返却：マウス座標,辺接触情報,対象範囲情報<br/>

### new_diagram
入力：ダイアグラム名<br/>
返却：<br/>
ダイアグラムを作成します　これによって描画されます　すべて仮想領域下にはいります　生成されてない仮想領域名を指定することはできません<br/>




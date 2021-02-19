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
返却：

windowを開いたり閉じたりします

### add_window_event
入力：イベント名,関数
返却：
イベントを登録します

### del_windows_event
入力：イベント名,関数
返却：
イベントを削除します

### all_add_window_event
入力：
返却：
配列内に入ってるイベントデータをもとにイベント登録します

### all_del_window_event
入力：
返却：
配列内に入っているイベントデータをもとにイベントをを削除します　また、イベントデータも削除します

### get_window_event
入力:
返却:ウインドウイベントデータ
イベントデータを返却します

### new_canvas
入力:canvas名
返却:
canvasを追加します 追加されるのはクラスで、クラスの中に__init__から生成されたcanvasがはいっています

### del_canvas
入力：canvas名
返却：
canvasを削除します


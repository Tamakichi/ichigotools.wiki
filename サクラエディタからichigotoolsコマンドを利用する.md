## はじめに
本節では、サクラエディタ（テキストエディタ）から  
Ichigotoolsコマンドを利用可能にするための  環境設定について解説します。  

環境の差異をなくすため、サクラエディタのインストールから解説をします。  
既にサクラエディタをインストールしている場合は、手順4)以降から設定を行って下さい。  

## サクラエディタのインストールとマクロ登録  
### 利用条件    
- OS：Windows 10 
- USB-UARTモジュール等のIchigoJam-パソコン間でシリアル通信が可能な環境であること  
- 既にIchigotoolsをインストールしていること.
- Ichigotoolsコマンド単体利用でIchigoJamとの通信が出来ていること

### サクラエディタのインストール  
#### 1)ダウンロード  
 下記のサイトより、sakura_install2-2-0-1.exe をダウンロードして下さい。  
 http://sakura-editor.sourceforge.net/download.html  

#### 2)インストール  
sakura_install2-2-0-1.exeを実行し、インストールを開始します。  
![01](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/01.png)  

設定保存方法の選択は「設定をユーザ毎に個別に管理する」にチェックを付けて下さい。  
![16](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/16.png)  

それ以外の設定については、各自の利用形態に応じて任意に設定して下さい。  
インストール完了後、インストーラーを終了します。  
![08](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/08.png)  

#### 3)サクラエディタの起動  
サクラエディタを起動します。  
初回起動時にサクラエディタ用の環境設定ファイルが作成されます。  

#### 4)サクラエディタの終了  
サクラエディタ終了します。  
タスクトレイに常駐している場合は、必ず終了させて下さい。  
常駐している場合は、5)の作業が正常に行えません。  

#### 5)マクロの登録  
マクロの登録は作業を半自動化するためのコマンドを利用します。  
今回、新規に1)～4)の手順通りサクラエディタをインストールした場合は、  
手順「5-1)マクロの登録(標準)  」に従って登録作業を行って下さい。  

既にインストール済であった場合で、1)～4)の手順の中で、  
設定保存方法の選択が「設定をユーザ毎に個別に管理する」ではなく、  
共通管理としている場合は手順「5-2)マクロの登録(非標準)  」に従って登録作業を行って下さい。  
どちらの設定保存方法か変わらない場合は、次の確認を行って下さい。  

##### ※設定保存方法の確認  
サクラエディタを起動し、メニュー[設定]-[共通設定]にて共通設定画面を開きます。  
![17](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/17.png)  

画面の左下に[設定フォルダ(/)>>]ボタンがあれば  
設定保存方法の選択が「設定をユーザ毎に個別に管理する」です。  
手順「5-1)マクロの登録(標準)  」に従って登録作業を行って下さい。  
ボタンが無ければ「5-2)マクロの登録(非標準)  」に従って登録作業を行って下さい。  

##### 5-1)マクロの登録(標準)  
C:\ichogotoolsのフォルダを開きmacro_setup_1.bat をメモ帳で編集します。   
次の設定をシリアルポート番号(com5)を各自の環境合わせて修正して下さい。  

    set port=com5

修正後、ダブルクリックして実行します。  
このバッチファイルは、サクラエディタの環境設定ファイルsakura.iniの更新とマクロファイルを作成します。  

    C:\Users\<ユーザー名>\AppData\Roaming\sakura\sakura.ini  
    C:\Users\<ユーザー名>\AppData\Roaming\sakura\makuro\rload.mac  
    C:\Users\<ユーザー名>\AppData\Roaming\sakura\makuro\rsave.mac  
    C:\Users\<ユーザー名>\AppData\Roaming\sakura\makuro\run.mac  
    C:\Users\<ユーザー名>\AppData\Roaming\sakura\makuro\rcmd.vbs  

サクラエディタを起動し、マクロが登録されていることを確認します。  
![11](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/11.png)  

(注意1)  
サクラエディタが既にインストールされている場合で、設定保存方法の選択が  
「設定をユーザ毎に個別に管理する」でない場合はこの作業でのマクロ登録は出来ません。  
**5-2)マクロの登録(非標準)**の手順でマクロ登録を行って下さい。  

(注意2)  
既に別途マクロの登録を行っている場合は、再設定が必要になります。  
本作業の前に、再設定が出来よう、バックアップ及びメモを残すことをお勧めします。  

##### 5-2)マクロの登録(非標準)  
既にサクラエディタがインストール済みで設定保存方法が「設定をユーザ毎に個別に管理する」でない場合は、  
**macro_setup_1.bat**を修正のうえ、実行して下さい。  

    set port=com5
    set sakura=C:\tools\sakura2-1-1-3_x64
    set macro=%sakura%\macro

シリアルポート番号(com5)を各自の環境合わせて修正して下さい。  
sakura=にサクラエディタのインストールフォルダを指定してください。   
既に他のフォルダにマクロファイルを登録している場合は、macroにそのフォルダパスを指定して下さい。  
修正後、ダブルクリックして実行します。  
これにより、指定フォルダにマクロファイルを登録します。  

#### 6)カスタムメニューの設定
マウス右クリック時に表示されるメニューからマクロを起動出来るように設定します。  

サクラエディタを起動し、メニュー[設定]-[共通設定]を選択し、[共通設定画面]を開きます。   
[カスタメニュー]タブを選択し、種別で[外部マクロ]を選択します。  
![13](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/13.png)  

左側リストの登録したマクロを右側の左クリックメニューのリストに追加します。  
![14](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/14.png)  

マウス右クリックして、メニューに登録されていることを確認します。  
![15](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/sakura/15.png)  
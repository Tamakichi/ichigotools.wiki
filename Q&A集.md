#ichigotools関連 Q&A集

## [01] Windows 10でコマンドプロンプトを表示したい
方法1)  
デスクトップ左下の[スタートメニュー]アイコン上でマウス右クリックメニューを開きます。  
メニューから[コマンドプロンプト]を選択します。  
![01](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/QA/01.jpg)  

(注意)環境設定により、[コマンドプロンプト]が[Windows PowerShell]に切り替わっている場合があります。  
この場合は、同メニューの[ファイル名を指定して実行]をクリックし、  
[ファイル名を指定して実行]画面にて"cmd"と入力し、[OK]ボタンを押して起動させて下さい。  

頻繁使う場合は、タスクバーにピン留めすると便利です。  

方法2) 
タスクバーのcortanaのアイコン(デスクトップ左下の〇アイコン)をクリックし、  
「何でも聞いて下さい」の入力フィールドにcmdと入力します。  
表示された一覧から「コマンドプロンプト」を選択します。

![02](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/QA/02.jpg)  

## [02] シリアル通信のポート番号を調べたい  
方法1)  
コマンドプロンプト上で**mode**コマンドを使って調べることが出来ます。  
![03](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/QA/03.png)  

方法2)  
デバイスマネージャーの[ポート(COMとLPT)]にて調べることが出来ます。  
![04](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/QA/04.png)  

デバイスマネージャーの表示は次の手順となります。  
デスクトップ左下の[スタートメニュー]アイコン上でマウス右クリックメニューを開きます。  
メニューから[デバイスマネージャー]を選択します。  
![01](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/QA/01.jpg)  

## [03] シリアル通信のポート番号を変更したい  
デバイスマネージャーを開き、利用するシリアルポートを選択し、マウス右メニューから  
[プロパティ]を選択してプロパティ画面を表示します。  
![05](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/QA/05.jpg)    

プロパティ画面の[ポート設定]タブを選択し、[詳細設定]ボタンをクリックします。  
詳細設定画面の[COMポート番号]のドロップダウンリストにて利用したいポート番号を選択します。  
選択後、[OK]ボタンを押して登録します。  
![06](https://github.com/Tamakichi/ichigotools/blob/master/ichigotools/img/QA/06.jpg)    

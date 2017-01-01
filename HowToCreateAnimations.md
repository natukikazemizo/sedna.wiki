# アニメーションの作り方
## この項の内容  
一歩辺り8フレーム1周期で16フレームの走るアニメーションの作り方を説明します。

### Layout:Posingを選択します。
![Select Posing](images/Layout_Posing.PNG)


![Posing](images/Layout_Posiong_All.PNG)

### エクストリーム(Frame1)のポーズを作ります
[参考:CtrlBones](CtrlBones)

![Run Frame1](images/CreateRun_Frame1.PNG)

### エクストリーム(Frame9)にFrame1のポーズを反転コピーします  
Frame1のポーズをコピー→Frame9を選択して[Ctrl + Shift + V]
![Run Frame9](images/CreateRun_Frame9.PNG)

### パッシングポジション(Frame5)のポーズを作ります
![Run Frame5](images/CreateRun_Frame5.PNG)

### 中割りをします

### ポーズの左右反転コピーを実施します。  
flip_next_paste_pose.py  
で
START_FRAME = 1  
END_FRAME = 8  
でを実行する。
![Run Frame5](images/flip_nest_paste.PNG)

### チェック・修正します

### 髪のカウンターアクションを設定します

### モデリングします

### 動画編集ソフトでアニメGifファイル化します

### 動画は完成

### Actionの保存に関する注意点

### 制限事項











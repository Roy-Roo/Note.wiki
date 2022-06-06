# 複製另外一台虛擬機的方法

> 1.先關閉執行中的主機 

> 2.接者，對主機按下右鍵的再製(clone)

> 3.接者輸入名稱

> 4.接者選擇完整再至或是連結再製

   * 完整再製(full clone):完全再創造一個vm，但是要耗硬碟空間

   * 連結再製(linked clone):會共用原本就有的資源，較省硬碟空間

# 兩台虛擬機相互溝通

> 1.先在一台中找到enp0s8的位置

> 2.在另一台ping enp0s8的inet

> 指令 : 
```
主機1 : ifconfig enp0s8
主機2 : ping 主機1的enp0s8的inet 
```

# 建立內部網路通訊

> 1.先關起主機，在設定->網路->介面卡一，將剛剛建置的兩台主機都設為intnet1

> 2.接者，開啟兩台主機，在兩台主機的終端機中設定內部網路IP

> 3.輸入指令 : 
```
主機1 :  ifconfig enp0s3 0
主機1設定新的ip位置 : ifconfig enp0s3 enp0s3的inet.1
主機2設定新的ip位置 : ifconfig enp0s3 enp0s3的inet.2
```

> 4. 互相ping對方

# 遠端登陸

> 1.先在設定中設定，在網路->介面卡一->NAT(兩台都要改回來)

> 2.兩台主機進入超級使用者

   * 指令 : su

> 3. 指令 : 
```
主機1 : yum install openssh-server
主機1 : systemctl start sshd
主機1 : systemctl status sshd  ---> active(running)表示成功
主機2 : ssh @主機1enp0s8的inet
```

# windows和linux相互傳文件

> 下載winSCP，然後輸入IP位置，然後user帳號密碼就可以連上

# 補充 

> 虛擬機的網路卡開啟時，要注意速主機是使用WIFI還是網路線，到設定->網路->名稱改

> 在linux中一張網路卡所對應一個網路

> 0.0.0.0代表任何一個介面

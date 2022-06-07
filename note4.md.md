# 變更密碼 

> 指令 : 
```
passwd
```

# 顯示目前的登入名稱

> 指令(兩種) : 
```
whoami
w
```

# [補充]centos7重製root密碼

> 1.進入開幾選單，選項停留在地一個，按e進入編輯模式

> 2.在 linux 16 /boot/vmlinuz...的結尾行，空一格，輸入rd.break

> 3.按下ctrl + X 啟動系統，進入switch root stage

> 4.重新掛載/sysroot讀寫

   * 指令 : mount -o remount,rw /sysroot

> 5.使/sysroot成為根目錄

   * 指令 : chroot /sysroot

> 6.修改root密碼

  * 指令 :  passwd (接著輸入兩次新密碼)

> 7.重開機(兩種方法)

  * 重開機較快(指令較多)
```
load_policy -i
chcon -t shadow_t /etc/shadow
exit
```

  * 重開機較慢(指令較少,要等自動重建label)
```
touch /.autorelabel
exit
```

# 特殊的目錄

> . : 目前所在的目錄

> .. : 上一層的目錄

> ~ : 使用者的家目錄

# 列出目前所在的目錄 

> 指令 : 
```
pwd
```

# 列出目錄內的檔案

> 指令 : 
```
ls 參數 目錄或檔案
```

> 參數 : 

   * -a : 列出包括隱藏檔的檔案

   * -l : 顯示檔案的詳細資料

   * 若不加參數,僅顯示檔名

# 複製檔案

> 指令 : 
```
cp 來源檔案 目的地/檔案名稱
```
   * cp後面加入參數-r則會將來源目錄內的所有檔案,包含子目錄全部複製到目的地

#  移動檔案 

> 指令 : 
```
mv 檔名 目的地
```
   * 也可用來改檔案名稱

# 刪除檔案

> 指令 : 
```
rm 檔名
```
   * rm後面加入-f可不顯示詢問直接刪除

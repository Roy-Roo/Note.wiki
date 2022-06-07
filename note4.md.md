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


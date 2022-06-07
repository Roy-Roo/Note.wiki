# 用自己的windows登入別人的linux

> 1.在virtualbox中，設定 -> 顯示 -> 遠端顯示 。將其打勾並且自己設定想要的伺服器埠號(不推薦用預設的)

> 2.打開windows的命令提示字元(CMD)輸入ipconfig，找到無線區域網路卡Wi-Fi的IPV4位置

> 3.在遠端桌面連線輸入剛剛的IPV4+埠號就可以連上

   * 相互連線的主機要在同一個區域網路上面

# 建立Linux網頁伺服器

> 1.安裝Apache

   * 指令 : yum -y install httpd

> 2.關閉SELinux

   * 指令 : 
```
setenforce 0
vim /etc/sysconfig/selinux
```

> 3.設定防火牆

   * 指令 : firewall-cmd --add-port=80/tcp --permanent

> 4.運行server

   * 指令 : systemctl start httpd

> 5.在瀏覽器輸入enp0s8的inet當作IP

> 補充 : 

   * 關閉server : systemctl enable httpd

   * 在網頁中加入字串 : 
```
1.創建任意名稱的.htm檔
2.將htm檔移到伺服器的html資料夾內 : mv .htm /var/www/html
3.在瀏覽器輸入enp0s8的inet/檔名.html當作IP
```

> 補充 : 

   * 篩選 :
```
linux:grep
windows:findstr
```

   * 關機的指令:
```
power off
halt -p(pause)
shutdown -h(halt)
重新啟動:
reboot
shutdown -r(reboot)
```

   * 進入資料夾 : 
```
cd
```

   * 看到檔案的更多資訊 : 
```
ls -l
```

   * 加上可執行權限 : 
```
chmod +x
```

   * 鼠標卡在虛擬機介面中無法離開 :
```
按一下右邊的ctrl
``` 
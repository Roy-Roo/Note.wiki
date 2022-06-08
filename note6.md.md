# USB掛載到Linux上

> 掛載的地方 : mnt、media、run

   * 在media資料夾中使用umount media會顯示資料夾忙碌中不給卸載

> 1.NTFS類型mount到Linux

   * 確認是否有掛載到
```
指令 : lsblk
```

   * 卸載
```
指令 : umount 目前的掛載位置
```

   * 掛載(到想去的位置)
```
指令 : mount /dev/sdc /mnt
```

   * 切到我們想要的位置
```
指令 : cd /mnt
```

> 2.FAT32類型mount到Linux

   * 安裝套件
```
指令 : yum install ntfs-3g

如果不行先執行 yum install -y epel-release 再執行上面的
```

   * 掛載
```
指令 : mount -t ntfs-3g" /dev/sdc /mnt
```

   * 卸載(離開/mnt才能執行)
```
指令 : cd ..
指令 : umount /mnt
```

# 補充

> sudo -l 可以讓使用者知道他是否具有切換成超級使用者的權利,及他可以執行那些超級使用的指令

> access: 有讀取  modify:修改內容  change:修改內容或修改權限

> 通配符(wildcard):是用來匹配檔案名稱的  正則表達室友來表達檔案內容的 (regular expression)
```
通配符规则：
 *   代表任意字符(0到多个)
？  代表一个字符
[ ]  中间为字符组合，仅匹配其中任一一个字符
```

> linux中使用硬碟:切割partiotion>格式化format>掛載mount

> cd ~+ PWD

> cd ~- OLDPWD

> passwd參數 : --stdin非互動模式,能快速建立多個帳號密碼

> centos UID 用1000做分界 有些是用500
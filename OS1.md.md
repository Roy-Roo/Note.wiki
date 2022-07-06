# 概論 : 

### 電腦系統元件 : 

> 1.組成 :

   * 硬體(Hardware)

   * 作業系統(Operating System)

   * 應用程式(Application Program)

   * 使用者(User)

> 2.抽象觀點(上到下) : 

   * User > Application Program > Operating System > Hardware

### 使用者觀點 : 

> 1.按使用者介面分類 : 

   * 個人電腦(PC) : 

```
設計理念為 : 容易使用 、 執行效能高(優於資源使用率)
```

   * 大型主機(Main Frame) : 

```
設計理念為 : 資源使用率最大化 、 確保所有可用的cpu, time, memory, I/O可被有效利用 、 確保無user占用資源超過分配量
```

   * 工作站或伺服器 : 

```
設計理念為 : 兼顧user的可用性與資源利用率
```

   * 手提式電腦 : 

```
設計理念為 : 提升user的可用性(電池的續航力)
```

> 2.無使用者觀點 :

   * 家用設備 、 汽車車用電腦 、 物聯網IOT(Internet of Thing)

### 系統觀點 : 

> 1.資源分配器(Resource Allocator) : 

   * 資源 : 

```
cpu 、 memory 、 dish 、 I/O device
```

   * 如何公平有效分配資源 :

> 2.控制程式(Control Program) : 

   * 控制各式I/O設備 、 各使用者程式執行

   * 管控使用者程式 、 避免system error或程式不當執行(ex.無窮迴圈)

### 作業系統定義 : 

> 1.扮演user與hardware之中介角色,提供執行環境讓user可方便,有效的執行程式

> 2.管理hardware的軟體;提供硬體控制,分配資源的功能

> 3.Kernel(核心) : 

   * 一個永遠處於執行狀態的程式

> 4.目的(purpose) : 

   * 提供user一個方便執行程式的環境

   * 扮演resource allocator

```
公平有效處理資源分配
```

   * 扮演control program

```
1.避免程式發生錯誤,造成程式crash
2.提供api處理I/O device的存取控制
```

# 電腦系統組織 : 

### 架構圖 : 

```
         disks             mouse  keyboard  printer    monitor  
           |                   \    |       /            | 
cpu   disk controller          usb controller       graphics adapter
|          |                        |                    |
|__________|________________________|____________________|
              common bus |
                         |
                      memory       
```

> 說明 : 

   * 由1個/多個cpu,多個controller組成,以common bus彼此連結,進行memory存取

   * 每個device必有對其負責的device controller

   * cpu與所有的controller可並行執行,共同競爭memory cycle,故須採用memory controller,保證memory存取之同步性(排隊)

### Bootstrap Program(引導開機 程序)(ex. AMI BIOS ; AWARD BIOS) : 

> 定義 : 

   * 電腦啟動時所執行的第一支程式,負責系統初始化```system initialization```作業

> 存放位置 : 

   * ROM```Read Only Memory```(唯讀記憶體)

   * eeprom```Electrically-Erasable Programmable Read-Only Memory```(電子抹除式可複寫唯讀記憶體)

   * firmware(韌體)
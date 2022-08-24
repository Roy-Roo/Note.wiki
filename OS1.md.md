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
設計理念為 : 資源使用率最大化 、 確保所有可用的 cpu, time, memory, I/O可被有效利用 、 確保無 user 占用資源超過分配量
```

   * 工作站或伺服器 : 

```
設計理念為 : 兼顧 user 的可用性與資源利用率
```

   * 手提式電腦 : 

```
設計理念為 : 提升 user 的可用性(電池的續航力)
```

> 2.無使用者觀點 :

   * 家用設備 、 汽車車用電腦 、 物聯網IOT(Internet of Thing)

### 系統觀點 : 

> 1.資源分配器(Resource Allocator) : 

   * 資源 : 

```
cpu 、 memory 、 dish 、 I/O device
```

   * 如何公平有效分配資源

> 2.控制程式(Control Program) : 

   * 控制各式I/O設備 、 各使用者程式執行

   * 管控使用者程式 、 避免 system error 或程式不當執行(ex.無窮迴圈)

### 作業系統定義 : 

> 1.扮演 user 與 hardware 之中介角色, 提供執行環境讓 user 可方便, 有效的執行程式

> 2.管理 hardware的軟體 ; 提供硬體控制, 分配資源的功能

> 3.Kernel(核心) : 

   * 一個永遠處於執行狀態的程式

> 4.目的(purpose) : 

   * 提供 user 一個方便執行程式的環境

   * 扮演 resource allocator

```
公平有效處理資源分配
```

   * 扮演 control program

```
1.避免程式發生錯誤 ,造成程式 crash
2.提供 api 處理 I/O device 的存取控制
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

   * 由1個/多個 cpu, 多個 controller 組成, 以 common bus 彼此連結, 進行 memory 存取

   * 每個 device 必有對其負責的 device controller

   * cpu 與所有的 controller 可並行執行,共同競爭 memory cycle, 故須採用 memory controller, 保證 memory 存取之同步性(排隊)

### Bootstrap Program(引導開機 程序)(ex. AMI BIOS ; AWARD BIOS) : 

> 定義 : 

   * 電腦啟動時所執行的第一支程式,負責系統初始化 ```system initialization``` 作業

> 存放位置 : 

   * ROM```Read Only Memory```(唯讀記憶體)

   * eeprom```Electrically-Erasable Programmable Read-Only Memory```(電子抹除式可複寫唯讀記憶體)

   * firmware(韌體)

> 初始化作業 : 

   * 對cpu register, device controller 與 memory 進行初始化(清空記憶體內容, 設為0X00)

> 設計目標 : 

   * 需知道如何載入作業系統

   * 需知道如何啟動系統執行

> 方法 : 

   * 找出 OS.kernal 在 Disk 中的存放位置, 將其載入 memory

> OS何時開始提供服務 : 

   * kernal被載入且開始執行後

### CPU 與 I/O Device 的溝通方式 : 

> 定義 : 

   * 當 cpu 送出指令到 I/O device 請求處理, cpu 如何得知 I/O device 已完成指令

> 方式 : 

   * 1.Polling (輪詢) : 

```
cpu 定期詢問 I/O device 是否已完成作業或是需要服務

由 cpu 主動發出訊號給 I/O device
```

   * 2. Interrupt (中斷) : 

```
當 I/O device 一旦完成作業, 則發出訊號通知 cpu

由 I/O device 主動通知 cpu
```

###  Interrupt (中斷) : 

> 定義 : 

   * 當事件發生時, 由硬體或軟體對 cpu 發出訊號, 要求 cpu 暫停手上工作, 立即處理中斷事件

   * 當 cpu 完成中斷事件, 則方才被暫停作業恢復執行

> 硬體中斷 (interrupt ; hardware interrupt) : 

   * 由 hardware (I/O device) 發出的中斷訊號, 用來告知 cpu, 作業是否已完成

   * Ex. 印表機完成列印會通知 cpu

> 軟體中斷 (software interrupt ; trap ; exception) : 

   * 因使用者執行程式(提出I/O request), 發出 system call, 除0與非法記憶體存取, 而產生的中斷訊號, 此時 cpu 控制權由 OS 奪走

```
合法 : 提出I/O request ; 發出 system call

非法 : 除0 ; 非法記憶體存取
```

   * Ex. Linux 使用 sys_open 進行檔案開啟

### 中斷處理程序 : 

> 說明 : 

   * 當 cpu 收到 interrupt request, 則立即停止手邊作業, 儲存目前工作狀態 ```state save```

   * 跳到 ISR ```Interrupt Service Routine``` 的開始位置, 檢查中斷資訊 (取得中斷的號碼[0 ~ 255], 取得對應號碼之 ISR 的執行位置) 執行對應之 ISR

   * 當 ISR 執行完, 則 cpu 恢復先前暫停作業 ```state restore```

> 時序圖 : 

```
                                   I/O request        transfer done
                                       |                   |
                                       |                   |收到interrupt
     user process executing        ----|-------------------|-----------     ----
cpu                                    |                   |           |   |
     I/O interrupt processing          |                   |state save ---- state restore
                                       |                   |    處理interrupt(執行ISR)
---------------------------------------------------------------------
                                       |指令傳送 delay      |
               idle                ----|--                 |----
I/O device                             |  |    資料傳送     |
            transfering                |   ----------------|
                                         收到I/O request    完成I/O request, 發出interrupt
```

> 如何快速找到 ISR : 

   * 採用interrupt vector(中斷向量) : 

```
1.使用一個指標陣列存放所有 ISR 的執行位址

2.當中斷發生, 檢查中斷資訊 (取出中斷號碼), 查詢 interrupt vector, 取得對應之ISR位址

3.由於 interrupt vector 存放 low memory
```

> 如何在中斷完成後復原 : 

   * 中斷發生時, 將被中斷的指令的位址 (return address), 放入 system stack ```First in ; Last out```

   * 若 ISR 執行中, 修改了 cpu 狀態, 則必須保有被中斷前的狀態

```
state save
```

   * 中斷完成後, 恢復 cpu 原先狀態, 再將 return address 放入 program counter 

```
state restore
```

```
program counter : 存放 cpu 下次執行指令的記憶體位址
```

### Storage : 

> 揮發性 : 

   * volatile storage : 電源消失, 資料不見

   * non-volatile storage : 電源消失, 資料仍在

> 階層結構 : 

```
                                          | 大  小 | 價  格 | 速   度 
------------------------------------------|   小       高       快
               |   register               |   ⬇        ⬇        ⬇
---------------|--------------------------|   ⬇        ⬇        ⬇
               |   cache L1               |   ⬇        ⬇        ⬇
               |   cache L2               |   ⬇        ⬇        ⬇
               |   cache L3               |   ⬇        ⬇        ⬇
---------------|--------------------------|   ⬇        ⬇        ⬇
volatile       |   Memory                 |   ⬇        ⬇        ⬇
------------------------------------------|   ⬇        ⬇        ⬇
non-volatile   |   SSD (Solid State Drive)|   ⬇        ⬇        ⬇
---------------|--------------------------|   ⬇        ⬇        ⬇
               |   Disk                   |   ⬇        ⬇        ⬇
---------------|--------------------------|   ⬇        ⬇        ⬇
               |   CD - Rom               |   ⬇        ⬇        ⬇
---------------|--------------------------|   ⬇        ⬇        ⬇
               |   Tape                   |   大       低       慢 
```

### I/O structure : 

> Device Controller : 

   * 控制 device 透過 common bus 傳送訊息給 cpu

   * 擁有自己的 buffer 與 special-purpose register, 以此進行資料傳遞

   * OS 透過 device driver 與 device controller 溝通

> I/O 方式 (I/O Controller 如何傳資料) : 

   * interrupt-driven I/O

```
發送給中斷給 cpu 

藉 cpu 將資料寫入 memory
```

   * DMA : Direct Memory Access

```
device controller 直接將資料寫入記憶體
```

> DMA (Direct Memory Access) : 

   * 目的 : 

```
需要大量資料傳輸

Ex. Disk I/O
```

   * interrupt-driven I/O 僅可處理少量資料傳輸, 若資料量大, 則會產生大量中斷, 造成 cpu 資源耗費, 傳送效率低下

```
Ex. 鍵盤
```

   * 方式 : 

```
1. device controller 直接將控制器 buffer 資料搬入 memory, 不透過 cpu 進行資料傳遞

2. device controller 必須在 DMA 開始與結束, 以中斷通知 cpu 
```

   * 架構 : 

```
<====interrupt-driven I/O (少量資料 chacater device[keyboard;mouse])====>
/          |       I/O request      |                                   \
/          |<-----------------------|       (memory controller處理同步)  \
/          |      data movement     |     | instruction execution cycle |   
I/O device |<---------------------->| cpu |<--------------------------->| memory |
|          |       interrupt        |     |        data movement        |        | 
|          |----------------------->|     |<--------------------------->|        |
|                                     (process)       暫停              |        |
|                                         |---------------------------->|        |
|                                                                                |
|                         DMA(block device[disk I/O])                            |
<-------------------------------------------------------------------------------->
```

   * 分析 : 

```
優點 : 

   1. 減少資料傳遞中斷的次數

   2. 避免大量資料傳遞, 降低 cpu 效能

   3. 適用於大量資料(block device [disk])傳遞
```

```
缺點 : 

   1. I/O device 需要 DMA 控制器支援

   2. 可能會暫停行程的執行, 因 DMA 作業與 cpu 執行(執行 process)會共同競爭 memory cycle, 
```

# 電腦系統結構 : 

### 單處理器系統 : 

> 定義 : 

   * 系統僅有一個 cpu ```general-purpose processor``` , 並包含多個 special-purpose processor(如 device controller)

   * Ex. PC ; tablet ; phone

> 特殊用途處理器 : 

   * 僅執行有限指令集, 無法執行 user program

   * 類型 : 

```
1. 協助 OS 工作 

ex. 鍵盤控制器

2. 獨立運作

ex. 溫度控制器
```

### 多處理器系統 : 

> 定義 : 

   * 系統具有2個以上 cpu, 共用 common bus ; block ; memory ; I/O device

   * 又稱 : 

```
平行系統 parallel system

緊密耦合系統 tightly-coupled system
```

> 類型 : 

   * Asymmetric Multiprocessing (非對稱多工) : 

```
處理器彼此為主從關係(master-slave relationship)

每個處理器都有自己負責的特定工作

Master cpu 負責接受收 OS 請求, 將工作指派給 slave cpu 執行
```

   * Symmetric Multiplexing (對稱多工) :

```
處理器彼此無主從關係

每個處理器能接收 OS 的工作

優點 : 多個 cpu 同時執行, 但效能不會大幅降低

缺點 : 

   1. 需 I/O 傳遞, 保證資料可正確的送達指定的 cpu 

   2. 避免 cpu 閒置, 造成其他 cpu 負擔過重(解決方法 : 允許 process 與 resource 可在處理器之間移轉 [動態共用]), 
```

> 優點 : 

   * increased throughput (提升產能)

```
throughput : 單位時間處理的工作量

增加 cpu 可在相同時間完成轉移工作

N 個 cpu 可提升效率必小於 N 倍 (WHY : 因需花時間處理共用資源的競爭問題)
```

   * economy of scale (規模經濟)

```
共用資源的花費較單一 cpu 少
```

   * increased reliability (提升可靠度)

```
1個 cpu 失效, 不會造成系統中斷, 僅處理速度降低 (WHY : 其他 cpu 會分擔失效 cpu 的工作)
```

> fault tolerant (容錯): 

   * 定義 : 

```
graceful degradation (系統持續提供服務的能力與系統硬體層級成正比)

容錯系統 : 按 graceful degradation 設計之系統, 保證當某個硬體失效時, 系統仍能運作

ex. HP nonstop

  push            / busy cpu 將工作移出給 idle cpu 處理
{       migration
  pull            \ idle cpu 將工作從 busy cpu 移入
```

# 作業系統運作 : 

### 雙模式運作 Dual-Mode Operation : 

> 定義 : 

   * user mode : 

```
mode-bit = 1
```

   * kernel mode : 

```
mode-bit = 0 -> 預設 初始值
```

   * 區分作業系統程式碼```kernel mode```與使用者程式碼```user mode```的執行

   * mode bit :

```
為 cpu 中的一個 register, 為 cpu 中的一個特殊硬體
``` 

> 各種狀態下的 mode bit 值 : 

```
狀態                    |   mode bit     

系統啟動                 |      0
                        
載入 OS                 |       0

執行 user program       |       1
                       
執行 interrupt / trap   |       0
(特權指令, OS 執行)
```

> 雙模式狀態轉換圖 : 

```
 (user program)       (open file)
   user mode       1. user process executing : issue(發出) a system call                          3. return from OS (由上次被中斷處恢復執行)
                                    
-------------------------------產生 trap (mode bit 由1 -> 0)[由OS修改]-------------------------return from system call complete (mode bit 由0 -> 1)-------

  kernel mode                                     2. 由 OS 奪取 cpu 控制權 executing system call  
    (OS)                                             (sys open) --> system call table --> sys open implementation
                                                                             |                     |
                                                                             |<--------------------|
```

> 系統運作過程 : 

   * 系統啟動 : 

```
硬體在 kernel mode (0) 下載入 OS
```

   * 啟動完成 : 

```
硬體切回 user mode 開始執行 user program
```

   * 發生 interrupt / trap [希望 OS 接手處理] : 

```
硬體進行 mode switch 由 user mode switch to kernel mode [OS 可奪取 cpu 控制權]
```

   * 分析 : 

```
優點 : 

      1. 保護 OS : 避免 user program 破壞 OS
      
      2. 保護 user program : 避免 user program 互相干擾

缺點 : 

      1. 需 cpu 支援 mode-bit 硬體
      
      2. mode switch 會造成 cpu 的負擔 (降低 cpu utilization [cpu utilization = 實際執行程式時間 / 總 cpu 時間])
```

> 特權指令 privileged instruction : 

   * 定義 : 

```
1. 機器指令 

2. 可直接控制 I/O 設備, 記憶體存取 (fopen, fread, fwrite, fclose, malloc)

3. 若不當使用, 會造成 system crash -> 必須限制特權指令在 kernel mode 下執行 (OS)
```

   * 如何限制特權指令的使用 : 

```
1. 只能在 kernel mode 下運作

2. 只有 OS 才可執行, 確保 OS 隨時可取回系統控制權

3. 若 user program (user mode)執行特權指令, 將被 cpu(硬體) 視為非法存取, 此時產生 trap, 將 cpu 控制權交給 OS
```

### Timer (Hardware) : 

> 定義 : 

   * 一種特殊硬體

   * timer interrupt 

```
達一固定時間, 則 timer 對電腦發出中斷訊號
```

   * timer interval 

```
timer 發出中斷訊號的時間週期為可變```variable timer```或固定```fired timer```
```

> Variable Timer : 

   * timer interval 為可變值

   * 製作方法 : 

```
使用固定頻率時脈(clock tick)與計數器(counter)

由 OS 設定計數器值

當 clock tick 產生時, 則 counter 減1, 當 counter 為0, 則發出 timer interrupt
```

   * 用途 : 

```
控管 user program 執行時間, 避免 user program 執行過久
```

### System Call 系統呼叫 : 

> 定義 : 

   * 提供一套使用 OS 服務的介面, 通常從 C 或 assembly 實作

> API ```Application Programming Interface``` : 

   * 一組提供給 program 使用的函式, 讓應用程式可執行 system call

   * API 定義 function 使用時應傳入的 parameter(參數) 與完成時的 return value

   * 使用 API 好處 : 

```
program portable : 程式撰寫一次, 可在不同系統執行

API 較 system call 容易使用

隱藏 OS 介面(具有較佳的保護)
```

> system call interface : 

   * system call 的介面 (函式)

   * 負責攔截 API 的呼叫, 轉成呼叫對應的作業系統呼叫函式

   * system call table : 

```
每個 system call 對應一個號碼, 故 system call interface 依據號碼對 system call table 查表, 取得 system call 執行位址

執行完成後, 取得 return value
```

### API 參數傳遞的方式 : 

```
         方式           |              實作             |      是否有參數傳輸數量限制
----------------------------------------------------------------------------------------
register                | 將參數放入 cpu register (load) | 有 : 參數數量 < register 個數
----------------------------------------------------------------------------------------
memory block (or table) | 將參數以 FIFO 次序放入 memory   | 無
-------------------------------------------------------------------------------------------
memory stack            | 將參數以 LIFO 次序放入 memory   | 無
```

### 作業系統結構 (簡單結構) : 

> 定義 : 

   * 無完整定義的 OS

   * 開始為小型、簡單、有限制的系統

   * 但後來的功能擴展超出原先規劃

> 案例 : 

   * MS-POS

   * LINUX

### 作業系統結構 (分層方法) : 

> 定義 : 

   * 使用 top-down 方法對 OS 功能進行分析

   * 達成 information hiding

   * 妥善定義每一層的介面參數與功能, 讓設計者在實作上具有維護、擴充的彈性

   * 此為模組化做法

> 圖示 : 

```
layer 0 : 硬體層
    、
    、
    、
layer N : 使用者層
```

> 運作原則 : 

   * 每一層只可使用較低層提供之功、服務

   * 每一層須提供介面，讓較高層呼叫

> 分析 : 

   * 優點 : 

```
簡化系統設計製作

易進行程式除錯與系統驗證

較低層可對較高層達成 information hiding (隱藏實作細節)
```

   * 缺點 : 

```
規則上較複雜, 必須適當的分層與定義每一層的介面與功能

運作上較無效率 (ineffecncy), 與非分層結構的 OS 相比較, 可能產生較長的系統呼叫 (generate a long system call)
```

### Microkernels (在 kernel 中功能最少): 

> 定義 : 

   * 提供最少功能的核心

   * 僅必要原件留存於核心, 以 kernel-mode 執行, 其餘非必要原件留存於使用者空間, 以 user-mode 執行

   * 提供最少的 process 與 memory 管理, 通訊功能

   * 提供 message-passing 機制

```
負責處理 user process 與 user-mode 非必要原件間的通訊, 讓 user program 可使用 user-mode 的 OS 服務 (非必要原件之功能)
```

> 分析 : 

   * 優點 : 

```
易維護與擴張 OS 功能

安全性較高 (多數功能為非必要原件, 以 user-mode 執行, 非必要原件執行失效, 不會造成 system crash)
```

   * 缺點 : 

```
效能較單一核心(簡單結構)差 (使用者程式若呼叫到非必要原件, 則會由於 message-passing 發生模式切換[user-mode -> kernel-mode -> user-mode])
```

### 模組化 : 

> 定義 : 

   * 核心功能模組化

   * 核心可在啟動、執行期間動態載入系統服務模組

   * 核心內的模組(在 kernel-mode)可直接呼叫

> 案例 : 

   * Linux kernel module

   * USB 插入可直接使用

### Virtual Machine

> 基本概念 : 

   * 將一套硬體模擬成多套硬體, 可提供多套系統執行環境

   * 模擬出的硬體為 virtual machine, 負責接收來自 OS 的機器指令

   * VM Implementation 負責處理來自 VM 的指令再將其轉為真實的機器指令

   * VM : user-mode 程式
   * VM Implementation : kernel-mode 程式

> VM 實作方式 : 

   * 概念1 : 利用 cpu-scheduling, virtual memory, virtual disk

```
cpu-scheduling : 利用 cpu 時間切割, 讓多 vm 可同時執行

virtual memory : 讓 vm 自己為擁擠, 超過實體記憶體量

virtual disk : 用實體 disk 以 file 型式虛擬定出多個假的 disk
```

   * 概念2 : 提供與原始硬體相同的介面

   * 困難1 : 模擬真實機器上的功能

   * 困難2 : 必須在 user-mode 下, 模擬出 dual-mode operation

   * 如何在 user-mode 下, 模擬出 dual-mode operation

```
採用 virtual dual-mode
     |
     |- virtual user-mode-----|
     |                        |- 均在 real user-mode
     |- virtual kernel-mode --|
```

   * 當應用程式產生 trap, 則 VM 要處理 virtual dual-mode switch, 將 virtual user-mode 轉為 virtual kernel-mode

> 架構 : 

   * real machine : 

```
real user-mode   |  process
-----------------|---------------
                 |  kernel
real kernel-mode |---------------
                 |  Hardware
```

   * virtual machine :

```
real user-mode   |  process
-----------------|---------------
                 |  kernel
real kernel-mode |---------------
                 |  Hardware
```

> 分析 : 

   * 優點 : 

```
協助作業系統(OS development)的開發, VM 上的 OS crash 不會造成 Host machine crash

VM 彼此間不互相干擾, 無保護問題, VM 為 user-mode 程式(process), 由 Host OS 管理
```

   * 缺點 : 

```
指令處理時間長

VM 效能較真實機器差 (資源必須共享)
```

### JVM (Java Virtual Machine) [不同 OS, JVM 版本不同]

> 何謂 JAVA : 

   * object-oriented language

   * 採 class construct 規範 java 物件

   * Java 程式碼由 class 組成, 副檔名為 .java

> java bytecode : 

   * java compiler 將 java 原始碼進行編譯, 產生 java bytecode

   * 為中間碼(非可執行碼) intermediate code, not executable code

   * 副檔名為 .class

   * 由 JVM 執行產生結果

> 組成 : 

   * class loader + java interpreter 

> 負責 : 

   * 將 java bytecode 轉為真實機器的可執行碼(machine development)

> 記憶體管理 : 

   * 採用 Garbage collection (G.C)

> 架構 : 

```

```

### booting 系統載入 : 

> 定義 : 

   * 硬體取得 kernel 位置

   * 將 kernel 載入 Hardware 執行

   * 由電腦開機啟動到 OS 完成啟動程序之一連串步驟

> booting procedure : 

   * power-on (reset) 訊號傳給 cpu, 則跳到 BIOS 中的 bootstrap program 位置

   * BIOS 執行 POST 程序(power-on-self-test), 將 boot sector 內的程式碼載入執行

   * bootstrap program 啟動 OS
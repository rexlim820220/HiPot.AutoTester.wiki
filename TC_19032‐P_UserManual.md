## RS232 介面規格

### 資料格式

鮑率(Baud Rate): 300/600/1200/2400/4800/9600 / 19200

同位(奇偶校驗): NONE / ODD / EVEN

流量控制（流量控制）：無/軟體

傳輸位元:1個起始位元

8 個資料位元或7個資料位元外加1個同位位元

1個結束位元

### 命令格式

本儀器之 RS232 介面功能是輸入以ASCII碼,所組成的命令串,以達遠端控制及設定之功能。而命令串之長度限制在1024字元內(包含結束碼) [命令+參數]組成一指令,任兩指令可用分號”;”連接,最後再加上結束碼。結束碼可以是下列形式中之任一種,本儀器可自行分辨:

結束碼

LF CR+LF

## 命令說明

### IEEE 488.2 命令

*CLS

清除狀態資料結構,所須動作如下:

清除標準事件狀態暫存器。

清除狀態位元組暫存器,但MAV位元(位元4)外。

*ESE <十進位數值資料>

用以設定標準事件狀態致能暫存器之值,其<十進位數值資料> 之值範圍在 0~255之間。

*ESE？

控制器用來詢問裝置之標準事件狀態致能暫存器之值,輸出格式為<十進位數值資料> 其值範圍在0~255之間。

5-10

GPIB/RS232 介面使用說明(IEEE-488.2)

*ESR？

控制器用來詢問裝置之標準事件暫存器之值,執行此命令後,標準事件暫存器之值將清為0。

輸出格式為<十進位數值資料> 其值範圍在0~255之間。

*國際化域名？

控制器用來讀取裝置的基本資料,輸出格式為以逗號區隔之4個欄位,分別

表示:製造商、裝置型號、序號、韌體版本。

*OPC

操作完成命令。

*OPC？

操作完成查詢命令。

輸出格式為 ASCII 字元”1“。

### SCPI 指令

:MEMory:DELete[:NAME] < name >

此命令用以刪除主機記憶體內的<name>所指之參數資料。

<name> 為字元資料。

範例:輸入指令“MEM:DEL 123"

範例說明:表示刪除主機記憶體的名稱為“LOCA 123”的參數資料。

:MEMory:刪除:位置<暫存器編號>

此命令用以刪除主機記憶體內的 < register number > 所指之參數資料

< register number > 為整數資料。

範例:輸入指令“MEM:DEL:LOCA 1"

範例說明:表示刪除主機記憶體的第一組參數資料。

:MEMory:STATE: 定義 <名稱>，<暫存器編號>

此命令可設定 <register number > 所指記憶體之名稱。

範例:輸入指令“MEM: STAT:DEF TEST,1"

範例說明:表示設定主機記憶體內的第一組記憶體的參數資料名稱 TEST。

:MEMory:STATE:DEFINE?<名稱>

此命令可詢問 <name> 所指記憶體之 < register number > 。

範例:輸入指令“MEM: STAT:DEF? TEST"

儀器回覆“1”

範例說明:回覆“1”表示名稱為TEST 的參數資料的位置在第一組。

:MEMORY:FREE:STATE？

此命令用以查詢主機記憶體中剩餘的 PRESET 參數數量。

範例:輸入指令“MEM:FREE:STAT?"

儀器回覆“97,3"

範例說明:回覆“97,3”表示剩餘可設定的參數資料組數為97組,已使用3組。

:MEMORY:FREE:STEP？

此命令用以查詢主機記憶體中剩餘的 STEP 數。

範例:輸入指令“MEM: FREE:STEP?"

儀器回覆“497,3"

範例說明:回覆“497,3”表示剩餘可設定的STEP 為497個,已使用3個STEP。

:MEMory:NSTates？

此命令用以查詢主機 *SAV / *RCL 命令可使用參數之最大值加1。

範例:輸入指令“MEM:NST?"

儀器回覆“101"

範例說明:回覆“101”表示主機記憶體的儲存容量為100組(101-1)。

### 數值換算解析

儀器透過 SCPI 指令回傳時，通常使用標準單位（Base Units），即歐姆 (\(\mathbf{\Omega }\)) 與安培 (\(\mathbf{A}\))。 

第一項：GB (接地阻抗) 測試值回傳值：\(+1.630000\text{E}-02\)換算：\(1.63\times 10^{-2}=0.0163\ \mathbf{\Omega }\)轉為毫歐姆：\(0.0163\times 1000=\mathbf{16.3\ m\Omega }\) (與儀器完全一致)

第二項：AC (耐壓) 漏電流值回傳值：\(+4.670000\text{E}-03\)換算：\(4.67\times 10^{-3}=0.00467\ \mathbf{A}\)轉為毫安培：\(0.00467\times 1000=\mathbf{4.67\ mA}\) (與儀器完全一致) 

這是工業級儀器的標準作法，稱為 Scientific Notation (科學記號)。

其優點在於： 不因單位縮放而改變格式：無論量測到的是 \(\mu \text{A}\) 還是 \(\text{mA}\)，格式始終保持為 \(\text{E}\) 加減位數，方便程式（如 C# 的 double.Parse）解析。精確度高：提供的小數點位數遠多於螢幕顯示，有利於更精密的數據分析。 

在您的 DataParser.cs 中，建議統一使用 * 1000 來將這些數值轉為產線慣用的單位：

```
範例：解析第一個數值並轉為 mΩ
double gbValue = double.Parse(parts[0], System.Globalization.NumberStyles.Float) * 1000;
// 範例：解析第二個數值並轉為 mA
double acValue = double.Parse(parts[1], System.Globalization.NumberStyles.Float) * 1000;
```

[TC_19032-P_UserManual_202312 2.pdf](https://github.com/user-attachments/files/24851530/TC_19032-P_UserManual_202312.2.pdf)

[執行緒與行程比較.pdf](https://github.com/user-attachments/files/25673563/default.pdf)

<img width="576" height="661" alt="image" src="https://github.com/user-attachments/assets/109afae6-1bbb-45f6-ad76-a2d63b721925" />


<img width="644" height="733" alt="image" src="https://github.com/user-attachments/assets/1c34d018-8716-4d82-b230-5e40937e465b" />

 UserWarning: CUDA initialization: The NVIDIA driver on your system is too old (found version 11040). Please update your GPU driver by downloading and installing a new version from the URL: http://www.nvidia.com/Download/index.aspx Alternatively, go to: https://pytorch.org to install a PyTorch version that has been compiled with your version of the CUDA driver. (Triggered internally at /pytorch/c10/cuda/CUDAFunctions.cpp:119.)
  return torch._C._cuda_getDeviceCount() > 0

image 1/1 /home/wayneyang/Public/python/my_research_app/peppers.png: 480x640 1 orange, 47.7ms
Speed: 2.0ms preprocess, 47.7ms inference, 1.0ms postprocess per image at shape (1, 3, 480, 640)

https://github.com/user-attachments/assets/3a7df155-fe96-4351-a685-cd0d84b08c84

https://email.kktix.com/c/eJxUzbFOwzAQgOGncbZW9jnxNYMHUBUhBsSAhGCpzu65MUntKDbQ9ukRbIz_8Os7WlSSe2rYKkQwSulWNqOVBkkZ4h5B76QL0GIIHQZG6oJSqonW9ISM0vW663cHAPYBiJw_Enc9tTvdaSNaOU01Xjbf7LZxI0HKTiN41E4a5832THFuZjvWuhSh7wQMAoa_ZevzWcDwWXgtAgafU4jrmWrMSeh_eah54iT0Xk3m-jY-PF3S_ccVl_L4_jwIMHP2NLPQ-9u4eXltVrvE4rkcbiOlk2jlwieqa04-r8uv2nxZ-AkAAP__5gFYDQ

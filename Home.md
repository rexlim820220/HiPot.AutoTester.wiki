Welcome to the HiPot.AutoTester wiki!

```mermaid
graph TD
    %% 節點定義
    Start((開始作業))
    ManualSetup[人員：手動設定機台測試項目]
    ScanISN[人員：掃描產品 ISN 條碼]
    
    %% 安全確認區
    ClickStart[人員：在平板點擊「開始測試」]
    SafetyPop[系統：彈出高壓警告視窗<br/>請遠離輸出端與待測物!]
    OperatorConfirm{人員：<br/>確認環境安全<br/>按下 OK?}

    subgraph 系統自動化處理
        AutoStart[程式：發送指令啟動機台高壓輸出]
        Polling[程式：輪詢監控測試進度]
        FetchData[程式：擷取測量數據與結果]
    end

    StopTest[程式：強制發送停止指令確保安全]
    ResultDecision{判定碼與<br/>數值解析皆為 PASS?}
    
    %% 結果處理
    ShowResult[系統：彈出測試結果視窗<br/>顯示數值與判定]
    
    %% PASS 流程
    SavePassLog[程式：寫入本地 PASS Log]
    UploadData[程式：同步上傳數據至 SFIS / FTP]
    
    %% FAIL 流程
    SaveFailLog[程式：寫入本地 FAIL Log]
    LockUpload[UI：禁用自動上傳功能]

    %% 流程連線
    Start --> ManualSetup
    ManualSetup --> ScanISN
    ScanISN --> ClickStart
    ClickStart --> SafetyPop
    SafetyPop --> OperatorConfirm
    
    OperatorConfirm -- 是 --> AutoStart
    OperatorConfirm -- 否 --> ScanISN

    AutoStart --> Polling
    Polling --> FetchData
    FetchData --> StopTest
    StopTest --> ResultDecision

    ResultDecision -- 是 --> SavePassLog
    SavePassLog --> UploadData
    UploadData --> ShowResult
    
    ResultDecision -- 否 --> SaveFailLog
    SaveFailLog --> LockUpload
    LockUpload --> ShowResult

    ShowResult --> |準備下一台| ScanISN
```
# TM01 Field Simulator

逢甲大學北草坪場景的履帶割草機模擬器，支援 Windows x64。可用鍵盤手控，也能透過 TCP 從同一台或另一台電腦控制，並接收前後相機影像、光達、IMU、履帶編碼器及其他模擬資料。

[下載 Windows 安裝包](https://github.com/dogouo/TM01Sim/releases/latest)　·　[操作與圍籬設定](Guide.md)　·　[TCP 協定與 ROS 2 對照](Protocol.md)

![TM01 模擬器實際畫面](Field.png)

### 快速開始

1. 下載安裝檔及 SHA256SUMS.txt。使用 PowerShell 的 Get-FileHash 比對 SHA-256。安裝程式未經程式碼簽章。
2. 從開始功能表啟動 TM01 Field Simulator。用 W、A、S、D 駕駛，B 切換刀盤，V 切換視角，空白鍵急停，Enter 解除。
3. 按 Tab 切換手控或接口控制。預設只在 127.0.0.1 的 TCP 18490 埠監聽。跨電腦連線請用加密通道。

### 執行需求與限制

Windows 10/11 x64，DirectX 12、Shader Model 6，建議 32 GB 記憶體及獨立顯示卡。使用者無須安裝 Unreal Editor。公開版包含已編譯的模擬器和通訊規格。參考用 Python、ROS 2 橋接程式與 UE 工程保留在私人倉庫。

本程式僅供虛擬模擬。車身、樹幹和車輛使用近似碰撞體，草葉採近場草叢接觸模型，電氣及感測器參數未經實車標定。電子圍籬只適用於模擬場景。請勿用於操控實車。場景與逢甲大學無官方合作或認證關係。

[素材與引擎聲明](Notice.txt)

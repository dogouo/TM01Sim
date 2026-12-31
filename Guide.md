# TM01 Field Simulator · 操作與串流介面

本程式只模擬一台割草機。請勿把輸出接到實車致動器。它不讀取網站的實車資料，也不需要連線到逢甲的伺服器。

## 開始

在有 DirectX 12、Shader Model 6 顯示卡與最新驅動的 Windows 10/11 x64 安裝。建議 32 GB 以上記憶體、獨立顯示卡和 SSD。安裝包包含遊戲和所需的 UE 執行檔，不需要另裝 UE 編輯器、Python 或 ROS。初次啟動可能需要等候著色器準備完成。沒有程式碼簽章，執行前請核對 GitHub Release 的 SHA-256。

從開始功能表選 **TM01 Field Simulator** 進入手控，或選 **TM01 Interface Mode** 直接接受模擬指令。控制模式會顯示在左上角。程式為本機遊戲，右上角為虛擬圍籬和雷射回波。畫面上的速度來自車身，L/R 為履帶線速度，打滑時可以不同。

|按鍵|動作|
|---|---|
|W/S、A/D|前進、後退、向左或向右差速，原地也能旋轉|
|左 Shift、B|加速、切換刀盤|
|Tab、M、I|切換模式、強制手控、強制接口控制。切換時撤銷舊指令|
|Space、Enter|鎖定急停、在本機解除急停|
|R|重設位置、履帶里程與割草記錄。急停與電池狀態保留|
|V、G、Q/E、滾輪|切換跟車／前後鏡頭／俯視、切換全草坪／局部小地圖、旋轉與調整距離|
|F、P、Backspace|開始或取消記錄新圍籬、在目前位置打點、刪除上一點|
|Enter、Home|編輯中儲存圍籬、手控恢復預設圍籬|
|H、Esc|收合提示、離開|

## 電子圍籬與校正

先在手控下按 F，沿新邊界行駛，用 P 依序記錄至少三個角點。回到多邊形內再按 Enter，連線不可自交，起點必須留在範圍內。編輯時仍受舊邊界限制。車身採 0.51 m 保守外接半徑，朝邊界減速，越界或翻覆後鎖定模擬，按 R 回到起點。這是模擬保護，並非實車安全控制器。

在檔案總管輸入 %LOCALAPPDATA%\TM01Sim\Saved\Sim 開啟設定目錄。程式關閉時可修改下列檔案，重開後生效。解除安裝不刪除此目錄。

* fence.csv 每行為 x,y 公尺，沒有標題或重複的閉合點。相對起點 +X 為初始車頭，+Y 為左側。限北草坪測區內。無效設定會回到預設範圍並急停。
* drive.ini 設定質量、地面抓地係數、有效輪半徑、電池容量及等效內阻。數值是可調估值，並非實車量測。
* access.key 為每次安裝環境首次執行時產生的存取密鑰。請勿貼到聊天、公開倉庫或網址。刪除後重開程式會換發。
* startup.txt 記錄車體零件數、樹木、樹木三腳支撐桿與車輛碰撞體數量及監聽埠。埠為 0 表示監聽未成功。

## 其他電腦與 ROS 2

預設 TCP 127.0.0.1 埠 18490，只允許本機。若工作站有 SSH，在 ROS 電腦執行下方指令，將 USER 和 WORKSTATION 改為實際帳號及位址。先透過安全管道把 access.key 複製到 ROS 電腦並限制讀取權限。

    ssh -N -L 127.0.0.1:18490:127.0.0.1:18490 USER@WORKSTATION

也可以用 TM01Sim.exe -Interface -SimBind=192.168.1.20 -SimPort=18490，其中 IP 必須是工作站自己的內網位址。直接 TCP 未加密，只能在隔離可信網路使用。不要對公網開埠。安裝程式不會變更防火牆。手控模式能讀資料，無法由遠端取得駕駛權。任何完成驗證的客戶端皆可鎖定急停。

ROS 2 橋接程式存於私人專案 Interface 目錄，可在 Linux 電腦獨立執行。先載入 ROS 2 Humble 或 Jazzy，再於 Interface 目錄執行。預設接收 /tm01/cmd_vel 或 /tm01/tracks，請只啟動一個控制來源。未持續收到指令便停止送出驅動命令。建議在獨立 ROS_DOMAIN_ID 中測試，避免和真實機器共用 topic。

    source /opt/ros/jazzy/setup.bash
    export ROS_DOMAIN_ID=91
    export TM01_KEY_FILE="$HOME/.config/tm01/access.key"
    python3 ros2_bridge.py

另一個終端機設定同一個 ROS_DOMAIN_ID，確認模擬器顯示 API，再執行以下指令。按 Ctrl+C 結束。

    ros2 topic pub -r 15 /tm01/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.5}, angular: {z: 0.2}}"

影像 topic 僅在有訂閱者時請求。ROS 節點會發出 /clock，可加 --ros-args -p publish_clock:=false 停用。橋接不跑車身物理。無 ROS 2 的應用也可直接實作 TCP 協定，詳見 GitHub TM01Sim 的 Protocol.md。

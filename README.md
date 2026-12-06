# 1oopsBoons for NEXFOOT

**1oopsBoons 作者：K1**

1oopsBoons 是 CarLoop 的社群控制器固件。NEXFOOT 的四顆旋鈕各有一個 A–D 槽位，短按 FN 在鼓、Bass、Chord、Lead 四組之間切換。搭配 RESONA BOX 時，NEXFOOT 負責演奏和選音，RESONA BOX 負責發聲、錄音、循環播放和軌道編輯。

[下載 1oopsBoons 1.0.15](https://github.com/k2-k3n/1oopsboons/releases/latest)

## 安裝

1. 下載 `1oopsBoons-1.0.15.nexfoot`，在電腦準備 NEXFOOT 社群更新工具。
2. 用 USB 資料線將一台 NEXFOOT 直連電腦。關機後按住電源開機約兩秒，進入 UBOOT。
3. 依社群更新工具的說明先做相容性預檢，通過後才開始安裝。較舊的裝置如未通過預檢，請先核對相容性。
4. 更新完成後正常開機，看到 `1oopsBoons` 開機字標以及 `1oops1` 演奏頁即可開始操作。

[社群更新工具與安裝步驟](https://github.com/LIVTRA-Audio/Nexfoot/blob/de5677740fb7fae1667d9cdd551f613a8f1487f1/README.md#update-and-recovery)

## 兩台一起玩

1. 在 RESONA BOX 用 Creator Lab 安裝 1oopsX3 的 `.rab`。包內已有 CarLoop Library 0.3.3。音箱或耳機接 RESONA BOX 的音訊輸出。
2. 選擇一種連接方式。
   - **BT MIDI**　長按 RESONA BOX 上方旋鈕進設定，將 BT 設為 ON，再長按退出。NEXFOOT 快速雙擊電源鍵切換 BT。等兩台連上後，分組外框會由慢閃轉為常亮。
   - **USB MIDI**　用可傳資料的 USB-A 轉 USB-C 線，從 NEXFOOT 的 USB-A Host 接到 RESONA BOX 的 USB-C。
3. 在 NEXFOOT 切到鼓組，按旋鈕 A，從 RESONA BOX 聽低鼓。在 RESONA BOX 短按下方旋鈕播放有內容的 Loop，NEXFOOT 會顯示 `PLAY`。雙擊同一顆旋鈕暫停，NEXFOOT 會顯示 `PAUSE`。
4. 想錄新一軌時，先在 NEXFOOT 用 FN 換組。播放中短按 RESONA BOX 下方旋鈕，會排入下一小節開始錄音，其他軌照常播放。

[RESONA BOX｜1oopsX3 下載與操作](https://github.com/k2-k3n/carloop/releases/latest)

## 選音與試聽

在演奏頁長按 FN 進當前組別的設定。轉動 A–D 各自挑選音色，短按同一顆旋鈕可經 RESONA BOX 試聽。試聽聲不會寫入 Loop。再長按 FN 儲存並回到演奏頁。

## 來源與授權

1oopsBoons 基於 NEXFOOT 開源固件，加入 CarLoop 的四組選音、演奏介面與雙向狀態回饋。上游授權及聲明附於發佈頁。 [NEXFOOT 上游專案](https://github.com/LIVTRA-Audio/Nexfoot)

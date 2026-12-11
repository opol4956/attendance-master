考勤紀錄大師 V2.0｜手機介面重製
先於 V1.0 匯出 JSON 備份。將本 ZIP 六個檔案覆蓋原 attendance-master repository 根目錄，提交並等待 Pages 部署。原網址與本機資料鍵不變。
1. GitHub 建立新公開 repository：attendance-master（不要覆蓋 shift-audit）。
2. 解壓縮 ZIP，上傳本資料夾內全部檔案至根目錄，Commit changes。
3. Settings → Pages → Deploy from a branch → main → / (root) → Save。
4. 等部署完成，Safari 開啟 Pages 顯示網址，分享 → 加入主畫面。
5. 首次連網開啟後測試飛航模式、打卡及備份還原。
6. 真實資料只留本機，不要上傳 GitHub。定期 JSON 備份。
限制：個人紀錄原型，非正式考勤或薪資結算系統；時間依裝置，跨月及假日薪資須人工核對。CSV 尚未與排班驗算大師直接串接。

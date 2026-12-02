# 英文單字正式版 · 7000字

正式版網站：https://kevinwang198.github.io/vocab-7000/
登入：shian@home.local（女兒）／test@home.local（家長測試），密碼由家長在 Firebase 設定。

## 字表來源（Stage 0，2026-12-02 完成）

- 來源：大考中心《高中英文參考詞彙表》（111 學年度起適用，108年版），官方 PDF。
- 解析：PDF 依字母排序附錄（每字附詞性與級別數字）擷取，共 5,930 字：
  Level 1：989、Level 2：982、Level 3：991、Level 4：983、Level 5：998、Level 6：987。
  2026-12-03 斜線複合字拆分後，總表變成 5,980 字：Level 1：1007、Level 2：997、Level 3：995、Level 4：986、Level 5：999、Level 6：996。
- 注意：108年版共約 6,000 詞條（非 91年版 6,480）；附錄另有數字、月份等約 1,000 項未列入。
  約 70 字因 PDF 換行切斷（如 agree(ment)、achieve(ment)、acknowledge）未擷取到，待後續補。
- 級別以 108年版為準：例如 abandon、absorb 是 Level 4（5 字測試版舊稱 Level 3 是 91年版分法，已更正）。

## 已補齊中文意思、音標、3 句例句的字（Stage 0，122 字，2026-12-02）

- 5 字測試版原字：abandon、ability、abroad、absent、absorb
- Level 1（30 字）：able、above、across、act、action、add、afraid、afternoon、age、air、airport、allow、almost、always、angry、animal、another、answer、appear、apple、area、arm、around、arrive、ask、attack、away、baby、back、bad
- Level 2（10 字）：absence、accept、accident、active、activity、address、admit、adult、advice、advance
- Level 3（10 字）：aboard、accurate、admire、adventure、advantage、advanced、advise、afford、aim、alarm
- Level 4（5 字）：absolute、abstract、accent、access、academic
- 第二批（62 字，2026-12-02）：each、early、earth、east、easy、eat、egg、either、elephant、else、email、end、enough、enter、evening、every、everything、example、excellent、except、excited、excuse、exercise、expect、expensive、eye、face、fact、factory、fail、fair、fall、family、famous、far、farm、farmer、fast、fat、father、favorite、fear、feel、few、field、fight、fill、final、find、fine、finger、ear、envelope、earn、ease、edge、elder、empty、enemy、energy、engine、entrance
- 第三批（60 字，2026-12-02）：game、garden、gate、gather、gentle、get、gift、girl、give、glad、glass、go、goal、goat、gold、good、goodbye、grade、grandfather、grandmother、grape、grass、great、green、ground、group、grow、guess、guest、guide、guitar、hair、half、hall、hand、happy、hard、hat、have、head、health、healthy、hear、heart、heat、heavy、hello、help、here、high、hill、history、hit、hobby、hold、hole、holiday、home、homework、honest
- 其餘字目前只有字＋詞性，總表看得到，小考還不能考；例句與中文意思分批補齊。
- 補齊進度（2026-12-02 晚，背景分批補齊）：batch A～I 共 727 字；batch J（60 字，Level 3、4、5 各 20 字，打散混排）完成後累計 787 字；batch K（60 字，Level 3、4、5 各 20 字，打散混排）完成後累計 847 字；batch L（60 字，Level 3、4、5 各 20 字，打散混排）完成後累計 907 字，剩 5,023 字未補。選字順序：Level 3–4 剩字優先，再 Level 5–6，Level 1–2 最後。
- 補齊完成（2026-12-03，重置前連續補齊）：Level 1～6 各級平行補齊，batch_L1_01～14（839 字）、batch_L2_01～16（927 字）、batch_L3_01～12（671 字）、batch_L4_01～13（723 字）、batch_L5_01～14（828 字）、batch_L6_01～17（973 字），合併後累計 5,868 字可考（5,930 字總表 − 62 個斜線／括號複合字未補）。未補的 62 字皆為斜線複合字（如 actor/actress、a/an、criterion/criteria），依指示跳過，克漏字無法乾淨挖空；另 `am`、`n` 為 CEEC Level 6 條目，已按縮寫收錄。合併時修正 key：Level 4 `capital` 改回 `capital(ism)`（與 Level 2 `capital` 區分），`tactic`/`ethic`/`measure`/`statistic`/`greeting`/`stocking` 改回括號形式 `tactic(s)` 等，以對上主字表。
- 斜線複合字拆分（2026-12-03，老王決定拆開）：56 個斜線詞條（如 actor/actress、a/an、criterion/criteria、taxicab/taxi/cab）全部拆成獨立單字，每字保留原級別；其中 6 個拆出來的字（am、forward、media、medium、outward、upward）本來就已是獨立詞條且已補齊，不重複建檔，internet/internet 只拆出一個 internet；實際新增 106 字（Level 1：36、Level 2：32、Level 3：10、Level 4：6、Level 5：2、Level 6：20），各補中文意思、音標、3 句例句，318 句克漏字驗證 0 失敗。可考字由 5,868 → 5,974 字，總表由 5,930 → 5,980 字；剩下未補的只有 6 個括號 (s) 詞條（saving(s)、scale(s)、wage(s)、headphone(s)、refreshment(s)、sneaker(s)），不在本次拆分範圍。性別／正式口語差異已在意思與例句區分：actor/actress、god/goddess、hero/heroine 等分男女；yes/yeah、no/nope、doctor/doc 等分正式／口語；criterion/criteria 分單複數。
- 克漏字挖空修正（2026-12-03，配合拆分）：`mr.` 以句點結尾，原本 `\b` 句尾邊界挖不到（後面是空白，不是字母邊界），改為 `(?![A-Za-z])`；回歸驗證：舊有 5,868 字、17,604 句的 141 個既有失敗（多為 -ing 去 e 形如 writing、taller 等）集合完全不變，新 318 句 0 失敗。

## 已完成階段（2026-12-02）

- Stage 0：字表解析 + 60 字精編（中文意思對照劍橋、音標、每字 3 句高中程度例句）。
- Stage 1：依 Level 載入字表（data/level1–6.json，用到才載）；進度欄位擴充（Firestore users/{uid}/progress/{word}：firstSeen、correctDays、wrong、consec、stability、difficulty、nextReview、lastQuiz、difficult、wrongList、wrongListCorrect）。
- Stage 2：防短期記憶混合克漏字小考（新字約 3 成、複習約 4 成、已背抽考約 3 成；今天剛學的字今天不考；同一字同一天不重複考；干擾選項優先同詞性；每題隨機抽 3 句例句之一，變化形挖空）。
- Stage 3：7000單字表（Level 1–6 目錄、搜尋、狀態篩選未背／學習中／複習中／已背／困難字／錯題，每頁 50 字）。
- Stage 4：自建字庫群組（新增群組、單字卡加入字庫選單、群組內加字有自動完成、群組＋標籤多選小考；進度仍跟 7000 字 base 走，只有一份）。
- 7000單字表點字彈出單字卡（2026-12-02）：7000單字表每字可點，點了彈出該字的單字卡（音標、中文意思、例句、發音、狀態），卡片裡才有加入字庫選單，與單字卡共用同一套加入邏輯；表列本身不放選單。
- 小考範圍可依級別選（2026-12-02）：小考範圍除了群組、標籤，還可以勾 7000 字表級別 Level 1–6（可多選，不勾 = 全部級別），與群組／標籤是交集；同樣受防短期記憶規則約束（今天學的字不進正式小考）。
- 今天學的字練習考（2026-12-02）：今天剛學的字可以練習考（克漏字、4 選 1，同正式小考出題），但成績標註「短期記憶」，不計入狀態轉換。做法：練習考不呼叫 applyAnswer()，所以不會改 correctDays、consec、stability、difficulty、nextReview、lastQuiz、wrong、wrongList、difficult；練習紀錄仍存進 quizHistory，kind="practice"，家長在「紀錄」看得到「練習 · 短期記憶」標籤，家長週報的正式小考統計排除練習考，練習次數另外單列。
- Stage 5：發音（劍橋真人發音連結為主、瀏覽器語音備用）＋小考紀錄（每次小考一筆，含錯字與例句，家長在「紀錄」查看；可重複考，每次都留紀錄；本週摘要）。
- 分類：只由小考判定，無自按熟悉鈕。學習中＝學過但未在不同天答對；複習中＝不同天答對 1–2 次；已背＝不同天答對 3 次以上或間隔 21 天以上答對；困難字＝複習答錯 3 次以上；錯題＝考錯自動進、考對兩次自動出。
- 排程：FSRS 簡化版（目標保留率 0.90，2026-12-02 升級完成，取代 SM-2）：用 FSRS-4.5 預設權重子集算穩定度與難度，間隔隨答對次數拉長（實測 2→7→13→23→37→54 天），答錯回到 1 天；每字存 stability、difficulty（1–10）、nextReview、consec、wrong 五欄。

## 待做（下次）

- 補齊字庫：只剩 6 個括號 (s) 詞條未補（saving(s)、scale(s)、wage(s)、headphone(s)、refreshment(s)、sneaker(s)），以及約 70 個 PDF 換行遺漏字。
- 拼字、聽力題型（研究建議，尚未決定是否做）。
- 完整 FSRS 可改用 ts-fsrs 程式庫（目前是 FSRS 簡化版，權重固定）。

## 階段紀錄

- Stage 0–5：2026-12-02 完成並上線。
- Stage 6（家長週報＋FSRS 簡化版）：2026-12-02 完成並上線。家長週報在「紀錄」頁：本週小考次數與答對率、本週新學字數、已背／困難字／錯題數、今天到期複習字數、不熟字前 10 名、預計完成日。
- 小考中結束考試（2026-12-02）：正式小考和練習考進行中，題目下方都有「結束考試」按鈕，點了馬上回到小考開始頁，不用考完所有題；不算完成一次小考，不寫小考紀錄、不編分數。已經答過的題目在答題當下已個別處理（正式小考），維持原樣，未答的題不算。
- 7000單字表右側 A–Z 快速跳轉條（2026-12-02）：表右側一條 A–Z，點一下跳到該字母開頭的第一個字，按住拖著拉、滑到哪個字母就跳到哪個字母；以目前這一級＋搜尋＋狀態篩選後的字為準，跳到該字所在的頁（例如 Level 1 找 T 直接跳第 17 頁，不用一直按下一頁），跳到的字會反藍並移到畫面中間；該篩選下沒有該字母開頭的字時，該字母變灰，點了會提示換一級或清掉篩選。手機和電腦都能用（pointer 事件，touch-action:none）。
- 單字卡彈窗卡住修復（2026-12-02）：原因是 `.hidden{display:none}` 寫在 `.modal-overlay{display:flex}` 之前，同權重下後者蓋掉前者，關閉加 hidden 也藏不住，登入後還會直接看到空白彈窗。修法：加 `.modal-overlay.hidden{display:none}`（權重更高）＋關閉時另寫 inline `display:none`、開啟時清掉、關閉時 renderList 包 try/catch、沒字不開窗。✕ 關閉、點遮罩、Esc 都可關。
- 首頁 Landing 改版（2026-12-02）：照老王傳來的截圖重做首頁，功能全部保留。頂端導覽列「Vocab 7000 高中英文單字」＋今日單字／學習方式／填空小考／7000單字表＋開始學習按鈕（點了跳到對應功能區，沒登入先捲到登入區）；深綠 Hero：徽章「CEEC 高中英文參考詞彙表 · 學測 / 指考範圍」、大標題「把 7000 個單字，記進生活裡。」、副文「每天只要 20 分鐘：先用字卡學新字，隔天再用填空小考驗證。答對不算數，跨日答對、真的記住，才算學會。」；按鈕「開始今天的學習」（進單字卡）、「先試一題小考」（正式小考只考 1 題，防短期記憶規則不變）。Hero 下方照片熱點：用老王全家羊角村照片 hero.jpg（已在 repo，public），5 個 ? 熱點：運河 canal、茅草屋 cottage、花叢 flower、木橋 bridge、小船 boat，點了彈出該字單字卡；這 5 字已補齊中文意思、音標、3 句例句（可考字由 722 → 727 字），克漏字驗證通過。學習方式區：每天 20 分鐘三步驟說明。手機和電腦都適用（導覽列小螢幕只留開始學習）。

---
title: 中央發行說明
description: 尋找Experience Cloud應用程式發行說明的連結。 檢視新的教學課程影片、閱讀支援文章，並找到Experience League上的自助資源。
doc-type: release notes
last-update: December 2026
last-substantial-update: 2026-13-2026
author: mfrei
mini-toc-levels: 2
source-git-commit: 8bcf5fd3851c9536575aec3640d65959d236c5be
workflow-type: tm+mt
source-wordcount: '42820'
ht-degree: 10%
---
# [!DNL CX Enterprise]中央發行說明 — 2026年12月 {#top}

此頁面可協助您尋找最新資訊：

* 所有[!DNL CX Enterprise]應用程式的[發行說明](#application-release-notes)彙總（更新日期： **2026年12月3日**）
* [最新影片和支援文章](#articles) （依應用程式）

>[!TIP]
>
>若要收到關於此頁面新[!DNL CX Enterprise]功能和更新的每月電子郵件，請在[[!UICONTROL 電子報]](https://account.adobe.com/magazines)頁面上啟用&#x200B;**[!UICONTROL 優先產品更新]**。

## 活動 {#events}

| 應用程式 | 事件 | 說明 | 日期 | 註冊 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| [!DNL Adobe Experience Platform], [!DNL Real-Time CDP], [!DNL Adobe Journey Optimizer] | _Experience League LIVE_ | 更快速擴充、更靈活地演化：符合Adobe Experience Platform成長積分。 | 太平洋時間12月2日上午8:30 | [註冊](https://engage.adobe.com/ExpLeagueLive-261202.html){target="_blank"} |

若要尋找並註冊活動，請造訪[Experience League活動](https://experienceleague.adobe.com/zh-hant/events)。

## [!DNL CX Enterprise] 發行說明 {#application-release-notes}

瞭解所有[!DNL CX Enterprise]應用程式的新（及計畫）更新。

**重要：**&#x200B;某些應用程式每週發行。 若要取得最新消息，請經常造訪這些頁面。

上次更新： **2026年11月30日**

| 應用程式 | 新增日期 | 發行說明 URL | 新增功能 |
| ------------- | ------------- | ------------- | ------------- |
| **[!DNL Adobe Commerce]as a Cloud Service** | 2026年12月2日 | [Adobe Commerce as a Cloud Service發行說明](https://experienceleague.adobe.com/zh-hant/docs/commerce/cloud-service/release-notes){target="_blank"} | <ul><li>自訂電子郵件復本： `POST /V1/custom-email/send`接受選用的`ccEmails`和`bccEmails`陣列（12月2日；現在為Sandbox）</li><li>存貨來源指定：讀取及設定購物車專案指定來源的REST端點，加上來源及庫存可用性端點（12月2日）</li><li>購物車專案定價和折扣： `reset_custom_price`擴充功能屬性會移除自訂價格；設定為`false`的`apply_discounts`會從購物車價格規則中排除專案（12月2日）</li><li>客戶希望清單端點；傳送至`collect_taxes` webhook的自訂費用；在Admin中重新設計、可搜尋的活動和Webhook清單（12月2日）</li><li>透過GraphQL可讀取和建立產品審查（預設為停用）；用於銷退折讓單篩選、訂單和退貨(RMA)的自訂屬性（11月18日）</li><li>購物車專案的自訂屬性透過`addProductsToCart`突變；出貨專案篩選器webhook；新`observer.rma_save_before` webhook （11月10日）</li></ul>[教學課程與支援文章](#tutorials-commerce) |
| **[!DNL Adobe Journey Optimizer]** | 2026年11月24日 | [[!DNL Journey Optimizer] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/whats-new/release-notes){target="_blank"} | <ul><li>協調的行銷活動：根據先前訊息的執行中繼資料重新鎖定收件者，並使用新的對應函式讀取中繼資料值（可用性限制） （11月24日）</li><li>移轉交易式電子郵件行銷活動：移轉工作區現在支援行銷活動，因此您可以將現有行銷平台的交易式電子郵件轉換為API觸發的行銷活動（可用性限制） （11月17日）</li><li>首頁上的AI建議卡片會顯示Journey Custom Action失敗和Journey Anomaly Detected警示，並在[!DNL CX Enterprise Coworker] （可用性限制） （11月16日）中準備分析和後續步驟</li><li>Experience Manager片段的動態權杖替代：直接在內容片段中使用設定檔屬性路徑，不需要權杖對應（可用性限制） （11月5日）</li><li>個人化最佳化模型的設定檔和內容功能，以改善選件關聯性（可用性限制） （11月3日）</li></ul>[教學課程與支援文章](#tutorials-ajo) |
| **[!DNL Adobe Brand Visibility]（先前為[!DNL Adobe LLM Optimizer]）** | 2026年11月21日 | [品牌可見度發行說明](https://abv.adobe.com/articles/release-notes){target="_blank"} | <ul><li>機會：站外推薦的執行簡報（Reddit、YouTube、引自協力廠商來源）；新內容新鮮度以及H1和Metatags機會（11月21日）</li><li>代理程式流量：檢視Adobe受管理的Fastly CDN （11月21日）上來自個人代理程式（例如ChatGPT Agent和Meta Muse）的流量</li><li>提示程式庫和策略：依市場分組和篩選的建議，搭配星級預設市場（11月21日）</li><li>AI可見性：從支援的分析排除子網域；僅匯出選取的主題（11月21日）</li><li>概覽：結合設定進度和教學課程庫的快速入門頁面（10月31日）</li><li>提示程式庫：CSV匯入會以追蹤的背景工作形式執行（10月31日）</li></ul>[教學課程與支援文章](#tutorials-llm-optimizer) |
| **[!DNL Adobe Experience Manager]as a Cloud Service** | 2026年11月19日 | [Adobe Experience Manager as a Cloud Service 最新發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/release-notes/release-notes/release-notes-current){target="_blank"} | <ul><li>功能版本2026.11.0現已推出；2026.12.0計畫於2026年12月10日推出</li><li>網站：Adobe LLM Apps可讓品牌從現有網站建立應用程式，並發佈至ChatGPT和Claude</li><li>Assets：資產使用和效能的統一深入分析控制面板；品牌感知中繼資料透過AI產生中繼資料；Content Hub更新以供公開連結共用</li><li>Forms：透過[!DNL CX Enterprise Coworker]中的自然語言請求編寫互動式通訊；從提交PDF中排除檔案附件的選項</li><li>基礎：建置和執行階段的Java 25支援；APM適用的OpenTelemetry可用性限制</li></ul>[教學課程與支援文章](#tutorials-aem) |
| **[!DNL Adobe Campaign Classic]v7** | 2026年11月18日 | [[!DNL Campaign Classic] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/campaign-classic/using/release-notes/latest-release){target="_blank"} | <ul><li>重大漏洞的安全性更新（7.4.5、版本編號9421和7.4.4、版本編號9404、11月18日；需要重新啟動`nlserver`；Adobe代管執行個體已修正）</li><li>7.4.5 （建置9420、10月15日）：修正Analytics外部帳戶`Gone`錯誤、傳送卡在個人化擱置中、高CPU來自鎖定回圈、誤判的「垃圾郵件檢查失敗」錯誤，以及軟退信後未隔離收件者</li><li>重大漏洞的安全性更新（v7.4.3、版本編號9401、8月25日）</li><li>Adobe Analytics聯結器已移轉至Analytics 2.0 API （版本編號9400,8月11日）</li></ul>[教學課程與支援文章](#tutorials-campaign) |
| **[!DNL Adobe Customer Journey Analytics]** | 2026年11月18日 | [Customer Journey Analytics 發行說明](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/releases/latest?lang=en#releases){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]：使用Content Analytics資料詢問有關您內容的問題（全面發佈） （11月18日）</li><li>自動產生元件和專案的說明（10月29日；GA 11月18日）</li><li>[!DNL Coworker]的產品內體驗： Analysis Workspace中使用開啟專案作為內容的聊天面板（10月14日；GA 11月3日）</li><li>Adobe Brand Visibility整合，以測量AI驅動的探索如何推動網站參與（10月29日）</li><li>歷程畫布：比較百分比選項顯示節點、箭頭和流失與先前時段（10月19日）的百分點變更</li></ul>[教學課程與支援文章](#tutorials-cja) |
| **[!DNL Adobe Analytics]** | 2026年11月18日 | [[!DNL Analytics] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/analytics/release-notes/latest){target="_blank"} | <ul><li>Data Warehouse報表中的分類資料改善，包括已刪除值的空白（10月14日；GA 11月18日）</li><li>自動產生元件和專案的說明（10月29日；GA 11月18日）</li><li>視覺效果中精簡的圖例標籤（10月29日）</li><li>[!DNL Coworker Chat]：進階分析、量度變更的根本原因分析，以及在Analysis Workspace中開啟視覺效果（10月29日）</li><li>[!DNL CX Enterprise Coworker]可以將[!DNL Adobe Analytics]個專案和元件移轉至Customer Journey Analytics （10月26日）</li></ul>[教學課程與支援文章](#tutorials-analytics) |
| **Adobe Advertising** | 搜尋、社交和Commerce： 2026年11月16日<br>DSP： 2026年11月11日<br>Creative： 2026年11月6日 | <ul><li>[搜尋、社交和Commerce的新功能](https://experienceleague.adobe.com/zh-hant/docs/advertising/search-social-commerce/home){target="_blank"}</li><li>[DSP的新功能](https://experienceleague.adobe.com/zh-hant/docs/advertising/dsp/home){target="_blank"}</li><li>[Creative的新功能](https://experienceleague.adobe.com/zh-hant/docs/advertising/creative/home){target="_blank"}</li></ul> | <ul><li>搜尋、社交和Commerce：大部分的舊版UI功能現在都在新的UI中；ChatGPT廣告新增Target CPC和Target CPA競標、轉換行銷活動的計費事件設定，以及Adobe技術費用、可計費支出和估計稅項報告欄（11月16日）</li><li>搜尋、社交和Commerce：在最佳化產品組合中選擇使用Google Ads預算建議；保留或提高預算，絕不降低（11月4日）</li><li>搜尋、Social和Commerce：使用AI Max為Google Ads促銷活動提供的促銷活動層級品牌包含、品牌排除和URL包含，並支援大量表單（11月4日）</li><li>DSP：「區段報表」欄已重新命名；「計費報表」已新增已歸因的區段資料（11月11日）</li><li>DSP：視訊和CTV版位的位置鎖定目標設定（11月5日）</li><li>DSP：Creative Studio退出Beta版；ChatGPT廣告對話式廣告（11月4日；10月29日）</li><li>Creative：新的Creative資料庫會使用流量表（11月6日），為多個協力廠商託管的創意人員匯入廣告標籤</li><li>Creative： AI導向的決策樹編輯器(Beta) （10月28日）</li></ul> |
| **[!DNL Adobe Commerce Optimizer]** | 2026年11月16日 | [Adobe Commerce Optimizer發行說明](https://experienceleague.adobe.com/zh-hant/docs/commerce/optimizer/release-notes){target="_blank"} | <ul><li>Facet限制可透過客戶支援請求（11月16日）增加</li><li>在店面建議區塊中作為建議ID替代的參考金鑰（11月6日）</li><li>建議單位的缺貨排除篩選器（10月12日）</li><li>B2B共用目錄可自動布建為私人目錄檢視（10月1日）</li><li>多值HTTP標題觸發原則（9月9日）</li></ul>[教學課程與支援文章](#tutorials-commerce) |
| **[!DNL Adobe Target]** | 2026年11月12日 | [[!DNL Adobe Target] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/target/using/release-notes/release-notes){target="_blank"} | <ul><li>26.11.1：「活動」清單中的[!DNL Coworker]進入點：「檢閱我的即時測試」按鈕和每個活動的「詢問[!DNL Coworker]」功能表</li><li>26.10.2：修正活動概觀中錯誤顯示的目標設定、促銷活動編輯後建立的備份建議，以及約兩週後刪除的報告預設集；新增Safari支援（視覺化體驗撰寫器或增強體驗撰寫器不支援）</li><li>26.10.1：修正A4T報告錯誤，新新增的報告套裝和原始HTML會出現，而不是視覺化體驗撰寫器中體驗片段的選件名稱</li><li>26.9.8：樣本大小電腦（Beta版），可藉由估計流量、持續時間和最低可偵測效果來規劃實驗</li></ul>[教學課程與支援文章](#tutorials-target) |
| **[!DNL Adobe Experience Manager]6.5** | 2026年11月12日 | [[!DNL Experience Manager] 6.5 Service Pack 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-65/content/release-notes/release-notes){target="_blank"} | <ul><li>6.5.26.0 (Service Pack 26)：跨網站、Assets和Foundation的修正和增強功能</li><li>安全性：兩個重要修正關閉中繼資料編輯器中的伺服器端範本插入漏洞</li><li>Assets： C2PA認證偵測並簽署更新資產工作流程產生的轉譯</li><li>Sites：針對頁面編輯器和站點控制檯中的對比度、鍵盤和熒幕閱讀器問題修復了超過25個協助工具</li><li>發佈執行個體上的內容片段GraphQL鎖定爭用修正（安裝內容片段GraphQL索引套件1.1.1）</li></ul>[教學課程與支援文章](#tutorials-aem) |
| **[!DNL Adobe Marketo Engage]** | 2026年11月6 | [Marketo Engage 最新發行說明 &#x200B;](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/release-notes/current){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]計畫行銷活動技能：將行銷活動簡報轉換為[!DNL Marketo Engage]方案設定檔案</li><li>可呼叫的代理程式：以智慧行銷活動流程步驟執行的AI代理程式，並將結果寫回潛在客戶欄位</li><li>複製至此程式/資料夾選項以複製目的地</li><li>對已訂閱管理員的CRM同步狀態變更立即發出警報</li><li>[!DNL Marketo Engage]個新UI：重新整理的功能表、圖示和配置</li></ul>[教學課程與支援文章](#tutorials-marketo) |
| **[!DNL Adobe Journey Optimizer B2B Edition]** | 2026年11月6 | [Journey Optimizer B2B Edition 發行說明](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-b2b/user/release-notes){target="_blank"} | <ul><li>目標設定檔的靜態和動態人員清單，加上人員清單篩選器以依清單成員資格包含或排除設定檔</li><li>將人員新增至靜態人員清單或從靜態人員清單移除人員的歷程動作</li><li>用來識別畫布上節點的歷程節點標籤</li><li>使用變體分割路徑歷程節點(Beta)以進行A/B測試</li><li>增強&#x200B;_接聽支援多個觸發器的事件_&#x200B;節點</li></ul>[教學課程與支援文章](#tutorials-ajo-b2b) |
| **[!DNL Adobe Experience Manager]&#x200B;[!DNL Cloud Manager]** | 2026年11月5日 | [Experience Manager Cloud Manager 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-manager/content/release-notes/current){target="_blank"} | <ul><li>2026.11.0： AMS程式的Web層管道會將Dispatcher和Web層設定與完整棧疊部署分開部署</li><li>2026.11.0：程式碼品質(SonarQube)掃描不會再在大型專案中失敗</li><li>2026.11.0：網站使用CSV匯出顯示正確的月份標籤；重複使用存取權杖名稱不再覆寫現有的權杖</li><li>透過Smart Build模組層級的快取改善組建效能</li><li>客戶自管金鑰 (CMK) 自助服務</li></ul>[教學課程與支援文章](#tutorials-aem) |
| **[!DNL CX Enterprise Coworker]** | 2026年11月3日 | [[!DNL CX Enterprise Coworker] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/more-resources/release-notes){target="_blank"} | <ul><li>[!DNL Coworker Chat]： [!DNL Experience Platform]發行說明中列出的功能增強和修正</li><li>團隊的[!DNL Coworker]：從聊天、電子郵件預覽和編輯修正、隱藏清單管理、社交貼文預覽和帳戶連結（11月3日）建立行銷活動</li><li>連結至[!DNL CX Enterprise]中央發行說明</li></ul> |
| **[!DNL Adobe Marketing Campaign Analytics]** (原稱為 [!DNL Adobe Mix Modeler]) | 2026年10月29日 | [Marketing Campaign Analytics發行說明](https://experienceleague.adobe.com/zh-hant/docs/marketing-campaign-analytics/using/releases/latest){target="_blank"} | <ul><li>完整funnel模型：在建立模型時啟用，以顯示行銷如何透過funnel移動客戶；模型深入分析新增funnel流量視覺效果（10月29日）</li><li>付費媒體頻道焦點：針對付費媒體頻道貢獻的焦點模型深入分析（8月19日）</li><li>行銷績效摘要設定：選取量度，以及收入型模型的顯示方式（8月19日）</li><li>在協調的資料集設定（8月19日）中，依來源、詳細程度和本週開始篩選資料集規則</li><li>管道Adstock （3月30日）</li></ul>[教學課程與支援文章](#tutorials-mca) |
| **[!DNL Experience Platform]行動SDK** | 2026年10月28日 | [[!DNL Experience Platform] Mobile SDK 發行說明](https://developer.adobe.com/client-sdks/home/release-notes/){target="_blank"} | <ul><li>Brand Concierge iOS 5.10.2和Android 3.10.2：隱私權通知、代理程式訊息填補主題權杖和對齊修正（10月27日）</li><li>傳訊：iOS 5.18.0和Android 3.14.0推播權杖同步更新；Android BOM 3.25.0 （10月22日）</li><li>Edge： iOS 5.3.0和Android 3.2.0傳送裝置屬性至Edge Network，不受收集同意所影響（10月21日）</li><li>EdgeIdentity： iOS 5.2.0和Android 3.2.0新增`updateOperationalData` API （10月21日）</li><li>核心： iOS 5.13.0和Android 3.11.0新增正向作業資料規則結果（10月19日）</li></ul> |
| **[!DNL Adobe Experience Platform and Real-Time CDP]** | 2026年10月27日 | [[!DNL Experience Platform] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/release-notes/latest){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]：異常偵測技能（可用性限制）和通知技能；[!DNL Coworker]可在Microsoft 365 Copilot、ChatGPT和Claude中使用</li><li>目的地： 6sense帳戶（測試版）、交易台第三方受眾、交易台的新UID2轉換名稱空間 — CRM以及何時啟用一般可用</li><li>即時客戶個人檔案：支援非結構化資料（測試版）</li><li>目的地：資料登陸區域支援手動刪除Azure和AWS的匯出檔案</li><li>來源：Azure事件中樞虛擬網路允許清單已棄用</li></ul>[教學課程與支援文章](#tutorials-aep) |
| **[!DNL Adobe Workfront]** | 2026年10月22日（2026年第四季度） | [Adobe Workfront 產品版本](https://experienceleague.adobe.com/zh-hant/docs/workfront/using/product-announcements/product-releases/product-releases){target="_blank"} | <ul><li>[!DNL CX Enterprise Coworker]取代AI助理成為在[!DNL Workfront]和已連線的Adobe系統中工作的對話式介面（從10月22日起分階段推出）</li><li>將多份檔案分組為單一核准工作流程</li><li>Workfront MCP伺服器工具集：將MCP目錄限製為特定工具集，並依產品軟體權利檔案篩選</li><li>Google Cloud平台和Azure上例項的畫布控制面板開放Beta版</li><li>費率屬性階層會自動保持連線（工作流程Ultimate）</li></ul>[教學課程與支援文章](#tutorials-workfront) |
| **[!DNL Adobe GenStudio for Performance Marketing]** | 2026年10月15日 | [GenStudio for Performance Marketing 發行說明](https://experienceleague.adobe.com/zh-hant/docs/genstudio-for-performance-marketing/user-guide/release-notes#latest){target="_blank"} | <ul><li>可產生狀態：輪流調整內容，而非從頭再次提示</li><li>語音印刷：在具有LinkedIn和Meta等深入分析的頻道上，以您的品牌聲音提供副本</li><li>視覺提示：在選取的影像或影片中複製原版，或新增網頁URL作為參考內容</li><li>大量啟用：從單一啟用表格（9月15日）跨付費廣告頻道發佈多個已核准體驗</li><li>內容片段交換：將文字區塊取代為AEM中預先核准、可重複使用的內容片段（9月15日）</li></ul>[教學課程與支援文章](#tutorials-genstudio-marketing) |
| **[!DNL Adobe Brand Concierge]** | 2026 年 10 月 | [Brand Concierge 發行說明](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/release-notes/current){target="_blank"} | <ul><li>即時交談的交談評分：代表將每個交談的評分從0分到3，並儲存在潛在客戶記錄中</li><li>智慧清單觸發器和篩選器的Marketo Engage中的禮賓活動（禮賓參與、會議排程、即時聊天）</li><li>訪客面板中的完整Marketo設定檔和聊天前表單詳細資料</li><li>Composer 2.0中的Live Chat和Meeting預訂，並移交銷售技能（9月）</li><li>使用Marketo銷售線索和公司屬性的自訂路由規則（9月）</li></ul>[教學課程與支援文章](#tutorials-brand-concierge) |
| **[!DNL Adobe Campaign]v8** | 2026年10月15日 | [[!DNL Campaign] v8 發行說明](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/releases/release-notes){target="_blank"} | <ul><li>8.9.4：使用者端主控台UI主題可以儲存並在使用者之間共用</li><li>8.9.4：針對傳遞狀態和追蹤、當機、工作流程中的SQL錯誤、Snowflake/FFDA和Redshift載入，以及來自鎖定機制的CPU使用情形進行16項修正</li><li>8.9.3 （8月11日）： Adobe在升級期間套用的安全性修正</li><li>8.9.3：必須將傳送中使用的外部URL新增至「控制面板」的已核准允許清單</li><li>8.9.3： Adobe Analytics聯結器已移至Analytics 2.0 API</li></ul>[教學課程與支援文章](#tutorials-campaign) |
| **[!DNL Adobe Campaign]Web使用者介面** | 2026年9月22日 | [Campaign Web UI 發行說明](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/release-notes/release-notes){target="_blank"} | <ul><li>LINE頻道支援：在獨立傳遞或工作流程中建立並傳送LINE訊息</li><li>預算和傳遞開始核准型別</li><li>SMS傳送現在支援訪客型目標定位</li><li>擴充和建立對象活動中的外部資料庫擴充</li><li>管理員可以限制特定側邊導覽功能表專案</li></ul>[教學課程與支援文章](#tutorials-campaign) |
| **[!DNL Adobe System Status]** | 2026年9月16日 | [Adobe系統狀態發行說明](system-status-release-notes.md) | <ul><li>AI虛擬助理中用於連續提示的內容</li><li>根據您的權益和訂閱預設首頁、雲端和產品頁面（在&#x200B;**所有**&#x200B;和&#x200B;**我的事件**&#x200B;之間切換）</li><li>狀態MCP （測試版）：透過模型內容通訊協定，將Status API連線至AI代理程式和LLM</li><li>AI虛擬助理一般可用性（6月4日）</li><li>Status訂閱的Microsoft Teams通知（6月4日）</li></ul>[教學課程與支援文章](#status) |
| **[!DNL CX Enterprise]** | 2026年7月10日 | [[!DNL CX Enterprise] 中央UI和管理](https://experienceleague.adobe.com/zh-hant/docs/core-services/interface/more-resources/release-notes){target="_blank"} | <ul><li>同盟來賓帳戶的[!DNL CX Enterprise]支援（7月10日）</li><li>[!DNL CX Enterprise Coworker]： CX工作流程的Agentic AI應用程式（6月11日）</li><li>Agentic AI使用監控儀表板（6月1日）</li><li>Adobe [!DNL CX Enterprise]介面重新整理（深色模式，改善協助工具） （4月20日）</li></ul> |
| **[!DNL Adobe Commerce]** | 持續發佈 | [Adobe Commerce 和 Magento Open Source 發行說明](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/release/notes/adobe-commerce/2-4-9){target="_blank"} | <ul><li>在商店介面層級執行 REST API 產品資源庫繼承控制</li><li>`clearCart`個GraphQL突變現在可供開啟Source使用</li><li>PHP 8.5支援已新增；PHP 8.2支援已移除</li><li>REST和GraphQL API強制進行驗證碼驗證</li><li>USPS整合已移轉至OAuth 2.0的RESTful API</li><li>MariaDB 11.8/12.x和OpenSearch 3.x支援</li></ul>[教學課程與支援文章](#tutorials-commerce) |
| **[!DNL Adobe Workfront Fusion]** | 2026 年 6 月 | [Adobe Workfront Fusion 發行活動](https://experienceleague.adobe.com/zh-hant/docs/workfront-fusion/using/fusion-release-activity/fusion-releases-2026/fusion-2026-6-1){target="_blank"} | <ul><li>重新觸發程式特定情境執行</li><li>更新為「執行一次」功能</li></ul>[教學課程與支援文章](#tutorials-workfront) |
| **[!DNL Adobe Pass]** | 2026 年 5 月 (3.7.0.2) | [Adobe Pass 3.7.0 發行說明](https://experienceleague.adobe.com/zh-hant/docs/pass/authentication/product-releases/2026/auth-rn-370){target="_blank"} | <ul><li>OAuth2 型 MVPD 驗證的 PKCE 支援</li><li>TVE Dashboard 1.5.1</li><li>Apple SSO 設定不符的修正</li><li>HTTP 500 authorization-deny 的修正</li></ul>[教學課程與支援文章](#tutorials-pass) |
| **[!DNL Experience Manager]案頭應用程式** | 2026 年 5 月 13 日 | [[!DNL Experience Manager] 桌面應用程式發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-desktop-app/using/release-notes){target="_blank"} | <ul><li>整體穩定性和效能的錯誤修正 (v3.0.2)</li></ul> |
| **[!DNL Experience Manager]Assets Dynamic Media** | 2026 年 5 月 9 日 | [[!DNL Experience Manager] Assets Dynamic Media 發行說明](https://experienceleague.adobe.com/zh-hant/docs/dynamic-media-developer-resources/release-notes/s7rn2017){target="_blank"} | <ul><li>透過 HTTP/2 傳遞內容</li><li>Scene7 servlet 已新增驗證功能</li><li>FTP WebAdmin OKTA 驗證支援</li><li>Experience Cloud 組織 ID 支援觀看者分析</li><li>HTML5 檢視器中的鍵盤無障礙功能 (Image Serving 5.8.1)</li></ul> |
| **[!DNL Adobe Campaign Standard]** | 2026年4月24日(26.2) | [[!DNL Campaign Standard] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/campaign-standard/using/release-notes/release-notes){target="_blank"} | <ul><li>Debian 13 和 PostgreSQL 17 升級</li><li>增強的動態報告可靠性</li><li>增強的IMS驗證</li><li>選項中的加密密碼型別欄位</li><li>修正AEM內容擷取錯誤</li></ul>[教學課程與支援文章](#tutorials-campaign) |
| **[!DNL Marketo Engage]&#x200B;[!DNL Dynamic Chat]** | 2026年3月 | [Dynamic Chat 發行說明](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/release-notes/dynamic-chat){target="_blank"} | <ul><li>訪客等待時間限制</li><li>下載逐字稿</li><li>即時對話轉接邏輯全新改版</li></ul>[教學課程與支援文章](#tutorials-marketo) |
| **[!DNL Experience Manager]&#x200B;[!DNL Brand Portal]** | 2026 年 1 月 1 日 | [Experience Manager Brand Portal 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-brand-portal/using/introduction/brand-portal-release-notes){target="_blank"} | <ul><li>Dynamic Media 設定的重設按鈕</li><li>發佈前的來源資料夾驗證</li></ul> |
| **[!DNL Experience Manager]&#x200B;[!DNL Dispatcher]** | 2025 年 11 月 20 日 | [Experience Manager Dispatcher 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-dispatcher/using/getting-started/release-notes){target="_blank"} | <ul><li>Dispatcher設定中的`/allowedClients`控制項</li><li>429個回應的`stale-while-error`處理</li><li>虛名 URL 載入最佳化</li></ul> |
| **[!DNL Adobe Streaming Media Analytics]** | 2025 年 10 月 7 日 | [Streaming Media Analytics 發行說明](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/release-notes){target="_blank"} | <ul><li>支援排程資料</li></ul> |
| **[!DNL Experience Manager]&#x200B;[!DNL Assets Essentials]** | 2024 年 7 月 25 日 | [Experience Manager Assets Dynamic Media 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-assets-essentials/help/release-notes){target="_blank"} | <ul><li>Content Credentials 整合</li><li>資料夾內容的視覺化預覽</li><li>內容關聯式搜尋</li><li>資產和資料夾就地重新命名</li><li>Express 影片快速動作</li></ul> |
| **[!DNL Experience Manager]自動錶單轉換服務** | 2022 年 2 月 24 日 | [Automated Forms Conversion Service 發行說明](https://experienceleague.adobe.com/zh-hant/docs/aem-forms-automated-conversion-service/using/release-notes){target="_blank"} | <ul><li>將區段自動轉換為片段，以提高轉譯速度</li></ul> |

[頁面頂端](#top)

## 最新影片和支援文章 {#articles}

按應用程式連結到最新的影片教學課程和[支援](https://experienceleague.adobe.com/support/v2/en/?lang=zh-Hant)文章。

**正在尋找發行說明？** 請移至[發行說明表](#application-release-notes)，瞭解應用程式的新功能和修正。 以下各節僅列出影片和支援文章。

* [Adobe [!DNL CX Enterprise Coworker]](#ai)
* [[!DNL Adobe Experience Platform]](#tutorials-aep)
* [[!DNL Adobe Real-Time CDP]](#tutorials-rtcdp)
* [[!DNL Adobe Analytics]](#tutorials-analytics)
* [[!DNL Adobe Customer Journey Analytics]](#tutorials-cja)
* [[!DNL Adobe Streaming Media Analytics]](#tutorials-sma)
* [[!DNL Adobe Marketing Campaign Analytics]](#tutorials-mca)
* [[!DNL Adobe Experience Manager]](#tutorials-aem)
* [[!DNL Adobe Commerce]](#tutorials-commerce)
* [[!DNL Adobe Target]](#tutorials-target)
* [[!DNL Adobe Campaign]](#tutorials-campaign)
* [[!DNL Adobe Journey Optimizer]](#tutorials-ajo)
* [[!DNL Adobe Journey Optimizer B2B Edition]](#tutorials-ajo-b2b)
* [[!DNL Adobe Marketo Engage]](#tutorials-marketo)
* [[!DNL Adobe Workfront]](#tutorials-workfront)
* [[!DNL Adobe GenStudio for Performance Marketing]](#tutorials-genstudio-marketing)
* [[!DNL Adobe Pass]](#tutorials-pass)
* [[!DNL Adobe Document Cloud]](#tutorials-document-cloud)
* [[!DNL Adobe Creative Cloud for enterprise]](#tutorials-creative-cloud)
* [[!DNL Adobe Brand Concierge]](#tutorials-brand-concierge)
* [[!DNL Adobe LLM Optimizer]](#tutorials-llm-optimizer)
* [客戶資料管理 — 對話](#tutorials-voices)
* [客戶體驗協調藍圖](#tutorials-blueprints)
* [Adobe 的認證](https://experienceleague.adobe.com/zh-hant/certification-home){target="_blank"}
* [Adobe產品安全漏洞](https://helpx.adobe.com/tw/security.html){target="_blank"}

### [!DNL CX Enterprise Coworker]和AI資源 {#ai}

尋找[!DNL CX Enterprise]應用程式中針對[!DNL Coworker]和AI功能發佈的最新學習資源。 如需[!DNL Coworker]中的新功能和修正，請參閱[[!DNL CX Enterprise Coworker] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/more-resources/release-notes){target="_blank"}。

| 應用程式 | 更新 | 說明 | 已更新 |
| ------- | ------- | ------- | ------- |
| [!DNL Coworker] | **歷程** | [與同事加速客戶歷程協調](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/journeys/accelerate-personalized-customer-engagement){target="_blank"} — 瞭解[!DNL Coworker]如何透過識別訪客對象、在[!DNL Journey Optimizer]中建立歷程以及準備促銷訊息，將行銷目標轉換為個人化參與歷程。 | 2026年11月5日 |
| [!DNL Coworker] | **客群** | [為什麼我的對象人數增加或減少？](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/audiences/why-your-audience-size-changed){target="_blank"}  — 瞭解如何在[!DNL Coworker]中使用純語言提示來調查未預期的對象規模變更，使用因果分析將其與營運資料連線並排除設定變更。 | 2026年11月5日 |
| [!DNL Coworker] | **歷程** | [使用合作者比較歷程版本](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/journeys/journey-version-comparison){target="_blank"} — 瞭解如何將[!DNL Journey Optimizer]歷程的版本與活動、分支和歷程屬性的視覺比較和詳細變更摘要進行比較。 | 2026年11月4 |
| [!DNL Coworker] | **AI平台** | [[!DNL Adobe CX Enterprise Coworker] 適用於AI平台](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/ai-platforms){target="_blank"} — 瞭解如何在Microsoft 365 Copilot、ChatGPT、Claude和其他AI平台中使用[!DNL Coworker]，包括先決條件、設定步驟、範例提示和已知限制。 | 2026年11月4 |
| [!DNL Coworker] | **歷程** | [使用同事模擬歷程](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/journeys/simulate-journey-using-coworker){target="_blank"} — 瞭解如何在發佈之前模擬[!DNL Journey Optimizer]歷程以測試路徑、接收校樣訊息和檢閱路徑涵蓋範圍。 | 2026年11月3日 |
| [!DNL Coworker] | **工作流程** | [同事聊天工作流程](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/workflows){target="_blank"} — 現在列出檢查[!DNL Experience Manager]工作流程和探索Dispatcher深入分析的技能，加上清查分佈、清查健康狀態、歷程和重複偵測的新受眾技能。 | 2026年11月2 |
| [!DNL Coworker] | **開始使用** | [開始使用同事聊天](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/ui-guide){target="_blank"} — 重寫以符合目前的介面，包括帳戶功能表、導覽邊欄、**成品**、**體驗內容**，以及如何選擇組織和沙箱。 | 2026年10月26日 |
| [!DNL Coworker] | **歷程** | [從影像建立歷程](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/journeys/create-journey-from-image){target="_blank"} — 瞭解[!DNL Coworker]如何在[!DNL Journey Optimizer]中將流程圖影像（例如行銷團隊的投影片）轉換為準備編輯的歷程。 | 2026年10月23日 |
| [!DNL Experience Manager] | **登陸頁面** | [與同事建立並調整AEM登陸頁面](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/brand-visibility/create-and-refine-aem-landing-page){target="_blank"} — 瞭解如何使用現有的[!DNL Experience Manager]頁面作為範本、套用行銷活動內容和SEO中繼資料，以及在通用編輯器中調整影像和復本，將行銷活動簡介轉換為登陸頁面草稿。 | 2026年10月23日 |
| [!DNL Coworker] | **警報** | [客戶警示與Experience Platform和同事](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/alerts/customer-alerts){target="_blank"} — 瞭解同事如何為[!DNL Experience Platform]管理員提供警示嚴重性、狀態、最常發生的警示型別，以及受嚴重警示影響最大的物件的對話摘要，以及如何管理訂閱。 | 2026年10月16日 |
| [!DNL Coworker] | **資料深入分析** | [透過同事、AEM和CJA加速資料深入分析](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/data-insights/accelerate-data-insights){target="_blank"} — 瞭解[!DNL Coworker]如何連線[!DNL Experience Manager]、[!DNL Experience Platform]、Web SDK和[!DNL Customer Journey Analytics]以規劃及執行實作，讓網站參與資料準備好進行分析。 | 2026年10月14日 |
| [!DNL Coworker] | **Experience League LIVE** | [同事已解除鎖定](https://www.youtube.com/live/hrNuDVQFtLA){target="_blank"}：同事中的對象和歷程B2C功能 | 2026年10月8日 |
| [!DNL Coworker] | **行銷活動** | [與同事一起規劃數位行銷活動啟動](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/workflow-and-planning/plan-digital-campaign-launch){target="_blank"} — 瞭解如何透過一次聊天中建立對象、歷程、內容和登陸頁面，以規劃及啟動B2C行銷活動。 | 2026年10月8日 |
| [!DNL Adobe Target] | **最佳化** | [加速使用同事、AEM和Target的實驗](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/optimization/accelerate-experimentation){target="_blank"} — 檢視跨產品工作流程，在WKND Magazine頁面上建立實驗，讓同事協調達成目標所需的Adobe功能。 | 2026年10月8日 |
| [!DNL Coworker] | **技能** | [使用資料驗證技能驗證資料集品質](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/data-insights/validate-dataset-quality-for-cja){target="_blank"} — 瞭解資料驗證技能如何在您建立儀表板和歷程之前，檢查Customer Journey Analytics資料集的結構描述、身分和欄位品質問題。 | 2026年10月8日 |
| [!DNL Coworker] | **技能** | [管理及反複處理技能](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/customizations/skills/manage-and-iterate-on-skills){target="_blank"} — 瞭解如何編輯、評估基準比較，以及隨著時間推移刪除技能。 | 2026年10月8日 |
| [!DNL Coworker] | **整合** | [瞭解同事中的整合](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/customizations/integrations/understanding-integrations-in-coworker){target="_blank"} — 取得同事中的整合導覽，包括內容、您為何要使用以及如何使用介面。 | 2026年10月8日 |
| [!DNL Coworker] | **外掛程式** | [管理您組織的外掛程式](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/customizations/plugins/manage-plugins-for-your-org){target="_blank"} — 瞭解管理員如何使用核准的外掛程式來延長同事聊天時間，並控管技能和相關工具的存取權。 | 2026年10月8日 |

[頁面頂端](#top)

### [!DNL Adobe System Status] {#status}

[!DNL Adobe System Status] 提供有關 Adobe 產品和服務的詳細資訊、狀態更新和電子郵件通知。 收到有關服務中斷、作業中斷和維護事件的通知。 檢視狀態更新於[status.adobe.com](https://status.adobe.com/zh-tw/){target="_blank"}。 如需新功能和修正，請參閱[[!DNL Adobe System Status] 發行說明](system-status-release-notes.md)。

如需累積發行說明，請參閱[Adobe系統狀態發行說明](system-status-release-notes.md)。

### [!DNL Adobe Experience Platform]影片和支援文章 {#tutorials-aep}

如需新功能和修正，請參閱[[!DNL Experience Platform] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/release-notes/latest){target="_blank"}。

### 全新AEP教學課程

檢視[!DNL Experience Platform]的最新影片教學課程。

| 發佈日期 | 應用程式 | 名稱 | 類型 | 說明 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| 2026年12 | [!DNL Experience Platform], [!DNL Real-Time CDP], [!DNL Journey Optimizer] | [[!DNL Experience League LIVE]：使用Adobe Experience Platform成長積分，更快速擴充、更靈活地演化](https://engage.adobe.com/ExpLeagueLive-261202.html){target="_blank"} | 事件 | 瞭解[!DNL Experience Platform]成長積分，這是隨著您的需求變更而為[!DNL Real-Time CDP]或[!DNL Journey Optimizer]投資新增容量的彈性方式。 於太平洋時間12月2日上午8:30上線。 |
| 2026 年 10 月 | [!DNL Experience Platform] | [AI助理安全性總覽](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/tutorials/ai-assistant/security-overview){target="_blank"} | 影片 | 根據Adobe的AI Assistant安全性說明書，取得Adobe Experience Platform中AI Assistant背後的安全性功能概觀。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [監視並解決成長信用超額](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/tutorials/license-usage/growth-credits/monitor-and-address-growth-credit-overage){target="_blank"} | 教學課程 | 瞭解如何在Adobe Experience Platform中監控成長信用使用情況，並在超額影響您的帳戶之前解決超額問題。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [排程串流容量](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/tutorials/license-usage/growth-credits/schedule-streaming-capacity){target="_blank"} | 影片 | 瞭解如何在重大業務事件之前排程額外的串流容量，讓Experience Platform在流量激增期間保持即時服務順暢運作。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [成長積分](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/tutorials/license-usage/growth-credits/what-are-growth-credits){target="_blank"} | 影片 | 瞭解什麼是增長積分，以及它們如何幫助Adobe Experience Platform客戶管理超過其合約限制的使用量。 |
| 2026 年 10 月 | [!DNL Real-Time CDP] | [管理批次對象容量](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/tutorials/license-usage/growth-credits/manage-batch-audience-capacity){target="_blank"} | 影片 | 瞭解如何使用增長點數來新增批次對象評估容量，以便Experience Platform跟上行銷團隊的需求。 |

<!-- 
#### New [!DNL Experience Platform] support knowledge base articles{#kb-aep}

New articles and updates to existing articles for [!DNL Experience Platform].

| Published | Name | Type | Description |
| --------- | ---- | ---- | ----------- |
| June 2026 | [SFTP destination connection fails in Adobe Experience Platform](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-33771) | New article | Learn about the solutions to the issue when the SFTP destination connection fails in Adobe Experience Platform even when all required IP addresses are allow-listed and the credentials are correct because the SFTP server supports only outdated SSH key exchange algorithms that are incompatible with the validator. |
-->

### [!DNL Adobe Real-Time CDP]影片和支援文章 {#tutorials-rtcdp}

如需新功能和修正，請參閱[[!DNL Experience Platform] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-platform/release-notes/latest){target="_blank"}，其中也涵蓋[!DNL Real-Time CDP]。

#### Real-Time CDP教學課程

檢視 Real-Time CDP 的最新教學影片和支援文章。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 8 月 | [瞭解您的對象及其啟用位置](https://experienceleague.adobe.com/zh-hant/docs/cx-enterprise-agentic-tools/using/in-action/query-audiences){target="_blank"} | 文章 | 瞭解如何使用透過CX [!DNL Coworker]閘道連線至Real-Time CDP的AI使用者端來評估對象健康情況、找出啟用差距，以及取得您區段的策略建議，而不需導覽多個平台畫面。 |

**更多說明**

* 教學課程影片： [Real-Time CDP教學課程](https://experienceleague.adobe.com/zh-hant/docs/platform-learn/tutorials/rtcdp/understanding-the-real-time-customer-data-platform){target="_blank"}

* 產品檔案： [Real-Time CDP](https://experienceleague.adobe.com/zh-hant/docs/real-time-customer-data-platform){target="_blank"}

### [!DNL Adobe Analytics]影片和支援文章 {#tutorials-analytics}

Adobe Analytics 版本會在持續傳遞模式上運作，允許以更可擴展且分階段的方法進行功能部署。 發行說明每月會有多次更新。 如需新功能和修正，請參閱[[!DNL Analytics] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/analytics/release-notes/latest){target="_blank"}。

#### AppMeasurement {#appm}

* [適用於JavaScript的AppMeasurement發行說明](https://github.com/adobe/appmeasurement/releases){target="_blank"}

<!--
#### New [!DNL Analytics] support knowledge base{#kb-analytics}

New articles and updates to existing articles for [!DNL Analytics].

| Published | Name | Type | Description |
| --------- | -------- | --------- | --------- |
| February 2026 | [Data Warehouse export contains values exceeding 255 bytes due to escape sequences](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-29977){target="_blank"} | New article | Learn about the solutions to the issue when Data Warehouse export contains field values that exceed the 255-byte limit because special characters are escaped with additional backslashes. |
-->

### [!DNL Adobe Customer Journey Analytics]影片和支援文章 {#tutorials-cja}

如需新功能和修正，請參閱[[!DNL Customer Journey Analytics] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/analytics-platform/using/releases/latest?lang=en#releases){target="_blank"}。

#### [!DNL Customer Journey Analytics] 最新教學課程

全新的 [!DNL Customer Journey Analytics] 教學課程

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 9 月 | [在Analysis Workspace專案中將區段用作維度](https://experienceleague.adobe.com/zh-hant/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions){target="_blank"} | 影片 | 瞭解在Analysis Workspace專案中做為維度使用時，如何比較和視覺化區段。 |
| 2026 年 9 月 | [建立快速區段](https://experienceleague.adobe.com/zh-hant/docs/customer-journey-analytics-learn/tutorials/components/filters/create-a-quick-filter){target="_blank"} | 影片 | 瞭解如何直接在您的專案中建立快速區段，以根據簡單條件分段元件資料並立即檢視結果。 |
| 2026 年 9 月 | [區段總覽](https://experienceleague.adobe.com/zh-hant/docs/customer-journey-analytics-learn/tutorials/components/filters/introduction-to-filters-in-cja){target="_blank"} | 影片 | 瞭解Customer Journey Analytics中區段產生器的關鍵元件。 |
| 2026 年 9 月 | [探索自由格式表格中的列和欄設定](https://experienceleague.adobe.com/zh-hant/docs/customer-journey-analytics-learn/tutorials/analysis-workspace/freeform-tables/cja-explore-row-and-column-settings-in-freeform-tables){target="_blank"} | 影片 | 瞭解Analysis Workspace中自由格式表格設定及其如何影響傳入這些表格的資料。 |
| 2026 年 9 月 | [在Analysis Workspace中使用日期範圍和比較](https://experienceleague.adobe.com/zh-hant/docs/customer-journey-analytics-learn/tutorials/analysis-workspace/calendar-and-date-ranges/cja-use-date-ranges-and-comparisons){target="_blank"} | 影片 | 瞭解如何在專案中使用日期範圍比較來分析效能。 |

<!--
#### New [!DNL Customer Journey Analytics] support knowledge base{#kb-cja}

New articles and updates to existing articles for [!DNL Customer Journey Analytics].

| Published | Name | Type | Description |
| --------- | ---- | ---- | ----------- |
| October 2026 | [Derived field containers are limited to event, session, and person scope](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50143) | New article | Learn about the solutions to the issue when derived field functions in Customer Journey Analytics support only event, session, and person scope containers and don't allow a dimension to act as a container. |
-->

### [!DNL Marketing Campaign Analytics]影片和支援文章 {#tutorials-mca}

[!DNL Marketing Campaign Analytics]是以[!DNL Adobe Experience Platform]為基礎，可測量行銷活動績效，並有助於最佳化付費、贏取和擁有的管道間的行銷計畫。 如需新功能和修正，請參閱[[!DNL Marketing Campaign Analytics] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/marketing-campaign-analytics/using/releases/latest){target="_blank"}。

* [Marketing Campaign Analytics檔案](https://experienceleague.adobe.com/zh-hant/docs/marketing-campaign-analytics/using/overview){target="_blank"}，以尋找產品概述、操作指南和發行資訊。

### [!DNL Adobe Experience Manager]影片和支援文章 {#tutorials-aem}

如需新功能和修正專案，請參閱[[!DNL Experience Manager] as a Cloud Service發行說明](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-cloud-service/content/release-notes/release-notes/release-notes-current){target="_blank"}。

#### [!DNL Experience Manager] 最新教學課程

Experience Manager as a Cloud Service的最新影片教學課程和支援文章。

* [最新AEM CS版本概觀影片](https://experienceleague.adobe.com/zh-hant/events#f-el_product=Experience%20Manager%20as%20a%20Cloud%20Service){target="_blank"}

專為 [!DNL Experience Manager as a Cloud Service] 發佈的新影片教學課程和書面教學課程 (文章)。

| 發佈日期 | 應用程式 | 名稱 | 格式 | 說明 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| 2026 年 11 月 | [!DNL AEM Assets] | [處理輪廓](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/authoring/processing-profiles){target="_blank"} | 影片 | 瞭解如何在AEM Assets中處理設定檔。 |
| 2026 年 11 月 | [!DNL AEM Assets] | [設定並設定品牌感知中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/metadata/brand-aware-metadata#set-up-and-configure-brand-aware-metadata){target="_blank"} | 影片 | 瞭解如何在AEM Assets中設定並設定品牌感知中繼資料。 |
| 2026 年 10 月 | [!DNL AEM Sites] | [Adobe LLM應用程式總覽](https://experienceleague.adobe.com/zh-hant/docs/llm-apps/using/overview){target="_blank"} | 影片 | 瞭解什麼是Adobe LLM應用程式，以及它對您的品牌有何作用。 |
| 2026 年 10 月 | [!DNL AEM Forms] | [建立一般對應元件以顯示依狀態提交的表單](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/cloud-service/forms/generic-map-component/introduction){target="_blank"} | 程式碼範例 | 瞭解如何在AEM Sites中建置通用的互動式USA地圖元件，依狀態顯示表單提交。 |
| 2026 年 10 月 | [!DNL AEM Sites], [!DNL AEM Assets], [!DNL AEM Forms] | [透過OpenTelemetry的可觀察性概觀](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/cloud-service/observability-via-opentelemetry/opentelemetry-in-aem){target="_blank"} | 文章 | 瞭解AEM as a Cloud Service中透過OpenTelemetry提供的可觀察性，以及為何使用、何時使用以及如何使用。 |
| 2026 年 10 月 | [!DNL AEM Sites], [!DNL AEM Assets], [!DNL AEM Forms] | [設定OpenTelemetry以深入分析AEM應用程式](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/cloud-service/observability-via-opentelemetry/configure-opentelemetry){target="_blank"} | 教學課程 | 瞭解如何在AEM as a Cloud Service中設定OpenTelemetry，包括YAML設定檔、Cloud Manager密碼、設定管道和驗證。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [管理許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/governance/permissions-management){target="_blank"} | 影片 | 瞭解如何在AEM Assets Assets檢視中管理許可權和存取權。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [管理AEM Assets的存取權](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/governance/grant-access){target="_blank"} | 影片 | 瞭解如何授與及管理AEM Assets的存取權。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [Assets檢視中的智慧標籤和分類管理](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/metadata/tagging-and-taxonomy){target="_blank"} | 影片 | 瞭解智慧標籤、如何封鎖不要的智慧標籤，以及如何在AEM Assets Assets檢視中管理和使用標籤分類法。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [品牌感知中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/metadata/brand-aware-metadata){target="_blank"} | 影片 | 瞭解AEM Assets提示編輯器如何透過AI產生的品牌感知中繼資料自動增強您的資產。 |
| 2026 年 10 月 | [!DNL AEM Sites], [!DNL AEM Forms] | [使用Co-worker建立AEM Sites，使用最適化表單與我們連絡的頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/cloud-service/forms/aem-forms-coworker/using-coworker-with-aem-forms){target="_blank"} | 文章 | 瞭解如何使用Co-worker建立內嵌最適化表單的AEM Sites聯絡我們頁面，包括自動填入城市和州的郵遞區號查詢功能，以及在Azure儲存空間中儲存資料的提交流程。 |
| 2026 年 10 月 | [!DNL AEM Sites] | [使用CX Enterprise Coworker創作AEM Sites頁面](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/brand-visibility/author-web-pages){target="_blank"} | 影片 | 瞭解CX Enterprise Coworker如何協助您在AEM Sites頁面上撰寫新體驗，包括使用視覺內容片段建立首頁促銷活動。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [與同事一起在AEM Assets中建立您的品牌](https://experienceleague.adobe.com/zh-hant/docs/coworker/content/chat/use-cases/brand-visibility/onboard-aem-assets){target="_blank"} | 影片 | 瞭解如何使用同事在AEM Assets中設定及設定您的DAM。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [Assets檢視中的中繼資料表單](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/metadata/metadata-schemas-and-forms){target="_blank"} | 影片 | 瞭解如何在AEM Assets Assets檢視中設定和使用中繼資料表單。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [使用資產檢視](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/overview#browse-search-and-download-assets-in-the-assets-view){target="_blank"} | 影片 | 瞭解在AEM Assets Assets檢視中瀏覽、搜尋和下載資產的基本知識。 |
| 2026 年 10 月 | [!DNL AEM Forms] | [使用Microsoft Entra的安全AEM Forms入口網站](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/cloud-service/forms/aem-with-entra-id/secure-forms-portal-wth-entra){target="_blank"} | 教學課程 | 瞭解如何使用Microsoft Entra ID保護AEM Forms Portal的安全。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [AEM Assets Assets檢視中的Dynamic Media](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/asset-distribution/dynamic-media){target="_blank"} | 影片 | 瞭解如何在AEM Assets Assets檢視中檢視Dynamic Media轉譯。 |
| 2026 年 10 月 | [!DNL AEM Assets] | [Assets檢視報告和深入分析](https://experienceleague.adobe.com/zh-hant/docs/experience-manager-learn/assets/governance/insights){target="_blank"} | 影片 | 瞭解如何在AEM Assets Assets檢視中使用見解和報表，以瞭解資產使用情況。 |

#### 新的 [!DNL Experience Manager] 支援知識庫{#kb-aem}

[!DNL Experience Manager] 的新文章和現有文章的更新。

| 發佈日期 | 名稱 | 類型 | 說明 |
| --------- | -------- | --------- | --------- |
| 2026 年 11 月 | [緩解Dynamic Media上Adobe Scene7 SDK範例頁面中的XSS漏洞](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45127) | 新文章 | 瞭解當Dynamic Media隨附的Adobe Scene7 SDK範例頁面中的跨網站指令碼(XSS)漏洞允許精心編制的`serverurl`引數在瀏覽器中插入並執行任意[!DNL JavaScript]或HTML時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Dynamic Media中啟用OpenAPI的授權需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43911) | 新文章 | 瞭解當AEM Dynamic Media中的OpenAPI功能無法啟動或設定，因為組織沒有必要的Dynamic Media權益時，問題的解決方案。 |
| 2026 年 11 月 | [Dynamic Media Classic案頭應用程式授權和使用需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45369) | 新文章 | 瞭解當您需要知道Dynamic Media Classic案頭應用程式是否為免費軟體，及其操作是否需要後端授權時，該問題的解決方案。 |
| 2026 年 11 月 | [在AEM Dynamic Media中疑難排解間歇性FTP上傳逾時](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44504) | 新文章 | 瞭解FTP上傳至Dynamic Media FTP伺服器時斷時續、重試後有時上傳相同檔案，以及出現一般訊息（例如&#x200B;*連線逾時*&#x200B;或&#x200B;*傳輸失敗*）時問題的解決方案。 |
| 2026 年 11 月 | [在資產啟動時管理Dynamic Media Classic快取失效](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44345) | 新文章 | 瞭解問題的解決方案，以瞭解Dynamic Media Classic是否有超出CDN快取的快取階層，以及資產啟動或發佈時每個階層的快取有效期(TTL)行為。 |
| 2026 年 11 月 | FTP上傳後[Dynamic Media批次工作掛起](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46192) | 新文章 | 瞭解當由FTP上傳觸發的已排程Dynamic Media批次工作維持作用中數小時而未完成、工作記錄顯示錯誤（例如&#x200B;*無法載入資產ID為*&#x200B;的資產）以及其他資產保持封鎖狀態時問題的解決方案。 |
| 2026 年 11 月 | [AEM Dynamic Media：資產發佈狀態未在Dynamic Media Classic中更新](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44779) | 新文章 | 瞭解當AEM資產同步至Dynamic Media Classic、收到[!UICONTROL 上次發佈]日期，並可透過公用傳送URL存取，但不會在Dynamic Media Classic中顯示綠色發佈指標時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Dynamic Media：範本編輯器中未顯示自訂字型](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45225) | 新文章 | 瞭解當透過AEM Assets上傳和發佈的自訂字型未出現在Dynamic Media範本中的字型選擇下拉式清單中，或出現在範本編輯器中的其他名稱下時，問題的解決方案。 |
| 2026 年 11 月 | [已發佈的資產未與AEM as a Cloud Service中的Dynamic Media同步](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44746) | 新文章 | 瞭解當AEM as a Cloud Service中發佈的資產未同步至Dynamic Media，且資產屬性中的Dynamic Media中繼資料在發佈後未更新時，此問題的解決方案。 |
| 2026 年 11 月 | [Dynamic Media的影像同步問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44658) | 新文章 | 瞭解上傳至AEM 6.5 LTS的影像在排程的同步工作後間歇性未出現在Dynamic Media (Scene7)中（通常是在高流量資產移動期間）的問題解決方案。 |
| 2026 年 11 月 | [從AEM中的存放庫路徑建立及下載內容封裝](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44933) | 新文章 | 瞭解當您需要從特定的AEM存放庫路徑匯出內容作為可下載的套件，以將其傳輸至另一個環境或保留時間點副本時，該問題的解決方案。 |
| 2026 年 11 月 | [使用者在AEM使用者控制檯中不可見，且無法重新建立，因為&#x200B;*已存在*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45103) | 新文章 | 瞭解在AEM使用者控制檯搜尋結果中遺失使用者帳戶，嘗試重新建立這些帳戶時傳回&#x200B;*已存在*&#x200B;錯誤，且使用者節點仍存在於`/home/users`下時，此問題的解決方案。 |
| 2026 年 11 月 | 將Adobe Experience Manager升級為Service Pack 25[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45161)後，[!UICONTROL 工具]功能表選項沒有回應 | 新文章 | 瞭解選取[!UICONTROL 工具]功能表選項（例如[!UICONTROL Forms]或[!UICONTROL 檢視交易報告]）時，即使交易報告仍可透過其直接URL存取，AEM升級至Service Pack 25後仍不會產生回應。 |
| 2026 年 11 月 | 環境升級後無法存取[AEM作者執行個體URL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45257) | 新文章 | 瞭解在環境升級或基礎架構變更後，從各種網路（包括內部網路或遠端存取解決方案）存取一個或多個AEM編寫執行個體URL時問題的解決方案。 |
| 2026 年 11 月 | [AEM：由於DAM資料夾許可權不足，使用者無法上傳資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45073) | 新文章 | 瞭解僅具有`/content/dam`讀取存取權的帳戶無法在AEM中上傳、刪除或修改資產，且[!UICONTROL 新增資產]按鈕不可見時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45082)中，內容AI 搜尋啟用傳回&#x200B;*403 Forbidden* | 新文章 | 瞭解當AEM內容AI 搜尋啟動或設定失敗並出現&#x200B;*HTTP 403 Forbidden*，且&#x200B;*需要有效的實驗範圍才能存取此實驗API*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [Adobe Experience Manager：間斷&#x200B;*無法儲存*&#x200B;訊息，但已儲存變更](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45384) | 新文章 | 瞭解當您在AEM中編輯及儲存內容時，*無法儲存*&#x200B;訊息會斷斷續續出現時問題的解決方案，即使變更經常會保留。 |
| 2026 年 11 月 | [ABAC規則對應到AEM Content Hub中不正確的群組](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46378) | 新文章 | 瞭解當AEM Content Hub中的ABAC規則變更對應到錯誤的群組名稱時，即使您存放庫中存在預期的群組，該問題的解決方案。 |
| 2026 年 11 月 | [AEM： AMCV和AMCVS Cookie的HttpOnly和安全屬性支援](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43952) | 新文章 | 瞭解當安全性評估建議在所有應用程式Cookie上啟用Secure和HttpOnly旗標時，這個問題的解決方案，而且您需要知道HttpOnly是否可套用至Adobe Experience Cloud Identity Service (ECID)設定的AMCV和AMCVS Cookie。 |
| 2026 年 11 月 | [解決Adobe Edge Delivery Services中規範URL與結尾斜線重寫不符的問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44961) | 新文章 | 瞭解當Adobe Edge Delivery Services中的請求在結尾有斜線（例如`/blog/`）時尋找`blog/index.md`，並在檔案不存在時傳回&#x200B;*HTTP 404*，而非斜線路徑會解析為檔案（例如`blog.md`）時問題的解決方案。 |
| 2026 年 11 月 | [TIFF檔案預覽和轉譯未在Adobe Experience Manager中產生](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44984) | 新文章 | 瞭解TIFF （`.tif`或`.tiff`）資產在AEM Assets預覽中顯示空白頁面，但未產生其轉譯，而JPG和PNG檔案如預期運作時，問題的解決方案。 |
| 2026 年 11 月 | [*net：：ERR_CONNECTION_RESET*&#x200B;載入通用編輯器CORS程式庫時發生錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44993) | 新文章 | 瞭解從`https://universal-editor-service.adobe.io/cors.js`載入通用編輯器CORS程式庫指令碼時因瀏覽器中發生&#x200B;*net：：ERR_CONNECTION_RESET*&#x200B;錯誤而失敗的問題。 |
| 2026 年 11 月 | [AEM動作功能表和RTF編輯器未載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44996) | 新文章 | 瞭解當側邊和頂端動作選單及RTF編輯器(RTE)未在AEM中載入，且標準撰寫和編輯動作無法在生產、測試和開發環境中使用時，問題的解決方案。 |
| 2026 年 11 月 | [PDF索引標籤順序不符合Adobe Experience Manager中的XDP周遊設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45000) | 新文章 | 瞭解當從AEM中的XDP範本產生的PDF中的索引標籤順序與XDP中定義的周遊順序不符，以及平面化、標籤的PDF中的鍵盤導覽不遵循XDP欄位順序時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Content Hub：正在解決ABAC規則設定錯誤，因為群組和群組識別碼不相符](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49906) | 新文章 | 瞭解當AEM Content Hub中的ABAC規則設定對某些使用者群組而言成功但對其他使用者群組而言失敗，並出現指出執行個體之群組和群組ID不符的錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | 安裝包含廣泛篩選器的套件後，[AEM執行個體無回應](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44927) | 新文章 | 瞭解當您透過AEM封裝管理員安裝包含廣泛FileVault篩選器（例如`/apps`或`/content/dam`）的存放庫結構封裝，且封裝管理員保持在&#x200B;*安裝封裝……*&#x200B;狀態後，CRX製作和發佈執行個體無回應時，該問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中改善Dynamic Media預覽效能](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44959) | 新文章 | 瞭解當在AEM中產生新的不重複Dynamic Media預覽影像需要數秒鐘（尤其是高解析度預覽或大型上傳的圖稿檔案），而重複要求相同的預覽URL會更快時，此問題的解決方案。 |
| 2026 年 11 月 | 存取Adobe Experience Manager JEE中的`/system/console/bundles`時發生[HTTP 404錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44970) | 新文章 | 瞭解在AEM JEE中存取`/system/console/bundles`時傳回&#x200B;*HTTP 404 Not Found*&#x200B;問題的解決方案，即使應用程式和部署的元件（例如Forms、PDFG和Output）繼續正常執行。 |
| 2026 年 11 月 | [租賃合約PDF在AEM B2B Commerce中遺漏產品說明和序號](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44973) | 新文章 | 瞭解當PDF在AEM B2B Commerce網站中的訂單工作流程後產生的租賃協定缺少產品說明和序號，並且在檔案產生期間沒有出現錯誤時，該問題的解決方案。 |
| 2026 年 11 月 | [疑難排解AEM Managed Services發佈者執行個體無回應](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44982) | 新文章 | 瞭解當AEM Managed Services Publisher執行個體關閉且無法連線、無法存取主要主控台和網站、嘗試存取`/system/console/bundles`失敗，以及記錄檔包含重複的OSGi服務錯誤（例如&#x200B;*服務工廠傳回null*）時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中管理暫存儲存庫封裝封存檔](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45644) | 新文章 | 瞭解當AEM執行個體上發生週期性磁碟儲存警告警示，且暫存目錄接近或超過大量大型`vaultpack*.zip`檔案的嚴重磁碟使用量臨界值時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中解決504錯誤和高的CPU使用量](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44913) | 新文章 | 瞭解當AEM製作環境中發生&#x200B;*504閘道逾時*&#x200B;錯誤，且發佈伺服器上發生高CPU使用率時，此問題的解決方案。 |
| 2026 年 11 月 | [Dispatcher在AEM](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44951)中不一致地封鎖`.children.json`個端點 | 新文章 | 瞭解當您實作安全性強化規則之後，有些AEM Dispatcher執行個體封鎖具有&#x200B;*HTTP 404*&#x200B;的`.children.json`端點，但其他Dispatcher執行個體允許相同的要求並傳回HTTP 200與內容時，此問題的解決方案。 |
| 2026 年 11 月 | [疑難排解Adobe Experience Manager中合作夥伴群組資產存取的ABAC對應規則問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44957) | 新文章 | 瞭解當合作夥伴群組無法檢視或存取透過AEM中的ABAC對應規則指派給他們的已發佈資產時，該問題的解決方案。 |
| 2026 年 11 月 | [瞭解Adobe授權網站中的連絡人角色與存取許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44731) | 新文章 | 瞭解當使用者無法在Adobe授權網站中檢視或管理其組織授權帳戶的連絡人，或對其角色和許可權有疑問時，問題的解決方案。 |
| 2026 年 11 月 | [AEM：儘管擁有映象許可權，仍看不到編寫選項](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44783) | 新文章 | 瞭解當編寫選項（例如[!UICONTROL 設定]、[!UICONTROL 編輯]、[!UICONTROL 複製]和[!UICONTROL 貼上]）無法用於AEM帳戶時，即使其許可權和群組成員資格似乎與有效作者帳戶的許可權和成員資格相符，問題的解決方案。 |
| 2026 年 11 月 | [疑難排解Adobe Experience Manager中的間歇性頁面轉出失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44897) | 新文章 | 瞭解當AEM中的頁面轉出間歇性地失敗或發生暫時性延遲，以及轉出功能在沒有手動干預的情況下恢復正常時，該問題的解決方案。 |
| 2026 年 11 月 | [疑難排解Adobe Experience Manager資產中的影像處理速度緩慢問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44903) | 新文章 | 瞭解當影像在AEM資產伺服器上處理或載入速度緩慢，或無法正確顯示且沒有特定錯誤訊息時，此問題的解決方案。 |
| 2026 年 11 月 | [由於缺少啟動路徑錯誤，無法將頁面新增到AEM MSM翻譯工作](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45735) | 新文章 | 瞭解將先前翻譯的頁面新增至AEM MSM翻譯工作時發生問題的解決方案，該問題會導致錯誤指出必要的啟動路徑不存在，同時可以新增新頁面。 |
| 2026 年 11 月 | 網路變更後[AEM發佈執行個體前端頁面未載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45737) | 新文章 | 瞭解當AEM Publish執行個體的前門頁面在網路變更後未載入瀏覽器，且未顯示特定錯誤訊息時，該問題的解決方案。 |
| 2026 年 11 月 | [資料夾在Adobe Experience Manager和Brand Portal之間未同步或取消發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42414) | 新文章 | 瞭解當在AEM中建立的資料夾未顯示在Brand Portal中，資料夾或其子資料夾無法從Brand Portal取消發佈，而發佈和取消發佈個別資產卻如預期運作時，問題的解決方案。 |
| 2026 年 11 月 | [AEM作者在DAM套件部署期間無回應](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44710) | 新文章 | 瞭解在含有DAM內容的套件部署期間，由於觸發了大量DAM更新資產工作流程，AEM作者環境暫時無回應時，該問題的解決方案。 |
| 2026 年 11 月 | 內容升級後[元件中遺漏影像](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44763) | 新文章 | 瞭解在內容提升後，當AEM頁面的多個元件中缺少影像或影像顯示為空白時（即使這些元件先前已正確呈現），該問題的解決方案。 |
| 2026 年 11 月 | [*504閘道逾時*&#x200B;錯誤和無回應發行者](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44840) | 新文章 | 瞭解當執行資源密集作業的自訂端點導致AEM Publisher無回應，且請求傳回&#x200B;*504閘道逾時*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM Managed Services中自訂網域的[SSL憑證採購與安裝](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44667) | 新文章 | 瞭解當您需要在AEM Managed Services環境中為自訂網域及其www子網域啟用安全HTTPS存取時，該問題的解決方案。 |
| 2026 年 11 月 | 由於AEM中缺少許可權，[登入後出現空白畫面和HTTP 404錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44694) | 新文章 | 瞭解當帳戶的一致子集在登入後看到空白畫面而不是AEM首頁，並且記錄顯示`/aem/start.html`和`/sites.html/content`的重複HTTP 404回應時，問題的解決方案。 |
| 2026 年 11 月 | 在AEM Managed Services中取消發佈後[資產仍可存取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44724) | 新文章 | 瞭解當AEM Managed Services中的資產在Assets取消發佈和排程器工作流程將其標籤為未發佈並從所有發佈執行個體中刪除後，仍可透過其發佈URL存取時的問題解決方案。 |
| 2026 年 11 月 | [驗證AEM發佈伺服器上已解除安裝的OSGi套件組合狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44734) | 新文章 | 瞭解在部署或維護活動後，您需要驗證哪些OSGi套件組合已解除安裝或仍安裝在AEM Publish伺服器上的問題的解決方案。 |
| 2026 年 11 月 | [疑難排解AEM作者在重新啟動後的登入問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44737) | 新文章 | 瞭解當所有受影響的帳戶無法登入AEM作者環境時，即使在伺服器重新啟動後、自訂作者URL傳回閘道逾時或&#x200B;*HTTP 403*&#x200B;錯誤，或在輸入認證後驗證未完成，此問題的解決方案。 |
| 2026 年 11 月 | [Dynamic Media自訂網域無法在AEM Cloud Manager上線](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44744) | 新文章 | 瞭解為AEM Cloud Manager中的Dynamic Media自訂網域選取[!UICONTROL 上線]時未啟用網域的問題解決方案，即使其DNS設定似乎符合工作環境。 |
| 2026 年 11 月 | [公開存取Adobe Experience Manager中的`/api/assets`端點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44748) | 新文章 | 瞭解匿名使用者可存取AEM發佈環境上的`/api/assets`端點，且擁有匿名「讀取」許可權的任何人都可以將DAM資料夾和資產中繼資料擷取為JSON時，此問題的解決方案。 |
| 2026 年 11 月 | [`VersionPurge`工作沒有刪除AEM](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44635)中的預期版本 | 新文章 | 瞭解當AEM中的`VersionPurge`設定了保留期間和最大層代數時，但`AuditlogPurge`如預期般執行時，排程的維護之後未刪除預期版本，此問題的解決方案。 |
| 2026 年 11 月 | [內容樹狀結構未跨越AEM Sites環境載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44662) | 新文章 | 瞭解在所有AEM Sites環境中，內容樹未載入且側面板在編輯器模式下顯示空白時（即使在訪客或無痕瀏覽器視窗中），問題的解決方案。 |
| 2026 年 11 月 | [AEM Edge函式：解決Edge Worker部署期間的HTTP 503錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44678) | 新文章 | 瞭解使用`aio aem edge-functions deploy`命令部署Edge Worker時失敗並出現&#x200B;*無法部署HTTP 503*&#x200B;錯誤（無論要部署的函式為何）的問題的解決方案。 |
| 2026 年 11 月 | 在離線壓縮維護期間無法存取[AEM非生產環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44697) | 新文章 | 瞭解在排程的離線壓縮維護期間無法存取AEM非生產環境，以及登入URL傳回無法使用的回應時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM Content Hub[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44270)中，有限存取的使用者看不到Assets | 新文章 | 瞭解當僅具有Content Hub存取許可權的使用者無法在AEM Content Hub入口網站中看到任何資產，而具有較高存取許可權的使用者則可以在其中看到資產，並且不會顯示錯誤訊息時，該問題的解決方案。 |
| 2026 年 11 月 | [Adobe Experience Manager安全性錯誤修正原則總覽](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44516) | 新文章 | 瞭解當您需要知道Adobe Experience Manager是否有包含已定義修正時間表的正式、已發佈安全性錯誤修正政策，以及Adobe如何為AEM通訊安全性更新和修正指引時，該問題的解決方案。 |
| 2026 年 11 月 | [解決升級後由於AEM查詢超載造成的Oak作者效能問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44613) | 新文章 | 瞭解當升級的AEM Author執行個體出現間歇性緩慢和頻繁停機時（即使最近沒有自訂程式碼變更或大量作業），以及記錄中包含大量的Oak索引周遊警告時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中部署從Stage Author到Production Author的內容套件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44673) | 新文章 | 瞭解當您需要在AEM中將最終內容從中繼製作環境移至生產製作環境，而不是複製至其他環境時，該問題的解決方案。 |
| 2026 年 11 月 | [針對AEM Managed Services Publish執行個體上的高CPU使用量和連線中斷進行疑難排解](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44865) | 新文章 | 瞭解當CPU使用量突然在一個或多個AEM Managed Services Publish執行個體上達到尖峰、連線暫時中斷或回應延遲，以及請求記錄顯示並行處理計數大幅增加而沒有大幅增加外部流量時，此問題的解決方案。 |
| 2026 年 11 月 | 使用CA設定的[協力廠商 [!DNL wcm.io] 設定編輯器的AEM支援範圍](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44870) | 新文章 | 瞭解當您使用開放原始碼[!DNL wcm.io]設定編輯器在AEM中編輯內容感知設定（CA設定）時，以及您對Adobe支援或保固涵蓋範圍與此外部工具相關問題的相關問題有疑問時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM Managed Services：因自訂套件啟用順序而解析空白的Publisher頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45319) | 新文章 | 瞭解當AEM Managed Services Publisher登入且內容頁面在重新啟動後顯示為空白，而製作環境正確轉譯頁面，且所有網路請求都返回「HTTP 200確定」時，問題的解決方案。 |
| 2026 年 11 月 | [AEM作者無法啟動，因為repoinit *ConstraintViolationException*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45337) | 新文章 | 瞭解當您部署新的repoinit指令碼（該指令碼在存放庫節點上設定了屬性而沒有相符的屬性定義，且記錄顯示&#x200B;*ConstraintViolationException*&#x200B;錯誤）後，AEM編寫執行個體無法啟動的問題解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager中只編輯頁面時，[已參考的資產會發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45355) | 新文章 | 瞭解在發佈已編輯的AEM頁面時也會發佈參考的資產（例如影像）的問題，即使資產本身沒有變更。 |
| 2026 年 11 月 | [在Adobe Experience Manager中診斷及最佳化復寫佇列延遲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44585) | 新文章 | 瞭解當內部部署AEM中的復寫佇列長時間維持在[!UICONTROL 作用中]或[!UICONTROL 已封鎖]狀態，且大量發佈後佇列長度未如預期耗盡時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM：正在解決從外部應用程式重新導向登出時的逾時錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45188) | 新文章 | 瞭解當使用者在登出外部應用程式後收到逾時錯誤而不是被重新導向到預期的AEM頁面時問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中大量復寫內容片段期間解決HTTP 504錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45194) | 新文章 | 瞭解當AEM中的webhook驅動的內容片段復寫或更新失敗並出現&#x200B;*HTTP 504*&#x200B;錯誤（例如&#x200B;*ServiceUnreachableIOException：取得回應狀態504*，以及偶爾出現&#x200B;*SocketTimeoutException：讀取逾時*&#x200B;個錯誤）時的問題的解決方案。 |
| 2026 年 11 月 | [AEM Publisher在作業系統修補後傳回500個錯誤和不滿意的元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45211) | 新文章 | 瞭解當AEM Publisher執行個體在作業系統修補後仍線上上，但數個OSGi元件處於&#x200B;*不滿意*&#x200B;狀態，且頁面無法正確轉譯時發生&#x200B;*HTTP 500*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM ContentHub篩選器建立卡在佇列狀態中或消失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45220) | 新文章 | 瞭解當AEM Content Hub中的新篩選器維持佇列狀態，然後消失而未建立，以防止設定存取控制規則或資產篩選時，問題的解決方案。 |
| 2026 年 11 月 | 服務終止後[從Adobe Admin Console移除AEM Managed Services](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44527) | 新文章 | 瞭解當AEM Managed Services產品卡在合約結束後仍顯示在Adobe Admin Console的[!UICONTROL 產品]下時，以及移除所有相關的使用者和群組沒有將其移除時，該問題的解決方案。 |
| 2026 年 11 月 | [疑難排解Adobe Experience Manager作者環境中的登入失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44552) | 新文章 | 瞭解當無法存取AEM作者環境時，以及登入畫面顯示錯誤指出使用者名稱和密碼不符時，問題的解決方案。 |
| 2026 年 11 月 | [SAML驗證失敗，以及由於組態檔名稱錯誤而發生500個錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44569) | 新文章 | 瞭解當使用者透過身分提供者登入後重新導向回`/saml_login`端點並出現&#x200B;*500*&#x200B;錯誤，以及AEM Managed Services Publish執行個體上的SAML驗證失敗時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM內部部署：正在處理暫存檔和磁碟空間問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44587) | 新文章 | 瞭解當大量暫存檔案（例如`filevault*.zip`、`vaultpack*.zip`和`java_pid*.hprof`）累積在內部部署AEM伺服器的Java暫存目錄中，並消耗作業系統根磁碟機上的磁碟空間時，此問題的解決方案。 |
| 2026 年 11 月 | [檔案大小和附件計數的AEM PDF合併限制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45024) | 新文章 | 瞭解當您需要瞭解PDF或JPEG的數量限制，以及最終PDF的總大小時，當AEM合併產生的PDF以及每個最多10 MB的附件時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Dynamic Media：下載MOV檔案，而非透過CDN連結串流](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45038) | 新文章 | 瞭解在存取發佈至AEM Dynamic Media的`.mov`影片的基本資產CDN URL時，當Dynamic Media產生的MP4轉譯URL內嵌串流時，會提示下載檔案而非播放影片問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：未對對應群組以外的使用者強制執行ABAC原則](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49493) | 新文章 | 瞭解當使用者不是ABAC規則設定中所參照之任何群組的成員，仍然可以在AEM as a Cloud Service的Content Hub中檢視影像，且沒有顯示錯誤訊息時，問題的解決方案。 |
| 2026 年 11 月 | [解決AEM Managed Services中Dispatcher中斷連線後的HTTP 502錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44221) | 新文章 | 瞭解當透過AEM Managed Services中的應用程式閘道路由的請求傳回&#x200B;*HTTP 502錯誤的閘道*&#x200B;錯誤，且Dispatcher在自動作業系統修補後未收到傳入請求時，此問題的解決方案。 |
| 2026 年 11 月 | [Dynamic Media智慧型裁切轉譯無法在Adobe Experience Manager中載入或編輯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44227) | 新文章 | 瞭解在AEM中可看到Dynamic Media智慧型裁切轉譯，但未在AMS管理、AEM as a Cloud Service或內部部署環境中載入或開啟以進行編輯時，問題的解決方案。 |
| 2026 年 11 月 | 由於AEM中的Dispatcher快取，[部署後出現過時的內容](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44234) | 新文章 | 瞭解在部署後看不到最近的程式碼或內容變更，且AEM為特定路徑（例如`/etc.clientlibs/`或`/content/your-site/`）提供過時內容時，此問題的解決方案。 |
| 2026 年 11 月 | [[!DNL Azure AD] 群組角色變更未同步至Adobe Experience Manager](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44239) | 新文章 | 瞭解當[!DNL Azure AD]中更新的群組指派未反映在AEM中，並且在Adobe Admin Console中停止和重新啟動同步處理不會更新群組成員資格時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM Author中大量轉出時，CPU使用率高且速度緩慢](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44274) | 新文章 | 瞭解當AEM製作環境中的CPU使用率在大型轉出期間跨多個核心高達90%、系統速度變慢，以及對話串傾印顯示大多數對話串處於等待狀態時，問題的解決方案。 |
| 2026 年 11 月 | [解決AEM Stage Author和Publish執行個體傳回空白回應或變成無法使用的問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44299) | 新文章 | 瞭解當AEM Stage Author或Publish執行個體無法使用、Publish URL傳回空白或無法存取的回應，以及執行個體顯示為作用中但未提供內容時，問題的解決方案。 |
| 2026 年 11 月 | AEM Edge Delivery Services原始記錄檔中的[`cli_ip`欄位母體包含 [!DNL Akamai] CDN](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44328) | 新文章 | 瞭解當AEM Edge Delivery Services來源記錄檔中的`cli_ip`欄位包含中介服務（例如[!DNL Akamai]、[!DNL New Relic]或[!DNL Amazon]）的IP位址（而非一般使用者裝置）時，該問題的解決方案。 |
| 2026 年 11 月 | AEM 6.5 LTS中的[JVM棧積大小調整與預設JVM引數](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44351) | 新文章 | 瞭解當您需要在[!DNL Java] 17或21上決定AEM 6.5 LTS的建議JVM棧積大小以及定義預設JVM引數的位置時，這個問題的解決方案。 |
| 2026 年 11 月 | [無法在Adobe Experience Manager中編輯或儲存內容片段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44437) | 新文章 | 瞭解當AEM中的內容片段無法編輯或儲存、編輯選項遺失或儲存傳回&#x200B;*無法建立片段的新版本*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [Federated ID使用者無法在AEM Content Hub中檢視核准的資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44442) | 新文章 | 瞭解當指派給正確產品設定檔的Federated ID使用者可以存取AEM Assets Content Hub，但無法檢視已核准的資產時，以及&#x200B;*核准要從AEM Assets散佈的資產*&#x200B;訊息出現時的問題的解決方案。 |
| 2026 年 11 月 | [頁面編輯器中未載入AEM側面板，導致無法編寫新元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44444) | 新文章 | 瞭解當AEM頁面編輯器中的側面板未載入、作者無法新增元件或檢視內容樹狀結構，且瀏覽器主控台顯示有關讀取未定義之`querySelector`屬性的[!DNL JavaScript]錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM：由於遺失執行模式，未產生Scene7 Dynamic Media中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44510) | 新文章 | 瞭解當使用AEM LTS中的Scene7 Dynamic Media設定上傳的影像未產生中繼資料，且使用中執行模式中缺少`dynamicmedia_scene7`執行模式時，此問題的解決方案。 |
| 2026 年 11 月 | [解決因環境版本不符而封鎖的AEM Managed Services部署](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44648) | 新文章 | 瞭解當部署至一個AEM Managed Services環境被另一個共用相同管道的環境因版本不符而封鎖，且發行分支不支援舊版時，此問題的解決方案。 |
| 2026 年 11 月 | [Edge Delivery Services：在技術內容中防止圖示捷徑處理](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53128) | 新文章 | 瞭解當Edge Delivery Services以載入`/icons/word.svg`的圖示範圍取代`:word:`格式的文字（例如`:dns:`或`:ldap:`），且當SVG不存在時原始文字消失時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM Guides編輯器2.0中編輯寬資料表](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53285) | 新文章 | 瞭解當AEM Guides編輯器2.0中的寬表格內容遭截斷且難以編輯時（因為編輯器不允許如編輯器1.0般加寬頁面），問題的解決方案。 |
| 2026 年 11 月 | [防止在Adobe Experience Manager中將參照的內容一起發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44873) | 新文章 | 瞭解在AEM中發佈頁面時，問題的解決方案會自動包含參照的內容，例如影像或連結的元件，而您想要防止此包含。 |
| 2026 年 11 月 | [容器欄位標籤在通用編輯器中的深色主題中不可見](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44261) | 新文章 | 瞭解當通用編輯器中可摺疊欄位群組的容器欄位標籤以黑色文字顯示，並啟用[!UICONTROL 深色]佈景主題，而其他欄位型別的標籤切換為淺色時，這個問題的解決方案。 |
| 2026 年 11 月 | [AEM Scene7失效API間歇性地失敗，發生XML剖析錯誤30000](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44347) | 新文章 | 瞭解當AEM `s7-flush-agent`觸發的Scene7失效API呼叫斷斷續續地失敗並出現XML剖析錯誤30000，且排清代理程式佇列遭到封鎖時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Content Hub搜尋未傳回部分值的結果](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44199) | 新文章 | 瞭解當使用部分值（例如部分資產識別碼）搜尋AEM Content Hub時，如果完整值傳回預期資產，系統不會傳回任何結果。 |
| 2026 年 11 月 | [索引標籤選取範圍會加下劃線AEM元件對話方塊中的未對齊專案（含包裝的索引標籤）](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44413) | 新文章 | 瞭解當具有環繞索引標籤的AEM元件對話方塊頂端列上的索引標籤在底部列的其他索引標籤下顯示選取範圍底線時，問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44130)中的CDN設定部署失敗 | 新文章 | 瞭解當CDN設定變更無法透過Cloud Manager中的Edge Delivery管道部署，且Cloud Manager未顯示特定錯誤訊息時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM Guides Web Editor工具列自訂支援狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44134) | 新文章 | 瞭解當您透過`ui_config.json`和資料夾設定檔設定將自訂按鈕新增到AEM Guides網頁編輯器工具列時，這個問題的解決方案，並且您需要知道2502 (5.0)版或更新版本是否支援此自訂。 |
| 2026 年 11 月 | 在AEM中發佈後[解決`.aem.live` URL上的404錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44219) | 新文章 | 瞭解在AEM Edge Delivery Services中發佈的頁面在`.aem.live` URL上傳回&#x200B;*404 「找不到」*&#x200B;錯誤時，即使發佈似乎已成功完成，問題的解決方案。 |
| 2026 年 11 月 | [無法在AEM Brand Portal中自訂存取過期訊息](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-47701) | 新文章 | 瞭解當您需要在AEM Brand Portal的`TestTenantAccess.html`頁面上修改存取過期訊息，並將超連結新增至表單或類似資源時，此問題的解決方案。 |
| 2026 年 11 月 | [安裝後AEM Observability Insights中未顯示任何資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48305) | 新文章 | 瞭解當您在AEM生產伺服器上安裝可觀察性深入分析後，可觀察性深入分析UI未顯示作者、發佈或Dispatcher環境的資訊，此問題的解決方案。 |
| 2026 年 11 月 | [網站頁面圖示遺失，因為AEM](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43693)中的FSClassLoader *FileNotFoundException* | 新文章 | 瞭解當網站頁面圖示未顯示在內部部署AEM編寫執行個體中，且錯誤記錄報告已編譯JSP類別的&#x200B;*FileNotFoundException*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中處理大型SAML宣告和群組成員資格同步](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43695) | 新文章 | 瞭解當SAML判斷提示包含大量群組成員資格和角色，並且在驗證後AEM中缺少其中一些角色，沒有明確錯誤訊息或截斷警告時，該問題的解決方案。 |
| 2026 年 11 月 | [由於AEM中的CDN快取，生產網站上的更新延遲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43898) | 新文章 | 瞭解發佈頁面變更和更新的重新導向未立即出現在AEM生產網站上，且使用者繼續收到舊版時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager內部部署的大型資產移轉期間，限制內容轉移工具同時執行](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44009) | 新文章 | 瞭解當執行「內容轉移工具」並同時執行其他程式時，會使內部部署AEM伺服器過載並影響排程器和工作流程，而且您想要限制工具使用的執行緒時，該問題的解決方案。 |
| 2026 年 11 月 | [內容片段更新未反映在AEM中的CDN端點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44110) | 新文章 | 瞭解當您在AEM中發佈或更新內容片段後，CDN提供的內容API端點傳回過期內容，而最新內容可直接透過Dispatcher或來源取得時，此問題的解決方案。 |
| 2026 年 11 月 | 複製多個大型節點時，[AEM內容集複製工具失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44162) | 新文章 | 瞭解當AEM內容集複製工具在一次操作中複製多個大型節點失敗，並且即使匯出成功完成，匯入目的地仍會停止時，該問題的解決方案。 |
| 2026 年 11 月 | [解決Adobe Experience Manager中繼環境中過時的內容顯示問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44175) | 新文章 | 瞭解當AEM中繼環境在最近的更新後顯示過時的內容，並且最近的內容變更不可見時，問題的解決方案。 |
| 2026 年 11 月 | [啟用Dynamic Media Scene7後，AEM 6.5.25中的視訊預覽為空白](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44177) | 新文章 | 瞭解當AEM 6.5.25中視訊資產的[!UICONTROL 資產詳細資料]頁面上的[!UICONTROL 內容]窗格為空白，且啟用Dynamic Media Scene7執行模式且資產未同步至Scene7時，即使資產及其轉譯有效，此問題的解決方案。 |
| 2026 年 11 月 | [AEM作者執行個體無法使用，因為&#x200B;*OutOfMemoryError*&#x200B;和自動重新啟動](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44057) | 新文章 | 瞭解當AEM作者執行個體變得無法存取、使用者看到錯誤頁面（例如`error.html`）且透過標準作者URL或SSO的登入嘗試失敗時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms Designer中的中文字元粗體樣式不一致](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44037) | 新文章 | 瞭解當來自AEM Forms Designer的PDF預覽中的中文字元轉譯不一致，只有第一個字母粗體、整個字詞純體或整個字詞粗體時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM 6.5[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44156)中，TarMK Cold Standby同步作業失敗並出現 [!DNL Netty] 個資源洩漏錯誤 | 新文章 | 瞭解當AEM 6.5 SP13及舊版中的TarMK冷待命同步處理失敗，主要作者`error.log`包含[!DNL Netty] `ResourceLeakDetector`錯誤，且失敗與大型blob傳輸和逾時同時發生時，此問題的解決方案。 |
| 2026 年 11 月 | [適用於AEM 6.5的安全編碼與開發准則](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43900) | 新文章 | 瞭解當開發團隊需要AEM 6.5應用程式開發的安全編碼標準、最佳實務和檢查清單時，該問題的解決方案。 |
| 2026 年 11 月 | [額外的使用者選項會出現在AEM工作流程的[!UICONTROL 下一步]下拉式清單中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44453) | 新文章 | 瞭解當AEM 6.5工作流程的[!UICONTROL 完成工作專案]對話方塊中的[!UICONTROL 下一個步驟]下拉式清單顯示設定之參與者群組的直接成員個別帳戶時，問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager 6.5[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44904)中，Dynamic Media資產卡在&#x200B;*處理*&#x200B;狀態 | 新文章 | 瞭解當上傳至AEM 6.5 LTS並啟用Dynamic Media的資產保持在[!UICONTROL 處理]狀態，且未產生預覽、縮圖和轉譯時，問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5移轉至AEM as a Cloud Service： [!DNL JUnit] 測試和內容磁碟區需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44681) | 新文章 | 瞭解當您計畫從AEM 6.5移轉至AEM as a Cloud Service時的問題解決方案，並需要瞭解Cloud Manager程式碼品質檢查強制執行的單元測試期望，以及如何評估您的生產內容量。 |
| 2026 年 11 月 | [在Adobe Experience Manager Content Hub中看不到相關的資產關係](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45164) | 新文章 | 瞭解在AEM Assets中可見相關或隨附的資產關係，但在核准後未顯示在Content Hub中，並且Content Hub未提供用於檢視或搜尋它們的UI選項時，問題的解決方案。 |
| 2026 年 11 月 | [Assets卡在Adobe Experience Manager處理回圈中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45944) | 新文章 | 瞭解當新上傳或重新處理的AEM資產維持處理狀態，且在整合系統（例如[!DNL Drupal]或Content Hub）中無法使用時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets中的Dynamic Media發佈失敗或擱置](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44471) | 新文章 | 瞭解當您無法從AEM Assets發佈資產到Dynamic Media，發佈對話方塊會無限期載入，而且清除瀏覽器快取後，發佈僅能運作一次，此問題的解決方案。 |
| 2026 年 11 月 | [資料夾刪除失敗，無法在AEM Assets中存取資料夾](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44772) | 新文章 | 瞭解當您在AEM Assets中無法刪除大型資料夾，但該資料夾仍保留在存放庫中，但在Assets介面中變得空白或無法存取時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets：使用`indexTag`](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45657)的搜尋結果順序和效能 | 新文章 | 瞭解當AEM Assets搜尋結果不是依最新的專案先以`orderby`和`orderby.sort`引數排序時，以及使用`indexTag`時搜尋速度較慢時問題的解決方案。 |
| 2026 年 11 月 | [報告先前從AEM Assets中其他資料夾發佈的NFNI資料夾中的資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45672) | 新文章 | 瞭解當您需要識別AEM Assets中NFNI資料夾內先前從其他資料夾發佈的資產，而標準報表在資產移動後不會追蹤先前的資料夾路徑時，此問題的解決方案。 |
| 2026 年 11 月 | 具有MongoMK和NFS的AEM Assets Author叢集的[棧積大小配置建議](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45674) | 新文章 | 瞭解當您需要為使用MongoMK （[!DNL MongoDB]復本集）和在高記憶體節點上的外部NFS檔案資料存放區的內部部署AEM Assets製作叢集決定最佳的JVM棧積大小時，這個問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets：自訂工作流程啟動器造成HTML檔案上傳速度緩慢](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44799) | 新文章 | 瞭解當您將約500 KB的HTML檔案上傳至AEM Assets時，如何解決此問題，需要數小時才能完成，且不會出現錯誤訊息。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中根據多個授權到期日自動化資產到期](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44718) | 新文章 | 瞭解當您需要根據幾個授權到期日（例如，模型、音樂和股票授權）中的最早來強制執行AEM Assets中的資產到期時，而標準`pur:expirationDate`欄位控制到期時，此問題的解決方案。 |
| 2026 年 11 月 | [疑難排解自訂AEM稽核記錄工具中缺少篩選器和匯出內容不完整](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44619) | 新文章 | 瞭解當自訂AEM稽核記錄工具中缺少特定於國家/地區的篩選器選項，以及匯出的記錄未包含所選日期範圍內的所有記錄時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Asset Selector： `aem-tier=delivery`無法使用資料夾瀏覽](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45341) | 新文章 | 瞭解當使用`aem-tier=delivery`設定的AEM Asset Selector未顯示檔案夾結構，且作者只能透過搜尋或標籤來尋找資產時，此問題的解決方案。 |
| 2026 年 11 月 | [Dynamic Media視訊無法轉譯，因為缺少大型檔案傳遞支援](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44287) | 新文章 | 瞭解當AEM Assets中的主要Dynamic Media視訊轉譯無法在其在Stage和Production中的傳送URL處轉譯為錯誤，而相同視訊轉譯成功使用較低解析度轉譯時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets檢視：[!UICONTROL 可看見發佈]按鈕，但由於缺少許可權而未發佈資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44883) | 新文章 | 瞭解當使用者在AEM Assets檢視中看到[!UICONTROL 發佈]按鈕而沒有發佈後端許可權，並且資產在使用時未發佈時的問題的解決方案。 |
| 2026 年 11 月 | [套件組合資產搜尋傳回&#x200B;*在AEM Asset Studio中找不到資產*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44138) | 新文章 | 瞭解在Asset Studio中搜尋隨附資產時（例如UPC），將AEM as a Cloud Service中的自訂Oak索引移轉至簡化的索引管理後，傳回&#x200B;*找不到資產*&#x200B;問題的解決方案。 |
| 2026 年 11 月 | 當修訂建立被拒絕時，[AEM啟動促銷活動不會更新生產頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44055) | 新文章 | 瞭解當提升AEM啟動時未更新特定使用者或群組的對應生產頁面，且製作記錄檔包含&#x200B;*AccessDeniedException*&#x200B;和&#x200B;*LaunchException*&#x200B;錯誤時的問題解決方案。 |
| 2026 年 11 月 | [RFID中繼資料虛名URL無法在AEM Assets中解析](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44017) | 新文章 | 瞭解當使用AEM Assets中的RFID中繼資料欄位的虛名URL無法解決，而使用資產ID模式的URL繼續運作時，問題的解決方案。 |
| 2026 年 11 月 | [Adobe Experience Manager Dynamic Media Open API中未偵測或傳送標題子資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43704) | 新文章 | 瞭解當已核准視訊資產的註解檔案在AEM Assets中經過處理和核准，但未出現在具有OpenAPI播放器的Dynamic Media中時，此問題的解決方案。 |
| 2026 年 11 月 | [改善AEM Dynamic Media VideoViewer中熒幕擷取和文字的模糊視訊播放](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43714) | 新文章 | 瞭解當含有熒幕擷取的高品質視訊和文字播放在多個裝置上的AEM Dynamic Media Video Viewer中模糊時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets和Content Hub預覽失敗，因為Dynamic Media傳遞URL受到IP限制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44011) | 新文章 | 瞭解當AEM Assets檢視未顯示縮圖和轉譯，以及Content Hub資產預覽未透過Dynamic Media傳送URL的IP限制正確載入時，問題的解決方案。 |
| 2026 年 11 月 | 由於遺失套件相依性，[AEM Cloud Manager部署因&#x200B;*DEPLOY_FAILED_BAD_PACKAGES*&#x200B;而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44907) | 新文章 | 瞭解在AEM Cloud Manager管道執行期間部署至中繼或生產環境失敗並出現&#x200B;*DEPLOY_FAILED_BAD_PACKAGES*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Cloud Manager IP允許清單快顯視窗會出現在畫面外](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45093) | 新文章 | 瞭解當AEM Cloud Manager中的IP允許清單快顯視窗部分出現在瀏覽器檢視區之外，且IP位址無法新增到允許清單或從允許清單移除時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Cloud Manager建置影像步驟因過期而失敗 [!DNL Docker] 基本影像](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45003) | 新文章 | 瞭解當AEM Cloud Manager管道在為`ui.tests` ([!DNL Cypress])模組建置[!DNL Docker]影像時於[!UICONTROL 建置影像]步驟期間失敗，且安裝在`apt`更新並安裝命令失敗時，此問題的解決方案。 |
| 2026 年 11 月 | 推送至Cloud Manager Git時出現[間歇性HTTP 429錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45015) | 新文章 | 瞭解自動化管道在推送大型認可至Cloud Manager Git時斷斷續續地失敗，且出現錯誤並顯示&#x200B;*請求的URL傳回錯誤： 429*&#x200B;時問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager中未部署預先建立的AEM套件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43622) | 新文章 | 瞭解在Cloud Manager部署後只安裝`ui.content`套件且未安裝相依套件（例如`ui.apps`）時（即使建置管道成功完成），問題的解決方案。 |
| 2026 年 11 月 | [在生產部署後無法啟動AEM Cloud Manager UAT管道](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44876) | 新文章 | 瞭解當AEM Cloud Manager UAT管道在生產部署後不久無法啟動，並顯示&#x200B;*錯誤*&#x200B;狀態且所有步驟處於[!UICONTROL 未啟動]狀態時的問題的解決方案。 |
| 2026 年 11 月 | [AEM Cloud Manager IP允許清單[!UICONTROL 編輯]區段未顯示所有IP位址](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45203) | 新文章 | 瞭解當AEM Cloud Manager中的已命名IP允許清單的[!UICONTROL 編輯]區段只顯示前一個或兩個IP位址，並且您無法捲動存取完整清單時，問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager Cloud Manager中核准生產部署期間的[體驗稽核步驟行為](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44512) | 新文章 | 瞭解在AEM Cloud Manager的生產部署期間，體驗稽核步驟保持執行數小時，且[!UICONTROL 生產核准]選項變為可用的問題解決方案。 |
| 2026 年 11 月 | [解決Adobe Cloud Manager管道卡在待核准上的問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44859) | 新文章 | 瞭解當Adobe Cloud Manager管道執行保持擱置狀態時問題的解決方案，因為這些執行需要在某些階段手動核准，例如[!UICONTROL 部署到階段]，或在生產部署之前。 |
| 2026 年 11 月 | [解決AEM Cloud Manager管道中的 [!DNL Java] 版本建置失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44825) | 新文章 | 瞭解AEM Cloud Manager管道建置步驟因無法辨識的[!DNL Java]版本而失敗，且記錄顯示`.cloudmanager/java-version`檔案未包含可辨識的值，因此管道預設為[!DNL Java] 8時問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Cloud Manager中看不到環境[!UICONTROL 方案總覽]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44827) | 新文章 | 瞭解當您在AEM Cloud Manager中選擇計畫後，環境區段為空白，並且您無法觸發管道構建或存取環境特定功能時問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Cloud Manager中設定非生產管道完成的電子郵件通知](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44416) | 新文章 | 瞭解當您需要電子郵件通知才能成功完成非生產管道時（例如AEM Cloud Manager中的QA或Stage），該問題解決方案；該通知僅提供生產管道事件的內建電子郵件通知。 |
| 2026 年 11 月 | [最適化Forms顯示AEM Forms中自訂地區設定的未定義訊息](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45087) | 新文章 | 瞭解當AEM Forms最適化Forms顯示`undefined`而不是自訂地區設定的預期執行階段訊息（例如顯示或隱藏欄位，而英文地區設定顯示預期訊息時）的問題解決方案。 |
| 2026 年 11 月 | [正在解決&#x200B;*在AEM 6.5 SP25更新期間無法設定核心*&#x200B;錯誤，因為磁碟空間不足](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43764) | 新文章 | 瞭解當[!DNL Windows]上的AEM 6.5 SP25更新失敗，並出現&#x200B;*無法設定核心*&#x200B;錯誤，且更新記錄檔回報磁碟空間不足的`ALC-LCM-010-100`錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms：解決因設定名稱不相符所導致Adobe Sign提交失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45006) | 新文章 | 瞭解當AEM Forms與Adobe Sign整合的提交作業在目標環境中失敗時，以及當錯誤指出找不到表單所參考的Adobe Sign設定時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms：正在解決 [!DNL Power Automate] 整合](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44929)的502錯誤 | 新文章 | 瞭解在生產環境中提交已發佈的AEM表單時問題的解決方案，該表單傳回&#x200B;*502*&#x200B;錯誤，而相同的表單在預覽或製作環境中成功提交，且錯誤記錄檔引用[!DNL Power Automate]整合的過期重新整理Token。 |
| 2026 年 11 月 | [在Adobe Forms Designer中止後編輯XFA表單](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44944) | 新文章 | 瞭解當下拉式選單或PDF檔案中的其他欄位具有以Adobe Forms Designer建立的XFA表單時，因為Adobe Acrobat不允許編輯XFA表單結構，而無法編輯時問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms：解決由於套件組合卡在[!UICONTROL 已安裝]狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45719)而導致LCA封存建立失敗的問題 | 新文章 | 瞭解從Workbench建立LCA封存失敗（於內部部署AEM Forms JEE中）、多個套件組合處於[!UICONTROL 已安裝]狀態，且傳回&#x200B;*HTTP 500* Forms服務錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM Forms中產生含附件的記錄檔案期間，[表單提交失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44465) | 新文章 | 瞭解當提交包含檔案附件的AEM Forms調適型表單時斷斷續續地失敗，且記錄顯示&#x200B;*AMASNS00002 — 當提交包含大型、損毀、格式錯誤或不支援的附件時，無法執行DDX*&#x200B;錯誤。 |
| 2026 年 11 月 | [解決&#x200B;*篩選器狀態：在JDK11升級後，AEM Forms JEE SP18中遭拒*&#x200B;個錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44785) | 新文章 | 瞭解當JDK11升級後，在伺服器啟動期間或AEM Forms JEE SP18中執行Configuration Manager時發生&#x200B;*篩選狀態： REJECTED*&#x200B;錯誤，且無法繼續步驟（例如[!UICONTROL 準備DSC部署]）時，此問題的解決方案。 |
| 2026 年 11 月 | [安全性掃描器會標籤AEM Forms中的a [!DNL jQuery Mobile] XSS漏洞](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44324) | 新文章 | 瞭解當安全性掃描器在AEM Forms中的`/etc.clientlibs/fd/af/runtime/clientlibs/guideRuntime.min.js`中偵測[!DNL jQuery Mobile] 1.4.1並回報XSS弱點時，此問題的解決方案。 |
| 2026 年 11 月 | 遠端工作階段中斷後，[AEM Forms安裝卡在資料來源組態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45198) | 新文章 | 瞭解當網路或遠端工作階段失敗中斷[!DNL JBoss EAP]上的AEM Forms JEE安裝，而重新執行Configuration Manager卡在資料來源設定時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms JEE 6.5.25和6.5.26終止支援及延伸支援選項](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45223) | 新文章 | 瞭解當您需要有關AEM Forms JEE 6.5.25和6.5.26的終止支援和延伸支援選項的資訊以進行升級規劃時，問題的解決方案。 |
| 2026 年 11 月 | 使用片段的最適化Forms中未強制執行[[!DNL reCAPTCHA] 驗證](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44322) | 新文章 | 瞭解當後端接受具有無效、遺失或竄改[!DNL reCAPTCHA]權杖的AEM Forms最適化表單提交，且表單使用[!DNL reCAPTCHA]搭配最適化表單片段時，此問題的解決方案。 |
| 2026 年 11 月 | [解決AEM Forms JEE中因暫存目錄磁碟空間耗盡而導致定位器當機的問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44500) | 新文章 | 瞭解在叢集化AEM Forms JEE安裝中的高容量批次處理期間，當暫存檔案儲存目錄填滿並耗盡磁碟空間時，以及定位器當機的問題的解決方案。 |
| 2026 年 11 月 | 當資料夾名稱包含空格時，[AEM Forms [!DNL SharePoint] 提交失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44306) | 新文章 | 瞭解當AEM Forms提交至[!DNL SharePoint]檔案庫失敗，且路徑&#x200B;*中有* 502內部伺服器錯誤&#x200B;*和*&#x200B;不合法字元（因為資料夾路徑包含空格或特殊字元）時，該問題的解決方案。 |
| 2026 年 11 月 | 升級至 [!DNL Java] 21[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44046)後，AEM Forms通訊管理中有信函轉譯和Agent UI問題 | 新文章 | 瞭解建立通訊介面中的信函預覽為空白，且代理程式UI在升級至[!DNL Java] 21後無法在AEM 6.5 LTS上的AEM Forms通訊管理中載入時問題的解決方案。 |
| 2026 年 11 月 | [疑難排解Adobe Designer 6.5中的安裝錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44051) | 新文章 | 瞭解在[!DNL Windows]上的獨立AEM Forms Designer 6.5安裝未完成、安裝程式顯示錯誤或回覆，或Designer安裝後無法啟動時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms Designer 6.5安裝失敗，因為遺失 [!DNL Visual C++] 可轉散發套件或解除安裝不完整](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44053) | 新文章 | 瞭解當[!DNL Windows]上的AEM Forms Designer 6.5安裝失敗、出現與`FileSystemBrowser.dll`相關的錯誤，且難以找到正確的安裝程式套件時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Sites：由於安全性允許清單變更，無法新增元件或開啟側面板](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45159) | 新文章 | 瞭解當作者無法將元件新增到AEM Sites頁面、頁面編輯器側面板未開啟以及在頁面初始化期間發生[!DNL JavaScript]錯誤時，問題的解決方案。 |
| 2026 年 11 月 | 在AEM Sites中切換語言後，[[!UICONTROL 發佈頁面]函式消失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44849) | 新文章 | 瞭解當您使用AEM Sites中的語言導覽元件切換至其他語言後，[!UICONTROL 發佈頁面]功能不再出現在左側邊欄時問題的解決方案。 |
| 2026 年 11 月 | [AEM Sites： [!UICONTROL 切換側面板]未顯示且無法新增元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45043) | 新文章 | 瞭解當AEM Sites頁面編輯器中的[!UICONTROL 切換側面板]未顯示任何內容，且無法將元件新增至頁面時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Sites：自訂內容區塊元件出現空白和影像樣式問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44856) | 新文章 | 瞭解當已發佈AEM Sites頁面中的影像下方出現非預期的空白字元、影像邊框半徑樣式遺失，以及影像或內容區塊放置得太靠近相鄰內容時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Sites中的啟用工作流程卡住且收件匣通知遺失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44039) | 新文章 | 瞭解當AEM Sites啟用工作流程（例如啟用請求、刪除請求或資產中繼資料更新）在步驟1停滯且使用者未收到收件匣通知以繼續這些工作流程時，該問題的解決方案。 |
| 2026 年 11 月 | [解決AEM 6.5中的資產尋找器內容片段篩選器效能問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44899) | 新文章 | 瞭解在AEM 6.5 LTS SP2的Asset Finder中篩選內容片段速度緩慢或傳回HTTP 500錯誤，指出查詢讀取或周遊超過100,000個節點時，問題的解決方案。 |
| 2026 年 11 月 | [InDesign資產縮圖在AEM LTS SP2](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44729)中處理卡住 | 新文章 | 瞭解當AEM LTS SP2中的InDesign資產未產生縮圖並維持處理狀態，且工作流程在媒體擷取步驟失敗並出現&#x200B;*com.adobe.granite.workflow.WorkflowException： java.lang.NullPointerException*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM核心摺疊式功能表元件重新排序和刪除動作無法用於新專案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44572) | 新文章 | 瞭解當AEM核心摺疊式功能表元件對話方塊中重新排序或刪除新專案的選項無法如預期運作，且瀏覽器主控台中未顯示任何錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [解決AEM 6.5 LTS移轉後的ACE原則排序問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45036) | 新文章 | 瞭解當正確許可權群組中的作者無法存取從舊版移轉過來的AEM 6.5 LTS作者執行個體上的`/content/projects`時（因為`everyone`的拒絕ACE出現在自訂允許專案之後），此問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5智慧標籤設定未發佈，因為遺失`jcr:content`節點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44189) | 新文章 | 瞭解在升級至AEM 6.5 LTS SP2後，智慧標籤設定節點未透過工作流程發佈、版本建立失敗且父節點缺少`jcr:content`子節點時，此問題的解決方案。 |
| 2026 年 11 月 | 在 [!DNL Java] 17和21[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44353)上執行AEM 6.5 LTS的JVM記憶體回收引數 | 新文章 | 瞭解當您升級AEM 6.5 LTS以在[!DNL Java] 17或21上執行時，來自[!DNL Java] 8的`-XX:+UseConcMarkSweepGC`選項已棄用且不受支援時，問題的解決方案。 |
| 2026 年 11 月 | 環境移轉後[AEM發佈資訊清單檔案工作執行時間比預期長](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45660) | 新文章 | 瞭解當AEM 6.5 LTS中的排程發佈資訊清單檔案工作在移轉至新環境後超過其預期完成時間執行，以及記錄檔參考不可用端點或資產傳輸失敗時，此問題的解決方案。 |
| 2026 年 11 月 | 當Configuration Manager未以提升的許可權執行時，[AEM [!DNL JBoss] LTS SP2安裝會因遺失JAR檔案而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45681) | 新文章 | 瞭解當AEM [!DNL JBoss] LTS SP2安裝因遺失JAR檔案而失敗時，因為Configuration Manager執行時沒有系統管理員或root許可權，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms 6.5.0 LTS SP2： 32位元 [!DNL Linux] EAR封裝](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45683)中不存在`adobe-XMLForm.war` | 新文章 | 瞭解針對使用Configuration Manager的AEM Forms 6.5.0 LTS SP2產生的原生EAR檔案分割WAR檔案，因此32位元EAR缺少`adobe-XMLForm.war`，而64位元EAR缺少`adobe-ConvertPdf.war`時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms 6.5： SP2 (SP25)](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45207)中引入WSDL驗證需求 | 新文章 | 瞭解在未通過驗證的情況下存取FormService WSDL或其他SOAP和WSDL端點時，在升級至AEM Forms 6.5 LTS SP2 (SP25)後傳回驗證提示或&#x200B;*HTTP 401未獲授權*&#x200B;錯誤時問題的解決方案。 |
| 2026 年 11 月 | 適用於AEM 6.5 LTS的[RHEL 9.x平台支援](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44064) | 新文章 | 瞭解當您需要確認AEM 6.5 LTS是否支援RHEL 9.x、AEM Forms附加元件需要哪些作業系統相依性，以及是否支援從AEM 6.5.22升級時，問題的解決方案。 |
| 2026 年 11 月 | [AEM LTS SP1於閒置時的高記憶體使用率 [!DNL Linux]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44073) | 新文章 | 瞭解在執行AEM LTS SP1 (Forms OSGi)的[!DNL Linux]伺服器上，記憶體使用率穩定維持在80-84% （即使沒有活動）時，此問題的解決方案。 |
| 2026 年 11 月 | [Apache Sling執行緒集區和主要servlet設定的AEM 6.5 LTS預設值和建議值](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44361) | 新文章 | 瞭解當您需要確認Apache Sling預設對話串集區、每個請求的主要Servlet呼叫以及AEM 6.5 LTS中的事件對話串集區佇列大小的預設值時，問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5 LTS中的預設記錄輪換、保留和記錄層級設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44363) | 新文章 | 瞭解當您需要確認AEM 6.5 LTS中的預設記錄輪換排程、保留的記錄檔計數和全域記錄層級時，問題的解決方案。 |
| 2026 年 11 月 | [舊版RTE自訂無法在新的AEM內容片段編輯器中運作](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44756) | 新文章 | 瞭解舊版自訂RTE外掛程式在目前的AEM內容片段編輯器中無法運作，且您需要新增自訂按鈕至RTE工具列或套用自訂印刷樣式、HTML元素或CSS類別時，此問題的解決方案。 |
| 2026 年 11 月 | 已發佈[參考的內容，儘管已在AEM中復寫拒絕許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44843) | 新文章 | 瞭解當AEM as a Cloud Service中的[!UICONTROL 使用參照發佈]發佈參照的設定、範本或內容節點時（即使您具有復寫拒絕許可權），該問題的解決方案。 |
| 2026 年 11 月 | [在AEM Edge Delivery Services中提供gzip壓縮的靜態資產（儘管有`Accept-Encoding: identity`）](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44977) | 新文章 | 瞭解當AEM Edge Delivery Services傳回靜態資產（例如[!DNL JavaScript]或CSS檔案）並進行gzip壓縮時（即使請求指定`Accept-Encoding: identity`），以及需要未壓縮資產的下游系統失敗時，該問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中同步處理期間，解決工作流程執行階段模型持續性失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45153) | 新文章 | 瞭解在AEM as a Cloud Service的AEM工作流程模型編輯器中同步工作流程模型時，問題的解決方案。此編輯器顯示&#x200B;*工作流程執行階段模型保留失敗*，並且無法同步受影響的工作流程模型。 |
| 2026 年 11 月 | [在編輯模式下看不到AEM Sites頁面編輯器左側面板](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45157) | 新文章 | 瞭解當具有[!UICONTROL 元件]、[!UICONTROL Assets]和[!UICONTROL 內容樹狀結構]的左側面板在多個環境的AEM Sites頁面編輯器的編輯模式中不可見時，甚至在您重新整理頁面後，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service部署期間[解決DAM影像設定檔節點上的&#x200B;*ConstraintViolationException*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45241) | 新文章 | 瞭解當Cloud Manager部署管道在AEM as a Cloud Service中的內容套件安裝期間失敗，且紀錄顯示&#x200B;*javax.jcr.nodetype.ConstraintViolationException：找不到DAM影像設定檔節點的相符節點定義*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [疑難排解AEM as a Cloud Service管道中的轉換階段失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45251) | 新文章 | 瞭解當AEM as a Cloud Service生產管道執行在轉換階段期間失敗，沒有特定錯誤代碼或棧疊追蹤，並且生產版本被阻止時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：遺失發佈環境的管理員產品設定檔](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45255) | 新文章 | 瞭解當AEM管理員產品設定檔存在於「作者」環境中，但於AEM as a Cloud Service中的「發佈」環境中遺失，以致使用者無法對應至許可權以檢視受限制的`/home/users`節點時，此問題的解決方案。 |
| 2026 年 11 月 | [來自協力廠商整合和使用者指派的資料曝光](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44938) | 新文章 | 瞭解問題的解決方案，以便您調查在Adobe Admin Console中新增的協力廠商整合和使用者指派是否授與AEM存取群組對AEM內容的意外存取權。 |
| 2026 年 11 月 | [AEM as a Cloud Service：在資產選擇對話方塊中啟用搜尋](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45026) | 新文章 | 瞭解當AEM as a Cloud Service中的[!UICONTROL Select路徑]對話方塊僅允許在選取DAM資產時依資料夾導覽，而不提供搜尋欄位時，此問題的解決方案。 |
| 2026 年 11 月 | Pod重新啟動期間[移轉指令碼失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45033) | 新文章 | 瞭解當AEM as a Cloud Service中的大量內容移轉指令碼在數小時後因&#x200B;*javax.jcr.RepositoryException：由於工作階段終止*&#x200B;錯誤導致存放庫無法使用，且在移轉期間發生pod重新啟動時，此問題的解決方案。 |
| 2026 年 11 月 | [移轉至簡化的索引管理](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45075) | 新文章 | 瞭解當舊版索引定義在移轉至AEM as a Cloud Service中的簡化索引管理期間保留在程式碼基底中、`diff.index/.content.xml`中缺少必要專案，或在`/oak:index`上設定篩選規則而非`/oak:index/diff.index`時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中發佈資產之前強制使用必要的中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45077) | 新文章 | 瞭解在AEM Assets中繼資料結構中視需要設定中繼資料欄位（例如說明），但AEM仍允許上傳和發佈遺失必要中繼資料的資產時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM作者環境中 [!DNL Chrome] 的瀏覽器分頁名稱顯示不正確](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45138) | 新文章 | 瞭解當[!DNL Chrome]中的瀏覽器分頁名稱未針對生產和開發中的AEM作者環境顯示預期頁面標題時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Sites：內容樹狀結構和編輯面板無法在作者環境中開啟](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45142) | 新文章 | 瞭解在AEM Sites作者環境中為頁面選擇[!UICONTROL 編輯]時問題的解決方案，會開啟空白的「編輯」面板，且內容樹狀結構未按預期開啟。 |
| 2026 年 11 月 | [AEM as a Cloud Service：設定變更後未載入頁面編輯器和編寫面板](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45308) | 新文章 | 瞭解在設定變更後頁面編輯器和左側編寫面板未在AEM as a Cloud Service中載入，且作者無法新增或修改元件時，問題的解決方案。 |
| 2026 年 11 月 | [解決高成本標籤參考請求的AEM as a Cloud Service作者速度變慢問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45316) | 新文章 | 瞭解當AEM as a Cloud Service編寫環境變得非常緩慢，頁面載入時間達到或超過30秒，因為重複要求標籤參考畫面將標籤套用至許多頁面或資產，這個問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Sites中確認版本標籤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45390) | 新文章 | 瞭解如何確認哪個標籤已指派給AEM Sites中的內容版本，或版本資訊在不同部署中的顯示方式不同時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中，製作環境緩慢且Pod狀況不良](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46401) | 新文章 | 瞭解當您可間歇性登入AEM as a Cloud Service製作環境，但頁面通常無法載入、網路要求持續擱置，以及資產後處理仍然不完整時，問題的解決方案。 |
| 2026 年 11 月 | [ABAC規則未限制存取Dynamic Media Open API URL中的機密資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53356) | 新文章 | 瞭解當您在AEM as a Cloud Service中設定ABAC規則後，透過OpenAPI存取Dynamic Media中受限制的資產URL時，若沒有ABAC傳遞權杖或必要的群組成員資格，問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service網域上線期間調查HTTP 403錯誤尖峰](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45028) | 新文章 | 瞭解當網域上線期間AEM as a Cloud Service發佈層上出現&#x200B;*HTTP 403*&#x200B;間歇性尖峰錯誤，而監視工具未提供URL層級詳細資料時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager 6.5](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45099)中最佳化大量已排程發佈啟用的輸送量 | 新文章 | 瞭解當大量已排程的發佈啟動（例如2,000個專案）在內部部署AEM 6.5製作執行個體上需要相當長的時間完成，且複製吞吐量降至每分鐘只有幾個專案時，此問題的解決方案。 |
| 2026 年 11 月 | [疑難排解緩慢或無回應的AEM as a Cloud Service生產作者環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45106) | 新文章 | 瞭解當AEM as a Cloud Service生產製作環境嚴重緩慢或無回應、頁面未載入或傳回內部錯誤，以及製作Pod重複重新啟動或顯示不正常狀態時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：由於請求大小限制，Asset Compute無法產生PNG轉譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45396) | 新文章 | 瞭解當上傳至AEM as a Cloud Service DAM資料夾的PNG資產維持在`PREPROCESSING`狀態、不會產生轉譯，且Asset Compute微服務傳回格式錯誤的HTTP回應時，此問題的解決方案。 |
| 2026 年 11 月 | [Assets卡在AEMaaCS](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46929)的工作流程&#x200B;*狀態中的* | 新文章 | 瞭解當上傳至AEM as a Cloud Service的資產在多個DAM資料夾中仍為&#x200B;*在工作流程*&#x200B;狀態且重新處理它們未完成處理時，問題的解決方案。 |
| 2026 年 11 月 | [受限使用者在AEM Content Hub中收到拒絕存取的錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49119) | 新文章 | 瞭解當您以受限使用者產品設定檔成員身分開啟AEM Content Hub，而管理員可以開啟時，收到&#x200B;*存取遭拒*&#x200B;錯誤時的問題解決方案。 |
| 2026 年 11 月 | 設定ABAC規則後，[Assets在Content Hub中不可見](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53151) | 新文章 | 瞭解當受影響的ABAC群組成員登入AEM Assets as a Cloud Service中的Content Hub，但資產格線為空白或只顯示部分預期資產時，無錯誤訊息的問題解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：慢速版本時間表及版本預覽上的HTTP 500](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43758) | 新文章 | 瞭解當AEM as a Cloud Service Sites主控台中的版本時間表載入非常慢，且預覽歷史版本失敗並出現&#x200B;*無法預覽版本*&#x200B;訊息時，問題的解決方案。 |
| 2026 年 11 月 | AEM Dispatcher中的[預設和建議的`/statfileslevel`和`/gracePeriod`值](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44369) | 新文章 | 瞭解當您需要確認AEM Dispatcher中`/statfileslevel`和`/gracePeriod`引數的預設值和建議最小值時，問題的解決方案，以及它們與快取失效的關係。 |
| 2026 年 11 月 | [AEM as a Cloud Service：在設定瀏覽器中建立新設定時發生錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44987) | 新文章 | 瞭解在AEM as a Cloud Service的組態瀏覽器中建立組態時問題的解決方案，顯示&#x200B;*建立新組態時發生錯誤*，即使有時已成功建立組態。 |
| 2026 年 11 月 | 使用OpenAPI的Dynamic Media中ABAC限制的資產傳遞[404個回應](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51542) | 新文章 | 瞭解當具有OpenAPI的Dynamic Media中受限制資產的傳遞請求傳回&#x200B;*404 Not Found*，並且錯誤本身無法區分授權拒絕與無法使用或錯誤定址的資產，這個問題的解決方案。 |
| 2026 年 11 月 | [外部應用程式無法使用內容顧問組態值](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44789) | 新文章 | 瞭解當您無法從與內容警告器整合的外部應用程式驗證使用者或瀏覽AEM資產時，因為所需的IMS設定值無法使用，此問題的解決方案。 |
| 2026 年 11 月 | AEMaaCS[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44949)中的內容參考Widget缺少資產上傳選項 | 新文章 | 瞭解當AEM as a Cloud Service內容片段編輯器中的內容參考Widget缺少資產上傳選項，且無法透過該選項上傳PDF或影像時，該問題的解決方案。 |
| 2026 年 11 月 | [緩解AEM as a Cloud Service表單上的垃圾郵件提交](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44967) | 新文章 | 瞭解當垃圾郵件持續在公共AEM as a Cloud Service表單端點上提交時，即使設定了CDN速率限制規則，因為每個使用者端IP都保持在臨界值以下，問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service的產品功能測試期間解決HTTP 500錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44980) | 新文章 | 瞭解當Cloud Manager管道在AEM as a Cloud Service中的產品功能測試期間失敗，且自動測試傳回來自Author和Publish的持續&#x200B;*HTTP 500*&#x200B;錯誤時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：解決升級後 [!DNL Groovy] 主控台指令碼執行許可權錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45639) | 新文章 | 瞭解在AEM as a Cloud Service中的[!DNL Groovy]主控台升級後執行任何[!DNL Groovy]指令碼時問題的解決方案，系統傳回錯誤訊息，指出您無權在[!DNL Groovy]主控台中執行指令碼。 |
| 2026 年 11 月 | [AEM as a Cloud Service：內容片段自動儲存和必要欄位](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45640) | 新文章 | 瞭解當AEM as a Cloud Service中的內容片段自動儲存時，即使必填欄位（例如`name`）未填入，以及下游系統使用不完整的片段時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中緩解自動化流量激增](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45642) | 新文章 | 瞭解當自動流量激增導致AEM as a Cloud Service生產環境暫時無回應、存取驗證或驗證請求備份且使用者無法存取產品頁面時，問題的解決方案。 |
| 2026 年 11 月 | [如何取得 [!DNL New Relic] 與Adobe Experience Manager as a Cloud Service整合的支援](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45651) | 新文章 | 瞭解當您在AEM as a Cloud Service中存取或設定[!DNL New Relic]監視或關於整合的問題時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中處理和儲存AEM核心元件表單提交之PII的最佳作法](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44854) | 新文章 | 瞭解移轉至AEM as a Cloud Service時問題的解決方案，以及需要取代在JCR存放庫中儲存AEM核心元件表單提交之PII的舊版工作流程。 |
| 2026 年 11 月 | [疑難排解AEM as a Cloud Service中的延遲資產影像處理](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44922) | 新文章 | 瞭解當在AEM as a Cloud Service中上傳的影像間歇性地保持[!UICONTROL 處理]狀態達10-15分鐘，而不是通常的30-60秒時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44924)中設定網域的 [!DNL Akamai] CDN | 新文章 | 瞭解當您需要為AEM as a Cloud Service中的特定網域設定自訂CDN （例如[!DNL Akamai]），而其他網域繼續使用Adobe管理的CDN時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Cloud Manager部署在`PREPARE_CONTENT`期間失敗，因為遺失服務使用者](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44947) | 新文章 | 瞭解Cloud Manager管道在[!UICONTROL 部署至開發環境]期間失敗，且`PREPARE_CONTENT`任務超過允許的執行時間且&#x200B;*ERROR_TASK_TIMEOUT*&#x200B;時（因為儲存庫初始化參考缺少服務使用者）問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： `selectionTier`設定不會限制資產選擇器端點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45008) | 新文章 | 瞭解當傳送存放庫端點仍然出現在設定了`selectionTier=["author"]`的AEM as a Cloud Service內容片段編輯器資產選擇器中，並從中選擇資產以保留UUID型參考時，問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager中編寫時[未預期的登入重新導向](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45019) | 新文章 | 瞭解當在AEM中編寫頁面時特定使用者帳戶意外地被重新導向到登入頁面，並在驗證後返回編輯頁面時問題的解決方案。 |
| 2026 年 11 月 | 超過360天的日期[AEM下載報告顯示[!UICONTROL 沒有資料]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45070) | 新文章 | 瞭解當下載過去超過360天的報告時，即使已發生下載，AEM as a Cloud Service中仍顯示[!UICONTROL 無資料]，而類似期間的其他報告傳回資料，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中啟用並疑難排解視訊註解產生和翻譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45691) | 新文章 | 瞭解當您啟用視訊字幕產生和翻譯後，AEM as a Cloud Service中視訊資產的資產屬性中缺少[!UICONTROL 字幕]和[!UICONTROL 音軌]索引標籤時問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager作者中診斷間歇性延遲和UI凍結](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45701) | 新文章 | 瞭解當AEM as a Cloud Service作者環境中的多個作者在不同頁面和工作區出現間歇性延遲、UI凍結和頁面載入失敗時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service MSM：結合標準轉出動作和`targetActivate`](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45704) | 新文章 | 瞭解當您希望AEM as a Cloud Service中的MSM轉出執行標準同步操作並在修改來源內容時自動發佈即時副本時，問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager as a Cloud Service中發佈後，[預覽或內部應用程式連結無法在原生應用程式中開啟頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45714) | 新文章 | 瞭解當從AEM as a Cloud Service中的測試或沙箱內容發佈的頁面的預覽或內部應用程式URL在原生應用程式中無法正確開啟頁面，而其在網頁瀏覽器中運作時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中整合BYOM與動態內容片段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45727) | 新文章 | 瞭解透過API傳送的動態內容片段在前端應用程式中未如預期顯示，且整合傳回的HTML需要重大程式碼變更時，該問題的解決方案。 |
| 2026 年 11 月 | [正在還原Adobe Experience Manager Assets中遺失的地區設定資料夾和`jcr:content`屬性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44700) | 新文章 | 瞭解當某些AEM Assets缺少必要的地區設定資料夾，其`jcr:content`節點缺少地區設定特定屬性，以及本地化工作流程未處理地區設定時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中設定內容顧問與傳遞層級的使用者存取權（不具備Content Hub存取權）](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44703) | 新文章 | 瞭解當您需要使用者透過AEM as a Cloud Service中的內容顧問或傳遞層級使用資產，而不需存取Content Hub入口網站時，問題的解決方案。 |
| 2026 年 11 月 | [未經授權存取AEM as a Cloud Service Dispatcher中的`/graphql/execute.json`端點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44798) | 新文章 | 瞭解當AEM as a Cloud Service Dispatcher中的`/graphql/execute.json`端點及其尾碼變體未經授權即可存取時的問題解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中使用資料夾API](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45581) | 新文章 | 瞭解當您需要使用AEM as a Cloud Service中的資料夾API來與資料夾結構互動並確認其涵蓋的端點時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： *您沒有開發沙箱中該執行個體的存取權*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44280) | 新文章 | 瞭解當所有使用者（包括管理員）被重新導向到具有&#x200B;*您無權存取該執行個體*&#x200B;的AEM儀表板時，當他們存取AEM as a Cloud Service開發沙箱環境時所發生問題的解決方案。 |
| 2026 年 11 月 | [允許Adobe Edge Delivery Services媒體擷取器在被 [!DNL Imperva] 機器人保護封鎖時存取DAM資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44705) | 新文章 | 瞭解當[!DNL Imperva]機器人保護封鎖從Edge Delivery Services媒體擷取器對`/content/dam/*`下資產的請求，且擷取器收到機器人挑戰、驗證碼頁面或&#x200B;*HTTP 401未獲授權*&#x200B;回應時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM前端管道 [!DNL Node.js] 版本選取和驗證](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53299) | 新文章 | 瞭解在AEM前端管道中指定修補的[!DNL Node.js]版本（例如22.23.4）時導致版本26.x、24.x和22.x的[!DNL Node.js]安全性更新後組建失敗的問題解決方案。 |
| 2026 年 11 月 | [音訊播放圖示不會變更AEM 6.5.22 Assets卡片檢視中的狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44720) | 新文章 | 瞭解當AEM 6.5.22 Assets主控台卡片檢視中的音訊檔案播放圖示在播放開始後未變更狀態，且使用者無法從UI暫停或停止音訊時，問題的解決方案。 |
| 2026 年 11 月 | [IMS同步的群組出現在AEM Assets中，儘管只有Sites和Forms指派](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44722) | 新文章 | 瞭解當IMS同步的群組出現在AEM Assets環境中且成員計數不同時，即使該群組僅指派給Sites和Forms計畫中的產品設定檔，該問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：前端管道設定未復寫到發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44766) | 新文章 | 瞭解當用於產生靜態資產URL的設定節點存在於Author上，但在AEM as a Cloud Service中的前端管道部署後於發佈上遺失，以致靜態資產URL無法正確解析時問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中進行內容複製期間，解決BND-500未知的名稱空間前置詞錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43666) | 新文章 | 瞭解當AEM as a Cloud Service中的內容複製在匯出期間失敗且來源存放庫中未註冊之名稱空間首碼出現&#x200B;*BND-500：匯出請求中的未知名稱空間首碼*&#x200B;錯誤時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service中的排程器和電子郵件處理停止](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44663) | 新文章 | 瞭解當大部分AEM as a Cloud Service功能無法使用或降級、排程器工作佇列而不處理，以及匯出報告和電子郵件排程器無法執行時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：分割合併的管道後增加部署持續時間](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45593) | 新文章 | 瞭解當您在您將合併的部署管道分割為單獨的非生產和生產管道後，AEM as a Cloud Service中的端對端發佈總持續時間增加時問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：管理Developer Console存取許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45600) | 新文章 | 瞭解當開發人員僅具有Cloud Manager開發人員角色時，無法存取AEM Developer Console中的套件組合、設定、元件和服務，除非他們是AEM使用者或AEM管理員產品設定檔的成員，否則問題的解決方案。 |
| 2026 年 11 月 | 在AEMaaCS中移轉或清理後遺失[Assets](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43998) | 新文章 | 瞭解在移轉或清理操作後，AEM as a Cloud Service DAM中找不到先前上傳的資產，且資產活動記錄顯示上傳、編輯和移除事件時，該問題的解決方案。 |
| 2026 年 11 月 | [卡住的MSM語言副本工作流程導致AEM as a Cloud Service中的頁面載入間歇性變慢](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44604) | 新文章 | 瞭解在AEM as a Cloud Service Sites編輯器中頁面載入間歇性緩慢、對話方塊顯示無限旋轉，以及儲存作業偶爾會失敗並造成部分作者發生&#x200B;*HTTP 409衝突*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [作者無法在Sites編寫面板中新增或檢視元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44650) | 新文章 | 瞭解當AEM as a Cloud Service Sites編輯器中的左側面板為空、[!UICONTROL +]按鈕無法運作，以及作者無法新增或檢視元件時問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager管道在部署期間似乎卡住](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44652) | 新文章 | 瞭解當AEM as a Cloud Service中的Cloud Manager管道執行維持在[!UICONTROL 執行中]狀態數小時，且作者Pod多次重新啟動而未穩定至就緒狀態時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中複製或備份生產環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44675) | 新文章 | 瞭解當您想要在主要部署之前預防性備份或複製AEM as a Cloud Service生產製作和發佈環境，並且沒有直接的自助複製選項時，問題的解決方案。 |
| 2026 年 11 月 | [防止AEM as a Cloud Service中斷發生惡意掃描和自訂404邏輯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44691) | 新文章 | 瞭解當AEM as a Cloud Service發佈層級發生完整網站中斷、CPU使用率偏高、執行緒耗盡以及發生非預期的服務重新啟動時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：未擷取棧疊追蹤為 [!DNL New Relic]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45321)中的多行專案 | 新文章 | 瞭解當AEM as a Cloud Service記錄轉送至[!DNL New Relic]傳送錯誤事件，但[!DNL Java]棧疊追蹤只顯示為單行訊息，而不是多行專案時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service Developer Console未顯示OSGi設定或環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45323) | 新文章 | 瞭解AEM as a Cloud Service Developer Console未顯示OSGi設定、套件組合或環境，且主控台選項無回應且無錯誤訊息時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中匯入CRX套件後，還原已刪除的DAM資料夾](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45329) | 新文章 | 瞭解當在AEM中匯入CRX套件後立即刪除DAM路徑下的資料夾及其內容，且在套件安裝期間未報告任何錯誤時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM Guides：解決&#x200B;*無法儲存檔案*&#x200B;錯誤，因為`fmdita.configmanager`資料夾排除](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45331) | 新文章 | 瞭解當使用者可以在已啟用`fmdita.configmanager`的AEM Guides中建立新主題，但無法儲存內容，且出現&#x200B;*無法儲存檔案*&#x200B;錯誤時，問題的解決方案。 |
| 2026 年 11 月 | [解決Adobe Edge Delivery Services中自訂網域的HTTP 500錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45339) | 新文章 | 瞭解當透過AEM Edge Delivery Services的CDN設定的自訂網域傳回&#x200B;*HTTP 500*&#x200B;錯誤，每個請求都有空白的回應內文，而預設網域提供內容時，此問題的解決方案。 |
| 2026 年 11 月 | [使用 [!DNL Azure Key Vault]在AEM as a Cloud Service中管理應用程式機密](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45352) | 新文章 | 瞭解當您需要將AEM as a Cloud Service應用程式密碼儲存於[!DNL Azure Key Vault]而不是Cloud Manager環境變數，而且沒有內建聯結器時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中的HTTPS記錄轉送稽核期間，[管道部署失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44295) | 新文章 | 瞭解在AEM as a Cloud Service中部署記錄轉送設定時Cloud Manager管道失敗，以及記錄擷取端點間歇性地傳回503個認證稽核Ping錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | 由於AEM Cloud Service中的自訂Granite UI覆蓋，[[!UICONTROL 工具]功能表選項未載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44610) | 新文章 | 瞭解當[!UICONTROL 工具]功能表選項（例如[!UICONTROL 工作流程]、[!UICONTROL Sites]和[!UICONTROL Assets]）為可見狀態，但在所有AEM as a Cloud Service作者執行個體中選取時未載入的問題。 |
| 2026 年 11 月 | 移轉後[翻譯不一致且啟動存取問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44633) | 新文章 | 瞭解從內部部署AEM移轉至AEM as a Cloud Service後，當翻譯結果不一致，且[!UICONTROL 工具] > [!UICONTROL 啟動]顯示&#x200B;*意外錯誤：看起來我們的服務有一些問題，這個問題的解決方案。* 訊息。 |
| 2026 年 11 月 | [部署自訂AEM Asset Compute背景工作，其中 [!DNL FFmpeg] 超過Adobe I/O Runtime大小限制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45215) | 新文章 | 瞭解部署自訂AEM Asset Compute Worker失敗時問題的解決方案，因為動作套件超過22 MB壓縮大小限制，且僅必要的[!DNL FFmpeg]二進位檔案就大於限制。 |
| 2026 年 11 月 | [在AEM as a Cloud Service工作佇列中管理大量擱置中的工作](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45221) | 新文章 | 瞭解當AEM as a Cloud Service工作佇列路徑下出現大量待處理工作，且系統之間的同步延遲或封鎖時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： [!DNL Splunk] 記錄檔轉送因TLS憑證過期而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45230) | 新文章 | 瞭解在特定時間戳記後，設定的[!DNL Splunk]索引中不會出現新的AEM as a Cloud Service記錄事件，且使用相同HEC端點的所有環境的記錄轉送停止時，此問題的解決方案。 |
| 2026 年 11 月 | [支援 [!DNL Imperva] CDN或WAF與AEM Edge Delivery Services](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45357) | 新文章 | 瞭解當您考慮將[!DNL Imperva]作為CDN或Web應用程式防火牆(WAF)放在生產AEM Edge Delivery Services網站前面時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service存取權杖有效期](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45359) | 新文章 | 瞭解當您的安全性法規遵循需要來自AEM as a Cloud Service服務憑證的存取權杖在預設的24小時（例如30分鐘或1小時）內有效時，該問題的解決方案。 |
| 2026 年 11 月 | [自訂servlet導致AEM as a Cloud Service中的內容請求增加](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44289) | 新文章 | 瞭解當AEM as a Cloud Service中的自訂servlet端點出現在內容請求報表中，且內容請求計數突然增加時，因為servlet傳回200 OK而不是大多數的301回應，問題的解決方案。 |
| 2026 年 11 月 | [由於連線的Assets設定，Dynamic Media無法在Adobe Experience Manager中運作](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44292) | 新文章 | 瞭解當上傳的資產未擷取到AEM as a Cloud Service中的Dynamic Media公司，且Dynamic Media上傳和重新處理被略過（即使Dynamic Media雲端設定顯示為已連線）時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中，管道產品測試失敗，發生HTTP 409錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44320) | 新文章 | 瞭解當使用HTTP 409而非201建立`/conf/test-site`時，Cloud Manager `productTest`步驟失敗，且作者錯誤記錄檔包含&#x200B;*javax.jcr.nodetype.ConstraintViolationException：沒有可用的預設節點型別*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | 預覽層[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44581)上網站內容發生404錯誤 | 新文章 | 瞭解當AEM as a Cloud Service預覽層上對網站內容的請求傳回未經驗證的使用者&#x200B;*404*&#x200B;錯誤，而發佈層上可存取相同內容時，此問題的解決方案。 |
| 2026 年 11 月 | [逾時和連線已拒絕AEM as a Cloud Service網域的警示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44637) | 新文章 | 瞭解當外部監控服務針對AEM as a Cloud Service網域報告逾時或連線被拒絕警示，且探測器在警示期間未收到HTTP回應時，此問題的解決方案。 |
| 2026 年 11 月 | [存取AEMaaCS升級的安全性評估和弱點報告](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51512) | 新文章 | 瞭解當您需要存取AEM as a Cloud Service升級的安全性評估和弱點報告時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中自動化頁面範本移轉和元件重構](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42663) | 新文章 | 瞭解當您在AEM as a Cloud Service中需要更新頁面範本或移動許多頁面的元件，而且手動移轉對大型內容量而言不切實際時，這個問題的解決方案。 |
| 2026 年 11 月 | Adobe Experience Manager中的[Universal Editor為沒有發佈許可權的使用者顯示誤導性的發佈成功訊息](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43592) | 新文章 | 瞭解當沒有`crx:replicate`許可權的使用者可以在Universal Editor中選取[!UICONTROL Publish]，並看到一則訊息，指出發佈已成功開始，但內容未發佈，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Screens排程在傳送失敗後延遲時間傳送的電子郵件警示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43956) | 新文章 | 瞭解當重試的AEM Screens排程電子郵件警報導致在延遲時間（而不是最初設定的時間）傳送後續每日警報時，此問題的解決方案。 |
| 2026 年 11 月 | [調查AEM as a Cloud Service API整合中缺少的OAuth範圍](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44049) | 新文章 | 瞭解當AEM as a Cloud Service API整合因授權或缺少範圍錯誤而失敗時，因為其存取權杖缺少必要的範圍（例如`aem.folders`或`aem.assets.author`）的問題解決方案。 |
| 2026 年 11 月 | [自訂中繼資料屬性未出現在Adobe Experience Manager as a Cloud Service的內容顧問資產詳細資料面板中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44148) | 新文章 | 瞭解當透過`infoPopoverMap`設定的自訂中繼資料屬性未出現在AEM as a Cloud Service的內容顧問資產詳細資訊面板中，且自訂中繼資料表單僅出現在作者環境中時，該問題的解決方案。 |
| 2026 年 11 月 | [資產轉譯錯誤持續存在於AEM Cloud Service環境中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44151) | 新文章 | 瞭解當AEM as a Cloud Service製作或發佈環境報告多個無法解釋的暫時性錯誤和資產轉譯處理失敗時，該問題的解決方案。 |
| 2026 年 11 月 | 在AEM Assets[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44154)中，非管理員使用者的集合頁面載入緩慢或失敗 | 新文章 | 瞭解當AEM Assets集合頁面載入速度非常慢，或為非管理員使用者顯示無限進度環或空白熒幕，而管理員不受影響時，該問題的解決方案。 |
| 2026 年 11 月 | 在AEM RDE封裝部署於7%[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44181)停頓期間發生&#x200B;*AuthenticationFailed*&#x200B;錯誤 | 新文章 | 瞭解當AEM RDE套件部署在上傳期間於7%停頓，且錯誤訊息包含&#x200B;*AuthenticationFailed*，狀態碼為&#x200B;*403*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager程式中的AEM Guides附加元件可用性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44187) | 新文章 | 瞭解當AEM Guides附加元件出現在同一個Cloud Manager計畫，而不是同一組織內的另一個計畫時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中要求即時生產複製以還原內容](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44195) | 新文章 | 瞭解當AEM as a Cloud Service生產環境中缺少DAM資產等關鍵內容，而您需要時間點快照來進行選擇性內容復原時，該問題的解決方案。 |
| 2026 年 11 月 | [無擴充功能的URL重新導向至AEM as a Cloud Service中的內部網域](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44276) | 新文章 | 瞭解當存取AEM as a Cloud Service中的自訂網域URL而沒有其副檔名（例如`/en/example-page`）時，當`.html` URL停留在自訂網域上時，重新導向到內部網域上的相同路徑的問題解決方案。 |
| 2026 年 11 月 | [[!UICONTROL 驗證您的身分]提示會封鎖對AEM共用Adobe ID存取權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44278) | 新文章 | 瞭解當使用共用Adobe ID登入AEM的使用者收到[!UICONTROL 驗證您的身分]提示時，以及無權存取共用信箱的使用者無法擷取驗證碼時，此問題的解決方案。 |
| 2026 年 11 月 | [SAML 2.0 SP中繼資料無法當作AEM as a Cloud Service中的URL或XML檔案使用](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44283) | 新文章 | 瞭解當您的身分提供者要求AEM的SAML 2.0 SP中繼資料作為URL或XML檔案，以信賴方身份加入AEM as a Cloud Service，但並未產生SP中繼資料URL或檔案時，這個問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44285)中，CDN快取清除自動化從 [!DNL Jenkins] 移轉至 [!DNL GitHub Actions]  | 新文章 | 瞭解當您需要將AEM as a Cloud Service的CDN快取清除自動化從[!DNL Jenkins]移轉到[!DNL GitHub Actions]，且無法擷取儲存為遮罩[!DNL Jenkins]認證的現有清除金鑰時，此問題的解決方案。 |
| 2026 年 11 月 | [AEMaaCS中的惡意程式碼偵測和上傳限制控制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44337) | 新文章 | 瞭解當您需要釐清可用的惡意程式碼偵測和上傳限制控制以防止在AEM as a Cloud Service Assets中的資產擷取期間出現惡意檔案時，該問題的解決方案。 |
| 2026 年 11 月 | [未透過OAuth整合觸發AEM as a Cloud Service事件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44454) | 新文章 | 瞭解當來自Adobe Developer Console的測試事件到達webhook端點時，但AEM as a Cloud Service中的實際頁面發佈或取消發佈動作不會觸發事件，且記錄檔顯示有關`exchange_jwt`範圍的錯誤時，問題的解決方案。 |
| 2026 年 11 月 | 由於允許清單強制執行，[AEM編輯器側面板無法載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44502) | 新文章 | 瞭解AEM編輯器側面板（包括資產選擇器和頁面樹狀結構）無法載入AEM as a Cloud Service作者環境，且透過`ProxyResolveServlet`的Unified Shell Proxy解析失敗時，問題的解決方案。 |
| 2026 年 11 月 | [當仍存在於Brand Portal中時，還原Adobe Experience Manager中缺少的資產資料夾](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44506) | 新文章 | 瞭解當先前在AEM中可用的資產資料夾遺失或無法存取，而相同的資料夾和資產在Brand Portal中保持可見狀態時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：支援透過 [!DNL NerdGraph]/NRQL API匯出量度的狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45050) | 新文章 | 瞭解當您想要從AEM as a Cloud Service的Adobe管理[!DNL New Relic]帳戶透過[!DNL NerdGraph]或NRQL API匯出APM和JVM量度（例如Apdex、回應時間和輸送量）時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：確認2026.09版本](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45055)的部署時間表 | 新文章 | 瞭解當您需要確認AEM as a Cloud Service 2026.09版本的部署日期以規劃測試中包含的修正時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： [!UICONTROL 儲存並關閉]舊版內容片段編輯器中的按鈕無回應](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45060) | 新文章 | 瞭解當AEM as a Cloud Service中舊版內容片段編輯器的[!UICONTROL 儲存並關閉]按鈕沒有回應，且按一下這些按鈕不會儲存變更或顯示任何訊息時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： IP允許清單UI不允許變更](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45066) | 新文章 | 瞭解當AEM as a Cloud Service Cloud Manager中的IP允許清單UI不允許您在現有清單中新增或移除IP位址，並且UI似乎對這些動作無回應時，問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service部署期間未安裝[套件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45068) | 新文章 | 瞭解當套件安裝在AEM as a Cloud Service Publish執行個體上但未安裝在Author執行個體上時問題的解決方案，即使管道執行標籤為成功。 |
| 2026 年 11 月 | [部署變更未反映在AEMaaCS RDE](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44144)中 | 新文章 | 瞭解當AEM as a Cloud Service RDE部署歷史記錄顯示成功完成，但在重設後首次部署後變更未反映在作者執行個體中的問題解決方案。 |
| 2026 年 11 月 | [AEM 6.5中舊版本的存放庫膨脹](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44367) | 新文章 | 瞭解當AEM 6.5 LTS存放庫隨著舊版本累積而過度成長，因為版本清除預設在Day CQ WCM版本管理員OSGi設定中停用，此問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager as a Cloud Service中發佈後，[Assets間歇性地從Dynamic Media中消失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44879) | 新文章 | 瞭解從AEM as a Cloud Service間歇性發佈的資產在Dynamic Media中不可見時，即使先前可以使用，搜尋它們也不會傳回任何結果，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Sites：在二進位交換後，由於CDN快取失效，智慧型裁切影像更新延遲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43595) | 新文章 | 瞭解當更新的智慧型裁切轉譯在二進位交換和發佈後數小時內未出現在您的AEM Sites頁面上，即使CDN快取失效後，此問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Managed CDN/[!DNL Fastly]&#x200B;[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43932)中支援國家型挑戰 | 新文章 | 瞭解當您需要透過Adobe Managed CDN ([!DNL Fastly])向特定國家/地區的請求提出互動或非互動式挑戰（例如CAPTCHA或瀏覽器挑戰）時，該問題的解決方案。 |
| 2026 年 11 月 | 在AEMaaCS[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44142)中發佈內容片段時出現500錯誤 | 新文章 | 瞭解在AEM Cloud Sites中使用新編輯器發佈內容片段時，當從傳統熒幕[!UICONTROL 管理出版物]和[!UICONTROL 快速發佈]運作時，傳回有關無法建立工作流程套件的500錯誤。 |
| 2026 年 11 月 | [由於`ORG`和`SITE`值不正確，`tools.aem.live`驗證失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44801) | 新文章 | 瞭解當`tools.aem.live`上專案的驗證失敗、在您輸入`ORG`和`SITE`值後儀表板未載入，以及網路位址&#x200B;*出現*&#x200B;找不到網頁錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中減少分號路徑操作](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44806) | 新文章 | 瞭解當路徑中有分號（例如`/content/dam.children.json;foo=bar.css`）的精心編制HTTP請求在AEM as a Cloud Service中會由CDN、Dispatcher和AEM以不同方式解譯，並略過擴充功能或路徑型篩選時，此問題的解決方案。 |
| 2026 年 11 月 | 由於Dynamic Media設定問題，Adobe Experience Manager中的預覽中缺少[Assets](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44812) | 新文章 | 瞭解當AEM管理UI中的所有資產和資料夾都缺少資產預覽，且主控台記錄針對`/api/v2.0/shares/.../driveItem`個請求顯示重複的&#x200B;*404*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中[Dynamic Media的快取失效和CDN清除](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44062) | 新文章 | 瞭解當在AEM as a Cloud Service中使用OpenAPI傳送URL的Dynamic Media中無法立即顯示更新資產，而Assets介面中的縮圖顯示更新時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM Content Hub：孤立的資產在刪除後仍可見](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44183) | 新文章 | 瞭解從AEM Assets中刪除的資產繼續出現在AEM Content Hub中，且無法透過UI從Content Hub移除時，此問題的解決方案。 |
| 2026 年 11 月 | [設定AEM as a Cloud Service CDN以代理單一路徑至外部來源](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44410) | 新文章 | 瞭解透過AEM as a Cloud Service CDN將特定路徑（例如`/cdn-proxy/rdstation/loader.js`）代理至外部主機（在`cdn.yaml`中具有`originSelectors`和`requestTransformations`）時，問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43906)中使用和不使用預設值的OSGi變數參考 | 新文章 | 瞭解當您需要決定AEM as a Cloud Service如何在遺失參考值時解析參照密碼或環境變數（無論有無）的OSGi設定預留位置時問題的解決方案。 |
| 2026 年 11 月 | 在AEMaaCS中用於CDN記錄轉送的[Source IP位址](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44136) | 新文章 | 瞭解當您需要AEM as a Cloud Service用於CDN記錄轉送至外部端點（例如[!DNL Elasticsearch]伺服器）的來源IP位址或範圍以設定防火牆規則時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager翻譯XML匯出中對RTF欄位進行雙重編碼](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44249) | 新文章 | 瞭解當AEM在翻譯XML中匯出純文字欄位和編碼不同的RTF欄位時，以及RTF欄位是雙重編碼時，這個問題的解決方案。 |
| 2026 年 11 月 | [在AEM Content Hub中顯示相關資產和URL中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44268) | 新文章 | 瞭解當使用AEM Assets中的[!UICONTROL Relate]功能建立的相關資產在Content Hub中不可見，且包含URL的中繼資料欄位顯示為純文字時，此問題的解決方案。 |
| 2026 年 11 月 | [如何提交Adobe Experience Manager網站的安全性問卷](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43567) | 新文章 | 瞭解當您的組織需要Adobe檢視或完成有關AEM服務的安全性問卷，並且您需要知道在哪裡可以找到發佈的安全性資訊時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中，作者嚴重緩慢且頻繁重新啟動pod](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44000) | 新文章 | 瞭解當AEM as a Cloud Service作者UI緩慢、Pod頻繁重新啟動以及錯誤記錄報告缺少工作流程模型版本和工作流程裝載快取初始化失敗時，該問題的解決方案。 |
| 2026 年 11 月 | [復寫代理程式在AEMaaCS中不可見](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44007) | 新文章 | 瞭解復寫選項和復寫代理程式在僅限AEM as a Cloud Service Assets程式的Author環境中的[!UICONTROL Tools] > [!UICONTROL Deployment]下不可見時的問題解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中設定自訂網域的TLS而不匯出私密金鑰](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44075) | 新文章 | 瞭解當您的安全性需求阻止匯出私密金鑰，但在AEM as a Cloud Service中透過Adobe管理的CDN設定自訂網域路由需要將SSL憑證、鏈結和私密金鑰上傳到Cloud Manager時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Dispatcher：儘管有篩選規則，仍可在網站根目錄執行POST要求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-52398) | 新文章 | 瞭解當AEM Dispatcher篩選規則僅允許特定路徑和擴充功能的POST請求，但網站根節點的POST請求仍會傳回HTTP 200並到達後端時，此問題的解決方案。 |
| 2026 年 11 月 | [PSD和PSB資產未在AEM Assets中產生縮圖](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46144) | 新文章 | 瞭解將PSD或PSB檔案上傳至AEM Assets as a Cloud Service時問題的解決方案。會顯示&#x200B;*資產處理失敗*&#x200B;訊息，且資產縮圖仍無法使用，即使重新處理之後亦然。 |
| 2026 年 11 月 | 當ECMA指令碼儲存在AEM受信任的根之外時，[Assets工作流程會失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50214) | 新文章 | 瞭解當AEM Assets as a Cloud Service中的DAM資產後續處理工作流程在版本發行後參照自訂ECMA指令碼的步驟失敗，並出現錯誤訊息&#x200B;*工作流程指令碼必須位於/libs或/apps*&#x200B;下方時，此問題的解決方案。 |
| 2026 年 11 月 | [資料夾ACL未封鎖對AEM Assets中子系資產的存取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44446) | 新文章 | 瞭解當您在AEM Assets主控台中看不到受限制的資產資料夾，但可以透過其存放庫支援的URL存取、預覽或檢視其中資產的中繼資料時，該問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中索引通道指派錯誤之後，資產處理速度緩慢且遺失中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44911) | 新文章 | 瞭解當資產上傳到AEM as a Cloud Service中的Content Hub需要很長時間來處理、有些資產缺少必要的中繼資料，以及資產搜尋結果不完整時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中重新處理資產期間，防止`dc:title`中繼資料遭到覆寫](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45350) | 新文章 | 瞭解在AEM Assets中重新處理資產時（例如移轉內容轉移工具後），以資產的內嵌XMP中繼資料中的值覆寫`dc:title`中繼資料欄位時問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中自動產生視訊資產的中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45394) | 新文章 | 瞭解AI產生的中繼資料無法用於AEM Assets中的視訊格式（例如MP4或MOV），且視訊資產缺少中繼資料欄位（例如說明、關鍵字、標籤和替代文字）時，該問題的解決方案。 |
| 2026 年 11 月 | [CSS和 [!DNL JavaScript] 資產仍保留在AEM Assets](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46261)的[!UICONTROL 處理中] | 新文章 | 瞭解當在AEM Assets as a Cloud Service中上傳至DAM資料夾的CSS或[!DNL JavaScript]檔案維持在[!UICONTROL 處理中]狀態，且在影像和視訊檔案正常處理時無法發佈時，此問題的解決方案。 |
| 2026 年 11 月 | [DOCX資產仍在AEM Assets](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-52168)的[!UICONTROL 處理中] | 新文章 | 瞭解當AEM Assets as a Cloud Service中已上傳的DOCX檔案維持在[!UICONTROL 處理]狀態約50分鐘或更長時間，以及下游工作流程延遲時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets中的資產上傳傳回503和資料夾請求傳回404](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-52452) | 新文章 | 瞭解當程式化資產上傳到AEM Assets as a Cloud Service傳回HTTP 503、新建立資料夾的查詢傳回HTTP 404以及擷取佇列快速增長時問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets編輯器：編輯模式中未反映垂直對齊方式](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44942) | 新文章 | 瞭解在AEM Assets編輯器中選取文字圖層的垂直對齊選項（例如[!UICONTROL Bottom]、[!UICONTROL Center]或[!UICONTROL Top]）時，問題的解決方案，該選項不會以編輯模式重新定位文字。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中集中監控錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45708) | 新文章 | 瞭解AEM Assets錯誤記錄在不同位置（例如AEM記錄檔、工作流程記錄檔和自訂記錄檔）時，讓監控和回應問題變得困難的解決方法。 |
| 2026 年 11 月 | AEM Content Hub中的[AI助理不接受命令並傳回搜尋結果](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45589) | 新文章 | 瞭解當AEM Content Hub中的AI助理傳回搜尋結果而不是執行命令（例如「在Content Hub中顯示現有規則」）時，以及經常使用命令提示不再出現時的問題解決方案。 |
| 2026 年 11 月 | [疑難排解自訂AEM Assets到 [!DNL Salsify] PIM整合事件處理常式註冊問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45603) | 新文章 | 瞭解當資產未透過自訂整合從AEM as a Cloud Service發佈到[!DNL Salsify]、聯結器的入口點邏輯沒有顯示記錄專案，以及自訂事件處理常式在OSGi系統主控台中不可見時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets： [!UICONTROL 重新執行]功能未啟用具有多個自訂屬性的[!UICONTROL 建立]按鈕](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45335) | 新文章 | 瞭解當您在具有多個自訂屬性的AEM Assets as a Cloud Service資產報告上使用[!UICONTROL 重新執行]功能後，精靈中的[!UICONTROL 建立]按鈕保持停用時問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中提供僅供檢視的PDF體驗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45232) | 新文章 | 瞭解當一般使用者可以下載或編輯在AEM中發佈的PDF，但您的業務需要PDF為僅限檢視時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets中的Assets檢視遺漏自訂篩選器](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44318) | 新文章 | 瞭解當先前在AEM Assets檢視中提供的自訂篩選器不再出現，且僅顯示標準現成可用的篩選器（即使篩選器未遭刪除）時，問題的解決方案。 |
| 2026 年 11 月 | 未針對大於300 MB的視訊檔案產生[智慧標籤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44486) | 新文章 | 瞭解針對您上傳至AEM Assets as a Cloud Service且大小超過300 MB的視訊檔案未產生智慧標籤時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM Assets as a Cloud Service中將內容從生產環境同步至非生產環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45045) | 新文章 | 瞭解當AEM Assets as a Cloud Service非生產環境未反映來自生產環境的最新內容和中繼資料（其影響整合測試）時，該問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中限制資產傳遞URL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45052) | 新文章 | 瞭解當AEM Assets中的動態媒體搭配OpenAPI資產傳送URL進行無限制存取時，以及您需要根據使用者群組或資產中繼資料限制存取時，問題的解決方案。 |
| 2026 年 11 月 | [大型檔案上傳失敗和502錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45186) | 新文章 | 瞭解提交包含大型檔案附件（通常為70 MB或更大）的AEM Forms as a Cloud Service調適型表單時，如何解決此問題；會傳回502錯誤，指出字串值長度超過平台上限。 |
| 2026 年 11 月 | 使用Dynamic Media發佈的AEM Sites頁面上遺失[描述性音訊MP3檔案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44823) | 新文章 | 瞭解當新增至已發佈視訊資產的描述性音訊MP3檔案未出現在已發佈AEM Sites頁面的視訊播放器中，且Dynamic Media資訊清單不包含追蹤時，問題的解決方案。 |
| 2026 年 11 月 | [透過AEM Assets中的Workfront整合來更新中繼資料結構的最佳實務](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44433) | 新文章 | 瞭解當您需要更新與Workfront整合的AEM Assets中繼資料表單以滿足新要求（例如將文字欄位轉換為下拉式清單）時，該問題的解決方案。 |
| 2026 年 11 月 | [正在分析Adobe Experience Manager as a Cloud Service授權儀表板中的內容請求量](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45653) | 新文章 | 瞭解當您需要識別哪些URL或端點會在AEM as a Cloud Service授權儀表板中產生最高的內容請求量時，問題的解決方案。 |
| 2026 年 11 月 | 由於逾時，[AEM as a Cloud Service中的Dynamic Media啟用失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45806) | 新文章 | 瞭解在AEM as a Cloud Service中繼或非生產環境中啟用Dynamic Media失敗並在UI中無特定錯誤訊息時，該問題的解決方案。 |
| 2026 年 11 月 | [正在還原Adobe Experience Manager Cloud Manager中失敗的發行者執行個體](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45809) | 新文章 | 瞭解當AEM Cloud Manager中的生產部署被阻止，並且環境健康狀態檢查指示失敗的發佈者執行個體時，問題的解決方案。 |
| 2026 年 11 月 | [SmartBuild無法用於Adobe Experience Manager Cloud Manager中的STAGE管道](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45693) | 新文章 | 瞭解在Cloud Manager中為所有完整棧疊管道啟用SmartBuild，但STAGE管道需要約一小時建置，而DEV和SIT管道則約五分鐘完成時問題的解決方案。 |
| 2026 年 11 月 | 完成所有步驟後，[Cloud Manager管道執行停滯在[!UICONTROL 進行中]狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44742) | 新文章 | 瞭解Cloud Manager管道執行長時間維持在[!UICONTROL 進行中]狀態（即使所有個別步驟顯示為已完成）時的問題解決方案。 |
| 2026 年 11 月 | [不一致的套件版本和不完整的部署](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44669) | 新文章 | 瞭解AEM as a Cloud Service將部分套件安裝為發行版本，將部分套件安裝為SNAPSHOT版本，部分應用程式未完整安裝，導致頁面遺失或不完整功能時，此問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager IP允許清單編輯對話方塊已截斷](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45585) | 新文章 | 瞭解當Cloud Manager中的IP允許清單編輯對話方塊被切斷，並且您無法按一下其中以新增或編輯IP位址時，問題的解決方案。 |
| 2026 年 11 月 | [解決AEM as a Cloud Service生產環境中非預期的版本降級](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44617) | 新文章 | 瞭解當AEM as a Cloud Service生產環境功能在管道部署後意外變更，且功能或資產恢復為先前狀態時問題的解決方案。 |
| 2026 年 11 月 | [整合 [!DNL GitHub Actions] 不含OAuth的Adobe Experience Manager Cloud Manager Git存放庫](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45367) | 新文章 | 瞭解當您想要使用[!DNL GitHub Actions]將程式碼從[!DNL GitHub]推送到Adobe管理的Cloud Manager Git存放庫，但存放庫不支援Git作業的OAuth驗證時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Cloud Manager部署因無回應的作者執行個體而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44301) | 新文章 | 瞭解當Cloud Manager部署管道失敗，因為AEM as a Cloud Service製作執行個體無回應，且記錄在上傳套件時報告連線重設或HTTP 404時，問題的解決方案。 |
| 2026 年 11 月 | [限制公開存取具有Cloud Manager IP允許清單的AEM發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44316) | 新文章 | 瞭解當您的AEM as a Cloud Service發佈環境可以從網際網路存取，並且您需要使用Cloud Manager IP允許清單限制對已定義網路的存取時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM Cloud Manager部署期間解決&#x200B;*HTTP 403禁止的*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44481) | 新文章 | 瞭解當Cloud Manager部署在產品測試階段失敗，以及記錄檔在標準編寫作業期間顯示多個包含&#x200B;*HTTP 403禁止存取*&#x200B;回應的測試失敗時，此問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager生產管道無法透過&#x200B;*SITES_TESTING_TIMEDOUT*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43737)進行效能測試 | 新文章 | 瞭解在建置、程式碼品質、部署和安全性測試步驟成功之後，Cloud Manager生產管道在具有&#x200B;*SITES_TESTING_TIMEDOUT*&#x200B;的`loadTest`效能測試步驟期間失敗時問題的解決方案。 |
| 2026 年 11 月 | [生產部署在AEM Cloud Manager中失敗，並出現SSL設定錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44060) | 新文章 | 瞭解當AEM Cloud Manager管道中的每個生產部署失敗並出現SSL設定錯誤，且管道記錄顯示AEM執行個體無回應時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM Cloud Service BPO報告中未偵測到自訂UI測試](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44160) | 新文章 | 瞭解當AEM as a Cloud Service的BPO報告指出即使已設定「自訂UI測試」也未實施，且測試成功分數降低時，問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager：中繼環境無法使用管線排程](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45048) | 新文章 | 瞭解當排程Cloud Manager部署管道以中繼環境為目標的選項無法使用，且只顯示手動觸發選項時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Cloud Manager IP允許清單編輯功能表顯示不正確](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45063) | 新文章 | 瞭解當AEM Cloud Manager中IP允許清單的[!UICONTROL 編輯]功能表呈現部分在表格列後面，且介面顯示為壓縮狀態時，問題的解決方案。 |
| 2026 年 11 月 | [使用Cloud Manager管道自動化AEM as a Cloud Service作者測試](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42695) | 新文章 | 瞭解當您需要AEM as a Cloud Service的自動化編寫回歸和驗證測試時，因為編寫測試案例的手動執行不會隨著頻繁的產品更新而擴展，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Cloud Manager：解決`frontend-maven-plugin`](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44405)中的間斷`install-pnpm`失敗 | 新文章 | 瞭解當Cloud Manager建置管道在`ui.frontend`建置階段期間，在`frontend-maven-plugin`的`install-pnpm`目標間歇性失敗（未變更`pom.xml`、`package.json`或pnpm設定）時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms：在自訂最適化Forms範本中提交後未顯示格式化感謝訊息](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45150) | 新文章 | 瞭解當格式化的RTF感謝訊息在提交後未顯示在AEM Forms as a Cloud Service自訂最適化Forms範本中，而基於現成可用範本的表單不受影響時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms： XDP範本變更後，快取重設和伺服器重新啟動需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45140) | 新文章 | 瞭解當您不確定在AEM Forms中變更XDP範本後是否需要重設快取和AEM伺服器重新啟動，並且通知產生失敗並出現錯誤指出輸出URI不存在時，此問題的解決方案。 |
| 2026 年 11 月 | 預覽環境中缺少[AEM Forms [!DNL reCAPTCHA] 網站金鑰](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45730) | 新文章 | 瞭解當AEM as a Cloud Service上的AEM Forms處理製作和發佈工作，但在預覽環境中提交失敗（因為表單的`model.json`回應中缺少[!DNL reCAPTCHA]網站金鑰）時，問題的解決方案。 |
| 2026 年 11 月 | [使用AEM Forms [!DNL SharePoint] 聯結器疑難排解附件上傳失敗和大型DOR檔案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45196) | 新文章 | 瞭解當透過AEM Forms [!DNL SharePoint]聯結器上傳超過10個附件，每個附件20 MB，失敗或逾時，以及出現錯誤（例如&#x200B;*內部提交錯誤*）時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms：通用編輯器現在支援 [!DNL GitHub Enterprise] URL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45213) | 新文章 | 瞭解通用編輯器中的表單建立精靈顯示&#x200B;*請輸入有效的GitHub URL時問題的解決方案。* 在AEM Forms as a Cloud Service中為新的Edge Delivery Services表單輸入[!DNL GitHub Enterprise] URL時發生錯誤。 |
| 2026 年 11 月 | [EDS設定選擇器未在AEM Forms as a Cloud Service中顯示選項](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44303) | 新文章 | 瞭解當AEM Forms as a Cloud Service中[!UICONTROL 建立表單]強制回應視窗中的EDS設定選擇器未顯示現有設定（即使已建立和發佈）時，問題的解決方案。 |
| 2026 年 11 月 | [由於 [!DNL JavaScript] 錯誤，無法在AEM as a Cloud Service頁面上新增或卸除元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44460) | 新文章 | 瞭解當您在AEM as a Cloud Service製作模式中，無法跨所有內容根和範本新增或放置元件至頁面、頁面編輯器側面板未載入，且瀏覽器主控台顯示製作介面[!DNL JavaScript]錯誤時，問題的解決方案。 |
| 2026 年 11 月 | [解決Adobe Experience Manager網站上OAI-AdsBot和OAI-SearchBot的 [!DNL CloudFront] 403錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44458) | 新文章 | 瞭解當來自機器人的請求（例如OAI-AdsBot和OAI-SearchBot）在存取AEM網站時收到來自[!DNL CloudFront]的&#x200B;*HTTP 403 Forbidden*&#x200B;回應，而其他機器人未遭到封鎖時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： AEM Edge功能生產整備與支援狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45209) | 新文章 | 瞭解當您需要瞭解AEM Edge功能是否一般可用、支援用於生產，以及在從公開檔案移除Beta版免責宣告後是否受標準SLA涵蓋時，問題的解決方案。 |
| 2026 年 11 月 | [自訂區塊不會在AEM Sites的EDS Columns區塊中轉譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44158) | 新文章 | 瞭解當置於AEM Sites中現成可用EDS欄區塊內的自訂區塊未由其[!DNL JavaScript]或CSS裝飾，且僅呈現預設內嵌內容時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：翻譯工作中出現未預期的I18N元件字串字典專案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44420) | 新文章 | 瞭解AEM as a Cloud Service翻譯工作包含非預期的I18N元件字串字典專案，且工作節點包含不同翻譯聯結器上的非零`cq:i18nComponentStringDictCount`值時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：網站插入對話方塊中顯示的空白元件群組](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44814) | 新文章 | 瞭解當AEM as a Cloud Service Sites中的元件瀏覽器插入對話方塊顯示元件群組時，針對所選取範本沒有可用的元件，並選取它們會顯示空白清單時問題的解決方案。 |
| 2026 年 11 月 | [地區AEM網站上A/B測試的一致選擇器使用情形](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44672) | 新文章 | 瞭解在具有地區變體（例如移除網路表單）的AEM網站上，Adobe Target A/B測試中的內容變更未一致地套用於所有地區時，問題的解決方案。 |
| 2026 年 11 月 | AEM Guides後處理未完成時，[Assets仍保留在`customWorkflowProcessing`中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-52721) | 新文章 | 瞭解當使用AEM Guides在AEM Assets as a Cloud Service中上傳至DAM的資產維持在`customWorkflowProcessing`狀態，且無法用於Dynamic Media傳遞時，問題的解決方案。 |
| 2026 年 11 月 | 在Adobe Experience Manager Guides中使用Git Connector大量匯入工具重新擷取期間[發生False合併衝突](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44066) | 新文章 | 瞭解Git聯結器大量匯入工具在AEM Guides中重新擷取作業時，報告錯誤內容不相符（因為匯入工具比較產生的指南ID與原始Markdown參考路徑）問題的解決方案。 |
| 2026 年 11 月 | [AEM Guides：使用舊版AEM Sites輸出產生大型DITAMAP檔案的輸出緩慢](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44193) | 新文章 | 瞭解當大型DITAMAP檔案（例如2,600個或更多主題）的輸出產生作業在AEM Guides中使用舊版AEM Sites輸出預設集超過6小時並影響作者執行個體效能時，這個問題的解決方案。 |
| 2026 年 11 月 | [Workfront增強型聯結器不適用於新的AEM Assets as a Cloud Service整合](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44326) | 新文章 | 瞭解在新的Workfront as a Cloud Service環境中，「[!UICONTROL 工具] > [!UICONTROL 雲端服務] > [!UICONTROL Workfront工具設定]」下無法使用AEM Assets增強型聯結器設定功能表時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Guides編輯器中表格的垂直對齊限制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43574) | 新文章 | 瞭解當您無法在AEM Guides Editor 1.0或2.0中的單一動作中將垂直對齊方式(`valign`)套用至整個表格，而且必須針對每個表格儲存格分別設定時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Guides：緩解自訂SAX剖析器使用方式中的XXE漏洞](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43949) | 新文章 | 瞭解當安全性掃描工具標籤使用`com.adobe.fmdita.profiles.SaxParser`類別作為潛在XXE弱點的自訂AEM Guides程式碼時，這個問題的解決方案(CWE-611)。 |
| 2026 年 11 月 | [在AEM Guides中翻譯匯入失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44015) | 新文章 | 瞭解當翻譯檔案無法匯入AEM Guides、翻譯工作狀態保持不完整，以及AEM記錄顯示錯誤指出節點已鎖定時的問題解決方案。 |
| 2026 年 11 月 | 在AEM Screens[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44759)中以&#x200B;*MEDIA_ELEMENT_ERROR*&#x200B;將視訊播放切換為遞補 | 新文章 | 瞭解當AEM Screens顯示裝置斷斷續續切換為有效視訊資產的遞補播放，且記錄檔包含&#x200B;*MEDIA_ELEMENT_ERROR*&#x200B;播放錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [內部部署AEM Dispatcher的 [!DNL Apache httpd] 升級至2.4.68](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43630) | 新文章 | 瞭解當您需要將AEM Dispatcher內部部署AEM 6.5.23.0的[!DNL Apache httpd]從2.4.37升級到2.4.68以提高安全性合規性時，該問題的解決方案。 |
| 2026 年 11 月 | [在AEM Forms JEE中從`generatePdfOutput`擷取PDF頁數](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44497) | 新文章 | 瞭解當AEM 6.5.23 Forms JEE中的`generatePdfOutput`作業傳回產生的PDF而沒有其頁數時，以及您需要以程式設計方式擷取JEE LiveCycle程式的頁數時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM 6.5中設定資產上傳檔案大小限制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44357) | 新文章 | 瞭解當內部部署AEM 6.5 LTS將資產上傳預設限製為2 GB，而您需要上傳大於2 GB的資產時，問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5.25](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44259)的「註釋」畫面中遺失視訊播放控制項 | 新文章 | 瞭解當AEM 6.5.25中視訊資產的[!UICONTROL 註解]畫面未顯示控制列或進度列，且視訊無法擦除時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM中將驗證的內容套件從Stage Author移至Production Author &#x200B;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43888) | 新文章 | 瞭解當在AEM 6.5 Stage Author環境中測試和驗證的內容套件必須安裝在一個或多個生產環境中，作為時間敏感型部署的一部分時，問題的解決方案。 |
| 2026 年 11 月 | 在AEM Forms組合器中合併XFA表單時出現&#x200B;[*PDFM_S02011*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42494) | 新文章 | 瞭解在AEM Forms組合器服務中合併平面PDF與靜態或動態XFA表單時失敗並出現錯誤的問題，例如&#x200B;*AEM-ASM-S00-002：無法執行DDX*&#x200B;和&#x200B;*PDFM_S02011*，但合併兩個平面PDF成功。 |
| 2026 年 11 月 | [Adobe Experience Manager中的網站時間軸遺失工作流程動作按鈕](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45669) | 新文章 | 瞭解當工作流程動作按鈕（例如[!UICONTROL 選擇加入參考]）在工作流程啟動後未出現在AEM Sites時間軸中，而步驟仍可透過通知和AEM收件匣存取時問題的解決方案。 |
| 2026 年 11 月 | 非使用中使用者帳戶的[AEM SAML登入HTTP 500錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45155) | 新文章 | 瞭解當單一使用者無法透過SAML驗證登入AEM 6.5 LTS Author環境並存取`/saml_login`傳回&#x200B;*HTTP ERROR 500 Server Error*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager 6.5 LTS中設定ZIP解壓縮限制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44359) | 新文章 | 瞭解當您需要確認或調整AEM 6.5 LTS中的預設ZIP擷取限制（例如封存中的檔案最大數量、每個目錄的檔案和擷取的資料夾大小）時，問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5 LTS SP3存放庫損毀修正和Hotfix需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43972) | 新文章 | 瞭解當您準備從AEM 6.5.23升級為AEM 6.5 LTS SP3時，問題的解決方案，已知問題檔案會參考存放庫損毀，但找不到Service Pack 3的個別Hotfix。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中設定共用連結有效期](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44615) | 新文章 | 瞭解當AEM Assets中的共用連結在預設期間後過期（例如Assets檢視中的兩週）時，以及您想要在全域設定更長的預設過期期間時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets GraphQL標籤篩選器沒有傳回任何結果，儘管標籤相符](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45013) | 新文章 | 瞭解當AEM Assets GraphQL查詢按`tags`欄位篩選時未傳回任何內容片段的問題，即使存在請求的標籤，而按概要查詢時傳回預期的片段。 |
| 2026 年 11 月 | [AEM Content Hub的資產詳細資料頁面中缺少商業中繼資料和標籤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43936) | 新文章 | 瞭解當AEM Content Hub中的資產詳細資料頁面不顯示任何資產的商業中繼資料或標籤欄位時（即使AEM中的中繼資料正確且Content Hub設定似乎正確），問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets：影像卡在處理狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-41912) | 新文章 | 瞭解當AEM Assets中已上傳的影像保持在[!UICONTROL 處理]狀態，且記錄檔包含導致週期&#x200B;*的錯誤(例如* ServiceFactory.getService())時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM Assets中建立標籤時，[名稱欄位驗證錯誤持續存在](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44626) | 新文章 | 瞭解在AEM Assets標籤建立期間，即使標籤仍可建立，強制性[!UICONTROL Name]欄位驗證錯誤未清除時問題的解決方案。 |
| 2026 年 11 月 | [在AEM Dynamic Media中移轉自訂網域和別名](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44373) | 新文章 | 瞭解當您的企業正在重新命名，而您需要移轉AEM Dynamic Media中使用的自訂網域和別名以符合您的新品牌識別時，問題的解決方案。 |
| 2026 年 11 月 | [由於AEM Managed Services中的資產處理超載而造成的部署管道延遲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44558) | 新文章 | 瞭解將程式碼部署到AEM Managed Services Stage環境發生重大延遲，或是安裝大型DAM內容套件後因持續資產後處理導致高磁碟I/O而未完成的問題解決方案。 |
| 2026 年 11 月 | [解決由於速率限制所導致Dynamic Media資產上傳失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45235) | 新文章 | 瞭解將資產上傳至Dynamic Media時問題的解決方案，該問題傳回&#x200B;*500內部伺服器錯誤，錯誤碼為30000*，因為在大量或同時上傳和刪除請求後，請求數量超過允許的限制。 |
| 2026 年 11 月 | [由於SSH主機金鑰相容性，資訊清單檔案未傳遞至SFTP](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44644) | 新文章 | 瞭解資訊清單檔案在AEM發佈作業期間未傳送至外部SFTP伺服器，且連線驗證顯示SSH主機金鑰演演算法相容性問題時，此問題的解決方案。 |
| 2026 年 11 月 | 移轉至簡化的索引管理後，無法搜尋處理狀態中的[Assets](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44202) | 新文章 | 瞭解當您使用`diff.json`將自訂`damAssetLucene`索引移轉至簡化的索引管理後，處於處理狀態的資產未在AEM Assets中以純全文檢索搜尋傳回時問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中驗證Dynamic Media OpenAPI的智慧型裁切權利](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44841) | 新文章 | 瞭解當您需要確認您的Dynamic Media授權套件是否透過AEM中的Dynamic Media OpenAPI包含智慧型裁切時，此問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager [!UICONTROL 環境資訊]資料表](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46640)中未顯示Dynamic Media with OpenAPI | 新文章 | 瞭解具有OpenAPI的Dynamic Media啟用後未出現在Cloud Manager環境資訊表或AEM執行個體總覽中的問題解決方案，即使功能可用且正常運作。 |
| 2026 年 11 月 | [AEM Dynamic Media中的模糊或畫素化影像](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44223) | 新文章 | 瞭解當透過AEM Dynamic Media URL存取的影像模糊或畫素化，而當您要求的大小大於回覆影像大小限制或遠低於原始大小時，品質降低時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM雲端站台：因為缺少許可權，所以無法新增 [!DNL SendGrid] SMTP的進階網路設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44608) | 新文章 | 瞭解當您無法在AEM Cloud Sites中為輸出[!DNL SendGrid] SMTP （例如連線埠587上的`smtp.sendgrid.net`）新增進階網路設定時，此問題的解決方案，這會阻止電子郵件功能。 |
| 2026 年 11 月 | [[!UICONTROL CDN效能]量度未在Adobe Experience Manager Cloud Manager中更新](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44537) | 新文章 | 瞭解當AEM Cloud Manager中的[!UICONTROL CDN效能]區段未更新，且其[!UICONTROL 上次更新]日期在幾天內保持不變（即使最近的CDN記錄包含目前的流量）時，問題的解決方案。 |
| 2026 年 11 月 | [疑難排解AEM Cloud Manager Developer Console中的&#x200B;*403禁止的*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45058) | 新文章 | 瞭解當AEM Cloud Manager中的Developer Console驗證流程失敗並顯示訊息（例如&#x200B;*登入失敗*&#x200B;或&#x200B;*無法登入*，且存取傳回403禁止錯誤）時，此問題的解決方案。 |
| 2026 年 11 月 | [解決Cloud Manager中AEM Dispatcher部署期間的&#x200B;*沒有載入的MPM* [!DNL Apache] &#x200B;設定錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44885) | 新文章 | 瞭解透過Cloud Manager部署AEM Dispatcher在[!DNL Apache]啟動期間失敗（使用&#x200B;*AH00534）時問題的解決方案： httpd：設定錯誤：未載入MPM。* 更新Dispatcher設定檔案時發生錯誤。 |
| 2026 年 11 月 | [Cloud Manager管道部署到舊的AMS QA環境，而不是新的LTS環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43590) | 新文章 | 瞭解當您將JDK從11更新為21後觸發的Cloud Manager組建部署至先前的AEM Managed Services QA環境（而非新的LTS QA環境）時，此問題的解決方案。 |
| 2026 年 11 月 | [*驗證碼驗證失敗*&#x200B;個Forms記錄檔錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44692) | 新文章 | 瞭解當&#x200B;*驗證碼驗證失敗*&#x200B;錯誤出現在AEM Forms發佈錯誤記錄檔（例如`/var/log/aem/error.log`）時，即使使用者成功提交表單，問題的解決方案。 |
| 2026 年 11 月 | [檔案附件元件針對AEM Forms不支援的檔案型別顯示一般錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44589) | 新文章 | 瞭解當透過AEM Forms檔案附件元件上傳不受支援的檔案型別時，顯示一般快顯錯誤而不是設定的自訂驗證訊息，同時正確顯示自訂檔案大小訊息時問題的解決方案。 |
| 2026 年 11 月 | Adobe Experience Manager (AEM) LTS SP3[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45706)的[!DNL WebLogic] 平台支援 | 新文章 | 瞭解當您在JEE LTS SP3上執行AEM Forms時，問題的解決方案，而且您需要確認[!DNL WebLogic]是否為支援的應用程式伺服器，以及哪些版本相容。 |
| 2026 年 11 月 | [區域影像在AEM Edge Delivery Services中顯示時以畫素化顯示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44469) | 新文章 | 瞭解即使打算發佈高解析度資產，當區段影像以畫素化方式顯示在AEM Edge Delivery Services店面時問題的解決方案。 |
| 2026 年 11 月 | [在AEM Sites階層連結v2](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44591)中防止不可轉譯的主題標題頁面顯示為連結 | 新文章 | 瞭解當AEM Sites中的階層連結v2顯示從AEM Guides產生之主題標題頁面的可點按連結，並選取它們導致空白頁面和後端錯誤時，問題的解決方案。 |
| 2026 年 11 月 | 中繼環境不支援[AEM Sites Optimizer設定部署](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44602) | 新文章 | 瞭解AEM Sites Optimizer設定在開發環境中成功部署，但未部署至中繼環境（沒有錯誤訊息）時問題的解決方案。 |
| 2026 年 11 月 | [解決Adobe Experience Manager中的嚴重Lucene索引健康問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44243) | 新文章 | 瞭解當AEM Sites Author中的操作儀表板健全狀態報告顯示非同步索引的關鍵狀態，並且`async`和`fulltext-async`索引通道都失敗時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM Omnisearch中啟用內容片段和模型篩選器](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44384) | 新文章 | 瞭解當AEM 6.5 Assets主控台中的Omnisearch不顯示內容片段或內容片段模型的篩選器，並且您不容易將結果縮小到特定模型時問題的解決方案。 |
| 2026 年 11 月 | [AEM預覽發佈工作流程在LTS升級後失敗，因為復寫代理程式名稱不符](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45731) | 新文章 | 瞭解當AEM LTS中的預覽發佈工作流程在LTS升級後沒有將內容復寫到預覽環境，並且發佈者記錄中未顯示任何專案時，問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5 LTS：在生產就緒模式中精簡和Gzip設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44365) | 新文章 | 瞭解當您需要確認當Adobe 6.5 LTS以生產就緒模式（`nosamplecontent`執行模式）安裝時，AEM HTML Library Manager的Minify和Gzip設定是否已自動啟用時問題的解決方案。 |
| 2026 年 11 月 | [AEM Forms LTS 6.6：表單資料模型`GET`服務中的&#x200B;*SerializationException InvalidClassException*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44971) | 新文章 | 瞭解在[!DNL OpenJDK] 21.0.10上的AEM Forms LTS 6.6表單資料模型中，使用`GET`服務擷取資料時，因為&#x200B;*SerializationException*&#x200B;和&#x200B;*InvalidClassException*&#x200B;失敗問題的解決方案。 |
| 2026 年 11 月 | 在AEM LTS環境中[PDF產生失敗，並產生&#x200B;*IllegalAccessException*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48593) | 新文章 | 瞭解當透過AEM API的PDF產生請求在具有&#x200B;*HTTP 500內部伺服器錯誤*&#x200B;的AEM Forms LTS環境中失敗，且記錄檔包含`com.sun.org.apache.xerces.internal.jaxp`的[!DNL Java] *IllegalAccessException*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Developer Console存取限制與許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44377) | 新文章 | 瞭解當您在AEM as a Cloud Service中收到有關Developer Console存取限制變更的通知時，以及需要知道AEM使用者或AEM管理員產品設定檔成員是否保留存取權時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：不支援作者主機名稱的自訂CNAME記錄](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44787) | 新文章 | 瞭解當嘗試在AEM as a Cloud Service中為Adobe布建的作者主機名稱新增或更新CNAME記錄或DNS委派不受支援，並且無法套用自訂網域對應到它們時，問題的解決方案。 |
| 2026 年 11 月 | [解決由AssetShare查詢效率不高所造成的AEM發佈中斷問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44891) | 新文章 | 瞭解當AEM發佈環境變得無法使用、監視工具報告&#x200B;*偵測到不含索引的查詢*&#x200B;警報，以及AssetShare搜尋查詢在多個DAM路徑中執行UNION搜尋時，此問題的解決方案。 |
| 2026 年 11 月 | [Dispatcher虛擬主機組態中的非預期重新導向](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44706) | 新文章 | 瞭解存取AEM as a Cloud Service發佈URL時，在將瀏覽器一致地重新導向至其他網域的登入頁面或首頁後，提供任何AEM內容時問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service中的無副檔名頁面URL傳回404](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44767) | 新文章 | 瞭解當特定內容路徑下的無擴充功能URL在AEM as a Cloud Service Publisher執行個體上傳回&#x200B;*HTTP 404*，而相同頁面可透過附加`.html`進行存取時，此問題的解決方案。 |
| 2026 年 11 月 | [正在還原自訂AEM核心影像元件v3對話方塊中的中斷點製作](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44770) | 新文章 | 瞭解當自訂AEM核心影像元件v3對話方塊中的中斷點和影像製作在整合、測試或生產環境中無法運作，以及中斷點值在開發環境運作時未填入時，此問題的解決方案。 |
| 2026 年 11 月 | [Cloud Manager [!UICONTROL 建置影像]步驟因 [!DNL Debian Bullseye] EOL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44698)而失敗 | 新文章 | 瞭解當Cloud Manager非生產管道在[!UICONTROL 建置影像]步驟期間失敗，並出現有關過期[!DNL Debian Bullseye]安全性存放庫中繼資料的錯誤，且命令傳回退出代碼100時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中重新命名資產後[更新Dynamic Media傳遞URL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-47903) | 新文章 | 瞭解當您重新命名已同步化或發佈至Dynamic Media的資產後，AEM as a Cloud Service中的Dynamic Media傳送URL更新時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets： `DM_DELIVERY_HOST`變數未套用至自訂實作中的Dynamic Media URL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44646) | 新文章 | 瞭解自訂AEM Assets實作中的Dynamic Media傳遞URL在您設定`DM_DELIVERY_HOST`後繼續使用預設主機名稱時問題的解決方案。 |
| 2026 年 11 月 | [要求暫停升級超過7天](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44686) | 新文章 | 瞭解當您需要暫停AEM as a Cloud Service自動更新超過7天，但自助服務工具允許最多暫停7天時，此問題的解決方案。 |
| 2026 年 11 月 | [為Adobe Experience Manager Edge Delivery Services啟用和疑難排解RUM儀表板](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45583) | 新文章 | 瞭解當您在AEM Edge Delivery Services網域下啟用RUM和部署頁面後，預期的URL未出現在真實使用者監控(RUM)儀表板上的問題的解決方案。 |
| 2026 年 11 月 | [使用Adobe Experience Manager中的Web主控台更新OSGi設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45587) | 新文章 | 瞭解當您需要變更AEM製作或發佈環境中套件組合的OSGi設定屬性以解決功能或資產相關問題時，該問題的解決方案。 |
| 2026 年 11 月 | [Dynamic Media OpenAPI設定需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44628) | 新文章 | 瞭解當您不確定是否需要舊版Scene7憑證或舊版Dynamic Media Cloud Service設定來整合AEM as a Cloud Service中的Dynamic Media與OpenAPI，以及設定遺失電子郵件和密碼憑證的提示時，這個問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44555)中具有長路徑的資產發生&#x200B;*標頭溢位*&#x200B;錯誤 | 新文章 | 瞭解當存取在AEM as a Cloud Service生產環境中具有長或複雜路徑的DAM資產時傳回&#x200B;*標題溢位錯誤(HTTP 503)*，而相同的URL在非生產環境中運作時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：對同盟使用者強制執行單一併行作者工作階段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44599) | 新文章 | 瞭解當貴組織要求每個同盟AEM as a Cloud Service作者帳戶只能有一個作用中工作階段，且從其他瀏覽器或裝置登入時必須將先前的工作階段失效或遭到封鎖時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：部署後因設定衝突而遺失`workflow-user`許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44683) | 新文章 | 瞭解當AEM as a Cloud Service中的`workflow-user`帳戶在每次部署後遺失所有指派的許可權，且應用程式工作流程失敗時，該問題的解決方案。 |
| 2026 年 11 月 | [解決無限制的QueryBuilder查詢和Lucene索引排序的AEM發佈多載問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45201) | 新文章 | 瞭解AEM as a Cloud Service發佈層級發生高嚴重度多載、增加JVM記憶體回收活動、`AdaptiveRateLimitFilter`次拒絕，以及整備和即時偵測失敗時，此問題的解決方案。 |
| 2026 年 11 月 | 由於 [!DNL Webpack] 和`@types/node` [!DNL TypeScript] 錯誤，[AEM Cloud Service管道建置失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53053) | 新文章 | 瞭解當AEM as a Cloud Service中的Cloud Manager管道在[!UICONTROL 建置和單位測試]階段失敗，且[!DNL Webpack]報告`node_modules/@types/node/ffi.d.ts`中的多個[!DNL TypeScript]語法錯誤時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service中排程的匯入工具工作期間，發生存放庫無法使用的錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44521) | 新文章 | 瞭解當AEM as a Cloud Service中排程的自訂匯入工具工作間歇性地報告&#x200B;*org.apache.sling.api.resource.LoginException：存放庫無法使用*，且工作執行中只有一些記錄失敗時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM Cloud Manager中解決OSGi和前端相依性建置失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44534) | 新文章 | 瞭解當建置在本機和其他CI工具中成功，但在[!DNL Maven]建置階段期間於AEM Cloud Manager中失敗，且有OSGi相依性分析器錯誤（關於未匯出的所需套件）時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中更新復原後[非預期的內容發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44546) | 新文章 | 瞭解當過期或先前未發佈的內容（例如已刪除的內容片段或標籤）在AEM as a Cloud Service中的更新復原後重新出現在即時網站上時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43886)中設定OSGi不可變性和替代專案 | 新文章 | 瞭解當AEM as a Cloud Service中的OSGi設定在執行階段不可變，且您無法透過`/system/console/configMgr`更新值（如同內部部署AEM 6.5）時的問題解決方案。 |
| 2026 年 11 月 | [刪除AEM as a Cloud Service中未使用的生產和測試環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44427) | 新文章 | 瞭解當您無法在其他AEM as a Cloud Service方案中建立新生產環境，因為已達到環境配額，並且存在未使用的生產或中繼環境時，問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service中的作者側面板顯示空白或灰色](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44435) | 新文章 | 瞭解當AEM as a Cloud Service作者端面板在編輯模式中間歇性地顯示空白或灰色，且製作選項（例如[!UICONTROL 元件]、[!UICONTROL Assets]和[!UICONTROL 內容樹狀結構]）未顯示時，問題的解決方案。 |
| 2026 年 11 月 | [Web層Dispatcher部署失敗，因為AEM as a Cloud Service中遺失變數檔案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44448) | 新文章 | 瞭解當Cloud Manager中的Web層Dispatcher部署失敗時問題的解決方案，因為[!DNL Apache]無法在`/etc/httpd/conf.d/variables`中沒有必要的`ams_*.vars`檔案的情況下啟動。 |
| 2026 年 11 月 | [左側面板在Adobe Experience Manager頁面編輯器中不可見](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44478) | 新文章 | 瞭解AEM頁面編輯器中缺少左側面板，且在編輯頁面時無法從左側面板存取元件或選項時問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中使用Adobe Commerce API [間歇性&#x200B;*SocketTimeoutException*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43968) | 新文章 | 瞭解當AEM as a Cloud Service在呼叫生產環境中產品資料的Adobe Commerce GraphQL API時斷斷續續收到&#x200B;*SocketTimeoutException*&#x200B;個錯誤，且逾時請求未送達Commerce應用程式時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service中建立套件時發生[間斷406錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44338) | 新文章 | 瞭解當您在AEM as a Cloud Service作者中的封裝管理員中建立封裝，且封裝管理員和網站URL在幾分鐘內傳回406錯誤時，發生&#x200B;*HTTP 406*&#x200B;錯誤的問題解決方案。 |
| 2026 年 11 月 | [減少AEM as a Cloud Service中CDN流量篩選器規則的電子郵件警示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44342) | 新文章 | 瞭解當您在短時間內收到針對設定了`alert: true`的同一AEM as a Cloud Service CDN流量篩選規則的多個電子郵件警示時，該問題的解決方案。 |
| 2026 年 11 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44349)中進行生產部署期間，[!UICONTROL 發佈頁面]選項無法使用 | 新文章 | 瞭解當具有必要許可權的作者在AEM as a Cloud Service生產部署期間看不到[!UICONTROL 發佈頁面]選項，並且只有[!UICONTROL 開始工作流程]可用時，問題的解決方案。 |
| 2026 年 11 月 | [沒有跨語言複製頁面選擇的選項](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44388) | 新文章 | 瞭解當您為多種語言建立AEM翻譯專案時，由於沒有複製頁面選擇的選項，必須手動將非連續頁面新增到每個語言特定的翻譯工作時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Content Hub中顯示的資產比DAM中核准的資產少](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44263) | 新文章 | 瞭解當AEM Content Hub顯示的資產明顯少於AEM as a Cloud Service DAM中標籤為核准的數量，並且沒有錯誤訊息時，該問題的解決方案。 |
| 2026 年 11 月 | [疑難排解AEM Assets中的標籤建立和搜尋問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44307) | 新文章 | 瞭解無法在AEM Assets介面中建立或儲存標籤、未出現在UI中，或未在資產搜尋結果中傳回（無特定錯誤訊息）時，該問題的解決方案。 |
| 2026 年 11 月 | [在AEM Assets中有特殊字元的資料夾名稱共用連結影像預覽失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44314) | 新文章 | 瞭解當具有特殊字元（例如`&`或`#`）的資產檢視資料夾的AEM Assets共用連結中，以及按兩下影像重新導向至AEM登入頁面時，影像預覽失敗問題的解決方案。 |
| 2026 年 11 月 | 未針對Adobe Experience Manager中的已上傳資產觸發[動態媒體重新上傳工作流程](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44423) | 新文章 | 瞭解當「動態媒體重新上傳」工作流程未觸發新上傳或移動的AEM資產，且`scene7FileStatus`屬性遺失或未更新時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager合作夥伴沙箱環境中要求存取權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43218) | 新文章 | 瞭解當您需要請求存取AEM合作夥伴沙箱環境時，此問題的解決方案；此環境與標準生產環境分開管理。 |
| 2026 年 11 月 | [在重新品牌化之後，更新Adobe Exchange清單上的公司名稱和品牌化](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44403) | 新文章 | 瞭解當您的Adobe Exchange清單在重新品牌後顯示過時的公司資訊，以及某些發佈者或合作夥伴設定檔欄位在發佈後無法在Exchange入口網站中編輯時問題的解決方案。 |
| 2026 年 11 月 | 在瀏覽器深色模式中[通用編輯器內容選擇器可見性問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45695) | 新文章 | 瞭解當Universal Editor內容選擇器中的導覽窗格內容在啟用瀏覽器深色模式的情況下可見性不佳，而AEM Cloud Manager深色主題正確顯示時，問題的解決方案。 |
| 2026 年 11 月 | [Adobe Experience Manager：在[深入分析]儀表板中看不到儲存空間使用量](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50091) | 新文章 | 瞭解當AEM Insights儀表板中看不到儲存空間使用量資料，且需要手動報告或支援請求才能取得該資料時，該問題的解決方案。 |
| 2026 年 11 月 | [在AEM Content Hub搜尋結果中無法調整縮圖大小](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-52770) | 新文章 | 瞭解當AEM Content Hub搜尋結果中的縮圖看起來太大，這會限制畫面上可見的資產數量時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM中的發佈和預覽環境中安裝[廠商套件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43707) | 新文章 | 瞭解當您需要在AEM as a Cloud Service預覽或發佈中讓廠商提供的功能或套件內容可用，並判斷套件是否包含程式碼、內容或兩者時，問題的解決方案。 |
| 2026 年 11 月 | 在AEM中連續報告之間有[BPO分數變更](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43902) | 新文章 | 瞭解當AEM BPO分數在連續報告之間大幅變更，即使環境沒有重大手動變更時，問題的解決方案。 |
| 2026 年 11 月 | Lucene索引移轉期間，[AEM as a Cloud Service部署在`diff.json`中的標準分析器失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44112) | 新文章 | 瞭解將AEM as a Cloud Service自訂Oak Lucene索引移轉至簡化的索引管理，且`diff.json`包含標準分析器區塊後，在[!UICONTROL 更新索引]步驟期間部署失敗的問題解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service環境無法使用，因為 [!DNL MongoDB] 延遲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44116) | 新文章 | 瞭解當AEM as a Cloud Service作者環境傳回&#x200B;*500*&#x200B;錯誤、建置管道花費異常長的時間，以及由於存放庫初始化超過健康情況檢查寬限期，Author pod重複重新啟動時，問題的解決方案。 |
| 2026 年 11 月 | [擷取Adobe Experience Manager as a Cloud Service的使用者上次登入日期](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44174) | 新文章 | 瞭解IAM重新認證需要AEM as a Cloud Service的使用者上次登入資訊，且Adobe使用者管理API (UMAPI)未公開上次登入時間戳記時問題的解決方案。 |
| 2026 年 11 月 | [[!UICONTROL 已修改的主題]快顯視窗會在AEM as a Cloud Service中顯示服務帳戶](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44197) | 新文章 | 瞭解當AEM as a Cloud Service中的[!UICONTROL 已修改主題]快顯視窗將服務帳戶顯示為DITA主題的修飾元時，而非進行變更的人員，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service設定管道在長時間逾時後失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44098) | 新文章 | 瞭解當AEM as a Cloud Service設定管道花費超過兩個小時且發生一般錯誤而失敗時（即使驗證和建置步驟已成功完成），該問題的解決方案。 |
| 2026 年 11 月 | [發佈執行個體已關閉且無法存取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44171) | 新文章 | 瞭解當內部部署或AEM Managed Services發佈執行個體關閉，且使用者無法透過執行個體URL存取發佈的內容或服務時，此問題的解決方案。 |
| 2026 年 11 月 | 由於大量匯入或服務事件期間未完成的Dynamic Media同步處理，[Assets卡在`PROCESSING`狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45040) | 新文章 | 瞭解當部分資產在大量匯入或服務事件期間未完成Dynamic Media同步、維持在`PROCESSING`狀態，以及設定的後續處理工作流程未啟動時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets：使用[!UICONTROL 回覆]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45733)後，必要的單一選取下拉式清單驗證錯誤仍然存在 | 新文章 | 瞭解當您清除AEM Assets中繼資料中必要的單一選取下拉式欄位時，使用[!UICONTROL 回覆]和&#x200B;*請填寫此欄位時問題的解決方案。* 驗證錯誤仍然存在，因此無法儲存表單。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中設定批次工作失敗警示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45544) | 新文章 | 瞭解當AEM Assets批次任務（例如資產上傳或工作流程執行）在沒有通知的情況下失敗，並且僅通過手動檢查或日誌審查發現失敗時，該問題的解決方案。 |
| 2026 年 11 月 | [智慧型裁切轉譯無法在AEM Assets Brand Portal中處理](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48262) | 新文章 | 瞭解針對上傳至AEM Assets Brand Portal的影像資產未產生智慧型裁切轉譯，且資產仍未處理的問題，解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中緩慢載入影像和低解析度預覽](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45554) | 新文章 | 瞭解當AEM Assets中的影像載入緩慢，或只對所有影像檔案型別顯示低解析度、模糊的預覽時，問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets： Assets檢視中間歇性地遺失Stage標籤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46272) | 新文章 | 瞭解當AEM Assets檢視中的[!UICONTROL Stage]標籤斷斷續續遺失（沒有一致的模式）時，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中疑難排解DAM整合的間歇性錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44179) | 新文章 | 瞭解當AEM中DAM整合期間的間歇性錯誤在不同時間影響不同帳戶，且並不一定顯示特定錯誤訊息時，該問題的解決方案。 |
| 2026 年 11 月 | [在AEM Assets中疑難排解Premium Adobe Stock授權錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44191) | 新文章 | 瞭解當您在AEM Assets介面中授權或下載高級Adobe Stock影像，且該影像無法儲存至預期DAM資料夾時，該問題發生的解決方案。 |
| 2026 年 11 月 | 從Adobe移轉至僅限Assets的合約時，[AEM Sites App Builder權益](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44389) | 新文章 | 瞭解當您的組織從AEM Sites和AEM Assets轉換為僅限AEM Assets的合約時，此問題的解決方案，並且您需要知道Adobe App Builder權益是否仍包含在內。 |
| 2026 年 11 月 | [AEM as a Cloud Service：由於安裝程式鎖定，部署後遺失內容片段模型變更](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49289) | 新文章 | 瞭解當Cloud Manager管道成功完成，但目標AEM as a Cloud Service環境中缺少內容片段模型變更時問題的解決方案。 |
| 2026 年 11 月 | [AEM發佈：在Cloud Manager部署後解決使用者端程式庫套件404錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44539) | 新文章 | 瞭解當使用者端程式庫套件組合在Cloud Manager部署後，在AEM Publish上傳回&#x200B;*404*&#x200B;錯誤，網站元件無法轉譯，且在您清除Dispatcher和外部快取後，問題仍然存在，此問題解決方案。 |
| 2026 年 11 月 | [AEM Cloud Service生產管道在部署前取消](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46088) | 新文章 | 瞭解當AEM Cloud Service生產管道執行在建置階段後、部署開始之前自動取消，並且沒有記錄任何步驟級失敗時問題的解決方案。 |
| 2026 年 11 月 | [[!DNL Java] 11在AEM as a Cloud Service中執行階段和Cloud Manager組建相容性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43890) | 新文章 | 瞭解當您需要知道本機AEM SDK組建和Cloud Manager管道是否立即棄用[!DNL Java] 11時，以及當您移轉至較新的[!DNL Java]版本時，哪些功能會先失去支援時，此問題的解決方案。 |
| 2026 年 11 月 | [針對Edge Delivery Services的網站布建失敗進行疑難排解，在AEM中自備Git](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44232) | 新文章 | 瞭解在Cloud Manager中使用Bring Your Own Git為Edge Delivery Services建立網站失敗，且&#x200B;*網站建立失敗時問題的解決方案。 請再試一次。* 網站保持在&#x200B;*建立*&#x200B;狀態之後發生錯誤，Sidekick無法探索新網站。 |
| 2026 年 11 月 | [AEM Sites language-masters資料夾中遺失或刪除的頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45129) | 新文章 | 瞭解在AEM Sites中的`language-masters`資料夾下缺少頁面，而您需要判斷該頁面是被刪除、移動還是受其他動作影響時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM Cloud Sites中停用子頁面後，清理空白的父資料夾](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44727) | 新文章 | 瞭解當未發佈子頁面的父資料夾以空白`cq:Page`殼層形式保留在AEM Cloud Sites發佈環境中，而沒有`jcr:content`或子頁面時，問題的解決方案。 |
| 2026 年 11 月 | [在Edge Delivery Services中控制影像格式傳遞](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44069) | 新文章 | 瞭解當您出於相容性或整合原因，需要控制透過AEM Edge Delivery Services傳送的影像是以WebP或JPEG格式呈現時，該問題的解決方案。 |
| 2026 年 11 月 | [Adobe Journey Optimizer和Adobe Experience Manager中的內容警告器篩選邏輯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-52725) | 新文章 | 瞭解當Adobe Journey Optimizer中AEM內容片段的Content Advisor標籤篩選器依預設透過`OR`邏輯與唯讀篩選器（例如`status:published`）結合時的問題解決方案。 |
| 2026 年 11 月 | [本機AEM SDK中無法使用以微服務為基礎的HTML5發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44791) | 新文章 | 瞭解當您無法從AEM Guides的本機HTML SDK執行個體使用微服務型AEM as a Cloud Service5發佈，而需要設定本機HTML5發佈時，此問題的解決方案。 |
| 2026 年 11 月 | [在本機AEM Guides環境中啟用輸出預設集作為範本](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44623) | 新文章 | 瞭解當本機安裝AEM Guides後，UI中無法使用輸出預設集作為範本功能，而相同版本的其他功能如預期般運作時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Guides：自訂CSS隱藏的AI助理結果面板](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44450) | 新文章 | 瞭解當AEM Guides AI Assistant結果面板無法控制地展開並在產生簡短說明後持續捲動且底部控制面板未顯示時的問題解決方案。 |
| 2026 年 11 月 | [PDF範本和CSS未套用至AEM Guides中的單一主題匯出](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44312) | 新文章 | 瞭解當AEM Guides中的單主題PDF匯出不包含預期的範本和CSS樣式，而完整指南或地圖PDF匯出套用預期的格式時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Agentic Translation OAuth 2.0使用者端認證和自訂端點支援](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53785) | 新文章 | 瞭解當您計畫透過公司API閘道將AEM Agentic Translation連線至外部LLM提供者時，這個問題的解決方案，並需要知道其是否支援OAuth 2.0使用者端憑證和自訂端點。 |
| 2026 年 11 月 | [在AEM Edge Delivery Services產品詳細資料頁面的初始HTML中產生Dynamic JSON-LD](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53771) | 新文章 | 瞭解當AEM Edge Delivery Services中的產品詳細資料頁面在初始HTML回應後透過使用者端[!DNL JavaScript]產生結構化資料結構描述，而您在初始HTML中需要動態JSON-LD時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM i18n字典區分大小寫與金鑰處理](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53826) | 新文章 | 瞭解AEM i18n字典僅將大小寫不同的單字（如`Previous`和`previous`）視為需要個別翻譯的個別索引鍵時，問題的解決方案。 |
| 2026 年 11 月 | 在AEM 6.5 LTS中DAM更新資產失敗時，[Assets仍在[!UICONTROL 處理中]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46474) | 新文章 | 瞭解當上傳至AEM 6.5 LTS SP2 DAM的資產仍然處於[!UICONTROL 處理]狀態、DAM更新資產工作流程失敗且工作流程模型包含產品資產上傳步驟時，此問題的解決方案。 |
| 2026 年 11 月 | 在AEM Forms中處理ExportData工作流程失敗的[錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45119) | 新文章 | 瞭解當AEM Forms工作流程在`FormDataIntegration (ExportData)`步驟失敗，記錄顯示不帶例外詳細資料的&#x200B;*設定失敗結果*&#x200B;值，以及同時上傳多個PDF時問題重新產生的解決方案。 |
| 2026 年 11 月 | [驗證AEM as a Cloud Service中的專用輸出IP設定和輸出路由](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44861) | 新文章 | 瞭解當您需要確認指派給您的AEM as a Cloud Service方案的專用輸出IP，並確認傳出流量在開發、中繼和生產環境中使用它時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM as a Cloud Service上啟用AEM Edge功能、KV存放區和密碼存放區](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44776) | 新文章 | 瞭解當您需要為AEM as a Cloud Service環境啟用AEM Edge函式、KV Store和Secret Store，而且部署的邊緣函式必須透過其預期的端點存取時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM LTS升級並移轉至 [!DNL Java] 21](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43989)後未反映的程式碼變更 | 新文章 | 瞭解在升級和移轉至[!DNL Java] 21後（甚至在成功建置後），已部署的AEM LTS組建未反映最近的程式碼變更，且管道會根據`.cloudmanager/java-version`檔案鎖定AEM 6.5時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service： [!UICONTROL 公司]和[!UICONTROL 屬性]欄位在Adobe啟動設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44247)中空白 | 新文章 | 瞭解當AEM as a Cloud Service中Adobe Launch設定的[!UICONTROL 公司]和[!UICONTROL 屬性]欄位在儲存後出現空白或重設，且Analytics資料庫未載入時，問題的解決方案。 |
| 2026 年 11 月 | [AEM目標元件在AEP Web SDK整合中顯示為空白](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45176) | 新文章 | 瞭解當使用AEM 6.5 LTS編寫的目標內容沒有在使用AEP Web SDK的網站上呈現，且目標區域在作者預覽和發佈傳送中顯示空白，沒有預設體驗遞補時，問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5： [!UICONTROL 自訂作者群組看不到]開始工作流程選項](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53808) | 新文章 | 瞭解當AEM 6.5 LTS中的自訂作者群組無法看到體驗片段上的[!UICONTROL 開始工作流程]選項時（即使他們具有`/content`、`/conf`和`/var`的許可權），問題的解決方案。 |
| 2026 年 11 月 | [Adobe Experience Manager：同事功能定價與成本條件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53801) | 新文章 | 瞭解11月16日之後，為所有使用者啟用AEM中的同事功能時問題的解決方案，並需要說明使用此功能是否會產生額外費用。 |
| 2026 年 11 月 | [AEM as a Cloud Service：由於權益，網站內容管理API範圍遺失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46092) | 新文章 | 瞭解當您設定AEM as a Cloud Service API整合，而且只顯示布建產品（例如Assets）的API時，網站內容管理API及其頁面層級範圍無法供選擇時，此問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Assets中啟用多專案搜尋](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46096) | 新文章 | 瞭解AEM Assets搜尋一次僅支援一個產品樣式或檔案名稱，而且沒有內建選項可一次搜尋多個字詞時問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets：正在擷取從ZIP檔案擷取的資產的初始使用者](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46098) | 新文章 | 瞭解當透過AEM Assets中的預設ZIP擷取工作流程從ZIP檔案擷取的資產已將`jcr:createdBy`設定為服務使用者，而不是上傳檔案的使用者時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM：使用者無法使用[!UICONTROL 使用Adobe]驗證登入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46110)登入 | 新文章 | 瞭解當透過[!UICONTROL 使用Adobe登入]選項登入AEM時，所有帳戶都一致失敗，並封鎖開發和QA活動時問題的解決方案。 |
| 2026 年 11 月 | [回應AEM as a Cloud Service生產環境問題通知](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46115) | 新文章 | 瞭解當自動通知提醒您AEM as a Cloud Service生產環境具有問題時，即使問題為暫時性或已經解決，並且您已計畫生產部署，問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager Dynamic Media中產生資產使用和清查報告](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45804) | 新文章 | 瞭解當業務使用者需要詳細的資產使用情況報告和其AEM Dynamic Media租使用者的完整資產清查以進行資產管理和調解時，該問題的解決方案。 |
| 2026 年 11 月 | 在程式化轉出期間自動發佈[非預期的即時副本](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45145) | 新文章 | 瞭解當AEM 6.5.2中的即時副本頁面在程式化轉出後立即發佈，而Blueprint頁面保持未發佈狀態，且轉出設定包含啟動動作時，該問題的解決方案。 |
| 2026 年 11 月 | [如何減少Adobe Experience Manager (AEM)內部部署中的資料存放區大小](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46031) | 新文章 | 瞭解當內部部署AEM中的DataStore目錄在Lucene索引重新索引或索引修復後沒有減小以及高磁碟使用率持續存在時的問題的解決方案。 |
| 2026 年 11 月 | [解決AEM作者對發佈復寫期間的&#x200B;*HTTP 403已禁止*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46034) | 新文章 | 瞭解復寫代理程式測試或復寫嘗試失敗，且AEM發佈執行個體傳回`/bin/receive`端點的&#x200B;*HTTP 403 Forbidden*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service工作佇列和執行緒集區組態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46039) | 新文章 | 瞭解當您需要瞭解每個AEM as a Cloud Service環境的工作佇列和對話串池設定值時，以及您是否可以在何處變更這些值，這個問題的解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager as a Cloud Service中記錄保留和版本記錄清除](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46051) | 新文章 | 瞭解當稽核或合規性審查需要有關AEM as a Cloud Service管理員和存取記錄的儲存位置、其保留期以及如何擷取它們的詳細資訊時，問題的解決方案。 |
| 2026 年 11 月 | [驗證AEM as a Cloud Service中非Adobe管理端點的安全性弱點報告](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46052) | 新文章 | 瞭解當安全性弱點報告在被認為與您的AEM as a Cloud Service環境相關聯的端點上識別發現（例如SSH或[!DNL OpenSSH]漏洞），並要求確認端點擁有權時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets：從 [!DNL Windows] 上傳資料夾時缺少檔案和壓縮的檔案名稱（路徑很長）](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46054) | 新文章 | 瞭解當從[!DNL Windows]上傳到AEM Assets的資料夾中無訊息地缺少長路徑的檔案，或當您個別上傳檔案時，其檔案名稱顯示為壓縮時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM 6.5.21： Service Pack降級後重複的內容片段欄位](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53845) | 新文章 | 瞭解當每個內容片段中的每個欄位在服務套件降級後在內部部署AEM 6.5.21生產製作執行個體中出現兩次，並且只儲存第二個復本中的編輯時，問題的解決方案。 |
| 2026 年 11 月 | [在AEM Managed Services部署期間解決&#x200B;*504閘道逾時*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46057) | 新文章 | 瞭解當一般使用者在AEM Managed Services 6.5 LTS發行部署期間和之後載入頁面時看到&#x200B;*504閘道逾時*&#x200B;錯誤，以及自動化頁面抓取大幅減緩時，此問題的解決方案。 |
| 2026 年 11 月 | [AEM Guides編輯器：透過階層連結刪除屬性元素會留下空白元素](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46061) | 新文章 | 瞭解當透過新AEM Guides編輯器中的階層連結選單刪除屬性元素時，僅清除其值，並在XML結構中保留空白元素的問題解決方案。 |
| 2026 年 11 月 | [在Adobe Experience Manager中要求歷史尖峰效能資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46063) | 新文章 | 瞭解當您需要在即將到來的尖峰期間之前，針對每個AEM執行個體的容量規劃和監控臨界值，使用歷史CPU和記憶體使用率資料時，該問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets：版本更新需要與原始資產相同的檔案型別](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46065) | 新文章 | 瞭解AEM Assets檢視中的[!UICONTROL 版本]索引標籤可讓您在上傳新版本時，僅選取副檔名與原始資產相同的檔案，此問題的解決方案。 |
| 2026 年 11 月 | AEM LTS移轉和Cloud Manager部署後[體驗片段未顯示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46069) | 新文章 | 瞭解將內容從AEM 6.5移轉到AEM LTS，並透過Cloud Manager部署程式碼變更後，部分體驗片段未顯示在已發佈頁面上的問題解決方案。 |
| 2026 年 11 月 | [AEM Guides：上傳大於2 GB的HTML5輸出ZIP檔案失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46074) | 新文章 | 瞭解當上傳大於2 GB的AEM Guides HTML5輸出ZIP檔案至輸出目錄失敗並出現&#x200B;*發佈失敗：上傳失敗。* 錯誤，較小的檔案上傳成功。 |
| 2026 年 11 月 | [如何驗證AEM內部部署中的遠端驗證已停用](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46078) | 新文章 | 瞭解當您的組織需要確保向Adobe報告作用中AEM執行個體數量的遠端驗證功能在內部部署環境中保持停用時問題的解決方案。 |
| 2026 年 11 月 | [AEM Assets API：匯入具有相同來源URL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46085)的資產時發生&#x200B;*DUPLICATE_URLS*&#x200B;錯誤 | 新文章 | 瞭解當批次匯入請求到AEM Assets `/adobe/assets/import/fromUrl` API端點傳回&#x200B;*400個錯誤請求*，錯誤碼為&#x200B;*DUPLICATE_URLS*&#x200B;時，問題的解決方案，因為有兩個或多個檔案參考相同的來源URL。 |
| 2026 年 11 月 | [資料庫初始化失敗，因為遺失 [!DNL SQL Server] 許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45205) | 新文章 | 瞭解當Configuration Manager在具有[!DNL JBoss]的[!DNL Windows Server 2016]上AEM Forms Service Pack 23的資料庫初始化步驟期間失敗，且伺服器記錄檔報告遺失[!DNL SQL Server]許可權（例如`CREATE TABLE`和`CREATE VIEW`）時，該問題的解決方案。 |
| 2026 年 11 月 | 重新開啟時未還原[複合多欄位對話方塊值](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45178) | 新文章 | 瞭解當您重新開啟使用複合多欄位設定的自訂AEM Forms as a Cloud Service最適化表單元件對話方塊時，僅主要欄位值恢復時問題的解決方案。 |
| 2026 年 11 月 | [上傳和顯示含有iXBRL檔案的XHTML](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45167) | 新文章 | 瞭解當您需要上傳具有內嵌XBRL (iXBRL)標籤的XHTML檔案至AEM Assets as a Cloud Service，並在網站上顯示其內容和資產標題時，問題的解決方案。 |
| 2026 年 11 月 | 使用共用的blob存放區移轉AEM內容轉移工具期間找不到&#x200B;[*S3 404*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45177) | 新文章 | 瞭解當AEM內容轉移工具移轉與共用S3或[!DNL Azure] Blob存放區失敗，出現&#x200B;*S3 404 Not Found*&#x200B;錯誤，且記錄檔參考遺失Blob識別碼和&#x200B;*DataStoreException*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [內容片段發佈後GraphQL的持續查詢立即快取失效](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45109) | 新文章 | 瞭解當內部部署AEM 6.5 Dispatcher快取GraphQL持續性查詢回應（例如`/graphql/execute.json/...`）時，且不會在您發佈更新的內容片段後立即失效問題的解決方案。 |
| 2026 年 11 月 | [AEM as a Cloud Service：已排程從S3](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53828)擷取資產 | 新文章 | 瞭解當您移轉週期性資產擷取工作流程（會處理從本機檔案系統的ZIP套件）至AEM as a Cloud Service （不支援本機檔案系統存取）時，此問題的解決方案。 |
| 2026 年 11 月 | [在AEM Assets中重新處理批次資產所花的時間比預期長](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48763) | 新文章 | 瞭解在AEM Assets as a Cloud Service中重新處理資產批次大約需要50分鐘（而不是3到5分鐘）的時間，而且部分批次作業在逾時後失敗，而資產仍在處理中的問題解決方案。 |
| 2026 年 11 月 | 在AEM[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48324)中使用自訂工作流程的DAM資產卡在[!UICONTROL 處理]狀態 | 新文章 | 瞭解當透過內部部署AEM Assets中的自訂工作流程上傳的資產在發佈執行個體上仍為[!UICONTROL 處理]狀態時，而其他資產透過相同工作流程成功處理時，此問題的解決方案。 |
| 2026 年 11 月 | AEM中存在重複的Dynamic Media設定時，[Assets仍保留在前置處理中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46772) | 新文章 | 瞭解當AEM Assets as a Cloud Service中的資產維持在`pre-processing`狀態（即使在重新處理之後），且Dynamic Media [!UICONTROL 一般設定]頁面顯示&#x200B;*無法擷取資料*&#x200B;時，此問題的解決方案。 |
| 2026 年 11 月 | [HTTP *403 Forbidden*&#x200B;和Adobe Experience Manager Cloud Manager沙箱程式中的無限載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44205) | 新文章 | 瞭解當使用者（包括管理員）在存取Cloud Manager沙箱方案時看到無限載入進度環和&#x200B;*403禁止存取*&#x200B;錯誤時，問題的解決方案。 |

### [!DNL Adobe Commerce]影片和支援文章 {#tutorials-commerce}

如需新功能和修正專案，請參閱[[!DNL Adobe Commerce] as a Cloud Service發行說明](https://experienceleague.adobe.com/zh-hant/docs/commerce/cloud-service/release-notes){target="_blank"}或 [!DNL Adobe Commerce] 與 [!DNL Magento Open Source]&#x200B;[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/release/notes/adobe-commerce/overview){target="_blank"}的發行說明。

#### [!DNL Commerce] 最新教學課程

存取 [!DNL Adobe Commerce] 的新教學課程和知識庫支援文章。

* [Adobe  [!DNL Commerce]  服務指南](https://experienceleague.adobe.com/zh-hant/docs/commerce/user-guides/home){target="_blank"}
* [產品可用性](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/release/product-availability){target="_blank"}

在 Experience League 上尋找 [!DNL Adobe Commerce] 的新教學課程。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [導覽：瀏覽商店設定和系統功能表](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/admin/store-configuration-and-system-menu){target="_blank"} | 影片 | 導覽Adobe Commerce中的商店設定和系統選單，其中涵蓋產品網格、篩選、儲存的檢視和全商店設定。 |
| 2026 年 10 月 | [展示：管理客戶](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/customers/customer-groups){target="_blank"} | 影片 | 瞭解Adobe Commerce中的客戶群組如何讓您為特定型別的客戶量身打造定價、稅捐規則、類別可見度和私人銷售。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent總覽](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-overview-technical-video){target="_blank"} | 影片 | 瞭解Adobe Commerce Developer Agent如何將純英文請求轉換為已部署、經過測試的店面功能，從創意到即時測試，無需手動編碼。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent藍圖及開發階段](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-blueprint-and-develop-stages-technical-video){target="_blank"} | 影片 | 瞭解開發人員代理如何將純英文購物車限制規則轉換為已核准的Blueprint，然後產生並自我驗證正在運作的webhook程式碼。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent連線整合](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-connect-integrations-technical-video){target="_blank"} | 影片 | 瞭解在開啟功能之前，如何將開發人員代理程式的程式碼連線到App Builder、您的Adobe Commerce執行個體和GitHub。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent設定和測試](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-configure-and-test-technical-video){target="_blank"} | 影片 | 瞭解如何設定購物車限制規則的商業設定，並在店面測試該規則，而不會變更程式碼或重新部署。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent部署、關聯及安裝](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-deploy-associate-and-install-technical-video){target="_blank"} | 影片 | 瞭解如何部署開發人員代理程式的應用程式，然後將其關聯並安裝在Adobe Commerce管理員中，以啟動新的webhook功能。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent移轉現有代碼](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-migrate-existing-code-technical-video){target="_blank"} | 影片 | 瞭解如何使用移轉評估工具來掃描舊版模組，然後讓開發人員代理程式將其重建為已測試的App Builder擴充功能。 |
| 2026 年 9 月 | [Adobe Commerce Developer Agent結論](https://experienceleague.adobe.com/zh-hant/docs/commerce-learn/tutorials/extensibility/commerce-developer-agent/adobe-commerce-developer-agent-conclusion-technical-video){target="_blank"} | 影片 | Commerce Developer Agent逐步解說的總結，將需求或舊版擴充功能運用到正常運作、經過測試的商店功能，無需手動編碼。 |

#### 新的 [!DNL Commerce] 支援知識庫{#kb-commerce}

Adobe Commerce 的新文章和現有文章的更新。

| 發佈日期 | 名稱 | 類型 | 說明 |
| --------- | -------- | --------- | --------- |
| 2026 年 11 月 | [[!DNL Quality Patches Tool] (QPT)](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/tools/quality-patches-tool/patches-available-in-qpt/patches-available-in-qpt-tool-overview) | 新文章 | 已發佈有關如何套用QPT 1.1.84、QPT 1.1.85和QPT 1.1.86中提供的修補程式的新文章，這些文章可在其各自的章節中找到。 |
| 2026 年 11 月 | [取得網站建立工具和Commerce的輸出IP位址](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-41774) | 新文章 | 瞭解整合網站建立者工具與Adobe Commerce端點時，由於Commerce端點未設定為接受來自工具輸出IP位址的連線，而傳回&#x200B;*端點拒絕*&#x200B;錯誤的問題。 |
| 2026 年 11 月 | [在Adobe CIF Cloud Sites中啟用AEM Cloud附加元件需要Commerce許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44456) | 新文章 | 瞭解在AEM Sites as a Cloud Service的Cloud Manager中無法啟用CIF附加元件、無法使用安裝或啟用該附加元件的選項，或安裝失敗（因為無法取得必要的CIF評分）時，該問題的解決方案。 |

### [!DNL Adobe Target]影片和支援文章 {#tutorials-target}

如需新功能和修正，請參閱[[!DNL Adobe Target] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/target/using/release-notes/release-notes){target="_blank"}。

#### [!DNL Target] 最新教學課程

如需最新內容，請造訪 [!DNL Adobe Target] [教學課程](https://experienceleague.adobe.com/zh-hant/docs/target-learn/tutorials/overview)。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [以設定檔屬性為基礎的建議](https://experienceleague.adobe.com/zh-hant/docs/target-learn/tutorials/recommendations/most-viewed-by-profile-attribute){target="_blank"} | 影片 | 瞭解如何使用Adobe Target的「依設定檔屬性檢視次數最多」功能，提供當地語系化、區段專屬的建議，而非一刀切的人氣清單。 |

### [!DNL Adobe Campaign]影片和支援文章 {#tutorials-campaign}

如需新功能和修正，請參閱[[!DNL Campaign] v8](https://experienceleague.adobe.com/zh-hant/docs/campaign/campaign-v8/releases/release-notes){target="_blank"}、[[!DNL Campaign Classic] v7](https://experienceleague.adobe.com/zh-hant/docs/campaign-classic/using/release-notes/latest-release){target="_blank"}、[[!DNL Campaign] 網頁使用者介面](https://experienceleague.adobe.com/zh-hant/docs/campaign-web/v8/release-notes/release-notes){target="_blank"}和[[!DNL Campaign Standard]](https://experienceleague.adobe.com/zh-hant/docs/campaign-standard/using/release-notes/release-notes){target="_blank"}的發行說明。

#### [!DNL Campaign] 最新教學課程

尋找 Adobe Campaign 的最新教學影片和支援文章。

* 若要尋找教學課程和檔案，請參閱[Campaign檔案和影片教學課程首頁](https://experienceleague.adobe.com/zh-hant/docs/campaign)

<!-- 
| Published | Application | Name | Type | Description |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| August 2025 | Campaign v8 Web User Interface |[Enhance a delivery with dynamic content](https://experienceleague.adobe.com/zh-hant/docs/campaign){target="_blank"} | Video tutorial | Learn how to use the generative AI powered Content Generator to create and enhance the email content, optimizing your email deliveries to better resonate with your audience. |
| August 2025 | Campaign v8 Web User Interface |[Configure JavaScript code activity](https://experienceleague.adobe.com/zh-hant/docs/campaign-web-learn/tutorials/workflows/configure-java-script-code-activity){target="_blank"} | Video tutorial | Learn how to use the JavaScript Code activity in Adobe Campaign Web v8 to enhance your workflows. This tutorial covers both simple and advanced scripting modes. It explains execution settings and error handling. View real-world examples, such as targeting VIP profiles, transforming data, and triggering conditional operations. | 
-->

#### 新的 [!DNL Campaign] 支援知識庫{#kb-campaign}

[!DNL Campaign] 的新文章和現有文章的更新。

| 發佈日期 | 名稱 | 類型 | 說明 |
| --------- | ---- | ---- | ----------- |
| 2026 年 11 月 | 已取消或已停止的傳遞無法存取[映象頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-52534) | 新文章 | 瞭解當Adobe Campaign v8中未顯示某些電子郵件傳送的映象頁面、受影響的傳送具有&#x200B;*已取消*&#x200B;或&#x200B;*已停止*&#x200B;狀態，且轉譯映象頁面所需的傳送資源已無法使用時，此問題的解決方案。 |

### [!DNL Adobe Journey Optimizer]影片和支援文章 {#tutorials-ajo}

如需新功能和修正，請參閱[[!DNL Journey Optimizer] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/whats-new/release-notes){target="_blank"}。

#### [!DNL Journey Optimizer] 最新教學課程

檢視Experience League的最新教學課程和支援文章。

| 發佈日期 | 應用程式 | 名稱 | 類型 | 說明 |
| ---------- | ---------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [使用管道最佳化來觸及他們參與的客戶](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/tutorials/journeys/use-channel-optimization){target="_blank"} | 影片 | 瞭解如何使用動作群組來結合電子郵件、推播和簡訊，然後透過手動優先順序、客戶偏好設定或 AI 參與分數來最佳化頻道選擇。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [使用自然語言建立歷程條件](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/tutorials/journeys/create-journey-conditions-using-natural-language){target="_blank"} | 影片 | 瞭解[!DNL Journey Optimizer] AI如何在不撰寫運算式語言的情況下將純英文提示轉換為歷程條件。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [探索忠誠度挑戰的設定選項](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/loyalty/set-up-loyality/explore-the-configuration-options-for-loyalty-challenges){target="_blank"} | 影片 | 探索支援忠誠度挑戰的設定選項，包括全域設定、報告、獎勵、事件對應、產品詳細目錄和排除。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [設定Android的即時更新](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/tutorials/channels/live-activities/android-live-updates){target="_blank"} | 影片 | 瞭解如何在Journey Optimizer中設定Android即時更新管道，以透過行銷活動和API提供即時、永久的客戶體驗。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [設定熟客資料擷取：連線並對應熟客資料](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/loyalty/set-up-loyality/set-up-loyalty-data-ingestion/connect-and-map-loyalty-data){target="_blank"} | 影片 | 瞭解如何建立HTTP API連線和資料流程，然後將傳入的忠誠度設定檔和事件欄位對應到您在Journey Optimizer Loyalty中的資料集。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [設定忠誠度資料擷取：驗證忠誠度資料並設定績效報表](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/loyalty/set-up-loyality/set-up-loyalty-data-ingestion/verify-loyalty-data-and-configure-performance-reporting){target="_blank"} | 影片 | 瞭解如何在Experience Platform中驗證熟客方案設定檔和事件資料，然後選取資料集並在熟客方案績效設定中優先處理KPI。 |
| 2026 年 10 月 | [!DNL Journey Optimizer] | [設定熟客資料擷取：準備熟客資料結構](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/loyalty/set-up-loyality/set-up-loyalty-data-ingestion/prepare-loyalty-data-structures){target="_blank"} | 影片 | 瞭解如何設定在Experience Platform中接收忠誠度會員和事件資料所需的XDM結構描述和已啟用設定檔的資料集。 |

#### 新的 [!DNL Journey Optimizer] 支援知識庫{#kb-ajo}

[!DNL Journey Optimizer] 的新文章和現有文章的更新。

| 發佈日期 | 名稱 | 類型 | 說明 |
| --------- | ---- | ---- | ----------- |
| 2026 年 11 月 | [使用`metadata.custom`](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-53681)在Journey Optimizer自訂SMS提供者承載中傳遞計算欄位值 | 新文章 | 瞭解當您在Journey Optimizer自訂SMS API認證的提供者裝載中定義額外欄位，並需要透過`metadata.custom`傳遞計算的欄位值時，問題的解決方案。 |


#### [!DNL Journey Optimizer] 的更多資源

* [[!DNL Journey Optimizer] 文件](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/ajo-home){target="_blank"} - [作法影片](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/tutorials/overview){target="_blank"}
* [決策管理文件](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/decisioning/offer-decisioning/get-started-decision/starting-offer-decisioning){target="_blank"} - [作法影片](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-learn/tutorials/decision-capabilities/decision-management/introduction-to-decision-management){target="_blank"} - [最新文件更新](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer/using/whats-new/documentation-updates){target="_blank"}

### [!DNL Adobe Journey Optimizer B2B Edition]影片和支援文章 {#tutorials-ajo-b2b}

如需新功能和修正，請參閱[[!DNL Journey Optimizer B2B Edition] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-b2b/user/release-notes){target="_blank"}。

#### [!DNL Journey Optimizer B2B Edition] 最新教學課程

尋找 Journey Optimizer B2B edition 的學習資源。

* [[!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-b2b){target="_blank"}(全自助)
* [!DNL Journey Optimizer B2B Edition]的[產品文件](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-b2b/user/guide-overview){target="_blank"}
* [!DNL Journey Optimizer B2B Edition]的[影片概觀與教學課程](https://experienceleague.adobe.com/zh-hant/docs/journey-optimizer-b2b-learn/tutorials/overview){target="_blank"}

### [!DNL Adobe Marketo Engage]影片和支援文章 {#tutorials-marketo}

如需新功能和修正，請參閱[[!DNL Marketo Engage] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/release-notes/current){target="_blank"}。

#### [!DNL Marketo] 最新教學課程

針對 Adobe Marketo 發佈的新教學課程。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [電子郵件Designer概觀](https://experienceleague.adobe.com/zh-hant/docs/marketo-learn/tutorials/email-marketing/email-designer-overview){target="_blank"} | 影片 | 進一步瞭解Marketo Engage中的進階電子郵件Designer。 |
| 2026 年 9 月 | [Sales Qualifier概觀](https://experienceleague.adobe.com/zh-hant/docs/sales-qualifier/using/home){target="_blank"} | 影片 | 瞭解Sales Qualifier產品，包括其功能。 |

* [Marketo Engage教學課程](https://experienceleague.adobe.com/zh-hant/docs/marketo-learn/tutorials/overview){target="_blank"} — 瀏覽教學課程庫並充份運用Marketo Engage。

如需最新的產品文件，請參閱 [Marketo 產品文件](https://experienceleague.adobe.com/zh-hant/docs/marketo/using/home){target="_blank"}首頁

<!-- 
#### New [!DNL Marketo] support knowledge base

New articles and updates to existing articles for [!DNL Marketo].

| Published | Name | Type | Description |
| ----------- | ---------- | ---------- | ---------- |
| February 2026 | [Understanding persistent report subscriptions for standard analytics reports](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-29909){target="_blank"} | New article | Learn about the solutions to the issue when Marketo Engage continues sending scheduled subscription emails for standard workspace-level analytics reports even when the report isn't a custom or standalone report. |
-->

### [!DNL Adobe Workfront]影片和支援文章 {#tutorials-workfront}

如需新功能和修正，請參閱[[!DNL Workfront] 產品版本](https://experienceleague.adobe.com/zh-hant/docs/workfront/using/product-announcements/product-releases/product-releases){target="_blank"}或[[!DNL Workfront Fusion] 版本活動](https://experienceleague.adobe.com/zh-hant/docs/workfront-fusion/using/fusion-release-activity/fusion-release-activity){target="_blank"}。

#### [!DNL Workfront] 最新教學課程

在 Experience League 上的全新 [!DNL Workfront] 教學課程和活動。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [路由器逐步說明](https://experienceleague.adobe.com/docs/workfront-learn/tutorials-workfront/fusion/universal-connectors-and-routing/routers-walkthrough.html?lang=zh-Hant){target="_blank"} | 影片 | 瀏覽Adobe Workfront Fusion中的路由器。 |

<!--
#### New [!DNL Workfront] support knowledge base

New articles and updates to existing articles for [!DNL Workfront].

| Published | Name | Type | Description |
| ----------- | ---------- | ---------- | ---------- |
| August 2025 | [Calendar appears blank when owner is deactivated in Workfront](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27192){target="_blank"} | New article | Learn about the solutions to the issue when the owner of a calendar is deactivated, the calendar becomes blank, and no tasks or events are visible. |
| August 2025 | [Error appears when assigning resource managers in Workfront](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27251){target="_blank"} | New article | Learn about the solutions to the issue when the error *Only users with a plan license can be added as resource managers* occurs when attaching a project template that includes resource managers without the required license type. |
| August 2025 | [Issue to project conversion grants home group "view" access by default in Workfront](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27261){target="_blank"} | New article | Learn about the solutions to the issue when converting an issue into a project using a template in Adobe Workfront, the creator's home group automatically receives view access to the resulting project. |
| August 2025 | [Duplicate folders auto-created in Workfront via [!DNL Fusion] scenarios](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27287){target="_blank"} | New article | Learn about the solutions to the issue when duplicate folders are automatically created in certain Adobe Workfront projects due to active [!DNL Fusion] connections. |
| August 2025 | [Unable to report on specific approver actions in Adobe Workfront](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27298){target="_blank"} | New article | Learn about the solutions to the issue when Adobe Workfront reports don't natively support isolating actions taken by specific approvers in multi-stage approval workflows. |
| August 2025 | [Unable to attach template to an existing project in Workfront](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27305){target="_blank"} | New article | Learn about the solutions to the issue when an error occurs when attaching a template to an existing project in Adobe Workfront related to system-wide sharing permissions settings. |
-->

如需最新的產品文件，請參閱 [Adobe [!DNL Workfront]  產品文件首頁](https://experienceleague.adobe.com/zh-hant/docs/workfront/using/home){target="_blank"}。

### [!DNL Adobe GenStudio for Performance Marketing]影片和支援文章 {#tutorials-genstudio-marketing}

如需新功能和修正，請參閱[[!DNL GenStudio for Performance Marketing] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/genstudio-for-performance-marketing/user-guide/release-notes#latest){target="_blank"}。

#### [!DNL GenStudio] 最新教學課程

GenStudio for Performance Marketing 的教學影片。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 7 月 | [GenStudio Figma整合示範](https://experienceleague.adobe.com/zh-hant/docs/genstudio-for-performance-marketing/user-guide/integrations/figma-plugin#convert-figma-frames-to-photoshop){target="_blank"} | 影片 | 觀看GenStudio for Performance Marketing中Figma整合的示範，包括如何將Figma框架轉換為Photoshop。 |

**GenStudio for Performance Marketing 資源**

* [Adobe GenStudio for Performance Marketing](https://experienceleague.adobe.com/zh-hant/browse/genstudio-for-performance-marketing){target="_blank"} (全自助功能)
* GenStudio for Performance Marketing 的[產品文件](https://experienceleague.adobe.com/zh-hant/docs/genstudio-for-performance-marketing/user-guide/home){target="_blank"}
* [GenStudio for Performance Marketing](https://business.adobe.com/tw/products/genstudio-for-performance-marketing.html) 產品資訊

### [!DNL Adobe Pass]影片和支援文章 {#tutorials-pass}

[!DNL Adobe Pass] 是多螢幕電視平台，可協助電視台、有線電視網路和服務提供者，讓他們打造具吸引力的個人化觀看體驗並藉此創造營收。 如需新功能和修正，請參閱[[!DNL Adobe Pass] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/pass/authentication/product-releases/2026/auth-rn-370){target="_blank"}。

* 利用 [Adobe Pass 文件](https://experienceleague.adobe.com/zh-hant/docs/pass){target="_blank"}尋找特定發行版本的資訊、系統需求、限制、已修正問題及已知問題。

### [!DNL Adobe Document Cloud]影片和支援文章 {#tutorials-document-cloud}

檢視專為 [!DNL Document Cloud] (包括 [!DNL Acrobat Services] 和 [!DNL Acrobat Sign]) 發佈的新教學課程。

| 發佈日期 | 應用程式 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | Acrobat | [建立播客](https://experienceleague.adobe.com/zh-hant/docs/document-cloud-learn/acrobat-learning/get-started/ai/podcast){target="_blank"} | 影片 | 瞭解如何從Acrobat Studio中的檔案建立AI產生的播客，然後隨著內容變更來自訂和更新。 |
| 2026 年 10 月 | Acrobat Analyzer | [建構：尋找轉包中的利潤風險](https://experienceleague.adobe.com/zh-hant/docs/document-cloud-learn/acrobat-learning/analyzer/use-cases/identify-margin-erosion){target="_blank"} | 影片 | 瞭解建置和專案團隊如何在Acrobat Studio中使用Analyzer來尋找未接的變更訂單、過時RFI和分包合約保護中的差距，以免影響利潤。 |
| 2026 年 10 月 | Acrobat Analyzer | [資訊安全稽核：識別廠商風險](https://experienceleague.adobe.com/zh-hant/docs/document-cloud-learn/acrobat-learning/analyzer/use-cases/vendor-risk){target="_blank"} | 影片 | 瞭解Acrobat Studio中的Analyzer如何主動識別供應商合約中的資訊安全性風險。 |

若要瀏覽 [!DNL Document Cloud] 教學課程，請參閱：

* [Adobe Acrobat](https://experienceleague.adobe.com/zh-hant/docs/document-cloud-learn/acrobat-learning/overview){target="_blank"}
* [Adobe Acrobat Sign](https://experienceleague.adobe.com/zh-hant/docs/document-cloud-learn/sign-learning-hub/overview){target="_blank"}
* [Adobe Acrobat服務API教學課程](https://experienceleague.adobe.com/zh-hant/docs/acrobat-services-learn/tutorials/overview){target="_blank"}
* [Document Cloud學習與支援](https://helpx.adobe.com/tw/support/document-cloud.html)

### [!DNL Adobe Creative Cloud for enterprise]影片和支援文章 {#tutorials-creative-cloud}

瀏覽[適用於企業的 Creative Cloud](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/overview){target="_blank"} 教學課程資料庫，了解更多資訊。

適用於Adobe節點型創意自動化工具[!DNL Firefly Graph]的新教學課程。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [填滿剪下的空隙：B卷、音訊和快結束的剪輯](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/fill-gaps){target="_blank"} | 影片 | 瞭解如何在Premiere中使用「產生延伸」，從您已經擁有的影片片段產生額外的素材，以便您能夠精確地切下需要的片段。 |
| 2026 年 10 月 | [在幾分鐘內即可形成順暢的向量模式，而非幾小時](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/seamless-vector){target="_blank"} | 影片 | 瞭解如何使用產生模式、新增您自己的標誌圖示、縮放重複，以及使用產生式重新上色來建立三種色彩，在Illustrator中建立順暢的品牌模式。 |
| 2026 年 10 月 | [將平面向量圖轉換為任何角度，而不重新繪製](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/turn-flat-vector-art){target="_blank"} | 影片 | 瞭解如何使用文字轉換圖樣來探索選項、將您自己的品牌圖稿新增至重複、為不同應用程式調整圖樣大小，以及從一種可編輯的設計建置三種色彩方式。 |
| 2026 年 10 月 | [更快取得粗略資料](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/rough-cut){target="_blank"} | 影片 | 瞭解如何使用文字型編輯和Media Intelligence，在Premiere中從訪談和B卷建立粗略剪輯，而不用擦除每個剪輯。 |
| 2026 年 10 月 | [建置預設集以在整個拍攝中取得一致的顏色](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/build-presets){target="_blank"} | 影片 | 瞭解如何在Lightroom中建立顏色預設集，然後透過Firefly中的大量動作將顏色等級套用至批次影像。 |
| 2026 年 10 月 | 午餐前[20個方向（從一份簡報）](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/one-brief){target="_blank"} | 影片 | 瞭解如何使用Firefly展示板，將創意簡報轉換為視覺方向的共用展示板，然後編輯為兩或三個值得辯護的面板。 |
| 2026 年 10 月 | [從簡報到分鏡指令碼：在生產之前探索視訊方向](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/brief-to-storyboard){target="_blank"} | 影片 | 瞭解如何在Firefly展示板上將簡短和幾個參考轉換成指令碼畫面、產生短動作測試，以及並排比較兩個方向。 |
| 2026 年 10 月 | [加快潤飾速度並保留原始畫素](https://experienceleague.adobe.com/zh-hant/docs/creative-cloud-enterprise-learn/cce-learning-hub/cceoverview/cceaitutorials/retouch-faster){target="_blank"} | 影片 | 瞭解如何在Photoshop中使用協調功能將自然陰影新增至產品像片，同時保持原始畫素不變。 |

### [!DNL Adobe Brand Concierge]影片和支援文章 {#tutorials-brand-concierge}

如需新功能和修正，請參閱[[!DNL Brand Concierge] 發行說明](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/release-notes/current){target="_blank"}。

#### [!DNL Brand Concierge] 最新教學課程

檢視[!DNL Adobe Brand Concierge]的新教學課程。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 11 月 | [在Marketo中使用Brand Concierge活動](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/live-chat-and-meeting-booking/use-brand-concierge-activities-in-marketo){target="_blank"} | 教學課程 | 瞭解Brand Concierge如何將潛在客戶詳細資料和參與活動傳送至Marketo，以及如何將其用於智慧行銷活動。 |
| 2026 年 11 月 | [設定即時聊天和會議的可用性和路由](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/live-chat-and-meeting-booking/configure-availability-and-routing-for-live-chat-and-meetings){target="_blank"} | 教學課程 | 瞭解代表如何設定其可用性，以及管理員如何為Brand Concierge Live Chat和會議預約建立路由規則。 |
| 2026 年 10 月 | [即時聊天和會議預訂：端對端體驗](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/live-chat-and-meeting-booking/live-chat-and-meeting-booking-end-to-end-experience){target="_blank"} | 教學課程 | 瞭解Brand Concierge如何透過即時聊天或會議預約將網站訪客與代表連結在一起。 |
| 2026 年 10 月 | [使用查詢服務與終端機匯出交談](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/getting-started/exporting-conversations-using-query-service-and-terminal){target="_blank"} | 教學課程 | 瞭解如何使用Brand Concierge查詢服務和終端機，儲存和匯出Experience Platform交談。 |
| 2026 年 10 月 | [使用Adobe CX Enterprise Coworker匯出交談](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/getting-started/exporting-conversations-using-adobe-cx-enterprise-coworker){target="_blank"} | 教學課程 | 瞭解如何使用Brand Concierge查詢服務及同事來儲存和匯出Experience Platform交談。 |
| 2026 年 10 月 | [多語言功能](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/getting-started/multilingual-capabilities){target="_blank"} | 教學課程 | 瞭解Brand Concierge如何讓您選擇每個禮賓執行個體的回應語言，以便即使知識來源使用其他語言，交談也能本地化。 |
| 2026 年 10 月 | [測量品質並設定護欄](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/go-live-guide/measuring-quality-and-setting-guardrails){target="_blank"} | 教學課程 | 瞭解如何建立一組黃金般的範例問題和理想答案，並為敏感主題定義護欄，以在啟動之前衡量和驗證您的Brand Concierge品質。 |
| 2026 年 10 月 | [與Marketo整合](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/getting-started/integration-with-marketo){target="_blank"} | 教學課程 | 瞭解Brand Concierge如何與Marketo Engage整合，以便透過Concierge對話擷取的潛在客戶自動流入Marketo，成為您可以在Smart Campaigns中使用的原生活動。 |
| 2026 年 10 月 | [技術設定和選用功能](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/go-live-guide/technical-setup-and-optional-features){target="_blank"} | 教學課程 | 瞭解部署Brand Concierge所需的技術設定（標籤管理、頁面鎖定目標、AEP沙箱和資料串流），以及會議預訂、即時聊天和Marketo整合等選用功能。 |
| 2026 年 10 月 | [您的上線前檢查清單和轉出計畫](https://experienceleague.adobe.com/zh-hant/docs/brand-concierge/content/go-live-guide/your-pre-go-live-checklist-and-rollout-plan){target="_blank"} | 教學課程 | 逐步進行Brand Concierge的上線前檢查清單，瞭解如何逐步展開（從內部測試到完整流量），同時在此過程中監控品質。 |

### [!DNL Adobe Brand Visibility] （先前稱為[!DNL Adobe LLM Optimizer]）影片和支援文章 {#tutorials-llm-optimizer}

如需新功能和修正，請參閱[[!DNL Brand Visibility] 發行說明](https://abv.adobe.com/articles/release-notes){target="_blank"}。

#### [!DNL Brand Visibility] 最新教學課程

檢視[!DNL Adobe Brand Visibility]的新教學課程。

| 發佈日期 | 名稱 | 類型 | 說明 |
| ----------- | ---------- | ---------- | ---------- |
| 2026 年 10 月 | [什麼是Google偏好的來源？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/news-and-insights/what-are-google-preferred-sources){target="_blank"} | 影片 | 瞭解Google的偏好來源功能有何作用、為何成長迅速，以及如何使用兩行HTML將其新增。 |
| 2026 年 10 月 | [什麼是WebMCP？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/news-and-insights/what-is-webmcp){target="_blank"} | 影片 | 瞭解WebMCP如何讓網頁公開AI代理程式可直接呼叫的工具、它與MCP有何不同，以及要從何處開始。 |
| 2026 年 10 月 | [影響測量引擎如何運作？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/measurement/how-does-the-impact-measurement-engine-work){target="_blank"} | 影片 | Adobe Brand Visibility中的「影響測量引擎」會測量最佳化前後的AI可見度，並自動建立前後報表。 |
| 2026 年 10 月 | [您必須將整個網站最佳化嗎？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/technical/do-you-have-to-optimize-your-entire-website){target="_blank"} | 影片 | 瞭解Adobe Brand Visibility如何讓您選擇要最佳化的頁面、代理其餘的頁面保持不變，以及隨時回覆。 |
| 2026 年 10 月 | 2026年5月從ChatGPT增加[引薦流量](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/measurement/referral-traffic-increase-from-chatgpt-in-may-2026){target="_blank"} | 影片 | 瞭解ChatGPT現在如何超連結品牌提及，推動約60%的引薦流量增加，並將其從品牌頻道變回流量頻道。 |
| 2026 年 10 月 | [AI助理如何決定何時使用外部來源，以及什麼是引文？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/foundations/how-do-ai-assistants-decide-when-to-use-outside-sources-and-what-are-citations){target="_blank"} | 影片 | 瞭解AI助理如何從訓練資料中回答和擷取即時來源，以及引述的真實含義，包括為什麼有些引述產生幻覺。 |
| 2026 年 10 月 | [如何撰寫提示，提供您可靠的可重複地理位置深入分析](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/foundations/how-do-you-write-prompts-that-give-you-reliable-repeatable-geo-insights){target="_blank"} | 影片 | 瞭解如何將GEO提示視為真實、特定且可重複的測試案例，並加以版本化以取得穩定、可靠的AI可見度深入分析。 |
| 2026 年 10 月 | [目前無法在GEO測量的專案，以及測量將如何隨著時間改善](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/measurement/what-we-cant-measure-well-yet-in-geo-and-how-measurement-will-improve-over-time){target="_blank"} | 影片 | GEO測量很困難，因為AI是不確定的，而且會因地區和個人化而有所不同。 瞭解目前難以測量的內容及其改善情況。 |
| 2026 年 10 月 | [哪些技術基本知識可協助LLM正確抓取和解讀您的網站？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/technical/what-technical-basics-help-llms-crawl-and-interpret-your-website-correctly){target="_blank"} | 影片 | 瞭解可讓LLM抓取您的網站的技術基本知識，從robots.txt和CDN機器人規則到使用者端轉譯，讓您的內容保持可見和可編輯。 |
| 2026 年 10 月 | [什麼是代理流量，它如何通知最佳化決定？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/measurement/what-is-agentic-traffic-and-how-can-it-inform-optimization-decisions){target="_blank"} | 影片 | 代理流量正在與您的網站進行AI互動。 瞭解監控點選、成功率和內容可見度如何引導您的最佳化決策。 |
| 2026 年 10 月 | [正在新增AI友善的頁面摘要嗎？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/technical/is-adding-ai-friendly-page-summaries-cloaking){target="_blank"} | 影片 | 瞭解為什麼為代理程式新增AI友善摘要不會遮蓋，因為在Edge中最佳化會重新組織頁面上已存在的內容。 |
| 2026 年 10 月 | [LLM如何運作：行銷人員指南](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/foundations/how-llms-work-a-marketers-guide){target="_blank"} | 影片 | 瞭解大型語言模型如何使用RAG預測、學習和擷取來源，以及為何引文是GEO的全新可見度。 |
| 2026 年 10 月 | [在AI答案中被提及和被引述之間有何差異？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/foundations/what-is-the-difference-between-being-mentioned-and-being-cited-in-an-ai-answer){target="_blank"} | 影片 | 提及內容會在文字中命名您的品牌；引文會以來源連結您的頁面。 瞭解為何引文來自擷取，且是較強的可見度訊號。 |
| 2026 年 10 月 | [為何情緒在AI答案中很重要，以及情緒分析會遺漏哪些內容？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/brand-presence/why-does-sentiment-matter-in-ai-answers-and-what-can-sentiment-analysis-miss){target="_blank"} | 影片 | 情緒會影響AI如何回應您的品牌，但分析可能會誤讀諷刺和業界術語。 瞭解內容在追蹤時為何重要。 |
| 2026 年 10 月 | [如何監視AI品牌回應中的地區差異](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/brand-presence/how-to-monitor-regional-differences-in-ai-brand-responses){target="_blank"} | 影片 | AI答案因地區而異。 瞭解為何將位置寫入提示本身會讓品牌監控反映客戶實際看到的內容。 |
| 2026 年 10 月 | [Bing Webmaster Tools AI效能報表](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/measurement/bing-webmaster-tools-ai-performance-report){target="_blank"} | 影片 | 探索Microsoft的Bing網站管理員工具AI效能報表 — 其如何追蹤AI答案中的引文，以及它對GEO可見度的意義。 |
| 2026 年 10 月 | [LLMs.txt：相關嗎？ （2026年6月）](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/technical/llmstxt-is-it-relevant-june-2026){target="_blank"} | 影片 | 一項針對近5,000個AEM網站的稽核結果顯示，LLMs.txt的採用率極低，引用率極低，但Googlebot現在能讀取這些資料，因此建立這樣的網站就是廉價的保險。 |
| 2026 年 10 月 | [為何要定期監視AI助理對您的品牌或主題的評價？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/brand-presence/why-should-you-regularly-monitor-what-ai-assistants-say-about-your-brand-or-topic){target="_blank"} | 影片 | AI的答案會隨著模型和Web更新而快速變更。 定期監視是品牌敘述品質保證，可及早發現錯誤和遺漏引文。 |
| 2026 年 10 月 | [大型語言模型如何決定要在回應中包含哪些引文？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/foundations/how-do-large-language-models-llms-decide-which-citations-to-include-in-their-responses){target="_blank"} | 影片 | LLM將提示加入許多子查詢中，並引用在所有子查詢中排名良好的來源，因此深入的主題涵蓋範圍和SEO仍會推動哪些品牌被引用。 |
| 2026 年 10 月 | [您可以如何改善AI助理對您產品或服務的評價？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/brand-presence/what-can-you-do-to-improve-what-ai-assistants-say-about-your-products-or-services){target="_blank"} | 影片 | 讓您的網站成為最清晰、最一致的來源，並調整AI提及您品牌的第三方來源，以改善AI對您的評價。 |
| 2026 年 10 月 | [為何將提示對應至角色，以及如何為不同的對象量身打造提示？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/foundations/why-map-prompts-to-personas-and-how-do-you-tailor-prompts-to-different-audiences){target="_blank"} | 影片 | 將提示對應到真實人物可顯示內容獲勝或失敗的位置，因為整體受眾的平均可見度會隱藏您在AI答案中的真實位置。 |
| 2026 年 10 月 | [提升低代理流量網域的品牌許可權](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/brand-presence/increasing-brand-authority-for-low-agentic-traffic-domains){target="_blank"} | 影片 | 建立連結、提及次數和信譽來驅動搜尋排名和AI引數，然後使用Adobe Brand Visibility來測量即使在AI流量較低的情況。 |
| 2026 年 10 月 | [什麼是Edge的最佳化？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/technical/what-is-optimize-at-the-edge){target="_blank"} | 影片 | Edge中的最佳化位於您的CDN中，並提供預先轉譯的HTML給AI機器人，讓這些機器人看到隱藏在使用者端JavaScript後的內容，對使用者沒有影響。 |
| 2026 年 10 月 | [什麼是可見度分數，以及您應該使用哪些量度來測量AI可見度？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/measurement/what-is-visibility-score-and-what-metrics-should-you-use-to-measure-ai-visibility){target="_blank"} | 影片 | 可見度分數彙總提及次數、引用次數、位置和情緒。 瞭解它測量什麼，以及要與哪些量度配對，以使AI可見度可操作。 |
| 2026 年 10 月 | [AI機器人遮罩的預先呈現內容嗎？](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/technical/is-pre-rendering-content-for-ai-bots-cloaking){target="_blank"} | 影片 | 預先呈現不會遮蔽。 它只會讓AI代理程式看到人類看見的相同內容，符合Google在JavaScript轉譯上的指引。 |
| 2026 年 10 月 | [Google現在透過AI概述回應您的品牌名稱](https://experienceleague.adobe.com/zh-hant/docs/brand-visibility-learn/tutorials/news-and-insights/google-now-answers-your-brand-name-with-an-ai-overview){target="_blank"} | 影片 | Google現在會顯示大部分品牌名稱搜尋的AI概觀。 瞭解您的品牌會有哪些改變（從引文到Search Console曝光數），以及要觀看哪些改變。 |

### 客戶資料管理 - 對話 {#tutorials-voices}

身為客戶資料管理技術和行銷實務主管和專家的您，[客戶資料管理對話](https://experienceleague.adobe.com/zh-hant/events#f-el_event_series=Customer%20Data%20Management%20Voices){target="_blank"}是您的最終目的地。 此系列教學課程是全方位的資源，協助您接收業界同行的意見、獲取靈感，以及了解 MarTech 發展。 不需要註冊。

### 客戶體驗協調藍圖 {#tutorials-blueprints}

[客戶體驗協調藍圖](https://experienceleague.adobe.com/zh-hant/docs/blueprints-learn/architecture/overview){target="_blank"}是可重複的實作，可讓您處理策略，並快速解決既定的業務問題。 每個藍圖都提供一系列成品，解釋高價值業務問題、架構、實作步驟、技術考量以及相關文件的連結。

[頁面頂端](#top)

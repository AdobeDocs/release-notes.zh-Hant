---
title: 中央發行說明
description: 尋找Experience Cloud應用程式發行說明的連結。 檢視新的教學課程影片、閱讀支援文章，並找到Experience League上的自助資源。
doc-type: release notes
last-update: November 2026
last-substantial-update: 2026-13-2026
author: mfrei
mini-toc-levels: 2
source-git-commit: 4676fb0ce5034768dbbea801c35dd389f4962456
workflow-type: tm+mt
source-wordcount: '35326'
ht-degree: 11%
---
# [!DNL CX Enterprise]中央發行說明 — 2026年11月 {#top}

此頁面可協助您尋找最新資訊：

* 所有[!DNL CX Enterprise]應用程式的[發行說明](#application-release-notes)彙總（更新日期： **11月30日**）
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
| **[!DNL Adobe Streaming Media Analytics]** | 2025 年 10 月 7 日 | [Streaming Media Analytics 發行說明](https://experienceleague.adobe.com/zh-hant/docs/media-analytics/using/release-notes/release-notes){target="_blank"} | <ul><li>支援排程資料</li></ul> |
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

#### 新的 [!DNL Customer Journey Analytics] 支援知識庫{#kb-cja}

[!DNL Customer Journey Analytics] 的新文章和現有文章的更新。

| 發佈日期 | 名稱 | 類型 | 說明 |
| --------- | ---- | ---- | ----------- |
| 2026 年 10 月 | [衍生欄位容器僅限於事件、工作階段和人員範圍](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50143) | 新文章 | 瞭解當Customer Journey Analytics中的衍生欄位函式僅支援事件、工作階段和人員範圍容器，不允許維度做為容器時問題的解決方案。 |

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
| 2026 年 10 月 | [在AEM Dynamic Media中大量移除產品影像的陰影和背景](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43970) | 新文章 | 瞭解當AEM Dynamic Media中的產品影像包含您需要以程式設計方式大量移除的不需要陰影或背景時，該問題的解決方案。 |
| 2026 年 10 月 | [在Dynamic Media Classic](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43612)中將[!UICONTROL 發佈的伺服器名稱]從HTTP更新為HTTPS | 新文章 | 瞭解當您Dynamic Media Classic生產執行個體中的[!UICONTROL 已發佈的伺服器名稱]使用HTTP而非HTTPS，而且您需要更新它以進行安全資產傳送時，這個問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service Dynamic Media：預設規則運算式包含副檔名時，系統不會建立多軸迴轉集](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43268) | 新文章 | 瞭解在AEM as a Cloud Service Dynamic Media中，即使資產同步到Dynamic Media Classic成功，多軸迴轉集仍無法自動使用批次集預設集建立的問題。 |
| 2026 年 10 月 | [DAM資產未同步至Dynamic Media或正在產生智慧型裁切](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43319) | 新文章 | 瞭解在AEM Managed Services中上傳至DAM的資產未同步至Dynamic Media，且受影響資產未產生智慧型裁切時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service中的復寫代理程式和Dynamic Media設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43603) | 新文章 | 瞭解復寫代理程式在AEM as a Cloud Service製作環境中的[!UICONTROL 工具] > [!UICONTROL 部署]下不可見或無法存取時的問題解決方案，以及您需要布建和設定Dynamic Media Cloud Service帳戶與管理員的相關指引。 |
| 2026 年 10 月 | 移轉至AEM as a Cloud Service後[正在重新處理Dynamic Media資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43993) | 新文章 | 瞭解當您不確定在使用內容轉移工具從內部部署AEM移轉至AEM as a Cloud Service後是否需要重新處理Dynamic Media資產時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Forms 6.5 LTS：在SP24升級後，由於遺失開機委派專案，PDF產生失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-34137) | 新文章 | 瞭解當您升級至Service Pack 24後，在AEM Forms 6.5 LTS中嘗試叫用PDF產生服務時因伺服器錯誤而失敗的問題，解決方法。 |
| 2026 年 10 月 | 當 [!DNL CloudFront] 原始原則未轉送查詢引數時，[AEM要求會遺失這些引數](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42654) | 新文章 | 瞭解當您啟動新網域或更新現有網域和CDN設定後，當包含查詢引數的請求在AEM網站上傳回錯誤（例如遺失必要引數）時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM 6.5.2](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42709)的內容片段RTE中出現雙框線 | 新文章 | 瞭解當您在AEM 6.5.2 LTS中編輯內容片段時，RTF編輯器周圍出現雙框線時問題的解決方案。 |
| 2026 年 10 月 | 載入許可權時[AEM Managed Services登入停止，封鎖 [!DNL Synoptryx] 存取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43099) | 新文章 | 瞭解當AEM Managed Services監控工具登入頁面在載入許可權時持續卡住且未顯示錯誤訊息時，此問題的解決方案。 |
| 2026 年 10 月 | [Dynamic Media基本轉譯URL在AEM中包含不想要的查詢引數](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43121) | 新文章 | 瞭解當AEM中的Dynamic Media基本轉譯URL預設包含查詢引數（例如`width`、`quality`或`assetName`），而下游系統或整合需要不含這些引數的URL時，該問題的解決方案。 |
| 2026 年 10 月 | 在AEM Sites中內嵌Edge Delivery Services內容時發生[間歇性CORS違規](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43125) | 新文章 | 瞭解當AEM Sites中內嵌的Edge Delivery Services資源請求因CORS原則違規而間歇性失敗，且瀏覽器主控台錯誤顯示與CORS相關失敗時，此問題的解決方案。 |
| 2026 年 10 月 | 啟用SDI時，AEM導覽中會顯示[未授權的功能表專案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43139) | 新文章 | 瞭解當AEM中的自訂導覽元件顯示未授權選單專案(因為它在啟用Sling動態包含(SDI)時遺失原始頁面內容)時，問題的解決方案。 |
| 2026 年 10 月 | [ContextHub工具列與Adobe Experience Manager編寫UI中的側面板重疊](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43145) | 新文章 | 瞭解當您在[!UICONTROL 預覽]和[!UICONTROL 編輯]模式之間切換後，AEM編寫UI中的ContextHub工具列未正確重新定位且與側面板重疊時，此問題的解決方案。 |
| 2026 年 10 月 | [自訂網域缺少中間SSL憑證授權單位](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43149) | 新文章 | 瞭解當瀏覽器顯示不受信任的憑證警告、發生SSL/TLS交握錯誤，以及SSL測試工具報告AEM中的自訂網域有不完整或不受信任的憑證鏈時問題的解決方案。 |
| 2026 年 10 月 | [復寫佇列在AEM Author](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43153)中因一個擱置專案而停滯 | 新文章 | 瞭解當AEM編寫執行個體上的復寫佇列顯示佇列作用中 — 1擱置中，而且復寫工作沒有進行時，即使在您重新整理佇列、強制重試，或停用並重新啟用復寫代理程式後，問題的解決方案。 |
| 2026 年 10 月 | [AEM LTS升級後，無法將標籤新增到PDF檔案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43181) | 新文章 | 瞭解在長期支援(LTS)升級後，使用者無法在AEM中新增標籤至PDF檔案時問題的解決方案。 |
| 2026 年 10 月 | 存取Adobe Experience Manager[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43193)中的 [!DNL SAP] 檔案主機時發生&#x200B;*UnknownHostException*&#x200B;錯誤 | 新文章 | 瞭解當AEM無法解析[!DNL SAP]檔案主機的主機名稱，且請求失敗並出現&#x200B;*java.net.UnknownHostException*&#x200B;錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | 在AEM Brand Portal中[管理員的存取要求通知](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43202) | 新文章 | 瞭解當更多管理員收到來自AEM Brand Portal的存取請求電子郵件通知時，此問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager登入期間[MNPR驗證失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43246) | 新文章 | 瞭解當MNPR使用者無法透過AEM中的MNPR登入頁面登入，因為在密碼和群組驗證之前驗證失敗（即使使用者出現在使用者管理介面中）時，該問題的解決方案。 |
| 2026 年 10 月 | 在AEM中進行LTS升級期間[出現緊急JDK修補問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43256) | 新文章 | 瞭解當您收到有關緊急JDK 8和JDK 11修補的安全性公告，並需要瞭解其在LTS升級期間對生產和非生產AEM Managed Services執行個體造成的影響時，該問題的解決方案。 |
| 2026 年 10 月 | 在AEM Cloud Manager中升級管道版本後，[管道部署失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43258) | 新文章 | 瞭解當AEM Cloud Manager部署管道在管道版本升級後重複失敗或長時間保持執行（即使之前成功建置相同的程式碼）時，該問題的解決方案。 |
| 2026 年 10 月 | [儘管擁有編輯許可權，使用者仍無法在Adobe Experience Manager中編輯體驗片段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43300) | 新文章 | 瞭解當使用者儘管有編輯許可權仍然無法在AEM中編輯體驗片段，元件瀏覽器面板遺失或摺疊，以及體驗片段建立頁面顯示空白，該問題的解決方案。 |
| 2026 年 10 月 | [AEM：編輯資產中繼資料時，Assets已移除或無法存取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43304) | 新文章 | 瞭解當&#x200B;*錯誤：部分資產已移除或無法存取時的問題解決方案。 請重新整理資產，然後再試一次。* 某些使用者在AEM中編輯和儲存資產中繼資料時，訊息會斷斷續續地顯示。 |
| 2026 年 10 月 | [LDAP驗證失敗，因為群組篩選器語法不正確](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43342) | 新文章 | 瞭解當您無法透過AEM中的[!DNL Active Directory] LDAP驗證登入，且AD群組同步化未如預期發生時，問題的解決方案。 |
| 2026 年 10 月 | [AEM資產選擇器：匯入PDF資產時&#x200B;*上傳失敗*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43352) | 新文章 | 瞭解使用AEM資產選擇器匯入特定PDF資產時失敗並出現&#x200B;*上傳失敗*&#x200B;錯誤，而其他PDF資產匯入成功時的問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager中存取generatePdf API時，解決&#x200B;*401未經授權的*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43360) | 新文章 | 瞭解在AEM中存取`generatePdf` API的應用程式收到&#x200B;*HTTP 401未獲授權*&#x200B;錯誤且無法開啟或產生PDF檔案時，此問題的解決方案。 |
| 2026 年 10 月 | [解決大型資產請求執行緒用盡所導致的AEM生產中斷問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43380) | 新文章 | 瞭解對未在Dispatcher層快取的大型視訊資產同時發出的許多請求會耗盡AEM Publish上的請求處理執行緒並造成生產中斷時，此問題的解決方案。 |
| 2026 年 10 月 | [從Adobe Experience Manager發佈執行個體移除孤立的資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43384) | 新文章 | 瞭解資產從製作環境刪除後仍留在AEM發佈執行個體上的問題的解決方案。 |
| 2026 年 10 月 | 維護後[解決AEM Stage上的 [!DNL CloudFront] 403和503錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43453) | 新文章 | 瞭解當AEM Stage環境的公用端點在排程的維護後傳回[!DNL CloudFront]個HTTP 403或503錯誤，而直接向Apache/Dispatcher和AEM提出的請求傳回HTTP 200回應時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Managed Services：轉換至每月安全性修補節奏](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43455) | 新文章 | 瞭解當AEM Managed Services安全性修補排程從2026年9月1日起每季變更為每月時，這個問題的解決方案，並且您需要準備新的節奏。 |
| 2026 年 10 月 | [作者登入在Adobe Experience Manager](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43495)中顯示&#x200B;*非預期的系統錯誤* | 新文章 | 瞭解當出現&#x200B;*非預期的系統錯誤*，而不是AEM作者登入頁面上的使用者名稱和密碼提示並在伺服器重新啟動後持續存在時，此問題的解決方案。 |
| 2026 年 10 月 | [已發佈的頁面在Adobe Experience Manager中傳回404錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43501) | 新文章 | 瞭解當頁面無法從AEM製作環境發佈到發佈環境，且在公用網站上存取頁面傳回&#x200B;*404 Not Found*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | 透過Adobe Experience Manager中的網域URL存取頁面時[UI失真](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43503) | 新文章 | 瞭解當AEM Sites中的頁面透過網域URL存取時顯示損壞或扭曲的UI，因為使用者端程式庫資源無法載入HTTP 404錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | 由於DNS解析錯誤，[[!DNL Groovy] 主控台無法在Adobe Experience Manager中啟動](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43511) | 新文章 | 瞭解在非生產AEM環境中透過標準URL存取[!DNL Groovy]主控台時，導致發生DNS錯誤，指出無法解析網域名稱，此問題的解決方案。 |
| 2026 年 10 月 | [如何清除Adobe Experience Manager中特定內容路徑的Dispatcher快取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43525) | 新文章 | 瞭解當最近發佈或更新內容對一般使用者不可見，因為AEM Dispatcher提供過時的快取版本時問題的解決方案。 |
| 2026 年 10 月 | [AEM Dispatcher：網站變更未反映，因為/etc.clientlibs快取已過時](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43527) | 新文章 | 瞭解當一般使用者看不到最近的網站變更（例如橫幅或指令碼的更新）時，由於AEM Dispatcher在`/etc.clientlibs`下提供過時的快取內容，此問題的解決方案。 |
| 2026 年 10 月 | [解除鎖定Adobe Experience Manager中鎖定的產品詳細資料頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43532) | 新文章 | 瞭解當AEM中的產品詳細資料頁面(PDP)鎖定時，無法編輯或發佈並封鎖產品啟動等時效性活動，問題的解決方案。 |
| 2026 年 10 月 | 離線儲存庫壓縮後，[AEM產品匯入失敗，出現「無效的名稱空間前置詞」](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43575) | 新文章 | 瞭解當AEM中的產品匯入和儲存作業失敗並出現&#x200B;*OakName0001時，問題的解決方案：離線存放庫壓縮後無效的名稱空間前置詞*&#x200B;錯誤。 |
| 2026 年 10 月 | [AEM：使用SSO預覽內容時，作者提示登入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43579) | 新文章 | 瞭解當作者從AEM製作中開啟預覽環境時，即使已設定單一登入(SSO)，系統仍提示您再次登入時問題的解決方案。 |
| 2026 年 10 月 | [Dynamic Media Scene7：二進位交換後未發佈資產的預覽演算失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43596) | 新文章 | 瞭解當二進位交換後，即使`req=imageprops`傳回正確的目前影像屬性，AEM Dynamic Media中批次未發佈的作者端資產預覽轉譯失敗時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Core和B2B-Core套件組合在部署後未啟用](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43608) | 新文章 | 瞭解在AEM中部署後核心和B2B核心套件組合維持非使用中狀態，且無法存取應用程式時，無特定錯誤訊息的問題解決方案。 |
| 2026 年 10 月 | [在AEM MSM翻譯工作流程中解析&#x200B;*處理程式資源為Null*&#x200B;個錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43611) | 新文章 | 瞭解AEM MSM翻譯專案保持在[!UICONTROL 草稿]狀態、未提交至外部翻譯提供者，且記錄檔顯示&#x200B;*程式資源為null*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager Managed Services](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43639)中解決Dispatcher Flush代理程式上的&#x200B;*500伺服器錯誤* | 新文章 | 瞭解當AEM Managed Services中的Dispatcher Flush代理程式在與無回應的發佈執行個體通訊時報告&#x200B;*500伺服器錯誤*&#x200B;時，該問題的解決方案。 |
| 2026 年 10 月 | [解決AEM中自訂索引選取所造成的內容同步問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43646) | 新文章 | 瞭解當從AEM Author發佈的內容未出現在Publisher上，或元件在Publisher上傳回的結果比在Author上少或過時的結果時（即使復寫和快取排清代理程式正常運作），問題的解決方案。 |
| 2026 年 10 月 | [暫時增加高流量事件的AEM生產作者容量](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43663) | 新文章 | 瞭解當您預計在高流量事件期間AEM生產製作環境效能緩慢或發生中斷，並且需要暫時增加其容量時，問題的解決方案。 |
| 2026 年 10 月 | [由於AEM Cloud Sites中有空白的收件者群組，所以未傳送電子郵件通知](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43673) | 新文章 | 瞭解預定收件者在非生產AEM Cloud Sites環境中未收到工作流程電子郵件通知，而相同工作流程在生產中如預期傳送電子郵件時，問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager Managed Services中疑難排解緩慢結果頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43677) | 新文章 | 瞭解當AEM Managed Services中的網頁速度緩慢或間歇性無法存取、發佈者執行個體顯示嚴重或不健康狀態，以及特定結果頁面或搜尋端點提高回應時間時，此問題的解決方案。 |
| 2026 年 10 月 | [由於CDN快取，已發佈的頁面更新或重新導向不會立即顯示在AEM中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43745) | 新文章 | 瞭解當生產網站上看不到最近發佈頁面變更或更新重新導向，且使用者收到過時內容或錯誤重新導向時，問題的解決方案。 |
| 2026 年 10 月 | [[!DNL Akamai] 原始憑證不符導致AEM中的SSL交握失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43748) | 新文章 | 瞭解當[!DNL Akamai]連線至AEM原始伺服器，且使用者無法透過[!DNL Akamai]存取AEM網站時，發生CN/SAN不相符錯誤SSL交握失敗的問題解決方案。 |
| 2026 年 10 月 | [如何清除Adobe Experience Manager中的Dispatcher快取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43749) | 新文章 | 瞭解當AEM中的最近內容變更未出現在即時網站上時，因為Dispatcher快取提供過時的內容版本，此問題的解決方案。 |
| 2026 年 10 月 | [從 [!DNL iPhone] 個裝置存取時，解決Adobe Experience Manager中/bin/aforbes/pdf端點的503錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43756) | 新文章 | 瞭解當從[!DNL iPhone]裝置向AEM Forms中的`/bin/aforbes/pdf`端點提出的要求傳回&#x200B;*HTTP 503服務無法使用*&#x200B;錯誤並出現&#x200B;*失敗： DocAssuranceService無法使用*&#x200B;訊息時，此問題的解決方案。 |
| 2026 年 10 月 | [移轉靜態AEM Sites頁面的HTML架構指南](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43774) | 新文章 | 瞭解當您需要移轉約100個不需要編輯的靜態HTML和CSS頁面至AEM Sites，同時保留現有版面時，該問題的解決方案。 |
| 2026 年 10 月 | [更新AEM中總計不符通知的收件者電子郵件地址](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43783) | 新文章 | 瞭解當您在申請處理偵測到總計不符合條件時，需要變更AEM所傳送通知的收件者電子郵件地址時，此問題的解決方案。 |
| 2026 年 10 月 | [重新命名AEM中內容片段變數的內部名稱](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43791) | 新文章 | 瞭解當在AEM內容片段編輯器中重新命名內容片段變數時，只更新其顯示標籤(`jcr:title`)，而`jcr:content/data`下的內部變數名稱保持不變，問題的解決方案。 |
| 2026 年 10 月 | [請求IMS使用者端ID和範圍，以便將Adobe內容建議程式與CMS整合](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43817) | 新文章 | 瞭解當您因缺少IMS憑證而無法完成Adobe內容警告器與協力廠商CMS的整合時，以及CMS中沒有資產瀏覽和參考功能時，該問題的解決方案。 |
| 2026 年 10 月 | [在AEM Publisher中未透過GET要求提供Secure PDF](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43826) | 新文章 | 瞭解AEM Publisher無法透過HTTP GET要求正確提供安全PDF檔案，且無法如預期下載或檢視這些檔案時問題的解決方案。 |
| 2026 年 10 月 | [疑難排解Adobe Experience Manager中閘道式頁面存取問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43828) | 新文章 | 瞭解當AEM生產環境中的閘道頁面登入後未呈現或載入非常慢，且出現錯誤或行為（例如&#x200B;*太多請求*、SAML重新導向回圈或&#x200B;*存取此頁面受限制*）時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Publisher在作業系統修補後&#x200B;*SegmentNotFoundException*&#x200B;顯示不正確的內容](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43836) | 新文章 | 瞭解當AEM Managed Services Publisher執行個體在作業系統修補後顯示過時或不正確內容、封鎖向其復寫內容，以及記錄中出現&#x200B;*SegmentNotFoundException*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [疑難排解Adobe Experience Manager生產上線期間的&#x200B;*503服務無法使用*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43841) | 新文章 | 瞭解當AEM生產網站在關鍵事件(例如上線部署期間傳回&#x200B;*503服務無法使用*&#x200B;錯誤並變得無法存取時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM中的JDK修補程式之後，還原JDK金鑰存放區中遺失的憑證](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43867) | 新文章 | 瞭解當AEM製作和發佈執行個體無法建立HTTPS連線時，以及在JDK修補程式後發生與遺失憑證相關的錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | [由於.content.xml中的屬性名稱無效，](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44397)AEM封裝上傳失敗 | 新文章 | 瞭解在上傳包含PDF資產的AEM套件時問題的解決方案，該問題失敗的原因是資產的`.content.xml`包含以數字開頭的屬性名稱，資產未匯入，且記錄顯示&#x200B;*DocViewParser$XmlParseException*&#x200B;錯誤。 |
| 2026 年 10 月 | 由於等待輸入，[AEM Managed Services生產管道部署已取消](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48480) | 新文章 | 瞭解在等候客戶輸入很長一段時間後，透過AEM Managed Services管道的生產程式碼部署被取消時問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets：由於MIME型別設定，自訂資產型別篩選器未顯示任何結果](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48483) | 新文章 | 瞭解當AEM Assets檢視中的自訂[!UICONTROL 資產型別]篩選器未傳回任何型別（例如設定為`document/*`的檔案）的結果時，即使存在這些型別的資產也該問題的解決方案。 |
| 2026 年 10 月 | [AEM防火牆移轉與IP位址變更： Adobe允許清單需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48498) | 新文章 | 瞭解當[!DNL Azure]環境中的防火牆移轉變更您的非生產和生產IP位址，並且您不確定新的IP位址是否需要在Adobe系統上加入允許清單時，該問題的解決方案。 |
| 2026 年 10 月 | [由於遺失資料庫，Forms無法在AEM 6.5 LTS SP2的代理程式UI中開啟](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48567) | 新文章 | 瞭解當您在[!DNL Linux]上的AEM 6.5 LTS SP2中使用包含範例資料的[!UICONTROL 預覽]，而受影響伺服器上遺失`libX11.x86_64`、`libxcb.x86_64`和`libXau.x86_64`資料庫時，表單未在Agent UI中轉譯或開啟時的問題解決方案。 |
| 2026 年 10 月 | 在UI測試期間，[AEM Cloud Manager中繼部署失敗，並出現&#x200B;*OOMKilled*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48606) | 新文章 | 瞭解AEM Cloud Manager階段部署在UI測試階段期間一致失敗，且記錄顯示&#x200B;*容器退出時具有非零退出代碼： 137，原因： OOMKilled*&#x200B;的問題解決方案。 |
| 2026 年 10 月 | [Adobe Experience Manager產生的PDF中遺失影像和中文字型](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48660) | 新文章 | 瞭解從AEM中的RTF欄位產生的PDF未顯示內嵌影像並將中文字元顯示為空白或無法讀取的符號時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：環境變數變更後管線重新執行](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48667) | 新文章 | 瞭解當您不確定在更新AEM as a Cloud Service中的環境變數後是否需要重新執行完整棧疊、設定或網頁層(Dispatcher)管道時，該問題的解決方案。 |
| 2026 年 10 月 | 存取流量量度時發生[Dynamic Media Classic頻寬錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48687) | 新文章 | 瞭解當錯誤訊息間歇性出現，而您在Dynamic Media Classic中檢影片寬或流量量度時無法擷取每天或每月請求數時，此問題的解決方案。 |
| 2026 年 10 月 | AEM Managed Services中[僅Dispatcher部署管道的可用性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48735) | 新文章 | 瞭解當AEM Managed Services透過Cloud Manager建置和部署所有應用程式和Dispatcher設定模組時，以及無法選擇只獨立部署Dispatcher變更時的問題解決方案。 |
| 2026 年 10 月 | [AEM內部部署：磁碟空間不足，導致區段存放區清理失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48790) | 新文章 | 瞭解當內部部署AEM 6.5.21發佈伺服器上的區段存放區大小增加到接近檔案系統限制以及自動修訂清除（TarMK壓縮）因可用磁碟空間不足而失敗時，該問題的解決方案。 |
| 2026 年 10 月 | [動態媒體： PNG檔案大小未因品質引數和preferwebp=true](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48867)而縮小 | 新文章 | 瞭解當透過具有`.png`副檔名和`preferwebp=true`引數的Dynamic Media URL傳送的影像在檔案大小中維持較大時（即使`quality`引數設定在85以下），此問題的解決方案。 |
| 2026 年 10 月 | [AEM自訂索引在SIM部署後顯示/dummy路徑，因為格式錯誤的diff.json](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49182) | 新文章 | 瞭解當AEM中的所有完全自訂索引都將`/dummy`顯示為路徑，並在您使用智慧型索引管理(SIM)工具部署後有效淘汰時，該問題的解決方案。 |
| 2026 年 10 月 | 升級至AEM SDK 2026.9.28386[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49184)後單元測試失敗 | 新文章 | 瞭解當本機[!DNL Maven]建置失敗了大量先前通過的單元測試，且升級至AEM SDK 2026.9.28386後發生&#x200B;*NoClassDefFoundError*&#x200B;或&#x200B;*NoThocMethodError*&#x200B;等錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [Edge Delivery Services的AEM程式碼同步應用程式網域相容性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49212) | 新文章 | 瞭解當Edge Delivery Services的AEM Code Sync應用程式是否支援`github.com`以外的Git存放庫網域（例如[!DNL GitHub Enterprise Server]、[!DNL Bitbucket]、[!DNL GitLab]或[!DNL Azure DevOps]）時，該問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager中建立ACL的最佳實務](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49216) | 新文章 | 瞭解當您在AEM中建立和管理ACL的最佳實務需要指引時，問題的解決方案。 |
| 2026 年 10 月 | [Dynamic Media： WebP格式不支援C2PA中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49242) | 新文章 | 瞭解Dynamic Media以WebP格式傳送的影像未保留C2PA中繼資料時問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service中建立[RDE失敗，並啟用參考示範附加元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49264) | 新文章 | 瞭解當嘗試在AEM as a Cloud Service中建立快速開發環境(RDE)失敗，沒有特定錯誤訊息，同時也在計畫設定中啟用參考示範附加元件時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：解決Oak index diff.json](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49418)的PackageOverlaps警告 | 新文章 | 瞭解當Cloud Manager程式碼品質步驟報告`/oak:index/diff.index`的&#x200B;*PackageOverlaps*&#x200B;警告時（因為多個子專案將自己的`diff.json`檔案傳遞到AEM as a Cloud Service中的相同存放庫路徑），此問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service和 [!DNL Citrix NetScaler ADC/Gateway] 漏洞(CVE-2026-88771、CVE-2026-88772)](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-49455) | 新文章 | 瞭解當安全性團隊提出對嚴重[!DNL Citrix NetScaler ADC]和[!DNL Citrix NetScaler Gateway]漏洞CVE-2026-88771和CVE-2026-88772是否會影響AEM as a Cloud Service的關注時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service Dynamic Media：資產重新發佈後遺失轉譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49535) | 新文章 | 瞭解在AEM as a Cloud Service生產環境中完全重新發佈或重新處理後，某些資產遺失某些Dynamic Media轉譯（例如SwatchThumbnail）時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：自動頁面版本清除設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49543) | 新文章 | 瞭解當您在AEM as a Cloud Service中設定和啟用自動頁面版本清除功能有問題時，該問題的解決方案，包括保留的最大版本、最大版本保留時間和最小版本保留適當值。 |
| 2026 年 10 月 | [AEM：在 [!DNL Proxima Nova] 字型](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49588)的Teaser標題中，特殊字元未正確轉譯 | 新文章 | 瞭解當特殊字元（例如e）在使用[!DNL Proxima Nova]字型的AEM Teaser標題中的格式與其他字元不同時，問題的解決方案。 |
| 2026 年 10 月 | [AEM 6.5.21與 [!DNL Oracle] JDK 8u503](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49595)的相容性 | 新文章 | 瞭解當您出於安全性原因並需要確認相容性而計畫將AEM 6.5.21從[!DNL Oracle] JDK 8u451升級為JDK 8u503時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：元件部署在本機，但由於SDK版本不符，不在雲端](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49623) | 新文章 | 瞭解當自訂元件成功部署在本機AEM Cloud SDK執行個體上，但在將管道部署到AEM as a Cloud Service環境後未出現時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：復寫API setSynchronous(true)旗標的行為](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49814) | 新文章 | 瞭解當您不確定復寫API中的`setSynchronous(true)`標幟在AEM as a Cloud Service中保證什麼（包括發佈執行個體上是否已存在內容）時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Forms Cloud Service： [!DNL reCAPTCHA Enterprise] 以分數為基礎的臨界值封鎖重複提交](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49850) | 新文章 | 瞭解當使用以分數為基礎[!DNL Google reCAPTCHA Enterprise]的AEM Forms as a Cloud Service最適化表單的相同裝置重複提交未通過驗證（因為服務傳回低分）時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中設定自訂同義字檔案簡化索引管理](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49888) | 新文章 | 瞭解將自訂索引移轉至AEM as a Cloud Service中的簡化索引管理時，以及需要支援索引分析器設定中的自訂同義字檔案時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：內容複製後未重新處理Dynamic Media資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49894) | 新文章 | 瞭解當Dynamic Media資產隨內容副本一起複製而出現在目標AEM as a Cloud Service環境的DAM中，但未根據其動態媒體設定加以處理，未在AEM Author中或前端中轉譯，且缺少智慧型裁切時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM 6.5 TarMK冷待命： HTTP 503 *遺失AuthenticationSupport服務*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49908) | 新文章 | 瞭解在內部部署AEM 6.5中存取TarMK冷待命執行個體上的`/aem/start.html`時，主要執行個體同步處理至待命執行個體後傳回HTTP 503 *AuthenticationSupport服務遺失*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Cloud Manager SSL憑證續約在CNAME變更後失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49989) | 新文章 | 瞭解當匯入更新的SSL憑證或更新網域對應以在AEM Cloud Manager中在CNAME變更後失敗時問題的解決方案。 |
| 2026 年 10 月 | [在AEM的Adobe Granite Bearer驗證處理常式中設定多個路徑](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50017) | 新文章 | 瞭解當AEM中適用於OAuth的Adobe Granite Bearer驗證處理常式的[!UICONTROL Path]屬性似乎只接受單一API路徑時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50083)的[!UICONTROL 體驗稽核總覽]中無法使用生產環境 | 新文章 | 瞭解當生產環境未出現在Cloud Manager中[!UICONTROL 體驗稽核概述]的環境下拉式清單中，並且您無法檢視其稽核趨勢或報告時，問題的解決方案。 |
| 2026 年 10 月 | 由於不存在的路徑上的RepoInit ACL，[AEM as a Cloud Service Dev管線失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50099) | 新文章 | 瞭解當AEM as a Cloud Service Dev管道在`PREPARE_CONTENT/author`步驟期間失敗，並出現錯誤&#x200B;*無法設定自訂RepoInit區塊中不存在的路徑的ACL*&#x200B;和&#x200B;*javax.jcr.PathNotFoundException*&#x200B;時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Cloud Manager中繼管道建置因不支援的Maven工具鏈而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50115) | 新文章 | 瞭解AEM Cloud Manager中繼管道建置不一致失敗，且無特定錯誤訊息或棧疊追蹤時問題的解決方案。 |
| 2026 年 10 月 | [AEM Forms as a Cloud Service：正在解決由於 [!DNL SLF4J] 相依性不符](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50267)所導致的套件組合未解決錯誤 | 新文章 | 瞭解當您在本機AEM Forms開發環境中安裝AEM Forms附加元件套件後，若有數個AEM as a Cloud Service套件保持在[!UICONTROL 已安裝]狀態而非[!UICONTROL 作用中]狀態，且記錄顯示相依性錯誤&#x200B;*com.adobe.aem.dermis.aem-dermis-core時，此問題的解決方案：需要： org.slf4j.spi >=1.7.0和&lt;2.0.0*。 |
| 2026 年 10 月 | [AEM：沒有指派技術客戶經理給專家級客戶](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50401) | 新文章 | 瞭解當您請求有關技術客戶經理指派給您的專家級AEM帳戶的資訊，並且該帳戶沒有專用的TAM時，問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets：由於維護排程器更新，WorkflowPurge會在排定的時間以外記錄日誌](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50465) | 新文章 | 瞭解當WorkflowPurge相關的記錄專案在設定排程以外的時間出現在AEM Assets `error.log`中的問題解決方案。 |
| 2026 年 10 月 | [如何在AEM Dispatcher篩選規則中指定選取器](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50477) | 新文章 | 瞭解當您在AEM Dispatcher篩選規則中需要限制或允許使用選取器（例如`search`或`children`）的要求時，這個問題的解決方案，而且不清楚是否指定具有前導點的選取器。 |
| 2026 年 10 月 | [AEM as a Cloud Service CDN邊緣IP位址使用情形](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50509) | 新文章 | 瞭解當您需要確定由DNS查詢傳回的IP位址是專用於一個租使用者還是在Adobe的CDN基礎結構中共用時，這個問題的解決方案。 |
| 2026 年 10 月 | [AEM：因參考連結而透過[!UICONTROL 快速發佈]發佈的非預期頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50736) | 新文章 | 瞭解針對AEM中的特定頁面使用[!UICONTROL 快速發佈]時，如何解決此問題；也會發佈您未選取的其他頁面和範本原則。 |
| 2026 年 10 月 | [AEM：儘管已編列索引，搜尋結果中未傳回部落格](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50805) | 新文章 | 瞭解某些AEM部落格可透過其URL存取，但您依其完整顯示的標題搜尋時未出現在搜尋結果中的問題，解決方案。 |
| 2026 年 10 月 | [AEM Assets管理員檢視語言篩選器傳回中繼資料語言不正確的資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50829) | 新文章 | 瞭解當AEM Assets管理檢視中的[!UICONTROL 語言]篩選器傳回語言中繼資料與所選值不同的資產時，此問題的解決方案。 |
| 2026 年 10 月 | [沒有企業儲存空間的非作用中使用者的AEM內容保留原則通知](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50842) | 新文章 | 瞭解當您收到有關非作用中使用者的內容保留政策的通知電子郵件，指出他們的內容將在30天後刪除，並且您不確定哪些內容受影響或是否需要採取行動時，問題的解決方案。 |
| 2026 年 10 月 |  [!DNL Azure Blob Storage]&#x200B;[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50925)的AEM as a Cloud Service記錄輪換和保留 | 新文章 | 瞭解當轉送至[!DNL Azure Blob Storage]的AEM as a Cloud Service記錄檔持續增長數日，而且目前還不清楚記錄輪換是以時間為基礎、以大小為基礎，還是由pod變更觸發時，這個問題的解決方案。 |
| 2026 年 10 月 | [Adobe Experience Manager： DAM稽核記錄清除無法清除已核准或預覽稽核專案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50983) | 新文章 | 瞭解AEM as a Cloud Service中的標準「稽核記錄清除」無法刪除您使用Dynamic Media時記錄的「已核准」或「預覽」稽核記錄專案時，此問題的解決方案。 |
| 2026 年 10 月 | [動態媒體影像修飾元未套用至內容警告程式轉譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51081) | 新文章 | 瞭解當您在Content Advisor中選取具有Dynamic Media轉譯的資產，且只顯示基本轉譯後，影像修飾元（例如`rotate=90`）未更新影像預覽的問題解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：工作流程清除排程器啟動與時間](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51464) | 新文章 | 瞭解當您在AEM as a Cloud Service中部署其設定後，Developer Console中的工作流程清除排程器元件顯示[!UICONTROL 啟用延遲]狀態，而且清除工作何時執行還不清楚時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM LTS SP03：使用自訂環境後未出現檔案上傳快顯視窗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51507) | 新文章 | 瞭解當您在自訂AEM環境中操作，然後啟動標準環境後，從內部部署AEM LTS SP03資產畫面的[!UICONTROL 建立]按鈕中選取[!UICONTROL 檔案]後，檔案上傳快顯視窗未出現的問題解決方案。 |
| 2026 年 10 月 | Adobe Analytics 1.4 API停用後，[AEM Forms Analytics報表沒有顯示任何資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51729) | 新文章 | 瞭解當AEM Forms中的Forms Analytics儀表板未跨環境顯示分析資料，且記錄顯示連線到`api.omniture.com`時的逾時問題的解決方案。 |
| 2026 年 10 月 | [AEM內容片段：儲存RTF文字欄位後未保留深層連結](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51772) | 新文章 | 瞭解當您插入到AEM內容片段的RTF文字欄位中的深層連結在您儲存片段後遭到移除或變更時，此問題的解決方案。 |
| 2026 年 10 月 | AEM Assets中部分使用者的[上傳按鈕遺失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51796) | 新文章 | 瞭解當某些具有相同存取層級的AEM as a Cloud Service使用者無法上傳資產並且在Assets介面中看不到[!UICONTROL 建立]按鈕或上傳選項時，而具有相同設定檔的其他使用者卻可以上傳時，此問題的解決方案。 |
| 2026 年 10 月 | [使用內容轉移工具計算AEM as a Cloud Service移轉的磁碟空間需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51802) | 新文章 | 瞭解當您不確定如何使用內容轉移工具來移轉至AEM as a Cloud Service時，如何估計移轉套件和暫存檔所需的磁碟空間時，這個問題的解決方案。 |
| 2026 年 10 月 | [由於瀏覽器延伸模組干擾，在AEM Assets Essentials中編輯中繼資料失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51886) | 新文章 | 瞭解當您在AEM Assets Essentials檢視中所做中繼資料變更未儲存在[!DNL Chrome]中，而問題未發生在AEM Assets預設檢視或其他瀏覽器中時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM 6.5 SP25的Configuration Manager期間，於 [!DNL JBoss]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43285)解決EAR合併失敗 | 新文章 | 瞭解當EAR合併步驟在[!DNL JBoss]上內部部署AEM 6.5 SP25中的Configuration Manager執行期間失敗，並出現&#x200B;*無法合併Ears*&#x200B;錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager中升級Service Pack後[元件編輯對話方塊未關閉](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43338) | 新文章 | 瞭解當AEM Touch UI頁面編輯器中的元件編輯對話方塊在Service Pack升級後未使用[!UICONTROL 完成]或[!UICONTROL 取消]按鈕關閉時（即使變更已儲存），問題的解決方案。 |
| 2026 年 10 月 | [限制瀏覽器直接存取Adobe Experience Manager中的DAM資料夾](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43648) | 新文章 | 瞭解某些AEM DAM資料夾中的檔案（例如CSV）可由任何知道該URL的人透過網頁瀏覽器直接存取和下載時，該問題的解決方案。 |
| 2026 年 10 月 | [正在升級Adobe Experience Manager中加密資料庫連線的 [!DNL Oracle] JDBC驅動程式](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43115) | 新文章 | 瞭解當您的安全性需求要求在JEE上的AEM Forms 6.5與[!DNL Oracle Database]之間使用SSL/TLS加密通訊時，但設定的[!DNL Oracle] JDBC驅動程式不支援必要的加密功能時，此問題的解決方案。 |
| 2026 年 10 月 | [Adobe Experience Manager Forms 6.5的升級計畫和先決條件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43272) | 新文章 | 瞭解當貴組織計畫升級或移轉至AEM Forms 6.5時，以及需要說明Service Pack發行時間表、支援的平台、支援的[!DNL JBoss]和JDK版本、磁碟空間及移轉先決條件時，這個問題的解決方案。 |
| 2026 年 10 月 | [解決AEM 6.5編寫對話方塊中的工具提示和驗證訊息文繞圖問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43954) | 新文章 | 瞭解當AEM 6.5編寫對話方塊中的工具提示和驗證訊息文字顯示錯誤分行或視覺間距，並在中間分割文字時，此問題的解決方案。 |
| 2026 年 10 月 | [疑難排解Adobe Experience Manager 6.5 Publish執行個體中的高CPU使用量和逾時錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43731) | 新文章 | 瞭解當內部部署AEM 6.5發佈執行個體具有高CPU使用率，以及一般使用者在存取已發佈的網站時收到逾時錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | [在AEM Cloud Manager中設定 [!DNL Cypress] 測試以進行QA，而不在生產環境中強制執行](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43163) | 新文章 | 瞭解在`pom.xml`中新增`test/cypress`以在所有AEM Cloud Manager環境（包括生產環境）中強制執行[!DNL Cypress]個UI測試時問題的解決方案，而您僅需要這些測試在QA中執行。 |
| 2026 年 10 月 | [在AEM Assets中副檔名為大寫的PNG檔案傳回404錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43216) | 新文章 | 瞭解在AEM Assets中發佈大寫副檔名的PNG資產時，若透過Dispatcher存取，當可在作者環境中存取時，系統傳回&#x200B;*404 Not Found*，此問題的解決方案。 |
| 2026 年 10 月 | [Dynamic Media OpenAPI不支援直接傳送漸進式MP4轉譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43346) | 新文章 | 瞭解當您在Dynamic Media中使用OpenAPI以穩定傳送URL將每個自動產生的調適型視訊呈現當成完整的漸進式MP4檔案時，這個問題的解決方案。 |
| 2026 年 10 月 | [Assets檢視與AEM Assets中的管理員檢視之間的資產名稱驗證不同](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43497) | 新文章 | 瞭解AEM Assets檢視可讓您上傳或重新命名含有不支援字元（例如`#`）的資產時不會發生驗證錯誤，而管理員檢視則會封鎖這些資產的解決方案。 |
| 2026 年 10 月 | [在AEM Assets中自動執行動態資料夾的中繼資料結構指派](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43506) | 新文章 | 瞭解當您需要手動將中繼資料結構指派給大型或動態AEM Assets資料夾結構中的每個新資料夾時，因為沒有現成可用的功能會依資料夾名稱模式或路徑指派中繼資料結構時，這個問題的解決方案。 |
| 2026 年 10 月 | [Adobe Experience Manager中的Dynamic Media檢視器預設集沒有回應](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43509) | 新文章 | 瞭解當AEM中的動態媒體檢視器預設集（例如內嵌縮放或彈出式檢視器）在瀏覽器視窗或裝置檢視區變更時未調整大小的問題解決方案。 |
| 2026 年 10 月 | [使用Dispatcher篩選規則來降低Adobe Experience Manager Assets中的驗證略過風險](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43558) | 新文章 | 瞭解當安全性檢閱識別從SAML驗證排除的AEM Assets登入端點，並且Dispatcher設定未按照AEM as a Cloud Service的預期限制對它的請求時，問題的解決方案。 |
| 2026 年 10 月 | 在AEM Assets[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43584)中，JPG上傳失敗並出現&#x200B;*處理失敗*&#x200B;錯誤 | 新文章 | 瞭解當所有上傳至AEM Assets as a Cloud Service的JPG都失敗，並顯示多個使用者的&#x200B;*處理失敗*&#x200B;訊息時，此問題的解決方案。 |
| 2026 年 10 月 | [解決在AEM Dynamic Media處理中卡住的資產](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43588) | 新文章 | 瞭解當您在DAM中上傳並啟用Dynamic Media的影像或視訊保持卡在[!UICONTROL 處理]狀態，且未產生轉譯或達到已發佈狀態時，此問題的解決方案。 |
| 2026 年 10 月 | [解決Adobe Experience Manager範本助理員中損壞或重複的資產資料夾縮圖](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43641) | 新文章 | 瞭解即使重新處理Design Assets資料夾，AEM範本助理資產選取器中資產資料夾縮圖看似損毀或重複時，該問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager Dynamic Media中為自訂網域SSL設定CNAME和_acme-challenge DNS記錄](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43780) | 新文章 | 瞭解當您需要設定CNAME記錄（包括`_acme-challenge`記錄）以在AEM Dynamic Media中啟用自訂網域的SSL時，此問題的解決方案。 |
| 2026 年 10 月 | [Adobe Experience Manager Assets中未顯示工作識別碼中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43793) | 新文章 | 瞭解上傳包含工作識別碼或傳輸參考中繼資料的影像後，AEM Assets中的[!UICONTROL 工作ID#]欄位保持空白時問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets：整合檔案名稱清理與標準上傳工作流程](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43997) | 新文章 | 瞭解當透過AEM as a Cloud Service中的自訂檔案名稱清理流程上傳的資產未自動出現在Assets UI中、顯示系統使用者作為上傳者且未觸發重複檔案名稱偵測時，此問題的解決方案。 |
| 2026 年 10 月 | [使用Creative Cloud和AEM Assets的存放庫架構最佳實務](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44096) | 新文章 | 瞭解當企業團隊需要有關存放庫架構的指引，以管理Adobe Creative Cloud和AEM Assets中的工作檔案、核准的來源檔案和最終資產時，該問題的解決方案。 |
| 2026 年 10 月 | [管道執行失敗，在AEM Cloud Manager](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43244)中發生&#x200B;*在存放庫中找不到分支*&#x200B;錯誤 | 新文章 | 瞭解當AEM Cloud Manager管道作業無法執行，並出現存放庫&#x200B;*中找不到*&#x200B;分支錯誤，且封鎖生產部署時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager Cloud Manager中新增Git存放庫時，[連線逾時錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48658) | 新文章 | 瞭解在AEM Cloud Manager中新增Git存放庫時因與存放庫連線逾時&#x200B;*而失敗*&#x200B;錯誤的問題解決方案，因為只能從內部網路或透過VPN存取存放庫。 |
| 2026 年 10 月 | 在AEM Cloud Manager中部署期間發生[OSGi套件組合解析失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42925) | 新文章 | 瞭解在AEM Cloud Manager中的OSGi套件組合解析階段部署失敗，且多個套件組合保持非作用中或未解決，且錯誤記錄中有未解決的套件要求和&#x200B;*ClassNotFoundException*&#x200B;錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager中移除套件後，[在AEM Forms中的影像上傳失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42931) | 新文章 | 瞭解當AEM Forms中的影像上傳因&#x200B;*com.adobe.granite.asset.api.AssetException而失敗時問題的解決方案：從作者和發佈執行個體手動解除安裝We.Retail套件後，無法在路徑*&#x200B;上建立資產。 |
| 2026 年 10 月 | [AEM Forms輸出PDF無法在 [!DNL Microsoft Edge]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42932)中開啟 | 新文章 | 瞭解當AEM Forms輸出服務產生的PDF在大部分檢視器中正確開啟，但在網路傳送後無法在[!DNL Microsoft Edge]中開啟時問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager Forms JEE[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42933)的檔案對應期間&#x200B;*InvalidCoercionException* | 新文章 | 瞭解當AEM Forms JEE 6.5.0中的Workbench處理序對某些記錄失敗並出現&#x200B;*com.adobe.idp.dsc.util.InvalidCoercionException*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM Forms JEE叢集上建立LCA檔案時，[Workbench傳回404錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43113) | 新文章 | 瞭解在AEM Forms Workbench中，於JEE環境的叢集AEM Forms上建立LCA (LiveCycle Archive)檔案時，問題的解決方案會傳回HTTP 404。 |
| 2026 年 10 月 | [正在將Adobe Experience Manager從 [!DNL Red Hat JBoss] 移轉至Adobe套件組合 [!DNL JBoss]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43159) | 新文章 | 瞭解當貴組織在[!DNL Red Hat JBoss]上執行AEM且需要移轉至Adobe套件式[!DNL JBoss]散發並保留所有設定和自訂專案時，此問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Designer 6.5 PDF forms中啟用附件欄位和Reader擴充功能](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43161) | 新文章 | 瞭解當您套用PDF forms擴充功能後，附件功能在透過Adobe Designer 6.5建立的Reader中無法運作時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Forms Workbench連線失敗，因為SOAP服務傳回HTTP 503](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43322) | 新文章 | 瞭解當AEM Forms Workbench無法連線至AEM Forms伺服器且Workbench記錄顯示錯誤(例如&#x200B;*無法驗證使用者*&#x200B;或&#x200B;*ALC-DSC-099-000： com.adobe.idp.dsc.DSCRuntimeException： org.apache.axis.AxisFault： (503)服務無法使用*)時的問題的解決方案。 |
| 2026 年 10 月 | [防止在AEM Adaptive Forms中使用檔案附件重複提交資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43457) | 新文章 | 瞭解當使用者在上傳檔案附件或處理表單期間重複按一下[!UICONTROL 提交]按鈕，多次提交相同的AEM最適化表單時問題的解決方案。 |
| 2026 年 10 月 | [移轉簽署者憑證時，在AEM Forms中啟用LTV簽章](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43514) | 新文章 | 瞭解當您在AEM Forms中移轉簽署者憑證，並需要長期驗證(LTV)簽署以保持功能運作和合規時，問題的解決方案。 |
| 2026 年 10 月 | [AEM Forms：由於驗證碼處理常式功能切換，最適化表單提交因HTTP 500而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43569) | 新文章 | 瞭解當AEM Forms環境中的所有最適化表單提交都失敗並出現&#x200B;*HTTP 500錯誤*，即使表單不包含驗證碼欄位時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Forms as a Cloud Service：由於IMS SSO問題，作者UI無法載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43571) | 新文章 | 瞭解當AEM Forms as a Cloud Service作者服務UI在多個瀏覽器中持續停滯載入且沒有明確錯誤訊息且從未到達控制面板，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM Forms 6.5](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43618)中儲存檔案片段失敗並出現XPath運運算元限制錯誤 | 新文章 | 瞭解當在AEM Forms 6.5中儲存檔案片段時因在UI中&#x200B;*文字建立失敗*&#x200B;以及在伺服器記錄中發生&#x200B;*javax.xml.xpath.XPathExpressionException*&#x200B;錯誤而失敗的問題解決方案。 |
| 2026 年 10 月 | Service Pack 25升級後[在Adobe Experience Manager中開啟PDF的速度緩慢](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43733) | 新文章 | 瞭解在JEE (Service Pack 25)上安裝PDF 6.5.25.0後，當AEM Forms檔案（包括已簽署的PDF）開啟速度緩慢時，這個問題的解決方案。 |
| 2026 年 10 月 | [在AEM Forms 6.5.2 LTS](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43735)中解析org.apache.xpath.XPathAPI的&#x200B;*ClassNotFoundException* | 新文章 | 瞭解當您在新伺服器上安裝AEM Forms 6.5.2 LTS且記錄檔顯示`org.apache.xpath.XPathAPI`的&#x200B;*ClassNotFoundException*&#x200B;後，應用程式部署失敗的問題解決方案。 |
| 2026 年 10 月 | [AEM Forms：更新簽章 — dsc元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43958)，解決緩慢開啟PDF的問題 | 新文章 | 瞭解當您部署新的組建或升級至最近的Service Pack後，當PDF檔案在[!DNL JBoss]的AEM Forms中緩慢開啟時，此問題的解決方案。 |
| 2026 年 10 月 | 除非升級至SP25[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51108)，AEM Forms Workbench連線在Hotfix後失敗 | 新文章 | 瞭解當您套用Hotfix 6.5.0-0134 （除非升級至Service Pack 25）後AEM Forms Workbench使用者端無法連線至AEM執行個體問題的解決方案。 |
| 2026 年 10 月 | [AEM：由於Content-Disposition標頭](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42364)，文字元件中的PDF連結一律會下載 | 新文章 | 瞭解在PDF文字元件中撰寫的AEM連結一律下載而非在新的索引標籤中開啟（因為回應包含`content-disposition: attachment`標題）時，該問題的解決方案。 |
| 2026 年 10 月 | AEM Sites輸出中遺失[DITA map容器元素](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43277) | 新文章 | 瞭解當DITA map中定義的容器元素（例如區段標題或任務群組）在產生的AEM Sites輸出中遺失時問題的解決方案。 |
| 2026 年 10 月 | [AEM Sites：使用自訂的回應式格線進行製作時，元件會自動捲動到頂端](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43499) | 新文章 | 瞭解當在AEM Sites頁面上使用自訂回應式格線進行製作期間，文字或影像等元件自動捲動到頁面頂端時問題的解決方案。 |
| 2026 年 10 月 | [AEM Sites：由於範本原則限制，頁面移動失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43824) | 新文章 | 瞭解在AEM Sites中移動頁面不會更新其URL且錯誤記錄檔報告目標路徑下不允許範本時問題的解決方案。 |
| 2026 年 10 月 | [AEM Sites：解決未快取的伺服器端轉譯所造成的店面效能問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43943) | 新文章 | 瞭解當AEM Sites B2B和B2C儲存區域在高流量事件期間的回應時間過長或在關鍵頁面（例如產品概觀和產品詳細資料）上遺失內容時，該問題的解決方案。 |
| 2026 年 10 月 | AEM Sites[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44002)中的驗證快顯視窗和&#x200B;*ERR_INVALID_RESPONSE* | 新文章 | 瞭解當存取AEM作者URL時顯示未預期的驗證快顯視窗而不是登入畫面，且瀏覽器顯示&#x200B;*ERR_INVALID_RESPONSE*&#x200B;錯誤時的問題解決方案。 |
| 2026 年 10 月 | [AEM Sites：使用模擬時，工具列編輯工具不同](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44079) | 新文章 | 瞭解當管理員使用模擬時，AEM Sites工具列會針對不同的使用者顯示不同的編輯工具集時，問題的解決方案。 |
| 2026 年 10 月 | [疑難排解Adobe Experience Manager LTS升級後排程的資產停用問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43521) | 新文章 | 瞭解在AEM長期支援(LTS)升級後，資產在其設定的排程關閉時間未停用時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM 6.5 LTS[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43741)中建立頁面期間，MSM轉出設定傳回Null | 新文章 | 瞭解當透過AEM 6.5工作流程建立的頁面缺乏預期內容且MSM轉出設定錯誤或Null值發生時，問題的解決方案。 |
| 2026 年 10 月 | [AEM：由於編碼的個人化分隔字元，Adobe Campaign Classic中的傳遞失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43760) | 新文章 | 瞭解當AEM編寫的電子郵件範本的Adobe Campaign Classic傳送準備失敗（因為升級後等號登入個人化輸出區塊是HTML編碼）時，此問題的解決方案。 |
| 2026 年 10 月 | [從AEM 6.5 LTS中已棄用的傳統Commerce API移轉](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44399) | 新文章 | 瞭解當您的專案取決於已棄用的傳統Commerce和CommerceSession API （內部部署AEM 6.5 LTS中已不再提供）時，問題的解決方案。 |
| 2026 年 10 月 | [AEM LTS升級：離線資料存放區和索引一致性檢查建議](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51428) | 新文章 | 瞭解當您準備AEM 6.5 LTS升級，並需要知道是否需要離線資料存放區和索引一致性檢查時，問題的解決方案。 |
| 2026 年 10 月 | 在AEM Assets中進行LTS升級後，[[!UICONTROL 修改日期]與[!UICONTROL 發佈日期]欄位遺失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42819) | 新文章 | 瞭解在AEM Assets 6.5 LTS升級後，部分資產的Assets主控台中缺少[!UICONTROL 修改日期]和[!UICONTROL 發佈日期]欄位時問題的解決方案。 |
| 2026 年 10 月 | [在 [!DNL Java] 17或21](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43865)在AEM 6.5 LTS中解析空白[!UICONTROL 字母]預覽 | 新文章 | 瞭解建立通訊介面中的[!UICONTROL 信件]預覽在[!DNL Java] 17或21上執行的AEM 6.5 LTS中顯示為空白時問題的解決方案。 |
| 2026 年 10 月 | [AEM LTS上的AEM Screens Cloud AMS套件不支援本機裝置註冊](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43960) | 新文章 | 瞭解當您在AEM LTS上安裝Screens Cloud AMS套件且`/screens/devices.html`頁面未提供本機裝置管理後，當嘗試在本機註冊裝置失敗時問題的解決方案。 |
| 2026 年 10 月 | [整合 [!DNL Dynatrace] 和ELK與Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42480) | 新文章 | 瞭解當您需要使用[!DNL Dynatrace] APM監視AEM as a Cloud Service環境或將AEM記錄檔轉送到[!DNL Dynatrace]或[!DNL Elasticsearch]或[!DNL OpenSearch]型系統時，問題的解決方案。 |
| 2026 年 10 月 | [無法在Adobe Experience Manager as a Cloud Service中啟用使用者同步設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42527) | 新文章 | 瞭解在AEM as a Cloud Service Publisher環境中啟用使用者同步設定時，當Cloud Manager管道針對目標環境執行時失敗的問題解決方案。 |
| 2026 年 10 月 | [設定Adobe Experience Manager URL的自訂 [!DNL New Relic Synthetics] 監視器](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42762) | 新文章 | 瞭解當您需要透過自訂[!DNL New Relic Synthetics]監視器來監視重要AEM發佈頁面、CDN傳遞或協力廠商端點的可用性時，此問題的解決方案。 |
| 2026 年 10 月 | [建立EDS網站或存取記錄檢視器時解決403錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42764) | 新文章 | 瞭解當您透過組織範圍管理API操作建立Edge Delivery Services網站，或在沒有必要記錄許可權的情況下開啟「記錄檢視器」時，收到&#x200B;*403 Forbidden*&#x200B;時問題的解決方案。 |
| 2026 年 10 月 | [移除AEM as a Cloud Service中孤立的Dynamic Media雲端設定](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42830) | 新文章 | 瞭解當您在AEM as a Cloud Service中的`/conf/global/settings/cloudconfigs/`下發現孤立或重複的Dynamic Media設定節點，且無法移除它們時，問題的解決方案。 |
| 2026 年 10 月 | [由於不支援的名稱空間型別，AEM雲端已封鎖進階網路移轉](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42890) | 新文章 | 瞭解針對特定AEM as a Cloud Service環境，從舊版輸出Proxy移轉至進階網路專用輸出IP失敗時問題的解決方案。 |
| 2026 年 10 月 | [SVG資產未使用Dynamic Media OpenAPI中的格式修飾元轉換為PNG或JPEG](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42895) | 新文章 | 瞭解當透過Dynamic Media OpenAPI請求SVG來源資產的PNG或JPEG輸出時，在未點陣化的情況下傳回原始SVG的問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42935)中，使用者帳戶的IMS群組未同步 | 新文章 | 瞭解擁有Adobe ID和Federated ID的AEM as a Cloud Service使用者登入後遺失一或多個預期IMS群組時問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service中轉譯頁面期間發生[HTTP 5xx錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42943) | 新文章 | 瞭解當網站訪客收到更多HTTP 5xx錯誤（例如503或504），且AEM as a Cloud Service中的產品頁面在流量尖峰期間變得緩慢或無回應時，此問題的解決方案。 |
| 2026 年 10 月 | [存取AEM Sites Optimizer評估的沙箱環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42950) | 新文章 | 瞭解當您無法在標準沙箱環境中啟用AEM Sites Optimizer以評估其功能時，此問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42954)中建立&#x200B;*SSLHandshakeException PKIX路徑失敗* | 新文章 | 瞭解當[!DNL Java]應用程式無法連線到AEM as a Cloud Service端點，且&#x200B;*PKIX路徑建置失敗* / *SSLHandshakeException*&#x200B;錯誤，而來自相同伺服器的[!DNL OpenSSL]驗證成功時，此問題的解決方案。 |
| 2026 年 10 月 | [使用自訂Universal Editor擴充功能在AEM Sites Cloud中自動鎖定頁面](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43064) | 新文章 | 瞭解當AEM as a Cloud Service中的AEM Sites頁面在第一次編輯後未自動鎖定，需要手動動作並增加編輯衝突的風險時，問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service部署失敗，發生&#x200B;*KubernetesDeploymentTimeoutException*，儘管轉出狀況良好](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43066) | 新文章 | 瞭解當AEM as a Cloud Service生產部署失敗並出現&#x200B;*KubernetesDeploymentTimeoutException*&#x200B;時，即使基礎轉出達到健康的已完成狀態，該問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager (AEM) Assets中設定資產到期行為](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43087) | 新文章 | 瞭解當AEM Assets as a Cloud Service自動取消發佈`prism:expirationDate`是過去的資產，而您需要不同的到期行為時，此問題的解決方案。 |
| 2026 年 10 月 | [DAM資產仍在處理中，不會在AEM as a Cloud Service中產生轉譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43102) | 新文章 | 瞭解當在AEM as a Cloud Service中上傳至DAM的資產保持在[!UICONTROL 處理]狀態、不產生轉譯，且作者記錄顯示Adobe I/O Events註冊失敗時，問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service中的SSL憑證續約責任因憑證型別而異](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43141) | 新文章 | 瞭解當監控工具報告AEM as a Cloud Service中Adobe管理網域的SSL憑證即將到期，而您不確定是否需要動作時，此問題的解決方案。 |
| 2026 年 10 月 | [*無法為Sling JobConsumer](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43151)中的套件組合和子服務衍生使用者名稱*&#x200B;錯誤 | 新文章 | 瞭解當AEM as a Cloud Service中的排程工作仍在佇列中未處理且記錄顯示錯誤指出AEM無法衍生套件和子服務的使用者名稱時，問題的解決方案。 |
| 2026 年 10 月 | 本機開發和 [!DNL Maven] 組建 [!DNL Eclipse Temurin] JDK 25的[AEM as a Cloud Service支援](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43155) | 新文章 | 瞭解當您不確定是否可以將[!DNL Eclipse Temurin] JDK 25取代為本機開發、AEM SDK使用和[!DNL Maven]組建的[!DNL Oracle] JDK 21以使用AEM as a Cloud Service時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中使用OpenAPI傳送URL的Dynamic Media中，已更新的資產不會立即顯示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43157) | 新文章 | 瞭解當在AEM as a Cloud Service中使用OpenAPI傳送URL超過15分鐘，且資產被推送至Dynamic Media時沒有狀態指標確認更新的已核准資產在其Dynamic Media中無法使用時問題的解決方案。 |
| 2026 年 10 月 | 其他AEM發佈區域[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43169)的[!DNL Dynatrace] 主機監視和標籤遺失 | 新文章 | 瞭解當其他AEM發佈區域未報告[!DNL Dynatrace]中的主機量度或標籤時（即使其發佈Pod中的記錄成功轉寄），問題的解決方案。 |
| 2026 年 10 月 | [AEM Sites：移動作業後解析隱藏頁面和重複節點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43230) | 新文章 | 瞭解當AEM Sites Author中的頁面移動作業在Sites主控台中隱藏原始頁面並建立重複節點，以防止進一步更新或重新命名時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM內容轉移工具擷取失敗，因為TAR檔案損毀](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43233) | 新文章 | 瞭解當AEM內容轉移工具擷取在數小時後重複失敗，且記錄顯示&#x200B;*InvalidBinaryReferencesIndexException：處理區段封存檔案時無法辨識的神奇數字*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM中移轉至AEM雲端服務期間發生&#x200B;[*區段找不到*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43250) | 新文章 | 瞭解從AEM 6.5將內容傳輸到AEM as a Cloud Service期間內容擷取失敗，出現&#x200B;*找不到區段*&#x200B;錯誤和記錄報告TAR檔案&#x200B;*無法識別的魔術數*&#x200B;時，此問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43287)中啟用 [!DNL Lucidworks] 爬蟲 | 新文章 | 瞭解當[!DNL Lucidworks]爬蟲在沒有強驗證（例如SAML或OAuth）的情況下無法存取AEM as a Cloud Service Publish執行個體時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：專案團隊所有者無法檢視或新增其他使用者](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43309) | 新文章 | 瞭解當AEM as a Cloud Service專案團隊中具有[!UICONTROL 所有者]角色的使用者只能看到自己的設定檔，而無法檢視或新增其他使用者時，問題的解決方案。 |
| 2026 年 10 月 | [[!UICONTROL 內容片段]選項在Adobe Experience Manager的網站主控台中不可見](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43311) | 新文章 | 瞭解當有人在AEM as a Cloud Service中啟用或停用Unified Shell導覽覆蓋後，[!UICONTROL 內容片段]選項未出現在所有使用者的Sites主控台中的問題解決方案。 |
| 2026 年 10 月 | AEM as a Cloud Service中的[Content Hub連結會重新導向或顯示空白熒幕](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43317) | 新文章 | 瞭解在AEM as a Cloud Service中選取Content Hub連結時，將重新導向至AEM Sites或顯示空白畫面而非載入Content Hub時的問題解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service： Experience Production Agent內容更新工作失敗，發生內部錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43324) | 新文章 | 瞭解當AEM as a Cloud Service中的Experience Production Agent內容更新作業失敗並出現持續性內部錯誤訊息（即使是簡單的純文字請求）時，該問題的解決方案。 |
| 2026 年 10 月 | 當資產未載入AEM Assets時，[Content Hub只顯示標題和搜尋列](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43350) | 新文章 | 瞭解當AEM Assets中的Content Hub只顯示標題和搜尋列，且資產網格、縮圖、篩選器和標籤選項未載入時，該問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中部署後，自訂工作流程模型還原為預設值](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43372) | 新文章 | 瞭解當自訂工作流程模型在AEM as a Cloud Service中，在之後的部署或環境生命週期事件後恢復到`/var/workflow/models`下的預設定義時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：UTC午夜後記錄資料流可用性的延遲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43379) | 新文章 | 瞭解當AEM as a Cloud Service中的Adobe記錄資料流在每日記錄輪換00:00 UTC和AIO `tail:logs`連線嘗試失敗後15到40分鐘無法使用時問題的解決方案。 |
| 2026 年 10 月 | [搭配內容轉移工具使用生產複製進行AEM Assets移轉分析](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43382) | 新文章 | 瞭解直接在生產AEM製作例項上執行移轉分析時，使用「內容轉移工具」規劃AEM Assets移轉至AEM as a Cloud Service的效能受到影響的問題解決方案。 |
| 2026 年 10 月 | [Dynamic Media： [!DNL iPhone]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43391)上的影像格式遞補和透明度遺失不一致 | 新文章 | 瞭解當Dynamic Media透過具有`.avif`副檔名的URL在[!DNL iPhone]裝置上以JPEG格式傳送一些PNG和GIF資產，導致透明度或動畫遺失時的問題解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service： Assets檢視UI擴充功能延伸點遺失，儘管Assets Ultimate軟體權利檔案遺失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43394) | 新文章 | 瞭解當Assets檢視UI擴充功能擴充點（例如`aem/assets/browse/1`和`aem/assets/details/1`）無論Assets Ultimate許可權為何，都未出現在AEM as a Cloud Service中的問題解決方案。 |
| 2026 年 10 月 | [AEM：不一致的查詢引數順序會影響ETag和快取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43396) | 新文章 | 瞭解當資產傳送API或核心影像元件產生的影像URL包含在AEM as a Cloud Service中順序不一致的查詢引數，導致不穩定的ETag值和`If-None-Match`要求傳回`200 OK`而非`304 Not Modified`時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM 6.5 LTS SP3[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43400)中升級後，傳統相容性套件不受支援，且/libs/commerce元件無法使用 | 新文章 | 瞭解從AEM 6.5 SP24升級為AEM 6.5 LTS SP3後遺失`/libs/commerce`元件庫的問題，以及依賴傳統CIF元件的實作停止運作的相關解決方案。 |
| 2026 年 10 月 | [在沒有Workfront整合的AEM中產生資產上傳報告](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43402) | 新文章 | 瞭解當您需要產生上傳至AEM之所有資產的報告時問題的解決方案，包括作者名稱、上傳日期、檔案型別和內容路徑，且先前的Workfront流程已無法使用。 |
| 2026 年 10 月 | 安裝大型內容套件後，[AEM Cloud Service RDE卡在部署中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43404) | 新文章 | 瞭解AEM快速開發環境(RDE)在安裝大型內容套件且類似`aio aem rde status`的CLI命令因內部錯誤而失敗後，仍保留在[!UICONTROL 部署中]時問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager Assets中複製資產後，[貼上選項間歇性地無法使用](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43407) | 新文章 | 瞭解當您複製資產並導覽至目的地資料夾後，AEM Assets中的[!UICONTROL 貼上]功能表選項間歇性無法使用時，此問題的解決方案。 |
| 2026 年 10 月 | AEM Dispatcher中的[gracePeriod引數會影響過期後的快取服務](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43430) | 新文章 | 瞭解當您不確定在快取內容過期後的寬限期內以及在擷取最新內容之前，AEM Dispatcher是否提供過時的快取內容時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager中啟用內容後的[Dispatcher gracePeriod行為](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43433) | 新文章 | 瞭解當您需要瞭解AEM Dispatcher在啟動使自動失效的資源失效後，是否在`/gracePeriod`期間提供快取內容時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43446)中為自訂Oak索引偵測到「沒有索引的查詢」警示 | 新文章 | 瞭解當在部署新的自訂Oak索引期間AEM as a Cloud Service中的自訂SQL-2查詢觸發了&#x200B;*未偵測到索引的查詢*&#x200B;警示時問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager as a Cloud Service中擷取及管理特定日期的錯誤記錄檔](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43451) | 新文章 | 瞭解當您需要AEM as a Cloud Service生產發佈錯誤記錄檔的特定日期和大型記錄檔時，手動擷取和關鍵字搜尋變得困難時的問題解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager中選取正確的內容片段和模型管理API索引套件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43474) | 新文章 | 瞭解當AEM中的內容片段和模型管理API索引套件不完整或過時導致缺少影響功能和效能的索引時，問題的解決方案。 |
| 2026 年 10 月 | [影像無法在Adobe Experience Manager as a Cloud Service中載入](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43507) | 新文章 | 瞭解當AEM as a Cloud Service中的影像因影像要求重複以302或304回應重新導向，且URL隨著重複路徑區段增加而無法載入時問題的解決方案。 |
| 2026 年 10 月 | 由於存放庫存取權杖許可權，[Cloud Manager分支選擇欄位為唯讀](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43517) | 新文章 | 瞭解當Cloud Manager中Fullstack開發管道的[!UICONTROL Source代碼]索引標籤上的[!UICONTROL 分支]選擇欄位為唯讀，且顯示連線至外部[!DNL GitLab]執行個體的存放庫有錯誤訊息時，此問題的解決方案。 |
| 2026 年 10 月 | [如何清除Adobe Experience Manager中不健康的工作流程執行個體](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43519) | 新文章 | 瞭解當AEM中不良或已完成的工作流程執行個體的累積降低系統健全性和工作流程執行個體UI回應速度，且UI顯示許多工作流程具有[!UICONTROL 不正常]狀態時，問題的解決方案。 |
| 2026 年 10 月 | [Edge Delivery Services：網域對應因網站驗證後來源不正確而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43534) | 新文章 | 瞭解在網站驗證和網域對應失敗後，Edge Delivery Services網站來源以`/well-known/adobe/cloudmanager-challenge.txt`路徑錯誤更新時問題的解決方案。 |
| 2026 年 10 月 | [瞭解Adobe Experience Manager as a Cloud Service中的可記帳內容要求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43548) | 新文章 | 瞭解當您想要瞭解並減少貴組織在AEM as a Cloud Service中使用計費內容請求時的問題解決方案。 |
| 2026 年 10 月 | [解決Adobe Experience Manager中的效能延遲與重複資料匯入工作失敗問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43550) | 新文章 | 瞭解當AEM中的大型或同時匯入導致效能延遲、匯入工作失敗並自動重新啟動，以及同一匯入的多個工作流程執行個體出現在紀錄中時，此問題的解決方案。 |
| 2026 年 10 月 | [將公用PDF從AEM Sites DAM移轉至AEM Assets傳遞URL時，SEO和索引的最佳作法](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43552) | 新文章 | 瞭解當您需要將公用PDF資產從AEM Sites DAM URL移轉至AEM as a Cloud Service中的AEM Assets傳送URL，而不會遺失搜尋引擎索引或SEO訊號時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service中[ACS AEM Commons 6.17.4的OSS掃描發現](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43555) | 新文章 | 瞭解當OSS掃描器（例如[!DNL Sonatype]）報告AEM as a Cloud Service中ACS AEM Commons 6.17.4相依性的CVE-2024-21490或CVE-2022-25844等發現時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service中[OSGi主控台存取失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43636) | 新文章 | 瞭解當嘗試在AEM as a Cloud Service中存取`/system/console`的OSGi主控台失敗，且您無法檢閱或修改OSGi設定或監視套件組合狀態時，此問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager as a Cloud Service中升級aem.js範本](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43651) | 新文章 | 瞭解當您想要將上游變更合併到`aem.js`在現有AEM as a Cloud Service專案中，並需要檢查自訂區塊、指令碼、預覽或發佈的影響時，該問題的解決方案。 |
| 2026 年 10 月 | [調查Adobe Experience Manager Assets存取記錄檔中的特殊許可權動作警示](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43654) | 新文章 | 瞭解當安全性監視工具偵測到AEM存取記錄專案，指出資產共用服務帳戶已執行特殊許可權動作時，此問題的解決方案。 |
| 2026 年 10 月 | [調查AEM TarMK冷待命中的記錄檔成長與同步處理失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43655) | 新文章 | 瞭解當AEM TarMK Cold Standby中待命執行個體的`tarmk-coldstandby.log`快速成長、磁碟空間不足、同步化失敗，以及記錄檔包含重複的&#x200B;*StackOverflowError*&#x200B;專案時，問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service中執行負載測試期間[監視發佈效能](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43659) | 新文章 | 瞭解當您載入測試AEM as a Cloud Service Publish層級，並需要評估流量增加對回應時間、錯誤和輸送量的影響時，問題的解決方案。 |
| 2026 年 10 月 | [調查AEM as a Cloud Service中缺少或空白使用者代理程式標頭的請求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43661) | 新文章 | 瞭解AEM as a Cloud Service的CDN記錄檔顯示大量要求遺失或空白「`User-Agent`」標頭時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service下載報告中缺少使用者身分識別欄位](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43727) | 新文章 | 瞭解當AEM as a Cloud Service Assets下載報告中[!UICONTROL 下載者]或[!UICONTROL 下載者使用者名稱]的值為空白時問題的解決方案。 |
| 2026 年 10 月 | [發佈的內容未在Adobe Experience Manager as a Cloud Service的CDN網域上更新](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43754) | 新文章 | 瞭解當AEM as a Cloud Service中的發佈內容變更在CDN網域URL上不可見，而作者環境正確顯示更新時，問題的解決方案。 |
| 2026 年 10 月 | [正在將AEM Forms從 [!DNL Red Hat JBoss] 移轉至Adobe套件組合 [!DNL JBoss]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43763) | 新文章 | 瞭解當您將AEM Forms從[!DNL Red Hat JBoss]移轉至Adobe套件式[!DNL JBoss]環境時，問題的解決方案，以及發生設定不符和部署問題。 |
| 2026 年 10 月 | [AEM as a Cloud Service： [!UICONTROL 轉譯]面板因動態媒體影像預設集設定而空白](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43769) | 新文章 | 瞭解當AEM as a Cloud Service Assets UI中的[!UICONTROL 轉譯]面板不顯示DAM資產的任何轉譯（即使轉譯二進位檔案存在於存放庫中）時，問題的解決方案。 |
| 2026 年 10 月 | [正在準備Adobe Experience Manager as a Cloud Service以進行高流量事件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43778) | 新文章 | 瞭解當您的組織託管大型註冊或促銷活動事件，這些事件對AEM as a Cloud Service產生大量流量，並且您需要保持生產基礎結構和Proxy通道穩定時，問題的解決方案。 |
| 2026 年 10 月 | 在AEMaaCS中上傳後，[Assets卡在前置處理狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43787) | 新文章 | 瞭解透過Workfront聯結器上傳至AEM as a Cloud Service的資產或手動長時間保持`PREPROCESSING`狀態的問題解決方案。 |
| 2026 年 10 月 | NIMU或Release Orchestrator在環境擁有期間[Cloud Manager部署逾時](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43811) | 新文章 | 瞭解當Cloud Manager部署記錄檔在`wait-for-env-ready`等步驟顯示延長期間以及AEM as a Cloud Service中的部署逾時時，問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager中移除自訂索引後，[大量參考處理器傳回零個結果](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43813) | 新文章 | 瞭解當您移除自訂`SlingOrderedFolder`索引後，AEM中的大量參考處理器公用程式針對資產查詢傳回零個結果時，此問題的解決方案。 |
| 2026 年 10 月 | [解決由於不必要的存放庫節點所導致AEM as a Cloud Service作者環境變慢的問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43820) | 新文章 | 瞭解當AEM as a Cloud Service作者環境出現頁面載入緩慢、Sites和Assets主控台延遲，以及由於不必要的節點出現在存放庫的根層級而難以編輯頁面時，該問題的解決方案。 |
| 2026 年 10 月 | [正在解決AEM Cloud Manager CDN設定部署中的YAML剖析錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43847) | 新文章 | 瞭解在部署`cdn.yaml`期間發生YAML剖析錯誤（即使檔案在外部驗證器中看起來有效）時，Cloud Manager管道失敗的問題解決方案。 |
| 2026 年 10 月 | 由於孤立的JCR版本參考，[AEM Guides輸出產生失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43848) | 新文章 | 瞭解當DITA map的AEM Guides輸出產生未完成或持續卡住，且錯誤記錄包含&#x200B;*javax.jcr.version.VersionException：無此版本*&#x200B;時，此問題的解決方案。 |
| 2026 年 10 月 | [在允許編輯存取AEM中的體驗片段元件時，限制新增、移動和刪除](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43941) | 新文章 | 瞭解當使用者必須編輯AEM中現有體驗片段元件的內容但不得新增、移動或刪除元件時，問題的解決方案。 |
| 2026 年 10 月 | [體驗片段頁面仍鎖定在Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43945) | 新文章 | 瞭解當AEM as a Cloud Service中的體驗片段頁面保持鎖定狀態，且即使具有適當許可權的使用者，也無法使用[!UICONTROL 解除鎖定]按鈕來解除鎖定時，此問題的解決方案。 |
| 2026 年 10 月 | [無法從Adobe Experience Manager Sites中的語言主版分離即時副本](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43947) | 新文章 | 瞭解從AEM Sites中的語言主版分離即時副本時失敗的問題，以防止在轉出和大量發佈期間移除不需要的頁面。 |
| 2026 年 10 月 | [AEM as a Cloud Service：間歇性遺失Adobe I/O頁面版本事件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43962) | 新文章 | 瞭解當AEM as a Cloud Service中的某些頁面版本斷斷續續無法傳送Adobe I/O頁面版本事件(`aem.sites.page.versioned`)時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：原生Oak索引和QueryBuilder搜尋的授權和使用情況](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43974) | 新文章 | 瞭解當您打算從外部搜尋引擎移轉至原生Oak索引和AEM as a Cloud Service中的QueryBuilder API，並需要確認授權成本和使用量限制時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM內容轉移工具擷取金鑰驗證期間發生&#x200B;[*連線失敗*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43981) | 新文章 | 瞭解當AEM內容轉移工具UI中的擷取金鑰驗證失敗，且網路回應顯示`validationSuccess: false`且發生&#x200B;*連線失敗*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中協調刪除內容片段節點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43984) | 新文章 | 瞭解當您需要從AEM as a Cloud Service生產製作、製作、發佈和預覽環境中刪除大量內容片段節點和相關DAM路徑時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：大型網站的內容復製作業可能需要較長的時間](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43991) | 新文章 | 瞭解當AEM as a Cloud Service中的大型網站內容復製作業需要數小時才能完成，且Cloud Manager中的進度百分比在很長一段時間內維持較低時，此問題的解決方案。 |
| 2026 年 10 月 | [未在Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44004)中部署自訂cq:AuditEvent索引 | 新文章 | 瞭解當目標`cq:AuditEvent`的自訂Oak索引出現在本機AEM as a Cloud Service SDK的`/oak:index`中，但在部署後出現在Cloud Service環境中時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service： Sites產品設定檔使用者看不到Sites主控台](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44089) | 新文章 | 瞭解當在Adobe Admin Console中指派到網站產品設定檔的使用者成功向AEM as a Cloud Service驗證但看不到Sites主控台時，問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets：編輯含有特殊字元的標籤時標題欄位遺失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44330) | 新文章 | 瞭解當您在標籤標題中使用某些特殊字元後重新開啟標籤以在AEM Assets中編輯時，[!UICONTROL 標題]欄位顯示為空白時問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service中發佈後，[已刪除的網站設定仍保留在發佈上](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48672) | 新文章 | 瞭解當您從AEM as a Cloud Service作者和發佈的網站設定頁面中刪除的設定節點仍然顯示在發佈上時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：僅指派自訂中繼資料表單給內容片段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50580) | 新文章 | 瞭解當您需要在Assets檢視中僅將自訂中繼資料表單套用至內容片段，而不是套用至AEM as a Cloud Service中相同資料夾中的頁面型別資產時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Dispatcher：從生產回應中移除X-Vhost和X-Dispatcher標頭](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50974) | 新文章 | 瞭解當您AEM 6.5 LTS生產網站的HTTP回應包含`x-vhost`和`x-dispatcher`標頭時問題的解決方案。 |
| 2026 年 10 月 | [AEMaaCS：內容片段發佈API因無效片段而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51104) | 新文章 | 瞭解在AEM as a Cloud Service中使用`/adobe/sites/cf/fragments/publish` API發佈內容片段時，無法將片段推送至預覽或發佈環境，且錯誤記錄中出現警告時問題的解決方案。 |
| 2026 年 10 月 | [AEM 6.5 LTS：在JEE和OSGi部署中需要32位元 [!DNL Linux] 共用程式庫](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51160) | 新文章 | 瞭解當您準備在[!DNL Linux]上部署AEM 6.5 LTS並需要確認檔案中列出的32位元[!DNL Linux]共用程式庫是否仍為必要時，此問題的解決方案。 |
| 2026 年 10 月 | [AEMaaCS：連線的Assets和內容片段資產同步](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51449) | 新文章 | 瞭解當您不確定在AEM as a Cloud Service中使用內容片段時，資產（例如影像）如何從AEM Assets同步到AEM Sites的問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：工作流程執行個體在完成後仍處於[!UICONTROL 執行中]狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51642) | 新文章 | 瞭解當AEM as a Cloud Service中的工作流程執行個體成功完成但仍列在執行中的執行個體下，且資產繼續顯示[!UICONTROL 工作流程中]徽章時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service和PHP漏洞CVE-2026-109618和CVE-2026-109619](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-51874) | 新文章 | 瞭解當您需要確定PHP漏洞CVE-2026-109618和CVE-2026-109619是否影響AEM as a Cloud Service時的問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service中處理視訊資產後遺失[Dynamic Media節點](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42459) | 新文章 | 瞭解當您在AEM as a Cloud Service中上傳及處理的部分視訊資產沒有預期的Dynamic Media節點或中繼資料屬性（例如`dam:scene7ID`）時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets：未針對副檔名不正確的資產產生智慧型裁切轉譯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43289) | 新文章 | 瞭解問題的解決方案，其原因是在您執行更新中繼資料工作流程後，部分AEM Assets未產生智慧型裁切轉譯，且由於擴充功能為`.jpg`但實際為WEBP格式，因此重新處理這些轉譯。 |
| 2026 年 10 月 | 登入AEM Assets後[發生未預期的熒幕重新導向](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43331) | 新文章 | 瞭解當使用者在登入AEM Assets後間歇性地重新導向至主要Assets登陸頁面以外的熒幕時問題的解決方案。 |
| 2026 年 10 月 | [部分AEM Assets影像的WebP轉譯檔案大於JPEG檔案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43376) | 新文章 | 瞭解當使用AEM Assets處理設定檔產生的WebP轉譯大於相同來源影像和畫素維度的對應JPEG轉譯時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service中的Dynamic Media視訊處理因「NeedsReupload」和SmartCrop錯誤而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43492) | 新文章 | 瞭解當AEM as a Cloud Service中的Dynamic Media視訊資產無法處理、保持在`NeedsReupload`或`process failed`狀態，且`dam:scene7Failure`屬性報告找不到工作結果或失敗訊息時，此問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager Assets中將資產中繼資料匯出為CSV](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43542) | 新文章 | 瞭解當您需要AEM Assets的資產中繼資料來進行報告或下游處理，但在搜尋結果或集合檢視中看不到CSV匯出選項時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets [!UICONTROL 參考]邊欄未顯示所有資產參考](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43544) | 新文章 | 瞭解當AEM Assets資產屬性中的[!UICONTROL 參考]邊欄顯示的網站頁面參考比預期的零或更少，而移動或取消發佈工作流程列出時，問題的解決方案。 |
| 2026 年 10 月 | 未針對AEM Assets中的影像資產產生[DPI中繼資料屬性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43657) | 新文章 | 瞭解未針對您上傳至AEM Assets的影像資產產生或填入`tiff:pixelDpi`中繼資料屬性時問題的解決方案。 |
| 2026 年 10 月 | [大量資產移轉期間，連線的Assets面板載入或逾時問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43930) | 新文章 | 瞭解當AEM Assets中的連線Assets面板無限期載入時，或在具有受限制DAM許可權的一般使用者進行大量資產移轉期間傳回&#x200B;*閘道逾時*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [列舉下拉式清單選項未由AEM內容片段模型中其他欄位篩選](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43119) | 新文章 | 瞭解當您需要AEM內容片段模型的一個列舉下拉式欄位中的選項取決於另一個欄位中的選擇時，問題的解決方案。 |
| 2026 年 10 月 | [無法刪除失敗的AEM Cloud Manager開發環境且未發行點數](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42456) | 新文章 | 瞭解在無法透過UI或API刪除失敗的AEM Cloud Manager開發環境並且其開發環境點數未發佈時問題的解決方案。 |
| 2026 年 10 月 | [AEM Cloud Manager管道在部署步驟失敗，出現&#x200B;*HELM_RELEASE_FAILED*&#x200B;和503錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42815) | 新文章 | 瞭解當AEM Cloud Manager管道執行在部署步驟一致失敗，且在轉出期間發生&#x200B;*HELM_RELEASE_FAILED*&#x200B;錯誤和發佈健康情況檢查報告HTTP 503錯誤時問題的解決方案。 |
| 2026 年 10 月 | [排程有關部署的AEM as a Cloud Service維護更新，並驗證休眠狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42817) | 新文章 | 瞭解在部署期間觸發自動AEM as a Cloud Service維護發行，且中繼和生產環境標籤為休眠，延遲部署驗證時，該問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager as a Cloud Service中管理發布層使用者資料持續性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42941) | 新文章 | 瞭解在環境重建或Cloud Manager部署後，AEM as a Cloud Service發佈層上的使用者帳戶或群組成員資格未保留時問題的解決方案。 |
| 2026 年 10 月 | [透過串流、轉送或Java棧疊CDN記錄檔存取AEM Edge功能記錄檔](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43083) | 新文章 | 瞭解Edge函式執行階段記錄檔未在Cloud Manager中列為單獨的AEM服務記錄檔型別，且您需要找到存取這些記錄檔的適當方式時，此問題的解決方案。 |
| 2026 年 10 月 | [解決自訂UI測試期間由於ESM/CommonJS相容性而導致AEM Cloud Manager部署失敗的問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43171) | 新文章 | 瞭解當AEM Cloud Manager部署管道在自訂UI測試步驟期間失敗，並出現&#x200B;*ERR_REQUIRE_ESM等錯誤時，此問題的解決方案：必須使用匯入來載入ES模組*。 |
| 2026 年 10 月 | AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43228)中的Cloud Manager部署因空白dispatcher.zip而失敗 | 新文章 | 瞭解當使用`ignoreWebTierConfig=true`設定的完整棧疊管道在AEM as a Cloud Service中產生空白`dispatcher.zip`並套用它導致部署錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | 中繼環境中的[AEM Cloud Manager Dispatcher部署管道速度緩慢](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43315) | 新文章 | 瞭解當AEM Cloud Manager Dispatcher部署管道在中繼轉出期間比平常花費更長的時間且沒有明確錯誤時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中將Cloud Manager可靠性評等從C改善為A](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43469) | 新文章 | 瞭解當Cloud Manager管道報告C的可靠性評等，而程式碼品質報告在AEM as a Cloud Service中識別多個OakPAL錯誤發現時，該問題的解決方案。 |
| 2026 年 10 月 | [無法更新網域對應的SSL憑證（AEM Cloud Manager中只有一個憑證）](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43523) | 新文章 | 瞭解當您在AEM Cloud Manager中更新網域對應的SSL憑證且重新選取它不會將更新的憑證推送到CDN時，選擇下拉式清單中只顯示一個憑證時問題的解決方案。 |
| 2026 年 10 月 | [正在解決AEM as a Cloud Service中CDN快取清除的&#x200B;*未授權清除*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43800) | 新文章 | 瞭解當AEM as a Cloud Service中的CDN清除請求因&#x200B;*未授權清除而失敗時問題的解決方案。 請透過設定管道設定PURGE金鑰。* 錯誤，即使設定管道成功完成。 |
| 2026 年 10 月 | 在Adobe Experience Manager中進行NIMU升級期間，[Cloud Manager部署似乎卡住](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43808) | 新文章 | 瞭解當AEM Cloud Manager部署在`wait-for-env-ready`步驟暫停並在非中斷維護升級(NIMU)進行中時似乎無限期執行時的問題解決方案。 |
| 2026 年 10 月 | [無法在Adobe Experience Manager Cloud Manager中載入Content AI來源索引標籤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43852) | 新文章 | 瞭解當Cloud Manager中的[!UICONTROL Content AI來源]索引標籤無法載入並顯示&#x200B;*發生錯誤 — 我們無法載入您的內容來源時，此問題的解決方案。 請稍後再試。* 」錯誤。 |
| 2026 年 10 月 | [Cloud Manager API傳回&#x200B;*API金鑰無效* (403003)錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50713) | 新文章 | 瞭解當對Cloud Manager API的呼叫傳回&#x200B;*API金鑰無效* (403003)錯誤，針對來自未訂閱Cloud Manager API的Adobe Developer Console專案的認證時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM Cloud Manager：中繼環境不適用於僅設定非生產管道](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51106) | 新文章 | 瞭解當您在AEM Cloud Manager中建立用於部署`/config`變更的非生產管道時，中繼環境未出現在環境選擇器中時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：輸出IP變更和IP允許清單需求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43302) | 新文章 | 瞭解當您的傳出IP位址變更，並且來自未列入允許清單之新IP的流量無法連線至AEM as a Cloud Service或Workfront時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service中產生[檔案失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42927) | 新文章 | 瞭解當AEM as a Cloud Service生產環境中的檔案產生工作流程失敗，且記錄檔對`/ims/exchange/jwt`的POST請求顯示HTTP 400錯誤且未傳回存取權杖時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Forms as a Cloud Service：最適化Forms規則編輯器中沒有程式碼編輯器](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43336) | 新文章 | 瞭解當內部部署AEM Forms的最適化Forms規則編輯器中可用的程式碼編輯器在AEM Forms as a Cloud Service中不存在時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM最適化Forms中具有最低重複次數和可見度規則的可重複面板行為](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43739) | 新文章 | 瞭解當在AEM Adaptive Forms核心元件的可重複面板上設定[!UICONTROL 最小重複次數]為`0`時，不會產生零執行個體的初始轉譯，且顯示/隱藏規則無法可靠地控制每個執行個體時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM Sites環境中處理差異時出現作者模式錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-41834) | 新文章 | 瞭解在較低的AEM as a Cloud Service環境中內聯顯示元件錯誤，但導致整個頁面在較高環境中無法在作者模式下呈現時問題的解決方案。 |
| 2026 年 10 月 | [AEM Sites：新編輯器中的[!UICONTROL 重新命名]按鈕不會重新命名內容片段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42463) | 新文章 | 瞭解當AEM Sites新編輯器中的[!UICONTROL 重新命名]按鈕似乎完成但未變更內容片段名稱時問題的解決方案。 |
| 2026 年 10 月 | [無法直接從AEM as a Cloud Service中的網站主控台複製網站資產詳細資訊](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42892) | 新文章 | 瞭解當您在移轉至AEM as a Cloud Service後無法直接從Sites主控台反白顯示和複製網站資產詳細資訊（例如標題、名稱、上次修改時間和發佈時間）時，該問題的解決方案。 |
| 2026 年 10 月 | [流量尖峰警報出現在AEM as a Cloud Service中的來源](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43103) | 新文章 | 瞭解當您在AEM as a Cloud Service Sites生產環境中收到自動警報，指出來源有流量尖峰時，該問題的解決方案。 |
| 2026 年 10 月 | [功能分支程式碼變更未同步至AEM Cloud Service Universal Editor中的作者](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43235) | 新文章 | 瞭解當CSS或[!DNL JavaScript]推送至功能分支的變更出現在分支的預覽URL上，但未在AEM Author上的通用編輯器畫布中出現或大幅延遲時，該問題的解決方案。 |
| 2026 年 10 月 | [GraphQL持續查詢未載入AEM作者執行個體](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43237) | 新文章 | 瞭解當持久查詢清單未在GraphQL編輯器中的Dispatcher 6.5 LTS Managed Services Author執行個體在AEM後面載入，同時在Publisher上正確載入時，問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43364)中發生GraphQL持續查詢的CORS錯誤 | 新文章 | 瞭解當瀏覽器向AEM as a Cloud Service中的GraphQL持續查詢端點報告跨原始碼請求的CORS錯誤，因為CDN回應缺少`Access-Control-Allow-Origin`標題時，此問題的解決方案。 |
| 2026 年 10 月 | [修正AEM as a Cloud Service中GraphQL持續查詢遺漏的CORS標頭](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43368) | 新文章 | 瞭解當AEM as a Cloud Service中GraphQL持續查詢的重複跨來源請求收到快取CDN回應而沒有必要的`Access-Control-Allow-Origin`標頭時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM中進行語言複製時，體驗片段中內嵌的RTF連結不會重寫](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43374) | 新文章 | 瞭解當AEM中的語言副本之後，體驗片段中內嵌在RTF元件中的URL仍指向來源語言頁面時，此問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager中建立內容片段內容還原和未預期的版本](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43460) | 新文章 | 瞭解當AEM中的內容片段內容在更新後恢復到舊版本，並且每次在不變更的情況下開啟和關閉片段會建立新版本時問題的解決方案。 |
| 2026 年 10 月 | AEM Site Optimizer設定中缺少[[!DNL Jira] 整合區段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43562) | 新文章 | 瞭解當AEM Sites Optimizer [!UICONTROL 設定]頁面上不再顯示授權[!DNL Jira]整合區段時問題的解決方案。 |
| 2026 年 10 月 | [改善網路狀況不佳時AEM as a Cloud Service中的通用編輯器效能](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43729) | 新文章 | 瞭解當AEM as a Cloud Service中的通用編輯器回應緩慢、畫布更新延遲，或當作者使用高延遲或低頻寬網路時出現逾時對話方塊時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Cloud Sites：媒體模組元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44393)中未呈現內文內容 | 新文章 | 瞭解當媒體模組元件中的內文(RTE)內容未針對已發佈AEM Cloud Sites頁面上的使用者呈現，而其在製作和預覽中卻如預期顯示時，問題的解決方案。 |
| 2026 年 10 月 | [在 [!DNL jackson-databind] 升級之後，解決還原序列化失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-48665) | 新文章 | 瞭解當AEM Sites中的表單在升級[!DNL jackson-databind]後無法載入且錯誤訊息包含參考`PropertyNamingStrategy$SnakeCaseStrategy`的&#x200B;*TypeNotPresentException*&#x200B;時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM中匯出內容片段後[語言變體重疊](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43252) | 新文章 | 瞭解當從AEM匯出後，不同語言的內容片段在Adobe Target中顯示為相同的選件時，因為它們共用相同的Target選件ID，此問題的解決方案。 |
| 2026 年 10 月 | [疑難排解AEM Assets傳輸中遺失的Workfront中繼資料](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43559) | 新文章 | 瞭解當從Workfront傳送的檔案出現在AEM Assets中，但一或多個預期的對應中繼資料值為空白時，問題的解決方案。 |
| 2026 年 10 月 | 在AEM Guides publishditamap工作流程期間進行[動態基準線重新評估](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42346) | 新文章 | 瞭解當您需要瞭解如何在AEM Guides中的`publishditamap`工作流程期間於發佈時重新評估動態基準時，此問題的解決方案。 |
| 2026 年 10 月 | [疑難排解Adobe Experience Manager 6.5.24](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43298)中的Java棧積和Metaspace記憶體不足問題 | 新文章 | 瞭解當AEM 6.5.24 Author和Publisher執行個體無回應或因重複&#x200B;*java.lang.OutOfMemoryError：棧積或Metaspace使用率增加時，Java棧積空間*&#x200B;錯誤而當機的解決方案。 |
| 2026 年 10 月 | [在安全性修補程式之後，在AEM 6.5中驗證 [!DNL Handlebars.js] 4.7.7移除或升級](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43340) | 新文章 | 瞭解內部部署AEM 6.5的安全性掃描在您針對漏洞套用安全性修補程式後繼續偵測[!DNL Handlebars.js] 4.7.7時問題的解決方案。 |
| 2026 年 10 月 | [解決AEM 6.5製作速度緩慢及因停滯的[!UICONTROL 測試連線]執行緒所導致的發佈作業失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43427) | 新文章 | 瞭解當AEM 6.5 Author執行個體緩慢或無回應、發佈至Publisher失敗或延遲，以及執行緒傾印顯示多個停滯復寫[!UICONTROL 測試連線]執行緒時問題的解決方案。 |
| 2026 年 10 月 | [AEM 6.5 SP21導覽無回應，因為JavaScript縮制失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43448) | 新文章 | 瞭解當AEM 6.5 SP21中的主控台導覽和使用者圖示動作在受影響的發佈伺服器上未回應，且記錄為使用者端程式庫請求顯示重複HTTP 500錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | [解決啟動AEM Forms Designer 6.5時遺失的DLL錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43410) | 新文章 | 瞭解當AEM Forms Designer 6.5 （32位元）無法在[!DNL Windows]上啟動且發生錯誤&#x200B;*因為您的電腦遺失DLL_NAME.dll，程式無法啟動*&#x200B;時，此問題的解決方案。 |
| 2026 年 10 月 | [S7播放器中的視訊字幕未於正確時間消失](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-30379) | 新文章 | 瞭解當S7 (Scene7)視訊播放器中的視訊字幕未在WebVTT結束時間消失並保持可見直到出現下一個字幕時問題的解決方案。 |
| 2026 年 10 月 | 由於遺失SSL使用者端憑證驗證處理常式，[AEM 6.5.1中的MSSL復寫失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43123) | 新文章 | 瞭解當AEM 6.5.1中的雙向SSL (MSSL)復寫失敗並出現&#x200B;*401未獲授權*&#x200B;錯誤時（即使HTTPS以及KeyStore和TrustStore已正確設定），問題的解決方案。 |
| 2026 年 10 月 | [AEM Managed Services：透過OSGi設定在DAM中啟用SVG擷取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-31770) | 新文章 | 瞭解當您在AEM Managed Services上將SVG檔案上傳至DAM時，這些檔案遭到拒絕時的問題解決方案。 |
| 2026 年 10 月 | [疑難排解 [!DNL YouTube] Adobe Experience Manager Assets中的發佈問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42133) | 新文章 | 瞭解當AEM DAM中可見視訊資產，但未出現在已連線的[!DNL YouTube]頻道上，且沒有明確的錯誤訊息或上傳狀態時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM Assets中產生PDF和HTML5輸出期間[解決&#x200B;*DXML_MESSAGE_0002*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43356) | 新文章 | 瞭解當AEM Assets中的PDF和HTML5輸出搭配發佈微服務時斷時續地無法產生&#x200B;*DXML_MESSAGE_0002 (HTTP 400)*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [存取Adobe Experience Manager Assets中的資產活動和稽核記錄](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43436) | 新文章 | 瞭解當您在AEM Assets中需要檢閱資產動作（例如上傳、編輯、刪除和共用），包括使用者和每個動作的記錄日期時，問題的解決方案。 |
| 2026 年 10 月 | [依中繼資料欄位自訂AEM Assets Insights儀表板篩選器](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43627) | 新文章 | 瞭解當您在AEM Assets前瞻分析儀表板中無法依自訂中繼資料欄位（例如資產型別、集合或設計工具）篩選或分組下載或檢視計數時，問題的解決方案。 |
| 2026 年 10 月 | [使用編輯器2.0](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43685)在AEM Assets作者模式中啟用內嵌XML註解 | 新文章 | 瞭解當校訂員和作者需要在AEM Assets作者模式下使用Editor 2.0新增內嵌XML註解時，該問題的解決方案，但預設僅在檢閱者模式下提供註解。 |
| 2026 年 10 月 | [AEM Dynamic Media：影像以WebP傳送時強制PNG輸出](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43752) | 新文章 | 瞭解當針對PNG輸出設定的AEM Dynamic Media預設集影像以WebP形式傳送時，即使在您將`bfc=off`引數新增到預設集後，問題的解決方案。 |
| 2026 年 10 月 | [由於音訊轉碼器不相容，Dynamic Media視訊無法在 [!DNL Firefox] 中播放](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43859) | 新文章 | 瞭解使用現成可用視訊預設集編碼的Dynamic Media視訊在[!DNL Google Chrome]和[!DNL Microsoft Edge]中運作時，無法在[!DNL Mozilla Firefox]中載入或播放時問題的解決方案。 |
| 2026 年 10 月 | Adobe Express中有限授權使用者的[AEM Assets資料夾顯示為空白](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43896) | 新文章 | 瞭解當人員指派了有限授權且傳遞產品設定檔在Adobe Express中看到空的AEM Assets資料夾時，問題的解決方案。 |
| 2026 年 10 月 | [自訂子網域未顯示在AEM Assets傳遞URL的[!UICONTROL 複製URL]中](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43904) | 新文章 | 瞭解當AEM Assets中的[!UICONTROL 複製URL]顯示預設傳遞URL而不是您設定的自訂子網域時，問題的解決方案。 |
| 2026 年 10 月 | [在自訂AEM工作流程中排除頁面發佈的體驗片段](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43129) | 新文章 | 瞭解當自訂AEM Sites頁面發佈工作流程使用頁面發佈參考的體驗片段時，即使作者按照單獨的排程管理和發佈這些片段，該問題的解決方案。 |
| 2026 年 10 月 | 移轉後[AEM存放庫搜尋未傳回任何包含DITA Map或主題篩選器的結果](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42828) | 新文章 | 瞭解當您移轉至新的內部部署AEM 6.5 LTS執行個體後，使用DITA Map或DITA主題篩選器進行存放庫搜尋時未傳回任何結果的問題解決方案，同時不使用這些篩選器進行搜尋。 |
| 2026 年 10 月 | [AEM Workfront增強型聯結器錯誤： *找不到此雲端服務的連線設定*](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43797) | 新文章 | 瞭解當您儲存聯結器設定且此雲端服務的&#x200B;*找不到連線設定*&#x200B;錯誤出現後，AEM Workfront增強型聯結器整合失敗的問題解決方案。 |
| 2026 年 10 月 | [AEM Cloud Manager生產部署在長時間執行後失敗，並出現系統問題錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43806) | 新文章 | 瞭解當AEM Cloud Manager生產部署持續進行數小時、發生一般系統問題錯誤而失敗並封鎖後續部署時的問題解決方案。 |
| 2026 年 10 月 | [AEM Cloud Manager部署因Oak索引版本衝突而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43834) | 新文章 | 瞭解當AEM Cloud Manager部署在重新索引步驟期間失敗，並出現&#x200B;*無法比較索引*&#x200B;錯誤時，因為當具有更高主要版本的索引存在時，無法新增新的自訂索引，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM Managed Services中藍綠色部署期間，將綠色發佈執行個體擴展至8XL](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46113) | 新文章 | 瞭解在作用中Cloud Manager藍/綠部署期間，您無法在AEM Managed Services中將綠色發佈執行個體擴展到8XL時問題的解決方案。 |
| 2026 年 10 月 | 升級AEM Forms後[修正還原序列化錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-41270) | 新文章 | 瞭解當您在[!DNL IBM WebSphere]上將AEM Forms JEE升級為6.5.25後，在伺服器啟動和Configuration Manager執行期間出現大量&#x200B;*類別*&#x200B;不允許還原序列化錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | 升級為 [!DNL Windows Server 2022]&#x200B;[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43370)後AEM Forms冒煙測試失敗 | 新文章 | 瞭解當您從[!DNL Windows Server 2019]升級為[!DNL Windows Server 2022]後，AEM Forms煙霧測試失敗且檔案產生無法運作的問題解決方案。 |
| 2026 年 10 月 | [AEM Forms 6.5 LTS支援 [!DNL Java] 8/11使用者端](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44564) | 新文章 | 在不清楚使用AEM Forms 6.5 LTS的[!DNL Java 8]和[!DNL Java 11]使用者端作業是否屬於支援和QA測試的範圍時，瞭解此問題的解決方案。 |
| 2026 年 10 月 | [要求Adobe Experience Manager Forms 6.5的支援延長保固期](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-47899) | 新文章 | 瞭解貴組織在發佈的延長支援結束日期後需要AEM Forms 6.5支援的問題解決方案。 |
| 2026 年 10 月 | 在AEM雲端網站[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43408)中，json2html服務傳回&#x200B;*未獲授權*&#x200B;錯誤 | 新文章 | 瞭解當您在AEM Cloud Sites中設定內容覆蓋時，對json2html服務的POST要求傳回&#x200B;*未獲授權*&#x200B;錯誤，即使初始覆蓋設定成功時，此問題的解決方案。 |
| 2026 年 10 月 | [正在解決單一AEM發佈執行個體上由於OSGi套件組合不一致而發生的HTTP 500錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43421) | 新文章 | 瞭解在一個AEM Managed Services發佈執行個體傳回多個應用程式URL上的大量HTTP 500錯誤，而其他發佈執行個體正常提供流量時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM中使用statfileslevel設定Dispatcher快取失效範圍](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43432) | 新文章 | 瞭解當您想要在單一網站子樹狀結構下發佈內容，以僅使該網站在AEM Dispatcher中的快取內容失效，而不會使獨立的同層網站子樹狀結構失效時，此問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager Sites中依群組限制體驗片段刪除動作可見性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43444) | 新文章 | 瞭解當體驗片段的[!UICONTROL 刪除]動作可見於主要AEM Sites體驗片段主控台中的所有使用者（不論群組成員資格為何）時，此問題的解決方案。 |
| 2026 年 10 月 | AEM智慧標籤中缺少&#x200B;[*服務URL*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43175) | 新文章 | 瞭解當AEM LTS中的智慧標籤無法標籤資產且記錄顯示&#x200B;*服務URL遺失*&#x200B;警告時，問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43271)中處理 [!DNL Underscore.js] 和 [!DNL jQuery] 的安全性掃描發現 | 新文章 | 瞭解當AEM 6.5.x報告[!DNL Underscore.js] 1.13.4 (CVE-2026-27601)和[!DNL jQuery] 1.12.4具有多個漏洞的安全掃描時，問題的解決方案。 |
| 2026 年 10 月 | AEM LTS升級及內容重新整理後[信任存放區還原失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-46961) | 新文章 | 瞭解當AEM LTS升級且內容從生產環境重新整理至開發環境、SAML驗證受到影響，且無法透過HTTPS存取AEM作者登入頁面後，信任存放區無法還原的問題解決方案。 |
| 2026 年 10 月 | [Adobe Experience Manager： AEM 6.5 LTS SP1、SP2和SP3](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50991)的存放庫需求 | 新文章 | 瞭解當AEM 6.5 LTS SP1、SP2和SP3中的已知問題損毀存放庫並導致&#x200B;*SegmentNotFoundException* (SNFE)時，問題的解決方案。 |
| 2026 年 10 月 | 在AEM 6.5 LTS升級期間的[MongoMK Author叢集拓撲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43416) | 新文章 | 瞭解在就地升級到AEM 6.5 LTS期間，當指示您將MongoMK Author叢集減少到一個使用中的作者執行個體，並將[!DNL MongoDB]復本集減少到一個成員，以及您是否需要知道這從技術上講是必要的，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Dispatcher：正在透過排清快取解決遺漏的內容](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-41832) | 新文章 | 瞭解當您在AEM中發佈的內容更新未出現在某些已上線的網站上，且在不同網站路徑中出現不一致時，此問題的解決方案。 |
| 2026 年 10 月 | [解決AEM Cloud Service中因自訂索引設定造成的頁面作業效能問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42087) | 新文章 | 瞭解當AEM Cloud Service中的頁面移動、刪除、複製或語言復製作業花費異常久的時間或未完成，並封鎖內容製作時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中解決SMTP連線失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42399) | 新文章 | 瞭解當從AEM as a Cloud Service傳送至外部SMTP端點的電子郵件因連線逾時而失敗，且記錄顯示&#x200B;*MailConnectException*&#x200B;和&#x200B;*SocketTimeoutException*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42454)中建立IMS使用者失敗，發生未受信任或未申請的網域錯誤 | 新文章 | 瞭解當使用者在AEM中針對來自特定網域的電子郵件地址建立失敗，且發生IMS錯誤（例如&#x200B;*邀請使用者來自其他組織擁有的auth src*&#x200B;或&#x200B;*在請求中找不到有效使用者*）時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM作者自訂servlet頁面卡在Experience Cloud Shell中的載入旋轉圖上](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42461) | 新文章 | 瞭解當透過AEM Shell iframe存取時，Experience Cloud Author中的自訂servlet頁面仍隱藏在載入旋轉圖中，同時直接存取servlet URL也可正常運作時，此問題的解決方案。 |
| 2026 年 10 月 | 在AEM中設定預覽IP允許清單後，[解決&#x200B;*403存取遭拒*&#x200B;個錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42490) | 新文章 | 瞭解當您在Cloud Manager中將特定IP位址新增至預覽IP允許清單後，存取AEM as a Cloud Service預覽服務仍傳回&#x200B;*403不允許的*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM收件匣通知計數未在讀取或完成專案後立即更新](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42711) | 新文章 | 瞭解當您讀取或完成收件匣專案後，全域標題中的AEM收件匣通知徽章未立即更新時，該問題的解決方案。 |
| 2026 年 10 月 | [疑難排解AEM as a Cloud Service Developer Console中的503和未知錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42755) | 新文章 | 瞭解當舊版AEM as a Cloud Service Developer Console傳回&#x200B;*503服務無法使用*，而新Developer Console顯示未知錯誤，且OSGi套件組合檢視中未列出套件組合時，此問題的解決方案。 |
| 2026 年 10 月 | [允許列出具有專用輸出IP的AEM as a Cloud Service輸出流量](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42864) | 新文章 | 瞭解當外部服務在接受來自AEM as a Cloud Service的連線之前需要穩定的來源IP，並且您無法仰賴AEM的預設傳出IP （因為它可以變更）時，該問題的解決方案。 |
| 2026 年 10 月 | [遺失代理金鑰時清除大量快取的AEM內容](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42874) | 新文章 | 瞭解當AEM as a Cloud Service CDN中舊版快取物件沒有新的`Surrogate-Key`標題，因此使用該索引鍵清除不會使其無效，且不希望完全的CDN清除時問題的解決方案。 |
| 2026 年 10 月 | [識別Adobe Experience Manager as a Cloud Service中主要和次要區域的專用輸出IP](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42884) | 新文章 | 瞭解當程式主機名稱的DNS查詢傳回一個IP位址，而且您需要為AEM as a Cloud Service中每個已設定的發佈區域識別專用輸出IP時，問題的解決方案。 |
| 2026 年 10 月 | [[!DNL Azure Blob] 記錄檔轉送未在AEM as a Cloud Service中建立日期分割資料夾](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42888) | 新文章 | 瞭解當AEM as a Cloud Service將記錄轉送到[!DNL Azure Blob Storage]會將檔案儲存在記錄型別資料夾，而非日期分割資料夾下時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service環境在Developer Console中顯示為休眠](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43093) | 新文章 | 瞭解當AEM as a Cloud Service環境在較新的Developer Console中顯示為[!UICONTROL 休眠]狀態時問題的解決方案，即使它們保持活動並可供存取。 |
| 2026 年 10 月 | 在AEM as a Cloud Service中，[DAM資產保持處理狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43097) | 新文章 | 瞭解當AEM as a Cloud Service中上傳的資產保持在[!UICONTROL 處理]狀態、未產生轉譯、無法發佈資產且未產生Scene7 URL時，此問題的解決方案。 |
| 2026 年 10 月 | [[!DNL Lighthouse] 報告未在AEM as a Cloud Service](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43110)中開啟或從「體驗稽核」下載 | 新文章 | 瞭解當您無法從AEM as a Cloud Service中的[!UICONTROL 體驗稽核]報告開啟或下載[!DNL Lighthouse]分數時，問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：存取資產報告需要系統管理員許可權](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43127) | 新文章 | 瞭解當`/content/dam`上具有`jcr:all`許可權的AEM as a Cloud Service使用者無法存取[!UICONTROL 工具] > [!UICONTROL Assets] > [!UICONTROL 報告]時，此問題的解決方案。 |
| 2026 年 10 月 | [無法下載Adobe Experience Manager as a Cloud Service中的歷史存取記錄檔](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43134) | 新文章 | 瞭解當特定歷史日期的發佈、Dispatcher或其他AEM as a Cloud Service環境記錄檔無法在Cloud Manager中下載時，問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：內容片段觸控式UI編輯器中的複合欄位編輯限制](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43168) | 新文章 | 瞭解當內容片段中的複合欄位在AEM as a Cloud Service內容片段觸控式UI編輯器中保持可編輯狀態並且未強制執行預期的編輯限制時，問題的解決方案。 |
| 2026 年 10 月 | 在AEM的產品詳細資料頁面上切換產品設定時，出現[灰色方塊](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43173) | 新文章 | 瞭解當AEM產品詳細資料頁面上的主要產品影像在產品設定之間切換時新影像載入之前短暫顯示灰色方塊時問題的解決方案。 |
| 2026 年 10 月 | [AEM Cloud中的排程啟動由於巢狀啟動結構而未發佈](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43179) | 新文章 | 瞭解當從AEM as a Cloud Service中的其他啟動專案建立的排程啟動專案未於設定時間發佈且來源頁面未更新時，此問題的解決方案。 |
| 2026 年 10 月 | [影像載入失敗，因為AEMaaCS中有多個Content-Disposition標頭](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43186) | 新文章 | 瞭解當AEM as a Cloud Service中的部分JPEG影像無法在[!DNL Chrome]等瀏覽器中載入時發生錯誤（例如&#x200B;*ERR_RESPONSE_HEADERS_MULTIPLE_CONTENT_DISPOSITION*）的問題解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager中隱藏並安全地刪除大型DAM資料夾](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43196) | 新文章 | 瞭解對大型AEM Assets DAM資料夾套用廣泛的拒絕許可權時，該問題的解決方案，這會降低效能，且在一次操作中刪除資料夾會導致系統速度變慢。 |
| 2026 年 10 月 | [AEM as a Cloud Service作者環境傳回HTTP 503且無法存取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43198) | 新文章 | 瞭解當AEM as a Cloud Service製作環境變得無法訪問並傳回&#x200B;*HTTP 503服務無法使用*&#x200B;錯誤（通常是在嚴重緩慢後）時，此問題的解決方案。 |
| 2026 年 10 月 | [疑難排解Adobe Experience Manager as a Cloud Service中的撰寫許可權問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43204) | 新文章 | 瞭解當編寫使用者群組的成員無法在一個AEM as a Cloud Service環境中建立或編輯內容，而在相同設定的環境中成功編寫時，問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43262)中執行非預期的[!UICONTROL 還原樹狀結構]作業後的復原選項 | 新文章 | 瞭解當AEM as a Cloud Service中意外的[!UICONTROL 還原樹狀結構]作業導致特定內容路徑下的許多頁面遺失或復原時，此問題的解決方案。 |
| 2026 年 10 月 | [內容複製工具不支援AEM as a Cloud Service中的發佈執行個體](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43266) | 新文章 | 瞭解當您需要直接將內容複製到AEM as a Cloud Service發佈執行個體或從中複製內容時，該問題的解決方案，但內容複製工具僅支援作者環境。 |
| 2026 年 10 月 | [AEM Dispatcher：解決無法存取的內容路徑](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43283) | 新文章 | 瞭解當特定內容路徑無法透過AEM Dispatcher存取並在瀏覽器中傳回錯誤，而其他內容路徑仍可存取時的問題解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service：解決Persisted Query API和OAuth伺服器對伺服器的&#x200B;*403遺失必要範圍*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43296) | 新文章 | 瞭解當使用OAuth伺服器對伺服器認證存取AEM as a Cloud Service持續查詢API端點失敗並出現&#x200B;*403禁止的遺失必要範圍*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [由於Dispatcher statfileslevel設定，Adobe Experience Manager中的內容更新延遲](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43326) | 新文章 | 瞭解從AEM製作環境發佈的頁面或資產更新需要數小時才能顯示在發佈環境中，即使復寫佇列快速處理專案，問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中設定外部SaaS整合的IP允許清單](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43328) | 新文章 | 瞭解當外部SaaS工具需要網路存取AEM as a Cloud Service Assets Author服務，才能透過AEM Assets HTTP API查詢資產中繼資料時，該問題的解決方案。 |
| 2026 年 10 月 | [AEM Content Hub功能、限制和移轉考量事項](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43344) | 新文章 | 瞭解當您評估移轉至AEM Content Hub時的問題解決方案，並需要瞭解其功能、授權模式、自訂選項和限制。 |
| 2026 年 10 月 | [AEM as a Cloud Service記錄檔不會直接識別不重複訪客或同時使用者](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43348) | 新文章 | 瞭解當您需要估計您AEM as a Cloud Service網站的每日不重複訪客和同時工作階段時，但CDN和AEM記錄會記錄請求資料，而非訪客或工作階段資料，此問題的解決方案。 |
| 2026 年 10 月 | [內容轉移工具升級後，在AEM Assets中疑難排解CSV型資產擷取失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43354) | 新文章 | 瞭解在「內容轉移工具」升級後，即使資產擷取成功完成，AEM as a Cloud Service中的CSV型資產擷取仍顯示[!UICONTROL 失敗]狀態時問題的解決方案。 |
| 2026 年 10 月 | [[!DNL Dynatrace] 處理群組命名在Adobe Experience Manager as a Cloud Service中回覆為預設值](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43358) | 新文章 | 瞭解當AEM as a Cloud Service環境的[!DNL Dynatrace]個程式群組名稱恢復為預設值、多個環境在同一個程式群組下報告，以及觸發錯誤警報時，該問題的解決方案。 |
| 2026 年 10 月 | 在Edge Delivery服務中使用 [!DNL Azure AD] 群組時[解決&#x200B;*403禁止的*&#x200B;錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43362) | 新文章 | 瞭解當許可權設定檔案中設定的[!DNL Azure AD]群組成員在AEM Edge Delivery Services中使用預覽或發佈時收到&#x200B;*403 Forbidden*&#x200B;錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | [大型重新導向試算表可能會封鎖Adobe Experience Manager中的發佈佇列](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43366) | 新文章 | 瞭解在AEM生產環境中發佈大型重新導向試算表時，如何解決此問題，會封鎖發佈佇列並防止發佈所有其他內容。 |
| 2026 年 10 月 | 在AEM as a Cloud Service Edge Delivery Services[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43418)中，HTML標題元素使用[!UICONTROL 頁面標題]，而非jcr:title | 新文章 | 瞭解當使用Franklin Page範本建立的AEM Edge Delivery Services頁面上轉譯的HTML `<title>`元素顯示[!UICONTROL Page Title]值而非`jcr:title`時，問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service中用於RSS摘要和公告的[XML內容傳遞](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43423) | 新文章 | 瞭解當您需要透過AEM as a Cloud Service中的公用URL公開XML格式的RSS摘要或公告內容，但不支援從AEM Assets直接傳送XML檔案時，此問題的解決方案。 |
| 2026 年 10 月 | [AEM資料夾API傳回HTTP 200，而不是現有資料夾傳回HTTP 409](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43462) | 新文章 | 瞭解當您建立已存在的資料夾時，AEM as a Cloud Service資料夾API傳回HTTP 200 OK，並在裝載中出現衝突錯誤，而非&#x200B;*HTTP 409 Conflict*&#x200B;時，此問題的解決方案。 |
| 2026 年 10 月 | [正在修正AEM as a Cloud Service中過時的相依性和已棄用的API](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43471) | 新文章 | 瞭解當Cloud Manager健康情況評估在AEM as a Cloud Service中報告過時的相依性和已過時的API使用時，即使環境執行最近的AEM SDK和[!DNL Java]版本時，該問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service的Dynamic Media影像預設集中無法使用[WebP格式](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43485) | 新文章 | 瞭解AEM as a Cloud Service Dynamic Media中[!UICONTROL 工具] > [!UICONTROL Assets] > [!UICONTROL 影像預設集]底下的[!UICONTROL 格式]下拉式清單中無法使用WebP時問題的解決方案。 |
| 2026 年 10 月 | [Dispatcher快取使AEM as a Cloud Service中的共用內容失效](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43540) | 新文章 | 瞭解當您在AEM as a Cloud Service中發佈共用內容後，使用體驗片段、內容片段或DAM資產的頁面顯示較舊輸出時，此問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager as a Cloud Service中驗證並啟用Assets檢視使用者介面擴充性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43598) | 新文章 | 瞭解當部署的自訂UI擴充功能（例如Assets檢視標題中的按鈕）未出現在AEM as a Cloud Service中時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service中管理頁面版本和稽核記錄保留](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43601) | 新文章 | 瞭解當AEM as a Cloud Service作者中缺少歷史頁面版本並且某些日期或事件的稽核記錄專案不再可用時，這個問題的解決方案。 |
| 2026 年 10 月 | [在 [!DNL New Relic] 中找到Adobe Experience Manager的作者和發佈執行個體](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43616) | 新文章 | 瞭解當AEM Author和Publish執行個體名稱包含區域識別碼尾碼，因而無法立即顯示在[!DNL New Relic]監視儀表板中的問題解決方案。 |
| 2026 年 10 月 | 由於AEM as a Cloud Service中的大量偵錯查詢，[轉出工作緩慢或停滯](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43632) | 新文章 | 瞭解在AEM as a Cloud Service製作環境中轉出工作保持佇列或未完成、延遲內容啟動、高記憶體和CPU使用量時問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Experience Manager as a Cloud Service中回應遞回目錄清單要求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43634) | 新文章 | 瞭解安全性評估為您的AEM as a Cloud Service環境要求Web伺服器的完整遞回目錄清單(RDL)時，這個問題的解決方案。 |
| 2026 年 10 月 | [使用statfileslevel和gracePeriod的AEM Dispatcher快取失效](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43668) | 新文章 | 瞭解當您不確定在以`statfileslevel`和`gracePeriod`設定的AEM Dispatcher中更新內容後，是否需要明確快取清除才能列出頁面時問題的解決方案。 |
| 2026 年 10 月 | 在AEM as a Cloud Service中移轉內容轉移工具後，發佈上的[查詢結果不完整](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43771) | 新文章 | 瞭解當AEM as a Cloud Service發佈層上的查詢在內容轉移工具移轉後傳回的結果少於預期時（即使內容存在於存放庫中），問題的解決方案。 |
| 2026 年 10 月 | [疑難排解AEM Content Hub中的ABAC規則所導致的資產可見性問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43785) | 新文章 | 瞭解當群組在AEM Content Hub中看不到預期資產、只會顯示具有某些中繼資料值的資產，或某些群組的Content Hub UI顯示空白時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service的高流量行銷活動中維持增加的Pod容量](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43789) | 新文章 | 瞭解當您在AEM as a Cloud Service中需要增加發佈和Dispatcher Pod容量，才能在高流量的行銷活動期間保持作用中時，此問題的解決方案。 |
| 2026 年 10 月 | [瞭解AEM as a Cloud Service中DAM資產的HTTP 302回應](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43802) | 新文章 | 瞭解當AEM as a Cloud Service中的Dispatcher存取記錄針對無法從使用者端複製的DAM資產顯示間歇性HTTP 302回應時，此問題的解決方案。 |
| 2026 年 10 月 | [在AEM as a Cloud Service RDE](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43839)中，表單提交失敗並出現郵件服務設定錯誤 | 新文章 | 瞭解當AEM as a Cloud Service快速開發環境(RDE)中的表單提交在電子郵件傳送步驟期間失敗，並出現&#x200B;*無效的郵件服務設定*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [由於AEMaaCS中的CORS組態，無法修改Universal Editor元件屬性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43874) | 新文章 | 瞭解當AEM as a Cloud Service通用編輯器顯示元件內容和屬性但無法套用元件資料變更時，未出現明確錯誤訊息，此問題的解決方案。 |
| 2026 年 10 月 | [由於CORS和HTTP 500錯誤，無法在Universal Editor中編輯或新增元件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43881) | 新文章 | 瞭解在AEM Universal Editor中編輯或新增元件時問題的解決方案，瀏覽器主控台顯示有關`x-aem-affinity-type`標頭的CORS錯誤，且`/details`要求傳回&#x200B;*HTTP 500內部伺服器錯誤*。 |
| 2026 年 10 月 | AEM as a Cloud Service[&#128279;](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43918)中的大型.mov檔案發生&#x200B;*RenditionFormatUnsupported*&#x200B;錯誤 | 新文章 | 瞭解當上傳約17 GB或更大的`.mov`視訊檔案至AEM as a Cloud Service時，資產處理失敗並出現&#x200B;*RenditionFormatUnsupported*&#x200B;錯誤且未產生任何轉譯時問題的解決方案。 |
| 2026 年 10 月 | 由於 [!DNL MongoDB] 不穩定[AEM as a Cloud Service作者中斷](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43920) | 新文章 | 瞭解當AEM as a Cloud Service製作環境暫時無法使用數分鐘且監視顯示[!DNL MongoDB]寫入延遲尖峰時問題的解決方案。 |
| 2026 年 10 月 | [AEM as a Cloud Service OIDC驗證因JWK設定大小限制而失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43987) | 新文章 | 瞭解當AEM as a Cloud Service中的OIDC驗證請求失敗，且記錄顯示&#x200B;*無法驗證Token：無法擷取遠端JWK集時問題的解決方案：超過51200位元組設定的輸入限制*。 |
| 2026 年 10 月 | [在Adobe Experience Manager中整合自訂品牌入口網站與探索代理程式](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44340) | 新文章 | 瞭解當您需要在AEM中整合自訂品牌入口網站與探索代理程式時，問題的解決方案。 |
| 2026 年 10 月 | [AEM發佈執行個體重新啟動後，透過CDN提供的空白或不完整頁面間歇性](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-45480) | 新文章 | 瞭解當空白或部分轉譯成HTTP 200 OK狀態的頁面在AEM Publish執行個體重新啟動後，透過CDN間歇性地出現，且CDN快取不完整的回應時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM Dynamic Media中隔離非生產環境和生產環境](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-47157) | 新文章 | 瞭解在非生產環境中發佈或取消發佈資產時，由於兩個環境共用一個AEM Dynamic Media公司，因此會變更生產環境中的資產狀態的問題解決方案。 |
| 2026 年 10 月 | [由於自訂驗證中的HEAD分離，導致AEM Cloud Manager建置失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50643) | 新文章 | 瞭解當AEM as a Cloud Service中的Cloud Manager管道建置在自訂驗證步驟期間失敗，並出現&#x200B;*java.lang.IllegalStateException：當存放庫處於分離的HEAD狀態時，無法判斷目前的Git分支*&#x200B;錯誤時，此問題的解決方案。 |
| 2026 年 10 月 | [Adobe Experience Manager Assets Content Hub中缺少預設排序選項](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43439) | 新文章 | 瞭解啟用排序後，預設排序選項未出現在AEM Assets Content Hub介面的右上角區域時的問題解決方案。 |
| 2026 年 10 月 | [透過CSV匯入修正不完整的AEM Assets大量中繼資料更新](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44028) | 新文章 | 瞭解當超過100個AEM Assets的大量中繼資料更新報告所有選定資產成功，但只有子集收到更新值時的問題解決方案。 |
| 2026 年 10 月 | [無法在AEM Assets中產生特定集合的共用連結](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44032) | 新文章 | 瞭解在AEM Assets中產生特定集合的共用連結時，在因&#x200B;*無法產生連結的延遲後失敗，請再試一次*&#x200B;錯誤問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets新UI中的資料夾名稱標準化差異](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44087) | 新文章 | 瞭解當新的AEM Assets UI處理資料夾名稱中的空格與傳統UI不同（傳統UI會用JCR節點名稱中的連字型大小取代這些空格）時，該問題的解決方案。 |
| 2026 年 10 月 | [針對Adobe Experience Manager as a Cloud Service生產管道中增加的部署時間進行疑難排解](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43293) | 新文章 | 瞭解在部署步驟滾動更新發佈執行個體期間，當AEM as a Cloud Service生產管道部署時間比先前版本更長時問題的解決方案。 |
| 2026 年 10 月 | [疑難排解AEM Cloud Manager中自訂網域的SSL憑證「失敗」狀態](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43487) | 新文章 | 瞭解當自訂網域的SSL憑證在AEM Cloud Manager中顯示[!UICONTROL 失敗]狀態且無法建立或續約時（即使DNS和CAA記錄似乎正確），問題的解決方案。 |
| 2026 年 10 月 | [由自訂索引工作和 [!DNL Elastic App Search] 錯誤所導致的AEMaaCS部署時間過長](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43670) | 新文章 | 瞭解當AEM as a Cloud Service部署時間比預期長，且記錄檔包含與自訂索引工作和[!DNL Elastic App Search]引擎連線相關的重複錯誤時，問題的解決方案。 |
| 2026 年 10 月 | [在AEM Adaptive Forms的翻譯字典下拉式清單中啟用阿拉伯文](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43291) | 新文章 | 瞭解當AEM Forms as a Cloud Service Adaptive Forms的[!UICONTROL 新增字典至翻譯專案]畫面中的[!UICONTROL 目標語言]下拉式清單未列出阿拉伯語時，此問題的解決方案。 |
| 2026 年 10 月 | [解決Adobe Experience Manager Forms中的SOAP呼叫逾時問題](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43464) | 新文章 | 瞭解當在AEM Forms提交會觸發SOAP呼叫外部服務的XML表單（尤其是在高負載或具有大型檔案的情況下）時發生間歇性逾時問題的解決方案。 |
| 2026 年 10 月 | [AEM Assets HTTP API （網站）淘汰排程和資料夾作業](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43879) | 新文章 | 瞭解當您不確定AEM Assets HTTP API (Sites) （特別是資料夾作業）的過時排程，以及資料夾API的目前支援狀態時，該問題的解決方案。 |
| 2026 年 10 月 | [以縱線字元移除的影像alt屬性：更新XSS原則](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43934) | 新文章 | 瞭解當您儲存並重新開啟AEM Sites RTF編輯器對話方塊後，從`img`標籤中移除包含縱線字元的影像`alt`屬性時問題的解決方案。 |
| 2026 年 10 月 | [修正AEM Guides中B樹狀結構索引錯誤所導致的DITA後續處理失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-44077) | 新文章 | 瞭解當您在DAM中刪除並重新上傳DITA和DITAMAP檔案後，AEM Guides中這些檔案的後置處理失敗並出現B樹狀結構參考索引錯誤時，該問題的解決方案。 |
| 2026 年 10 月 | 在Adobe Experience Manager as a Cloud Service中[記錄檔保留和刪除](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-43643) | 新文章 | 如果您對AEM as a Cloud Service保留記錄檔的時間長度以及如何存取和刪除記錄檔資料有任何疑問，請瞭解此問題的解決方案。 |
| 2026 年 10 月 | [設定檔指派後AEM Cloud Manager角色未更新](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-42376) | 新文章 | 瞭解當您在Adobe Admin Console中指派必要的AEM Cloud Manager產品設定檔後，您的角色沒有在Cloud Manager中更新的問題解決方案。 |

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
| 2026 年 10 月 | [[!DNL Quality Patches Tool] (QPT)](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/tools/quality-patches-tool/patches-available-in-qpt/patches-available-in-qpt-tool-overview) | 新文章 | 已發佈有關如何套用QPT 1.1.83、QPT 1.1.84和QPT 1.1.85中提供的修補程式的新文章，這些文章可在其各自的章節中找到。 |
| 2026 年 10 月 | [使用 [!DNL SendGrid]](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-40991)在雲端基礎結構的Adobe Commerce中，疑難排解DMARC外寄電子郵件的失敗 | 新文章 | 瞭解在雲端基礎結構上透過Adobe Commerce中的內建[!DNL SendGrid]整合傳送的傳出電子郵件未通過DMARC檢查、被標籤為垃圾郵件或被拒絕時，該問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Commerce專案根目錄中出現未預期的SHA-256名稱檔案](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50910) | 新文章 | 瞭解當您套用2026年10月隔離的安全性修補程式後，在Adobe Commerce專案根目錄中建立具有長十六進位SHA-256名稱的檔案時，該問題的解決方案。 |
| 2026 年 10 月 | [已更新Adobe Commerce 2.4.8-p5](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-50927)的2026年10月隔離安全性修補程式 | 新文章 | 瞭解當您為Adobe Commerce和Magento Open Source 2.4.8-p5套用原始2026年10月隔離安全性修補程式後，Commerce版本工具將您的隔離修補程式報告為&#x200B;*未知*&#x200B;時，此問題的解決方案。 |
| 2026 年 10 月 | [一般自訂模組疑難排解說明](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51556) | 新文章 | 瞭解當Adobe Commerce中自訂模組的功能無法如預期運作，且沒有明顯錯誤訊息指出問題時，問題的解決方案。 |
| 2026 年 10 月 | [快取預熱，網站在Adobe Commerce上無法使用](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51557) | 新文章 | 瞭解在部署後階段結束時的快取熱身指令碼傳送請求的速度非常高，以致於雲端基礎結構執行個體上的Adobe Commerce無法處理，進而導致部署停滯或網站停機問題的解決方案。 |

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
| 2026 年 10 月 | 使用者端主控台登入期間遺失[組織](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-51055) | 新文章 | 瞭解當Adobe Campaign Classic使用者端主控台在IMS登入期間未列出所需組織時（即使相同的Adobe ID透過Web UI存取執行個體），問題的解決方案。 |
| 2026 年 10 月 | [在Adobe Campaign中傳送異動事件型別的電子郵件失敗](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-49447) | 新文章 | 瞭解當Adobe Campaign中異動事件型別的電子郵件傳遞在訊息準備期間失敗，且在影像中出現DLV-490094 *下載*&#x200B;錯誤時，此問題的解決方案。 |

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
| 2026 年 8 月 | [在Adobe Journey Optimizer中找不到inSegment(null)條件和對象的錯誤](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-41654) | 新文章 | 瞭解將受眾新增至Adobe Journey Optimizer歷程中的條件時，即使受眾存在，條件仍會顯示為&#x200B;*inSegment(null)*，且歷程發佈失敗並產生&#x200B;*ERR_AUTHORING_SEGMENTS_3 — 找不到受眾*，問題的解決方案。 |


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

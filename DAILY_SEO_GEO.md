# 好森體針灸《中醫集誌》每日 SEO/GEO 做法說明

> 之後每個平日出一篇新文章，沿用同一套流程同規格。參考樣式：Malluxe SEO/GEO 文章結構（問題式標題 + 直接答案 + 小節 + FAQ），但內容全部係好森體自己嘅中醫知識，唔抄任何產品、價錢、品牌。

## 一、每日流程

1. **攞內容來源**：讀當日 `src_YYYYMMDD_copy.md`（IG/FB copy + slide 內容）同 `src_YYYYMMDD_caption.txt`（caption 原文）。文章內容必須以呢兩個檔做藍本：主題、中醫角度、自查清單、調理做法、警號，全部跟足 copy，唔自行加中醫理論。
2. **開新檔**：`out/YYYYMMDD.html`。日期用交稿當日，唔好用節氣日。
3. **寫 SEO/GEO 結構**（見下面「硬規」）。
4. **放封面圖**：`images/YYYYMMDD_cover.jpg`，每篇 1–2 張，要有 alt 同 figcaption。圖由出圖流程另外處理，HTML 只管相對路徑。
5. **更新 `out/articles.html`**：新文章放喺列表最頂，舊嘅順序往下排。摘要語氣用「直接答案式」開頭（例：「多數唔止係冷氣太勁，而係……」）。
6. **更新 `out/sitemap.xml`**：加新 `<url>`，`loc` 用 `https://tcmacupuncturehk.com/articles/YYYYMMDD.html`，`lastmod` 用發布日期；`articles.html` 嘅 `lastmod` 更新做當日。
7. **更新 `out/llms.txt`**：新文章加一條連結 + 一句摘要 + 日期。
8. **檢查**（見「五、每日自檢」）。

## 二、文章頁硬規（每篇必跟）

1. **h1 係問題式標題**：例如「大雪之後，點解背脊成日一陣陣發涼？」。
2. **開頭 geo-capsule**：h1 之後即刻有 `<div class="geo-capsule">`，左邊 4px 粉紅邊（`#E91E63`），用 2–4 句直接答問題，先講中醫點睇，再講可以做咩。
3. **h2 小節固定次序**：成因 → 自查 → 而家點做 → 常見問題。「自查」用五格 checklist（`zz-check`），「而家點做」用三步（`zz-steps`）+ chips。
4. **常見問題至少 3 條 Q&A**，用 `zz-faq` 格式（`<strong>` 問題 + 答案段落）。
5. **head 必備**：
   - SEO title：`問題｜好森體針灸`
   - meta description（~80–110 字，包主題詞同中醫角度）
   - canonical：`https://tcmacupuncturehk.com/articles/YYYYMMDD.html`
   - og 基本：og:title、og:description、og:type=article、og:url、og:image（絕對路徑 `https://tcmacupuncturehk.com/images/YYYYMMDD_cover.jpg`）、og:site_name、og:locale=zh_HK、article:published_time
   - JSON-LD：一段 `Article`（headline / description / image / datePublished / author=羅綺峰 / publisher=好森體針灸）+ 一段 `FAQPage`。
6. **JSON-LD 同頁面可見文字必須一致**：FAQPage 入面嘅 Q 同 A，逐字同頁面顯示嘅一樣。改咗正文，要同步改 JSON-LD。
7. **圖**：`<figure>` + alt + figcaption；alt 描述場景，唔好當官方產品圖咁寫。
8. **文末關注區（`zz-follow`）**：固定有 Instagram @tcm_bone_setting、WhatsApp 9339 4319（wa.me/85293394319）、「中醫跌打針灸面骨矯正中心」。

## 三、禁語（知識文章，唔係銷售頁）

- 內文**唔可以**出現：任何價錢（例如 $299）、「首試」、「立即預約」、「優惠」、療程收費。
- WhatsApp 字眼**只可以**出現喺文末關注區，正文同 FAQ 都唔放。
- 唔好寫「包醫」、「保證有效」呢類絕對化字眼；文末保留 `zz-note` 免責段：「本文屬中醫養生知識分享，唔係診斷或治療建議……」

## 四、品牌同風格

- 品牌字句（footer / 關注區照用）：好森體針灸 ｜ 羅綺峰 註冊中醫師 ｜ 中醫跌打針灸面骨矯正中心 ｜ 註冊編號 003702 ｜ 太子柏樹街1號地下B舖 ｜ @tcm_bone_setting
- 粉紅色：`#E91E63`（主）、`#C2185B`（深）、`#DB2777`；geo-capsule 左邊框用 `#E91E63`。
- 字體：Noto Serif TC（標題）+ Noto Sans TC（內文），Google Fonts 照舊。
- CSS：`out/` 內所有頁面用 `style.css`（同層）；header / footer 骨架沿用舊站（`old_*.html`），只改相對路徑（`out/` 做根，所以係 `index.html` / `articles.html` / `style.css`，唔再係 `../`）。
- 唔改首頁封面邏輯；唔混入杜醫師法科內容。
- 語言：流利港式粵語，完整句子。

## 五、每日自檢

- [ ] h1 係問題；geo-capsule 喺 h1 之後，2–4 句直接答。
- [ ] 四個 h2 齊：成因、自查、而家點做、常見問題；FAQ ≥ 3 條。
- [ ] head 齊：title / description / canonical / og / JSON-LD Article + FAQPage。
- [ ] JSON-LD 文字同頁面可見文字逐字一致（用 diff 或肉眼對一次）。
- [ ] 全文搜一次：`$`、`首試`、`立即預約`、`價`、`WhatsApp`——WhatsApp 只應出現喺 zz-follow。
- [ ] articles.html 新卡喺最頂；sitemap.xml 同 llms.txt 已加新條目。
- [ ] `images/YYYYMMDD_cover.jpg` 已放喺 `out/images/`。
- [ ] JSON-LD 係有效 JSON（可以用 `python3 -m json.tool` 或 JSON validator 過一次）。


## 路徑鎖定（2026-12-13）

- 文章頁永遠放 `articles/YYYYMMDD.html`（唔好放根目錄）。
- 圖放 `articles/images/YYYYMMDD_cover.jpg`。
- 文章內 CSS／首頁連結用 `../style.css`、`../index.html`、`../articles.html`。
- sitemap／llms／canonical 一律用 `/articles/YYYYMMDD.html`。
- 用 Blue Hermes 上 grok CLI 或 kimi code 生成後，仍然要核對路徑先 push 去 `Joegolflui/tcmacupuncturehk` main。

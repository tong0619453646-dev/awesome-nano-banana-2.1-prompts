<div align="center">

<a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-nano-banana-2.1-prompts"><img src="assets/banner.jpg" alt="Awesome Nano Banana 2.1 提示詞" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-193_cases-111111)](README_zh-TW.md#menu)
[![Try Nano Banana 2.1 on APIKO](https://img.shields.io/badge/Try_Nano_Banana_2.1-on_APIKO-4F46E5)](https://apiko.app/zh-tw/models/nano-banana-2.1?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=model_try)
[![Nano Banana 2.1 API docs](https://img.shields.io/badge/Nano_Banana_2.1-API_docs-111111)](https://apiko.app/zh-tw/docs/api-manual/image-series/nano-banana-2.1/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-Current-111111)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)

</div>

# Awesome Nano Banana 2.1 提示詞

<a id="introduction"></a>
## 🌟 簡介

**Nano Banana 2.1 提示詞：193 則可直接複製的範例，附效果圖，涵蓋電商商品圖、照片編輯、多語言菜單、海報和人像。**

每則提示詞都附上它生成的圖片：直接複製，或送到試用台改幾處細節再跑。

線上搜尋與篩選： [apiko.app/nano-banana-2-1-prompts](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=intro).

> [!NOTE]
> 提示詞保持作者發布時的原文，所以大多是英文；標題與簡介由我們撰寫。每則都署名作者並連結原帖。

<a id="quick-start"></a>
## 🚀 快速開始

**網頁上用：** 每則都有「在 APIKO 執行」連結，會在 [apiko.app](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=browser) 開啟這則範例；點「使用」，提示詞就會填進 Nano Banana 2.1 試用台。

**用 API：** 先建立 [APIKO API 金鑰](https://apiko.app/zh-tw/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=api_key)，再建立非同步任務並輪詢，直到圖片生成完成。

```bash
export APIKO_API_KEY="your_key_here"

TASK_ID=$(curl -s https://api.apiko.app/v1/images/generations \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "nano-banana-2.1",
  "prompt": "A studio product photo of a ceramic coffee mug on a pale oak table, soft morning light, clean background.",
  "size": "16:9",
  "resolution": "1k",
  "async": true
}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')

# When status is "completed", the image is at data[0].url (kept for 24 hours).
while :; do
  TASK=$(curl -s https://api.apiko.app/v1/tasks/$TASK_ID \
    -H "Authorization: Bearer $APIKO_API_KEY")
  printf '%s\n' "$TASK"
  printf '%s' "$TASK" | grep -qE '"status": *"(completed|failed)"|"error": *\{' && break
  sleep 5
done
```

介面: `POST https://api.apiko.app/v1/images/generations` (建立任務) · `GET https://api.apiko.app/v1/tasks/{id}` (查詢狀態與結果)

<a id="how-to-write"></a>
## ✍️ Nano Banana 2.1 提示詞怎麼寫

本頁提示詞裡反覆出現的四種結構。

- **商品不動，只換其他部分** · `[商品] 保持原樣 + 新檯面或場景 + 光線 + 陰影` — 電商提示詞先鎖定形狀、標籤、顏色和比例，再只描述背景、光線和接觸陰影。
- **把文字原樣寫進引號** · `物體 + "引號裡的原文" + 文字或語言 + 位置` — 菜單、招牌和報紙把每一行都放進引號並寫明文字種類，價格、阿拉伯文連寫和印地語才會照寫出來。
- **用照片鎖定臉** · `參考圖只用於臉 + 新的髮型、服裝、場景和機位` — 人像提示詞寫明從上傳圖裡保留哪些五官，其餘全部重新設計，一組照片裡就能維持同一個人。
- **數量和位置寫死** · `恰好 N 個 + 物體 + 畫面中的位置` — 壓力測試提示詞用 JSON 欄位列出數量和位置，時鐘和手錶寫到具體時間，例如 10:42。

**從範例裡能看到什麼**

- **幫上傳的圖編號。** 雙圖提示詞寫 IMG_1、IMG_2 或 image1、image2，模型才知道哪張是場景、哪張是商品或風格。
- **JSON 和自然語言一樣好用。** 有幾則人像和測試用 JSON 寫成鏡頭、人物、光線等欄位，改其中一項不會動到其他部分。
- **聯網搜尋能補上真實資訊。** 小提琴和發表海報兩則提示詞讓模型先查資料，銘牌文字和海報內容都來自最新資訊。
- **範本裡留空。** 範本提示詞用方括號標出要替換的部分，例如 [NAME]、[medium close-up]，光線和構圖保持不變。
- **編輯類需要原圖。** 標註需要參考圖的卡片要先上傳自己的照片才能用，卡片上的原圖示意了哪類照片合適。

<a id="menu"></a>
## 📑 目錄

- [⭐ 精選](#featured) (6)
- [🛍️ 商品與電商](prompts/product-ecommerce_zh-TW.md) (39) — 白底主圖、換場景、配色預覽、虛擬試穿和節日場景，商品本身保持不變。
- [✏️ 照片編輯](prompts/image-editing_zh-TW.md) (35) — 上傳一張照片，做修圖、老照片修復、風格轉換或桌布。
- [🔤 文字、菜單與海報](prompts/posters-typography_zh-TW.md) (26) — 黑板菜單、報紙、招牌和海報，每個字和價格都要寫對。
- [📷 人像與攝影](prompts/portrait-photography_zh-TW.md) (41) — 手機隨拍、時裝大片和底片人像，部分會鎖定參考照片裡的臉。
- [🎨 插畫與藝術](prompts/illustration-art_zh-TW.md) (32) — 角色設定、漫畫、繪本生物、刺繡、紙藝和視錯覺。
- [🏙️ 場景與風景](prompts/scenes-places_zh-TW.md) (20) — 風景、街道和室內，也有專門測試數數、時鐘和手部的場景。
- [❓ 常見問題](#faq)
- [🔗 相關連結](#related)

<a id="featured"></a>
## ⭐ 精選

<a id="illustration-art-05"></a>
### 146. 鸚鵡螺殼裡的人類歷史

作者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05)** · [原帖](https://x.com/AIWithRaza/status/2107539621169016910)

<a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-05.webp" width="480" alt="鸚鵡螺殼裡的人類歷史 – Nano Banana 2.1"></a>

**提示詞:**

```text
A breathtaking macro photograph of a chambered nautilus shell cut in half, resting on black velvet, its pearlescent nacre glowing with iridescent pink, gold and blue. Eight chambers along the spiral each hold a tiny, lit miniature world showing one era of human history, in order from the innermost chamber to the outermost: a cave with a campfire and handprint paintings; scribes carving hieroglyphs by oil lamp; an ancient library of scrolls; a medieval stained-glass workshop; a Renaissance artist's studio with sketches of flying machines; a steam-age workshop full of gears and a printing press; a 1960s mission control room with glowing screens; and, in the largest outer chamber, a child at a window looking up at a sky full of stars, holding a paper rocket. A thin thread of golden light passes through every chamber, connecting the eras like the shell's real siphuncle. Each miniature is warmly lit like a lantern, so the whole spiral glows from within. Cinematic studio lighting, ultra-fine detail, shallow depth of field, awe-inspiring and dreamlike, yet photographically real. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-06"></a>
### 179. 俯瞰成骷髏的鬱金香公園

作者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06)** · [原帖](https://x.com/AIWithRaza/status/2107541381153493327)

<a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-06.webp" width="480" alt="俯瞰成骷髏的鬱金香公園 – Nano Banana 2.1"></a>

**提示詞:**

```text
A breathtaking aerial drone photo, looking straight down, of a giant flower festival in a vibrant tulip park on a sunny spring day. The whole park is designed so that, seen from above, it forms a perfect human skull: an oval of tall dark-green hedges traces the outline of the skull and jaw; two large round ponds of deep black water form the eye sockets, each with a single white swan floating in it like a glint in the eye; a triangular bed of dark-red tulips forms the nose; and two curved rows of white beach umbrellas form the upper and lower teeth. Everywhere else, the park explodes with color: rainbow stripes of tulips in pink, orange, yellow, purple and red, hundreds of tiny people picnicking on blankets, kids flying kites, a carousel, food trucks and balloons. Up close it looks like pure joy; from a distance, the skull is unmistakable. Ultra-detailed, hyperreal, saturated colors, crisp midday light. Aspect ratio 4:5, 4K.
```

<a id="posters-typography-03"></a>
### 77. 四種文字的咖啡館黑板菜單

作者 [@Dheepanratnam](https://x.com/Dheepanratnam) · 3:4 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03)** · [原帖](https://x.com/Dheepanratnam/status/2107534300044316830)

<table>
<tr><td align="center"><a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03.webp" width="190" alt="四種文字的咖啡館黑板菜單 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-2.webp" width="190" alt="四種文字的咖啡館黑板菜單 – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-3.webp" width="190" alt="四種文字的咖啡館黑板菜單 – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-4.webp" width="190" alt="四種文字的咖啡館黑板菜單 – Nano Banana 2.1 4"></a></td></tr>
</table>

**提示詞:**

```text
{
  "scene": "black chalkboard menu in a wooden frame, hand-lettered in white and yellow chalk, standing on the counter of a small corner coffee shop, shot straight-on, eye level, shallow depth of field on the background only",
  "text_exact": {
    "headline": "THE MORNING CUP",
    "menu_lines_in_order": [
      "Flat White - £3.40",
      "抹茶ラテ - £4.10",
      "قهوة عربية - £2.90",
      "मसाला चाय - £3.00",
      "Almond Croissant - £3.25"
    ],
    "footer": "Open 7am - 4pm  |  Card only",
    "small_print_bottom_right": "Oat milk +40p"
  },
  "rules": ["render every character exactly as written", "Arabic reads right-to-left with correct letter joining", "no extra words, no invented items", "board text fully legible and in focus"]
}
```

<a id="scenes-places-08"></a>
### 181. 空蕩商店街裡的巨型摺紙錦鯉

作者 [@Aki_LIG](https://x.com/Aki_LIG) · 16:9 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08)** · [原帖](https://x.com/Aki_LIG/status/2107971985640956014)

<a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-08.webp" width="480" alt="空蕩商店街裡的巨型摺紙錦鯉 – Nano Banana 2.1"></a>

**提示詞:**

```text
Photograph an extraordinary original art installation in an empty old Japanese shopping arcade at dawn. A gigantic red and ivory origami koi floats gracefully through the vaulted corridor above a shallow mirror of water. The folded paper scales and angular fins are unmistakably handmade, long rows of closed shop shutters recede into soft haze. Quiet documentary architectural photography, believable paper texture and reflections, striking sense of scale, no readable signs or text.
```

<a id="illustration-art-10"></a>
### 151. 刺繡雪山夜行列車

作者 [@Aki_LIG](https://x.com/Aki_LIG) · 4:3 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10)** · [原帖](https://x.com/Aki_LIG/status/2107842447577321841)

<a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-10.webp" width="480" alt="刺繡雪山夜行列車 – Nano Banana 2.1"></a>

**提示詞:**

```text
An exquisite original hand-embroidered textile artwork photographed in rich macro detail: a tiny night train travels through snowy mountains beneath a sky of metallic-thread stars on deep indigo cloth. Satin stitches, raised wool snow, fine gold running stitches for windows, subtle silk-thread aurora; the landscape tells a quiet imaginative story. Warm directional craft-studio light reveals every fiber, sophisticated composition, no words or logos.
```

<a id="product-ecommerce-29"></a>
### 29. 夏日泳池水波與焦散

作者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ 在 APIKO 執行](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29)** · [原帖](https://github.com/lygerone/awesome-nano-banana-prompts#summer-pool-water-and-caustics)

<table>
<tr><td align="center"><a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29.webp" width="260" alt="夏日泳池水波與焦散 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29-2.webp" width="260" alt="夏日泳池水波與焦散 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 這則需要你自己上傳參考圖。

**提示詞:**

```text
Keep the product unchanged. Place it standing in shallow, crystal-clear turquoise pool water, with dancing sunlight caustics across the product and gentle ripples around its base. Bright tropical sunlight, refreshing summer campaign look.
```

- **[🛍️ 查看「商品與電商」全部 39 則](prompts/product-ecommerce_zh-TW.md)**
- **[✏️ 查看「照片編輯」全部 35 則](prompts/image-editing_zh-TW.md)**
- **[🔤 查看「文字、菜單與海報」全部 26 則](prompts/posters-typography_zh-TW.md)**
- **[📷 查看「人像與攝影」全部 41 則](prompts/portrait-photography_zh-TW.md)**
- **[🎨 查看「插畫與藝術」全部 32 則](prompts/illustration-art_zh-TW.md)**
- **[🏙️ 查看「場景與風景」全部 20 則](prompts/scenes-places_zh-TW.md)**

<a id="faq"></a>
## ❓ 常見問題

<details>
<summary><b>這些 Nano Banana 2.1 提示詞可以免費用嗎？</b></summary>

任何提示詞都可以複製、修改和執行。提示詞和效果歸卡片標註的創作者所有，商用效果圖前請先看原帖。lygerone 的卡片依 CC BY 4.0 授權，註明出處即可使用。

</details>

<details>
<summary><b>Nano Banana 2.1 支援哪些畫面比例？</b></summary>

auto 加 14 種：1:1、2:3、3:2、3:4、4:3、4:5、5:4、9:16、16:9、21:9，以及長條橫幅 1:4、4:1、1:8、8:1。不傳 size 時，生成預設 1:1，編輯沿用參考圖的比例。

</details>

<details>
<summary><b>解析度可以選哪些？</b></summary>

resolution 可選 1k、2k、4k，預設 1k。每檔按張計價，價格見模型頁。

</details>

<details>
<summary><b>Nano Banana 2.1 最多能傳幾張參考圖？</b></summary>

images 最多 14 個 HTTPS 圖片網址，用於 POST /v1/images/edits。本機檔案先用 POST /v1/uploads/images 上傳。

</details>

<details>
<summary><b>Nano Banana 2.1 能聯網搜尋嗎？</b></summary>

能。web_search 用 Google 搜尋結果、image_search 用 Google 圖片結果給畫面找依據，在 APIKO 都不額外收費。

</details>

<details>
<summary><b>編輯類提示詞需要遮罩嗎？</b></summary>

不需要。這裡的編輯卡片只靠上傳的圖片和文字就能用。需要手繪遮罩的提示詞沒有收錄，因為試用台沒有遮罩畫筆。

</details>

<details>
<summary><b>提示詞用什麼語言寫？</b></summary>

提示詞依作者原文呈現，有英文、日文和中文，沒有翻譯。可以原樣複製，也可以改寫成你習慣的語言。

</details>

<details>
<summary><b>為什麼我跑出來的和卡片不一樣？</b></summary>

圖像模型每次生成的結果都不同。作者也可能用了參考圖、更高解析度、思考等級，或在 Google Flow、Gemini 等其他應用程式裡生成。

</details>

<details>
<summary><b>該選 Nano Banana 2.1、Nano Banana 2 還是 Pro？</b></summary>

大多數新專案先用 2.1，尤其是海報文字、長條橫幅和需要最新資訊的提示詞。模型頁把三者的畫面比例、參考圖上限、速度和價格放在一起比較。

</details>


<a id="related"></a>
## 🔗 相關連結

- [Nano Banana 2.1 提示詞 · apiko.app](https://apiko.app/zh-tw/nano-banana-2-1-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2.1](https://apiko.app/zh-tw/models/nano-banana-2.1?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2](https://apiko.app/zh-tw/models/nano-banana-2?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana Pro](https://apiko.app/zh-tw/models/nano-banana-pro?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [GPT Image 2.6 提示詞](https://apiko.app/zh-tw/gpt-image-2-6-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana MCP](https://apiko.app/zh-tw/nano-banana-mcp?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [APIKO API 程式碼範例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**更多提示詞合集**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts/blob/main/README_zh-TW.md)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts/blob/main/README_zh-TW.md)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_zh-TW.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_zh-TW.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_zh-TW.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_zh-TW.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_zh-TW.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_zh-TW.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_zh-TW.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_zh-TW.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_zh-TW.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_zh-TW.md)

<a id="license"></a>
## 📄 授權與出處

提示詞和效果歸每張卡片標註的創作者所有，卡片可連到原帖。署名 lygerone 的卡片來自 awesome-nano-banana-prompts 儲存庫，依 CC BY 4.0 授權使用。標題、簡介、譯文與生成腳本採用 [CC BY 4.0](LICENSE) 授權。來源倉庫的授權條款見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

如果這份合集幫你省了時間，按個 ⭐ 能讓更多人看到。

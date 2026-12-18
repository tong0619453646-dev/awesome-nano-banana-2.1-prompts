<div align="center">

<a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-nano-banana-2.1-prompts"><img src="assets/banner.jpg" alt="Awesome Nano Banana 2.1 提示词" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-193_cases-111111)](README_zh-CN.md#menu)
[![Try Nano Banana 2.1 on APIKO](https://img.shields.io/badge/Try_Nano_Banana_2.1-on_APIKO-4F46E5)](https://apiko.app/zh/models/nano-banana-2.1?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=model_try)
[![Nano Banana 2.1 API docs](https://img.shields.io/badge/Nano_Banana_2.1-API_docs-111111)](https://apiko.app/zh/docs/api-manual/image-series/nano-banana-2.1/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-Current-111111)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)

</div>

# Awesome Nano Banana 2.1 提示词

<a id="introduction"></a>
## 🌟 简介

**Nano Banana 2.1 提示词：193 条可直接复制的示例，附效果图，涵盖电商商品图、照片编辑、多语言菜单、海报和人像。**

每条提示词都附上它生成的图片：直接复制，或发送到试用台改几处细节再跑。

在线搜索和筛选： [apiko.app/nano-banana-2-1-prompts](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=intro).

> [!NOTE]
> 提示词保持作者发布时的原文，所以大多是英文；标题和简介是我们写的。每条都署名作者并链接原帖。

<a id="quick-start"></a>
## 🚀 快速开始

**网页上用：** 每条都有「在 APIKO 运行」链接，会在 [apiko.app](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=browser) 打开这条示例；点「使用」，提示词就会填进 Nano Banana 2.1 试用台。

**用 API：** 先创建 [APIKO API Key](https://apiko.app/zh/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=api_key)，再创建异步任务并轮询，直到图片生成完成。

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

接口: `POST https://api.apiko.app/v1/images/generations` (创建任务) · `GET https://api.apiko.app/v1/tasks/{id}` (查询状态和结果)

<a id="how-to-write"></a>
## ✍️ Nano Banana 2.1 提示词怎么写

本页提示词里反复出现的四种结构。

- **商品不动，只换其余部分** · `[商品] 保持原样 + 新台面或场景 + 光线 + 阴影` — 电商提示词先锁定形状、标签、颜色和比例，再只描述背景、光线和接触阴影。
- **把文字原样写进引号** · `物体 + "引号里的原文" + 文字或语言 + 位置` — 菜单、招牌和报纸把每一行都放进引号并写明文字种类，价格、阿拉伯文连写和印地语才会照写出来。
- **用照片锁定脸** · `参考图只用于脸 + 新的发型、服装、场景和机位` — 人像提示词写明从上传图里保留哪些五官，其余全部重新设计，一组照片里就能保持同一个人。
- **数量和位置写死** · `恰好 N 个 + 物体 + 画面中的位置` — 压力测试提示词用 JSON 字段列出数量和位置，时钟和手表写到具体时间，比如 10:42。

**从示例里能看到什么**

- **给上传的图编号。** 双图提示词写 IMG_1、IMG_2 或 image1、image2，模型才知道哪张是场景、哪张是商品或风格。
- **JSON 和自然语言一样好用。** 有几条人像和测试用 JSON 写成镜头、人物、光线等字段，改其中一项不会动到其他部分。
- **联网搜索能补上真实信息。** 小提琴和发布海报两条提示词让模型先查资料，铭牌文字和海报内容都来自最新信息。
- **模板里留空。** 模板提示词用方括号标出要替换的部分，比如 [NAME]、[medium close-up]，光线和构图保持不变。
- **编辑类需要原图。** 标注需要参考图的卡片要先上传自己的照片才能用，卡片上的原图示意了哪类照片合适。

<a id="menu"></a>
## 📑 目录

- [⭐ 精选](#featured) (6)
- [🛍️ 商品与电商](prompts/product-ecommerce_zh-CN.md) (39) — 白底主图、换场景、配色预览、虚拟试穿和节日场景，商品本身保持不变。
- [✏️ 照片编辑](prompts/image-editing_zh-CN.md) (35) — 上传一张照片，做修图、老照片修复、风格转换或壁纸。
- [🔤 文字、菜单与海报](prompts/posters-typography_zh-CN.md) (26) — 黑板菜单、报纸、招牌和海报，每个字和价格都要写对。
- [📷 人像与摄影](prompts/portrait-photography_zh-CN.md) (41) — 手机随拍、时装大片和胶片人像，部分会锁定参考照片里的脸。
- [🎨 插画与艺术](prompts/illustration-art_zh-CN.md) (32) — 角色设定、漫画、绘本生物、刺绣、纸艺和视错觉。
- [🏙️ 场景与风景](prompts/scenes-places_zh-CN.md) (20) — 风景、街道和室内，也有专门测试数数、时钟和手部的场景。
- [❓ 常见问题](#faq)
- [🔗 相关链接](#related)

<a id="featured"></a>
## ⭐ 精选

<a id="illustration-art-05"></a>
### 146. 鹦鹉螺壳里的人类历史

作者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05)** · [原帖](https://x.com/AIWithRaza/status/2107539621169016910)

<a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-05.webp" width="480" alt="鹦鹉螺壳里的人类历史 – Nano Banana 2.1"></a>

**提示词:**

```text
A breathtaking macro photograph of a chambered nautilus shell cut in half, resting on black velvet, its pearlescent nacre glowing with iridescent pink, gold and blue. Eight chambers along the spiral each hold a tiny, lit miniature world showing one era of human history, in order from the innermost chamber to the outermost: a cave with a campfire and handprint paintings; scribes carving hieroglyphs by oil lamp; an ancient library of scrolls; a medieval stained-glass workshop; a Renaissance artist's studio with sketches of flying machines; a steam-age workshop full of gears and a printing press; a 1960s mission control room with glowing screens; and, in the largest outer chamber, a child at a window looking up at a sky full of stars, holding a paper rocket. A thin thread of golden light passes through every chamber, connecting the eras like the shell's real siphuncle. Each miniature is warmly lit like a lantern, so the whole spiral glows from within. Cinematic studio lighting, ultra-fine detail, shallow depth of field, awe-inspiring and dreamlike, yet photographically real. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-06"></a>
### 179. 俯瞰成骷髅的郁金香公园

作者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06)** · [原帖](https://x.com/AIWithRaza/status/2107541381153493327)

<a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-06.webp" width="480" alt="俯瞰成骷髅的郁金香公园 – Nano Banana 2.1"></a>

**提示词:**

```text
A breathtaking aerial drone photo, looking straight down, of a giant flower festival in a vibrant tulip park on a sunny spring day. The whole park is designed so that, seen from above, it forms a perfect human skull: an oval of tall dark-green hedges traces the outline of the skull and jaw; two large round ponds of deep black water form the eye sockets, each with a single white swan floating in it like a glint in the eye; a triangular bed of dark-red tulips forms the nose; and two curved rows of white beach umbrellas form the upper and lower teeth. Everywhere else, the park explodes with color: rainbow stripes of tulips in pink, orange, yellow, purple and red, hundreds of tiny people picnicking on blankets, kids flying kites, a carousel, food trucks and balloons. Up close it looks like pure joy; from a distance, the skull is unmistakable. Ultra-detailed, hyperreal, saturated colors, crisp midday light. Aspect ratio 4:5, 4K.
```

<a id="posters-typography-03"></a>
### 77. 四种文字的咖啡馆黑板菜单

作者 [@Dheepanratnam](https://x.com/Dheepanratnam) · 3:4 · **[▶ 在 APIKO 运行](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03)** · [原帖](https://x.com/Dheepanratnam/status/2107534300044316830)

<table>
<tr><td align="center"><a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03.webp" width="190" alt="四种文字的咖啡馆黑板菜单 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-2.webp" width="190" alt="四种文字的咖啡馆黑板菜单 – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-3.webp" width="190" alt="四种文字的咖啡馆黑板菜单 – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-4.webp" width="190" alt="四种文字的咖啡馆黑板菜单 – Nano Banana 2.1 4"></a></td></tr>
</table>

**提示词:**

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
### 181. 空荡商店街里的巨型折纸锦鲤

作者 [@Aki_LIG](https://x.com/Aki_LIG) · 16:9 · **[▶ 在 APIKO 运行](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08)** · [原帖](https://x.com/Aki_LIG/status/2107971985640956014)

<a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-08.webp" width="480" alt="空荡商店街里的巨型折纸锦鲤 – Nano Banana 2.1"></a>

**提示词:**

```text
Photograph an extraordinary original art installation in an empty old Japanese shopping arcade at dawn. A gigantic red and ivory origami koi floats gracefully through the vaulted corridor above a shallow mirror of water. The folded paper scales and angular fins are unmistakably handmade, long rows of closed shop shutters recede into soft haze. Quiet documentary architectural photography, believable paper texture and reflections, striking sense of scale, no readable signs or text.
```

<a id="illustration-art-10"></a>
### 151. 刺绣雪山夜行列车

作者 [@Aki_LIG](https://x.com/Aki_LIG) · 4:3 · **[▶ 在 APIKO 运行](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10)** · [原帖](https://x.com/Aki_LIG/status/2107842447577321841)

<a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-10.webp" width="480" alt="刺绣雪山夜行列车 – Nano Banana 2.1"></a>

**提示词:**

```text
An exquisite original hand-embroidered textile artwork photographed in rich macro detail: a tiny night train travels through snowy mountains beneath a sky of metallic-thread stars on deep indigo cloth. Satin stitches, raised wool snow, fine gold running stitches for windows, subtle silk-thread aurora; the landscape tells a quiet imaginative story. Warm directional craft-studio light reveals every fiber, sophisticated composition, no words or logos.
```

<a id="product-ecommerce-29"></a>
### 29. 夏日泳池水波与焦散

作者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ 在 APIKO 运行](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29)** · [原帖](https://github.com/lygerone/awesome-nano-banana-prompts#summer-pool-water-and-caustics)

<table>
<tr><td align="center"><a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29.webp" width="260" alt="夏日泳池水波与焦散 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29-2.webp" width="260" alt="夏日泳池水波与焦散 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 这条需要你自己上传参考图。

**提示词:**

```text
Keep the product unchanged. Place it standing in shallow, crystal-clear turquoise pool water, with dancing sunlight caustics across the product and gentle ripples around its base. Bright tropical sunlight, refreshing summer campaign look.
```

- **[🛍️ 查看「商品与电商」全部 39 条](prompts/product-ecommerce_zh-CN.md)**
- **[✏️ 查看「照片编辑」全部 35 条](prompts/image-editing_zh-CN.md)**
- **[🔤 查看「文字、菜单与海报」全部 26 条](prompts/posters-typography_zh-CN.md)**
- **[📷 查看「人像与摄影」全部 41 条](prompts/portrait-photography_zh-CN.md)**
- **[🎨 查看「插画与艺术」全部 32 条](prompts/illustration-art_zh-CN.md)**
- **[🏙️ 查看「场景与风景」全部 20 条](prompts/scenes-places_zh-CN.md)**

<a id="faq"></a>
## ❓ 常见问题

<details>
<summary><b>这些 Nano Banana 2.1 提示词可以免费用吗？</b></summary>

任何提示词都可以复制、修改和运行。提示词和效果归卡片标注的创作者所有，商用效果图前请先看原帖。lygerone 的卡片按 CC BY 4.0 许可，注明出处即可使用。

</details>

<details>
<summary><b>Nano Banana 2.1 支持哪些画幅比例？</b></summary>

auto 加 14 种：1:1、2:3、3:2、3:4、4:3、4:5、5:4、9:16、16:9、21:9，以及长条横幅 1:4、4:1、1:8、8:1。不传 size 时，生成默认 1:1，编辑沿用参考图的比例。

</details>

<details>
<summary><b>分辨率可以选哪些？</b></summary>

resolution 可选 1k、2k、4k，默认 1k。每档按张计价，价格见模型页。

</details>

<details>
<summary><b>Nano Banana 2.1 最多能传几张参考图？</b></summary>

images 最多 14 个 HTTPS 图片地址，用于 POST /v1/images/edits。本地文件先用 POST /v1/uploads/images 上传。

</details>

<details>
<summary><b>Nano Banana 2.1 能联网搜索吗？</b></summary>

能。web_search 用谷歌搜索结果、image_search 用谷歌图片结果给画面找依据，在 APIKO 都不额外收费。

</details>

<details>
<summary><b>编辑类提示词需要蒙版吗？</b></summary>

不需要。这里的编辑卡片只靠上传的图片和文字就能用。需要手绘蒙版的提示词没有收录，因为试用台没有蒙版画笔。

</details>

<details>
<summary><b>提示词用什么语言写？</b></summary>

提示词按作者原文展示，有英文、日文和中文，没有翻译。可以原样复制，也可以改写成你习惯的语言。

</details>

<details>
<summary><b>为什么我跑出来的和卡片不一样？</b></summary>

图像模型每次生成的结果都不同。作者也可能用了参考图、更高分辨率、思考等级，或在 Google Flow、Gemini 等其他应用里生成。

</details>

<details>
<summary><b>该选 Nano Banana 2.1、Nano Banana 2 还是 Pro？</b></summary>

大多数新项目先用 2.1，尤其是海报文字、长条横幅和需要最新信息的提示词。模型页把三者的画幅、参考图上限、速度和价格放在一起对比。

</details>


<a id="related"></a>
## 🔗 相关链接

- [Nano Banana 2.1 提示词 · apiko.app](https://apiko.app/zh/nano-banana-2-1-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2.1](https://apiko.app/zh/models/nano-banana-2.1?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2](https://apiko.app/zh/models/nano-banana-2?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana Pro](https://apiko.app/zh/models/nano-banana-pro?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [GPT Image 2.6 提示词](https://apiko.app/zh/gpt-image-2-6-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana MCP](https://apiko.app/zh/nano-banana-mcp?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [APIKO API 代码示例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**更多提示词合集**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts/blob/main/README_zh-CN.md)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts/blob/main/README_zh-CN.md)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_zh-CN.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_zh-CN.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_zh-CN.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_zh-CN.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_zh-CN.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_zh-CN.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_zh-CN.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_zh-CN.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_zh-CN.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_zh-CN.md)

<a id="license"></a>
## 📄 许可与出处

提示词和效果归每张卡片标注的创作者所有，卡片可跳转到原帖。署名 lygerone 的卡片来自 awesome-nano-banana-prompts 仓库，按 CC BY 4.0 许可使用。标题、简介、译文和生成脚本采用 [CC BY 4.0](LICENSE) 许可。来源仓库的许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

如果这份合集帮你省了时间，点个 ⭐ 能让更多人看到。

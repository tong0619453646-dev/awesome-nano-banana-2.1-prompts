<div align="center">

<a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-nano-banana-2.1-prompts"><img src="assets/banner.jpg" alt="Awesome Nano Banana 2.1 Prompts" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-193_cases-111111)](README.md#menu)
[![Try Nano Banana 2.1 on APIKO](https://img.shields.io/badge/Try_Nano_Banana_2.1-on_APIKO-4F46E5)](https://apiko.app/models/nano-banana-2.1?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=model_try)
[![Nano Banana 2.1 API docs](https://img.shields.io/badge/Nano_Banana_2.1-API_docs-111111)](https://apiko.app/docs/api-manual/image-series/nano-banana-2.1/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Current-111111)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)

</div>

# Awesome Nano Banana 2.1 Prompts

<a id="introduction"></a>
## 🌟 Introduction

**Nano Banana 2.1 prompts: 193 copy-ready examples with their results, from product photos and photo edits to multilingual menus, posters and portraits.**

Each prompt comes with the image it produced. Copy it, or send it to the playground and change the details.

Search and filter them on [apiko.app/nano-banana-2-1-prompts](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=intro).

> [!NOTE]
> Each prompt is kept exactly as its author posted it, so most are in English; titles and descriptions are ours. Every case credits the author and links to the original post.

<a id="quick-start"></a>
## 🚀 Quick start

**In the browser:** every case has a **Run on APIKO** link. It opens the example on [apiko.app](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=browser); press **Use** there to load the prompt into the Nano Banana 2.1 playground.

**With the API:** create an [APIKO API key](https://apiko.app/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=api_key), then create an async task and poll it until the image is ready.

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

Endpoints: `POST https://api.apiko.app/v1/images/generations` (create a task) · `GET https://api.apiko.app/v1/tasks/{id}` (read the status and result)

<a id="how-to-write"></a>
## ✍️ How to write a Nano Banana 2.1 prompt

Four structures that recur in the prompts on this page.

- **Keep the product, change the rest** · `Keep [product] exactly + new surface or scene + light + shadow` — The e-commerce prompts open by locking the shape, label, colors and proportions, then describe only the background, the light and a contact shadow.
- **Quote the exact text** · `Object + "exact words in quotes" + script or language + where it sits` — Menus, signs and newspapers put every line in quotes and name the script, so prices, Arabic joins and Hindi words come out as written.
- **Lock the face from a photo** · `Use the reference only for the face + new hair, outfit, scene and camera` — Portrait prompts say which features to keep from the upload and redesign everything else, which keeps one person consistent across a series.
- **Count and place things** · `exactly N + object + position in the frame` — Stress-test prompts list counts and positions as JSON fields, and give clocks and watches an exact time such as 10:42.

**What the examples show**

- **Number the images you upload.** Two-image prompts refer to IMG_1 and IMG_2, or image1 and image2, so the model knows which picture is the scene and which is the product or style.
- **JSON works as well as prose.** Several portraits and tests are written as JSON with fields for camera, subject and lighting, which makes one part easy to change without touching the rest.
- **Search fills in real facts.** The violin and launch-poster prompts ask the model to look things up first, so the plaque text and poster details come from current information.
- **Leave blanks in a template.** Template prompts mark what to replace in brackets, such as [NAME] or [medium close-up], and keep the lighting and framing fixed.
- **Edits need a source image.** Cards marked as needing a reference only work after you upload your own photo; the before image on the card shows what kind of photo fits.

<a id="menu"></a>
## 📑 Menu

- [⭐ Featured](#featured) (6)
- [🛍️ Products and e-commerce](prompts/product-ecommerce.md) (39) — Packshots, scene swaps, colorways, try-ons and seasonal sets that keep the product itself unchanged.
- [✏️ Photo editing](prompts/image-editing.md) (35) — Retouching, restoration, style changes and wallpapers made from a photo you upload.
- [🔤 Text, menus and posters](prompts/posters-typography.md) (26) — Chalkboards, newspapers, shop signs and posters where every word and price has to come out right.
- [📷 Portraits and photography](prompts/portrait-photography.md) (41) — Phone snapshots, editorials and film-look portraits, some locked to the face in a reference photo.
- [🎨 Illustration and art](prompts/illustration-art.md) (32) — Character sheets, comics, picture-book creatures, embroidery, paper craft and optical illusions.
- [🏙️ Scenes and places](prompts/scenes-places.md) (20) — Landscapes, streets and interiors, plus scenes built to test counting, clocks and hands.
- [❓ FAQ](#faq)
- [🔗 Related](#related)

<a id="featured"></a>
## ⭐ Featured

<a id="illustration-art-05"></a>
### 146. Human history inside a nautilus shell

by [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ Run on APIKO](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05)** · [Original post](https://x.com/AIWithRaza/status/2107539621169016910)

<a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-05.webp" width="480" alt="Human history inside a nautilus shell – Nano Banana 2.1"></a>

**Prompt:**

```text
A breathtaking macro photograph of a chambered nautilus shell cut in half, resting on black velvet, its pearlescent nacre glowing with iridescent pink, gold and blue. Eight chambers along the spiral each hold a tiny, lit miniature world showing one era of human history, in order from the innermost chamber to the outermost: a cave with a campfire and handprint paintings; scribes carving hieroglyphs by oil lamp; an ancient library of scrolls; a medieval stained-glass workshop; a Renaissance artist's studio with sketches of flying machines; a steam-age workshop full of gears and a printing press; a 1960s mission control room with glowing screens; and, in the largest outer chamber, a child at a window looking up at a sky full of stars, holding a paper rocket. A thin thread of golden light passes through every chamber, connecting the eras like the shell's real siphuncle. Each miniature is warmly lit like a lantern, so the whole spiral glows from within. Cinematic studio lighting, ultra-fine detail, shallow depth of field, awe-inspiring and dreamlike, yet photographically real. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-06"></a>
### 179. Tulip park that forms a skull from above

by [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ Run on APIKO](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06)** · [Original post](https://x.com/AIWithRaza/status/2107541381153493327)

<a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-06.webp" width="480" alt="Tulip park that forms a skull from above – Nano Banana 2.1"></a>

**Prompt:**

```text
A breathtaking aerial drone photo, looking straight down, of a giant flower festival in a vibrant tulip park on a sunny spring day. The whole park is designed so that, seen from above, it forms a perfect human skull: an oval of tall dark-green hedges traces the outline of the skull and jaw; two large round ponds of deep black water form the eye sockets, each with a single white swan floating in it like a glint in the eye; a triangular bed of dark-red tulips forms the nose; and two curved rows of white beach umbrellas form the upper and lower teeth. Everywhere else, the park explodes with color: rainbow stripes of tulips in pink, orange, yellow, purple and red, hundreds of tiny people picnicking on blankets, kids flying kites, a carousel, food trucks and balloons. Up close it looks like pure joy; from a distance, the skull is unmistakable. Ultra-detailed, hyperreal, saturated colors, crisp midday light. Aspect ratio 4:5, 4K.
```

<a id="posters-typography-03"></a>
### 77. Chalkboard menu in four scripts

by [@Dheepanratnam](https://x.com/Dheepanratnam) · 3:4 · **[▶ Run on APIKO](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03)** · [Original post](https://x.com/Dheepanratnam/status/2107534300044316830)

<table>
<tr><td align="center"><a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03.webp" width="190" alt="Chalkboard menu in four scripts – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-2.webp" width="190" alt="Chalkboard menu in four scripts – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-3.webp" width="190" alt="Chalkboard menu in four scripts – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-4.webp" width="190" alt="Chalkboard menu in four scripts – Nano Banana 2.1 4"></a></td></tr>
</table>

**Prompt:**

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
### 181. Giant origami koi in an empty arcade

by [@Aki_LIG](https://x.com/Aki_LIG) · 16:9 · **[▶ Run on APIKO](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08)** · [Original post](https://x.com/Aki_LIG/status/2107971985640956014)

<a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-08.webp" width="480" alt="Giant origami koi in an empty arcade – Nano Banana 2.1"></a>

**Prompt:**

```text
Photograph an extraordinary original art installation in an empty old Japanese shopping arcade at dawn. A gigantic red and ivory origami koi floats gracefully through the vaulted corridor above a shallow mirror of water. The folded paper scales and angular fins are unmistakably handmade, long rows of closed shop shutters recede into soft haze. Quiet documentary architectural photography, believable paper texture and reflections, striking sense of scale, no readable signs or text.
```

<a id="illustration-art-10"></a>
### 151. Embroidered night train through snowy mountains

by [@Aki_LIG](https://x.com/Aki_LIG) · 4:3 · **[▶ Run on APIKO](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10)** · [Original post](https://x.com/Aki_LIG/status/2107842447577321841)

<a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-10.webp" width="480" alt="Embroidered night train through snowy mountains – Nano Banana 2.1"></a>

**Prompt:**

```text
An exquisite original hand-embroidered textile artwork photographed in rich macro detail: a tiny night train travels through snowy mountains beneath a sky of metallic-thread stars on deep indigo cloth. Satin stitches, raised wool snow, fine gold running stitches for windows, subtle silk-thread aurora; the landscape tells a quiet imaginative story. Warm directional craft-studio light reveals every fiber, sophisticated composition, no words or logos.
```

<a id="product-ecommerce-29"></a>
### 29. Summer pool water and caustics

by [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ Run on APIKO](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29)** · [Original post](https://github.com/lygerone/awesome-nano-banana-prompts#summer-pool-water-and-caustics)

<table>
<tr><td align="center"><a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29.webp" width="260" alt="Summer pool water and caustics – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29-2.webp" width="260" alt="Summer pool water and caustics – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 Upload your own reference image for this one.

**Prompt:**

```text
Keep the product unchanged. Place it standing in shallow, crystal-clear turquoise pool water, with dancing sunlight caustics across the product and gentle ripples around its base. Bright tropical sunlight, refreshing summer campaign look.
```

- **[🛍️ All 39 Products and e-commerce cases](prompts/product-ecommerce.md)**
- **[✏️ All 35 Photo editing cases](prompts/image-editing.md)**
- **[🔤 All 26 Text, menus and posters cases](prompts/posters-typography.md)**
- **[📷 All 41 Portraits and photography cases](prompts/portrait-photography.md)**
- **[🎨 All 32 Illustration and art cases](prompts/illustration-art.md)**
- **[🏙️ All 20 Scenes and places cases](prompts/scenes-places.md)**

<a id="faq"></a>
## ❓ FAQ

<details>
<summary><b>Are these Nano Banana 2.1 prompts free to use?</b></summary>

You can copy, edit and run any prompt. The prompts and results belong to the creators credited on each card, so check the original post before reusing a result commercially. The lygerone cards are under CC BY 4.0 with credit.

</details>

<details>
<summary><b>Which aspect ratios does Nano Banana 2.1 support?</b></summary>

auto plus 14 ratios: 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, and the long banner shapes 1:4, 4:1, 1:8 and 8:1. Without size, generations are 1:1 and edits keep the reference image's ratio.

</details>

<details>
<summary><b>What resolutions can I choose?</b></summary>

resolution takes 1k, 2k or 4k, with 1k as the default. Each tier has its own price per image, listed on the model page.

</details>

<details>
<summary><b>How many reference images can Nano Banana 2.1 take?</b></summary>

Up to 14 HTTPS image URLs in images, for POST /v1/images/edits. A local file has to be uploaded first with POST /v1/uploads/images.

</details>

<details>
<summary><b>Can Nano Banana 2.1 search the web?</b></summary>

Yes. web_search grounds the image in Google search results and image_search in Google image results; neither costs extra on APIKO.

</details>

<details>
<summary><b>Can I use the edit prompts without a mask?</b></summary>

Yes. Every edit card here works from the uploaded image and the text alone. Prompts that need a hand-painted mask were left out because the playground has no mask brush.

</details>

<details>
<summary><b>Which language should I write the prompts in?</b></summary>

The prompts are shown in the author's original language, including English, Japanese and Chinese, and are not translated. Copy them as they are or rewrite them in the language you prefer.

</details>

<details>
<summary><b>Why does my result look different from the card?</b></summary>

Image models give a different result on each run. Authors may also have used a reference image, a higher resolution, a thinking level or another app such as Google Flow or Gemini.

</details>

<details>
<summary><b>Should I use Nano Banana 2.1, Nano Banana 2 or Pro?</b></summary>

Start with 2.1 for most new projects, especially text on posters, long banners and prompts that need current facts. The model pages compare ratios, reference limits, speed and price side by side.

</details>


<a id="related"></a>
## 🔗 Related

- [Nano Banana 2.1 Prompts · apiko.app](https://apiko.app/nano-banana-2-1-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2.1](https://apiko.app/models/nano-banana-2.1?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2](https://apiko.app/models/nano-banana-2?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana Pro](https://apiko.app/models/nano-banana-pro?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [GPT Image 2.6 prompts](https://apiko.app/gpt-image-2-6-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana MCP](https://apiko.app/nano-banana-mcp?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Code examples for the APIKO API](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**More prompt collections**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts)

<a id="license"></a>
## 📄 License and credits

Prompts and results belong to the creators credited on each card, which links to the original post. Cards credited to lygerone come from the awesome-nano-banana-prompts repository under CC BY 4.0. Titles, descriptions, translations and the build scripts are released under [CC BY 4.0](LICENSE). Licenses of the source repositories: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

If this list saves you time, a ⭐ helps others find it.

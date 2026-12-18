<div align="center">

<a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-nano-banana-2.1-prompts"><img src="assets/banner.jpg" alt="Awesome Nano Banana 2.1 프롬프트" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-193_cases-111111)](README_ko.md#menu)
[![Try Nano Banana 2.1 on APIKO](https://img.shields.io/badge/Try_Nano_Banana_2.1-on_APIKO-4F46E5)](https://apiko.app/ko/models/nano-banana-2.1?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=model_try)
[![Nano Banana 2.1 API docs](https://img.shields.io/badge/Nano_Banana_2.1-API_docs-111111)](https://apiko.app/docs/api-manual/image-series/nano-banana-2.1/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-Current-111111)](README_ko.md)

</div>

# Awesome Nano Banana 2.1 프롬프트

<a id="introduction"></a>
## 🌟 소개

**Nano Banana 2.1 프롬프트: 결과 이미지와 함께 바로 복사할 수 있는 예시 193개. 제품 사진, 사진 편집, 다국어 메뉴, 포스터, 인물까지.**

프롬프트마다 실제로 만들어진 이미지가 있습니다. 그대로 복사하거나 플레이그라운드로 보내 세부만 바꿔 보세요.

검색과 필터는 [apiko.app/nano-banana-2-1-prompts](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=intro).

> [!NOTE]
> 프롬프트는 작성자가 올린 원문 그대로라 대부분 영어입니다. 제목과 설명은 저희가 썼습니다. 모든 예시에 작성자와 원본 게시물 링크를 달았습니다.

<a id="quick-start"></a>
## 🚀 빠른 시작

**브라우저에서:** 모든 예시에 **APIKO에서 실행** 링크가 있습니다. [apiko.app](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=browser)에서 해당 예시가 열리며, **사용**을 누르면 프롬프트가 Nano Banana 2.1 플레이그라운드에 채워집니다.

**API로:** [APIKO API 키](https://apiko.app/ko/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=api_key)를 만든 뒤 비동기 작업을 생성하고, 이미지가 완성될 때까지 상태를 조회합니다.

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

엔드포인트: `POST https://api.apiko.app/v1/images/generations` (작업 생성) · `GET https://api.apiko.app/v1/tasks/{id}` (상태와 결과 조회)

<a id="how-to-write"></a>
## ✍️ Nano Banana 2.1 프롬프트 쓰는 법

이 페이지 프롬프트에 반복해서 나오는 네 가지 구조.

- **제품은 그대로, 나머지만 바꾸기** · `[제품] 그대로 유지 + 새 바닥이나 장면 + 조명 + 그림자` — 이커머스 프롬프트는 먼저 형태·라벨·색·비율을 고정하고, 배경과 조명, 접지 그림자만 설명합니다.
- **글자는 따옴표로 그대로** · `사물 + "따옴표 속 문구" + 문자나 언어 + 위치` — 메뉴, 간판, 신문은 모든 줄을 따옴표에 넣고 문자 종류를 밝혀서 가격, 아랍어 연결, 힌디어가 적은 대로 나옵니다.
- **사진으로 얼굴 고정** · `참고 이미지는 얼굴에만 + 새 헤어, 의상, 장면, 카메라` — 인물 프롬프트는 업로드에서 지킬 이목구비를 적고 나머지는 새로 정해, 시리즈 내내 같은 사람을 유지합니다.
- **개수와 위치 지정** · `정확히 N개 + 사물 + 화면 속 위치` — 스트레스 테스트 프롬프트는 개수와 위치를 JSON 필드로 나열하고, 시계에는 10:42 같은 정확한 시각을 줍니다.

**예시에서 알 수 있는 것**

- **업로드한 이미지에 번호를 붙이세요.** 두 장 프롬프트는 IMG_1, IMG_2 또는 image1, image2로 불러서 어느 쪽이 장면이고 어느 쪽이 제품이나 스타일인지 알려 줍니다.
- **JSON도 문장만큼 잘 통합니다.** 일부 인물·테스트 프롬프트는 카메라, 인물, 조명을 JSON 필드로 써서 한 부분만 쉽게 바꿀 수 있습니다.
- **검색이 실제 정보를 채웁니다.** 바이올린과 출시 포스터 프롬프트는 먼저 찾아보게 해서 명판 문구와 포스터 내용이 최신 정보에서 나옵니다.
- **템플릿에는 빈칸을 두세요.** 템플릿 프롬프트는 [NAME], [medium close-up]처럼 바꿀 부분을 대괄호로 표시하고 조명과 구도는 고정합니다.
- **편집에는 원본 사진이 필요합니다.** 참고 이미지가 필요한 카드는 내 사진을 올려야 작동합니다. 카드의 원본 이미지가 어떤 사진이 맞는지 보여 줍니다.

<a id="menu"></a>
## 📑 목차

- [⭐ 추천](#featured) (6)
- [🛍️ 제품·이커머스](prompts/product-ecommerce_ko.md) (39) — 흰 배경 컷, 배경 교체, 컬러 미리보기, 가상 피팅, 시즌 연출. 제품 자체는 그대로 둡니다.
- [✏️ 사진 편집](prompts/image-editing_ko.md) (35) — 업로드한 사진으로 보정, 복원, 스타일 변환, 배경화면을 만듭니다.
- [🔤 글자·메뉴·포스터](prompts/posters-typography_ko.md) (26) — 칠판 메뉴, 신문, 간판, 포스터처럼 글자와 가격이 정확해야 하는 이미지.
- [📷 인물·사진](prompts/portrait-photography_ko.md) (41) — 폰 스냅, 화보, 필름 감성 인물. 일부는 참고 사진 속 얼굴을 고정합니다.
- [🎨 일러스트·아트](prompts/illustration-art_ko.md) (32) — 캐릭터 시트, 만화, 그림책 생물, 자수, 페이퍼 크래프트, 착시.
- [🏙️ 장면·풍경](prompts/scenes-places_ko.md) (20) — 풍경, 거리, 실내, 그리고 개수·시계·손을 시험하는 장면.
- [❓ 자주 묻는 질문](#faq)
- [🔗 관련 링크](#related)

<a id="featured"></a>
## ⭐ 추천

<a id="illustration-art-05"></a>
### 146. 앵무조개 껍데기 속 인류의 역사

작성자 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05)** · [원본 게시물](https://x.com/AIWithRaza/status/2107539621169016910)

<a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-05.webp" width="480" alt="앵무조개 껍데기 속 인류의 역사 – Nano Banana 2.1"></a>

**프롬프트:**

```text
A breathtaking macro photograph of a chambered nautilus shell cut in half, resting on black velvet, its pearlescent nacre glowing with iridescent pink, gold and blue. Eight chambers along the spiral each hold a tiny, lit miniature world showing one era of human history, in order from the innermost chamber to the outermost: a cave with a campfire and handprint paintings; scribes carving hieroglyphs by oil lamp; an ancient library of scrolls; a medieval stained-glass workshop; a Renaissance artist's studio with sketches of flying machines; a steam-age workshop full of gears and a printing press; a 1960s mission control room with glowing screens; and, in the largest outer chamber, a child at a window looking up at a sky full of stars, holding a paper rocket. A thin thread of golden light passes through every chamber, connecting the eras like the shell's real siphuncle. Each miniature is warmly lit like a lantern, so the whole spiral glows from within. Cinematic studio lighting, ultra-fine detail, shallow depth of field, awe-inspiring and dreamlike, yet photographically real. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-06"></a>
### 179. 위에서 보면 해골이 되는 튤립 공원

작성자 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06)** · [원본 게시물](https://x.com/AIWithRaza/status/2107541381153493327)

<a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-06.webp" width="480" alt="위에서 보면 해골이 되는 튤립 공원 – Nano Banana 2.1"></a>

**프롬프트:**

```text
A breathtaking aerial drone photo, looking straight down, of a giant flower festival in a vibrant tulip park on a sunny spring day. The whole park is designed so that, seen from above, it forms a perfect human skull: an oval of tall dark-green hedges traces the outline of the skull and jaw; two large round ponds of deep black water form the eye sockets, each with a single white swan floating in it like a glint in the eye; a triangular bed of dark-red tulips forms the nose; and two curved rows of white beach umbrellas form the upper and lower teeth. Everywhere else, the park explodes with color: rainbow stripes of tulips in pink, orange, yellow, purple and red, hundreds of tiny people picnicking on blankets, kids flying kites, a carousel, food trucks and balloons. Up close it looks like pure joy; from a distance, the skull is unmistakable. Ultra-detailed, hyperreal, saturated colors, crisp midday light. Aspect ratio 4:5, 4K.
```

<a id="posters-typography-03"></a>
### 77. 네 가지 문자로 쓴 카페 칠판 메뉴

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03)** · [원본 게시물](https://x.com/Dheepanratnam/status/2107534300044316830)

<table>
<tr><td align="center"><a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03.webp" width="190" alt="네 가지 문자로 쓴 카페 칠판 메뉴 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-2.webp" width="190" alt="네 가지 문자로 쓴 카페 칠판 메뉴 – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-3.webp" width="190" alt="네 가지 문자로 쓴 카페 칠판 메뉴 – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-4.webp" width="190" alt="네 가지 문자로 쓴 카페 칠판 메뉴 – Nano Banana 2.1 4"></a></td></tr>
</table>

**프롬프트:**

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
### 181. 텅 빈 아케이드의 거대 종이접기 잉어

작성자 [@Aki_LIG](https://x.com/Aki_LIG) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08)** · [원본 게시물](https://x.com/Aki_LIG/status/2107971985640956014)

<a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-08.webp" width="480" alt="텅 빈 아케이드의 거대 종이접기 잉어 – Nano Banana 2.1"></a>

**프롬프트:**

```text
Photograph an extraordinary original art installation in an empty old Japanese shopping arcade at dawn. A gigantic red and ivory origami koi floats gracefully through the vaulted corridor above a shallow mirror of water. The folded paper scales and angular fins are unmistakably handmade, long rows of closed shop shutters recede into soft haze. Quiet documentary architectural photography, believable paper texture and reflections, striking sense of scale, no readable signs or text.
```

<a id="illustration-art-10"></a>
### 151. 자수로 놓은 설산 야간열차

작성자 [@Aki_LIG](https://x.com/Aki_LIG) · 4:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10)** · [원본 게시물](https://x.com/Aki_LIG/status/2107842447577321841)

<a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-10.webp" width="480" alt="자수로 놓은 설산 야간열차 – Nano Banana 2.1"></a>

**프롬프트:**

```text
An exquisite original hand-embroidered textile artwork photographed in rich macro detail: a tiny night train travels through snowy mountains beneath a sky of metallic-thread stars on deep indigo cloth. Satin stitches, raised wool snow, fine gold running stitches for windows, subtle silk-thread aurora; the landscape tells a quiet imaginative story. Warm directional craft-studio light reveals every fiber, sophisticated composition, no words or logos.
```

<a id="product-ecommerce-29"></a>
### 29. 여름 수영장 물결과 커스틱

작성자 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29)** · [원본 게시물](https://github.com/lygerone/awesome-nano-banana-prompts#summer-pool-water-and-caustics)

<table>
<tr><td align="center"><a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29.webp" width="260" alt="여름 수영장 물결과 커스틱 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29-2.webp" width="260" alt="여름 수영장 물결과 커스틱 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
Keep the product unchanged. Place it standing in shallow, crystal-clear turquoise pool water, with dancing sunlight caustics across the product and gentle ripples around its base. Bright tropical sunlight, refreshing summer campaign look.
```

- **[🛍️ 제품·이커머스 전체 39개 보기](prompts/product-ecommerce_ko.md)**
- **[✏️ 사진 편집 전체 35개 보기](prompts/image-editing_ko.md)**
- **[🔤 글자·메뉴·포스터 전체 26개 보기](prompts/posters-typography_ko.md)**
- **[📷 인물·사진 전체 41개 보기](prompts/portrait-photography_ko.md)**
- **[🎨 일러스트·아트 전체 32개 보기](prompts/illustration-art_ko.md)**
- **[🏙️ 장면·풍경 전체 20개 보기](prompts/scenes-places_ko.md)**

<a id="faq"></a>
## ❓ 자주 묻는 질문

<details>
<summary><b>이 Nano Banana 2.1 프롬프트는 무료로 써도 되나요?</b></summary>

모든 프롬프트를 복사·수정·실행할 수 있습니다. 프롬프트와 결과물의 권리는 카드에 표시된 제작자에게 있으니, 결과물을 상업적으로 쓰기 전에 원문을 확인하세요. lygerone 카드는 출처 표기 시 CC BY 4.0으로 쓸 수 있습니다.

</details>

<details>
<summary><b>Nano Banana 2.1은 어떤 화면 비율을 지원하나요?</b></summary>

auto와 14가지 비율: 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 그리고 긴 배너형 1:4, 4:1, 1:8, 8:1. size를 생략하면 생성은 1:1, 편집은 참고 이미지 비율을 따릅니다.

</details>

<details>
<summary><b>해상도는 무엇을 고를 수 있나요?</b></summary>

resolution은 1k, 2k, 4k 중 하나이며 기본값은 1k입니다. 등급마다 장당 가격이 다르며 모델 페이지에 나와 있습니다.

</details>

<details>
<summary><b>참고 이미지는 몇 장까지 넣을 수 있나요?</b></summary>

POST /v1/images/edits의 images에 HTTPS 이미지 URL을 최대 14개까지 넣을 수 있습니다. 로컬 파일은 먼저 POST /v1/uploads/images로 올리세요.

</details>

<details>
<summary><b>Nano Banana 2.1은 웹 검색을 할 수 있나요?</b></summary>

네. web_search는 Google 검색 결과, image_search는 Google 이미지 결과를 근거로 이미지를 만들며, APIKO에서는 둘 다 추가 요금이 없습니다.

</details>

<details>
<summary><b>편집 프롬프트에 마스크가 필요한가요?</b></summary>

아니요. 여기 편집 카드는 업로드한 이미지와 텍스트만으로 작동합니다. 손으로 칠한 마스크가 필요한 프롬프트는 플레이그라운드에 마스크 브러시가 없어 제외했습니다.

</details>

<details>
<summary><b>프롬프트는 어떤 언어로 써야 하나요?</b></summary>

프롬프트는 영어, 일본어, 중국어 등 작성자의 원문 그대로이며 번역하지 않았습니다. 그대로 복사하거나 편한 언어로 다시 써도 됩니다.

</details>

<details>
<summary><b>결과가 카드와 다르게 나오는 이유는?</b></summary>

이미지 모델은 실행할 때마다 다른 결과를 냅니다. 작성자가 참고 이미지, 더 높은 해상도, thinking level을 쓰거나 Google Flow, Gemini 같은 다른 앱에서 만들었을 수도 있습니다.

</details>

<details>
<summary><b>Nano Banana 2.1, Nano Banana 2, Pro 중 무엇을 써야 하나요?</b></summary>

대부분의 새 프로젝트는 2.1로 시작하세요. 특히 포스터 글자, 긴 배너, 최신 정보가 필요한 프롬프트에 맞습니다. 모델 페이지에서 비율, 참고 이미지 한도, 속도, 가격을 나란히 비교할 수 있습니다.

</details>


<a id="related"></a>
## 🔗 관련 링크

- [Nano Banana 2.1 프롬프트 · apiko.app](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2.1](https://apiko.app/ko/models/nano-banana-2.1?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2](https://apiko.app/ko/models/nano-banana-2?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana Pro](https://apiko.app/ko/models/nano-banana-pro?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [GPT Image 2.6 프롬프트](https://apiko.app/ko/gpt-image-2-6-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana MCP](https://apiko.app/ko/nano-banana-mcp?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [APIKO API 코드 예시](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**다른 프롬프트 모음**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts/blob/main/README_ko.md)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts/blob/main/README_ko.md)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ko.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ko.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ko.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ko.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ko.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ko.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ko.md)

<a id="license"></a>
## 📄 라이선스와 출처

프롬프트와 결과물의 권리는 각 카드에 표시된 제작자에게 있으며, 카드에서 원문 게시물로 이동할 수 있습니다. lygerone 표기 카드는 awesome-nano-banana-prompts 저장소의 CC BY 4.0 콘텐츠입니다. 제목, 설명, 번역, 빌드 스크립트는 [CC BY 4.0](LICENSE)으로 배포합니다. 출처 저장소의 라이선스는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다.

이 목록이 도움이 됐다면 ⭐ 를 눌러 다른 사람도 찾을 수 있게 해 주세요.

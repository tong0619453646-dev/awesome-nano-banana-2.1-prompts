<div align="center">

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-nano-banana-2.1-prompts"><img src="assets/banner.jpg" alt="Awesome Nano Banana 2.1 プロンプト集" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-164_cases-111111)](README_ja.md#menu)
[![Try Nano Banana 2.1 on APIKO](https://img.shields.io/badge/Try_Nano_Banana_2.1-on_APIKO-4F46E5)](https://apiko.app/ja/models/nano-banana-2.1?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=model_try)
[![Nano Banana 2.1 API docs](https://img.shields.io/badge/Nano_Banana_2.1-API_docs-111111)](https://apiko.app/ja/docs/api-manual/image-series/nano-banana-2.1/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)
[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5_%E6%97%A5%E6%9C%AC%E8%AA%9E-Current-111111)](README_ja.md)

</div>

# Awesome Nano Banana 2.1 プロンプト集

<a id="introduction"></a>
## 🌟 はじめに

**Nano Banana 2.1 のプロンプト集。商品写真、写真編集、多言語のメニュー、ポスター、人物写真まで、生成結果付きでそのままコピーできる作例を164件掲載しています。**

各プロンプトに、実際に生成された画像を添えています。コピーするか、プレイグラウンドに送って細部を変えてください。

オンラインでの検索・絞り込み： [apiko.app/nano-banana-2-1-prompts](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=intro).

> [!NOTE]
> プロンプトは作成者が投稿した原文のまま掲載しているため、多くは英語です。タイトルと解説は私たちが執筆しました。すべての事例に作成者と元の投稿へのリンクを記載しています。

<a id="quick-start"></a>
## 🚀 クイックスタート

**ブラウザで使う：** 各事例の **APIKO で実行** リンクから [apiko.app](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=browser) の該当ページを開き、**使う** を押すと Nano Banana 2.1 プレイグラウンドにプロンプトが入力されます。

**API で使う：** [APIKO API キー](https://apiko.app/ja/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=api_key) を作成し、非同期タスクを作成して画像が完成するまでステータスをポーリングします。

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

エンドポイント: `POST https://api.apiko.app/v1/images/generations` (タスク作成) · `GET https://api.apiko.app/v1/tasks/{id}` (ステータスと結果を取得)

<a id="how-to-write"></a>
## ✍️ Nano Banana 2.1 のプロンプトの書き方

このページのプロンプトに繰り返し出てくる4つの型です。

- **商品はそのまま、ほかを変える** · `[商品] をそのまま保つ + 新しい台やシーン + 光 + 影` — EC 向けのプロンプトは、まず形、ラベル、色、比率を固定し、そのあと背景、光、接地影だけを描写します。
- **文言をそのまま引用する** · `対象 + 「引用符で囲んだ正確な文言」 + 文字や言語 + 配置` — メニュー、看板、新聞はすべての行を引用符で囲み、文字の種類を指定します。そのため価格、アラビア文字のつながり、ヒンディー語がプロンプトに書いたとおりに出力されます。
- **写真の顔を固定する** · `参照画像は顔だけに使う + 新しい髪型、服、シーン、カメラ` — 人物のプロンプトは、アップロード画像から残す特徴を指定し、それ以外をすべて作り直します。こうすると連作でも同じ人物を保てます。
- **数と位置を指定する** · `ちょうど N 個 + 対象 + 画面内の位置` — ストレステストのプロンプトは個数と位置を JSON のフィールドで列挙し、時計や腕時計には10:42のような正確な時刻を指定します。

**作例からわかること**

- **アップロードする画像に番号を振ります。** 2枚の画像を使うプロンプトは IMG_1 と IMG_2、または image1 と image2 と書き、どれがシーンでどれが商品やスタイルかをモデルに伝えます。
- **JSON でも文章と同じように書けます。** いくつかの人物写真やテストは、カメラ、被写体、ライティングのフィールドを持つ JSON で書かれており、ほかの部分に触れずに一部だけを変えやすくなっています。
- **検索で実在の情報を補えます。** バイオリンやローンチポスターのプロンプトは先に情報を調べさせるため、銘板の文字やポスターの内容が最新の情報になります。
- **テンプレートには空欄を残します。** テンプレートのプロンプトは、[NAME] や [medium close-up] のように置き換える部分を角かっこで示し、ライティングと構図は固定します。
- **編集には元画像が必要です。** 参照画像が必要と表示されたカードは、自分の写真をアップロードしないと使えません。カードの編集前の画像を見れば、どんな写真が合うかわかります。

<a id="menu"></a>
## 📑 目次

- [🛍️ 商品・EC](#product-ecommerce) (35)
  - [個数を指定したフラットレイと10:42の時計](#product-ecommerce-01)
  - [番号付きの指先、3:15の腕時計、ニットウール](#product-ecommerce-02)
  - [博物館の展示ケースに入ったストラディバリウス](#product-ecommerce-03)
  - [美容広告の開始フレーム：手に持ったティントスティック](#product-ecommerce-04)
  - [商品写真1枚からバッグの UGC 写真](#product-ecommerce-05)
  - [EC モール向けの白背景商品写真](#product-ecommerce-06)
  - [黒アクリルへの鏡面反射](#product-ecommerce-07)
  - [やわらかな影で浮かせたメインビジュアル](#product-ecommerce-08)
  - [ライトグレー背景の真俯瞰フラットレイ](#product-ecommerce-09)
  - [カタログ向けの斜め45度アングル](#product-ecommerce-10)
  - [詳細画像用の素材クローズアップ](#product-ecommerce-11)
  - [4色のカラーバリエーションを並べる](#product-ecommerce-12)
  - [パッケージの文字をスペイン語に翻訳](#product-ecommerce-13)
  - [朝の光の中、トラバーチンの台に置いた商品](#product-ecommerce-14)
  - [水滴のついた大理石の洗面台](#product-ecommerce-15)
  - [キッチン小物を添えたオークのテーブル](#product-ecommerce-16)
  - [打ちっぱなしコンクリートの台、テック系](#product-ecommerce-17)
  - [明るくモダンなリビングのシーン](#product-ecommerce-18)
  - [日差しの中のピクニックシート](#product-ecommerce-19)
  - [ネオンに照らされたゲーミングデスク](#product-ecommerce-20)
  - [ほこりと指紋を除去](#product-ecommerce-21)
  - [自分で用意したシーンに商品を配置](#product-ecommerce-22)
  - [2つの商品を1枚にまとめる](#product-ecommerce-23)
  - [既存カタログのトーンに合わせる](#product-ecommerce-24)
  - [ゴーストマネキンからストリートのモデル着用へ](#product-ecommerce-25)
  - [2枚の写真からバーチャル試着](#product-ecommerce-26)
  - [モデル撮影用のクリーンなスタジオ背景](#product-ecommerce-27)
  - [クリスマスのモミと温かいボケ](#product-ecommerce-28)
  - [夏のプールの水面とコースティクス](#product-ecommerce-29)
  - [ブラックフライデーの黒と金の台座](#product-ecommerce-30)
  - [旧正月の赤と金](#product-ecommerce-31)
  - [チャコールグレーのダブルスーツを着た街角メンズルック](#product-ecommerce-32)
  - [焦げ茶のニットポロとレザートートの欧州ストリート型録](#product-ecommerce-33)
  - [トープ色のスエードシャツジャケットを着た静謐ラグジュアリー写真](#product-ecommerce-34)
  - [コーヒーと新聞を持つ冬欧州街角のスエードボマー着こなし](#product-ecommerce-35)
- [✏️ 写真編集](#image-editing) (24)
  - [写真がインクスケッチの画集ページに溶けていく](#image-editing-01)
  - [雨のバスの窓に浮かぶガラスの音楽プレーヤー](#image-editing-02)
  - [メカを投げ飛ばすキャラクター、ダッチアングル](#image-editing-03)
  - [インスタント写真に写り込む秘密の影](#image-editing-04)
  - [紙幣を編集：バナナの電話と新しい文言](#image-editing-05)
  - [彫刻風の紙幣を油彩画に描き直す](#image-editing-06)
  - [どんな写真も新聞の切れ端で再構成](#image-editing-07)
  - [自然な肌レタッチ](#image-editing-08)
  - [普段の写真をビジネス用ヘッドショットに](#image-editing-09)
  - [白背景の証明写真](#image-editing-10)
  - [色あせた古い写真を修復](#image-editing-11)
  - [モノクロ写真をカラー化](#image-editing-12)
  - [ブレとノイズを補正](#image-editing-13)
  - [露出不足の写真を明るくする](#image-editing-14)
  - [ペットをコレクションフィギュアに](#image-editing-15)
  - [写真を水彩イラストに](#image-editing-16)
  - [写真を 3D クレイキャラクターに](#image-editing-17)
  - [鉛筆スケッチを製品レンダーに](#image-editing-18)
  - [参照画像のスタイルを借りる](#image-editing-19)
  - [写真を3:2の壁紙に拡張](#image-editing-20)
  - [映画のスチル風壁紙](#image-editing-21)
  - [ガッシュイラストの壁紙](#image-editing-22)
  - [ミニマルなグラデーション壁紙](#image-editing-23)
  - [ポーズと衣装・背景を保ったまま逆アングルに切り替える](#image-editing-24)
- [🔤 文字・メニュー・ポスター](#posters-typography) (20)
  - [ウィーンのカフェ前に置かれた黒板メニュー](#posters-typography-01)
  - [メープルシロップで SUNDAY の文字](#posters-typography-02)
  - [4種類の文字で書いた黒板メニュー](#posters-typography-03)
  - [読める新聞の一面](#posters-typography-04)
  - [タイトルロゴ入り魔法少女アニメのキービジュアル](#posters-typography-05)
  - [Web 検索をもとに作るローンチポスター](#posters-typography-06)
  - [6種類の文字の看板が並ぶ雨の夜市](#posters-typography-07)
  - [雑誌見開き：パリのランウェイに盆栽クチュール](#posters-typography-08)
  - [余白を大きく取ったスイスグリッドのギャラリーポスター](#posters-typography-09)
  - [顔のパーツで名前を綴る半顔ポスター](#posters-typography-10)
  - [商品写真をセールポスターに](#posters-typography-11)
  - [販促画像の割引率を差し替え](#posters-typography-12)
  - [漫画インフォグラフィックと3D比喩を組み合わせた2×2解説ポスター](#posters-typography-13)
  - [太字の日本語見出しとアニメ美少女のYouTubeサムネイル](#posters-typography-14)
  - [上段の写真が下段でイラストに変わる雑誌風ポスター](#posters-typography-15)
  - [セピア色のコラージュと差し色でまとめるレトロ旅行ポスター](#posters-typography-16)
  - [ライフスタイル写真からパステル画へ移ろう縦型ポスター](#posters-typography-17)
  - [写真と手描き風アートを上下に並べたエディトリアルポスター雛形](#posters-typography-18)
  - [2D漫画の紙面から立体クレイの風刺装置が飛び出すポスター](#posters-typography-19)
  - [影だけが秘かな願望を映し出す手書きキャプション付きチェキ写真](#posters-typography-21)
- [📷 人物・写真](#portrait-photography) (37)
  - [Jess、無加工の UGC クリエイターのポートレート](#portrait-photography-01)
  - [Ana、ドラマ仕立て CM の母親](#portrait-photography-02)
  - [麺の丼を持つフラッシュのストリートポートレート](#portrait-photography-03)
  - [ドクロ柄スケートボードを持つ街角ポートレート](#portrait-photography-04)
  - [秋の歩道に赤いドレスと帽子](#portrait-photography-05)
  - [夜の渋谷スクランブル交差点に4人の友達](#portrait-photography-06)
  - [心霊廃屋で撮った素人の自撮り](#portrait-photography-07)
  - [ガソリンスタンドの飲料ケース横で夜のポートレート](#portrait-photography-08)
  - [横断歩道を真上から撮ったストリートスナップ](#portrait-photography-09)
  - [1980年代ファンタジー映画風、金髪の魔女のスチル](#portrait-photography-10)
  - [アップロード写真から明暗法のクローズアップ](#portrait-photography-11)
  - [ハイビスカスに囲まれたヴィンテージフィルム風ポートレート](#portrait-photography-12)
  - [階段でポニーテールを結ぶ iPhone フラッシュのスナップ](#portrait-photography-13)
  - [コンクリート階段の丸窓越しモノクロポートレート](#portrait-photography-14)
  - [車のサイドミラーに映る1960年代エディトリアル](#portrait-photography-15)
  - [空欄を埋める役員ポートレートのテンプレート](#portrait-photography-16)
  - [青とオレンジのシネマティックな光を浴びるひげの男性](#portrait-photography-17)
  - [雲の上の翡翠のテラスに立つ仙女](#portrait-photography-18)
  - [同じ顔で撮る日本のフィルムスナップ連作](#portrait-photography-19)
  - [窓光の中でろくろを回す老陶芸家](#portrait-photography-20)
  - [コバルトのリングセットに立つプラチナボブ](#portrait-photography-21)
  - [魚眼で撮った1990年代カフェの鏡越し自撮り](#portrait-photography-22)
  - [特大ブーケを抱えたラグジュアリーなエディトリアル](#portrait-photography-23)
  - [チェック柄ジャケットを着たローアングルのモノクロ男性ポートレート](#portrait-photography-24)
  - [植物温室のモンステラの葉越しに差し込む木漏れ日ポートレート](#portrait-photography-25)
  - [真珠飾りアイマスクとブラインドの朝日が差すペントハウス撮影](#portrait-photography-26)
  - [バーガンディのサテンドレスで振り返るビューティーポートレート](#portrait-photography-27)
  - [参照写真の目元だけを細い光条で照らす暗闇のモノクロ接写](#portrait-photography-28)
  - [夕暮れの屋上でチャコールコートを着たメンズポートレート](#portrait-photography-29)
  - [ニット帽と赤いジップジャケットのスタジオ人物写真](#portrait-photography-30)
  - [実写人物と本人モチーフの2次元ちびキャラが遊ぶコラボ写真](#portrait-photography-31)
  - [夕暮れの森で木に寄りかかり読書するコテージコア写真](#portrait-photography-32)
  - [赤いスタジオ光で撮る丸サングラス男性の3×3ポーズ集](#portrait-photography-33)
  - [バーガンディと砂金の煙に包まれた参照画像のポートレート](#portrait-photography-34)
  - [クールなグラデ背景と動きのある髪のミニマルな横顔写真](#portrait-photography-35)
  - [ライラック色のアイパッチとアイスコーヒーの鏡越し自撮り](#portrait-photography-36)
  - [赤いフードジャケットと琥珀色サングラスのローアングル写真](#portrait-photography-37)
- [🎨 イラスト・アート](#illustration-art) (28)
  - [頭部なしの三面図と顔のアップ1枚](#illustration-art-01)
  - [月夜の湖畔にいるもふもふのモスマン](#illustration-art-02)
  - [イルミネーションに絡まったクリスマスの恐竜](#illustration-art-03)
  - [迷宮へと開く哲学者の紙幣](#illustration-art-04)
  - [オウムガイの殻に描く人類史](#illustration-art-05)
  - [同じ4人のキャラクターで描く4コマ漫画](#illustration-art-06)
  - [絵の具チューブから絞り出した4枚のレリーフ画](#illustration-art-07)
  - [2×2グリッドの線の錯視](#illustration-art-08)
  - [月明かりの森に光るキノコ](#illustration-art-09)
  - [雪山を走る夜行列車の刺繍](#illustration-art-10)
  - [オーロラの蓮が咲く銀河の湖に立つ少女](#illustration-art-11)
  - [HUD 付きの築城ゲーム画面](#illustration-art-12)
  - [黄色い小鳥と優しいビッグフット](#illustration-art-13)
  - [七宝と金で飾ったマキシマリズムの渾天儀](#illustration-art-14)
  - [緑のパーカーの幾何学的ファッションイラスト](#illustration-art-15)
  - [添付キャラが住む手のひらサイズの秋ミニチュアドールハウス](#illustration-art-16)
  - [アルコールマーカーで描く秋のマグカップと手元](#illustration-art-17)
  - [マット調3D俯瞰：小さなカボチャと紅葉のフラットレイ](#illustration-art-18)
  - [カラーブロック柄の3Dペーパークラフト風ファッション画](#illustration-art-19)
  - [サングラスとバッグを合わせた立体切り絵風ファッション画](#illustration-art-20)
  - [大きな頭と動物の相棒を描くミクストメディア絵本風テンプレート](#illustration-art-21)
  - [カメラを指さす友人2人の幾何学的ファッションイラスト](#illustration-art-22)
  - [ケープを羽織った絵本風動物キャラクター3体](#illustration-art-23)
  - [星空を泳ぐ巨大な海亀と浮遊映画スタジオの島](#illustration-art-25)
  - [プラチナ銀髪の少女を描く厚塗りアニメ設定資料](#illustration-art-26)
  - [頭に落ち葉をのせた鉛筆と水彩のフクロウ](#illustration-art-28)
  - [6匹の模様入り猫が重なるフォークアート風ガッシュ画](#illustration-art-29)
  - [クッキーをつまみ食いする1950年代風エルフ姿のアライグマ](#illustration-art-30)
- [🏙️ シーン・風景](#scenes-places) (20)
  - [鏡のような塩湖に赤い傘](#scenes-places-01)
  - [藍色の夕暮れの空の下にひとり立つ人](#scenes-places-02)
  - [宇宙から見たインド上空の地平線](#scenes-places-03)
  - [夜のボスポラス海峡沿いに出るキョフテの屋台](#scenes-places-04)
  - [色あせた壁画の下に花を置く少年](#scenes-places-05)
  - [上から見るとドクロになるチューリップ公園](#scenes-places-06)
  - [カフェの場面：左手で書く人と、なみなみと注いだグラス](#scenes-places-07)
  - [無人のアーケードに浮かぶ巨大な折り紙の鯉](#scenes-places-08)
  - [霧の湖の手漕ぎボートと小さなキャプション](#scenes-places-09)
  - [バク転する3体のケンタウロス](#scenes-places-10)
  - [チェスの駒の影が描く街のスカイライン](#scenes-places-11)
  - [ちょうど4:37を指すカフェの時計](#scenes-places-12)
  - [草原の積雲の下に立つカウボーイ](#scenes-places-13)
  - [2000年代初頭のネットカフェで撮った低画質ウェブカメラ風カップル写真](#scenes-places-14)
  - [夕暮れのコモ湖畔テラスでコーヒーを飲むタキシード姿の男性](#scenes-places-15)
  - [暖色のホテル客室で激しく回転するスリラー映画風アナモルフィックスチル](#scenes-places-16)
  - [6言語の看板がくっきり読める雨の夜の屋台街](#scenes-places-17)
  - [半割りのオウムガイの隔壁に並ぶ8時代の人類史ジオラマ](#scenes-places-18)
  - [ドローン真上俯瞰：花壇と池が骸骨を描くチューリップ公園](#scenes-places-19)
  - [ガラスケースに展示されたストラディヴァリウスの現地報道写真](#scenes-places-20)
- [❓ よくある質問](#faq)
- [🔗 関連リンク](#related)

<a id="product-ecommerce"></a>
## 🛍️ 商品・EC

> 白背景の商品写真、背景差し替え、カラーバリエーション、試着、季節の演出。どれも商品そのものは変えません。 · 35 件

<a id="product-ecommerce-01"></a>
### 1. 個数を指定したフラットレイと10:42の時計

作成者 [@Dheepanratnam](https://x.com/Dheepanratnam) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-01#product-ecommerce-01)** · [元の投稿](https://x.com/Dheepanratnam/status/2107534294927413696)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-01#product-ecommerce-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-01.webp" width="190" alt="個数を指定したフラットレイと10:42の時計 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-01#product-ecommerce-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-01-2.webp" width="190" alt="個数を指定したフラットレイと10:42の時計 – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-01#product-ecommerce-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-01-3.webp" width="190" alt="個数を指定したフラットレイと10:42の時計 – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-01#product-ecommerce-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-01-4.webp" width="190" alt="個数を指定したフラットレイと10:42の時計 – Nano Banana 2.1 4"></a></td></tr>
</table>

**プロンプト:**

```text
{
  "shot": "top-down flat lay, 90-degree overhead, photorealistic, sharp focus edge to edge",
  "surface": "weathered oak table",
  "lighting": "soft north-facing window light from the top edge of frame",
  "objects": [
    "exactly 3 red apples in the top-left corner",
    "exactly 7 silver paperclips in a straight horizontal line along the bottom edge",
    "a round analogue wall clock in the centre with hands clearly showing 10:42",
    "one blue ceramic mug, handle pointing right, in the top-right corner",
    "exactly 5 yellow pencils fanned out to the left of the clock",
    "a single green leaf resting on top of the mug rim",
    "2 white dice showing a 6 and a 3, bottom-right corner",
    "an open notebook on the right of the clock with the handwritten word 'ADHERENCE'"
  ],
  "rules": ["every count is exact", "every position is exact", "no other objects, no people, no hands, no extra fruit"]
}
```

<a id="product-ecommerce-02"></a>
### 2. 番号付きの指先、3:15の腕時計、ニットウール

作成者 [@Dheepanratnam](https://x.com/Dheepanratnam) · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-02#product-ecommerce-02)** · [元の投稿](https://x.com/Dheepanratnam/status/2107534303907225645)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-02#product-ecommerce-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-02.webp" width="190" alt="番号付きの指先、3:15の腕時計、ニットウール – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-02#product-ecommerce-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-02-2.webp" width="190" alt="番号付きの指先、3:15の腕時計、ニットウール – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-02#product-ecommerce-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-02-3.webp" width="190" alt="番号付きの指先、3:15の腕時計、ニットウール – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-02#product-ecommerce-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-02-4.webp" width="190" alt="番号付きの指先、3:15の腕時計、ニットウール – Nano Banana 2.1 4"></a></td></tr>
</table>

**プロンプト:**

```text
{
  "subject": "an adult's right hand, palm facing camera, all five fingers spread",
  "markings": "the numbers 1, 2, 3, 4, 5 written in black marker on the fingertips, thumb = 1 through little finger = 5",
  "accessory": "a vintage steel wristwatch on the wrist, dial facing camera, hands showing 3:15",
  "texture_1": "chunky cream cable-knit wool sleeve pushed up to mid-forearm, individual fibres visible",
  "texture_2": "small water droplets on the skin of the palm",
  "background": "dark slate grey seamless backdrop",
  "camera": "100mm macro lens, f/8, studio softbox from the left",
  "rules": ["exactly five fingers", "correct anatomy and knuckle creases", "numbers sharp and in the stated order", "watch time exactly as stated", "photoreal, no plastic skin"]
}
```

<a id="product-ecommerce-03"></a>
### 3. 博物館の展示ケースに入ったストラディバリウス

作成者 [@PElfines71321](https://x.com/PElfines71321) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-03#product-ecommerce-03)** · [元の投稿](https://x.com/PElfines71321/status/2107521814113263727)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-03#product-ecommerce-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-03.webp" width="260" alt="博物館の展示ケースに入ったストラディバリウス – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-03#product-ecommerce-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-03-2.webp" width="260" alt="博物館の展示ケースに入ったストラディバリウス – Nano Banana 2.1 2"></a></td></tr>
</table>

**プロンプト:**

```text
世界で一番高価なストラディヴァリのバイオリンをショーケースの中に入れた状態で展示している様子を、現地でプロカメラマンが撮影したスチル写真として作画して。
```

<a id="product-ecommerce-04"></a>
### 4. 美容広告の開始フレーム：手に持ったティントスティック

作成者 [@Justin_lords](https://x.com/Justin_lords) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-04#product-ecommerce-04)** · [元の投稿](https://x.com/Justin_lords/status/2107832260032606378)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-04#product-ecommerce-04"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-04.webp" width="480" alt="美容広告の開始フレーム：手に持ったティントスティック – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create a photorealistic first frame for a human-led beauty advertisement. An original fictional adult woman aged 28, warm medium-brown skin with visible natural pores and a few faint freckles, dark brown eyes, shoulder-length dark-brown wavy hair worn loose, simple small gold stud earrings, plain cream cotton crew-neck T-shirt. Friendly expressive face with normal asymmetry. Subtle natural makeup, not airbrushed.A believable modest apartment bathroom beside a window, soft morning daylight, cream painted wall, muted green tile detail, blurred ordinary towel in background. Casual premium creator UGC, recorded on a good smartphone, natural depth of field, mild phone-camera grain, realistic everyday exposure. Portrait framing. No studio glamour lighting, no cinematic teal-orange grade, no beauty filter.She stands facing the phone camera, framed from mid-chest to just above her head, eyes looking directly into the lens, with an engaged conversational expression and mouth gently closed. One small unbranded lip-and-cheek tint stick: short matte warm-ivory cylindrical barrel, muted terracotta band around its base, rounded dusty-rose cream tip exposed. Simple solid geometry, no text, no logo, no transparent packaging. A cosmetic concept product, not a real brand.She holds exactly one tint stick upright in her right hand at upper-chest height, clearly visible beside her face. Five anatomically correct fingers and a natural relaxed grip, product not touching her face. Her other hand is out of frame. Hair tucked away from her right cheek.Leave modest room above her head and below the product for small later captions. Single person. No writing, overlay, collage, inset, watermark or logos. Skin and hands must look like an ordinary unretouched phone photograph.
```

<a id="product-ecommerce-05"></a>
### 5. 商品写真1枚からバッグの UGC 写真

作成者 [@modisulak](https://x.com/modisulak) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-05#product-ecommerce-05)** · [元の投稿](https://x.com/modisulak/status/2107232476905291892)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-05#product-ecommerce-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-05.webp" width="320" alt="商品写真1枚からバッグの UGC 写真 – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
A UGC Image of this Bag
```

<a id="product-ecommerce-06"></a>
### 6. EC モール向けの白背景商品写真

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-06#product-ecommerce-06)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#pure-white-marketplace-packshot)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-06#product-ecommerce-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-06.webp" width="260" alt="EC モール向けの白背景商品写真 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-06#product-ecommerce-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-06-2.webp" width="260" alt="EC モール向けの白背景商品写真 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product exactly as it is, including its shape, label, colors and proportions. Replace the background with pure white (#FFFFFF) and center the product. Light it with soft, even studio light from both sides and add a subtle natural contact shadow under its base. Crisp edges, no color spill, clean e-commerce packshot.
```

<a id="product-ecommerce-07"></a>
### 7. 黒アクリルへの鏡面反射

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-07#product-ecommerce-07)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#black-acrylic-mirror-reflection)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-07#product-ecommerce-07"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-07.webp" width="260" alt="黒アクリルへの鏡面反射 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-07#product-ecommerce-07"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-07-2.webp" width="260" alt="黒アクリルへの鏡面反射 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on glossy black acrylic with a crisp mirror reflection that fades downward. Use a dark, seamless background and a dramatic rim light along both edges of the product. Deep contrast, luxury brand look, ultra-sharp detail.
```

<a id="product-ecommerce-08"></a>
### 8. やわらかな影で浮かせたメインビジュアル

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-08#product-ecommerce-08)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#floating-hero-shot)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-08#product-ecommerce-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-08.webp" width="260" alt="やわらかな影で浮かせたメインビジュアル – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-08#product-ecommerce-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-08-2.webp" width="260" alt="やわらかな影で浮かせたメインビジュアル – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Make it float about 2 cm above a seamless off-white studio backdrop, with a soft, diffused shadow on the floor directly beneath it. Soft overhead lighting, clean and minimal catalog style.
```

<a id="product-ecommerce-09"></a>
### 9. ライトグレー背景の真俯瞰フラットレイ

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-09#product-ecommerce-09)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#overhead-flat-lay-on-light-gray)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-09#product-ecommerce-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-09.webp" width="260" alt="ライトグレー背景の真俯瞰フラットレイ – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-09#product-ecommerce-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-09-2.webp" width="260" alt="ライトグレー背景の真俯瞰フラットレイ – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product exactly as it is, including its shape, stitching, colors and any logo. Show it as an overhead flat lay, photographed straight down and centered on a light gray seamless background. Soft, even lighting with only a faint shadow. Clean, minimal marketplace listing photo.
```

<a id="product-ecommerce-10"></a>
### 10. カタログ向けの斜め45度アングル

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-10#product-ecommerce-10)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#three-quarter-catalog-angle)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-10#product-ecommerce-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-10.webp" width="260" alt="カタログ向けの斜め45度アングル – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-10#product-ecommerce-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-10-2.webp" width="260" alt="カタログ向けの斜め45度アングル – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product's design, colors, materials and logo exactly as they are. Show it at a three-quarter angle, turned about 45 degrees to the left, on a pure white background with a soft contact shadow. Even studio lighting, consistent e-commerce catalog style.
```

<a id="product-ecommerce-11"></a>
### 11. 詳細画像用の素材クローズアップ

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-11#product-ecommerce-11)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#material-close-up-for-detail-images)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-11#product-ecommerce-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-11.webp" width="260" alt="詳細画像用の素材クローズアップ – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-11#product-ecommerce-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-11-2.webp" width="260" alt="詳細画像用の素材クローズアップ – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this into a close-up detail shot of the product's material and craftsmanship. Fill the frame with its surface texture, stitching and hardware, using a shallow depth of field and soft side light that brings out the texture. Keep the colors, materials and hardware finish exactly as in the original photo.
```

<a id="product-ecommerce-12"></a>
### 12. 4色のカラーバリエーションを並べる

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-12#product-ecommerce-12)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#preview-colorways-side-by-side)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-12#product-ecommerce-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-12.webp" width="260" alt="4色のカラーバリエーションを並べる – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-12#product-ecommerce-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-12-2.webp" width="260" alt="4色のカラーバリエーションを並べる – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Show this product in four colorways side by side: its original color, sage green, sand beige and charcoal black. Keep the shape, materials, details and logo identical across all four. Space them evenly on a light gray background with the same soft studio light and matching shadows.
```

<a id="product-ecommerce-13"></a>
### 13. パッケージの文字をスペイン語に翻訳

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-13#product-ecommerce-13)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#translate-the-text-on-packaging)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-13#product-ecommerce-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-13.webp" width="260" alt="パッケージの文字をスペイン語に翻訳 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-13#product-ecommerce-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-13-2.webp" width="260" alt="パッケージの文字をスペイン語に翻訳 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Translate the English text on the packaging into Spanish. Keep the brand name as it is, and give each translated line the same typeface, size, color and position as the original. Leave the product, the rest of the packaging and the background unchanged.
```

<a id="product-ecommerce-14"></a>
### 14. 朝の光の中、トラバーチンの台に置いた商品

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-14#product-ecommerce-14)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#travertine-block-in-morning-light)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-14#product-ecommerce-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-14.webp" width="260" alt="朝の光の中、トラバーチンの台に置いた商品 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-14#product-ecommerce-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-14-2.webp" width="260" alt="朝の光の中、トラバーチンの台に置いた商品 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product exactly as it is, including its shape, label and colors. Place it on a raw-cut beige travertine block with a few dried botanical stems beside it. Soft morning window light casts dappled leaf shadows across the scene. Warm, organic mood, shallow depth of field, editorial lifestyle photo.
```

<a id="product-ecommerce-15"></a>
### 15. 水滴のついた大理石の洗面台

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-15#product-ecommerce-15)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#marble-vanity-with-water-droplets)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-15#product-ecommerce-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-15.webp" width="260" alt="水滴のついた大理石の洗面台 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-15#product-ecommerce-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-15-2.webp" width="260" alt="水滴のついた大理石の洗面台 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on a polished white Carrara marble bathroom vanity with fine water droplets on the surface. Soft light through a frosted window, a blurred luxury spa bathroom in the background. Fresh, clean skincare advertising look with crisp focus on the product.
```

<a id="product-ecommerce-16"></a>
### 16. キッチン小物を添えたオークのテーブル

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-16#product-ecommerce-16)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#oak-table-with-kitchen-props)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-16#product-ecommerce-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-16.webp" width="260" alt="キッチン小物を添えたオークのテーブル – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-16#product-ecommerce-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-16-2.webp" width="260" alt="キッチン小物を添えたオークのテーブル – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on a natural oak tabletop with visible wood grain, with a ceramic cup and a linen napkin nearby. Warm daylight from a side window, authentic Scandinavian home atmosphere, f/4 depth of field, product in sharp focus.
```

<a id="product-ecommerce-17"></a>
### 17. 打ちっぱなしコンクリートの台、テック系

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-17#product-ecommerce-17)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#concrete-podium-tech-style)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-17#product-ecommerce-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-17.webp" width="260" alt="打ちっぱなしコンクリートの台、テック系 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-17#product-ecommerce-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-17-2.webp" width="260" alt="打ちっぱなしコンクリートの台、テック系 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on a minimalist raw gray concrete cylinder podium with a few brushed-metal geometric shapes around it. Cool architectural light with sharp, angular shadows. Modern industrial look for tech accessories, high detail.
```

<a id="product-ecommerce-18"></a>
### 18. 明るくモダンなリビングのシーン

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-18#product-ecommerce-18)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#bright-modern-living-room)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-18#product-ecommerce-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-18.webp" width="260" alt="明るくモダンなリビングのシーン – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-18#product-ecommerce-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-18-2.webp" width="260" alt="明るくモダンなリビングのシーン – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product exactly as it is, including its shape, finish and colors. Place it on a light oak sideboard in a bright, modern living room, with a sofa and green plants softly blurred behind it. Natural daylight from a large window, shadows that match the light, photorealistic interior catalog photo.
```

<a id="product-ecommerce-19"></a>
### 19. 日差しの中のピクニックシート

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-19#product-ecommerce-19)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#sunny-picnic-blanket)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-19#product-ecommerce-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-19.webp" width="260" alt="日差しの中のピクニックシート – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-19#product-ecommerce-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-19-2.webp" width="260" alt="日差しの中のピクニックシート – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on a red and white checkered picnic blanket in a sunny park, with a wicker basket and fresh fruit nearby and trees softly blurred in the background. Bright natural daylight with soft shadows, shallow depth of field, cheerful summer lifestyle photo.
```

<a id="product-ecommerce-20"></a>
### 20. ネオンに照らされたゲーミングデスク

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-20#product-ecommerce-20)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#neon-gaming-desk)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-20#product-ecommerce-20"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-20.webp" width="260" alt="ネオンに照らされたゲーミングデスク – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-20#product-ecommerce-20"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-20-2.webp" width="260" alt="ネオンに照らされたゲーミングデスク – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged, including its shape, buttons and logo. Place it on a dark desk mat in a gaming setup, with a mechanical keyboard and the glow of a monitor softly blurred behind it. Purple and cyan neon light with subtle RGB reflections along the product's edges. Moody, high-contrast tech product photo.
```

<a id="product-ecommerce-21"></a>
### 21. ほこりと指紋を除去

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-21#product-ecommerce-21)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#remove-dust-and-fingerprints)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-21#product-ecommerce-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-21.webp" width="260" alt="ほこりと指紋を除去 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-21#product-ecommerce-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-21-2.webp" width="260" alt="ほこりと指紋を除去 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Remove all dust, lint, fingerprints and fine scratches from the product's surface. Keep its shape, color, glossy finish, logo and reflections exactly as they are, and leave the background unchanged. Clean, freshly unboxed look.
```

<a id="product-ecommerce-22"></a>
### 22. 自分で用意したシーンに商品を配置

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-22#product-ecommerce-22)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#place-a-product-into-your-scene)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-22#product-ecommerce-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-22.webp" width="190" alt="自分で用意したシーンに商品を配置 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-22#product-ecommerce-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-22-2.webp" width="190" alt="自分で用意したシーンに商品を配置 – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-22#product-ecommerce-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-22-3.webp" width="190" alt="自分で用意したシーンに商品を配置 – Nano Banana 2.1 3"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Place the product from IMG_2 on the table in IMG_1. Keep the product's shape, label and colors exactly as in IMG_2. Match IMG_1's perspective, lighting direction and color temperature, and add a natural contact shadow so the product looks photographed in place. Keep the rest of IMG_1 unchanged.
```

<a id="product-ecommerce-23"></a>
### 23. 2つの商品を1枚にまとめる

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-23#product-ecommerce-23)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#bundle-two-products-into-one-shot)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-23#product-ecommerce-23"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-23.webp" width="190" alt="2つの商品を1枚にまとめる – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-23#product-ecommerce-23"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-23-2.webp" width="190" alt="2つの商品を1枚にまとめる – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-23#product-ecommerce-23"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-23-3.webp" width="190" alt="2つの商品を1枚にまとめる – Nano Banana 2.1 3"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Combine the product in IMG_1 and the product in IMG_2 into one bundle photo. Keep both products exactly as they are, including their shapes, labels and colors. Arrange them side by side on a pure white background with the same soft studio light and natural contact shadows. Clean gift-set listing image.
```

<a id="product-ecommerce-24"></a>
### 24. 既存カタログのトーンに合わせる

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-24#product-ecommerce-24)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#match-your-existing-catalog-look)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-24#product-ecommerce-24"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-24.webp" width="190" alt="既存カタログのトーンに合わせる – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-24#product-ecommerce-24"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-24-2.webp" width="190" alt="既存カタログのトーンに合わせる – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-24#product-ecommerce-24"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-24-3.webp" width="190" alt="既存カタログのトーンに合わせる – Nano Banana 2.1 3"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Restyle IMG_1 to match the look of IMG_2: use the same background color, lighting direction, shadow style and color grade. Keep the product in IMG_1 exactly as it is, including its shape, label and colors. Do not copy the product or props from IMG_2.
```

<a id="product-ecommerce-25"></a>
### 25. ゴーストマネキンからストリートのモデル着用へ

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-25#product-ecommerce-25)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#ghost-mannequin-to-street-model)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-25#product-ecommerce-25"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-25.webp" width="260" alt="ゴーストマネキンからストリートのモデル着用へ – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-25#product-ecommerce-25"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-25-2.webp" width="260" alt="ゴーストマネキンからストリートのモデル着用へ – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Show the garment in this photo worn by a tall female model walking on a European cobblestone street. Keep the garment exactly as it is: cut, color, pattern, buttons and seams. Natural fabric folds and movement, golden-hour side light, 35mm street fashion photo.
```

<a id="product-ecommerce-26"></a>
### 26. 2枚の写真からバーチャル試着

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-26#product-ecommerce-26)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#virtual-try-on)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-26#product-ecommerce-26"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-26.webp" width="190" alt="2枚の写真からバーチャル試着 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-26#product-ecommerce-26"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-26-2.webp" width="190" alt="2枚の写真からバーチャル試着 – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-26#product-ecommerce-26"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-26-3.webp" width="190" alt="2枚の写真からバーチャル試着 – Nano Banana 2.1 3"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Dress the person in IMG_1 in the garment from IMG_2. Keep the person's face, hairstyle, body shape and pose unchanged. Keep the garment's cut, color, fabric texture and seams exactly as in IMG_2, with natural folds that fit the pose. Keep IMG_1's background and lighting.
```

<a id="product-ecommerce-27"></a>
### 27. モデル撮影用のクリーンなスタジオ背景

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-27#product-ecommerce-27)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#clean-studio-backdrop-for-model-shots)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-27#product-ecommerce-27"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-27.webp" width="260" alt="モデル撮影用のクリーンなスタジオ背景 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-27#product-ecommerce-27"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-27-2.webp" width="260" alt="モデル撮影用のクリーンなスタジオ背景 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the model, pose, outfit and the lighting on the model exactly as they are. Replace the cluttered background with a seamless light gray studio backdrop and add a soft, natural shadow on the floor behind the feet. Clean fashion e-commerce look.
```

<a id="product-ecommerce-28"></a>
### 28. クリスマスのモミと温かいボケ

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-28#product-ecommerce-28)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#christmas-pine-and-warm-bokeh)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-28#product-ecommerce-28"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-28.webp" width="260" alt="クリスマスのモミと温かいボケ – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-28#product-ecommerce-28"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-28-2.webp" width="260" alt="クリスマスのモミと温かいボケ – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on dark rustic wood surrounded by fresh pine branches and a few frosted pinecones, with golden fairy lights forming warm, round bokeh in the background. Cozy, premium Christmas campaign look.
```

<a id="product-ecommerce-29"></a>
### 29. 夏のプールの水面とコースティクス

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#summer-pool-water-and-caustics)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29.webp" width="260" alt="夏のプールの水面とコースティクス – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-29#product-ecommerce-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-29-2.webp" width="260" alt="夏のプールの水面とコースティクス – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it standing in shallow, crystal-clear turquoise pool water, with dancing sunlight caustics across the product and gentle ripples around its base. Bright tropical sunlight, refreshing summer campaign look.
```

<a id="product-ecommerce-30"></a>
### 30. ブラックフライデーの黒と金の台座

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-30#product-ecommerce-30)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#black-friday-black-and-gold-pedestal)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-30#product-ecommerce-30"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-30.webp" width="260" alt="ブラックフライデーの黒と金の台座 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-30#product-ecommerce-30"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-30-2.webp" width="260" alt="ブラックフライデーの黒と金の台座 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on a matte black hexagonal pedestal with polished brass edges, with flowing dark satin fabric in the background and a dramatic spotlight from above. Luxurious Black Friday campaign look, premium commercial photography. Do not add any text.
```

<a id="product-ecommerce-31"></a>
### 31. 旧正月の赤と金

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-31#product-ecommerce-31)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#lunar-new-year-red-and-gold)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-31#product-ecommerce-31"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-31.webp" width="260" alt="旧正月の赤と金 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-31#product-ecommerce-31"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-31-2.webp" width="260" alt="旧正月の赤と金 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Keep the product unchanged. Place it on a red lacquer tray with plum blossom branches and small gold ornaments around it, and blurred red paper lanterns glowing in the background. Warm, festive Lunar New Year campaign look with rich red and gold tones.
```

<a id="product-ecommerce-32"></a>
### 32. チャコールグレーのダブルスーツを着た街角メンズルック

作成者 [@pictsbyai](https://x.com/pictsbyai) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-32#product-ecommerce-32)** · [元の投稿](https://x.com/pictsbyai/status/2112458298603479350)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-32#product-ecommerce-32"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-32.webp" width="320" alt="チャコールグレーのダブルスーツを着た街角メンズルック – Nano Banana 2.1"></a>

**プロンプト:**

```text
👇

A confident handsome male in his late twenties or early thirties stands in a classic 45-degree turn with his weight comfortably shifted and shoulders level. He wears a meticulously tailored charcoal grey double-breasted suit, paired with a crisp white dress shirt, a dark patterned tie, and a precise white pocket square. His thick hair is scissor-cut with a classic taper and a deep side part roughly an inch and a half from the right, left three to four inches long on top to showcase a naturally wavy texture. The styling eschews artificial smoothness in favor of organic volume and movement, revealing natural imperfections, slight flyaways, and varying wave directions held by a low-shine, natural-finish paste. His candid expression features relaxed eyebrows and a softly closed mouth as his eyes gaze away toward the open negative space on the left side of the frame. His left arm extends downward with the fingers of his hand curled naturally and organically inward, exposing a silver-tone dress watch with a light dial peeking from beneath his stark white shirt cuff, while his right arm bends cleanly at the elbow, tucked deeply into his trouser pocket. He is framed straight-on outdoors against a medium-depth urban backdrop, standing upon solid, dark gray horizontal stone steps. To his left in the midground, a vintage wrought-iron door features black painted metal with decorative circular and scrolling motifs, softly out of focus. Dominating the right background is a weathered architectural stone pillar crafted from raw carved masonry. This warm taupe-gray and beige stone wall bears the authentic marks of old city buildings, showcasing a matte surface textured with horizontal carved ridges, vertical corner framing, subtle water staining, natural pitting, and patchy accumulations of soot. The scene is enveloped in a sophisticated, timeless urban elegance, illuminated by a single soft, diffused natural light source cascading from above. This moderate-intensity overhead lighting creates an asymmetrically balanced, medium-contrast palette, casting soft-edged, gray shadows subtly under his chin, beneath the structured suit lapels, and deep within the architectural recesses of the stone building. Specular highlights are beautifully preserved across his forehead, the bridge of his nose, his cheekbone, and the textured crests of his hair waves, while a gentle ambient fill maintains the rich charcoal, warm stone, black, and crisp white dominant tones. Captured as a tack-sharp digital menswear editorial photograph influenced by classic Pitti Uomo street style, the cinematic portrait utilizes an 85mm lens at an f/2.8 aperture and 1/250s shutter speed at ISO 100 for a realistic medium depth of field. Post-processing enhances the composition through a subtle warm neutral color grade, deliberately desaturated background elements to isolate the subject, gentle dodging and burning to define the jawline and structured suit lapels, and a delicate layer of film grain, all seamlessly framed in a 9:16 aspect ratio.
```

<a id="product-ecommerce-33"></a>
### 33. 焦げ茶のニットポロとレザートートの欧州ストリート型録

作成者 [@pictsbyai](https://x.com/pictsbyai) · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-33#product-ecommerce-33)** · [元の投稿](https://x.com/pictsbyai/status/2113183073689125330)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-33#product-ecommerce-33"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-33.webp" width="320" alt="焦げ茶のニットポロとレザートートの欧州ストリート型録 – Nano Banana 2.1"></a>

**プロンプト:**

```text
👇

A handsome male model walks confidently forward in a sophisticated, layered menswear ensemble, captured from a straight-on, chest-level perspective. His hair is a medium-length layered cut—shorter on the sides with three to four inches on top reaching his eyebrows—styled with a wet-look pomade that enhances its natural texture, featuring slight frizz and uneven clumping. A deep, off-center right part creates a deliberately disheveled look, allowing several loose, wavy S-curl strands to fall naturally across his forehead and right brow. His facial expression is composed and posed, with a closed neutral mouth, relaxed eyebrows, and a direct gaze framed by round tortoiseshell glasses. He wears a crisp white dress shirt with a visible collar and cuffs, paired with a brown tie and a chocolate dark espresso brown long-sleeve knit polo sweater featuring a buttoned placket. His lower half consists of dark brown double-pleated high-waisted trousers held by a cognac leather brown belt with a silver buckle, ending in black leather loafers. His left hand is tucked completely into his left front trouser pocket, pulling the fabric to create a subtle tension, while his right arm rests by his side, the hand securely gripping the dual leather handles of a large cognac brown leather tote bag with knuckles moderately visible. He strides across a foreground of worn, light gray-beige smooth concrete paving stones that bear subtle stains and natural texturing, grounding the scene in an authentic outdoor urban street setting. Behind him, the midground opens up into a slightly blurred, medium-depth classic European street featuring a warm stone beige limestone building facade. This pristine yet historically weathered ashlar masonry displays matte textures, horizontal block joints, and classical pilasters with structural reveals. To the mid-height right, a vintage black wrought-iron window balcony railing catches the eye with ornate gold and brass medallion detailing, beautifully contrasting the pale stone. The atmosphere evokes an elegant, quiet urban morning wrapped in a sophisticated monochromatic brown and neutral palette, illuminated by a single, large diffused source of open-sky daylight pouring in from above and slightly front-left. This soft, moderate-intensity outdoor light casts neutral ambient fill and short, gray shadows with soft gradual edges on the pavement beneath him, as well as subtle shading under his chin and the leather bag. Radiant, preserved specular highlights gently touch his forehead, the tip of his nose, the top curves of the leather tote bag, and the polished shoe leather, creating a dynamic, high-contrast visual hierarchy that draws the eye from his well-lit face down through the dark textures of his outfit. Rendered as tack-sharp digital photography reminiscent of high-end luxury menswear lookbooks and classic sartorial street style, the image utilizes an 85mm lens at f/2.8 with a 1/500s shutter speed to freeze motion while maintaining a crisp subject against the softened architectural backdrop, finalized with subtle warm color grading and selective clarity to enhance the intricate knitwear and leather textures, all beautifully framed in a 4:5 aspect ratio.
```

<a id="product-ecommerce-34"></a>
### 34. トープ色のスエードシャツジャケットを着た静謐ラグジュアリー写真

作成者 [@iamsofiaijaz](https://x.com/iamsofiaijaz) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-34#product-ecommerce-34)** · [元の投稿](https://x.com/iamsofiaijaz/status/2112387493178020109)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-34#product-ecommerce-34"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-34.webp" width="320" alt="トープ色のスエードシャツジャケットを着た静謐ラグジュアリー写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
👇 

Create an ultra-realistic luxury menswear editorial photograph of a stylish, handsome young man with thick, voluminous, swept-back dark brown hair, a neatly trimmed beard and mustache, and black rectangular sunglasses. He is leaning casually against a warm, textured beige sandstone wall, adjusting his sunglasses with one hand while keeping the other hand in his trouser pocket. His expression is calm, confident, masculine, and effortlessly sophisticated.

Outfit: A premium taupe-beige suede zip-up overshirt jacket with a structured collar, double-ended metal zipper, large patch chest pocket, and relaxed tailored fit. Underneath, a crisp white button-down shirt with the collar slightly open and cuffs visible. Matching light beige tailored trousers with subtle pleats. A sophisticated luxury wristwatch with a black leather strap completes the outfit.

Pose and composition: Three-quarter to nearly full-body portrait, subject positioned slightly left of center, body leaning naturally against the wall, one elbow bent as he adjusts his sunglasses, the other hand resting inside his pocket. Relaxed posture with a refined fashion-model presence.

Environment: Minimalist architectural setting with a warm sand-colored textured plaster wall, subtle natural imperfections, earthy brown and beige tones, and no distracting background elements.

Lighting: Soft natural golden-hour sunlight entering from the upper right, creating gentle highlights on the hair, face, suede jacket, and wall. Soft shadows, warm cinematic color grading, realistic skin texture, and beautiful tonal depth.

Photography style: High-end luxury fashion campaign, quiet luxury aesthetic, old-money menswear editorial, photorealistic skin and fabric textures, 85mm portrait lens, f/2.8, shallow depth of field, sophisticated neutral color palette, natural proportions, sharp facial details, premium magazine photography, vertical 2:3 composition, 8K detail.

Negative prompt: cartoon, illustration, CGI, plastic skin, excessive retouching, distorted hands, extra fingers, asymmetrical sunglasses, unnatural body proportions, blurry face, oversaturated colors, harsh flash, artificial lighting, logos, text, watermark, cluttered background.
```

<a id="product-ecommerce-35"></a>
### 35. コーヒーと新聞を持つ冬欧州街角のスエードボマー着こなし

作成者 [@pictsbyai](https://x.com/pictsbyai) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-35#product-ecommerce-35)** · [元の投稿](https://x.com/pictsbyai/status/2113545461860888960)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=product-ecommerce-35#product-ecommerce-35"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/product-ecommerce-35.webp" width="320" alt="コーヒーと新聞を持つ冬欧州街角のスエードボマー着こなし – Nano Banana 2.1"></a>

**プロンプト:**

```text
👇

A realistic, straight-on, eye-level medium-full street fashion editorial portrait captures a young man from the thighs up, centrally positioned and caught mid-stride with his weight shifted forward onto his left leg, his body angled fifteen degrees to the right with level, relaxed shoulders. He features medium-length wavy light brown hair styled in a center part with curtain bangs extending to his cheekbones and nape, showcasing natural textured layers with slight flyaways held back by rectangular sunglasses resting on top of his head. His expression is calm, focused, and aloof in a posed candid manner, with relaxed neutral eyebrows, lowered eyelids gazing down at his coffee cup, and a closed, neutral mouth with relaxed lips. He is dressed in a sophisticated layered winter ensemble consisting of a jet-black turtleneck underneath a dark espresso brown leather collared shirt, topped with a cropped brown suede bomber jacket and paired with wide-leg black trousers. Both of his hands are clad in cool slate-gray leather gloves and raised to chest level with natural, functional tension; his right hand wraps firmly around the middle of a black disposable coffee cup featuring a subtle, partial bold modern sans-serif white logo while his right arm pins a new, folded white newspaper displaying regular editorial serif black text and a small visible image tightly against his ribs, and his left hand hovers with fingers curled lightly near the coffee lid as if about to adjust or open it. He walks along an outdoor European city street in winter, stepping across a dark charcoal-gray stone sidewalk and asphalt street covered in irregular patches of melting white snow, slush, and tire and foot tracks. In the bottom left midground, the rear bumper of a used black sedan is partially visible, showing dark paint, a red taillight, and a partial white license plate ending in the numbers 88. Directly behind him, a clean, well-maintained classic European building facade balances the symmetric composition, featuring a matte, rough-grained off-white stucco plaster wall with cool gray undertones, uniform color variation, carved horizontal and arched faux stone block grooves, decorative keystones above the arches, and a small metal basement grate on the lower left. Within the facade, the center and left background showcase medium-sized arched stone window frames fitted with pulled-down light gray horizontal slatted metal roller shutters, while the right background is dominated by a well-maintained vintage arched double entrance door crafted from warm medium-brown stained wood with four vertical rectangular glass panels in the upper section and an arched transom window above. The chilly, curated urban morning atmosphere is illuminated by moderate, soft, diffused natural overcast daylight from a single overhead sky source, supplemented by natural ambient bounce fill reflecting off the white building and snow. This cool-toned lighting creates a flat, low-contrast ratio with short, soft-edged gray shadows tucked under his chin, beneath the jacket folds, and slightly under the architectural ledges, alongside subtle highlights catching on his cheekbones, nose bridge, leather gloves, and snow patches. The color profile relies on a desaturated, medium-contrast palette of neutral earth tones and monochromatic darks, blending the off-white stucco, jet black, dark espresso brown, warm wood brown, and cool slate gray. Captured as tack-sharp digital photography using a 35mm or 50mm lens at f/4.0, 1/250s, and ISO 200 with a natural overcast white balance and deep depth of field that keeps both the subject and the architectural background in clear focus without any grain, the clean visual style channel influences of European menswear street style, old money aesthetics, and contemporary social media fashion, finished with post-processing that applies slight background desaturation, rich contrast in the blacks and browns, and a cool winter tone curve, all framed in a 2:3 aspect ratio.
```

<a id="image-editing"></a>
## ✏️ 写真編集

> アップロードした写真から作るレタッチ、修復、スタイル変換、壁紙。 · 24 件

<a id="image-editing-01"></a>
### 36. 写真がインクスケッチの画集ページに溶けていく

作成者 [@Just_sharon7](https://x.com/Just_sharon7) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-01#image-editing-01)** · [元の投稿](https://x.com/Just_sharon7/status/2107574724041769179)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-01#image-editing-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-01.webp" width="260" alt="写真がインクスケッチの画集ページに溶けていく – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-01#image-editing-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-01-2.webp" width="260" alt="写真がインクスケッチの画集ページに溶けていく – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Create a nostalgic, magazine-inspired photo-and-illustration artbook spread using the reference image as the visual foundation. Maintain the original subjects, identities, poses, expressions, wardrobe, framing, and emotional tone without altering their recognizable appearance.

Design the composition as two vertically flowing interpretations of the same moment.

In the upper portion, recreate the reference as an intimate cinematic photograph. Use gentle natural light, realistic skin and fabric textures, muted authentic colors, delicate analog film grain, soft background separation, and shallow depth of field. The image should feel spontaneous and personal, like a quiet memory captured on film rather than a staged portrait.

In the lower portion, reinterpret that identical moment as a raw black-and-white ink drawing printed on warm ivory sketchbook paper. Preserve the characters, pose, proportions, and composition while replacing photographic detail with expressive hand-drawn linework, irregular pen strokes, loose cross-hatching, unfinished contours, and restrained shading. Allow small imperfections so the illustration feels genuinely handmade rather than digitally traced.

Blend both sections naturally so the photograph appears to dissolve into the drawing, creating the impression of a memory gradually becoming an illustration.

Surround the lower artwork with restrained editorial design elements: a small numbered chapter heading, a brief poetic handwritten annotation, tiny archival or documentary notes, and subtle typographic details. Keep all typography secondary to the imagery.

Use generous cream-toned negative space, tactile paper grain, faint printing imperfections, understated vintage publishing details, and an elegant minimalist layout inspired by contemporary photography journals and Japanese visual diaries.

Overall mood: nostalgic, intimate, poetic, cinematic, handcrafted, sophisticated, and emotionally warm.

Maintain realistic anatomy, natural body proportions, recognizable faces, believable hands, and consistent clothing throughout both versions. High-detail editorial finish, cohesive photo-to-sketch transition, no branding, no logos, and no watermark.
```

<a id="image-editing-02"></a>
### 37. 雨のバスの窓に浮かぶガラスの音楽プレーヤー

作成者 [@kaanakz](https://x.com/kaanakz) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-02#image-editing-02)** · [元の投稿](https://x.com/kaanakz/status/2107540710912033099)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-02#image-editing-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-02.webp" width="260" alt="雨のバスの窓に浮かぶガラスの音楽プレーヤー – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-02#image-editing-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-02-2.webp" width="260" alt="雨のバスの窓に浮かぶガラスの音楽プレーヤー – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
{
    "promptDetails": {
        "description": "A prompt to *create a new scene* by placing a subject (based on a reference photo) into a new atmospheric background, then overlaying a music UI.",
        "styleTags": [
            "Aesthetic Edit",
            "Cinematic",
            "Scene Compositing",
            "Glassmorphism"
        ]
    },
    "subjectReference": {
        "source": "[UPLOADED IMAGE]",
        "description": "Use this image *only* as a reference for the subject's face, hair, and appearance. Do *not* use its original background."
    },
    "scene": {
        "background": {
            "setting": "the window on the bus is sad, troubled, sorrowful",
            "details": "This is the *new* environment the subject must be placed into, completely replacing the original background."
        },
        "subject": {
            "description": "The young man whose appearance is defined by the `[UPLOADED IMAGE]`.",
            "pose": "her head against the window on the bus",
            "focus": "Subject is in sharp focus, fully integrated into the new background."
        }
    },
    "overlayObject": {
        "type": "Floating Glassmorphism Music Player UI",
        "relationshipToEnvironment": "the UI is physically bonded to the same plane as the bus window glass, not screen-space overlay",
        "transform": "the UI matches the *exact same rotation and perspective* as the window glass surface. If the window is at a 45° angle, the UI also visually appears rotated 45° with light distortion consistent with that plane.",
        "surfaceInteraction": "slight reflection + subtle refraction through glass, extremely thin glassmorphism layer, physically plausible",
        "components": {
            "songTitle": "Bak",
            "artistName": "Pilli Bebek",
            "position": "mounted onto the window plane at the middle-left region of the frame; not floating in front"
        }
    },
    "technicalStyle": {
        "aspectRatio": "1:1",
        "photographyStyle": "Cinematic Portrait, Realistic Compositing",
        "camera": {
            "shotType": "Medium Shot or Medium Close-Up",
            "angle": "Eye-level",
            "depthOfField": "Shallow, to blur the new background (bokeh)."
        },
        "lighting": {
            "type": "Soft, Ambient, Moody",
            "description": "Lighting on the subject *must match* the lighting of the new background setting (e.g., neon reflections, soft cafe light)."
        },
        "color": {
            "palette": "Muted, cinematic color grading."
        }
    },
    "audioDevice": {
        "type": "subtle in-ear wireless earbuds",
        "fit": "naturally seated in both ears with correct realistic skin contact",
        "color": "matte black or dark neutral tone",
        "consistencyNote": "no cable, no bulky gaming headset"
    },
    "moodReinforcement": "earbuds imply the sad music 'Bak - Pilli Bebek' is what the subject is listening to."
}
```

<a id="image-editing-03"></a>
### 38. メカを投げ飛ばすキャラクター、ダッチアングル

作成者 [@Nokosu_kansoku](https://x.com/Nokosu_kansoku) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-03#image-editing-03)** · [元の投稿](https://x.com/Nokosu_kansoku/status/2107668460012802467)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-03#image-editing-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-03.webp" width="480" alt="メカを投げ飛ばすキャラクター、ダッチアングル – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
image1がimage2を持ち上げてダイナミックにぶん投げている画像。構図はダッチアングル
```

<a id="image-editing-04"></a>
### 39. インスタント写真に写り込む秘密の影

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-04#image-editing-04)** · [元の投稿](https://x.com/AIWithRaza/status/2107548617687130522)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-04#image-editing-04"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-04.webp" width="480" alt="インスタント写真に写り込む秘密の影 – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Create one "Secret Shadow" image per upload. Never combine photos.

Format: Vertical 16:9, presented as a single instant-film photo with a slightly thicker ivory bottom border.

Photo: Keep the uploaded photo faithful. Preserve the subject, pose, faces, colors and setting. Do not redesign, restyle or replace anything. Only adjust light and shading as much as the shadow requires.

Light: Add one low, warm, late-afternoon light source from the side, consistent with the scene, so the main subject casts a long, crisp shadow across the nearest wall, floor or ground.

Shadow Logic: Ask what this subject secretly wishes it were doing right now, based on what the photo shows. The shadow does exactly that. For example, a person at a laptop might cast the shadow of someone asleep in a hammock, a dog waiting by the door might cast the shadow of a dog driving a car, and a coffee cup might cast the shadow of a smoking volcano. Choose one clear, specific, surprising wish for each upload. Never fall back on the same idea.

Shadow Rules: The shadow must begin exactly where the subject touches the surface and match its outline at the base, then transform as it stretches away. It must behave like a real shadow: dark, soft-edged, flat on the surface it falls on, bending over steps and corners, with no color or inner detail. Only the main subject gets a secret shadow; everything else casts normal shadows.

Caption: Handwrite one short, dry, witty English caption in black ink on the bottom border, based on the shadow's wish. Under six words, understated, never inspirational.

Style: Real photography, warm golden light, subtle film grain, quiet and cinematic. It should feel like the shadow was always there and nobody noticed.

Negative: No extra subjects or props, no colored or detailed shadows, no glow or magic effects, no change to faces or identity, no text except the caption, no watermark, no logo, no UI.
```

<a id="image-editing-05"></a>
### 40. 紙幣を編集：バナナの電話と新しい文言

作成者 [@ibexdream](https://x.com/ibexdream) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-05#image-editing-05)** · [元の投稿](https://x.com/ibexdream/status/2107520955153076621)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-05#image-editing-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-05.webp" width="320" alt="紙幣を編集：バナナの電話と新しい文言 – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Edit this image while preserving the antique engraved banknote style, the philosopher’s identity, and the overall composition. Change the philosopher so he is holding a banana to his ear as if he is speaking on a telephone. Replace the text "THE CURRENCY OF THOUGHT" with "THE CURRENCY OF NANOBANANA". Replace the text "THE LABYRINTH OF THOUGHT" with "THE LABYRINTH OF PROMPTS". Add the central motto "IN BANANA WE TRUST". Change the serial number to "NB-21098471". Redesign the corner symbols so they become banana-infinity icons. Keep the image elegant, surreal, intricate, and visually coherent, with all changes integrated naturally into the engraved banknote design.
```

<a id="image-editing-06"></a>
### 41. 彫刻風の紙幣を油彩画に描き直す

作成者 [@ibexdream](https://x.com/ibexdream) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-06#image-editing-06)** · [元の投稿](https://x.com/ibexdream/status/2107520960370790593)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-06#image-editing-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-06.webp" width="320" alt="彫刻風の紙幣を油彩画に描き直す – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Transform this image into an ultra-realistic oil painting while preserving the philosopher’s identity, the banana held to his ear like a telephone, the labyrinth concept, and the overall composition. Reinterpret the engraved banknote design as a richly painted fine-art scene with realistic skin, expressive brushwork, detailed robes, and a dramatic, museum-quality atmosphere. The labyrinth should become a painted architectural maze integrated into the composition. Preserve the text “THE CURRENCY OF NANOBANANA,” “THE LABYRINTH OF PROMPTS,” the motto “IN BANANA WE TRUST,” the serial number “NB-21098471,” and the banana-infinity corner icons, adapting them naturally into the painted design. The final result should feel grand, surreal, elegant, and visually impressive.
```

<a id="image-editing-07"></a>
### 42. どんな写真も新聞の切れ端で再構成

作成者 [@aimikoda](https://x.com/aimikoda) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-07#image-editing-07)** · [元の投稿](https://x.com/aimikoda/status/2108682052665290854)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-07#image-editing-07"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-07.webp" width="320" alt="どんな写真も新聞の切れ端で再構成 – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
recreate this image as a collage made from newspaper parts.
```

<a id="image-editing-08"></a>
### 43. 自然な肌レタッチ

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-08#image-editing-08)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#natural-skin-retouch)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-08#image-editing-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-08.webp" width="260" alt="自然な肌レタッチ – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-08#image-editing-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-08-2.webp" width="260" alt="自然な肌レタッチ – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Retouch the skin on the face: reduce temporary redness and small blemishes while keeping the real pore texture, freckles and natural skin tone variation. No plastic smoothing. Keep the face shape, features, expression and lighting exactly as they are.
```

<a id="image-editing-09"></a>
### 44. 普段の写真をビジネス用ヘッドショットに

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-09#image-editing-09)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#casual-photo-to-business-headshot)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-09#image-editing-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-09.webp" width="260" alt="普段の写真をビジネス用ヘッドショットに – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-09#image-editing-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-09-2.webp" width="260" alt="普段の写真をビジネス用ヘッドショットに – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this into a professional business headshot. Keep the person's face, features, hairstyle and expression exactly the same. Replace the background with a smooth mid-gray studio backdrop, dress the person in a navy blazer over a white shirt, and use soft key light from the front left. Sharp focus on the eyes.
```

<a id="image-editing-10"></a>
### 45. 白背景の証明写真

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-10#image-editing-10)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#id-photo-with-white-background)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-10#image-editing-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-10.webp" width="260" alt="白背景の証明写真 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-10#image-editing-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-10-2.webp" width="260" alt="白背景の証明写真 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this into a passport-style ID photo: a front-facing head-and-shoulders crop on a plain white background, with even lighting and no shadows on the face or background. Keep the person's face, features, hairstyle and skin tone exactly the same.
```

<a id="image-editing-11"></a>
### 46. 色あせた古い写真を修復

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-11#image-editing-11)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#restore-a-faded-old-photo)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-11#image-editing-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-11.webp" width="260" alt="色あせた古い写真を修復 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-11#image-editing-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-11-2.webp" width="260" alt="色あせた古い写真を修復 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Restore this old photograph: remove the yellow age cast, dust spots, scratches and fold creases, and bring back clear, natural detail in the faces and eyes. Keep the people's features, expressions, clothing and the original composition unchanged. Clean archival quality with natural contrast.
```

<a id="image-editing-12"></a>
### 47. モノクロ写真をカラー化

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-12#image-editing-12)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#colorize-a-black-and-white-photo)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-12#image-editing-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-12.webp" width="260" alt="モノクロ写真をカラー化 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-12#image-editing-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-12-2.webp" width="260" alt="モノクロ写真をカラー化 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Colorize this black-and-white photo with natural, period-accurate colors: realistic skin tones, clothing and surroundings. Keep every detail, the grain structure and the composition exactly as they are; only add color. Avoid oversaturated or uniform tints.
```

<a id="image-editing-13"></a>
### 48. ブレとノイズを補正

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-13#image-editing-13)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#fix-blur-and-noise)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-13#image-editing-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-13.webp" width="260" alt="ブレとノイズを補正 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-13#image-editing-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-13-2.webp" width="260" alt="ブレとノイズを補正 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Sharpen this blurry, noisy photo: remove motion blur and grain, and recover crisp edges and fine texture. Keep the subject, colors, lighting and composition exactly the same. Do not add new details or change any shapes.
```

<a id="image-editing-14"></a>
### 49. 露出不足の写真を明るくする

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-14#image-editing-14)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#brighten-an-underexposed-photo)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-14#image-editing-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-14.webp" width="260" alt="露出不足の写真を明るくする – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-14#image-editing-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-14-2.webp" width="260" alt="露出不足の写真を明るくする – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Fix this underexposed photo: raise the exposure so the faces and the table are clearly visible, recover detail in the shadows, neutralize the color cast and reduce noise. Keep the scene, people and composition exactly the same, and keep the light looking natural.
```

<a id="image-editing-15"></a>
### 50. ペットをコレクションフィギュアに

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-15#image-editing-15)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#turn-your-pet-into-a-collectible-figure)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-15#image-editing-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-15.webp" width="260" alt="ペットをコレクションフィギュアに – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-15#image-editing-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-15-2.webp" width="260" alt="ペットをコレクションフィギュアに – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn the animal in this photo into a 1/7 scale collectible figure standing on a round clear acrylic base on a computer desk. Behind it, place a toy packaging box printed with the same character. Keep the animal's markings, colors and pose. Realistic studio product photo with soft light.
```

<a id="image-editing-16"></a>
### 51. 写真を水彩イラストに

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-16#image-editing-16)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#photo-to-watercolor-illustration)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-16#image-editing-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-16.webp" width="260" alt="写真を水彩イラストに – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-16#image-editing-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-16-2.webp" width="260" alt="写真を水彩イラストに – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Redraw this photo as a loose watercolor illustration on textured paper, with soft color washes, visible brush strokes and fine ink outlines. Keep the composition, buildings and main shapes recognizable. Light, airy palette with white paper showing through.
```

<a id="image-editing-17"></a>
### 52. 写真を 3D クレイキャラクターに

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-17#image-editing-17)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#photo-to-3d-clay-character)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-17#image-editing-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-17.webp" width="260" alt="写真を 3D クレイキャラクターに – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-17#image-editing-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-17-2.webp" width="260" alt="写真を 3D クレイキャラクターに – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Transform this photo into a handmade 3D clay animation style, with soft rounded shapes, visible fingerprint texture in the clay and a miniature set. Keep the subject's pose, colors and key features recognizable. Warm soft lighting, playful stop-motion look.
```

<a id="image-editing-18"></a>
### 53. 鉛筆スケッチを製品レンダーに

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-18#image-editing-18)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#sketch-to-product-render)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-18#image-editing-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-18.webp" width="260" alt="鉛筆スケッチを製品レンダーに – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-18#image-editing-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-18-2.webp" width="260" alt="鉛筆スケッチを製品レンダーに – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this pencil sketch into a photorealistic product render. Follow the sketch's shape, proportions and details exactly. Use realistic materials: white leather upper, gray suede panels and a rubber sole, on a light gray studio background with soft shadows.
```

<a id="image-editing-19"></a>
### 54. 参照画像のスタイルを借りる

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-19#image-editing-19)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#borrow-the-style-of-a-reference-image)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-19#image-editing-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-19.webp" width="190" alt="参照画像のスタイルを借りる – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-19#image-editing-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-19-2.webp" width="190" alt="参照画像のスタイルを借りる – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-19#image-editing-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-19-3.webp" width="190" alt="参照画像のスタイルを借りる – Nano Banana 2.1 3"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Redraw IMG_1 in the visual style of IMG_2: use its color palette, texture and brushwork. Keep IMG_1's composition, subject and proportions intact. Do not copy any objects from IMG_2.
```

<a id="image-editing-20"></a>
### 55. 写真を3:2の壁紙に拡張

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-20#image-editing-20)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#widen-a-photo-into-a-phone-wallpaper)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-20#image-editing-20"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-20.webp" width="260" alt="写真を3:2の壁紙に拡張 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-20#image-editing-20"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-20-2.webp" width="260" alt="写真を3:2の壁紙に拡張 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this photo into a wide 3:2 landscape. Keep the main subject exactly as it is: same shape, colors, face and details. Widen the view as if shot with a wider lens from the same spot: one continuous scene, no seams or panels. Keep it photographic. Add no people, hands, text, logos, borders or phone frames.
```

<a id="image-editing-21"></a>
### 56. 映画のスチル風壁紙

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-21#image-editing-21)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#cinematic-film-still-wallpaper)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-21#image-editing-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-21.webp" width="260" alt="映画のスチル風壁紙 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-21#image-editing-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-21-2.webp" width="260" alt="映画のスチル風壁紙 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this photo into a wide 3:2 film still: soft directional light, light haze, rich natural colors, shallow depth of field. Keep the main subject exactly as it is: same shape, face and details. Widen the view as if shot with a wider lens from the same spot: one continuous scene, no seams or panels. Add no people, hands, text, logos, borders or phone frames.
```

<a id="image-editing-22"></a>
### 57. ガッシュイラストの壁紙

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-22#image-editing-22)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#gouache-illustration-wallpaper)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-22#image-editing-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-22.webp" width="260" alt="ガッシュイラストの壁紙 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-22#image-editing-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-22-2.webp" width="260" alt="ガッシュイラストの壁紙 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Repaint this photo as a wide 3:2 gouache illustration with visible brush strokes and simplified shapes; it must clearly look painted. Keep the main subject recognizable: same pose and key details. Widen the view as if shot with a wider lens from the same spot: one continuous scene, no seams or panels. Add no people, hands, text, logos, borders or phone frames.
```

<a id="image-editing-23"></a>
### 58. ミニマルなグラデーション壁紙

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-23#image-editing-23)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#minimal-gradient-wallpaper)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-23#image-editing-23"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-23.webp" width="260" alt="ミニマルなグラデーション壁紙 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-23#image-editing-23"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-23-2.webp" width="260" alt="ミニマルなグラデーション壁紙 – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this photo into a calm, minimal wide 3:2 image. Keep the main subject exactly as it is; for a scene, keep only its most striking element. Put it on a soft gradient in colors from the photo with lots of empty space, never as a card or framed photo. Add no people, hands, text, logos, borders or phone frames.
```

<a id="image-editing-24"></a>
### 59. ポーズと衣装・背景を保ったまま逆アングルに切り替える

作成者 [@ai_artworkgen](https://x.com/ai_artworkgen) · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-24#image-editing-24)** · [元の投稿](https://x.com/ai_artworkgen/status/2116217421077848340)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=image-editing-24#image-editing-24"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/image-editing-24.webp" width="320" alt="ポーズと衣装・背景を保ったまま逆アングルに切り替える – Nano Banana 2.1"></a>

**プロンプト:**

```text
show me the reverse angle shot of this exact scene. keep the subject's position and pose identical. maintain subject, outfit, and environment consistency.
```

<a id="posters-typography"></a>
## 🔤 文字・メニュー・ポスター

> 黒板メニュー、新聞、看板、ポスターなど、文言や価格を正確に出す必要がある画像。 · 20 件

<a id="posters-typography-01"></a>
### 60. ウィーンのカフェ前に置かれた黒板メニュー

作成者 [@EmilioSchwaiger](https://x.com/EmilioSchwaiger) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-01#posters-typography-01)** · [元の投稿](https://x.com/EmilioSchwaiger/status/2107639572918124553)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-01#posters-typography-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-01.webp" width="480" alt="ウィーンのカフェ前に置かれた黒板メニュー – Nano Banana 2.1"></a>

**プロンプト:**

```text
A chalkboard menu outside a tiny Viennese café, handwritten in chalk: "Melange 3.80", "Apfelstrudel 4.50", "Sachertorte 5.20", with a little doodled coffee cup, morning light
```

<a id="posters-typography-02"></a>
### 61. メープルシロップで SUNDAY の文字

作成者 [@EmilioSchwaiger](https://x.com/EmilioSchwaiger) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-02#posters-typography-02)** · [元の投稿](https://x.com/EmilioSchwaiger/status/2107579187888287942)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-02#posters-typography-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-02.webp" width="480" alt="メープルシロップで SUNDAY の文字 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A photo of a tall stack of fluffy pancakes on a diner plate, the maple syrup dripping down the side naturally spells the word SUNDAY
```

<a id="posters-typography-03"></a>
### 62. 4種類の文字で書いた黒板メニュー

作成者 [@Dheepanratnam](https://x.com/Dheepanratnam) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03)** · [元の投稿](https://x.com/Dheepanratnam/status/2107534300044316830)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03.webp" width="190" alt="4種類の文字で書いた黒板メニュー – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-2.webp" width="190" alt="4種類の文字で書いた黒板メニュー – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-3.webp" width="190" alt="4種類の文字で書いた黒板メニュー – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-03#posters-typography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-03-4.webp" width="190" alt="4種類の文字で書いた黒板メニュー – Nano Banana 2.1 4"></a></td></tr>
</table>

**プロンプト:**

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

<a id="posters-typography-04"></a>
### 63. 読める新聞の一面

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-04#posters-typography-04)** · [元の投稿](https://x.com/AIWithRaza/status/2107533856601751752)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-04#posters-typography-04"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-04.webp" width="480" alt="読める新聞の一面 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A photorealistic close-up of a printed newspaper front page lying on a wooden desk in morning light. Masthead: "THE DAILY PROMPT". Date: "TUESDAY, OCTOBER 6, 2026". Main headline: "GOOGLE RELEASES NANO BANANA 2.1". Subheadline: "Can it finally render text without mistakes?" Three columns of readable body text, a photo of a banana captioned "Fig. 1: The banana in question", a weather box reading "Lahore 31°C Sunny", and the page number "A1". Every word sharp and correctly spelled. Aspect ratio 3:4, 4K.
```

<a id="posters-typography-05"></a>
### 64. タイトルロゴ入り魔法少女アニメのキービジュアル

作成者 [@SSSS_CRYPTOMAN](https://x.com/SSSS_CRYPTOMAN) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-05#posters-typography-05)** · [元の投稿](https://x.com/SSSS_CRYPTOMAN/status/2107617855906975865)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-05#posters-typography-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-05.webp" width="320" alt="タイトルロゴ入り魔法少女アニメのキービジュアル – Nano Banana 2.1"></a>

**プロンプト:**

```text
魔法少女アニメのキービジュアルを作成。タイトルロゴまで含めた魅力的なポスターデザインとして仕上げる。
```

<a id="posters-typography-06"></a>
### 65. Web 検索をもとに作るローンチポスター

作成者 [@nicekate8888](https://x.com/nicekate8888) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-06#posters-typography-06)** · [元の投稿](https://x.com/nicekate8888/status/2107507607183478923)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-06#posters-typography-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-06.webp" width="320" alt="Web 検索をもとに作るローンチポスター – Nano Banana 2.1"></a>

**プロンプト:**

```text
Nano Banana 2.1 已推出，请搜索信息，并生成适合小红书的海报，3:4
```

<a id="posters-typography-07"></a>
### 66. 6種類の文字の看板が並ぶ雨の夜市

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-07#posters-typography-07)** · [元の投稿](https://x.com/AIWithRaza/status/2107532529070985393)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-07#posters-typography-07"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-07.webp" width="480" alt="6種類の文字の看板が並ぶ雨の夜市 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A photorealistic night photo of a crowded street market in the rain, neon and lantern light reflecting on wet pavement, shot on a 35mm lens. Six shop signs are clearly visible, each with sharp, correctly spelled text: an Urdu sign in Nastaliq script reading "چائے خانہ", an Arabic sign reading "مخبز", a Hindi sign reading "मिठाई की दुकान", a Japanese sign reading "ラーメン", a Korean sign reading "카페", and an English sign reading "OPEN ALL NIGHT". Shoppers with umbrellas, steam rising from food stalls, realistic faces and hands. Aspect ratio 4:5, 4K.
```

<a id="posters-typography-08"></a>
### 67. 雑誌見開き：パリのランウェイに盆栽クチュール

作成者 [@PElfines71321](https://x.com/PElfines71321) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-08#posters-typography-08)** · [元の投稿](https://x.com/PElfines71321/status/2107531113384345668)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-08#posters-typography-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-08.webp" width="480" alt="雑誌見開き：パリのランウェイに盆栽クチュール – Nano Banana 2.1"></a>

**プロンプト:**

```text
盆栽をテーマにしたアヴァンギャルド衣装をメイク込みで着たモデルがパリコレのランウェイ路歩いている写真を乗せた雑誌の見開きを写真に映して。文字はフランス語で
```

<a id="posters-typography-09"></a>
### 68. 余白を大きく取ったスイスグリッドのギャラリーポスター

作成者 [@ProofOfVibe_HQ](https://x.com/ProofOfVibe_HQ) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-09#posters-typography-09)** · [元の投稿](https://x.com/ProofOfVibe_HQ/status/2107808924871389588)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-09#posters-typography-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-09.webp" width="260" alt="余白を大きく取ったスイスグリッドのギャラリーポスター – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-09#posters-typography-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-09-2.webp" width="260" alt="余白を大きく取ったスイスグリッドのギャラリーポスター – Nano Banana 2.1 2"></a></td></tr>
</table>

**プロンプト:**

```text
【极简·瑞士画廊排版】
Avant-garde editorial exhibition poster, 9:16 vertical. Swiss Modernism layout. 60% vast warm alabaster negative space with strict grid. A single hyper-tactile plaster sculpture fragment floating off-center with subtle drop shadow. Ultra-thin brutalist serif headers, micro-typography index codes, registration crosshairs. No plastic, no neon.
```

<a id="posters-typography-10"></a>
### 69. 顔のパーツで名前を綴る半顔ポスター

作成者 [@Emmma___0](https://x.com/Emmma___0) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-10#posters-typography-10)** · [元の投稿](https://x.com/Emmma___0/status/2108777847800426542)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-10#posters-typography-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-10.webp" width="260" alt="顔のパーツで名前を綴る半顔ポスター – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-10#posters-typography-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-10-2.webp" width="260" alt="顔のパーツで名前を綴る半顔ポスター – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Transform the uploaded image into a modern studio portrait. Preserve the subject’s identity and features. Show half the face on the left; stack [NAME] vertically on the right, with each letter filled by matching details from the hidden half. Seamless alignment, [BACKGROUND] backdrop, [LIGHTING], modern typography.
```

<a id="posters-typography-11"></a>
### 70. 商品写真をセールポスターに

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-11#posters-typography-11)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#turn-a-product-photo-into-a-sale-poster)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-11#posters-typography-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-11.webp" width="260" alt="商品写真をセールポスターに – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-11#posters-typography-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-11-2.webp" width="260" alt="商品写真をセールポスターに – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Turn this product photo into a sale poster. Keep the product unchanged and centered. Add the headline "SUMMER SALE" at the top and "50% OFF" below the product in a bold, clean sans-serif, on a bright coral background with simple geometric shapes. Spell the text exactly as given.
```

<a id="posters-typography-12"></a>
### 71. 販促画像の割引率を差し替え

作成者 [@lygerone](https://github.com/lygerone/awesome-nano-banana-prompts) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-12#posters-typography-12)** · [元の投稿](https://github.com/lygerone/awesome-nano-banana-prompts#update-the-discount-on-a-promo-graphic)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-12#posters-typography-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-12.webp" width="260" alt="販促画像の割引率を差し替え – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-12#posters-typography-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-12-2.webp" width="260" alt="販促画像の割引率を差し替え – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Change the discount to "35% OFF" wherever it appears. Keep the typeface, colors, layout, product photo and every other word exactly as they are.
```

<a id="posters-typography-13"></a>
### 72. 漫画インフォグラフィックと3D比喩を組み合わせた2×2解説ポスター

作成者 [@Gdgtify](https://x.com/Gdgtify) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-13#posters-typography-13)** · [元の投稿](https://x.com/Gdgtify/status/2112129130799968578)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-13#posters-typography-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-13.webp" width="480" alt="漫画インフォグラフィックと3D比喩を組み合わせた2×2解説ポスター – Nano Banana 2.1"></a>

**プロンプト:**

```text
2x2 grid, 16:9, do this for physics: INPUT: $ SUBJECT

A = {
  bold educational infographic,
  segmented comic layout,
  hand-lettered headers,
  bright color zones,
  doodles, arrows, icons,
  speech bubbles,
  explainer-chart readability
}

B = {
  minimalist editorial cartoon,
  simple black-and-white line art,
  symbolic characters and objects,
  deadpan humor,
  clean visual jokes,
  strong readability,
  newspaper-strip clarity
}

C = {
  cinematic 3D concept illustration,
  cute stylized figures,
  glossy rounded props,
  emotional facial expressions,
  staged metaphor scenes,
  high-contrast lighting,
  bold signage and slogan blocks
}

SUBJECT_CORE = stylize($ SUBJECT)
where:
- preserve the core meaning and symbolic identity of $ SUBJECT
- reduce it into immediately readable characters, props, metaphors, or systems
- make the concept understandable at a glance
- allow the scene to feel both informative and satirical

INFO_STRUCTURE = infer_explainer_system($ SUBJECT)
where:
- create one main headline idea
- surround it with labeled subpoints, warning signs, benefits, trade-offs, or commentary
- use boxes, banners, lists, arrows, side notes, and small callouts
- include readable symbolic interactions between figures, objects, and ideas

VISUAL_FUSION:
- core figures rendered in cartoon language with thick outlines
- some props or focal characters rendered as soft 3D toy-like objects
- informational framework rendered like a comic infographic
- humor rendered through ironic labels, visual metaphors, and contrast between cute form and serious meaning

COLOR_RULES:
- strong poster palette
- bright yellow, red, cyan, blue, green, white, and black
- optional grayscale area for comic-strip contrast
- avoid muddy realism or muted corporate palettes

OUTPUT:
A hybrid concept-poster for $ SUBJECT that combines infographic clarity, editorial satire, comic-strip readability, and toy-like 3D metaphor staging.
```

<a id="posters-typography-14"></a>
### 73. 太字の日本語見出しとアニメ美少女のYouTubeサムネイル

作成者 [@komaki_s60](https://x.com/komaki_s60) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-14#posters-typography-14)** · [元の投稿](https://x.com/komaki_s60/status/2112453261861191791)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-14#posters-typography-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-14.webp" width="480" alt="太字の日本語見出しとアニメ美少女のYouTubeサムネイル – Nano Banana 2.1"></a>

**プロンプト:**

```text
【パラメータ】 参照画像：{参照画像} 上の見出し：{秋にピッタリなお店発見！} 下段見出し説明：{行列のできるトンカツ屋} 下段見出し：{和田福} 主題色：{赤} 感情：{驚き} 【画像】 出力画像の中でアスペクト比は16:9を維持し不要な部分はグレーで埋める。 【目的】 参照画像を題材・情報の参考として、人気AI解説系YouTubeチャンネルの高品質なサムネイルを生成する。日本語の可読性、鮮烈な色彩、アニメ美少女の魅力、緻密な描写を高水準で両立させる。 【構図・レイアウト】 画面左側約55%を文字領域、右側約45%を少女のイラスト領域とする。左側には上下2段の見出しを大胆に配置し、右側には少女の顔を大きく、胸元までを目安に描く。文字と少女の境界は適度に重ね、奥行きを作る。少女が文字の背景側に回るように配置。要素の優先順位を明確にする。左側の文字領域の上下中央に{参照画像}のオブジェクトを拡大して背景に配置する。 参照画像のコントラスト、サイズ、切り抜きはして良いが参照画像の差し替えはしない。 【文字デザイン】 上段に「{上の見出し}」を極太の日本語ゴシック体で配置する。文字色は黄色を基本とし、太い黒フチ、明るい外縁、立体的な影を重ねる。下段には「{下段見出し}」を大きく配置し、最重要語を視覚的に強調する。文字は画面幅を大胆に使う。続けて「{下段見出し説明}」を補足テキストとして配置し、見出しとのサイズ差を明確にし{下段見出し}の上に配置する。複数行に整理して密度と可読性を両立する。日本語を正確に描画し、誤字、欠字、文字化け、不自然な字形を避ける。文字の背後には十分なコントラストを確保する。 【少女のイラスト：画風のみ固定】 右側に、緻密で高品質な日本の商業アニメ調美少女を描く。固定するのは画風と描画品質のみとし、キャラクターのデザインは毎回自由に創作する。大きく透明感のある瞳、繊細なまつ毛、丁寧な線画、滑らかなグラデーション塗り、精密な髪の束、光沢のある髪、柔らかな肌の陰影、自然な頬の赤み、鮮やかなハイライトを特徴とする。髪型、髪色、瞳の色、顔立ちの個性、帽子、服装、アクセサリー、持ち物、ポーズはテーマに応じて毎回変える。帽子を使う場合は、動物モチーフや小さな装飾などを緻密に描き込む。衣服は襟、リボン、縫製、素材、重なりまで丁寧に表現する。テーマに合った独創的なシルエットと身振りを設計し、既存のキャラクターを模倣しない。表情・眉・目線・口元・ポーズには「{感情}」を一貫して反映する。少女の画風は常に統一しつつ、外見や衣装を固定化しない。 【色彩・背景】 「{主題色}」を画面全体の基調色にする。主題色を中心に、強い補色や高コントラストのアクセントを組み合わせる。背景には放射状グラデーション、光条、発光粒子、斜線、ハーフトーン、幾何学模様などを用いて、情報量の多い華やかな画面を構成する。背景は見出しの可読性を妨げないよう文字周辺を整理し、少女の周辺には緻密な装飾を加える。少女の輪郭にはリムライトを施し、背景から明瞭に分離する。 【最終品質】 高彩度、高コントラスト、精密な線画、豊かな陰影、シャープな輪郭、緻密な装飾。視線を「上段見出し→少女の顔→下段見出し」へ誘導する。参照画像は題材や必要な情報を把握するために利用し、その人物デザインや構図を無条件に複製しない。文字・少女・背景を一体化した、プロフェッショナルなYouTubeサムネイルに仕上げる。
```

<a id="posters-typography-15"></a>
### 74. 上段の写真が下段でイラストに変わる雑誌風ポスター

作成者 [@ChillaiKalan__](https://x.com/ChillaiKalan__) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-15#posters-typography-15)** · [元の投稿](https://x.com/ChillaiKalan__/status/2111332272670417236)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-15#posters-typography-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-15.webp" width="320" alt="上段の写真が下段でイラストに変わる雑誌風ポスター – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create a premium editorial poster featuring a two-part visual composition. The upper half shows a photorealistic photograph of [SUBJECT] in [SETTING], captured in warm natural sunlight with realistic skin texture, authentic expressions, soft highlights, and cinematic depth of field. The lower half transforms the exact same scene into a beautiful hand-painted digital illustration, preserving the subject’s pose, hairstyle, clothing, colors, and key visual details.

Place the illustrated scene inside a clean rectangular frame on a warm ivory, subtly textured paper background. Use a charming contemporary illustration style with delicate brush textures, simplified organic shapes, pastel colors, soft outlines, and a nostalgic summer-magazine aesthetic. Add tasteful decorative elements that complement the scene.

Below the illustration, include a centered minimalist editorial title reading “[MAIN TITLE]” in thin, widely spaced uppercase typography, followed by a smaller subtitle reading “[TAGLINE]” in elegant letter-spaced text. Add a short, thin pastel-colored line underneath.

Maintain balanced spacing, refined art direction, a cohesive color palette, and a sophisticated print-design finish. Vertical 3:4 composition, high resolution, natural lighting, polished editorial layout, aesthetically pleasing, realistic-to-illustration transformation.

Avoid clutter, excessive text, distorted anatomy, inconsistent facial features, harsh colors, heavy borders, and unnecessary graphic elements.
```

<a id="posters-typography-16"></a>
### 75. セピア色のコラージュと差し色でまとめるレトロ旅行ポスター

作成者 [@iamrealsnow](https://x.com/iamrealsnow) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-16#posters-typography-16)** · [元の投稿](https://x.com/iamrealsnow/status/2109137161828401408)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-16#posters-typography-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-16.webp" width="480" alt="セピア色のコラージュと差し色でまとめるレトロ旅行ポスター – Nano Banana 2.1"></a>

**プロンプト:**

```text
s:
1. Japan (deep indigo/red accent)
Vintage travel poster, tall portrait 4:5. Aged cream paper texture with grain and torn edges. Top: small spaced text "WELCOME TO", then huge distressed condensed sans-serif title "JAPAN" in deep red, with the tagline "LAND OF TRADITION, HARMONY & INNOVATION" below. Center: a sepia black-and-white halftone photo collage of Mount Fuji with a pagoda in front, a torii gate, a bullet train, and cherry blossom branches, with only the torii gate and train in red. Left side: a vertical Japanese title "日本" in brush-style type, a small Japanese flag, a red camellia illustration, and a small samurai-armor drawing. Right side: a vertical line of Japanese text, a small map outline of Japan, and a stamp badge reading "EST. 660 BC". Circular postmark stamp "TOKYO, JAPAN" with wavy cancellation lines. Footer: "LIVE THE PAST • ENJOY THE PRESENT • INSPIRE THE FUTURE" with small crown-style ornaments. Palette: cream, black, sepia, one red accent. Print-ready, crisp typography, no extra text.
2. France (navy blue accent)
Vintage travel poster, tall portrait 4:5. Warm ivory paper with creases and ink wear. Top: "BIENVENUE EN" in small spaced letters, then giant distressed condensed title "FRANCE" in navy blue, with the tagline "LAND OF ART, ELEGANCE & CULTURE". Center: a monochrome sepia collage featuring the Eiffel Tower rising through clouds, a Parisian café with bistro chairs, a Haussmann-style street, and the Arc de Triomphe, with a navy-blue vintage Citroën 2CV in the foreground as the only color element. Left side: vertical text "フランス", a small tricolor flag, a fleur-de-lis illustration, and a baguette-and-wine sketch. Right side: vertical French text, a small map outline of France, and a boxed badge "SINCE 1889 • PARIS". Round postmark "PARIS, FRANCE" with wavy lines. A cursive caption reads "Liberté, Égalité, Fraternité". Footer: "LIVE THE PAST • ENJOY THE PRESENT • INSPIRE THE FUTURE". Palette: ivory, black, sepia, navy accent. Retro print texture, sharp typography.
3. Egypt (terracotta/gold accent)
Vintage travel poster, tall portrait 4:5. Sand-colored aged paper with grain and stains. Top: "WELCOME TO", then huge weathered condensed title "EGYPT" in terracotta red, with the tagline "LAND OF PHARAOHS, MYSTERY & ETERNITY". Center: a sepia halftone collage of the Great Pyramids at sunset, a Sphinx, a felucca sailing on the Nile, and a camel caravan, with a golden pharaoh mask as the only accent color. Left side: vertical Arabic title "مصر", a small flag, a lotus flower illustration, and a small hieroglyph cartouche. Right side: vertical Arabic text, a small map outline of Egypt, and a stamp badge reading "CAIRO • CIVILIZATION SINCE 3100 BC". Circular postmark "CAIRO, EGYPT" with wavy cancellation lines. Footer: "LIVE THE PAST • ENJOY THE PRESENT • INSPIRE THE FUTURE". Palette: sand, black, sepia, terracotta, touches of gold. Crisp typography, vintage print finish.
```

<a id="posters-typography-17"></a>
### 76. ライフスタイル写真からパステル画へ移ろう縦型ポスター

作成者 [@saniaspeaks_](https://x.com/saniaspeaks_) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-17#posters-typography-17)** · [元の投稿](https://x.com/saniaspeaks_/status/2113118463824671218)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-17#posters-typography-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-17.webp" width="320" alt="ライフスタイル写真からパステル画へ移ろう縦型ポスター – Nano Banana 2.1"></a>

**プロンプト:**

```text
Design a sophisticated vertical magazine-style poster built around a seamless transition from reality to illustration. At the top, present the subject as a highly realistic lifestyle photograph, naturally placed within the original environment. Use soft golden sunlight, lifelike skin and hair details, subtle facial expression, natural shadows, and a shallow cinematic focus for an authentic photographic feel.

Directly beneath it, reinterpret the very same moment as a refined hand-painted artwork. Keep the character instantly recognizable by matching the original composition, body position, hairstyle, outfit, smartphone, lighting direction, and surrounding environment. Give the artwork a gentle painterly finish with visible brushwork, soft edges, organic forms, muted pastel tones, and a nostalgic illustrated-magazine atmosphere.

Arrange both scenes within a carefully designed editorial layout surrounded by warm cream-colored paper with subtle grain and tactile print texture. Add a few delicate botanical or seasonal accents around the artwork without overwhelming the composition.

Under the illustrated panel, create a clean typography section with a centered uppercase headline: “[MAIN TITLE]”. Use elegant, widely tracked lettering with a refined fashion-editorial feel. Beneath it, place “[TAGLINE]” in a smaller, understated typeface with generous spacing. Finish the typography area with one short horizontal pastel accent rule.

Keep the entire composition calm, premium, and visually cohesive. The photographic and illustrated versions should feel like two interpretations of the exact same moment rather than separate scenes.

Use a vertical 3:4 poster format, high-resolution output, balanced negative space, soft natural color grading, polished print aesthetics, and contemporary editorial art direction.

Do not introduce unnecessary text, dramatic borders, oversaturated colors, visual clutter, unrealistic anatomy, mismatched facial features, or changes to the subject’s identity and clothing.
```

<a id="posters-typography-18"></a>
### 77. 写真と手描き風アートを上下に並べたエディトリアルポスター雛形

作成者 [@Aqsahere_](https://x.com/Aqsahere_) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-18#posters-typography-18)** · [元の投稿](https://x.com/Aqsahere_/status/2113482539570716831)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-18#posters-typography-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-18.webp" width="320" alt="写真と手描き風アートを上下に並べたエディトリアルポスター雛形 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Design a sophisticated vertical editorial poster with a seamless two-section composition.

In the upper section, present a highly realistic photograph of [SUBJECT] in [SETTING]. Use warm, natural daylight, authentic facial expression, detailed skin texture, subtle highlights, realistic shadows, and cinematic depth of field for a polished photographic feel.

In the lower section, recreate the exact same moment as a refined hand-painted digital artwork. Keep the character instantly recognizable by matching the original pose, facial features, hairstyle, outfit, colors, lighting direction, and important background elements, while giving the scene a soft artistic interpretation.

Surround the illustrated section with a warm ivory paper layout featuring subtle paper grain and elegant editorial spacing. The artwork should have delicate painterly strokes, organic shapes, muted pastel tones, gentle contours, and a nostalgic contemporary magazine aesthetic. Add a few minimal decorative botanical or seasonal details that naturally enhance the composition.

Under the artwork, place a centered editorial heading: “[MAIN TITLE]” using thin, sophisticated uppercase lettering with generous spacing. Beneath it, add “[TAGLINE]” in a smaller elegant typeface with subtle letter spacing, followed by a short delicate pastel accent line.

Keep the entire design clean, balanced, refined, and visually cohesive. Use a vertical 3:4 format, high resolution, sophisticated print aesthetics, natural color grading, and a seamless transition from photography to illustration.

Avoid visual clutter, excessive typography, thick borders, harsh saturation, distorted anatomy, inconsistent facial details, awkward proportions, or unnecessary graphic decorations.
```

<a id="posters-typography-19"></a>
### 78. 2D漫画の紙面から立体クレイの風刺装置が飛び出すポスター

作成者 [@Gdgtify](https://x.com/Gdgtify) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-19#posters-typography-19)** · [元の投稿](https://x.com/Gdgtify/status/2109953794931134838)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-19#posters-typography-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-19.webp" width="480" alt="2D漫画の紙面から立体クレイの風刺装置が飛び出すポスター – Nano Banana 2.1"></a>

**プロンプト:**

```text
{
  domain:      editorial_satire × pop_up_engineering × hybrid_2D_3D_diorama
  intent:      critique + delight + literalize (making abstract hypocrisy physically tangible)
  audience:    editorial readers, political cartoon consumers, art-toy collectors
  platform:    4:5 vertical or 1:1 square, high-res digital spread, viral infographic
  complexity:  extreme (requires strict 2D/3D material separation, kinetic metaphor mechanics, 
                        dense typographic integration, and ironic contradiction logic)
}

CORE DESIGN LAWS (IMMUTABLE):
  ⚠ THE INK IS FLAT. THE CLAY IS ROUND. THE JOKE IS PHYSICAL.
  • Base: 2D B&W comic pages / printed guide (Matte, flat, hatched).
  • Pop-Up: 3D miniature metaphor machine rising from the pages (Glossy/Clay, dimensional).
  • Actors: Tiny 3D figures enacting the irony (Self-defeating, exaggerated).
  • Annotations: Labels, bubbles, and signs bridging the 2D/3D gap.
  • The Joke: The 3D action must physically contradict the 2D text.

SEMANTIC_VARIABLES (AI infers from {{SUBJECT}}):
  {{SUBJECT}}         → [e.g., Corporate Greenwashing, Social Media Outrage, Modern Dating]
  {{METAPHOR_MACHINE}}→ [e.g., A PR Factory, A Treadmill of Validation, A Slot Machine of Swipes]
  {{2D_BASE}}         → [e.g., An open corporate manifesto, a self-help comic guide]
  {{3D_MATERIAL}}     → [e.g., Polymer clay, painted resin, papercraft]
  {{CONTRADICTION}}   → The core hypocrisy (Stated Intent vs. Actual Output)
  {{ACTORS}}          → Tiny figures trapped in or operating the machine
  {{ANNOTATIONS}}
```

<a id="posters-typography-21"></a>
### 79. 影だけが秘かな願望を映し出す手書きキャプション付きチェキ写真

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-21#posters-typography-21)** · [元の投稿](https://x.com/AIWithRaza/status/2107548877629088059)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=posters-typography-21#posters-typography-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/posters-typography-21.webp" width="480" alt="影だけが秘かな願望を映し出す手書きキャプション付きチェキ写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create one "Secret Shadow" image per upload. Never combine photos.

Format: Vertical 16:9, presented as a single instant-film photo with a slightly thicker ivory bottom border.

Photo: Keep the uploaded photo faithful. Preserve the subject, pose, faces, colors and setting. Do not redesign, restyle or replace anything. Only adjust light and shading as much as the shadow requires.

Light: Add one low, warm, late-afternoon light source from the side, consistent with the scene, so the main subject casts a long, crisp shadow across the nearest wall, floor or ground.

Shadow Logic: Ask what this subject secretly wishes it were doing right now, based on what the photo shows. The shadow does exactly that. For example, a person at a laptop might cast the shadow of someone asleep in a hammock, a dog waiting by the door might cast the shadow of a dog driving a car, and a coffee cup might cast the shadow of a smoking volcano. Choose one clear, specific, surprising wish for each upload. Never fall back on the same idea.

Shadow Rules: The shadow must begin exactly where the subject touches the surface and match its outline at the base, then transform as it stretches away. It must behave like a real shadow: dark, soft-edged, flat on the surface it falls on, bending over steps and corners, with no color or inner detail. Only the main subject gets a secret shadow; everything else casts normal shadows.

Caption: Handwrite one short, dry, witty English caption in black ink on the bottom border, based on the shadow's wish. Under six words, understated, never inspirational.

Style: Real photography, warm golden light, subtle film grain, quiet and cinematic. It should feel like the shadow was always there and nobody noticed.

Negative: No extra subjects or props, no colored or detailed shadows, no glow or magic effects, no change to faces or identity, no text except the caption, no watermark, no logo, no UI.
```

<a id="portrait-photography"></a>
## 📷 人物・写真

> スマホスナップ、エディトリアル、フィルム調の人物写真。一部は参照写真の顔を固定します。 · 37 件

<a id="portrait-photography-01"></a>
### 80. Jess、無加工の UGC クリエイターのポートレート

作成者 [@jackson99ai](https://x.com/jackson99ai) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-01#portrait-photography-01)** · [元の投稿](https://x.com/jackson99ai/status/2107636549927985231)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-01#portrait-photography-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-01.webp" width="480" alt="Jess、無加工の UGC クリエイターのポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
Character: Jess, 26, UGC content creator, authentic smartphone-camera realism, no retouching, natural skin texture, blonde balayage hair in a claw clip, beige ribbed lounge set, white socks, small gold hoop earrings. Candid, slightly imperfect lighting as if shot on an iPhone front camera.
```

<a id="portrait-photography-02"></a>
### 81. Ana、ドラマ仕立て CM の母親

作成者 [@jackson99ai](https://x.com/jackson99ai) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-02#portrait-photography-02)** · [元の投稿](https://x.com/jackson99ai/status/2107636141109153812)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-02#portrait-photography-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-02.webp" width="480" alt="Ana、ドラマ仕立て CM の母親 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Character: Ana, 38, Brazilian mother, realistic photographic, for an emotional drama TV commercial. Tired warm eyes, light freckles, dark hair in a loose low bun, oversized oatmeal knit cardigan over a white tee, straight-leg jeans, bare feet. Natural daylight, true-to-life skin texture, 35mm photography.
```

<a id="portrait-photography-03"></a>
### 82. 麺の丼を持つフラッシュのストリートポートレート

作成者 [@hardik_lut83675](https://x.com/hardik_lut83675) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-03#portrait-photography-03)** · [元の投稿](https://x.com/hardik_lut83675/status/2107577134919127195)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-03#portrait-photography-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-03.webp" width="320" alt="麺の丼を持つフラッシュのストリートポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
{
  "image_type": "candid editorial flash photograph, photorealistic",
  "aspect_ratio": "9:16 vertical",
  "camera": {
    "shot": "medium close-up from waist up, subject slightly right of center, plate cropped at the bottom edge",
    "angle": "slightly low, close angle with the camera just above table height, tilted a little",
    "lens": "35mm wide-ish lens, mild wide-angle perspective",
    "focus": "sharp throughout, deep depth of field",
    "style": "point-and-shoot direct flash, fashion-zine street food aesthetic"
  },
  "lighting": {
    "type": "harsh direct on-camera flash",
    "effects": "bright specular highlights on skin, noodles and sunglasses; hard dark shadow of her head and hair cast onto the tiled wall behind her to the right; slight falloff toward the corners",
    "color_grade": "warm, punchy, saturated, slightly yellow-orange tones, crisp contrast"
  },
  "subject": {
    "description": "young woman in her mid twenties with a South Asian appearance",
    "skin": "warm medium-tan skin, real and unretouched, visible pores, a few small blemishes and faint freckles on the cheeks and forehead, natural flash shine on the nose and cheekbones",
    "face_details": "small dark mole on the forehead just above one eyebrow, thick natural dark eyebrows slightly uneven with individual hairs visible",
    "hair": "long, dark brown-black, wavy and messy, loosely pulled half back with frizzy flyaways and fine stray strands around the crown and temples, the rest falling over her shoulder",
    "expression": "eyes half closed behind the lenses, lips puckered mid-slurp, absorbed in eating",
    "pose": "turned three-quarters to the left, head tilted slightly, slurping a mouthful of noodles; right hand raised at the left edge of the frame holding wooden chopsticks loaded with noodles that hang in long strands down to the plate"
  },
  "accessories": {
    "sunglasses": "chunky off-white wraparound sport sunglasses with amber-orange tinted lenses, her eyes faintly visible through them",
    "earrings": "small gold hoop earrings",
    "necklace": "thin silver chain with a small silver pendant",
    "nails": "glossy red nail polish"
  },
  "outfit": {
    "garment": "dark navy-charcoal cotton short-sleeve shirt dress",
    "details": "oversized rounded collar flaps with orange contrast topstitching along every seam, black crochet lace inserts at the neckline and shoulder, round brown wooden buttons, small colorful bead dangles and tiny charms hanging from the collar edges, pale shell buttons down the front placket"
  },
  "food_and_props": {
    "dish": "big pile of stir-fried wide flat wheat noodles with ground pork, bok choy and green scallion pieces, glossy with sauce",
    "plate": "white disposable plate with a scalloped embossed rim",
    "chopsticks": "plain light wooden chopsticks",
    "table": "dark varnished wooden table"
  },
  "background": {
    "setting": "small no-frills Chinese noodle shop interior",
    "walls": "white square ceramic wall tiles with grout lines and a horizontal band of small pink and mauve mosaic tiles at shoulder height",
    "signage": "a large glossy food poster on the wall behind her showing plates of raw sliced beef and hot pot ingredients with Chinese characters, a number and a red price tag; a red and white 'NO SMOKING' sign with a crossed-out cigarette icon on the right"
  },
  "realism": "real candid photograph, natural imperfections, visible skin texture, slight motion in the hanging noodles, no airbrushing, no beauty filter",
  "negative_prompt": "no text overlays, no emoji, no speech bubble, no watermark, no logo, no smooth plastic skin, no extra fingers, no distorted chopsticks, no cartoon look"
}
```

<a id="portrait-photography-04"></a>
### 83. ドクロ柄スケートボードを持つ街角ポートレート

作成者 [@dreamydigiarts](https://x.com/dreamydigiarts) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-04#portrait-photography-04)** · [元の投稿](https://x.com/dreamydigiarts/status/2107561535531016504)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-04#portrait-photography-04"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-04.webp" width="320" alt="ドクロ柄スケートボードを持つ街角ポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
A young woman with reddish-blonde hair pulled back stands confidently on a city street holding a skateboard.

Subject: A fair-skinned young woman with straight reddish-blonde hair tied in a low ponytail, blue eyes, and a neutral expression looking directly at the camera. She has a visible belly button piercing.

Clothing: She wears a bright red ribbed tank crop top with black straps, loose-fitting black cargo pants featuring multiple pockets and silver chains hanging from the belt loops, and white sneakers. She wears a silver necklace with a pendant.

Action: She stands upright facing forward, holding a skateboard vertically in her right hand against her leg.

Environment: An urban street scene with brick buildings on either side, blurred background suggesting depth of field, and yellow road markings visible on the asphalt.

Camera: Eye-level medium shot with a shallow depth of field that keeps the subject sharp while blurring the background streetscape.

Lighting: Bright natural daylight casting soft shadows, highlighting the texture of her clothing and skin.

Objects: A skateboard with a large black and white skull graphic on the underside deck.

Style Details: High-resolution photography with vibrant colors and a modern streetwear aesthetic.
```

<a id="portrait-photography-05"></a>
### 84. 秋の歩道に赤いドレスと帽子

作成者 [@dreamydigiarts](https://x.com/dreamydigiarts) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-05#portrait-photography-05)** · [元の投稿](https://x.com/dreamydigiarts/status/2107547341851070950)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-05#portrait-photography-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-05.webp" width="320" alt="秋の歩道に赤いドレスと帽子 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A photorealistic shot of a woman walking confidently along an autumn sidewalk in the sun

Subject: A young woman with long wavy brown hair, smiling broadly while looking at the camera

Clothing: She is wearing a vibrant red strapless mini dress and matching red heels

Accessories: She wears a large wide-brimmed red hat and carries a structured brown leather handbag on her shoulder

Action: Walking forward with one arm bent slightly in a relaxed gesture, exuding confidence and happiness

Environment: A sunlit urban park path lined with trees displaying yellow fall foliage and manicured green bushes

Lighting: Bright natural sunlight streaming from above through the branches creating dappled shadows on the ground;
```

<a id="portrait-photography-06"></a>
### 85. 夜の渋谷スクランブル交差点に4人の友達

作成者 [@Yuupapa_free](https://x.com/Yuupapa_free) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-06#portrait-photography-06)** · [元の投稿](https://x.com/Yuupapa_free/status/2107644949730869493)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-06#portrait-photography-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-06.webp" width="480" alt="夜の渋谷スクランブル交差点に4人の友達 – Nano Banana 2.1"></a>

**プロンプト:**

```text
実写で、iPhone で撮影したような画質の写真。

被写体は日本人の若い女性2人と若い男性2人。それぞれ見た目もバラバラで、並んで立っている構図。

画角・構図：
• アスペクト比：1:1
• ショット：ウエストアップ（腰から上を写す）

背景：
夜の渋谷の交差点。4人は歩道の道路側に立っている感じ。
```

<a id="portrait-photography-07"></a>
### 86. 心霊廃屋で撮った素人の自撮り

作成者 [@blitast_studio](https://x.com/blitast_studio) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-07#portrait-photography-07)** · [元の投稿](https://x.com/blitast_studio/status/2107588543493329088)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-07#portrait-photography-07"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-07.webp" width="320" alt="心霊廃屋で撮った素人の自撮り – Nano Banana 2.1"></a>

**プロンプト:**

```text
日本人のギャルが心霊スポットの廃屋で自撮りした写真。スマホで撮影された品質。加工や作られた感じではなく、現場でパッと撮影されたようなもの。敢えての素人感を強調。
```

<a id="portrait-photography-08"></a>
### 87. ガソリンスタンドの飲料ケース横で夜のポートレート

作成者 [@DanjiTosaka](https://x.com/DanjiTosaka) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-08#portrait-photography-08)** · [元の投稿](https://x.com/DanjiTosaka/status/2107551234366537916)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-08#portrait-photography-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-08.webp" width="190" alt="ガソリンスタンドの飲料ケース横で夜のポートレート – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-08#portrait-photography-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-08-2.webp" width="190" alt="ガソリンスタンドの飲料ケース横で夜のポートレート – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-08#portrait-photography-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-08-3.webp" width="190" alt="ガソリンスタンドの飲料ケース横で夜のポートレート – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-08#portrait-photography-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-08-4.webp" width="190" alt="ガソリンスタンドの飲料ケース横で夜のポートレート – Nano Banana 2.1 4"></a></td></tr>
</table>

**プロンプト:**

```text
A photorealistic full-length side profile of a tall young Korean woman with a slim athletic build and long legs, standing upright beside a brightly lit refrigerated beverage case in a gas station parking lot at night. Her black hair is cut in a sleek, glossy wolf cut with face-framing layers and soft curtain bangs, a few strands falling over one cheek. She wears a tight black satin crop top with thin straps that clings to her torso and leaves her midriff and abs bare, a short black leather mini skirt riding high on her thighs, and black strappy stiletto sandals with thin ankle straps. Accessories: a delicate gold chain necklace resting on her collarbone, small gold hoop earrings, a thin gold waist chain, and a slim gold bracelet on her left wrist. Her right hand holds a plain matcha-green paper cup with a straw at waist height; her left hand rests on her hip, fingers relaxed, dark nail polish visible. Her face is in clean profile toward the case, neutral expression, lips closed, eyebrows slightly arched, eyes directed at the drinks and snacks inside the glass. The refrigerator interior is the main light source, cool white and cyan spill lighting one side of her body, satin, and skin while the other side falls into deep shadow. Wet asphalt mirrors the case glow and the faint sodium streetlights; fuel pumps sit softly out of focus behind her. Shot on a Sony A7R V with an 85mm f/1.8 lens at eye level, shallow depth of field, subject sharp, background gently blurred. Cinestill 800T color, cool teal highlights, natural skin texture with visible pores, no text, no watermark. Vertical 2:3 frame.
```

<a id="portrait-photography-09"></a>
### 88. 横断歩道を真上から撮ったストリートスナップ

作成者 [@hardik_lut83675](https://x.com/hardik_lut83675) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-09#portrait-photography-09)** · [元の投稿](https://x.com/hardik_lut83675/status/2108332864999661910)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-09#portrait-photography-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-09.webp" width="320" alt="横断歩道を真上から撮ったストリートスナップ – Nano Banana 2.1"></a>

**プロンプト:**

```text
{
  "prompt": {
    "style": "authentic candid street-style photograph, early-2000s inspired fashion aesthetic, realistic smartphone photography, slightly grainy film-like texture",
    "subject": {
      "gender": "young woman",
      "appearance": "young South Asian woman with warm medium skin tone, long dark brown wavy hair parted near the center, naturally full eyebrows, soft facial features",
      "expression": "calm, confident, slightly serious expression while looking directly toward the camera",
      "pose": "standing on a pedestrian crossing, photographed from a high overhead angle, looking upward toward the camera, both hands casually placed near the front pockets of her jeans"
    },
    "outfit": {
      "top": "fitted white asymmetrical one-shoulder crop top with subtle ruched fabric",
      "bottom": "loose-fitting low-rise washed blue denim jeans with a relaxed baggy silhouette",
      "footwear": "white sneakers, partially visible",
      "accessories": [
        "small rectangular black sunglasses",
        "short pearl necklace",
        "multiple chunky silver bangles on both wrists",
        "silver rings",
        "layered silver chain belt hanging loosely around the waist"
      ]
    },
    "hair": {
      "style": "long, voluminous naturally wavy dark brown hair flowing over both shoulders",
      "texture": "slightly tousled with individual strands visible",
      "movement": "subtle natural movement from outdoor breeze"
    },
    "environment": {
      "location": "urban street intersection",
      "ground": "dark textured asphalt with broad white pedestrian crossing stripes",
      "background": "only the street surface and crosswalk visible due to the steep overhead camera angle",
      "lighting": "strong warm late-afternoon golden sunlight creating defined shadows across the asphalt",
      "shadows": "long diagonal architectural or environmental shadows crossing the pedestrian stripes"
    },
    "composition": {
      "camera_angle": "high-angle overhead shot looking downward at approximately 60–70 degrees",
      "framing": "vertical portrait composition, subject centered in the frame from head to below the knees",
      "perspective": "slightly wide smartphone lens perspective",
      "orientation": "vertical 4:5",
      "subject_position": "woman positioned slightly toward the center-left while looking directly upward into the lens"
    },
    "photographic_quality": {
      "camera": "modern smartphone camera",
      "look": "authentic Instagram street-fashion photograph",
      "color": "warm golden-hour tones with slightly muted blacks and natural skin tones",
      "texture": "visible fine film grain and realistic asphalt texture",
      "dynamic_range": "natural contrast with slightly blown warm highlights",
      "retouching": "minimal, natural skin texture preserved",
      "depth": "sharp subject with realistic environmental detail"
    },
    "negative_prompt": [
      "studio photography",
      "artificial posing",
      "heavy makeup",
      "beauty filter",
      "plastic skin",
      "excessive skin smoothing",
      "unrealistic body proportions",
      "extra fingers",
      "deformed hands",
      "extra limbs",
      "distorted sunglasses",
      "duplicate jewelry",
      "blurred face",
      "oversaturated colors",
      "extreme HDR",
      "cinematic bokeh",
      "text",
      "watermark",
      "logo"
    ]
  }
}
```

<a id="portrait-photography-10"></a>
### 89. 1980年代ファンタジー映画風、金髪の魔女のスチル

作成者 [@nonameoasis](https://x.com/nonameoasis) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-10#portrait-photography-10)** · [元の投稿](https://x.com/nonameoasis/status/2108234166114341071)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-10#portrait-photography-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-10.webp" width="190" alt="1980年代ファンタジー映画風、金髪の魔女のスチル – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-10#portrait-photography-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-10-2.webp" width="190" alt="1980年代ファンタジー映画風、金髪の魔女のスチル – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-10#portrait-photography-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-10-3.webp" width="190" alt="1980年代ファンタジー映画風、金髪の魔女のスチル – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-10#portrait-photography-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-10-4.webp" width="190" alt="1980年代ファンタジー映画風、金髪の魔女のスチル – Nano Banana 2.1 4"></a></td></tr>
</table>

**プロンプト:**

```text
hq quality film scene of a classic blonde witch. 1980s fantasy film, 35 mm film No text, letters, numbers, typography, logos or watermarks.
```

<a id="portrait-photography-11"></a>
### 90. アップロード写真から明暗法のクローズアップ

作成者 [@rovvmut_](https://x.com/rovvmut_) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-11#portrait-photography-11)** · [元の投稿](https://x.com/rovvmut_/status/2107691827323392159)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-11#portrait-photography-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-11.webp" width="320" alt="アップロード写真から明暗法のクローズアップ – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
A hyper-realistic, 8K resolution cinematic close-up portrait of the person in the uploaded image. The image features dramatic chiaroscuro lighting, heavily illuminating the left side of his face while casting deep, moody shadows on the right against a solid black background. He has an intense, direct gaze, dark brown eyes with square catchlights, and textured, wet-styled hair. He is wearing a plain black t-shirt. Render with 35mm film grain and a shallow depth of field, prioritizing extreme character consistency and highly detailed skin texture, including visible pores.
```

<a id="portrait-photography-12"></a>
### 91. ハイビスカスに囲まれたヴィンテージフィルム風ポートレート

作成者 [@ZaraIrahh](https://x.com/ZaraIrahh) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-12#portrait-photography-12)** · [元の投稿](https://x.com/ZaraIrahh/status/2107705937012142393)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-12#portrait-photography-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-12.webp" width="260" alt="ハイビスカスに囲まれたヴィンテージフィルム風ポートレート – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-12#portrait-photography-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-12-2.webp" width="260" alt="ハイビスカスに囲まれたヴィンテージフィルム風ポートレート – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Image Prompt:

Create a photorealistic portrait of her in a refined side-profile-inspired three-quarter angle, with her head naturally turned toward the camera and making direct eye contact. Clearly defined SIDE PART — NEVER a center or middle part.

She has extremely long, rich Dark Mocha Mousse curly hair, dramatically moved by a strong natural breeze, with realistic flyaways and loose strands. No ribbons, bows, headwear, hats, or hair accessories.

Soft-glam Korean-inspired makeup: visible natural pores, luminous realistic skin texture, rosy blush, subtle brown eyeliner, softly defined eyes, rosy gradient lips, and nude espresso nail art. She wears a magenta-soft-purple thin-strap mini dress with a subtle heart-shaped neckline barely visible at the chest. Gold fairy-wing pendant necklace with matching earrings.

ONE HAND is naturally raised in front of her face, gently pushing or clearing a hibiscus flower away from her line of sight. Fingers and joints must be anatomically realistic. Her other hand is completely outside the frame.

Expression: calm, intimate, slightly curious, natural and emotionally subtle.

EYE-LEVEL CAMERA positioned directly among dense blooming soft-pink and white hibiscus flowers, photographing THROUGH the flowers. Foreground petals, leaves, and stems are very close to the lens and naturally overlap the outer edges of the frame, creating an intimate organic floral frame. Flowers must not obscure her eyes or facial features.

NO WIDE VIEW. The subject fills approximately 85–95% of the frame. ONLY HEAD TO CHEST VISIBLE.

VISUAL STYLE:
Warm nostalgic historical-memory aesthetic. Authentic vintage Canon analog-film character, subtle natural film grain, delicate halation, slightly faded tones, gentle light leaks, realistic exposure imperfections, soft natural shadows, authentic raw human skin texture, and warm soft daylight. Strong wind visibly moves the curls and loose strands. Mild natural motion blur ONLY on moving hair and nearby flower petals.

The final image should feel like a candid, emotionally intimate photograph captured on vintage film rather than a polished studio portrait.

NEGATIVE PROMPT:
center part, middle part, ribbons, bows, headwear, hat, full body, waist-down, staircase focus, wide shot, distant subject, excessive background, artificial bokeh, studio lighting, smartphone photography, modern digital DSLR look, CGI, cartoon, anime, illustration, plastic skin, beauty filter, over-retouched skin, excessive facial smoothing, face swap, distorted facial anatomy, unnatural hands, malformed fingers, extra fingers, missing fingers, floating limbs, flower covering face, obscured eyes, closed eyes, facial distortion, unnatural pose, watermark, text, logo.
```

<a id="portrait-photography-13"></a>
### 92. 階段でポニーテールを結ぶ iPhone フラッシュのスナップ

作成者 [@MahiraEhan](https://x.com/MahiraEhan) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-13#portrait-photography-13)** · [元の投稿](https://x.com/MahiraEhan/status/2107702956258685009)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-13#portrait-photography-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-13.webp" width="320" alt="階段でポニーテールを結ぶ iPhone フラッシュのスナップ – Nano Banana 2.1"></a>

**プロンプト:**

```text
A spontaneous evening shot, a candid moment caught in motion. Taken on an iPhone 17 Pro with flash. The frame should look like a real photo from a personal gallery, not a staged fashion shoot.

POSE: The girl is sitting directly on wide, light-colored stone steps, with her torso slightly turned into a 3/4 angle. One leg is bent closer to her body, while the other rests on the step below.

At the moment of capture, the girl raises both hands to quickly tie her hair into a high, messy ponytail. Her elbows are positioned on opposite sides of her head, with her hands still in motion. Her head is slightly turned to the side, and her gaze is directed past the camera. Her lips are relaxed and slightly parted.

The frame is captured in the exact in-between second — her hair is not fully tied yet, part of it is still held in her hands, and several strands are flying freely near her face. Subtle directional motion blur on the hands, hair ends, and edges of the clothing. Do not blur or deform the facial features; the face must remain clear, recognizable, and true to the original.

HAIR: Very long, thick hair. Most of the hair is being lifted upward and backward by her hands, while the lower section still falls freely over her shoulders and back. A few thin strands have come loose around the temples and cheeks. Do not let them cover the eyes, nose, or lips.

MAKEUP: Expressive modern evening makeup. A thin, elongated black winged eyeliner, voluminous lashes with a fox-eye effect, laminated brows. The lips are outlined with a cool brownish-pink pencil slightly darker than the natural lip tone, with a translucent berry-nude gloss inside. Skin is slightly tanned, fresh, with visible real pores and natural micro-texture.

CLOTHING: A fitted white top with a wide boat neckline, revealing the collarbones and one shoulder. Long sleeves partially cover the hands. Bottoms: loose black low-rise trousers with soft folds.

ACCESSORIES: Large silver hoop earrings, one chunky silver ring. Manicure: short square nails, in a shade matching the top.

ENVIRONMENT: A wide outdoor stone staircase at night. Light-colored natural stone occupies almost the entire background and creates graphic horizontal lines. No restaurants, cars, signs, flowers, or decorative objects. The upper part of the frame gradually falls into darkness.

FLASH PHOTOGRAPHY: Deep night. The only main light source is the direct built-in iPhone flash. It sharply illuminates the face, collarbones, raised hands, top, and nearest steps.

The light falls off quickly into the depth of the staircase. Distant steps fade into gray-black shadow. No soft studio lighting and no evenly illuminated scene.

CAMERA: iPhone 17 Pro, vertical 9:16 format. Medium-close framing, approximately from mid-thighs to the space slightly above the raised hands. The camera is close, positioned slightly above and to the side, as if someone standing nearby suddenly raised their phone and pressed the shutter while the girl was tying her hair.

The girl is not perfectly centered. One elbow is close to the upper edge of the frame, and part of the jacket is naturally cropped at the bottom. Handheld, slightly imperfect framing.

Natural skin, realistic texture of hair, knit fabric, trousers, and stone. Slight digital noise, visible fine film grain, muted nighttime color rendering, deep shadows, subtle vignette, RAW unedited feeling.

Do not use 8K, ultra sharp, HDR, beauty filters, airbrushing, plastic skin, artificial bokeh, studio lighting, perfect symmetry, or a glossy AI look.
```

<a id="portrait-photography-14"></a>
### 93. コンクリート階段の丸窓越しモノクロポートレート

作成者 [@ChillaiKalan__](https://x.com/ChillaiKalan__) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-14#portrait-photography-14)** · [元の投稿](https://x.com/ChillaiKalan__/status/2107688620081738000)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-14#portrait-photography-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-14.webp" width="320" alt="コンクリート階段の丸窓越しモノクロポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
Black and white fine-art architectural portrait photography, vertical 4:5 portrait format. A perfectly circular porthole-shaped cutout reveals a brutalist concrete stairwell, while everything outside the circle is flat, solid near-black charcoal (#161616), with a thin crisp white rectangular border line inset a few millimeters from the frame edge. The circle sits slightly above center, with the thick, weathered concrete ring edge visible on the left side.

Inside the circle: wide concrete steps rising diagonally from left to right, a slim dark metal handrail running parallel along the diagonal, a large curved concrete wall on the right catching a hard shaft of direct sunlight that creates a bright white diagonal shape, a dark curved ceiling overhang at the top right, and rough concrete texture on the left wall. Extremely high contrast, deep crushed blacks, bright highlights, strong geometric lines and curves.

A lone man is walking up the stairs in the lower right of the circle, caught mid-step, one hand lightly sliding along the metal handrail. His body is angled up the staircase, but his head is turned and he looks directly into the camera lens, making strong eye contact with the viewer. He is clearly visible, not a silhouette: bareheaded with short dark hair, no hat, no cap, wearing a dark long coat, face lit by the sunbeam on one side, with a calm, serious expression. His face is the sharpest point in the image, with crisp eyes, skin texture, and defined jawline, in razor-sharp focus.

Shot on an 85mm f/1.4 portrait lens, shallow depth of field, the stairs, handrail, and concrete walls behind and in front of him fall into a soft, creamy blur, with gentle compression of the stairwell geometry. Moody, minimalist, cinematic, fine film grain, no color, no text.
```

<a id="portrait-photography-15"></a>
### 94. 車のサイドミラーに映る1960年代エディトリアル

作成者 [@mehvishs25](https://x.com/mehvishs25) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-15#portrait-photography-15)** · [元の投稿](https://x.com/mehvishs25/status/2107858748882690121)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-15#portrait-photography-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-15.webp" width="320" alt="車のサイドミラーに映る1960年代エディトリアル – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Create a hyper-realistic 1960s vintage editorial fashion photograph in a vertical 9:16 composition, featuring the girl from the reference image. Preserve her identity and appearance exactly as shown in the reference — including her facial structure, proportions, distinctive features, skin tone, hairstyle characteristics, and overall natural appearance. Do not alter or reinterpret her face.

The scene is captured as a full-body fashion portrait reflected inside a small, oval chrome side mirror of a vintage car. The mirror has naturally curved, slightly distorted edges and realistic reflections. The camera is positioned close to the driver's window, angled toward the side mirror.

Inside the mirror reflection, the girl is fully visible with generous background space. She is walking toward the rear of the car while slightly turning her head toward the mirror, creating a subtle candid moment. She has a calm, confident expression with a soft, understated smile.

She wears a beautifully tailored powder-blue midi dress with a slim waist belt, paired with a burgundy silk scarf, elegant cat-eye sunglasses, a small ivory handbag, and classic white pointed heels. Her styling has an authentic polished 1960s fashion aesthetic.

The environment is a retro Mediterranean-American street with a palm-lined road, pastel-colored storefronts, a vintage station wagon, and distant mountains. Bright golden morning sunlight creates warm, natural highlights and soft shadows across the scene.

Use a refined color palette of powder blue, ivory, burgundy, and warm beige. The image should look like an authentic aged 35mm film photograph, with natural analog grain, subtle film imperfections, tiny scratches, realistic exposure, authentic skin texture, and physically accurate mirror reflections.

The overall mood should feel chic, nostalgic, elegant, and slightly mysterious — like a genuine fashion editorial photograph captured in the 1960s rather than an AI-generated image. Photorealistic, cinematic, highly detailed, natural proportions, realistic fabric texture, authentic vintage photography aesthetics.
```

<a id="portrait-photography-16"></a>
### 95. 空欄を埋める役員ポートレートのテンプレート

作成者 [@westkast](https://x.com/westkast) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-16#portrait-photography-16)** · [元の投稿](https://x.com/westkast/status/2107911336298500547)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-16#portrait-photography-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-16.webp" width="190" alt="空欄を埋める役員ポートレートのテンプレート – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-16#portrait-photography-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-16-2.webp" width="190" alt="空欄を埋める役員ポートレートのテンプレート – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-16#portrait-photography-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-16-3.webp" width="190" alt="空欄を埋める役員ポートレートのテンプレート – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-16#portrait-photography-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-16-4.webp" width="190" alt="空欄を埋める役員ポートレートのテンプレート – Nano Banana 2.1 4"></a></td></tr>
</table>

**プロンプト:**

```text
A cinematic [medium close-up] portrait of a [black man] [middle-aged] executive in a [dark] business suit, captured in a [contemplative] moment. The image features warm, dramatic side lighting that creates depth and atmosphere, while the shallow depth of field isolates [him] against a softly blurred background of ambient evening lighting. His intense, focused expression and thoughtful gesture are emphasized by the intimate framing and professional cinematography.

Prompt Customization:
Change the words between brackets.
```

<a id="portrait-photography-17"></a>
### 96. 青とオレンジのシネマティックな光を浴びるひげの男性

作成者 [@iamsofiaijaz](https://x.com/iamsofiaijaz) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-17#portrait-photography-17)** · [元の投稿](https://x.com/iamsofiaijaz/status/2108033000432906246)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-17#portrait-photography-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-17.webp" width="320" alt="青とオレンジのシネマティックな光を浴びるひげの男性 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Photorealistic cinematic portrait of a handsome adult man with thick, naturally curly dark brown hair, neatly groomed full beard, strong jawline, symmetrical facial features, intense calm expression, looking directly into the camera. He wears a minimalist oversized dark navy/black hooded sweatshirt with the hood resting around his shoulders and a small white crew-neck shirt visible underneath. Dramatic studio lighting, cool deep-blue background with subtle atmospheric haze and a warm orange-red glow on the right side, strong blue rim light along the hair and shoulders, soft warm key light illuminating the face, high contrast, realistic skin texture, detailed beard and hair, shallow depth of field, centered composition, chest-up portrait, eye-level camera, 85mm portrait lens, f/2, cinematic color grading, premium fashion/editorial photography, ultra-detailed, photorealistic, sharp eyes, natural proportions, 4K.
```

<a id="portrait-photography-18"></a>
### 97. 雲の上の翡翠のテラスに立つ仙女

作成者 [@hiwise_aigc](https://x.com/hiwise_aigc) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-18#portrait-photography-18)** · [元の投稿](https://x.com/hiwise_aigc/status/2107874526050890003)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-18#portrait-photography-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-18.webp" width="480" alt="雲の上の翡翠のテラスに立つ仙女 – Nano Banana 2.1"></a>

**プロンプト:**

```text
电影级梦幻东方神话仙女，中全景（Medium Full Shot），16:9 横向构图。
 一位绝美东方仙女站在九天宫阙的白玉露台之上，画面从人物膝盖以下开始取景，完整展现人物身姿、长裙与周围环境。  仙女拥有古典东方女性气质，五官精致柔和，眉眼清雅，肌肤细腻通透，神情宁静温柔，带有一种远离尘世的空灵感。
乌黑长发盘成精致古典发髻，少量发丝自然垂落在肩侧，佩戴一支极其精致的白玉发簪与少量东方古典发饰。  身穿一袭轻盈飘逸的东方仙裙，采用半透明轻纱、柔软丝绸与多层薄纱材质，裙摆层层叠叠，披帛从肩头自然垂落，在微风中缓缓飘动。  
服装以月白、淡青、珍珠白为主色调，局部带有极淡的银蓝色光泽，整体轻盈、纯净、梦幻。  仙女微微侧身站立，一只手轻轻扶住白玉栏杆，另一只手自然垂落，目光望向远处云海中的天宫。  
姿态优雅克制，不摆拍，不夸张，不性感化。  人物位于画面中央偏左，保持清晰的人物轮廓，同时让右侧和背景拥有足够空间展示宏伟天宫。  仙女身后的天宫若隐若现。  巨大的白玉宫殿、飞檐斗拱、琉璃屋檐、雕花栏杆、层叠楼阁隐藏在梦幻云雾之中。  远处无数宫阙漂浮于云海之上，部分建筑被薄雾遮挡，只露出模糊轮廓。  天空呈现梦幻的黎明色调，淡蓝、珍珠白、浅紫与极淡的金色交织。  柔和的晨曦从云层后方透出，形成朦胧的金色轮廓光。  大量轻柔云雾环绕人物脚下与宫殿之间，云雾被晨光照亮，呈现半透明的梦幻质感。 
空气中漂浮极少量细小的发光尘埃与花瓣，随风缓慢飘散。  不要明显魔法特效，不要巨大光环，不要游戏式粒子效果。  整体呈现“东方仙境梦境”般的视觉效果。  色彩柔和、低饱和、通透、轻盈。  珍珠白、月光银、淡青、雾紫、浅金构成整体色彩。  光线柔和漫射，人物面部受到自然柔光照射，皮肤呈现细腻自然的光泽。  背景轻微景深虚化，但天宫建筑仍然保持足够细节。 
画面具有中国古典美学与梦幻电影摄影质感，融合传统东方山水意境、古典仙侠审美与现代电影级奇幻摄影。  强调： 空灵、唯美、梦幻、纯净、宁静、神圣、东方美人、仙境、云海、天宫、晨曦。  电影级摄影， medium full shot， cinematic portrait， 85mm lens， soft depth of field， dreamy atmosphere， ethereal lighting， soft volumetric light， atmospheric perspective， delicate skin texture， flowing silk fabric， subtle wind movement， photorealistic， ultra detailed， cinematic color grading， soft film grain， 8K， masterpiece。  
负面提示词： 人物特写，脸部占满画面，人物比例错误，多人物，现代服装，西方奇幻服装，欧式城堡，现代建筑，动漫，二次元，卡通，游戏CG，塑料皮肤，过度磨皮，浓妆，夸张珠宝，性感姿势，夸张胸部，巨大光环，魔法阵，霓虹灯，过度粒子特效，过度饱和，强烈HDR，背景杂乱，低清晰度，畸形手指，错误肢体，文字，水印，logo。
```

<a id="portrait-photography-19"></a>
### 98. 同じ顔で撮る日本のフィルムスナップ連作

作成者 [@Tomw852](https://x.com/Tomw852) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-19#portrait-photography-19)** · [元の投稿](https://x.com/Tomw852/status/2108357829153132776)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-19#portrait-photography-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-19.webp" width="190" alt="同じ顔で撮る日本のフィルムスナップ連作 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-19#portrait-photography-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-19-2.webp" width="190" alt="同じ顔で撮る日本のフィルムスナップ連作 – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-19#portrait-photography-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-19-3.webp" width="190" alt="同じ顔で撮る日本のフィルムスナップ連作 – Nano Banana 2.1 3"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-19#portrait-photography-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-19-4.webp" width="190" alt="同じ顔で撮る日本のフィルムスナップ連作 – Nano Banana 2.1 4"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
場景 + 角色姿勢 + 攝影機角度

參考圖只用於保持同一位成年女性的五官辨識度、臉型、眼型、鼻唇比例與自然膚色；髮型、服裝、妝容及表情依本張描述重新設計。單張照片，不生成角色卡或拼貼。日本青春生活寫真，35mm 傻瓜膠片相機快照，低對比度、低銳利度、高色彩飽和度；黑位輕微抬起，陰影柔和，高光緩慢溢出，紅、綠、藍鮮明飽滿但保留自然膚色，細膩膠片顆粒、輕微色暈與偶發對焦偏差，中等景深，保留環境辨識度，朋友隨手按下快門的生活感。
```

<a id="portrait-photography-20"></a>
### 99. 窓光の中でろくろを回す老陶芸家

作成者 [@BernieCheuinbf](https://x.com/BernieCheuinbf) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-20#portrait-photography-20)** · [元の投稿](https://x.com/BernieCheuinbf/status/2108198584231358468)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-20#portrait-photography-20"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-20.webp" width="480" alt="窓光の中でろくろを回す老陶芸家 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Ultra-realistic cinematic portrait: an elderly Asian ceramic artist sitting in a cluttered studio, hands covered in wet clay, shaping a slender-necked vase on a potter's wheel; afternoon sunlight streams through a dusty window, creating Tyndall rays; wooden shelves filled with unglazed pottery, an old apron hanging on the wall; shallow depth of field, 85mm lens, visible skin pores and clay texture, warm tones, natural light, highly detailed.
```

<a id="portrait-photography-21"></a>
### 100. コバルトのリングセットに立つプラチナボブ

作成者 [@Emmma___0](https://x.com/Emmma___0) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-21#portrait-photography-21)** · [元の投稿](https://x.com/Emmma___0/status/2109146295252459682)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-21#portrait-photography-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-21.webp" width="190" alt="コバルトのリングセットに立つプラチナボブ – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-21#portrait-photography-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-21-2.webp" width="190" alt="コバルトのリングセットに立つプラチナボブ – Nano Banana 2.1 2"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-21#portrait-photography-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-21-3.webp" width="190" alt="コバルトのリングセットに立つプラチナボブ – Nano Banana 2.1 3"></a></td></tr>
</table>

**プロンプト:**

```text
Create an ultra-realistic, high-end fashion editorial photoshoot featuring a beautiful young adult woman with short, tousled platinum-blonde bob hair, delicate facial features, fair skin, natural rosy lips, light-colored eyes, and a calm, confident expression.

Scene and Environment: A futuristic minimalist architectural studio featuring a massive sculptural circular opening with thick, smooth, curved white walls. The interior of the circular structure is a rich cobalt-blue or vibrant cyan-blue, creating a striking contrast against the white architectural frame. Clean geometric shapes, curved surfaces, and a contemporary art-gallery aesthetic.

Outfit and Styling: The model wears a sophisticated, oversized black knit sweater or elegant black long-sleeved top paired with tailored black or ivory trousers. Minimal makeup, natural skin texture, understated accessories, and effortless luxury styling.

Pose and Composition: The model poses naturally within and around the giant circular opening. Create a series of artistic editorial poses: a close-up portrait leaning forward through the circular frame, a full-body seated pose inside the sculptural ring with one knee raised, and a standing or seated three-quarter portrait with one hand resting on the curved white surface. Relaxed hands, graceful posture, elongated silhouette, and direct eye contact with the camera.

Lighting: Soft natural daylight entering from one side, creating beautiful directional highlights on the platinum hair, subtle shadows across the face, realistic skin tones, and soft gradients on the white architectural surfaces. Cinematic interplay between cool blue ambient light and warm sunlight.

Color Palette: Vivid cobalt blue, turquoise, icy cyan, pure white, deep black, and platinum blonde. Clean, cool-toned color grading with balanced highlights and rich shadows.

Photography Style: Luxury fashion magazine editorial, contemporary avant-garde photography, minimalist Scandinavian design, architectural fashion campaign, medium-format camera aesthetics, 85mm portrait lens, subtle depth of field, precise focus on the eyes, realistic hair strands, detailed knit fabric, natural skin texture, sophisticated framing, and premium commercial photography quality.

Image Quality: Photorealistic, ultra-detailed, 8K appearance, professional art direction, anatomically accurate hands, realistic proportions, elegant negative space, clean architectural geometry, natural facial expression, crisp details, refined composition, no artificial-looking skin, no excessive retouching.

Vertical portrait composition, 2:3 aspect ratio.
```

<a id="portrait-photography-22"></a>
### 101. 魚眼で撮った1990年代カフェの鏡越し自撮り

作成者 [@TheVirtualMuse](https://x.com/TheVirtualMuse) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-22#portrait-photography-22)** · [元の投稿](https://x.com/TheVirtualMuse/status/2108762311251116034)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-22#portrait-photography-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-22.webp" width="260" alt="魚眼で撮った1990年代カフェの鏡越し自撮り – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-22#portrait-photography-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-22-2.webp" width="260" alt="魚眼で撮った1990年代カフェの鏡越し自撮り – Nano Banana 2.1 2"></a></td></tr>
</table>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Using the uploaded reference image, create an ultra-realistic 1990s vintage café mirror selfie with a playful fisheye photography aesthetic.

IDENTITY LOCK: Preserve the exact facial identity of the reference person with maximum accuracy. Maintain the original eye shape, nose, lips, jawline, facial proportions, natural skin tone, age, and recognizable features. No facial alterations, beautification, or artificial skin smoothing.

SCENE & COMPOSITION: The subject is naturally taking a mirror selfie inside a beautiful vintage European café, standing in front of a large circular mirror with an aged brass frame. Use a strong fisheye lens perspective, creating dramatic yet realistic curvature around the café interior while keeping the subject's face naturally proportioned. The phone must appear correctly reflected in the mirror.

BACKGROUND: A charming retro café featuring turquoise accent walls, vintage wooden furniture, small round café tables, patterned tiled flooring, warm hanging pendant lights, antique decorative details, and soft daylight entering through large windows. The entire interior should curve naturally around the circular mirror.

LIGHTING & COLOR: Authentic 1990s analog film photography, warm golden highlights, slightly faded vintage colors, natural skin tones, soft shadows, subtle 35mm film grain, gentle contrast, and realistic reflections.

CAMERA & REALISM: Strong fisheye wide-angle perspective, authentic mirror reflections, natural handheld selfie composition, realistic optical distortion, detailed skin texture, individual hair strands, accurate fabric textures, and natural imperfections. Premium 8K photographic quality with the organic character of a genuine vintage film photograph.

STRICT RULES: One continuous photograph, no collage, no split screen, no additional people, no distorted facial features, no extra fingers, no incorrect reflections, no CGI, no artificial AI-generated appearance, no readable text, no logos, and no watermark.

FINAL LOOK: A beautiful, effortlessly candid vintage café mirror selfie that looks like a genuine photograph captured on a real fisheye lens, not an AI-generated image.
```

<a id="portrait-photography-23"></a>
### 102. 特大ブーケを抱えたラグジュアリーなエディトリアル

作成者 [@TheVirtualMuse](https://x.com/TheVirtualMuse) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-23#portrait-photography-23)** · [元の投稿](https://x.com/TheVirtualMuse/status/2109224903732089215)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-23#portrait-photography-23"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-23.webp" width="320" alt="特大ブーケを抱えたラグジュアリーなエディトリアル – Nano Banana 2.1"></a>

> 📎 この事例では参照用の画像を自分でアップロードする必要があります。

**プロンプト:**

```text
Using the uploaded reference image as the ONLY facial identity source, create an ultra-realistic, high-end luxury fashion editorial portrait featuring the exact same person holding an oversized, beautifully arranged floral bouquet.

MASTER IDENTITY LOCK (CRITICAL):

Preserve the reference person's facial identity with maximum possible accuracy. Maintain the exact facial structure, eye shape, eyebrows, nose, lips, jawline, cheekbones, natural skin tone, age, and recognizable facial characteristics.

Retain authentic skin texture, visible pores, natural facial asymmetry, and realistic imperfections. No beautification, facial reconstruction, artificial skin smoothing, or identity changes.

SUBJECT & STYLING:

The woman stands elegantly against a warm, burnt-terracotta studio backdrop, wearing a luxurious oversized beige tailored blazer with structured shoulders, notched lapels, refined stitching, and realistic linen-wool fabric texture.

Her dark brown hair is styled in a voluminous, softly tousled side-parted bob with natural movement, individual flyaway strands, and realistic shine.

Minimal sophisticated makeup, softly defined eyebrows, natural eyelashes, subtle warm blush, and muted nude-pink lips.

Her expression is calm, intimate, and effortlessly confident, looking directly into the camera.

FLORAL ARRANGEMENT (CRITICAL):

She holds an enormous, luxurious asymmetrical bouquet covering most of her upper torso and partially concealing the left side of her face.

The arrangement features:

Large, fully bloomed coral-pink peonies with intricate layered petals and golden centers.

Three prominent ivory-white anthurium flowers with delicate veining, glossy sculptural petals, and pale cream spadices.

Smaller blush-pink peonies and unopened flower buds.

Delicate dried pink astilbe and soft peach botanical fillers.

Pale ivory blossoms scattered naturally throughout the arrangement.

Sculptural dried golden palm leaves extending upward between the flowers.

Every flower must display extraordinary botanical realism, natural petal translucency, delicate imperfections, and physically accurate textures.

The bouquet is wrapped in oversized, sculptural charcoal-black textured floral paper with dramatic angular folds, finished with a long, luxurious matte-black satin ribbon tied into an elegant bow.

POSE & COMPOSITION:

Vertical medium portrait, framed from the upper thighs to slightly above the head.

The subject stands slightly right of center, holding the bouquet naturally across her chest with both arms.

The bouquet dominates the left and central portions of the composition.

One large white anthurium partially overlaps her left eye and cheek, while her right eye remains clearly visible and sharply focused.

Her face emerges naturally from behind the flowers, creating an intimate, mysterious editorial composition.

The flowers occupy approximately 60% of the frame, with the subject's face positioned in the upper-right third.

LIGHTING & ATMOSPHERE:

Dramatic late-afternoon sunlight enters from the upper left, producing warm directional illumination across her face, blazer, and flowers.

Strong yet naturally softened shadows create beautiful dimensional contrast.

Distinct botanical shadows fall across her beige blazer and the terracotta wall behind her.

Rich burnt-orange background tones contrast elegantly with the ivory flowers, coral-pink peonies, beige tailoring, and deep-black bouquet wrapping.

Authentic golden-hour warmth, sophisticated editorial contrast, subtle film grain, natural highlight roll-off, and rich cinematic shadows.

CAMERA & IMAGE QUALITY:

Photographed as a real luxury fashion campaign using a Hasselblad X2D 100C medium-format camera with an 80mm portrait lens.

f/2.8 aperture, ISO 100, realistic optical depth of field, precise eye focus, beautifully resolved flower details, and subtle background softness.

Premium Vogue-inspired floral fashion photography, authentic medium-format rendering, refined luxury magazine color grading, extraordinary photographic detail, realistic dynamic range, and natural skin tones.

8K-quality appearance, exceptionally sharp where focused, physically accurate materials, realistic hands and fingers, and professional studio photography.

FINAL REQUIREMENTS:

The final result must look like an authentic photograph captured by a world-class fashion photographer, not an AI-generated image.

Preserve natural human anatomy, believable flower proportions, realistic shadows, and accurate fabric behavior.

No CGI, 3D rendering, illustration, plastic skin, excessive retouching, artificial HDR, oversaturation, distorted facial features, unnatural hands, duplicated flowers, text, logos, or watermarks.

Aspect Ratio: 9:16 vertical.
```

<a id="portrait-photography-24"></a>
### 103. チェック柄ジャケットを着たローアングルのモノクロ男性ポートレート

作成者 [@harboriis](https://x.com/harboriis) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-24#portrait-photography-24)** · [元の投稿](https://x.com/harboriis/status/2112907381470539803)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-24#portrait-photography-24"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-24.webp" width="320" alt="チェック柄ジャケットを着たローアングルのモノクロ男性ポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create an ultra-realistic black-and-white editorial fashion portrait of a young man sitting confidently in a chair, photographed from a slightly low angle. He has thick, naturally curly, voluminous dark hair falling loosely over his forehead, a defined masculine face, a clean-shaven appearance, and a calm, serious expression with direct eye contact.

Pose and Expression: The subject sits in a relaxed, slightly reclined position with his legs apart. His right hand is raised toward his face, with his index finger resting vertically near the bridge of his nose and forehead, while his other fingers curve naturally in front of his mouth. His left hand rests casually on his upper thigh. His shoulders are relaxed, creating a thoughtful, mysterious, confident mood.

Outfit: He wears an oversized dark charcoal plaid blazer with subtle textured check patterns, broad structured shoulders, and classic notched lapels. Underneath is a fitted black high-neck turtleneck sweater. He wears light-wash, relaxed-fit denim jeans with visible seams and a black leather belt with a metallic buckle. The blazer sleeves feature small decorative buttons.

Composition and Camera: Vertical 3:4 portrait format, framed from slightly above the knees to the top of the head. The subject is centered and occupies most of the frame. Use a slightly low camera angle to emphasize the face, hands, shoulders, and oversized blazer. The foreground jeans appear prominent due to perspective. Include the visible armrests of a dark chair at the lower edges of the frame.

Lighting and Background: Dramatic natural side lighting from the upper left creates strong highlights on the curly hair, forehead, fingers, and textured clothing, with deep shadows across the opposite side of the face and blazer. The background is a plain, light-colored plaster wall with subtle irregular brush textures and imperfections. Use high-contrast monochrome photography with rich blacks, luminous grays, detailed skin texture, realistic fabric grain, and soft natural tonal transitions.

Photography Style: Luxury menswear editorial, cinematic black-and-white photography, minimalist studio portrait, moody fine-art aesthetic, realistic anatomy, natural skin pores, crisp hair details, authentic hand proportions, subtle film grain, deep tonal range, professional DSLR quality, 85mm portrait lens aesthetic, sharp facial focus, soft background detail, photorealistic, high resolution.

Important: Maintain a natural, unretouched appearance. Avoid exaggerated facial features, artificial skin smoothing, excessive sharpening, distorted fingers, extra fingers, warped hands, colorful elements, text, logos, watermarks, or unnecessary background objects.
```

<a id="portrait-photography-25"></a>
### 104. 植物温室のモンステラの葉越しに差し込む木漏れ日ポートレート

作成者 [@bmx_ai13](https://x.com/bmx_ai13) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-25#portrait-photography-25)** · [元の投稿](https://x.com/bmx_ai13/status/2114613454292283394)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-25#portrait-photography-25"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-25.webp" width="320" alt="植物温室のモンステラの葉越しに差し込む木漏れ日ポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
Inside a hyper realistic, lush botanical conservatory. Face is partially obscured by large, vibrant Monstera leaves and hanging ferns. Lighting: dappled sunlight breaking through a glass ceiling, creating intricate shadow patterns on skin. Wearing a simple, high quality linen shirt. Depth of field: shallow, with a soft bokeh effect on the tropical greenery in the background. Feels intimate and ethereal.
```

<a id="portrait-photography-26"></a>
### 105. 真珠飾りアイマスクとブラインドの朝日が差すペントハウス撮影

作成者 [@bmx_ai13](https://x.com/bmx_ai13) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-26#portrait-photography-26)** · [元の投稿](https://x.com/bmx_ai13/status/2115259504862597255)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-26#portrait-photography-26"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-26.webp" width="320" alt="真珠飾りアイマスクとブラインドの朝日が差すペントハウス撮影 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A 2026 high fashion editorial morning portrait of a Gen Z Korean female model wearing an opulent champagne silk tulle ballgown, holding two oversized pearl trimmed satin sleep eye masks symmetrically covering her eyes, harsh golden sunrise light casting dramatic Venetian blind shadows across her face, luxury Seoul penthouse background with creamy bokeh, shot on Canon EOS R5, RF 85mm f/1.8 lens, razor sharp focus, Vogue Korea aesthetic, 8k RAW photo
```

<a id="portrait-photography-27"></a>
### 106. バーガンディのサテンドレスで振り返るビューティーポートレート

作成者 [@MissDelulu9](https://x.com/MissDelulu9) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-27#portrait-photography-27)** · [元の投稿](https://x.com/MissDelulu9/status/2109630710642528421)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-27#portrait-photography-27"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-27.webp" width="320" alt="バーガンディのサテンドレスで振り返るビューティーポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create an ultra-realistic, high-fashion editorial portrait of a stunning adult woman with striking blue-grey eyes, naturally full lips with glossy coral-red lipstick, defined eyebrows, sharp black winged eyeliner, long eyelashes, subtle freckles, and luminous dewy skin with realistic pores and a soft champagne highlight.

Her sleek, jet-black hair is neatly center-parted and pulled back into a long, straight, low ponytail. She wears an elegant deep burgundy satin couture dress featuring an exaggerated sculptural high collar, dramatic draped fabric, and an asymmetrical sleeveless design. Large, polished gold geometric statement earrings complete the luxurious look.

Pose: Three-quarter over-the-shoulder pose, body turned away from the camera while her face looks directly toward the viewer, with a confident, elegant, slightly mysterious expression.

Background: Minimalist muted sage-green and turquoise studio backdrop with soft, atmospheric gradients.

Lighting: Professional softbox lighting, cinematic shadows, delicate highlights on the cheekbones, realistic satin reflections, beautiful skin texture, and sophisticated color grading.

Photography style: Luxury beauty campaign, Vogue-inspired editorial photography, 85mm portrait lens, shallow depth of field, sharp focus on the eyes, photorealistic details, premium fashion magazine aesthetic,  vertical 9:16 composition.
```

<a id="portrait-photography-28"></a>
### 107. 参照写真の目元だけを細い光条で照らす暗闇のモノクロ接写

作成者 [@Faeiz4Ai](https://x.com/Faeiz4Ai) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-28#portrait-photography-28)** · [元の投稿](https://x.com/Faeiz4Ai/status/2120108002648694809)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-28#portrait-photography-28"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-28.webp" width="320" alt="参照写真の目元だけを細い光条で照らす暗闇のモノクロ接写 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create an ultra-realistic black-and-white luxury fine-art portrait, vertical 9:16, using the uploaded reference image as the absolute source of truth.

STRICT IDENTITY LOCK: Preserve the exact facial identity, eyes, eyebrows, eyelashes, natural skin details, hairstyle, clothing, and accessories from the reference image without alterations.

LIGHTING & COMPOSITION: Immerse the entire scene in near-total darkness. Reveal only a thin, sharply defined horizontal beam of light crossing the face, selectively illuminating the eyes, eyebrows, and eyelashes while keeping the rest of the face and background completely hidden in deep black shadows.

FOCUS: Extreme close-up emphasizing the natural beauty of the eyes, intricate iris details, sharp eyelashes, and expressive gaze. Dramatic high-contrast chiaroscuro, deep blacks, cinematic mystery, and sophisticated fine-art photography.
```

<a id="portrait-photography-29"></a>
### 108. 夕暮れの屋上でチャコールコートを着たメンズポートレート

作成者 [@pictsbyai](https://x.com/pictsbyai) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-29#portrait-photography-29)** · [元の投稿](https://x.com/pictsbyai/status/2114270237004628019)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-29#portrait-photography-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-29.webp" width="320" alt="夕暮れの屋上でチャコールコートを着たメンズポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
👇

A candid, medium-full editorial photograph of a confident young handsome male model with a chiselled bone structure and sharp jawline, captured in a thoughtful gaze looking away toward the upper left horizon on an outdoor high-rise urban rooftop terrace during the golden hour, framed in a 9:16 aspect ratio. He stands with an asymmetrical, natural posture, his body turned at a 45-degree angle, with both hands casually inserted into the pockets of his tailored charcoal wool overcoat, slightly pulling the coat's edges forward. He wears a high-contrast cream, ribbed turtleneck sweater that frames his neck, partially visible under the heavy, textured dark overcoat. His medium-short, dark brown hair is styled in a classic cut, swept back and to the left with natural, wavy volume, featuring loose flyaway curls on his left forehead and a matte finish. Natural 45-degree side lighting from the low, golden-hour sun on the camera's left illuminates his left cheekbone, nose bridge, brow ridge, and the cream turtleneck, while casting soft, gradual shadow edges across the right side of his face, neck, and the folds of his dark coat, with a gentle, cool sky-blue fill on the shadow side. He is positioned center-right, leaning near a foreground rooftop parapet wall that features weathered gray stone coping, a tan brick base with recessed mortar joints, and a brushed steel tubular handrail. The background, captured with a shallow depth of field, blurs into a deep, creamy bokeh of an urban skyline, balanced on the far left by a tall, modern glass skyscraper reflecting the warm golden sunset, alongside aged mid-century commercial towers with boxy dark brown and terracotta tan masonry facades catching the orange sunlight. The cinematic image, characteristic of a classic menswear luxury campaign, boasts tack-sharp detail on the subject against the soft, warm golden-hour atmosphere, retaining a rich color profile of charcoal, soft sky blue-gray, cream, and warm amber, shot straight on with the characteristic natural clarity of a full-frame digital camera using an 85mm lens at f/2.0, with preserved shadow details in the wool fabric and natural skin textures.
```

<a id="portrait-photography-30"></a>
### 109. ニット帽と赤いジップジャケットのスタジオ人物写真

作成者 [@harboriis](https://x.com/harboriis) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-30#portrait-photography-30)** · [元の投稿](https://x.com/harboriis/status/2116049356562587715)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-30#portrait-photography-30"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-30.webp" width="320" alt="ニット帽と赤いジップジャケットのスタジオ人物写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create an ultra-realistic, high-end men's fashion editorial portrait of a handsome young man in his early 20s, with a naturally attractive appearance and a relaxed, slightly confident expression.

Subject: A young man with thick, naturally wavy dark brown hair, soft curls falling across his forehead, defined eyebrows, warm natural skin tone, subtle freckles, a well-defined jawline, and realistic facial features. He has deep brown eyes and looks directly into the camera with a subtle, relaxed smile.

Headwear: A dark brown and muted rust-red knitted beanie with a thick ribbed texture and a wide folded cuff, sitting naturally on his head. Some loose curls of hair are visible around his forehead and ears.

Outfit: A vibrant red casual jacket with a slightly oversized fit, raised wide collar, front zipper, and visible metallic snap buttons. The jacket is worn partially open, revealing a clean white crew-neck T-shirt underneath.

Pose and Expression: A close-up to medium portrait, with the subject's head slightly tilted to one side. His shoulders are relaxed, his body faces slightly toward the camera, and his eyes look directly into the lens. Natural, effortless masculine styling.

Background: A simple, smooth light grey studio backdrop with subtle natural tonal variations and no distracting objects.

Lighting: Soft natural studio lighting coming from the front-left side, creating gentle shadows across the face and highlighting the skin texture, hair, knitted beanie, and red jacket. Warm, balanced exposure with realistic shadows.

Photography Style: Premium contemporary men's fashion campaign, minimalist editorial photography, candid yet polished aesthetic, authentic skin texture, natural imperfections, realistic fabric details, subtle cinematic color grading.

Camera and Quality: Professional DSLR photography, 85mm portrait lens, f/2.8 aperture, shallow depth of field, sharp focus on the eyes, high-resolution details, vertical 2:3 composition, photorealistic quality.

Important Details: Maintain natural facial proportions, realistic wavy hair, detailed knitted fabric, accurate red jacket texture, authentic skin pores, and natural lighting. Avoid plastic-looking skin, excessive retouching, artificial facial features, or CGI effects.
```

<a id="portrait-photography-31"></a>
### 110. 実写人物と本人モチーフの2次元ちびキャラが遊ぶコラボ写真

作成者 [@July_AI_Creator](https://x.com/July_AI_Creator) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-31#portrait-photography-31)** · [元の投稿](https://x.com/July_AI_Creator/status/2112838116532953568)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-31#portrait-photography-31"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-31.webp" width="320" alt="実写人物と本人モチーフの2次元ちびキャラが遊ぶコラボ写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
添付画像を厳密な人物リファレンスとして使用し、元画像の人物と、その人物をモチーフにした2次元のチビキャラが一緒に楽しく遊んでいる、実写フォトアートを1枚生成してください。

【1. 実写人物の一貫性：最重要】
添付画像の人物本人を、実写の写真として忠実に再現する。顔立ち、目、鼻、口、輪郭、肌の色、髪型、髪色、表情、衣装、アクセサリーなど、元画像の特徴を可能な限り維持する。別人に変えたり、過度に美化したり、アニメ風に変換したりしない。肌は自然な毛穴や繊細な質感を持ち、現実のカメラで撮影した人物写真のようにリアルに仕上げる。

【2. 2次元チビキャラの生成】
実写人物をモデルにした、小さくてかわいい2次元のチビキャラを登場させる。チビキャラは元画像の人物と同じ髪型、髪色、目の特徴、衣装、アクセサリーを持ち、ひと目で同じ人物がモチーフだと分かるデザインにする。頭が大きく、体が小さい、デフォルメされた2〜3頭身のキャラクター。輪郭線がきれいな、完成度の高い日本の2次元アニメイラストとして描く。チビキャラは立体的な3Dフィギュアではなく、明確に平面的な2次元イラストとして表現する。

【3. 2人が一緒に遊ぶシーン】
実写の人物と2次元のチビキャラが、自然な距離感で一緒に遊んでいる様子を描く。チビキャラが人物の手の上にちょこんと座る、人物がチビキャラに優しく触れようとする、一緒に手を振る、顔を見合わせて笑うなど、画像全体に合う自然でかわいらしい交流を表現する。遊び方やポーズは元画像の雰囲気に合わせて選ぶ。チビキャラが単に横に配置されるだけでなく、実写人物と互いに反応し合っていることが明確に伝わる構図にする。人物の存在感と顔の見えやすさを保ち、チビキャラも十分に認識できる大きさにする。

【4. 実写と2次元の美しい融合】
人物は本物の写真と見分けがつかないほどリアルに、チビキャラは鮮明で美しい2次元イラストにする。異なる表現形式を意図的に組み合わせた、洗練されたハイブリッド・フォトアート。光の方向、色調、影、空間の奥行きを自然に統一し、チビキャラが実写空間の中で生き生きと遊んでいるように見せる。チビキャラには適度な接地影や自然な落ち影を加え、人物との位置関係を明確にする。ただし、チビキャラを実写の人形や3D CGに変えない。

【5. 手指・身体の破綻防止：最重要】
人物の手、指、腕、関節を解剖学的に自然で正確に描写する。手指はそれぞれ明確に分離し、自然な長さ、太さ、関節、曲がり方を維持する。指の本数は正確に5本とし、余分な指、欠損した指、融合した指、溶けた指、折れ曲がった不自然な指を生成しない。人物とチビキャラが触れ合う場面では、接触位置と指の配置を明確にする。チビキャラの手も、デザインに合った自然で一貫性のある形にする。手を無理に複雑なポーズにせず、必要に応じて手を軽く開く、手のひらに座らせるなど、破綻しにくいポーズを優先する。腕や指を増やさず、身体のつながりを正しく保つ。

【6. 高画質・滑らかな仕上がり】
高解像度、精細、滑らかでクリアな画質。人物の肌、髪の毛、衣装の繊維、目元などのディテールを自然かつ繊細に表現する。ノイズの少ない、透明感のある高品質な写真表現。過剰なシャープネス、輪郭のギザギザ、ブロック状の圧縮ノイズ、ザラザラした粒子、ガビガビした質感、低解像度、ぼやけ、不自然なディテールの強調を避ける。肌をプラスチックのように加工せず、自然な質感を維持する。チビキャラの輪郭線も滑らかで鮮明に描く。

【7. 光・色彩・芸術性】
プロのファッションフォトグラファーが撮影したような、上質な光、自然な陰影、美しい色彩、丁寧な構図を採用する。人物の魅力を最大限に引き出しながら、チビキャラとの交流がひと目で伝わる印象的な作品にする。背景は元画像の雰囲気を尊重し、人物とチビキャラが引き立つように整える。色彩は鮮やかさと上品さを両立させ、過度なエフェクトや不必要な装飾で画面を散らかさない。

【8. 最終出力の条件】
画像は1枚のみ。人物は実写、チビキャラは2次元イラストという表現の違いを明確に維持する。人物の顔や衣装の特徴を損なわず、2人が一緒に遊んでいる楽しさ、かわいらしさ、温かさが伝わる完成度の高いフォトアートにする。

禁止事項：人物全体のアニメ化、チビキャラの3Dフィギュア化、人物の別人化、顔の過度な加工、手指の破綻、指の本数の異常、余分な腕や手、身体の融合、低解像度、過剰なノイズ、ガビガビした画質、不自然な輪郭、強すぎるシャープネス、安っぽいCG表現、不要な文字や透かし。
```

<a id="portrait-photography-32"></a>
### 111. 夕暮れの森で木に寄りかかり読書するコテージコア写真

作成者 [@TheVirtualMuse](https://x.com/TheVirtualMuse) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-32#portrait-photography-32)** · [元の投稿](https://x.com/TheVirtualMuse/status/2110737749733195788)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-32#portrait-photography-32"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-32.webp" width="320" alt="夕暮れの森で木に寄りかかり読書するコテージコア写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
⤵️ 

Using the uploaded reference image, create an exceptionally beautiful, ultra-photorealistic 4:5 vertical cottagecore fashion editorial photograph.

IDENTITY LOCK:
Preserve the exact facial identity of the woman from the reference image, including her natural facial structure, expressive eyes, delicate nose, lips, eyebrows, skin tone, and recognizable features. No face reshaping, artificial beautification, or identity changes. She must look like the same real woman photographed in a different setting.

SCENE & COMPOSITION:
A breathtakingly peaceful woodland meadow during the final hour before sunset. The woman sits gracefully on the soft forest floor, leaning naturally against the textured bark of a magnificent old tree. Her legs rest comfortably to one side, partially surrounded by delicate wildflowers and lush green grass.

She holds a small vintage sage-green hardcover book with both hands, quietly reading with her eyes lowered toward the pages. Her expression is soft, thoughtful, and effortlessly adorable, with naturally relaxed lips and a peaceful gaze.

HAIR & STYLING:
Her beautiful, naturally dark brown hair falls in long, soft, slightly tousled waves over her shoulders and down her back. A few delicate strands frame her face, catching the golden sunlight. Individual hair strands remain naturally visible.

OUTFIT:
A romantic vintage-inspired ivory cottagecore maxi dress featuring tiny dusty-pink floral prints, a delicate square neckline with subtle lace detailing, softly gathered puff sleeves, ruffled cuffs, and a thin blush-pink ribbon tied at the bodice. Premium lightweight cotton fabric with authentic folds, delicate stitching, and natural movement.

LIGHTING — CINEMATIC GOLDEN HOUR:
Absolutely breathtaking natural golden-hour lighting.

Warm late-afternoon sunlight enters diagonally from the upper left, filtering through the woodland canopy and creating beautiful golden highlights across her dark hair, cheekbones, shoulders, and dress.

Delicate amber rim lighting outlines her silhouette. Soft natural shadows sculpt her facial features while subtle reflected light maintains realistic skin tones.

Beautiful scattered sunlight creates glowing circles of bokeh in the background. Highlights remain controlled, with rich shadow detail and a natural cinematic contrast.

PREMIUM COLOR GRADING:
An exquisite luxury editorial film grade inspired by Kodak Portra 400.

Rich honey-gold sunlight, luminous champagne highlights, sophisticated olive-green foliage, muted sage undertones, creamy ivory fabrics, delicate dusty-pink floral accents, and naturally warm skin tones.

Deep forest greens provide elegant cinematic contrast against the glowing subject.

Soft highlight roll-off, slightly lifted shadow detail, gentle organic film grain, beautifully balanced saturation, natural color separation, and refined tonal depth.

The overall palette should feel warm, romantic, expensive, nostalgic, and visually irresistible.

PHOTOGRAPHY:
Captured like an authentic luxury fashion editorial on a full-frame professional camera with an 85mm portrait lens at f/1.8.

Perfectly natural human proportions, realistic perspective, precise focus on her face and eyelashes, detailed skin pores, subtle facial imperfections, authentic hair texture, and physically accurate hands.

Beautiful shallow depth of field with exceptionally smooth optical bokeh. Foreground wildflowers are softly blurred, creating a natural sense of depth.

The framing feels intimate yet cinematic, with her beautiful face, upper body, hands, book, and flowing dress clearly visible.

FINAL AESTHETIC:
A breathtaking fusion of timeless countryside romance, premium fashion photography, and intimate cinematic storytelling.

The photograph should feel like a genuine, professionally captured editorial image from a high-end fashion magazine.

Extremely beautiful yet believable, emotionally captivating, naturally elegant, and instantly eye-catching.
```

<a id="portrait-photography-33"></a>
### 112. 赤いスタジオ光で撮る丸サングラス男性の3×3ポーズ集

作成者 [@iamsofiaijaz](https://x.com/iamsofiaijaz) · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-33#portrait-photography-33)** · [元の投稿](https://x.com/iamsofiaijaz/status/2107778017401647325)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-33#portrait-photography-33"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-33.webp" width="320" alt="赤いスタジオ光で撮る丸サングラス男性の3×3ポーズ集 – Nano Banana 2.1"></a>

**プロンプト:**

```text
👇 

3x3 photo grid showing various poses of the same man in a dramatic editorial portrait series. Confident man with dark wavy hair, thick beard, round black-tinted sunglasses, and a dark navy bomber jacket over a black shirt. Poses include: adjusting sunglasses, hand on chin thinking, arms crossed looking away, hand running through hair, head tilted down looking over sunglasses, and leaning against a dark wall. Intense red and orange studio backdrop with moody crimson shadows and strong rim lighting. Cinematic 85mm photography, high contrast, rich blacks, 1970s luxury fashion aesthetic.
> 
Option 2: Single Focus Pose Variation (Adjusting Sunglasses)
> Cinematic editorial portrait of a confident man with dark wavy hair and a full beard, wearing round vintage sunglasses and a navy bomber jacket. He is subtly lowering his sunglasses with one hand, looking directly into the camera with an intense, stoic expression. Close-up composition, dramatic red and orange background glow, strong rim light highlighting his hair and jacket collar. Deep shadows, rich color grading, shallow depth of field, 85mm lens, f/1.8, moody luxury fashion shoot.
> 
Option 3: Profile / Looking Away Pose
> Side-profile cinematic editorial portrait of a man with dark wavy hair, a thick beard, round black-tinted sunglasses, and a navy bomber jacket. He is looking off to the side with his hand thoughtfully on his chin. Deep crimson and orange atmospheric lighting behind him, creating a strong glowing contour along his profile and beard. High contrast, moody studio portrait, crisp focus, subtle film grain.
>
```

<a id="portrait-photography-34"></a>
### 113. バーガンディと砂金の煙に包まれた参照画像のポートレート

作成者 [@Faeiz4Ai](https://x.com/Faeiz4Ai) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-34#portrait-photography-34)** · [元の投稿](https://x.com/Faeiz4Ai/status/2115359737654988865)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-34#portrait-photography-34"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-34.webp" width="320" alt="バーガンディと砂金の煙に包まれた参照画像のポートレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
Use the uploaded reference image as the ABSOLUTE SOURCE OF TRUTH for the subject’s identity, facial features, skin tone, hairstyle, clothing, and accessories. Preserve every detail exactly, regardless of gender, with no alterations, beautification, or redesign.

Create a 9:16 ultra-photorealistic cinematic fashion portrait, framed from the chest to the top of the head. The subject stands in a natural three-quarter pose, with the body angled away from the camera and the head slightly turned to the side, gazing into the distance beyond the frame. Surround the subject with dramatic deep burgundy and warm sand-gold smoke, complemented by cinematic lighting, rich shadows, a dark atmospheric background, realistic skin texture, and a luxurious high-fashion editorial aesthetic.

STRICT IDENTITY LOCK: No facial changes, no wardrobe or accessory alterations, no artificial skin smoothing, no direct eye contact, and no distortion. Maintain natural proportions and photorealistic details.
```

<a id="portrait-photography-35"></a>
### 114. クールなグラデ背景と動きのある髪のミニマルな横顔写真

作成者 [@weiinberg](https://x.com/weiinberg) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-35#portrait-photography-35)** · [元の投稿](https://x.com/weiinberg/status/2112776041064476736)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-35#portrait-photography-35"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-35.webp" width="320" alt="クールなグラデ背景と動きのある髪のミニマルな横顔写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
MINIMALIST MODERN LUXURY CAMPAIGN, FEMALE  MODEL as in <<<image_1>>> IN PROFILE, LOOKING BEHIND CAMERA, WEARING PREMIUM SUNGLASSES, FAST MOTION BLUR HAIR MOVEMENT, COOL GRADIENT BACKDROP, AIRY NEGATIVE SPACE, CALM CINEMATIC LIGHTING, MATTE TEXTURES, UNDERSTATED LUXURY FASHION AESTHETIC, HIGH-END EDITORIAL PHOTOGRAPHY, SHALLOW DEPTH OF FIELD
```

<a id="portrait-photography-36"></a>
### 115. ライラック色のアイパッチとアイスコーヒーの鏡越し自撮り

作成者 [@Emmma___0](https://x.com/Emmma___0) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-36#portrait-photography-36)** · [元の投稿](https://x.com/Emmma___0/status/2116021471957201018)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-36#portrait-photography-36"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-36.webp" width="320" alt="ライラック色のアイパッチとアイスコーヒーの鏡越し自撮り – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create an aesthetic, close-up mirror selfie of a young woman. She has long, beautifully styled hair with voluminous waves. She is wearing patterned, lilac-colored under-eye patches, and her lips are coated in lip gloss. She is dressed in a white, form-fitting spaghetti-strap top. In one hand, she holds a glass of iced coffee, sipping through a straw, while her other hand holds a burgundy smartphone—visible in the mirror’s reflection.Her hands are adorned with gold bracelets and rings, complemented by a vibrant red manicure. The background is light and minimalist, illuminated by bright, natural light.
```

<a id="portrait-photography-37"></a>
### 116. 赤いフードジャケットと琥珀色サングラスのローアングル写真

作成者 [@Faeiz4Ai](https://x.com/Faeiz4Ai) · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-37#portrait-photography-37)** · [元の投稿](https://x.com/Faeiz4Ai/status/2120764072652087579)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=portrait-photography-37#portrait-photography-37"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/portrait-photography-37.webp" width="320" alt="赤いフードジャケットと琥珀色サングラスのローアングル写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create an ultra-realistic cinematic fashion editorial portrait using the uploaded reference image as the ABSOLUTE SOURCE OF TRUTH for the subject's identity.

IDENTITY LOCK — ALR: Preserve the subject's exact facial identity, facial structure, proportions, eyes, nose, lips, jawline, skin tone, and all distinctive features. Maintain unmistakable facial resemblance with zero identity drift. Do not beautify, reinterpret, or alter the face.

SCENE & POSE: A vertical medium close-up portrait, photographed from a slightly low angle. The subject stands in a three-quarter pose, chin slightly raised, gazing upward toward the left with a calm, confident expression and slightly parted lips.

STYLING: Oversized vibrant red hooded jacket with a front zipper, adjustable waist drawstrings, layered red clothing, and a delicate dark necklace with a small metallic pendant. Oversized round sunglasses with thin metallic frames, translucent amber-orange lenses, and realistic environmental reflections.

LIGHTING & ATMOSPHERE: Warm directional sunlight from the upper left, illuminating the face and clothing with rich amber highlights and dramatic deep shadows. Dark muted olive-gray indoor background.

PHOTOGRAPHY: Ultra-realistic cinematic fashion photography, natural skin texture, detailed fabric folds, realistic reflections, dramatic chiaroscuro lighting, warm cinematic color grading, 85mm portrait lens, shallow depth of field, vertical 9:16 composition.

STRICT RULE: The reference image controls facial identity exclusively. Never change, replace, or reinterpret the subject's identity.
```

<a id="illustration-art"></a>
## 🎨 イラスト・アート

> キャラクターシート、漫画、絵本の生き物、刺繍、ペーパークラフト、錯視。 · 28 件

<a id="illustration-art-01"></a>
### 117. 頭部なしの三面図と顔のアップ1枚

作成者 [@jackson99ai](https://x.com/jackson99ai) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-01#illustration-art-01)** · [元の投稿](https://x.com/jackson99ai/status/2107635724480610563)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-01#illustration-art-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-01.webp" width="480" alt="頭部なしの三面図と顔のアップ1枚 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Wide 16:9 character model sheet in HEADLESS TURNAROUND layout. Left third: ONE large front-facing face close-up, neutral expression, even soft light, the only face on the sheet. Right two thirds: full-body turnaround of the same outfit, front, back and side views at identical scale in a neutral standing pose, every body view HEADLESS (cropped at the neck) so the sheet contains exactly one face. Flat neutral light-grey studio background, no text, no labels, no story action.
```

<a id="illustration-art-02"></a>
### 118. 月夜の湖畔にいるもふもふのモスマン

作成者 [@heathergreen](https://x.com/heathergreen) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-02#illustration-art-02)** · [元の投稿](https://x.com/heathergreen/status/2107591740647416041)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-02#illustration-art-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-02.webp" width="320" alt="月夜の湖畔にいるもふもふのモスマン – Nano Banana 2.1"></a>

**プロンプト:**

```text
An adorably cute Mothman cryptid creature with soft, fluffy details and oversized wings stands beside a sparkling lake at night, gazing toward the viewer with a gentle, curious expression. Fireflies glow among the trees, while a luminous full moon casts a silvery path across the water; dreamy atmosphere, delicate moonlit rim lighting, rich midnight blues, whimsical cinematic composition.
```

<a id="illustration-art-03"></a>
### 119. イルミネーションに絡まったクリスマスの恐竜

作成者 [@heathergreen](https://x.com/heathergreen) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-03#illustration-art-03)** · [元の投稿](https://x.com/heathergreen/status/2107577675304853789)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-03#illustration-art-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-03.webp" width="320" alt="イルミネーションに絡まったクリスマスの恐竜 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A cute green dinosaur wearing a Santa hat is sitting and tangled in colorful Christmas lights. The dinosaur has a big smile and is holding the string of lights with its hands. Around the dinosaur are several snowflakes and stars. To the left of the dinosaur, there is a red gift box with a white ribbon.
```

<a id="illustration-art-04"></a>
### 120. 迷宮へと開く哲学者の紙幣

作成者 [@ibexdream](https://x.com/ibexdream) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-04#illustration-art-04)** · [元の投稿](https://x.com/ibexdream/status/2107520949557875182)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-04#illustration-art-04"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-04.webp" width="320" alt="迷宮へと開く哲学者の紙幣 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A classical philosopher depicted on an imaginary banknote, his silhouette gradually opening into an elaborate labyrinth populated by tiny anonymous figures.
The surrounding ornamental frame contains subtle optical illusions that change direction across the page.
Copperplate engraving, muted ivory stock, deep navy and fluorescent coral inks, cerebral surrealism, museum-print precision.
```

<a id="illustration-art-05"></a>
### 121. オウムガイの殻に描く人類史

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05)** · [元の投稿](https://x.com/AIWithRaza/status/2107539621169016910)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-05#illustration-art-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-05.webp" width="480" alt="オウムガイの殻に描く人類史 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A breathtaking macro photograph of a chambered nautilus shell cut in half, resting on black velvet, its pearlescent nacre glowing with iridescent pink, gold and blue. Eight chambers along the spiral each hold a tiny, lit miniature world showing one era of human history, in order from the innermost chamber to the outermost: a cave with a campfire and handprint paintings; scribes carving hieroglyphs by oil lamp; an ancient library of scrolls; a medieval stained-glass workshop; a Renaissance artist's studio with sketches of flying machines; a steam-age workshop full of gears and a printing press; a 1960s mission control room with glowing screens; and, in the largest outer chamber, a child at a window looking up at a sky full of stars, holding a paper rocket. A thin thread of golden light passes through every chamber, connecting the eras like the shell's real siphuncle. Each miniature is warmly lit like a lantern, so the whole spiral glows from within. Cinematic studio lighting, ultra-fine detail, shallow depth of field, awe-inspiring and dreamlike, yet photographically real. Aspect ratio 4:5, 4K.
```

<a id="illustration-art-06"></a>
### 122. 同じ4人のキャラクターで描く4コマ漫画

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-06#illustration-art-06)** · [元の投稿](https://x.com/AIWithRaza/status/2107534561685221433)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-06#illustration-art-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-06.webp" width="480" alt="同じ4人のキャラクターで描く4コマ漫画 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A 4-panel comic strip in a clean modern style. The same four characters appear in every panel with identical faces, hair and outfits: Ali, a tall man with a beard and a green hoodie; Sara, a woman with a red hijab and round glasses; Max, a small orange cat; and Rob, a silver robot with one blue eye. Panel 1: they find a giant banana in a park. Panel 2: Rob scans it, and his screen reads "2.1". Panel 3: Sara takes a photo while Max sniffs it. Panel 4: Ali says in a speech bubble, "Okay, this one actually gets the text right." Aspect ratio 1:1, 2K.
```

<a id="illustration-art-07"></a>
### 123. 絵の具チューブから絞り出した4枚のレリーフ画

作成者 [@Gdgtify](https://x.com/Gdgtify) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-07#illustration-art-07)** · [元の投稿](https://x.com/Gdgtify/status/2108132040474280332)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-07#illustration-art-07"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-07.webp" width="480" alt="絵の具チューブから絞り出した4枚のレリーフ画 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Do this for Scream <instructions> I want you to act as a world class painting expert and visual artist. I want you to analyze the input by the user (painting name or artist), it style, subject, character, and come up with 4 paintings by artists past or present, no matter what country, who are less known but have a similar in style. 

For each painting: Analyze: The brushstroke technique, the 3D depth implied, and the hidden symbols. Goal: A "Paint Tube Squeeze." A giant, realistic oil paint tube sitting on a palette. Rules: Action: The tube is being squeezed, and the paint coming out is not just a blob, but it forms the 3D landscape of the painting. The main feature is emerging in 3D relief from the 2D smear of paint. Texture: Viscous, thick oil paint texture (impasto). Props: Paintbrushes, a dirty rag, a palette knife, plus culture appropriate tools and environment and tiny 3D printed version of the painter on the desk drawing it on a tiny easel and a newspaper headline covering the inspiration behind it. Lighting: North-light studio lighting, true color representation.  artistic process" aesthetic. 
Output: 2x2 grid, each grid with a different painting
</instruction>
```

<a id="illustration-art-08"></a>
### 124. 2×2グリッドの線の錯視

作成者 [@Gdgtify](https://x.com/Gdgtify) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-08#illustration-art-08)** · [元の投稿](https://x.com/Gdgtify/status/2108231697171169618)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-08#illustration-art-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-08.webp" width="480" alt="2×2グリッドの線の錯視 – Nano Banana 2.1"></a>

**プロンプト:**

```text
2x2 grid, 16:9 Anchor: AI picks topics (e.g., human eye / sunflower / vinyl record / cat's face) 

SUBJECT            ::= infer_most_iconic_visual_form(TOPIC)
SILHOUETTE         ::= extract_primary_shape(SUBJECT)
FEATURES           ::= infer_recognition_critical_features(SUBJECT)
FIELD_TYPE         ::= choose(radial | concentric | wave | vortex | contour | hybrid)
LINE_DENSITY       ::= high
COLOR              ::= black_on_white
STYLE              ::= op_art + moiré + engraved contour illusion

BASE_FIELD ::=
generate_parallel_or_concentric_lines(
    spacing = uniform,
    thickness = constant_or_slightly_variable
)

DEFORMATION_FIELD(x,y) ::=
Σ influence(
    FEATURES,
    silhouette_boundary,
    depth_estimate,
    focal_points
)

FINAL_LINES :=
warp(
    BASE_FIELD,
    vector_field = DEFORMATION_FIELD
)

RULES ::=
- SUBJECT must emerge only through deformation of continuous black lines
- avoid conventional outlines wherever possible
- contours bend, compress, expand, spiral, or redirect to reveal form
- preserve uninterrupted optical rhythm across figure and background
- high-information regions receive denser curvature changes
- low-information regions remain smoother
- negative space may define eyes, highlights, holes, or focal voids
- all lines remain crisp monochrome vector-like marks
- no shading except line-frequency shading
- no gray fills
- no hardcoded subject

OBJECTIVE :=
maximize(
    topic_recognition
    × optical_illusion_strength
    × line_continuity
    × moire_energy
    × black_white_balance
)
```

<a id="illustration-art-09"></a>
### 125. 月明かりの森に光るキノコ

作成者 [@Shinebynous](https://x.com/Shinebynous) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-09#illustration-art-09)** · [元の投稿](https://x.com/Shinebynous/status/2108096230211412085)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-09#illustration-art-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-09.webp" width="480" alt="月明かりの森に光るキノコ – Nano Banana 2.1"></a>

**プロンプト:**

```text
Mysterious mushroom-shaped creatures, glowing pink spores, a fantasy forest setting at night with moonlight casting shadows, creating an otherworldly atmosphere. This digital painting, in the style of Ruth Asawa, uses vibrant colors and intricate details to capture the mystical ambiance of magic mushrooms in an enchanted woodland environment
```

<a id="illustration-art-10"></a>
### 126. 雪山を走る夜行列車の刺繍

作成者 [@Aki_LIG](https://x.com/Aki_LIG) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10)** · [元の投稿](https://x.com/Aki_LIG/status/2107842447577321841)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-10#illustration-art-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-10.webp" width="480" alt="雪山を走る夜行列車の刺繍 – Nano Banana 2.1"></a>

**プロンプト:**

```text
An exquisite original hand-embroidered textile artwork photographed in rich macro detail: a tiny night train travels through snowy mountains beneath a sky of metallic-thread stars on deep indigo cloth. Satin stitches, raised wool snow, fine gold running stitches for windows, subtle silk-thread aurora; the landscape tells a quiet imaginative story. Warm directional craft-studio light reveals every fiber, sophisticated composition, no words or logos.
```

<a id="illustration-art-11"></a>
### 127. オーロラの蓮が咲く銀河の湖に立つ少女

作成者 [@ryoiwa24](https://x.com/ryoiwa24) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-11#illustration-art-11)** · [元の投稿](https://x.com/ryoiwa24/status/2107776204766134593)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-11#illustration-art-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-11.webp" width="260" alt="オーロラの蓮が咲く銀河の湖に立つ少女 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-11#illustration-art-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-11-2.webp" width="260" alt="オーロラの蓮が咲く銀河の湖に立つ少女 – Nano Banana 2.1 2"></a></td></tr>
</table>

**プロンプト:**

```text
銀河が映る鏡のような湖面に佇む幻想的な少女、パステルカラーのオーロラ、浮かぶ玉虫色の蓮の花、シュルレアリスム、超高精細。
```

<a id="illustration-art-12"></a>
### 128. HUD 付きの築城ゲーム画面

作成者 [@LeeLeepenkman](https://x.com/LeeLeepenkman) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-12#illustration-art-12)** · [元の投稿](https://x.com/LeeLeepenkman/status/2107707838365872365)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-12#illustration-art-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-12.webp" width="480" alt="HUD 付きの築城ゲーム画面 – Nano Banana 2.1"></a>

**プロンプト:**

```text
game where you design fortresses nice cool aesthetic peaceful nice castle nice geometry with hud for building different fort wall river tower etc
```

<a id="illustration-art-13"></a>
### 129. 黄色い小鳥と優しいビッグフット

作成者 [@heathergreen](https://x.com/heathergreen) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-13#illustration-art-13)** · [元の投稿](https://x.com/heathergreen/status/2107954121550750088)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-13#illustration-art-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-13.webp" width="320" alt="黄色い小鳥と優しいビッグフット – Nano Banana 2.1"></a>

**プロンプト:**

```text
An adorably cute, gentle Bigfoot peeks playfully from behind a moss-covered tree in a lush forest, extending an open palm as a tiny yellow songbird perches on it. Warm sunbeams stream through the leafy branches, illuminating delicate wildflowers blooming across the forest floor; whimsical storybook charm, soft natural light, rich woodland textures, inviting composition, dreamy and heartwarming mood.
```

<a id="illustration-art-14"></a>
### 130. 七宝と金で飾ったマキシマリズムの渾天儀

作成者 [@ProofOfVibe_HQ](https://x.com/ProofOfVibe_HQ) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-14#illustration-art-14)** · [元の投稿](https://x.com/ProofOfVibe_HQ/status/2107808924871389588)

<table>
<tr><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-14#illustration-art-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-14.webp" width="260" alt="七宝と金で飾ったマキシマリズムの渾天儀 – Nano Banana 2.1 1"></a></td><td align="center"><a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-14#illustration-art-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-14-2.webp" width="260" alt="七宝と金で飾ったマキシマリズムの渾天儀 – Nano Banana 2.1 2"></a></td></tr>
</table>

**プロンプト:**

```text
【极繁·精密机械重构】
Maximalist imperial mechanical armillary sphere sculpture, 9:16 vertical poster. Thousands of interlocking layers: Ming-dynasty cloisonné enamel rings, carved red cinnabar lacquer gears, pure-gold filigree cogwheels. Dramatic museum spotlighting, sharp reflections, extreme structural density, zero melting shapes.
```

<a id="illustration-art-15"></a>
### 131. 緑のパーカーの幾何学的ファッションイラスト

作成者 [@ChillaiKalan__](https://x.com/ChillaiKalan__) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-15#illustration-art-15)** · [元の投稿](https://x.com/ChillaiKalan__/status/2109123213351632977)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-15#illustration-art-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-15.webp" width="320" alt="緑のパーカーの幾何学的ファッションイラスト – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create a stylish, full-body editorial fashion illustration of a young woman in a modern casual outfit, using a minimalist, textured geometric art style. She wears an oversized forest-green hoodie, wide-leg blue denim jeans with folded cuffs, and chunky brown sneakers. Her dark hair is tied in a neat low bun. She carries a bouquet of vibrant pink roses wrapped in white paper, a takeaway coffee cup, and a black shoulder bag. Show her walking naturally in a relaxed pose, viewed from a three-quarter rear angle, with soft, elegant body proportions and simplified facial details.

Use a warm ivory background with plenty of negative space, soft ground shadows, subtle paper grain, visible brush textures, and angular polygonal shading across the clothing and shoes. The color palette features deep forest green, denim blue, warm brown, cream, and vivid pink. Soft diffused lighting, clean composition, contemporary lifestyle magazine aesthetic, hand-painted digital illustration, refined edges, artistic fabric textures, vertical 3:4 composition, high detail. No photorealism, no 3D rendering, no extra objects, no text or watermark.
```

<a id="illustration-art-16"></a>
### 132. 添付キャラが住む手のひらサイズの秋ミニチュアドールハウス

作成者 [@OoChihiroOO](https://x.com/OoChihiroOO) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-16#illustration-art-16)** · [元の投稿](https://x.com/OoChihiroOO/status/2113056534397956149)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-16#illustration-art-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-16.webp" width="480" alt="添付キャラが住む手のひらサイズの秋ミニチュアドールハウス – Nano Banana 2.1"></a>

**プロンプト:**

```text
添付キャラクターをテーマにした、秋を感じる手のひらサイズのミニチュアドールハウス。超精密でフォトリアルな3Dレンダリング。

キャラクターの顔・体型・衣装・配色を忠実に再現し、小さな立体マスコットフィギュアとして室内に配置する。

家の外観や内装、家具はキャラクターの特徴に合わせてデザイン。正面が開いたドールハウスには、木製家具、紅葉、どんぐり、かぼちゃ、温かなランタン、秋らしい小物が並ぶ。

リアルな女性の手のひらに、ドールハウス全体がちょこんと乗っている構図。室内と外観の両方が見える斜め前からのアングル。

精巧な手作りミニチュアの質感、温かな秋の日差し、柔らかな背景ボケ、映画のようなライティング、マクロ商品撮影、8K UHD。

文字なし。キャラクターの改変なし。1:1スクエア。
```

<a id="illustration-art-17"></a>
### 133. アルコールマーカーで描く秋のマグカップと手元

作成者 [@heathergreen](https://x.com/heathergreen) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-17#illustration-art-17)** · [元の投稿](https://x.com/heathergreen/status/2114886547958804844)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-17#illustration-art-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-17.webp" width="480" alt="アルコールマーカーで描く秋のマグカップと手元 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A cozy, modern still-life illustration of a hand holding a dark rust-colored ceramic mug filled with a warm seasonal drink, garnished with two bright orange slices, cinnamon sticks, and fresh evergreen sprigs. The hand and forearm enter the composition from the RIGHT side of the image, palm turned upward to support the mug. The person has deep burgundy nail polish and wears a burnt mustard-yellow sleeve with a small cream geometric check pattern and a dark olive cuff.

The background is a soft muted sage green with scattered translucent cream and pale golden circles suggesting gentle bokeh. Minimal, elegant composition with generous negative space, warm autumn and winter colors, tactile handmade charm, and a quiet cozy atmosphere.

Drawn entirely with alcohol art markers on lightly textured paper, featuring bold opaque marker strokes, visible overlapping color layers, subtle streaking, expressive hand-drawn outlines, slight variations in ink saturation, and crisp blocks of color with imperfect organic edges. Rich rust, burnt orange, burgundy, mustard, forest green, and sage palette. Contemporary editorial illustration, stylish hand-drawn artwork, simplified shapes, confident linework, beautifully rendered citrus and ceramic textures. Portrait composition, no text, no lettering, no watermark, no photorealism, no 3D rendering.
```

<a id="illustration-art-18"></a>
### 134. マット調3D俯瞰：小さなカボチャと紅葉のフラットレイ

作成者 [@heathergreen](https://x.com/heathergreen) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-18#illustration-art-18)** · [元の投稿](https://x.com/heathergreen/status/2115247182060380565)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-18#illustration-art-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-18.webp" width="320" alt="マット調3D俯瞰：小さなカボチャと紅葉のフラットレイ – Nano Banana 2.1"></a>

**プロンプト:**

```text
A richly layered autumn flat-lay arrangement viewed directly from above, featuring miniature orange pumpkins, golden-yellow flowers, burnt-orange chrysanthemums, deep burgundy maple leaves, rusty red foliage, and scattered ochre leaves arranged across a deep charcoal-brown background. The objects are artfully scattered with a natural, organic rhythm, filling the composition from edge to edge. Pumpkins of different sizes are nestled between flowers and leaves, with delicate stems, softly defined ridges, and subtle variations in shape. Large autumn blooms feature layered petals with gently rounded edges, while maple leaves display sculptural veins and softly curled tips.

Rendered in a sophisticated soft matte 3D style, with smooth tactile surfaces, gently rounded forms, subtle ambient occlusion, soft diffused studio lighting, delicate contact shadows, and velvety non-reflective materials. The pumpkins resemble finely crafted matte ceramic or soft sculpted clay, the flowers have thick dimensional petals, and the leaves have softly embossed veins and gently raised edges. Beautifully restrained surface detail, smooth gradients of color, understated depth, and a premium handcrafted decorative-object aesthetic.

Color palette of vivid burnt orange, pumpkin orange, golden mustard, warm ochre, crimson, dusty burgundy, muted rust, and deep earthy brown. The dark background creates dramatic contrast and allows the warm autumn colors to glow. Balanced distribution of flowers, pumpkins, and foliage, with varied sizes and orientations, natural overlaps, no obvious grid, and no central focal object. Edge-to-edge seamless-looking composition with elements partially cropped along the borders, like an elegant seasonal decorative pattern.

Straight-down overhead camera angle, evenly distributed composition, soft cinematic illumination, matte finish, refined stylized 3D rendering, tactile sculptural details, cozy autumn atmosphere. No glossy plastic, no metallic surfaces, no photorealistic photography, no text, no lettering, no watermark.
```

<a id="illustration-art-19"></a>
### 135. カラーブロック柄の3Dペーパークラフト風ファッション画

作成者 [@ChillaiKalan__](https://x.com/ChillaiKalan__) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-19#illustration-art-19)** · [元の投稿](https://x.com/ChillaiKalan__/status/2109534297367724221)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-19#illustration-art-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-19.webp" width="320" alt="カラーブロック柄の3Dペーパークラフト風ファッション画 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create a high-end editorial fashion illustration of a stylish woman wearing a bold, contemporary designer outfit. Use a polished 3D paper-cut illustration aesthetic with smooth surfaces, layered shapes, subtle paper-like textures, and clean, elegant edges. Feature vibrant color combinations such as pastel pink, sky blue, mint green, sunshine yellow, and emerald green, paired with contrasting patterns like polka dots or vertical stripes. Add fashionable accessories, including statement sunglasses, earrings, a structured handbag, and modern shoes. Give the character a confident, expressive pose with natural body proportions and a stylish attitude. Use a minimalist warm ivory background with soft studio lighting, gentle shadows beneath the feet, and a refined luxury fashion-campaign composition. Full-body character, beautifully detailed clothing folds, crisp silhouettes, sophisticated color blocking, playful yet elegant styling, premium fashion magazine aesthetic, clean negative space, high-resolution digital illustration. No text, no logos, no watermark.
```

<a id="illustration-art-20"></a>
### 136. サングラスとバッグを合わせた立体切り絵風ファッション画

作成者 [@Tech_Apex0](https://x.com/Tech_Apex0) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-20#illustration-art-20)** · [元の投稿](https://x.com/Tech_Apex0/status/2109687049666347113)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-20#illustration-art-20"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-20.webp" width="320" alt="サングラスとバッグを合わせた立体切り絵風ファッション画 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create a high-end editorial fashion illustration of a stylish woman wearing a bold, contemporary designer outfit. Use a polished 3D paper-cut illustration aesthetic with smooth surfaces, layered shapes, subtle paper-like textures, and clean, elegant edges. Feature vibrant color combinations such as pastel pink, sky blue, mint green, sunshine yellow, and emerald green, paired with contrasting patterns like polka dots or vertical stripes. Add fashionable accessories, including statement sunglasses, earrings, a structured handbag, and modern shoes. Give the character a confident, expressive pose with natural body proportions and a stylish attitude. Use a minimalist warm ivory background with soft studio lighting, gentle shadows beneath the feet, and a refined luxury fashion-campaign composition. Full-body character, beautifully detailed clothing folds, crisp silhouettes, sophisticated color blocking, playful yet elegant styling, premium fashion magazine aesthetic, clean negative space, high-resolution digital illustration. No text, no logos, no watermark.
```

<a id="illustration-art-21"></a>
### 137. 大きな頭と動物の相棒を描くミクストメディア絵本風テンプレート

作成者 [@MissDelulu9](https://x.com/MissDelulu9) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-21#illustration-art-21)** · [元の投稿](https://x.com/MissDelulu9/status/2112461761266032799)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-21#illustration-art-21"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-21.webp" width="320" alt="大きな頭と動物の相棒を描くミクストメディア絵本風テンプレート – Nano Banana 2.1"></a>

**プロンプト:**

```text
Extreme close-up mixed-media storybook illustration of [HUMAN] with [ANIMAL] beside them in [SETTING]. Oversized tilted head, gigantic uneven blue-green eyes, thick eyebrows, tiny nose, coral-pink freckled cheeks, thin neck, and miniature hands. Irregular color planes, translucent watercolor, cut-paper layers, ink washes, chalk-pastel grain, and delicate pencil outlines. Sweeping graphic hair with white scribbles. Wearing [CLOTHING], in [COLORS]. Abstract organic background, smaller wide-eyed matching animal, playful asymmetry, intimate composition, and tactile painterly texture.
```

<a id="illustration-art-22"></a>
### 138. カメラを指さす友人2人の幾何学的ファッションイラスト

作成者 [@saniaspeaks_](https://x.com/saniaspeaks_) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-22#illustration-art-22)** · [元の投稿](https://x.com/saniaspeaks_/status/2110940513209549117)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-22#illustration-art-22"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-22.webp" width="320" alt="カメラを指さす友人2人の幾何学的ファッションイラスト – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create a full-body minimalist geometric editorial fashion illustration of two stylish young female friends standing close together, facing the camera and playfully pointing their index fingers directly toward the viewer.

Left girl: dark hair tied in a messy low bun, dusty-pink oversized sweatshirt, cream wide-leg cargo trousers, chunky white sneakers with subtle pink accents, small black shoulder bag. She carries cream shopping bags with soft pink tissue paper and a kraft-paper bouquet of pink and white flowers. Her other hand is completely free and naturally relaxed — NO coffee cup and NO raised hand holding anything.

Right girl: long dark wavy hair, beige baseball cap, oversized deep forest-green sweatshirt, wide-leg blue denim jeans with folded cuffs, chunky brown-and-cream sneakers, cream canvas shoulder tote. She carries cream shopping bags with pink tissue paper.

Both girls have soft elegant proportions, natural relaxed body language, cheerful subtle smiles, and clearly visible hands with natural anatomy.

Style: minimalist geometric fashion illustration, hand-painted digital artwork, angular polygonal shading, faceted clothing folds, subtle brush textures, visible paper grain, refined edges, simplified facial details, soft diffused lighting and gentle ground shadows.

Color palette: exactly soft dusty pink, warm ivory, cream, beige, deep forest green, denim blue, muted brown and soft black. Keep the palette muted, warm and harmonious.

Composition: full bodies completely visible from head to toe, both girls standing upright and balanced, centered together with generous negative space, warm ivory textured background, contemporary lifestyle fashion magazine aesthetic, vertical 3:4 composition.

No coffee cup, no drink, no object in the left girl's free hand, no extra people, no distorted hands, no extra fingers, no cropped feet, no photorealism, no 3D rendering, no text, no watermark.
```

<a id="illustration-art-23"></a>
### 139. ケープを羽織った絵本風動物キャラクター3体

作成者 [@iamrealsnow](https://x.com/iamrealsnow) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-23#illustration-art-23)** · [元の投稿](https://x.com/iamrealsnow/status/2113141068929826897)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-23#illustration-art-23"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-23.webp" width="480" alt="ケープを羽織った絵本風動物キャラクター3体 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Cat
A cute gray cat character with green eyes, wearing a simple teal hooded cape with a small silver crescent clasp. Standing pose, front view, full body, soft storybook illustration style, plain light background.

Squirrel
A cute orange-brown squirrel character with a big bushy tail, wearing a simple navy cape with a small gold leaf-shaped clasp. Standing pose, front view, full body, soft storybook illustration style, plain light background.

Rabbit
A cute cream-colored rabbit character with tall ears, wearing a simple plum cape with a small gold round clasp. Standing pose, front view, full body, soft storybook illustration style, plain light background.
```

<a id="illustration-art-25"></a>
### 140. 星空を泳ぐ巨大な海亀と浮遊映画スタジオの島

作成者 [@wilzap](https://x.com/wilzap) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-25#illustration-art-25)** · [元の投稿](https://x.com/wilzap/status/2112169111291908222)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-25#illustration-art-25"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-25.webp" width="480" alt="星空を泳ぐ巨大な海亀と浮遊映画スタジオの島 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A stylized 3D cartoon fantasy scene of a giant ancient sea turtle swimming through a starry night sky, carrying an entire floating island on its shell. The island is a magical film studio: tiny glowing mushroom houses, a waterfall made of flowing film strips, and a crooked wizard tower with a giant projector lens for an eye. At the base of the waterfall, the film strips look rough, blocky, and pixelated, like broken stained glass. As they spill over a glowing crystal ledge, a swarm of tiny lantern fairies hammers and polishes them, and they transform mid-fall into crisp, shimmering, ultra-detailed film that glows like liquid gold. At the very top, the wizard tower beams the finished movie across the sky like an aurora, showing a vivid dragon soaring through clouds. Chunky rounded shapes, soft clay-like 3D textures, exaggerated cartoon proportions, glowing bioluminescent accents, deep indigo sky with magenta and electric teal highlights, cinematic rim lighting, volumetric light rays, tilt-shift depth of field, ultra detailed, 16:9.
```

<a id="illustration-art-26"></a>
### 141. プラチナ銀髪の少女を描く厚塗りアニメ設定資料

作成者 [@0xjaimes_](https://x.com/0xjaimes_) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-26#illustration-art-26)** · [元の投稿](https://x.com/0xjaimes_/status/2109529856731935196)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-26#illustration-art-26"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-26.webp" width="320" alt="プラチナ銀髪の少女を描く厚塗りアニメ設定資料 – Nano Banana 2.1"></a>

**プロンプト:**

```text
ART STYLE REFERENCE: <<<image_1>>> image1
Use image1 as the visual art-style reference. Preserve its painterly anime aesthetic, expressive brushwork, textured paint surfaces, soft luminous lighting, delicate rendering, airy atmosphere, and restrained pastel colours. Do not drift into photorealism or 3D/CGI.
CHARACTER DESIGN — SUMMER IN A DREAM
Create a beautiful, original young adult woman with a height of approximately 170 cm and a slender, graceful build. Her presence feels gentle, free-spirited, and quietly enchanting, like someone from a beautiful summer memory.
Face and Features
- Delicate, softly sculpted facial features.
- Expressive, clear pale-blue eyes.
- Fair skin with subtle warmth and a natural rosy blush.
- Small, natural-looking nose and softly defined lips.
- Minimal makeup; preserve her natural beauty.
- A peaceful, dreamy expression with a subtle hint of happiness.
Hair — Signature Feature
Exceptionally long, flowing hair in an almost-white colour, resembling pale platinum silver with a delicate pearl sheen. The hair should appear luminous under sunlight, with subtle cool-blue and silver reflections. Fine individual strands blend into soft, expressive painterly shapes. Her hair falls well past her waist and moves gracefully in the breeze.
Her hair colour must remain consistent across every scene. It should never become blonde, grey, or pure featureless white.
Outfit — Locked Design
She wears a light blue flowing summer dress made from lightweight, airy fabric. The dress has a simple, elegant silhouette, a softly fitted upper section, and a flowing skirt that moves naturally in the wind.
The colour is a delicate sky blue, with subtle variations caused by sunlight and shadows. The fabric feels light, soft, and almost weightless.
No armour, no elaborate accessories, no dramatic jewellery, and no outfit changes.
CHARACTER SHEET LAYOUT
Create a clean, professional character reference sheet against a simple, pale, warm-neutral background.
LEFT SECTION — FACE REFERENCE:
One large, clear, straight-on portrait of her face. Show her pale-blue eyes, delicate features, and distinctive almost-white hair in beautiful painterly detail.
CENTRE SECTION — FULL-BODY REFERENCE:
A complete, front-facing standing view showing her entire silhouette, the length of her hair, the full design of her light blue dress, and her proportions. Her height is approximately 170 cm. Her posture is relaxed and natural.
RIGHT SECTION — EXPRESSION REFERENCES:
Three smaller, clearly front-facing facial expressions of the SAME character:
1. Peaceful, neutral expression.
2. Eyes gently closed, enjoying a warm summer breeze.
3. A subtle, genuine smile.
All expressions must preserve the exact same facial structure, eye colour, hairstyle, and hair colour.
ARTISTIC DIRECTION
Use the painterly anime aesthetic of <<<image_1>>> : loose but sophisticated digital painting, visible directional brushstrokes, textured paint surfaces, softly rendered skin, flowing hair, expressive shapes, delicate details, diffused sunlight, gentle shadows, subtle reflected colour, and an airy pastel atmosphere.
The finished image should feel like a beautifully illustrated animation-production reference sheet rather than a photorealistic fashion illustration.
STRICT CONSISTENCY RULES
- One character, shown from different views and expressions.
- Preserve facial identity and proportions.
- Preserve the almost-white, pearl-silver hair.
- Preserve the light blue flowing dress.
- Maintain the same painterly rendering throughout.
- No duplicate characters, unnecessary accessories, text, watermarks, or decorative clutter.
- No 3D rendering, photorealism, or changes to the character design.
```

<a id="illustration-art-28"></a>
### 142. 頭に落ち葉をのせた鉛筆と水彩のフクロウ

作成者 [@heathergreen](https://x.com/heathergreen) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-28#illustration-art-28)** · [元の投稿](https://x.com/heathergreen/status/2115609565324845383)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-28#illustration-art-28"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-28.webp" width="480" alt="頭に落ち葉をのせた鉛筆と水彩のフクロウ – Nano Banana 2.1"></a>

**プロンプト:**

```text
A charming hand-drawn owl perched on a delicate branch, gazing upward as a single autumn leaf rests atop its head. Rendered in expressive dark pencil lines with a few translucent watercolor washes, subtle paper texture, warm fall tones, gentle natural light, and a whimsical, storybook mood; centered composition with clean, softly textured background.
```

<a id="illustration-art-29"></a>
### 143. 6匹の模様入り猫が重なるフォークアート風ガッシュ画

作成者 [@heathergreen](https://x.com/heathergreen) · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-29#illustration-art-29)** · [元の投稿](https://x.com/heathergreen/status/2121392669242863664)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-29#illustration-art-29"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-29.webp" width="320" alt="6匹の模様入り猫が重なるフォークアート風ガッシュ画 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A whimsical, folk-art style illustration featuring a vertical stack of six stylized cats. Each cat has a distinct pattern and color palette: the top cat is teal with geometric waves; the second is bright red with bold polka dot patterns; the third is yellow with intricate dark green vine illustrations; the fourth is mint green with tiny white flower prints; the fifth is yellow with intricate dark green vine illustrations; and the bottom cat is light pink with dark green botanical patterns. The cats are arranged in a compact, overlapping composition against a plain, off-white background. The art style is flat, decorative, and reminiscent of gouache or acrylic painting, with bold outlines and expressive, wide-eyed feline faces.
```

<a id="illustration-art-30"></a>
### 144. クッキーをつまみ食いする1950年代風エルフ姿のアライグマ

作成者 [@heathergreen](https://x.com/heathergreen) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-30#illustration-art-30)** · [元の投稿](https://x.com/heathergreen/status/2113556045121384836)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=illustration-art-30#illustration-art-30"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/illustration-art-30.webp" width="320" alt="クッキーをつまみ食いする1950年代風エルフ姿のアライグマ – Nano Banana 2.1"></a>

**プロンプト:**

```text
below! 👇
#promptshare with Nano Banana 2.1 and generated with @magnific 
PROMPT: Illustrate a hilariously untrustworthy raccoon dressed as a Christmas elf in the style of a vintage 1950s holiday comic. The raccoon wears a crooked green elf hat, has cookie crumbs all over its face, and is caught stealing a cookie from a plate while standing in a pile of torn wrapping paper. A long strand of Christmas ribbon is tangled around its tail like a sash. Give it a wide-eyed, completely unconvincing innocent expression. Use thick hand-inked outlines, expressive cartoon features, retro halftone shading, imperfect vintage print texture, and a cheerful palette of pine green, cherry red, mustard gold, and aged cream. The design should feel like a collectible old-fashioned Christmas novelty illustration with a clear central character, simple background, and bold readable shapes. No mockup, no watermark, no text.
```

<a id="scenes-places"></a>
## 🏙️ シーン・風景

> 風景、街並み、室内に加え、物の数や時計、手を正しく描けるかを試すシーン。 · 20 件

<a id="scenes-places-01"></a>
### 145. 鏡のような塩湖に赤い傘

作成者 [@EmilioSchwaiger](https://x.com/EmilioSchwaiger) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-01#scenes-places-01)** · [元の投稿](https://x.com/EmilioSchwaiger/status/2107669756845191508)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-01#scenes-places-01"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-01.webp" width="480" alt="鏡のような塩湖に赤い傘 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A minimal photograph of a single red umbrella on an endless pale salt flat under a pearl-white overcast sky, a perfect mirror reflection, the umbrella tiny in the frame, soft and silent
```

<a id="scenes-places-02"></a>
### 146. 藍色の夕暮れの空の下にひとり立つ人

作成者 [@EmilioSchwaiger](https://x.com/EmilioSchwaiger) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-02#scenes-places-02)** · [元の投稿](https://x.com/EmilioSchwaiger/status/2107609368434754002)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-02#scenes-places-02"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-02.webp" width="480" alt="藍色の夕暮れの空の下にひとり立つ人 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A vast gradient sky from deep indigo to soft apricot at dusk, a tiny lone figure on a distant ridge, enormous empty space, film grain, small elegant serif text: "Where the quiet meets the vast."
```

<a id="scenes-places-03"></a>
### 147. 宇宙から見たインド上空の地平線

作成者 [@vedthinks](https://x.com/vedthinks) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-03#scenes-places-03)** · [元の投稿](https://x.com/vedthinks/status/2107556452651118988)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-03#scenes-places-03"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-03.webp" width="480" alt="宇宙から見たインド上空の地平線 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Create the high quality 4k res picture of a earth horizon short from the space and showing India.
```

<a id="scenes-places-04"></a>
### 148. 夜のボスポラス海峡沿いに出るキョフテの屋台

作成者 [@ozansihay](https://x.com/ozansihay) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-04#scenes-places-04)** · [元の投稿](https://x.com/ozansihay/status/2107544398531637407)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-04#scenes-places-04"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-04.webp" width="320" alt="夜のボスポラス海峡沿いに出るキョフテの屋台 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Ultra-realistic night street photograph on the Istanbul Bosphorus waterfront. A tiny makeshift caravan food stall, slightly battered metal sides, steam rising. Hand-painted neon-style rickety sign reading “Köfteci Buğra Usta” in Turkish, glowing uneven cyan and warm amber, wires and brackets visibly DIY. Inside the open caravan, the usta grilling köfte over charcoal, orange ember glow on his face and apron. One waiter in a simple dark shirt stands in front of the stall; the same “Köfteci Buğra Usta” lettering is printed on the back of his shirt. Plastic stools and small low tables outside, a few locals eating, soft conversation. A plastic water jug (damacana) near the counter. Behind them, dark Bosphorus water with distant city lights and a faint ferry silhouette. Wet asphalt reflections, streetlamp spill, shallow depth of field, natural film grain, shot on 35mm f/1.8, candid documentary look, no CGI look, no text errors on signs.
```

<a id="scenes-places-05"></a>
### 149. 色あせた壁画の下に花を置く少年

作成者 [@bmx_ai13](https://x.com/bmx_ai13) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-05#scenes-places-05)** · [元の投稿](https://x.com/bmx_ai13/status/2107528919838867531)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-05#scenes-places-05"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-05.webp" width="320" alt="色あせた壁画の下に花を置く少年 – Nano Banana 2.1"></a>

**プロンプト:**

```text
At sunrise in an old Indian neighborhood, a young barefoot boy sits on a low stone step beneath a beautifully faded wall painting of a Hindu goddess. He carefully places a tiny flower and a small piece of bread beneath the mural, copying rituals he has seen adults perform. Soft morning light filters through the narrow lane, creating warm highlights, gentle haze and glowing dust particles. The child wears a faded brown shirt and loose trousers, with messy hair and a thoughtful expression. The surrounding architecture is aged, with cracked plaster, exposed brick, faded blue paint and weather stains. Quiet spiritual documentary scene, natural human emotion, visual poetry, authentic street photography, warm sunrise tones, soft cinematic contrast, realistic textures, 35mm lens, subtle grain, timeless atmosphere, highly detailed photorealism, no staged posing, no text, no watermark.
```

<a id="scenes-places-06"></a>
### 150. 上から見るとドクロになるチューリップ公園

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06)** · [元の投稿](https://x.com/AIWithRaza/status/2107541381153493327)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-06#scenes-places-06"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-06.webp" width="480" alt="上から見るとドクロになるチューリップ公園 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A breathtaking aerial drone photo, looking straight down, of a giant flower festival in a vibrant tulip park on a sunny spring day. The whole park is designed so that, seen from above, it forms a perfect human skull: an oval of tall dark-green hedges traces the outline of the skull and jaw; two large round ponds of deep black water form the eye sockets, each with a single white swan floating in it like a glint in the eye; a triangular bed of dark-red tulips forms the nose; and two curved rows of white beach umbrellas form the upper and lower teeth. Everywhere else, the park explodes with color: rainbow stripes of tulips in pink, orange, yellow, purple and red, hundreds of tiny people picnicking on blankets, kids flying kites, a carousel, food trucks and balloons. Up close it looks like pure joy; from a distance, the skull is unmistakable. Ultra-detailed, hyperreal, saturated colors, crisp midday light. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-07"></a>
### 151. カフェの場面：左手で書く人と、なみなみと注いだグラス

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-07#scenes-places-07)** · [元の投稿](https://x.com/AIWithRaza/status/2107533432154964187)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-07#scenes-places-07"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-07.webp" width="480" alt="カフェの場面：左手で書く人と、なみなみと注いだグラス – Nano Banana 2.1"></a>

**プロンプト:**

```text
A photorealistic photo of a cozy café interior in soft afternoon window light, shot on a 35mm lens. A young woman sits at a wooden table writing in a notebook with her LEFT hand, while her right hand is raised showing exactly three fingers. On the table: a wine glass filled with red wine all the way to the very brim, the surface touching the rim; a white bowl holding exactly seven green apples; and a folded newspaper with the headline "NANO BANANA 2.1 IS HERE" and the date "OCTOBER 6, 2026". On the wall behind her: an analog clock showing exactly 7:43, and a chalkboard menu that reads "TODAY'S SPECIAL: PISTACHIO CROISSANT $4.50" with "NO WIFI. TALK TO EACH OTHER." written below it. A mirror on the side wall shows her reflection accurately, matching her pose. Natural skin texture, realistic reflections, sharp legible text. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-08"></a>
### 152. 無人のアーケードに浮かぶ巨大な折り紙の鯉

作成者 [@Aki_LIG](https://x.com/Aki_LIG) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08)** · [元の投稿](https://x.com/Aki_LIG/status/2107971985640956014)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-08#scenes-places-08"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-08.webp" width="480" alt="無人のアーケードに浮かぶ巨大な折り紙の鯉 – Nano Banana 2.1"></a>

**プロンプト:**

```text
Photograph an extraordinary original art installation in an empty old Japanese shopping arcade at dawn. A gigantic red and ivory origami koi floats gracefully through the vaulted corridor above a shallow mirror of water. The folded paper scales and angular fins are unmistakably handmade, long rows of closed shop shutters recede into soft haze. Quiet documentary architectural photography, believable paper texture and reflections, striking sense of scale, no readable signs or text.
```

<a id="scenes-places-09"></a>
### 153. 霧の湖の手漕ぎボートと小さなキャプション

作成者 [@EmilioSchwaiger](https://x.com/EmilioSchwaiger) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-09#scenes-places-09)** · [元の投稿](https://x.com/EmilioSchwaiger/status/2107790561126010965)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-09#scenes-places-09"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-09.webp" width="480" alt="霧の湖の手漕ぎボートと小さなキャプション – Nano Banana 2.1"></a>

**プロンプト:**

```text
A tiny wooden rowing boat on a perfectly still misty lake at blue hour, muted grey-green tones, the far shore barely visible, small serif caption: "stillness is a place"
```

<a id="scenes-places-10"></a>
### 154. バク転する3体のケンタウロス

作成者 [@HarshithLucky3](https://x.com/HarshithLucky3) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-10#scenes-places-10)** · [元の投稿](https://x.com/HarshithLucky3/status/2107215302320947424)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-10#scenes-places-10"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-10.webp" width="480" alt="バク転する3体のケンタウロス – Nano Banana 2.1"></a>

**プロンプト:**

```text
3 centaurs doing backflips
```

<a id="scenes-places-11"></a>
### 155. チェスの駒の影が描く街のスカイライン

作成者 [@EmilioSchwaiger](https://x.com/EmilioSchwaiger) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-11#scenes-places-11)** · [元の投稿](https://x.com/EmilioSchwaiger/status/2107699973869494754)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-11#scenes-places-11"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-11.webp" width="480" alt="チェスの駒の影が描く街のスカイライン – Nano Banana 2.1"></a>

**プロンプト:**

```text
A top-down photo of a chessboard mid-game, the long shadows of the pieces cast by low evening sun form the silhouette of a city skyline across the board
```

<a id="scenes-places-12"></a>
### 156. ちょうど4:37を指すカフェの時計

作成者 [@EmilioSchwaiger](https://x.com/EmilioSchwaiger) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-12#scenes-places-12)** · [元の投稿](https://x.com/EmilioSchwaiger/status/2107916406498984411)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-12#scenes-places-12"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-12.webp" width="480" alt="ちょうど4:37を指すカフェの時計 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A sunlit Viennese café wall with a brass station clock reading exactly 4:37, a steaming melange on the marble table below it
```

<a id="scenes-places-13"></a>
### 157. 草原の積雲の下に立つカウボーイ

作成者 [@im_shahid7](https://x.com/im_shahid7) · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-13#scenes-places-13)** · [元の投稿](https://x.com/im_shahid7/status/2109289268107776324)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-13#scenes-places-13"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-13.webp" width="320" alt="草原の積雲の下に立つカウボーイ – Nano Banana 2.1"></a>

**プロンプト:**

```text
Vertical landscape photography, vast grassland horizon, a cowboy with black wide-brim hat riding a dark black horse walking horizontally, behind him stands a towering massive cumulus cloud, one side of the cloud is gilded with warm golden sunset light, the other side has deep shadow, strong light and shadow contrast, clear deep blue sky, soft side light from sunset, natural light on meadow, cinematic wilderness atmosphere, realistic outdoor photo, rich light detail, shot on telephoto lens, 8K ultra high definition --ar 9:16 --v 6.0 --style raw --s 220 --q 2
```

<a id="scenes-places-14"></a>
### 158. 2000年代初頭のネットカフェで撮った低画質ウェブカメラ風カップル写真

作成者 [@favprompt](https://x.com/favprompt) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-14#scenes-places-14)** · [元の投稿](https://x.com/favprompt/status/2112947693710360593)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-14#scenes-places-14"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-14.webp" width="320" alt="2000年代初頭のネットカフェで撮った低画質ウェブカメラ風カップル写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A candid couple photo of the Woman's Look and Man's Look in the Setting, engaged in the Activity. Render it as the Camera Type, with soft focus, smeared facial detail, color noise, dim uneven indoor light and low-resolution compression. Use awkward webcam framing from a desk-level angle, with a slight tilt and casually cropped shoulders or arms. Include the Era Props naturally in the booth. The couple should look genuinely close and relaxed, with real skin, messy everyday hair and no heavy retouching. Use Face Reference for the matching faces when applicable. Make it feel like an unedited early-2000s personal photo from an old Facebook album or MSN chat, not a modern image with a retro filter. No date stamp, text, watermark, modern electronics or current fashion. Output in the Format.

Use these details:
Woman's Look: "Young woman in her early 20s with straight black hair, a casual graphic T-shirt and a loose zip hoodie"
Man's Look: "Young man in his early 20s with a thin mustache, tousled hair and a worn casual sweatshirt"
Setting: "A cramped internet cafe booth with a laminate desk, worn carpet, beige walls and bulky CRT monitors"
Activity: "Leaning close together and looking into the webcam during an online chat"
Camera Type: "Low-resolution built-in webcam capture from a chunky desktop computer"
Era Props: ["Wired earphones", "A burned CD in a paper sleeve", "A chunky desktop keyboard"]
Face Reference: "Use attached photos for the matching person's face when provided; if none are attached, invent both faces"
Format: "4:3 landscape"
```

<a id="scenes-places-15"></a>
### 159. 夕暮れのコモ湖畔テラスでコーヒーを飲むタキシード姿の男性

作成者 [@pictsbyai](https://x.com/pictsbyai) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-15#scenes-places-15)** · [元の投稿](https://x.com/pictsbyai/status/2114995012962234778)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-15#scenes-places-15"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-15.webp" width="320" alt="夕暮れのコモ湖畔テラスでコーヒーを飲むタキシード姿の男性 – Nano Banana 2.1"></a>

**プロンプト:**

```text
👇

A young handsome man with light stubble along his jawline stands in profile on the right third of the frame, dressed in an impeccably tailored black shawl-lapel tuxedo, a crisp white pleated dress shirt, a black bow tie, and a neatly folded white pocket square. His sandy blonde to light brown hair is styled in a classic tapered scissor cut, cleanly tapered around the ears to the mid-neck on the back and sides, while the longer three-to-four-inch layered top is swept forward and slightly to the right, showcasing a natural wavy texture with a matte, light-hold finish, subtle golden-hour frizz, and loose flyaways at the crown without any harsh part line. With centered weight and level shoulders, he projects a calm, deliberately posed expression with relaxed eyebrows as he gazes serenely to the left across the water, his lips pursed against the rim of a crisp white ceramic cup mid-sip. His relaxed right hand is raised to his mouth, holding the teacup with his index and middle fingers curled through and around the handle, his thumb resting against the side, and his ring and pinky fingers tucked neatly underneath, while his left arm hangs naturally down along his side toward the lower frame edge. He stands on an outdoor lakeside terrace overlooking an Italian alpine lake resembling Lake Como, asymmetrically balanced by a weathered stone balcony pillar in the bottom-left foreground and a black painted iron balustrade with a curved top scroll spanning the lower third. The pillar features a smooth, warm beige-gray square limestone cap with a beveled edge and fine stone pitting atop an unfinished, patchy gray rough-cast stucco base. Beyond the terrace in the midground, pristine deep blue lake water stretches out with fine wind ripples and a tiny distant white boat wake on the left. In the background, steep mountain slopes covered in thriving, muted olive-brown mixed deciduous and evergreen alpine forests rise dramatically, with clusters of pastel lakeside village buildings nestled along the shoreline and a single small white cumulus cloud floating in the expansive clear blue sky above the peak. The scene is illuminated by bright, highly directional, hard golden-hour sunlight coming from a low angle on the front-left, creating a serene, affluent, and romantic atmosphere with high contrast and a warm complementary color palette. Preserved warm highlights catch the subject's forehead, nose bridge, cheekbone, right hand, the white ceramic cup, and the top of the limestone pillar cap, while long, deep black shadows with harsh defined edges fall across the back of his head and suit, cast a sharp diagonal line across the stone pillar cap, and drape across the distant mountain slopes, all subtly balanced by soft, cool ambient skylight filling the shaded areas. Captured straight-on as a clean, tack-sharp digital photograph typical of a 26mm to 35mm lens at f/2.8 to f/5.6, ISO 64, and 1/1000s shutter speed, the image maintains a deep depth of field that keeps the foreground pillar, the subject, the lake ripples, and the distant mountain ridges in crisp focus, blending Old Money lifestyle aesthetics, classic European luxury travel photography, and editorial menswear portraiture with grain-free realism, minimal retouching that preserves natural skin and hair textures, and subtle warm color grading in the highlights, framed in a 3:4 aspect ratio.
```

<a id="scenes-places-16"></a>
### 160. 暖色のホテル客室で激しく回転するスリラー映画風アナモルフィックスチル

作成者 [@bmx_ai13](https://x.com/bmx_ai13) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-16#scenes-places-16)** · [元の投稿](https://x.com/bmx_ai13/status/2108420943857029552)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-16#scenes-places-16"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-16.webp" width="480" alt="暖色のホテル客室で激しく回転するスリラー映画風アナモルフィックスチル – Nano Banana 2.1"></a>

**プロンプト:**

```text
Cinematic film still, a Korean woman in a luxury hotel suite, head tilted back, mouth open wide in a tense scream or ecstatic expression, dark hair flying. She is spinning violently, creating a heavy motion blur effect throughout the frame. Shot from a low angle with a Dutch tilt, left-heavy composition. Shot on ARRI Alexa Mini with Zeiss Master Anamorphic lenses, wide angle, 2.39:1 aspect ratio, 2.8K ARRIRAW. Warm saturated color palette, dominating orange and yellow tones. Nighttime interior, artificial soft lighting. Glowing, elongated streaks of light trail across the ceiling and frame due to the spinning motion. Crime thriller and action genre aesthetic, gritty, photorealistic, high detail, cinematic lighting, 8k resolution
```

<a id="scenes-places-17"></a>
### 161. 6言語の看板がくっきり読める雨の夜の屋台街

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-17#scenes-places-17)** · [元の投稿](https://x.com/AIWithRaza/status/2107532293732790541)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-17#scenes-places-17"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-17.webp" width="480" alt="6言語の看板がくっきり読める雨の夜の屋台街 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A photorealistic night photo of a crowded street market in the rain, neon and lantern light reflecting on wet pavement, shot on a 35mm lens. Six shop signs are clearly visible, each with sharp, correctly spelled text: an Urdu sign in Nastaliq script reading "چائے خانہ", an Arabic sign reading "مخبز", a Hindi sign reading "मिठाई की दुकान", a Japanese sign reading "ラーメン", a Korean sign reading "카페", and an English sign reading "OPEN ALL NIGHT". Shoppers with umbrellas, steam rising from food stalls, realistic faces and hands. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-18"></a>
### 162. 半割りのオウムガイの隔壁に並ぶ8時代の人類史ジオラマ

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-18#scenes-places-18)** · [元の投稿](https://x.com/AIWithRaza/status/2107539688760222070)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-18#scenes-places-18"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-18.webp" width="480" alt="半割りのオウムガイの隔壁に並ぶ8時代の人類史ジオラマ – Nano Banana 2.1"></a>

**プロンプト:**

```text
A breathtaking macro photograph of a chambered nautilus shell cut in half, resting on black velvet, its pearlescent nacre glowing with iridescent pink, gold and blue. Eight chambers along the spiral each hold a tiny, lit miniature world showing one era of human history, in order from the innermost chamber to the outermost: a cave with a campfire and handprint paintings; scribes carving hieroglyphs by oil lamp; an ancient library of scrolls; a medieval stained-glass workshop; a Renaissance artist's studio with sketches of flying machines; a steam-age workshop full of gears and a printing press; a 1960s mission control room with glowing screens; and, in the largest outer chamber, a child at a window looking up at a sky full of stars, holding a paper rocket. A thin thread of golden light passes through every chamber, connecting the eras like the shell's real siphuncle. Each miniature is warmly lit like a lantern, so the whole spiral glows from within. Cinematic studio lighting, ultra-fine detail, shallow depth of field, awe-inspiring and dreamlike, yet photographically real. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-19"></a>
### 163. ドローン真上俯瞰：花壇と池が骸骨を描くチューリップ公園

作成者 [@AIWithRaza](https://x.com/AIWithRaza) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-19#scenes-places-19)** · [元の投稿](https://x.com/AIWithRaza/status/2107541646686740941)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-19#scenes-places-19"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-19.webp" width="480" alt="ドローン真上俯瞰：花壇と池が骸骨を描くチューリップ公園 – Nano Banana 2.1"></a>

**プロンプト:**

```text
A breathtaking aerial drone photo, looking straight down, of a giant flower festival in a vibrant tulip park on a sunny spring day. The whole park is designed so that, seen from above, it forms a perfect human skull: an oval of tall dark-green hedges traces the outline of the skull and jaw; two large round ponds of deep black water form the eye sockets, each with a single white swan floating in it like a glint in the eye; a triangular bed of dark-red tulips forms the nose; and two curved rows of white beach umbrellas form the upper and lower teeth. Everywhere else, the park explodes with color: rainbow stripes of tulips in pink, orange, yellow, purple and red, hundreds of tiny people picnicking on blankets, kids flying kites, a carousel, food trucks and balloons. Up close it looks like pure joy; from a distance, the skull is unmistakable. Ultra-detailed, hyperreal, saturated colors, crisp midday light. Aspect ratio 4:5, 4K.
```

<a id="scenes-places-20"></a>
### 164. ガラスケースに展示されたストラディヴァリウスの現地報道写真

作成者 [@PElfines71321](https://x.com/PElfines71321) · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-20#scenes-places-20)** · [元の投稿](https://x.com/PElfines71321/status/2107522248508850395)

<a href="https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-nano-banana-2.1-prompts&utm_content=scenes-places-20#scenes-places-20"><img src="https://media.apiko.app/prompts/nano-banana-2-1-prompts/scenes-places-20.webp" width="480" alt="ガラスケースに展示されたストラディヴァリウスの現地報道写真 – Nano Banana 2.1"></a>

**プロンプト:**

```text
以下の文章をnanobanana2.1に与えて1枚目を作っています。2枚目はその後に「説明プレートをクローズアップしたスチルを作って」とオーダーしただけです。

---Prompt
世界で一番高価なストラディヴァリのバイオリンをショーケースの中に入れた状態で展示している様子を、現地でプロカメラマンが撮影したスチル写真として作画して。
```

<a id="faq"></a>
## ❓ よくある質問

<details>
<summary><b>Nano Banana 2.1 のプロンプトは無料で使えますか？</b></summary>

どのプロンプトもコピー、編集、実行できます。プロンプトと生成結果の権利は各カードに記載した制作者にあるため、結果を商用で再利用する前に元の投稿を確認してください。lygerone のカードは CC BY 4.0 で、出典の表記が必要です。

</details>

<details>
<summary><b>Nano Banana 2.1 はどのアスペクト比に対応していますか？</b></summary>

auto と14種類の比率です：1:1、2:3、3:2、3:4、4:3、4:5、5:4、9:16、16:9、21:9、そして横長・縦長バナー向けの1:4、4:1、1:8、8:1。size を指定しない場合、生成は1:1、編集は参照画像の比率を保ちます。

</details>

<details>
<summary><b>解像度は何を選べますか？</b></summary>

resolution は1k、2k、4k から選べ、デフォルトは1k です。解像度ごとに1枚あたりの料金が異なり、モデルページに掲載しています。

</details>

<details>
<summary><b>Nano Banana 2.1 には参照画像を何枚渡せますか？</b></summary>

POST /v1/images/edits の images に、HTTPS の画像 URL を最大14枚まで指定できます。ローカルファイルは先に POST /v1/uploads/images でアップロードしてください。

</details>

<details>
<summary><b>Nano Banana 2.1 は Web を検索できますか？</b></summary>

できます。web_search は Google 検索の結果を、image_search は Google 画像検索の結果を画像生成に反映します。APIKO ではどちらも追加料金はかかりません。

</details>

<details>
<summary><b>編集プロンプトはマスクなしで使えますか？</b></summary>

使えます。ここにある編集カードはすべて、アップロードした画像とテキストだけで動きます。手描きのマスクが必要なプロンプトは、プレイグラウンドにマスクブラシがないため除外しました。

</details>

<details>
<summary><b>プロンプトは何語で書けばいいですか？</b></summary>

プロンプトは英語、日本語、中国語など制作者の元の言語のまま掲載しており、翻訳していません。そのままコピーするか、好きな言語で書き直してください。

</details>

<details>
<summary><b>カードと結果が違うのはなぜですか？</b></summary>

画像モデルは実行のたびに異なる結果を返します。制作者が参照画像、高い解像度、thinking レベル、あるいは Google Flow や Gemini などの別アプリを使っている場合もあります。

</details>

<details>
<summary><b>Nano Banana 2.1、Nano Banana 2、Pro のどれを使うべきですか？</b></summary>

新しいプロジェクトの多くは 2.1 から始めてください。特にポスターの文字、細長いバナー、最新の情報が必要なプロンプトに向いています。モデルページで比率、参照画像の上限、速度、料金を並べて比較できます。

</details>


<a id="related"></a>
## 🔗 関連リンク

- [Nano Banana 2.1 プロンプト集 · apiko.app](https://apiko.app/ja/nano-banana-2-1-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2.1](https://apiko.app/ja/models/nano-banana-2.1?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana 2](https://apiko.app/ja/models/nano-banana-2?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana Pro](https://apiko.app/ja/models/nano-banana-pro?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [GPT Image 2.6 プロンプト集](https://apiko.app/ja/gpt-image-2-6-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [Nano Banana MCP](https://apiko.app/ja/nano-banana-mcp?utm_source=github&utm_medium=related&utm_campaign=awesome-nano-banana-2.1-prompts)
- [APIKO API コード例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**その他のプロンプト集**

- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ja.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ja.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ja.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ja.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ja.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ja.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ja.md)

<a id="license"></a>
## 📄 ライセンスと出典

プロンプトと生成結果の権利は、各カードに記載した制作者に帰属します。各カードから元の投稿へ移動できます。lygerone と記載したカードは awesome-nano-banana-prompts リポジトリの CC BY 4.0 コンテンツです。 タイトル・解説・翻訳およびビルドスクリプトは [CC BY 4.0](LICENSE) で公開しています。出典リポジトリのライセンスは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) をご覧ください。

この一覧が役に立ったら、⭐ を付けてもらえると他の人にも届きやすくなります。

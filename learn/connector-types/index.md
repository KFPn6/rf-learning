---
layout: default
title: "高周波(RF)同軸コネクタの種類と周波数一覧（SMA・N型・BNC・3.5mm・2.92mm）"
description: "SMA、QMA、N型、BNC、TNC、7/16、3.5mm、2.92mm（K）、2.4mm、1.85mm（Vコネクタ）、F型の結合、使用周波数の目安、用途、嵌合トルクを一覧にします。値は学習用の目安で、製品の保証値ではありません。"
lastmod: 2026-12-07
permalink: /learn/connector-types/
---

{% include learn-nav.html %}

# 高周波(RF)同軸コネクタの種類と周波数一覧（SMA・N型・BNC・3.5mm・2.92mm）

高周波で名前の出やすい同軸コネクタを、結合のしかた、周波数の目安、よくある用途で並べます。数字は、メーカーのシリーズ資料と IEC の適用範囲から取った学習用の目安です。個別の製品が保証する値ではありません。

嵌合トルクを数字にした行は、公開資料でその幅を確認できたものだけです。実際の値は、各メーカーの仕様に従ってください。材質やグレードが違うと、同じ系列でも指定が変わります。

コネクタの名前だけでは、中のケーブルも長さも決まりません。使用周波数の上限が寸法と誘電体から来る読み方は [使用周波数の上限]({{ '/learn/frequency-limit/' | relative_url }}) です。断面からの見方は [入門]({{ '/learn/beginner/' | relative_url }}) です。ケーブルと組んだ一本の構成と、はんだ・圧着・クランプの違いは [アッセンブリの構造と製作工程]({{ '/learn/assembly-basics/' | relative_url }}) です。成績表の VSWR とリターンロスの読み方は [VSWR とリターンロス]({{ '/learn/vswr-return-loss/' | relative_url }}) です。締め方、清掃、ピン深さ、嵌合寿命は [コネクタの取り扱い]({{ '/learn/connector-care/' | relative_url }}) です。

## 一覧

<div class="table-scroll" markdown="1">

| 系列 | 結合 | 周波数の目安 | よくある用途 | 嵌合トルクの例 |
| --- | --- | --- | --- | --- |
| SMA | ねじ | DC–18 GHz | 通信、計測、機器のあいだ | 0.8–1.1 N·m（ステンレスまたは CuBe）。レンチ設定の例は 0.90 N·m |
| QMA | クイックロック | 規格は 6 GHz まで。製品案内は DC–18 GHz | 移動体基地局 | トルクレンチは要らない、と製品案内が書く |
| N | ねじ | 標準は DC–11 GHz。精密・拡張は DC–18 GHz | 無線のインフラ、アンテナ、屋外、計測 | 0.7–1.1 N·m |
| BNC | バヨネット | 50 Ω は、低い反射で見るとおおよそ 4 GHz まで | 計測器、映像、実験室 | バヨネット |
| TNC | ねじ | 標準は DC–11 GHz。精密は DC–18 GHz | 振動のある無線、アンテナ、屋外 | 0.46–0.69 N·m。別資料では 0.51–0.67 N·m |
| 7/16（7-16） | ねじ | DC–7.5 GHz | 屋外の中〜大電力、移動通信 | 25–30 N·m |
| 4.3-10 | ねじ、手締め、クイックロック | 規格は 6 GHz まで。シリーズ資料は DC–12 GHz | 移動通信。例は RRU とアンテナ | ねじは 5 N·m。手締めはトルクなし |
| 4.1-9.5 | 規格とシリーズ資料はねじ。別の概要はプッシュプルと書く | 規格は 14 GHz まで。別のカタログは 6 GHz | 屋外の移動通信 | シリーズ資料は 10 Nm。別の表は 10–12 N·m |
| 2.92 mm（K） | ねじ | DC–40 GHz。一部は 43.5 GHz | 精密な計測 | 各メーカーの仕様 |
| 3.5 mm | ねじ | DC–26.5 GHz | 精密な計測 | 各メーカーの仕様 |
| 2.4 mm | ねじ | DC–50 GHz | 精密な計測 | 各メーカーの仕様 |
| 1.85 mm（V） | ねじ | 資料により分かれる。一つの上限にしない | 精密な計測 | 各メーカーの仕様 |
| F | ねじ | 75 Ω。多くの製品は DC–1 GHz、拡張で 3 GHz | ケーブルテレビ、宅内の同軸 | 各メーカーの仕様 |

</div>

帯域名の K と、コネクタの K（2.92 mm）は別の言葉です。帯域との対応は [規格・周波数]({{ '/spectrum/' | relative_url }}) にあります。スナップオンの MCX、MMCX と、基板へ押し込む U.FL、MHF、SMP は、この表のねじ系列とは別です。寸法、中心コンタクト、周波数の分かれは [小型RFコネクタ]({{ '/learn/small-rf-connectors/' | relative_url }}) です。

トルクの列が「各メーカーの仕様」の行は、推奨の幅を一つに固定していません。BNC の結合はバヨネットです。ねじ系列の推奨トルクは、その下の各節に書いた資料の範囲です。実際に締める値は、各メーカーの仕様に従ってください。

## SMA

ねじ結合の 50 Ω です。Rosenberger のシリーズ資料は、周波数を DC–18 GHz、界面を IEC 60169-15 としています。IEC 61169-15:2021 の適用範囲も、使用周波数は 18 GHz まで、と書いています。用途の例は、通信、計測、産業機器です。

推奨トルクは、材料で分かれます。Rosenberger は、ステンレス鋼または CuBe で 0.8–1.1 N·m、真鍮（CuZn）で 0.5 N·m と書いています。Cinch のトルクレンチ資料は、ステンレスを 8 inch-pounds（0.90 N·m）、真鍮を 5 inch-pounds（0.57 N·m）とし、IEEE P287 を参照しています。0.90 N·m は、ステンレス向けのレンチ設定の例です。真鍮の指定は、それより低い側にあります。

IEC 61169-15:2021 は、SMA が 3.5 mm および 2.92 mm と機械的に嵌合しうると書いています。誘電体、ピン径、ピン位置、ゲージの注意は [SMA・3.5 mm・2.92 mm の互換]({{ '/learn/sma-35-292-compat/' | relative_url }}) です。精密側の界面を守る話は [深掘り]({{ '/learn/master/' | relative_url }}) です。

ねじの呼びが同じ 1/4-36 でも、中心のピンとソケットを入れ替えた RP-SMA は、標準の SMA と対になりません。部品図によっては左ねじです。オス・メスの呼び方、規制の経緯、誤って嵌合したときの読み分けは [SMA と RP-SMA]({{ '/learn/sma-rp-sma/' | relative_url }}) です。N 型とは、ねじの呼びも外導体内径も違います。山は掛かり合いません。読み分けは [N型とSMA]({{ '/learn/n-sma/' | relative_url }}) です。バヨネットの BNC とも、掛かり合う相手ではありません。読み分けは [SMAとBNC]({{ '/learn/sma-bnc/' | relative_url }}) です。同じねじでも、TNC は 7/16-28 で、山は掛かり合いません。読み分けは [SMAとTNC]({{ '/learn/sma-tnc/' | relative_url }}) です。SMA の規格を基にしたクイックロックで、ねじの SMA とは嵌合しない案内が QMA です。読み分けは [QMAとSMA]({{ '/learn/qma-sma/' | relative_url }}) です。

名前の移り変わりは [第13話]({{ '/manga/13-sma-origin/' | relative_url }}) です。会話はフィクション演出で、BRM、OSM、SMA の展開と年は資料で一つに揃わず、発明者とは断定しません。

## QMA

クイックロックの 50 Ω です。IEC 61169-50:2014 の題は、外導体の内径 4,11 mm、クイックロック、type QMA です。適用範囲の文は、通常、50 Ω のコルゲートおよびフレキシブルケーブル、中電力、動作範囲は 6 GHz まで、と書きます。Rosenberger の製品案内は、界面を IEC 61169-50、周波数範囲を DC–18 GHz、SMA とは嵌合しない、と書きます。6 と 18 を、一つの上限にはしません。上の表のトルクの列は、数字ではなく、その案内がトルクレンチは要らない、と書く行です。結合、最小ピッチ、嵌合回数、変換アダプタは [QMAとSMA]({{ '/learn/qma-sma/' | relative_url }}) です。

## N

ねじ結合です。広く使うのは 50 Ω です。Amphenol RF は、標準を DC–11 GHz、拡張を DC–18 GHz としています。IEC 61169-16 は、汎用（grade 2）をおよそ 12 GHz まで、反射の目安を 11 GHz までとしています。高精度（grade 1）の一部と、標準試験（grade 0）は、18 GHz までの使用を見込んでいます。用途の例は、無線インフラ、アンテナ、屋外、計測です。

嵌合トルクの例は、Rosenberger の RPC-N が 0.70–1.10 N·m、N と 7-16 のアダプタの N 側が 0.7–1.1 N·m です。Amphenol RF の標準 N は 8–12 inch-pounds と書き、同じ表に N·m を併記していません。系列が同じでも、資料ごとに単位と幅が違います。実際の値は、各メーカーの仕様に従ってください。

IEC 61169-16 は、75 Ω の N を強く非推奨としています。50 Ω と誤って嵌合すると、75 Ω 側を壊しうると同規格は書いています。75 Ω には、見分けが付く表示を付けて扱います。ねじが共通でも 50 Ω と 75 Ω を嵌合してはいけないこと、ピンの大小、資料で分かれる周波数の上限は [N型の50Ωと75Ω]({{ '/learn/n-50-75/' | relative_url }}) です。SMA とのねじ、外径、周波数と電力の行、シール、変換アダプタは [N型とSMA]({{ '/learn/n-sma/' | relative_url }}) です。バヨネットの BNC との使い分けは [N型とBNC]({{ '/learn/n-bnc/' | relative_url }}) です。同じねじでも、TNC は 7/16-28 で、山は掛かり合いません。読み分けは [N型とTNC]({{ '/learn/n-tnc/' | relative_url }}) です。外導体内径とねじの呼びが違う 7/16（type 7-16）とも、直接は嵌合しません。周波数、電力、PIM、トルク、アダプタは [N型と7/16]({{ '/learn/n-7-16/' | relative_url }}) です。外導体内径 10 mm の 4.3-10 とも、直接は嵌合しません。周波数、電力、PIM、トルク、結合の三種類、アダプタは [N型と4.3-10]({{ '/learn/n-43-10/' | relative_url }}) です。外導体内径 9,5 mm の 4.1-9.5 とも、ねじが 5/8-24 と M20×1 で、直接は嵌合しません。周波数、電力、PIM、トルク、アダプタは [N型と4.1-9.5]({{ '/learn/n-41-95/' | relative_url }}) です。外導体内径の題が 5,0 mm の NEX10 とも、直接は嵌合しません。ねじは 5/8-24 と、NEX10 のねじ側の M10×0.75 です。周波数、電力、PIM、トルク、結合の種類、アダプタは [N型とNEX10]({{ '/learn/n-nex10/' | relative_url }}) です。

名前の話は [第8話]({{ '/manga/08-paul-neill/' | relative_url }}) です。会話はフィクション演出で、開発が一人の仕事だったかは資料が分かれます。

## BNC

二本のスタッドで留めるバヨネットです。Rosenberger は、50 Ω の最適を DC–4 GHz、最大を 10 GHz、75 Ω の最適を DC–1 GHz、最大を 4 GHz としています。界面は IEC 61169-8 です。Amphenol のカタログは、動作を 11 GHz までとし、低い反射は 4 GHz まで、と書いています。用途の例は、実験室、オシロスコープ、映像、データと通信です。

Rosenberger は、50 Ω と 75 Ω が機械的に嵌合しうると書いています。インピーダンスが違うものを混ぜると、境目が反射点になります。嵌合ピン径、誘電体の見え方、反射と損傷の読み分けは [BNC の 50 Ω と 75 Ω]({{ '/learn/bnc-50-75/' | relative_url }}) です。ねじの SMA とは、直接は嵌合しません。読み分けは [SMAとBNC]({{ '/learn/sma-bnc/' | relative_url }}) です。ねじの N 型とも、直接は嵌合しません。読み分けは [N型とBNC]({{ '/learn/n-bnc/' | relative_url }}) です。75 Ω のねじの F 型とも、直接は嵌合しません。F 型を、75 Ω の BNC とは呼びません。読み分けは [F型とBNC]({{ '/learn/f-bnc/' | relative_url }}) です。

名前の話は [第10話]({{ '/manga/10-bnc-name/' | relative_url }}) です。会話はフィクション演出で、名前の展開は資料で一つに揃わず、発明者とは断定しません。

## TNC

BNC の接触部を、ねじ結合にしたものです。Amphenol RF は、標準を DC–11 GHz、拡張を DC–18 GHz、推奨トルクを 4–6 inch-pounds（0.51–0.67 N·m）としています。用途の例は、無線インフラ、アンテナ、産業、屋外です。Rosenberger の精密 RPC-TNC は、IEC 61169-26、周波数 DC–18 GHz、推奨トルク 0.46–0.69 N·m です。

このページで TNC の推奨として確認できたのは、0.46–0.69 N·m と 0.51–0.67 N·m です。0.7–1.1 N·m は、上の N 型の資料に書かれた幅です。バヨネットとの違い、7/16-28、周波数の行を一つにしない読み方、振動試験の条件の文字は [BNCとTNC]({{ '/learn/bnc-tnc/' | relative_url }}) です。50 Ω と 75 Ω の周波数、嵌合、見分けは [TNC の 50 Ω と 75 Ω]({{ '/learn/tnc-50-75/' | relative_url }}) です。1/4-36 の SMA との大きさ、周波数、トルク、アダプタは [SMAとTNC]({{ '/learn/sma-tnc/' | relative_url }}) です。5/8-24 の N 型とのねじ、大きさ、周波数、電力、屋外、アダプタは [N型とTNC]({{ '/learn/n-tnc/' | relative_url }}) です。

## 7/16（7-16）

ねじ結合の 50 Ω です。IEC の呼びは type 7-16 です。Rosenberger のシリーズ資料は、界面を IEC 61169-4、周波数を DC–7.5 GHz、推奨トルクを 25–30 N·m、試験トルクの上限を 35 N·m としています。IEC 61169-4 は、中電力で、使用周波数は 7.5 GHz まで、と書いています。用途の例は、屋外の中〜大電力と、移動通信です。外導体内径、4.3-10 との結合の違い、規格の上限とメーカー資料の上限、推奨トルク、大きさ、PIM、N 型との関係、変換アダプタは [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。N 型との嵌合、周波数、電力、PIM、トルクの詳細は [N型と7/16]({{ '/learn/n-7-16/' | relative_url }}) です。同じ現場で並ぶ NEX10 とは、直接は嵌合しません。寸法の呼び、周波数、電力、PIM、トルク、アダプタは [7/16とNEX10]({{ '/learn/7-16-nex10/' | relative_url }}) です。同じ現場で並ぶ 4.1-9.5 とは、外導体内径の題が 16 mm と 9,5 mm、ねじが M29×1.5 と M20×1 で、直接は嵌合しません。読み分けは [7/16と4.1-9.5]({{ '/learn/7-16-41-95/' | relative_url }}) です。

## 4.3-10

IEC の呼びは series 4,3-10 です。Rosenberger は 4.3-10 と書きます。外導体内径の題は 10 mm、結合はねじ、手締め、クイックロックです。IEC 61169-54 の上限は 6 GHz、Rosenberger の周波数範囲は DC–12 GHz です。6 と 12 を、一つの上限にはしません。ねじの推奨として確認できたのは 5 N·m です。上の 7/16 の 25–30 N·m を、このねじへは写しません。手締めは、トルクなし、と製品案内が書きます。外径、ピッチ、PIM、N 型、互いに嵌合しないことは [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。N 型との嵌合、周波数、電力、PIM、トルク、結合の三種類は [N型と4.3-10]({{ '/learn/n-43-10/' | relative_url }}) です。NEX10 は別の界面です。呼びの 10 を、この 10 mm と同じ寸法としては読みません。読み分けは [4.3-10とNEX10]({{ '/learn/43-10-nex10/' | relative_url }}) です。7/16 と NEX10 のあいだは [7/16とNEX10]({{ '/learn/7-16-nex10/' | relative_url }}) です。N 型と NEX10 のあいだは [N型とNEX10]({{ '/learn/n-nex10/' | relative_url }}) です。同じ現場で並ぶ 4.1-9.5 とは、外導体内径の題が 9,5 mm と 10 mm で、直接の嵌合相手ではありません。ねじの呼びがどちらも M20×1 でも、近い寸法を嵌合には読みません。読み分けは [4.1-9.5と4.3-10]({{ '/learn/41-95-43-10/' | relative_url }}) です。

## 4.1-9.5

ねじ結合の 50 Ω です。IEC の呼びは type 4,1-9,5 です。題の外導体内径は 9,5 mm です。IEC 61169-11 の上限は 14 GHz、Rosenberger の周波数範囲も DC to 14 GHz、推奨トルクは 10 Nm です。別のカタログは 6 GHz まで、別の概要はプッシュプルと書きます。14 と 6 と、約 7.25 を、一つの上限にはしません。10 Nm を、4.3-10 のねじの 5 N·m へは写しません。ねじの呼びが M20×1 でも、4.3-10 とは直接の嵌合相手ではありません。外導体内径、周波数、電力、PIM、トルク、アダプタは [4.1-9.5と4.3-10]({{ '/learn/41-95-43-10/' | relative_url }}) です。7/16 とも、ねじが M20×1 と M29×1.5 で、直接は嵌合しません。読み分けは [7/16と4.1-9.5]({{ '/learn/7-16-41-95/' | relative_url }}) です。N 型とも、ねじが 5/8-24 と M20×1 で、直接は嵌合しません。読み分けは [N型と4.1-9.5]({{ '/learn/n-41-95/' | relative_url }}) です。NEX10 とも、外導体内径の題が 9,5 mm と 5,0 mm、ねじが M20×1 と M10×0.75 で、直接は嵌合しません。読み分けは [4.1-9.5とNEX10]({{ '/learn/41-95-nex10/' | relative_url }}) です。

## 2.92 mm（K）

ねじ結合の 50 Ω で、空気を誘電体に使う精密系列です。Rosenberger の RPC-2.92 は、IEC 60169-35、周波数は DC–40 GHz で、一部の製品は 43.5 GHz までです。2.92 mm、3.5 mm、SMA、K と機械的に嵌合します。Amphenol RF も、DC–40 GHz、ねじ結合、SMA および 3.5 mm との嵌合、と書いています。Anritsu は、K コネクタを 2.92 mm として案内しています。帯域名の K とは別です。2.4 mm とのあいだは [2.92 mm と 2.4 mm]({{ '/learn/2-92-24/' | relative_url }}) です。

経緯の話は [第11話]({{ '/manga/11-oldfield-k/' | relative_url }}) です。会話はフィクション演出で、1974年の MPC3 からの最適化・再発表・標準化の範囲で書き、発明者とは断定しません。40 GHz などの数字は、このページと同じく学習用の目安です。

## 3.5 mm

Rosenberger の RPC-3.50 は、空気誘電体、IEC 60169-23、DC–26.5 GHz、ねじ結合です。3.5 mm、SMA、2.92 mm、K と機械的に嵌合します。精密な計測に使われます。

経緯の話は [第14話]({{ '/manga/14-renihan-35mm/' | relative_url }}) です。会話はフィクション演出で、1970年代半ばの試作、1976年のシンポジウム発表、空気誘電体、のちの APC-3.5 という呼び名の範囲で書き、発明者とは断定しません。26.5 GHz は、このページが置く学習用の目安です。

## 2.4 mm

Rosenberger の RPC-2.40 は、IEC 60169-40、DC–50 GHz、ねじ結合です。2.4 mm、1.85 mm、V と機械的に嵌合します。同社の 2.92 mm と 2.4 mm のアダプタ資料は、2.92 mm 側の互換先を 3.5 mm と SMA、2.4 mm 側の互換先を 1.85 mm と分けて書いています。精密な計測で、50 GHz 付近までを見る系列です。1.85 mm（V）の周波数は、資料が 65 GHz、67 GHz、70 GHz などを置きます。ねじ、溝、ピン位置の詳細は [2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。2.92 mm とのあいだのねじ、アダプタ、見分けは [2.92 mm と 2.4 mm]({{ '/learn/2-92-24/' | relative_url }}) です。1.0 mm（資料が W や W1 とも呼ぶ）は、この組には入りません。ねじとアダプタは [1.85 mm と 1.0 mm]({{ '/learn/1-85-10/' | relative_url }}) です。1.35 mm（資料が E とも呼ぶ）も、この組にも 1.0 mm にも入りません。[1.35 mm と 1.85 mm・1.0 mm]({{ '/learn/1-35/' | relative_url }}) です。0.8 mm（資料が type 0,8 とも書く）も、1.0 mm とも 1.35 mm とも別の組です。[0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }}) です。50 GHz は、このページの一覧が置く学習用の目安です。

経緯の話は [第15話]({{ '/manga/15-botka-24mm/' | relative_url }}) です。会話はフィクション演出で、1980年代の開発、1986年の論文、50 GHz まで、という資料の範囲で書き、発明者とは断定しません。

## F

75 Ω のねじ結合です。ケーブルテレビや、宅内の同軸で使われます。Amphenol RF は、標準を DC–1 GHz、拡張を DC–3 GHz、界面を ANSI/SCTE としています。IEC 61169-24 は、75 Ω のケーブル網向けのねじ結合で、図面を直し、3 GHz までを見込んでいます。個別仕様には、用途によって 1 GHz、2 GHz、3 GHz、6 GHz までの区分があります。6 GHz は、衛星放送や精密用途向けの区分です。ネジ式、差込式、L 型、中継、S-5C-FB や S-4C-FB との関係、芯線と締め付けと防水は [F型コネクタ]({{ '/learn/f-type/' | relative_url }}) です。バヨネットの BNC とは、75 Ω 同士でも界面が違います。読み分けは [F型とBNC]({{ '/learn/f-bnc/' | relative_url }}) です。ねじの N 型とも、直接は嵌合しません。F 型を、小さい N や、75 Ω の N とは呼びません。読み分けは [F型とN型]({{ '/learn/f-n/' | relative_url }}) です。

## 嵌合できることと、してよいことは違う

SMA、3.5 mm、2.92 mm は、機械的には互いに差さることがあります。2.4 mm と 1.85 mm は、別の組み合わせです。ねじとピン位置は [2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。2.92 mm と 2.4 mm のあいだは [2.92 mm と 2.4 mm]({{ '/learn/2-92-24/' | relative_url }}) です。1.85 mm と 1.0 mm のあいだは [1.85 mm と 1.0 mm]({{ '/learn/1-85-10/' | relative_url }}) です。1.35 mm とのあいだは [1.35 mm と 1.85 mm・1.0 mm]({{ '/learn/1-35/' | relative_url }}) です。0.8 mm と 1.0 mm のあいだは [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }}) です。N 型と SMA は、5/8-24 と 1/4-36 で、山が掛かり合う相手ではありません。読み分けは [N型とSMA]({{ '/learn/n-sma/' | relative_url }}) です。SMA の 1/4-36 と、BNC のバヨネットも、掛かり合う相手ではありません。読み分けは [SMAとBNC]({{ '/learn/sma-bnc/' | relative_url }}) です。N 型の 5/8-24 と、BNC のバヨネットも、掛かり合う相手ではありません。読み分けは [N型とBNC]({{ '/learn/n-bnc/' | relative_url }}) です。F 型のねじと、BNC のバヨネットも、掛かり合う相手ではありません。読み分けは [F型とBNC]({{ '/learn/f-bnc/' | relative_url }}) です。F 型のねじと、N 型の 5/8-24 も、掛かり合う相手ではありません。読み分けは [F型とN型]({{ '/learn/f-n/' | relative_url }}) です。N 型の 5/8-24 と、TNC の 7/16-28 も、掛かり合う相手ではありません。読み分けは [N型とTNC]({{ '/learn/n-tnc/' | relative_url }}) です。N 型の 5/8-24 と、7/16 の M29×1.5 も、掛かり合う相手ではありません。読み分けは [N型と7/16]({{ '/learn/n-7-16/' | relative_url }}) です。QMA と SMA も、互いに嵌合する相手ではありません。読み分けは [QMAとSMA]({{ '/learn/qma-sma/' | relative_url }}) です。7/16 と 4.3-10 も、互いに嵌合する相手ではありません。読み分けは [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。N 型と 4.3-10 も、互いに嵌合する相手ではありません。読み分けは [N型と4.3-10]({{ '/learn/n-43-10/' | relative_url }}) です。N 型の 5/8-24 と、4.1-9.5 の M20×1 も、掛かり合う相手ではありません。読み分けは [N型と4.1-9.5]({{ '/learn/n-41-95/' | relative_url }}) です。4.3-10 と NEX10 も、互いに嵌合する相手ではありません。読み分けは [4.3-10とNEX10]({{ '/learn/43-10-nex10/' | relative_url }}) です。N 型の 5/8-24 と、NEX10 の M10×0.75 も、掛かり合う相手ではありません。読み分けは [N型とNEX10]({{ '/learn/n-nex10/' | relative_url }}) です。4.1-9.5 の M20×1 と、NEX10 の M10×0.75 も、掛かり合う相手ではありません。読み分けは [4.1-9.5とNEX10]({{ '/learn/41-95-nex10/' | relative_url }}) です。差さることを、その周波数まで保証された、とは読みません。誘電体の違い、ピン径、見分け方は [SMA・3.5 mm・2.92 mm の互換]({{ '/learn/sma-35-292-compat/' | relative_url }}) です。カットオフと、資料によって分かれる上限の数字は [使用周波数の上限]({{ '/learn/frequency-limit/' | relative_url }}) です。反射と、傷めやすい組み合わせは [深掘り]({{ '/learn/master/' | relative_url }}) に整理してあります。

50 Ω と 75 Ω も、プラグの形が近くても別の指定です。径と比誘電率、混ぜたときの反射は [特性インピーダンス]({{ '/learn/impedance/' | relative_url }}) です。BNC でその二つをどう見分けるかは [BNC の 50 Ω と 75 Ω]({{ '/learn/bnc-50-75/' | relative_url }})、TNC の 50 Ω と 75 Ω は [TNC の 50 Ω と 75 Ω]({{ '/learn/tnc-50-75/' | relative_url }})、N 型でねじが共通でも嵌合してはいけない読みは [N型の50Ωと75Ω]({{ '/learn/n-50-75/' | relative_url }})、テレビ用の 75 Ω のねじは [F型コネクタ]({{ '/learn/f-type/' | relative_url }})、N 型との使い分けは [F型とN型]({{ '/learn/f-n/' | relative_url }})、バヨネットの BNC との使い分けは [F型とBNC]({{ '/learn/f-bnc/' | relative_url }}) です。MCX にも 50 Ω と 75 Ω の列があり、U.FL と SMP はさらに別の界面です。[小型RFコネクタ]({{ '/learn/small-rf-connectors/' | relative_url }}) です。テレビの同軸を会話にしたのは [第4話]({{ '/manga/04-tv-coax/' | relative_url }}) です。

## 出典

周波数、結合、用途、トルクは、次の公開資料で確認しました。規格本文の有償版は、適用範囲と、ここへ転記した箇条の範囲で参照しています。

- Rosenberger、SMA シリーズ技術資料（DC–18 GHz、推奨トルク 0.8–1.1 N·m / CuZn 0.5 N·m）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/COM/SMA/32-000-000_TD_01.pdf
- Rosenberger、SMA 製品案内: https://www.rosenberger.com/product/sma/
- IEC 61169-15:2021 の公開プレビュー（SMA、18 GHz、3.5 mm と 2.92 mm との嵌合）: https://www.en-standard.eu/publicdoc/iec_previews/1032466.pdf
- Cinch、SMA などのトルクレンチ資料（ステンレス 0.90 N·m、真鍮 0.57 N·m、IEEE P287 を参照）: https://media.digikey.com/pdf/Data%20Sheets/Cinch%20PDFs/141-0000-9xx_Ds.pdf
- Amphenol RF、N-Type（DC–11 GHz / 拡張 DC–18 GHz、ねじ、8–12 inch-pounds）: https://www.amphenolrf.com/en-us/products/rf-connectors/n-type-connectors/
- IEC 61169-16:2006（N 型。Webstore）: https://webstore.iec.ch/en/publication/4727
- IEC 61169-16:2006 の公開サンプル（grade と 11 / 12 / 18 GHz、75 Ω への注意）: https://cdn.standards.iteh.ai/samples/14184/32579e2bab614211b18c43b800c39e77/IEC-61169-16-2006.pdf
- Rosenberger、RPC-N 50 Ω 技術資料（DC–18 GHz、推奨トルク 0.70–1.10 N·m）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/TM/RPC-N_50_75/05-000-000_TD.pdf
- Rosenberger、N–7-16 アダプタ 53S160-SIMN1（N 側 0.7–1.1 N·m、7-16 側 25–30 N·m）: https://products.rosenberger.com/_ocassets/db/53S160-SIMN1.pdf
- Rosenberger、BNC 50 Ω / 75 Ω: https://www.rosenberger.com/product/bnc-50-o-75-o/
- Amphenol、BNC カタログ（低い反射は 4 GHz まで、動作は 11 GHz までの記述）: https://media.digikey.com/pdf/Data%20Sheets/Amphenol%20PDFs/BNC_Catalog.pdf
- Amphenol RF、TNC（DC–11 GHz / 拡張 DC–18 GHz、ねじ、0.51–0.67 N·m）: https://www.amphenolrf.com/en-us/products/rf-connectors/tnc-connectors/
- Rosenberger、RPC-TNC 技術資料（DC–18 GHz、推奨トルク 0.46–0.69 N·m、IEC 61169-26）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/TM/RPC-TNC/06-000-000_TD.pdf
- Rosenberger、RPC-TNC 製品案内: https://www.rosenberger.com/product/rpc-tnc/
- Rosenberger、7-16 シリーズ技術資料（DC–7.5 GHz、推奨トルク 25–30 N·m）: https://rin.rosenberger.com/fileadmin/content/headquarter/Products_Services/COM/7-16/60-000-000_TD_01.pdf
- Rosenberger、7-16 製品案内: https://www.rosenberger.com/product/7-16/
- IEC 61169-4 の公開プレビュー（7-16、中電力、7.5 GHz）: https://www.en-standard.eu/publicdoc/iec_previews/73980.pdf
- IEC 61169-54:2021（4,3-10。Webstore。外導体内径 10 mm、上限 6 GHz、ねじ／手締め／クイックロック）: https://webstore.iec.ch/en/publication/63365
- Rosenberger、4.3-10 製品案内（DC–12 GHz、ねじの推奨 5 N·m、手締めはトルクなし）: https://www.rosenberger.com/product/43-10/
- Rosenberger、4.3-10 シリーズ技術資料（DC–12 GHz、推奨トルク 5 N·m、試験 8 N·m）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/COM/4.3-10/64-000-000_TD_01.pdf
- IEC 61169-11:2017（4,1-9,5。Webstore。外導体内径 9,5 mm、ねじ、14 GHz まで）: https://webstore.iec.ch/en/publication/28591
- Rosenberger、4.1-9.5 製品案内（IEC 60169-11、DIN 47231、DC to 14 GHz、screw-on）: https://www.rosenberger.com/product/41-95/
- Rosenberger、4.1-9.5 シリーズ技術資料（DC to 14 GHz、推奨トルク 10 Nm、試験 15 Nm 以下）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/COM/4.1-9.5/65-000-000_TD_01.pdf
- Rosenberger、RPC-2.92（DC–40 GHz、一部 43.5 GHz、SMA・3.5 mm と嵌合）: https://www.rosenberger.com/product/rpc-292/
- Amphenol RF、2.92 mm（DC–40 GHz、K という呼び、ねじ）: https://www.amphenolrf.com/en-us/products/rf-connectors/2-92-mm-connectors/
- Anritsu、Extended-K（K を 2.92 mm とし、43.5 GHz、SMA・3.5 mm との嵌合）: https://dl.cdn-anritsu.com/en-us/test-measurement/files/Brochures-Datasheets-Catalogs/datasheet/11410-01192B.pdf
- Rosenberger、RPC-3.50（DC–26.5 GHz、空気誘電体、SMA・2.92 mm と嵌合）: https://www.rosenberger.com/product/rpc-350/
- Rosenberger、RPC-2.40（DC–50 GHz、1.85 mm・V と嵌合）: https://www.rosenberger.com/product/rpc-240/
- Rosenberger、RPC-2.92 / RPC-2.40 アダプタ 02S109-K0BS3（互換先の分け）: https://products.rosenberger.com/_ocassets/db/02S109-K0BS3.pdf
- Amphenol RF、F-Type（75 Ω、DC–1 GHz / 拡張 DC–3 GHz、ねじ、ANSI/SCTE）: https://www.amphenolrf.com/en-us/products/rf-connectors/f-type-connectors/
- IEC 61169-24:2019（F 型。Webstore）: https://webstore.iec.ch/en/publication/61451
- IEC 61169-24:2019 の公開サンプル（75 Ω、ねじ、周波数区分）: https://cdn.standards.iteh.ai/samples/101346/e72508bcad3c4e07a30363b4aa10fbda/IEC-61169-24-2019.pdf
- IEC 61169-50:2014（QMA。Webstore。外導体の内径 4,11 mm、クイックロック、50 Ω。動作範囲は 6 GHz まで）: https://webstore.iec.ch/en/publication/4752
- Rosenberger、QMA 製品案内（IEC 61169-50、DC–18 GHz、SMA とは嵌合しない、トルクレンチは要らない）: https://www.rosenberger.com/product/qma/

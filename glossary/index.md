---
layout: default
title: "高周波・RF用語集（VSWR・特性インピーダンス・シールド・PIM）"
description: "VSWR、リターンロス、特性インピーダンス、挿入損失、PIM、表皮効果、シールド、セミリジッドなど、高周波コネクタと同軸ケーブルの用語集です。短い定義であり、製品の保証値ではありません。"
lastmod: 2026-12-07
permalink: /glossary/
---

# 高周波・RF用語集（VSWR・特性インピーダンス・シールド・PIM）

高周波コネクタ＋同軸ケーブルアッセンブリを読むための主な語です。短い定義であり、製品の保証値ではありません。比べるために、光ファイバー、差動伝送、USB Type-C を足しています。業界の文脈は [業界を知る]({{ '/industry/' | relative_url }})、帯域の対応は [規格・周波数]({{ '/spectrum/' | relative_url }}) にあります。

<nav class="tag-row" aria-label="用語">
  <a class="tag" href="#assembly">アッセンブリ</a>
  <a class="tag" href="#connector">コネクタ</a>
  <a class="tag" href="#n-type">N型</a>
  <a class="tag" href="#type-7-16">7/16</a>
  <a class="tag" href="#type-4-1-9-5">4.1-9.5</a>
  <a class="tag" href="#type-4-3-10">4.3-10</a>
  <a class="tag" href="#nex10">NEX10</a>
  <a class="tag" href="#bnc">BNC</a>
  <a class="tag" href="#tnc">TNC</a>
  <a class="tag" href="#f-type">F型</a>
  <a class="tag" href="#rp-sma">RP-SMA</a>
  <a class="tag" href="#qma">QMA</a>
  <a class="tag" href="#small-rf">小型RF</a>
  <a class="tag" href="#coax">同軸</a>
  <a class="tag" href="#lmr">LMR</a>
  <a class="tag" href="#fiber">光ファイバー</a>
  <a class="tag" href="#impedance">インピーダンス</a>
  <a class="tag" href="#vswr">VSWR</a>
  <a class="tag" href="#return-loss">リターンロス</a>
  <a class="tag" href="#insertion-loss">挿入損失</a>
  <a class="tag" href="#cutoff">遮断周波数</a>
  <a class="tag" href="#skin-effect">表皮効果</a>
  <a class="tag" href="#phase-match">位相整合</a>
  <a class="tag" href="#pim">PIM</a>
  <a class="tag" href="#semi-rigid">セミリジッド</a>
  <a class="tag" href="#dielectric">誘電体</a>
  <a class="tag" href="#shield">シールド</a>
  <a class="tag" href="#transfer-impedance">伝達インピーダンス</a>
  <a class="tag" href="#screening-attenuation">遮蔽減衰量</a>
  <a class="tag" href="#k-connector">Kコネクタ</a>
  <a class="tag" href="#connector-2-4">2.4 mm</a>
  <a class="tag" href="#v-connector">Vコネクタ</a>
  <a class="tag" href="#connector-1-35">1.35 mm</a>
  <a class="tag" href="#connector-1-0">1.0 mm</a>
  <a class="tag" href="#connector-0-8">0.8 mm</a>
  <a class="tag" href="#torque">嵌合トルク</a>
  <a class="tag" href="#pin-depth">ピン深さ</a>
  <a class="tag" href="#mating-cycles">嵌合寿命</a>
  <a class="tag" href="#connector-saver">コネクタセーバー</a>
  <a class="tag" href="#differential">差動伝送</a>
  <a class="tag" href="#usb-c">USB Type-C</a>
</nav>

## ケーブルアッセンブリ {#assembly}

<p class="term-en">cable assembly</p>

両端、または必要な端に高周波コネクタを取り付け、長さと取り回しを決めた同軸ケーブルの完成品です。このサイトが扱う基本の単位です。コネクタやケーブルの材料ではなく、つないだあとの伝送路として試験されます。構成と、切断から検査までの流れは [アッセンブリの構造と製作工程]({{ '/learn/assembly-basics/' | relative_url }})、出荷前に何を測るかの概略は [検査と測定]({{ '/learn/assembly-testing/' | relative_url }}) です。

## 高周波コネクタ {#connector}

<p class="term-en">RF connector</p>

同軸の構造を、機器のポートや相手のコネクタへ受け渡す界面です。系列（N、SMA、2.92 mm、2.4 mm など）ごとに寸法と、使える周波数の目安が違います。単体では、伝送路の長さも損失も決まりません。相手と嵌合してはいけない組み合わせがあります。N 型と SMA はどちらもねじでも、呼びが違って山は掛かり合いません。見分けは [N型とSMA]({{ '/learn/n-sma/' | relative_url }}) です。SMA、3.5 mm、2.92 mm が機械的に差さることと、精密側を傷めないことは [互換のページ]({{ '/learn/sma-35-292-compat/' | relative_url }}) です。2.4 mm と 1.85 mm（V）は別のねじの組です。分けは [2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。2.92 mm と 2.4 mm のあいだは [2.92 mm と 2.4 mm]({{ '/learn/2-92-24/' | relative_url }}) です。1.85 mm と 1.0 mm は、さらに別のねじで、直接は嵌合しません。分けは [1.85 mm と 1.0 mm]({{ '/learn/1-85-10/' | relative_url }}) です。1.35 mm は、そのどちらとも別のねじです。分けは [1.35 mm]({{ '/learn/1-35/' | relative_url }}) です。0.8 mm は、1.0 mm とも 1.35 mm とも別のねじです。分けは [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }}) です。中心コンタクトを入れ替えた RP-SMA は [SMA と RP-SMA]({{ '/learn/sma-rp-sma/' | relative_url }}) です。クイックロックの QMA は、ねじの SMA とは嵌合しません。分けは [QMAとSMA]({{ '/learn/qma-sma/' | relative_url }}) です。ねじの SMA と、バヨネットの BNC は、掛かり合う相手ではありません。分けは [SMAとBNC]({{ '/learn/sma-bnc/' | relative_url }}) です。ねじの SMA と、ねじの TNC も、呼びが違って山は掛かり合いません。分けは [SMAとTNC]({{ '/learn/sma-tnc/' | relative_url }}) です。スナップオンの MCX、MMCX と、基板実装の U.FL、SMP は [小型RFコネクタ]({{ '/learn/small-rf-connectors/' | relative_url }}) です。

## N型 {#n-type}

<p class="term-en">type N</p>

ねじ結合の同軸コネクタです。IEC 61169-16 の題は、外導体内径 7 mm、50 Ω（75 Ω）、type N です。確認した表の結合ねじは 5/8-24 UNEF です。SMA は、題の外導体内径が 4.13 mm で、技術資料のねじは 1/4-36 です。ナットの大きさが違い、山は掛かり合いません。周波数の行は、標準を DC–11 GHz とする資料と、18 GHz までとする資料に分かれます。75 Ω の N を 50 Ω と嵌合すると、75 Ω 側を壊しうると IEC は書いています。50 Ω と 75 Ω の見分けは [N型の50Ωと75Ω]({{ '/learn/n-50-75/' | relative_url }})、SMA との見分けは [N型とSMA]({{ '/learn/n-sma/' | relative_url }}) です。F 型とも、ねじの呼びが違って山は掛かり合いません。75 Ω の N は、F 型ではありません。分けは [F型とN型]({{ '/learn/f-n/' | relative_url }})、項は [F型](#f-type) です。ねじの呼びが 7/16-28 の TNC とも、山は掛かり合いません。分けは [N型とTNC]({{ '/learn/n-tnc/' | relative_url }}) です。外導体内径 16 mm の 7/16 とは、ねじが 5/8-24 と M29×1.5 で、直接は嵌合しません。周波数、電力、PIM、トルク、アダプタは [N型と7/16]({{ '/learn/n-7-16/' | relative_url }}) です。10 mm の 4.3-10 とも、ねじが 5/8-24 と M20×1 で、直接は嵌合しません。周波数、電力、PIM、トルク、結合の三種類は [N型と4.3-10]({{ '/learn/n-43-10/' | relative_url }}) です。外導体内径 9,5 mm の 4.1-9.5 とも、ねじが 5/8-24 と M20×1 で、直接は嵌合しません。周波数、電力、PIM、トルク、アダプタは [N型と4.1-9.5]({{ '/learn/n-41-95/' | relative_url }}) です。外導体内径の題が 5,0 mm の NEX10 とも、ねじが 5/8-24 と M10×0.75 で、直接は嵌合しません。周波数、電力、PIM、トルク、結合の種類、アダプタは [N型とNEX10]({{ '/learn/n-nex10/' | relative_url }}) です。7/16 と 4.3-10 の分けは [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。名前の話は [第8話]({{ '/manga/08-paul-neill/' | relative_url }}) です。

## 7/16 {#type-7-16}

<p class="term-en">type 7-16／7/16</p>

ねじ結合の 50 Ω です。IEC 61169-4:2008 の題は、外導体内径 16 mm、ねじロック、type 7-16 で、適用範囲の使用周波数は 7.5 GHz までです。Rosenberger の周波数範囲も DC–7.5 GHz、推奨トルクは 25–30 N·m です。4.3-10 とは嵌合しません。外径、結合、規格の上限とメーカー資料の上限、PIM、変換アダプタは [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。N 型とも嵌合しません。ねじ、周波数、電力、PIM、トルクは [N型と7/16]({{ '/learn/n-7-16/' | relative_url }}) です。NEX10 とも嵌合しません。寸法の呼び、周波数、電力、PIM、トルク、アダプタは [7/16とNEX10]({{ '/learn/7-16-nex10/' | relative_url }}) です。4.1-9.5 とも嵌合しません。外導体内径の題は 16 mm と 9,5 mm、ねじは M29×1.5 と M20×1 です。読み分けは [7/16と4.1-9.5]({{ '/learn/7-16-41-95/' | relative_url }}) です。

## 4.1-9.5 {#type-4-1-9-5}

<p class="term-en">type 4,1-9,5／4.1-9.5</p>

50 Ω です。IEC 61169-11:2017 の題は、外導体内径 9,5 mm、ねじ結合、type 4,1-9,5 で、動作周波数は 14 GHz までです。Rosenberger の周波数範囲も DC to 14 GHz、推奨トルクは 10 Nm です。別のカタログは 6 GHz までと書きます。一つの上限にはしません。メーカー資料が界面を IEC 60169-11 と書くことと、61169-11 の公開案内は、開いたページでは置き換えの履歴になっていません。4.3-10 とは、ねじの呼びが M20×1 でも嵌合しません。外導体内径、周波数、電力、PIM、トルク、アダプタは [4.1-9.5と4.3-10]({{ '/learn/41-95-43-10/' | relative_url }}) です。7/16 とも嵌合しません。ねじは M20×1 と M29×1.5 です。読み分けは [7/16と4.1-9.5]({{ '/learn/7-16-41-95/' | relative_url }}) です。N 型とも、ねじが 5/8-24 と M20×1 で、直接は嵌合しません。読み分けは [N型と4.1-9.5]({{ '/learn/n-41-95/' | relative_url }})、項は [N型](#n-type) です。NEX10 とも嵌合しません。外導体内径の題は 9,5 mm と 5,0 mm です。呼びの 10 を、9,5 mm の更新には読みません。読み分けは [4.1-9.5とNEX10]({{ '/learn/41-95-nex10/' | relative_url }})、項は [NEX10](#nex10) です。

## 4.3-10 {#type-4-3-10}

<p class="term-en">series 4,3-10／4.3-10</p>

50 Ω です。IEC 61169-54:2021 の題は、外導体内径 10 mm、series 4,3-10 で、結合はねじ、手締め、クイックロック、上限は 6 GHz です。Rosenberger の周波数範囲は DC–12 GHz、ねじの推奨トルクは 5 N·m です。6 と 12 を一つの上限にはしません。7/16 とは嵌合しません。読み分けは [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。4.1-9.5 とも嵌合しません。外導体内径の題は 9,5 mm と 10 mm です。読み分けは [4.1-9.5と4.3-10]({{ '/learn/41-95-43-10/' | relative_url }})、項は [4.1-9.5](#type-4-1-9-5) です。N 型とも嵌合しません。ねじ、周波数、電力、PIM、トルクは [N型と4.3-10]({{ '/learn/n-43-10/' | relative_url }}) です。NEX10 とも嵌合しません。呼びの 10 は、外導体内径が違います。読み分けは [4.3-10とNEX10]({{ '/learn/43-10-nex10/' | relative_url }})、項は [NEX10](#nex10) です。

## NEX10 {#nex10}

<p class="term-en">type NEX10／NEX10®</p>

50 Ω です。IEC 61169-71:2022 の Webstore の題は、外導体内径 5,0 mm、type NEX10® です。呼びの 10 は、この外導体内径ではありません。開いたプレビューの適用範囲は 20 GHz までで、Webstore の要旨にその文は無く、別の製品概要は 6 GHz までと書きます。一つの上限にはしません。4.3-10 とは嵌合しません。ねじ、周波数、電力、PIM、トルク、フランジ高さ、アダプタは [4.3-10とNEX10]({{ '/learn/43-10-nex10/' | relative_url }}) です。7/16 とも嵌合しません。寸法の呼び、保護された接点、屋外、アダプタは [7/16とNEX10]({{ '/learn/7-16-nex10/' | relative_url }}) です。N 型とも嵌合しません。外導体内径の題は 7 mm と 5,0 mm で、ねじは 5/8-24 と M10×0.75 です。読み分けは [N型とNEX10]({{ '/learn/n-nex10/' | relative_url }})、項は [N型](#n-type) です。4.1-9.5 とも嵌合しません。外導体内径の題は 5,0 mm と 9,5 mm です。呼びの 10 を、9,5 mm の更新には読みません。読み分けは [4.1-9.5とNEX10]({{ '/learn/41-95-nex10/' | relative_url }})、項は [4.1-9.5](#type-4-1-9-5) です。公開の題と案内が置く ® と ™ は、そのページに資料ごとに書いてあります。経緯、発明者、商標の正式名は、この用語集では決めません。

## BNC {#bnc}

<p class="term-en">BNC</p>

二本のスタッドで留めるバヨネットの同軸コネクタです。50 Ω と 75 Ω があります。現行の IEC 61169-8 と IEC 61169-63 では、嵌合ピン径の行がどちらも 1.32–1.37 mm です。機械的に嵌合しうることと、反射が残らないこととは別です。見分けと、混ぜたときの読み方は [BNC の 50 Ω と 75 Ω]({{ '/learn/bnc-50-75/' | relative_url }}) です。外導体内径の呼びが同じ 6.5 mm でも、ねじの TNC とはロックの相手ではありません。分けは [BNCとTNC]({{ '/learn/bnc-tnc/' | relative_url }}) です。ねじの SMA とも、直接は嵌合しません。分けは [SMAとBNC]({{ '/learn/sma-bnc/' | relative_url }}) です。75 Ω のねじの F 型とも、界面は別です。分けは [F型とBNC]({{ '/learn/f-bnc/' | relative_url }}) です。名前の展開は [第10話]({{ '/manga/10-bnc-name/' | relative_url }}) です。

## TNC {#tnc}

<p class="term-en">TNC</p>

ねじ結合の同軸コネクタです。IEC 61169-17:2022 の題は、外導体内径 6.5 mm、ねじ、50 Ω、type TNC で、動作周波数は 11 GHz までです。ねじの呼びは、別の資料が 7/16-28 UNEF と書きます。BNC のバヨネットとは、掛かり合う相手ではありません。標準の 11 GHz、拡張や TNCA の 18 GHz、市販系列の 4 GHz と 10 GHz は、一つの上限にしません。50 Ω と 75 Ω の見分けは [TNC の 50 Ω と 75 Ω]({{ '/learn/tnc-50-75/' | relative_url }}) です。振動試験の条件の文字と、バヨネットとの違いは [BNCとTNC]({{ '/learn/bnc-tnc/' | relative_url }}) です。ねじの呼びが 1/4-36 の SMA とも、掛かり合う相手ではありません。大きさ、周波数、トルク、アダプタは [SMAとTNC]({{ '/learn/sma-tnc/' | relative_url }}) です。5/8-24 の N 型とも、山は掛かり合いません。ねじ、大きさ、周波数、電力、屋外、アダプタは [N型とTNC]({{ '/learn/n-tnc/' | relative_url }}) です。

## F型 {#f-type}

<p class="term-en">type F／F型接栓</p>

ねじ結合で、主に 75 Ω のケーブル網に使う同軸コネクタです。IEC 61169-24 の題が、type F です。差し込む側は、別の規格が type F-Quick と呼びます。テレビの案内では、ネジ式、プッシュ式、L 型、中継が分かれます。フィードスルーでは、ケーブルの芯線がオスの接触子になります。周波数の行は、1 GHz、2 GHz、3 GHz、6 GHz に分かれます。一つの上限にはしません。種類、S-5C-FB や S-4C-FB との関係は [F型コネクタ]({{ '/learn/f-type/' | relative_url }})、バヨネットの BNC との使い分けは [F型とBNC]({{ '/learn/f-bnc/' | relative_url }})、ねじの N 型との使い分けは [F型とN型]({{ '/learn/f-n/' | relative_url }}) です。F 型を、小さい BNC や、75 Ω の BNC や、小さい N や、75 Ω の N とは呼びません。

## RP-SMA {#rp-sma}

<p class="term-en">reverse polarity SMA</p>

SMA のねじ結合を残したまま、中心のピンとソケットを入れ替えた界面を、資料が RP-SMA と呼びます。極性という語は、その資料では正と負の電圧を指しません。標準では内ねじの側にピンがあり、RP として広く書かれるものでは内ねじの側がソケットです。オスという一語では、ピンの有無は決まりません。別の部品図は、同じ題名で左ねじを指定します。右ねじ同士ではナットが掛かりえても、中心はピン同士かソケット同士です。見分けは [SMA と RP-SMA]({{ '/learn/sma-rp-sma/' | relative_url }}) です。

## QMA {#qma}

<p class="term-en">type QMA</p>

クイックロックの 50 Ω です。IEC 61169-50:2014 の題は、外導体の内径 4,11 mm、クイックロック、type QMA で、動作範囲は 6 GHz までです。Rosenberger の製品案内は、周波数範囲を DC–18 GHz、SMA とは嵌合しない、と書きます。6 と 18 を一つの上限にはしません。ねじの SMA は、IEC 61169-15 の題が外導体の内径 4,13 mm です。見分けは [QMAとSMA]({{ '/learn/qma-sma/' | relative_url }}) です。

## 小型RFコネクタ {#small-rf}

<p class="term-en">MCX, MMCX, U.FL, MHF, SMP, Mini-SMP</p>

SMA より小さい同軸の界面です。MCX と MMCX はスナップオンです。U.FL と、流通で IPEX と呼ばれる MHF は、基板へ押し込む系列です。SMP と Mini-SMP は、基板間にも使う押し込みです。嵌合高さ、中心がピンか穴か、50 Ω か 75 Ω か、保持の強さは、図面の行で分かれます。IEC の MCX は動作周波数の範囲を 3 GHz、MMCX は 6 GHz までと書きます。カタログは、それと違う行も置きます。比較は [小型RFコネクタ]({{ '/learn/small-rf-connectors/' | relative_url }}) です。

## 同軸ケーブル {#coax}

<p class="term-en">coaxial cable</p>

中心導体、誘電体、外部導体を、同じ軸に重ねた伝送路です。「同」は同じ軸、という意味で、中心導体と外部導体が同じ中心線を共有します。外部導体が信号の戻り経路と遮蔽を兼ねます。電源線と違い、断面の寸法比と誘電体で特性インピーダンスが決まります。電気の高周波の波を運び、光を運ぶ光ファイバーとは媒体が違います。比較は [同軸と光ファイバー]({{ '/learn/compare/coax-vs-fiber/' | relative_url }}) です。呼びごとの並びは [ケーブルの種類]({{ '/learn/cable-types/' | relative_url }})、RG-174、RG-316、RG-58 の読み分けは [RG-174・RG-316・RG-58]({{ '/learn/rg-174-316-58/' | relative_url }})、LMR-200、LMR-240、LMR-400 の読み分けは [LMR-200・LMR-240・LMR-400]({{ '/learn/lmr-200-240-400/' | relative_url }}) です。会話は [第2話]({{ '/manga/02-coax-fiber/' | relative_url }}) と、名前の意味の [第3話]({{ '/manga/03-same-axis/' | relative_url }}) です。

## LMR {#lmr}

<p class="term-en">LMR-200, LMR-240, LMR-400</p>

Times Microwave Systems の低損失フレキシブル同軸の呼びです。データシートは、LMR の名の横に登録商標の ® を置きます。LMR-200、LMR-240、LMR-400 は、いずれも 50 Ω で、誘電体は発泡ポリエチレン、外部導体はアルミテープとその外のすずめっき銅の編組です。外径、減衰、曲げ半径は、三本で揃いません。読み分けは [LMR-200・LMR-240・LMR-400]({{ '/learn/lmr-200-240-400/' | relative_url }}) です。呼びを広く並べた一覧の LMR-400 は [ケーブルの種類]({{ '/learn/cable-types/' | relative_url }}) です。

## 光ファイバー {#fiber}

<p class="term-en">optical fiber</p>

ガラス、またはプラスチックのコアと、それより光の進み方が違うクラッドで、光を閉じ込めて運ぶ線です。同軸が運ぶ電気の高周波の波とは、媒体が違います。電磁ノイズをほとんど受けず、長い距離の通信に向くことが多いです。急な曲げや、端面の汚れで光が漏れます。テレビのアンテナ端子や、50 Ω の計測ポートの代わりではありません。比較は [同軸と光ファイバー]({{ '/learn/compare/coax-vs-fiber/' | relative_url }}) です。会話は [第2話]({{ '/manga/02-coax-fiber/' | relative_url }}) です。

## 特性インピーダンス {#impedance}

<p class="term-en">characteristic impedance</p>

十分に長い伝送路が、信号から見て持つインピーダンスです。計測と無線では 50 Ω が基準になることが多く、映像の一部は 75 Ω です。途中でこの値が乱れると、その点で反射が戻ります。オームが違うものを、形が合うからといって混ぜません。径と比誘電率の式、50 Ω と 75 Ω の読み分けは [特性インピーダンス]({{ '/learn/impedance/' | relative_url }}) です。テレビの受信が同軸である話は [第4話]({{ '/manga/04-tv-coax/' | relative_url }}) です。

## VSWR {#vswr}

<p class="term-en">voltage standing wave ratio／電圧定在波比</p>

入射した波と、反射して戻った波が干渉してできる、電圧の山と谷の比です。1.0 が無反射に相当し、大きいほど反射が多い、と読みます。成績表の定番ですが、リターンロスとは数字の向きが違います。式と換算表は [VSWR とリターンロス]({{ '/learn/vswr-return-loss/' | relative_url }}) です。数値を入れて換算する電卓は [VSWR・リターンロス変換と反射係数・同軸ケーブル損失の計算]({{ '/learn/calculator/#reflect' | relative_url }}) です。大きさと位相を円の上で見る話は [第12話]({{ '/manga/12-smith-chart/' | relative_url }}) です。会話はフィクション演出です。

## リターンロス {#return-loss}

<p class="term-en">return loss／反射損失</p>

反射の大きさをデシベルで表したものです。値が大きいほど、反射は小さいです。20 dB は 10 dB より反射が小さい、という向きを取り違えないでください。VSWR と読み替えできます。目安として、VSWR 1.5 はおよそ 14 dB です。換算表は [VSWR とリターンロス]({{ '/learn/vswr-return-loss/' | relative_url }}) です。

## 挿入損失 {#insertion-loss}

<p class="term-en">insertion loss</p>

アッセンブリを経路に入れたことで、先へ届く信号がどれだけ減るかです。長さ、周波数、誘電体、導体の表面に左右されます。反射とは別の項目です。反射が良くても、長ければ挿入損失は増えます。ケーブル単体の長さあたりは減衰量で、dB/m や dB/100 m で読みます。単位と計算例は [同軸ケーブルの損失]({{ '/learn/cable-loss/' | relative_url }}) です。周波数と長さの概算は [電卓]({{ '/learn/calculator/#cable' | relative_url }}) です。反射との切り分けは [VSWR とリターンロス]({{ '/learn/vswr-return-loss/' | relative_url }}) です。具体的な dB は、各メーカーのデータシートを見てください。

## 遮断周波数 {#cutoff}

<p class="term-en">cutoff frequency</p>

このサイトでは、同軸が意図した基本モード以外を通し始めるあたりの周波数、という学習用の意味で使います。断面が大きい系列ほど、この上限は低くなりやすいです。カタログに書かれた「何 GHz まで」の背景であり、その製品の保証上限そのものではありません。概算式と、資料ごとの数字の読み分けは [使用周波数の上限]({{ '/learn/frequency-limit/' | relative_url }}) です。

## 表皮効果 {#skin-effect}

<p class="term-en">skin effect</p>

周波数が高いほど、電流が導体の表面近くを流れる現象です。めっきの種類と、表面の荒れが損失に効き始める理由になります。直流の導通を測っても、この効果は見えません。誘電体の損失と並べた入口は [同軸ケーブルの損失]({{ '/learn/cable-loss/' | relative_url }}) です。

## 位相整合 {#phase-match}

<p class="term-en">phase matching</p>

複数本の電気的な長さを、指定した周波数で揃えることです。定規の長さが同じでも、誘電体の速度係数が違えば位相は揃いません。半導体試験や多チャンネルの計測で、組として図面に出ます。一本だけ替えると、組は崩れます。温度と曲げで位相が動く読み方は [同軸ケーブルの位相安定性]({{ '/learn/phase-stability/' | relative_url }}) です。

## PIM {#pim}

<p class="term-en">passive intermodulation／受動相互変調</p>

二つ以上の送信波が、緩い金属接触や腐食、磁性体などの非線形で混ざり、別の周波数になる現象です。落ち先が受信帯だと、受信の邪魔をします。基地局のように送受が近い受動経路で問題になります。導通チェックや小さな信号の VSWR だけでは見つからず、コネクタと端末を組んだアッセンブリで初めて意味を持ちます。7/16 と 4.3-10 の試験条件の行は [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。4.1-9.5 と 4.3-10 で出典が分かれる行は [4.1-9.5と4.3-10]({{ '/learn/41-95-43-10/' | relative_url }}) です。7/16 と 4.1-9.5 で出典が分かれる行は [7/16と4.1-9.5]({{ '/learn/7-16-41-95/' | relative_url }}) です。N 型と 7/16 で出典が分かれる行は [N型と7/16]({{ '/learn/n-7-16/' | relative_url }}) です。N 型と 4.3-10 で出典が分かれる行は [N型と4.3-10]({{ '/learn/n-43-10/' | relative_url }}) です。N 型と 4.1-9.5 で出典が分かれる行は [N型と4.1-9.5]({{ '/learn/n-41-95/' | relative_url }}) です。4.3-10 と NEX10 で出典が分かれる行は [4.3-10とNEX10]({{ '/learn/43-10-nex10/' | relative_url }}) です。7/16 と NEX10 で出典が分かれる行は [7/16とNEX10]({{ '/learn/7-16-nex10/' | relative_url }}) です。N 型と NEX10 で出典が分かれる行は [N型とNEX10]({{ '/learn/n-nex10/' | relative_url }}) です。4.1-9.5 と NEX10 で出典が分かれる行は [4.1-9.5とNEX10]({{ '/learn/41-95-nex10/' | relative_url }}) です。

## セミリジッドケーブル {#semi-rigid}

<p class="term-en">semi-rigid cable</p>

外部導体が金属管で、手で容易には曲がらない同軸です。形が決まり、編組の開口がありません。所定の形へ一度フォーミングすることが多く、繰り返しの曲げには向きません。対して、編組を使って曲がるフレキシブルと、その中間のセミフレキがあります。同じコネクタでも、このどれかで別のアッセンブリです。呼びごとのインピーダンスと損失の概数は [ケーブルの種類]({{ '/learn/cable-types/' | relative_url }})、遮蔽の読み方は [同軸ケーブルのシールド]({{ '/learn/shielding/' | relative_url }}) です。

## 誘電体 {#dielectric}

<p class="term-en">dielectric</p>

中心導体と外部導体のあいだの絶縁体です。PTFE の充実、発泡、空気に近い構造があります。損失、耐電力、温度による位相の変化、信号の速度に効きます。コネクタの内部が空気誘電体か PTFE かも、系列の違いとして出てきます。SMA と、3.5 mm・2.92 mm の分かれは [互換のページ]({{ '/learn/sma-35-292-compat/' | relative_url }}) です。

## シールド {#shield}

<p class="term-en">shield／外部導体</p>

外部導体のうち、外へ漏らさず、外から入れないはたらきを指してシールドと呼ぶことが多いです。編組、横巻、金属箔、それらの重ね、金属管で構造が違います。同時に信号の戻り経路でもあるので、途中で切れたり乱れたりすると、反射と不要な放射の両方になります。構造と、dB の読み方は [同軸ケーブルのシールド]({{ '/learn/shielding/' | relative_url }}) です。

## 伝達インピーダンス {#transfer-impedance}

<p class="term-en">transfer impedance</p>

シールドのこちら側の電流が、向こう側に、単位長さあたりどれだけの長手方向の電圧を誘起するかです。単位は Ω/m で、資料は mΩ/m で書くことが多いです。小さいほど、同じ電流に対する漏れと入りは小さい側です。遮蔽効果の dB とは、良い側の向きが逆です。定義と、編組と金属管で周波数の向きが分かれることは [同軸ケーブルのシールド]({{ '/learn/shielding/' | relative_url }}) です。

## 遮蔽減衰量 {#screening-attenuation}

<p class="term-en">screening attenuation／シールディング効果</p>

入った電力に対して、外へ出うる電力がどれだけ小さいかを、デシベルで表した量です。大きいほど、漏れは小さい側です。挿入損失の dB とは向きが逆で、伝達インピーダンスとも単位が違います。電気的に短い試料の dB を、長いケーブルの dB とそのまま比べません。読み分けは [同軸ケーブルのシールド]({{ '/learn/shielding/' | relative_url }}) です。

## Kコネクタ {#k-connector}

<p class="term-en">K connector／2.92 mm</p>

2.92 mm の精密同軸コネクタの呼びです。帯域名の K（おおよそ 18–27 GHz）とは別の言葉です。空気を誘電体にする系列で、SMA および 3.5 mm と機械的に嵌合しうることがあります。差さること、相手の周波数まで使えること、精密側の界面を傷めないことは、別です。整理は [SMA・3.5 mm・2.92 mm の互換]({{ '/learn/sma-35-292-compat/' | relative_url }}) です。帯域との違いは [規格・周波数]({{ '/spectrum/' | relative_url }})、名前の経緯は [第11話]({{ '/manga/11-oldfield-k/' | relative_url }}) です。会話はフィクション演出です。2.4 mm と 1.85 mm とは、ねじが違って直接は嵌合しません。[2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。2.92 mm と 2.4 mm のあいだのねじ、アダプタ、見分けは [2.92 mm と 2.4 mm]({{ '/learn/2-92-24/' | relative_url }}) です。

## 2.4 mm {#connector-2-4}

<p class="term-en">2.4 mm connector</p>

外導体の呼びが 2.4 mm の、ねじ結合の精密同軸です。確認した資料のインピーダンスは 50 Ω で、動作の行は 50 GHz までと置く例が並びます。1.85 mm（V）と機械的に嵌合しうることがあります。SMA、3.5 mm、2.92 mm とはねじが違い、直接は嵌合しません。50 GHz を、別の資料のモードフリーの数字と一つの上限にはしません。ねじ、周波数、ピン位置は [2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。2.92 mm とのあいだは [2.92 mm と 2.4 mm]({{ '/learn/2-92-24/' | relative_url }}) です。経緯は [第15話]({{ '/manga/15-botka-24mm/' | relative_url }}) です。会話はフィクション演出で、発明者とは断定しません。

## Vコネクタ {#v-connector}

<p class="term-en">V connector／1.85 mm</p>

1.85 mm の精密同軸を、資料が V とも呼びます。帯域名の V（おおよそ 40–75 GHz）とは別の言葉です。Anritsu の資料は、行の名を V（1.85 mm）とします。2.4 mm と機械的に嵌合しうることがあります。周波数は、資料が 60 GHz、65 GHz、67 GHz、70 GHz などを置きます。一つの上限にはしません。呼び名の由来と発明者は、この用語集では決めません。ねじ、ピン位置、出典ごとの数字は [2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。1.0 mm とは、ねじが違って直接は嵌合しません。あいだは [1.85 mm と 1.0 mm]({{ '/learn/1-85-10/' | relative_url }})、項は [1.0 mm（W）](#connector-1-0) です。1.35 mm とも、ねじが違って直接は嵌合しません。あいだは [1.35 mm]({{ '/learn/1-35/' | relative_url }})、項は [1.35 mm（E）](#connector-1-35) です。0.8 mm とも、ねじが違って直接は嵌合しません。あいだは [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }})、項は [0.8 mm](#connector-0-8) です。帯域との違いは [規格・周波数]({{ '/spectrum/' | relative_url }}) です。

## 1.35 mm（E） {#connector-1-35}

<p class="term-en">1.35 mm connector／E connector</p>

外導体の呼びが 1.35 mm の、ねじ結合の精密同軸です。資料が E や E Connector とも呼びます。帯域名の E とは別の言葉です。確認した公開案内のインピーダンスは 50 Ω です。動作周波数は、公開要旨が 90 GHz までと書き、別の案内が 90 GHz と 90（92）GHz を置きます。一つの上限にはしません。1.85 mm（V）の組にも、1.0 mm（W、W1）の組にも入りません。ねじが違うので、直接は嵌合しません。あいだはアダプタです。正式な商標名と、経緯と、発明者は、この用語集では決めません。ねじ、アダプタ、出典ごとの数字は [1.35 mm と 1.85 mm・1.0 mm]({{ '/learn/1-35/' | relative_url }}) です。0.8 mm とも、ねじが違って直接は嵌合しません。あいだは [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }})、項は [0.8 mm](#connector-0-8) です。隣の項は [Vコネクタ](#v-connector) と [1.0 mm（W）](#connector-1-0) です。帯域との違いは [規格・周波数]({{ '/spectrum/' | relative_url }}) です。

## 1.0 mm（W） {#connector-1-0}

<p class="term-en">1.0 mm connector／W connector／W1</p>

外導体の呼びが 1.0 mm の、ねじ結合の精密同軸です。資料が W や W1 とも呼びます。帯域名の W（おおよそ 75–110 GHz）とは別の言葉です。確認した資料のインピーダンスは 50 Ω で、動作の行は 110 GHz までと置く例が並びます。110 を、アダプタ自身の行や、理想化した計算と一つの上限にはしません。嵌合先は、読んだ表ではこの系列だけです。1.85 mm（V）や 2.4 mm とは、ねじが違って直接は嵌合しません。あいだはアダプタです。1.35 mm とも、ねじが違って直接は嵌合しません。0.8 mm とも、ねじが違って直接は嵌合しません。正式な商標名と、経緯と、発明者は、この用語集では決めません。ねじ、アダプタ、出典ごとの数字は [1.85 mm と 1.0 mm]({{ '/learn/1-85-10/' | relative_url }}) です。1.35 mm とのあいだは [1.35 mm]({{ '/learn/1-35/' | relative_url }})、項は [1.35 mm（E）](#connector-1-35) です。0.8 mm とのあいだは [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }})、項は [0.8 mm](#connector-0-8) です。1.85 mm の項は [Vコネクタ](#v-connector) です。帯域との違いは [規格・周波数]({{ '/spectrum/' | relative_url }}) です。

## 0.8 mm {#connector-0-8}

<p class="term-en">0.8 mm connector／type 0,8</p>

外導体の呼びが 0.8 mm の、ねじ結合の精密同軸です。資料が type 0,8 とも書きます。帯域名の D とは別の言葉です。確認した公開案内のインピーダンスは 50 Ω です。動作周波数は、公開要旨が 145 GHz までと書き、別の案内が 145 GHz と 167 GHz を置きます。記事は、理論上の空気の遮断を約 166 GHz、定格の欄を未定、と置きます。一つの上限にはしません。1.0 mm（W、W1）の組にも、1.35 mm（E）の組にも、1.85 mm（V）の組にも入りません。ねじが違うので、直接は嵌合しません。あいだはアダプタです。正式な商標名と、経緯と、発明者は、この用語集では決めません。ねじ、アダプタ、出典ごとの数字は [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }}) です。隣の項は [1.0 mm（W）](#connector-1-0) と [1.35 mm（E）](#connector-1-35) です。帯域との違いは [規格・周波数]({{ '/spectrum/' | relative_url }}) です。

## 嵌合トルク {#torque}

<p class="term-en">mating torque</p>

コネクタを締める回転力です。手加減ではなく、トルクレンチで管理する系列があります。締め不足は接触の不安定や PIM、締めすぎは界面の変形につながります。確認できた例は [コネクタの種類]({{ '/learn/connector-types/' | relative_url }}) と [数値早見]({{ '/learn/quick-reference/' | relative_url }}) にあります。資料で値が違うときの読み分けは [コネクタの取り扱い]({{ '/learn/connector-care/' | relative_url }}) です。この用語集には表を置きません。実際の値は各メーカーの仕様です。最終的には、図面とメーカー指定に従います。

## ピン深さ {#pin-depth}

<p class="term-en">pin depth</p>

中心導体が、相手と当たる合わせ面に対して、どれだけ引っ込み、または突き出しているかです。突き出しは相手を傷つけ、引っ込みすぎは接触の隙間になります。ダイヤルゲージとマスタで見ます。ミリメートルの許容は系列と製品で違うので、この用語集には置きません。見方は [コネクタの取り扱い]({{ '/learn/connector-care/' | relative_url }}) です。SMA を 3.5 mm や 2.92 mm へ差すときのピン径とピン位置は [互換のページ]({{ '/learn/sma-35-292-compat/' | relative_url }}) です。2.4 mm と 1.85 mm の窓は [2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。1.0 mm の窓は [1.85 mm と 1.0 mm]({{ '/learn/1-85-10/' | relative_url }}) です。1.35 mm の窓は [1.35 mm]({{ '/learn/1-35/' | relative_url }}) です。0.8 mm の窓は [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }}) です。

## 嵌合寿命 {#mating-cycles}

<p class="term-en">mating cycles</p>

コネクタを、差し込んで外すことを繰り返せる回数の目安です。資料が書くのは、耐久の下限や、特定のポートの例であることが多いです。傷んだあともその回数まで使える、という意味ではありません。確認できた例は [コネクタの取り扱い]({{ '/learn/connector-care/' | relative_url }}) です。

## コネクタセーバー {#connector-saver}

<p class="term-en">connector saver</p>

計測器のテストポートを守るために、ポートとケーブルのあいだへ挟む短いアダプタです。ポートの代わりに摩耗する側であり、アッセンブリそのものではありません。傷んだセーバーは、次に差すコネクタを傷めます。位置づけは [コネクタの取り扱い]({{ '/learn/connector-care/' | relative_url }}) です。

## 差動伝送 {#differential}

<p class="term-en">differential signaling</p>

対になった二本の線で、向きが逆の信号を運ぶやり方です。受け側は二本の差を読むので、両方に同じように乗った雑音を消しやすいです。USB のデータ線に使われます。同軸は、中心導体と外部導体の一本の伝送路で、差動の対とは構造が違います。

## USB Type-C {#usb-c}

<p class="term-en">USB Type-C</p>

USB のコネクタの形の一つで、上下を気にせず差せることが多いプラグです。ケーブルの中は、電源や、対になったデータ線などが束になっています。見た目が同じでも、中の線の数や、通せる速度は製品と規格で違います。高周波の同軸アッセンブリの代わり、ではありません。比較は [同軸と USB-C]({{ '/learn/compare/coax-vs-usbc/' | relative_url }}) です。殻だけ Type-C にしても充電できない話は [第5話]({{ '/manga/05-typec-shell/' | relative_url }}) です。

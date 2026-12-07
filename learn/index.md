---
layout: default
title: "高周波コネクタと同軸ケーブルの学習ガイド"
description: "SMA・N型・BNC、N型とSMAの違い、SMAとBNCの違い、SMAとTNCの違い、N型とBNCの違い、N型とTNCの違い、N型と7/16 DINの違い、N型の50Ωと75Ω、QMAとSMAの違い、7/16と4.3-10の違い、4.1-9.5と4.3-10の違い、7/16 DINと4.1-9.5の違い、N型と4.3-10の違い、N型と4.1-9.5の違い、4.3-10とNEX10の違い、7/16 DINとNEX10の違い、4.1-9.5とNEX10の違い、BNCの50Ωと75Ω、BNCとTNCの違い、TNCの50Ωと75Ω、F型コネクタ（F型接栓）、F型とBNCの違い、F型とN型の違い、SMAと3.5mm・2.92mmの互換、2.4mmと1.85mm（Vコネクタ）の互換、2.92mm（Kコネクタ）と2.4mmの互換、1.85mm（V）と1.0mm（W）の互換、1.35mm（E）と1.85mm・1.0mmの違い、0.8mmと1.0mm（W）の互換、SMAとRP-SMA、MCX・MMCX・U.FLなどの小型RFコネクタ、VSWR、特性インピーダンス、RG-174・RG-316・RG-58の違い、LMR-200・LMR-240・LMR-400の違い、ケーブル損失、シールド、位相安定、アッセンブリの検査まで、高周波コネクタと同軸ケーブルの学習ページをまとめています。"
lastmod: 2026-12-07
permalink: /learn/
---

{% include learn-nav.html %}

# 高周波コネクタと同軸ケーブルの学習ガイド

公開情報の範囲で、高周波コネクタと同軸ケーブルアッセンブリを読むための三段階です。本と資格の置き方は、別ページの学び方にまとめています。募集案内でも、課程の申込でもありません。

<div class="card-grid">
  <article class="card">
    <h2>入門</h2>
    <p>同軸とは何か、なぜ 50 Ω が基準になりやすいのか、一本のアッセンブリのどこを見るか。</p>
    <p><a href="{{ '/learn/beginner/' | relative_url }}">入門へ</a></p>
  </article>
  <article class="card">
    <h2>現場の見方</h2>
    <p>図面、端末、トルク、外観、電気試験。一本が仕上がるときに、何が合否の材料になるか。</p>
    <p><a href="{{ '/learn/field/' | relative_url }}">現場の見方へ</a></p>
  </article>
  <article class="card">
    <h2>深掘り</h2>
    <p>反射と損失の読み替え、系列と周波数、位相整合、PIM、嵌合させてはいけない組み合わせ。</p>
    <p><a href="{{ '/learn/master/' | relative_url }}">深掘りへ</a></p>
  </article>
  <article class="card">
    <h2>アッセンブリの構造と製作工程</h2>
    <p>ケーブル、コネクタ、ブーツや熱収縮、ラベル。仕様、切断、端末、はんだ・圧着・クランプ、検査です。値は資料で異なり、最終的には図面とメーカー指定に従います。</p>
    <p><a href="{{ '/learn/assembly-basics/' | relative_url }}">構造と製作工程へ</a></p>
  </article>
  <article class="card">
    <h2>アッセンブリの検査と測定</h2>
    <p>外観と寸法、導通、絶縁抵抗と耐電圧、VSWR とリターンロス、挿入損失、必要なときの位相、TDR です。値は学習用の概略で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/assembly-testing/' | relative_url }}">検査と測定へ</a></p>
  </article>
  <article class="card">
    <h2>コネクタの取り扱い</h2>
    <p>締付トルクの目安、トルクレンチの回し方、清掃と点検、ピン深さ、嵌合寿命、コネクタセーバーです。値は資料で異なり、最終的には図面とメーカー指定に従います。</p>
    <p><a href="{{ '/learn/connector-care/' | relative_url }}">コネクタの取り扱いへ</a></p>
  </article>
  <article class="card">
    <h2>コネクタの種類</h2>
    <p>SMA、N、BNC、TNC、7/16、2.92 mm など。結合、周波数の目安、用途と、確認できた嵌合トルクの例です。</p>
    <p><a href="{{ '/learn/connector-types/' | relative_url }}">コネクタの種類へ</a></p>
  </article>
  <article class="card">
    <h2>SMA・3.5 mm・2.92 mm の互換</h2>
    <p>機械的に嵌合しうること、PTFE と空気誘電体、50 Ω、使用周波数の目安、SMA を精密側へ挿すときのピン径とゲージです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/sma-35-292-compat/' | relative_url }}">互換と見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>2.4 mm と 1.85 mm（Vコネクタ）</h2>
    <p>同じねじの組で互いに嵌合しうること、SMA・3.5 mm・2.92 mm とは直接は嵌合しないこと、出典ごとの周波数の目安、精密側のピン深さです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/2-4-185/' | relative_url }}">互換と見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>2.92 mm（K）と 2.4 mm</h2>
    <p>別の嵌合の組で、ねじが違い直接は嵌合しないこと。2.92 mm は SMA・3.5 mm と同じ組、2.4 mm は 1.85 mm（V）と同じ組です。あいだはアダプタ、出典ごとの周波数、精密界面の注意です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/2-92-24/' | relative_url }}">互換と見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>1.85 mm（V）と 1.0 mm（W）</h2>
    <p>別の嵌合の組で、ねじが違い直接は嵌合しないこと。1.85 mm は 2.4 mm と同じ組、1.0 mm はその組に入りません。あいだはアダプタ、出典ごとの周波数、精密界面の注意です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/1-85-10/' | relative_url }}">互換と見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>1.35 mm（E）と 1.85 mm・1.0 mm</h2>
    <p>1.35 mm は 1.85 mm（V）とも 1.0 mm（W、W1）とも別の嵌合の組で、ねじが違い直接は嵌合しません。1.85 mm は 2.4 mm と同じ組です。あいだはアダプタ、出典ごとの周波数、精密界面の注意です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/1-35/' | relative_url }}">違いと見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>0.8 mm と 1.0 mm（W）</h2>
    <p>別の嵌合の組で、ねじが違い直接は嵌合しないこと。1.0 mm は 1.85 mm の組にも 1.35 mm にも入らず、0.8 mm もそれらの組に入りません。あいだはアダプタ、出典ごとの周波数、精密界面の注意です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/0-8-10/' | relative_url }}">互換と見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>SMA と RP-SMA</h2>
    <p>外ねじと内ねじ、中心のピンとソケット、オス・メスの呼び方、無線LANで使われてきた規制の経緯、誤って嵌合したときの問題です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/sma-rp-sma/' | relative_url }}">違いと見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>QMA と SMA</h2>
    <p>クイックロックとねじ、外導体内径 4.11 mm、互いに嵌合しないことと変換アダプタ、規格の 6 GHz と製品案内の 18 GHz、実装密度、嵌合回数です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/qma-sma/' | relative_url }}">違いと見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>N型とSMA</h2>
    <p>ねじの呼び、外導体内径、結合ナットの二面幅、周波数と電力の目安、屋外のシール、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-sma/' | relative_url }}">違いと見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>SMA と BNC</h2>
    <p>ねじ結合とバヨネット、直接は嵌合しないこと、変換アダプタ、出典ごとの周波数、50 Ω と 75 Ω、着脱とトルクです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/sma-bnc/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>N型とBNC</h2>
    <p>ねじ結合とバヨネット、直接は嵌合しないこと、変換アダプタ、出典ごとの周波数と電力、50 Ω と 75 Ω、屋外と着脱の速さです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-bnc/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>N型とTNC</h2>
    <p>どちらもねじ結合であること、5/8-24 と 7/16-28、外導体内径 7 mm と 6.5 mm、直接は嵌合しないこと、変換アダプタ、出典ごとの周波数と電力とトルク、屋外のシールです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-tnc/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>N型と7/16 DIN</h2>
    <p>どちらもねじ結合であること、5/8-24 と M29×1.5、外導体内径 7 mm と 16 mm、直接は嵌合しないこと、変換アダプタ、出典ごとの周波数と電力と PIM とトルク、屋外のシールです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-7-16/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>N型の 50 Ω と 75 Ω</h2>
    <p>外導体内径 7 mm、ねじが共通でも嵌合してはいけないこと、オスピンとメスソケット、資料で分かれる使用周波数、無線・計測と映像・放送の置き場所、BNC との違いです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-50-75/' | relative_url }}">違いと見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>7/16 と 4.3-10</h2>
    <p>外導体内径 16 mm と 10 mm、ねじと手締めとクイックロック、規格の上限とメーカー資料の上限、推奨トルク、大きさ、PIM、N型、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/7-16-43-10/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>4.1-9.5 と 4.3-10</h2>
    <p>同じ移動通信の現場で並ぶこと、互いに直接の嵌合相手ではないこと、外導体内径 9,5 mm と 10 mm、ねじの呼びが M20×1 でも近い寸法を嵌合に読まないこと、出典ごとの周波数と電力と PIM とトルク、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/41-95-43-10/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>7/16 DIN と 4.1-9.5</h2>
    <p>同じ移動通信の現場で並ぶこと、互いに直接嵌合しないこと、外導体内径 16 mm と 9,5 mm、M29×1.5 と M20×1、出典ごとの周波数と電力と PIM とトルク、屋外、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/7-16-41-95/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>N型と4.3-10</h2>
    <p>互いに直接嵌合しないこと、外導体内径 7 mm と 10 mm、5/8-24 と M20×1、4.3-10 のねじ・手締め・クイックロック、出典ごとの周波数と電力と PIM とトルク、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-43-10/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>N型と4.1-9.5</h2>
    <p>同じ通信・測定の現場で並ぶこと、互いに直接嵌合しないこと、外導体内径 7 mm と 9,5 mm、5/8-24 と M20×1、出典ごとの周波数と電力と PIM とトルク、結合の種類、屋外、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-41-95/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>4.3-10 と NEX10</h2>
    <p>互いに直接嵌合しないこと、呼びの 10 と外導体内径 10 mm・5 mm、ねじと手締めとクイックロック、出典ごとの周波数と電力と PIM とトルクとフランジ高さ、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/43-10-nex10/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>7/16 DIN と NEX10</h2>
    <p>同じ移動通信の現場で並ぶ低 PIM の界面であること、互いに直接嵌合しないこと、外導体内径 16 mm と 5,0 mm、呼びの 7 と 10、出典ごとの周波数と電力と PIM とトルク、保護された接点、屋外、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/7-16-nex10/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>N型とNEX10</h2>
    <p>同じ移動通信の現場で並ぶことがあること、互いに直接嵌合しないこと、外導体内径 7 mm と 5,0 mm、5/8-24 と M10×0.75、出典ごとの周波数と電力と PIM とトルク、結合の種類、保護された接点、屋外、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/n-nex10/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>4.1-9.5 と NEX10</h2>
    <p>同じ移動通信・DAS・スモールセルの現場で並ぶ低 PIM の界面であること、互いに直接嵌合しないこと、外導体内径 9,5 mm と 5,0 mm、呼びの数字との混同、出典ごとの周波数と電力と PIM とトルク、結合、接点の保護、屋外、変換アダプタです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/41-95-nex10/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>BNC の 50 Ω と 75 Ω</h2>
    <p>特性インピーダンス、嵌合ピン径、誘電体の見え方、混ぜたときの反射と嵌合、計測・無線と映像・放送、RG-58 と RG-59 の例です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/bnc-50-75/' | relative_url }}">違いと見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>BNC と TNC</h2>
    <p>バヨネットとねじ込み、外導体内径 6.5 mm、7/16-28、使用周波数の目安、振動試験の条件です。TNC の 50 Ω と 75 Ω は、次のページです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/bnc-tnc/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>TNC の 50 Ω と 75 Ω</h2>
    <p>IEC 61169-17 の題は 50 Ω であること、メーカー案内の 75 Ω、出典ごとの周波数、標準化された嵌合面と完全な 75 Ω、機械的な嵌合と電気の違い、部品番号での見分け、ケーブルの例です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/tnc-50-75/' | relative_url }}">違いと見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>SMA と TNC</h2>
    <p>どちらもねじ結合であること、1/4-36 と 7/16-28、外導体内径 4.13 mm と 6.5 mm、直接は嵌合しないこと、変換アダプタ、出典ごとの周波数とトルクです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/sma-tnc/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>F型コネクタ（F型接栓）</h2>
    <p>75 Ω のねじ結合、ネジ式・差込式（プッシュオン）・L型・中継、S-5C-FB や S-4C-FB との関係、芯線と締め付けと防水です。BNC との使い分けは次のページ、N 型との使い分けは、その次のページです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/f-type/' | relative_url }}">種類と見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>F型とBNC</h2>
    <p>ねじ結合とバヨネット、直接は嵌合しないこと、75 Ω 同士でも界面が違うこと、変換アダプタ、出典ごとの周波数、フィードスルーとピン、用途の重なりです。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/f-bnc/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>F型とN型</h2>
    <p>どちらもねじ結合であること、3/8-32 と 5/8-24、直接は嵌合しないこと、75 Ω の N 型は F 型ではないこと、変換アダプタ、出典ごとの周波数です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/f-n/' | relative_url }}">違いと使い分けへ</a></p>
  </article>
  <article class="card">
    <h2>小型RFコネクタ</h2>
    <p>MCX、MMCX、U.FL、IPEX（MHF）、SMP、Mini-SMP（SMPM）の寸法感、スナップオンと押し込み、基板実装の呼び方、周波数の目安です。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/small-rf-connectors/' | relative_url }}">比較と見分け方へ</a></p>
  </article>
  <article class="card">
    <h2>使用周波数の上限</h2>
    <p>TEM と TE11 のカットオフ、主要コネクタの上限の早見、ケーブルとアダプタと嵌合で定格まで使えないことがある点です。値は学習用の例で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/frequency-limit/' | relative_url }}">使用周波数の上限へ</a></p>
  </article>
  <article class="card">
    <h2>ケーブルの種類</h2>
    <p>RG-58、RG-316、RG-142、セミリジッド、LMR-400、ハンドフォーマブル、位相安定。インピーダンスと損失は学習用の概数です。</p>
    <p><a href="{{ '/learn/cable-types/' | relative_url }}">ケーブルの種類へ</a></p>
  </article>
  <article class="card">
    <h2>RG-174・RG-316・RG-58</h2>
    <p>外径、減衰、耐熱、誘電体と外被。細い二本と、太い RG-58 を、同じ資料の行のまま読み分けます。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/rg-174-316-58/' | relative_url }}">違いと選び方へ</a></p>
  </article>
  <article class="card">
    <h2>LMR-200・LMR-240・LMR-400</h2>
    <p>外径、減衰、曲げ半径、発泡ポリエチレンとアルミテープと編組。RG-58 や RG-8/9913 との関係を、データシートの行のまま読み分けます。値は学習用の目安で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/lmr-200-240-400/' | relative_url }}">違いと選び方へ</a></p>
  </article>
  <article class="card">
    <h2>同軸ケーブルの損失</h2>
    <p>減衰量と挿入損失、dB/m と dB/100 m の読み方、長さと周波数の計算例です。表皮効果と誘電損失、コネクタ損失の足し方にも触れます。値は学習用の例で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/cable-loss/' | relative_url }}">同軸ケーブルの損失へ</a></p>
  </article>
  <article class="card">
    <h2>同軸ケーブルのシールド</h2>
    <p>編組、横巻、金属箔、二重とそれ以上の層、セミリジッドとセミフレキの外導体です。遮蔽効果の dB と伝達インピーダンス、コネクタ部の注意にも触れます。値は学習用の例で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/shielding/' | relative_url }}">同軸ケーブルのシールドへ</a></p>
  </article>
  <article class="card">
    <h2>同軸ケーブルの位相安定性</h2>
    <p>位相と電気長、温度による PTFE の相転移、曲げと振動、位相を揃える組です。ppm と度の読み方にも触れます。値は学習用の例で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/phase-stability/' | relative_url }}">同軸ケーブルの位相安定性へ</a></p>
  </article>
  <article class="card">
    <h2>特性インピーダンス</h2>
    <p>内導体の外径、外導体の内径、誘電体の比誘電率で決まること。50 Ω と 75 Ω の使い分けと、混ぜたときの反射です。値は学習用の概数で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/impedance/' | relative_url }}">特性インピーダンスへ</a></p>
  </article>
  <article class="card">
    <h2>ツールと数値の早見</h2>
    <p>トルクレンチ、ゲージ、VNA、ストリップ、かしめ。嵌合トルク、確認できた二面幅、VSWR とリターンロスの対応です。</p>
    <p><a href="{{ '/learn/quick-reference/' | relative_url }}">早見を開く</a></p>
  </article>
  <article class="card">
    <h2>VSWR とリターンロス</h2>
    <p>反射係数、VSWR、リターンロスの関係と換算表です。挿入損失は、長さと周波数で増える考え方にとどめ、具体値はデータシートを見ます。</p>
    <p><a href="{{ '/learn/vswr-return-loss/' | relative_url }}">VSWR とリターンロスへ</a></p>
  </article>
  <article class="card">
    <h2>電卓</h2>
    <p>VSWR、リターンロス、反射係数、ミスマッチ損失、反射電力の変換です。同軸ケーブルは、周波数と長さから減衰の概算を出します。値は学習用の概算で、製品の保証値ではありません。</p>
    <p><a href="{{ '/learn/calculator/' | relative_url }}">電卓を開く</a></p>
  </article>
  <article class="card">
    <h2>学び方</h2>
    <p>電気・機械・接合・品質の重なり、段階ごとの本、資格は道具であること。法律上の必須免許がある、とは書いていません。</p>
    <p><a href="{{ '/learn/study/' | relative_url }}">本・学問・資格へ</a></p>
  </article>
</div>

業界の文脈を先に置くなら、[業界を知る]({{ '/industry/' | relative_url }}) から入ってください。言葉だけ先に揃えるなら [用語集]({{ '/glossary/' | relative_url }}) です。

## 比べる・会話で読む

<div class="card-grid">
  <article class="card">
    <h2>同軸と USB-C</h2>
    <p>どちらが上かではなく、運ぶものと断面が違う、という比較です。</p>
    <p><a href="{{ '/learn/compare/coax-vs-usbc/' | relative_url }}">比較を読む</a></p>
  </article>
  <article class="card">
    <h2>同軸と光ファイバー</h2>
    <p>電気の高周波の波と、光。同じ「線」でも、損失と距離とノイズの出方が違います。</p>
    <p><a href="{{ '/learn/compare/coax-vs-fiber/' | relative_url }}">比較を読む</a></p>
  </article>
  <article class="card">
    <h2>学習マンガ</h2>
    <p>このサイトの自作の会話です。第1話から第15話まで、一話につき一つのテーマです。第7話から第15話は偉人シリーズです。年代順は <a href="{{ '/manga/great-people/' | relative_url }}">年表</a> にまとめています。</p>
    <p><a href="{{ '/manga/' | relative_url }}">マンガの一覧へ</a> · <a href="{{ '/manga/great-people/' | relative_url }}">偉人シリーズの年表</a> · <a href="{{ '/manga/07-espenschied-affel/' | relative_url }}">第7話</a> · <a href="{{ '/manga/08-paul-neill/' | relative_url }}">第8話</a> · <a href="{{ '/manga/09-heaviside/' | relative_url }}">第9話</a> · <a href="{{ '/manga/10-bnc-name/' | relative_url }}">第10話</a> · <a href="{{ '/manga/11-oldfield-k/' | relative_url }}">第11話</a> · <a href="{{ '/manga/12-smith-chart/' | relative_url }}">第12話</a> · <a href="{{ '/manga/13-sma-origin/' | relative_url }}">第13話</a> · <a href="{{ '/manga/14-renihan-35mm/' | relative_url }}">第14話</a> · <a href="{{ '/manga/15-botka-24mm/' | relative_url }}">第15話</a></p>
  </article>
</div>

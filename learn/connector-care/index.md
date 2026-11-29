---
layout: default
title: "高周波コネクタの締め付けトルクと取り扱い（SMA・N型・ピン深さ）"
description: "SMAやN型など高周波コネクタの締付トルクの目安、トルクレンチ、清掃、外観点検、ピン深さゲージ、嵌合寿命、コネクタセーバーを整理します。値は資料で異なり、最終的には図面とメーカー指定に従います。"
lastmod: 2026-11-29
permalink: /learn/connector-care/
---

{% include learn-nav.html %}

# 高周波コネクタの締め付けトルクと取り扱い（SMA・N型・ピン深さ）

[現場の見方]({{ '/learn/field/' | relative_url }}) の「トルクと嵌合」を、締める力、清掃、点検、ピン深さ、何回差せるか、ポートを守る短いアダプタに分けて読みます。作業手順の社内標準ではなく、計測器メーカーのコネクタケアと、コネクタメーカーの技術資料から取った学習用の整理です。個別の製品が保証する値ではありません。

数値は、資料のあいだで一致しないことがあります。このページは、その差を消さずに並べます。最終的には、図面とメーカー指定に従います。

系列の名前と周波数の目安は [コネクタの種類]({{ '/learn/connector-types/' | relative_url }}) です。工具の二面幅と、短い早見は [数値早見]({{ '/learn/quick-reference/' | relative_url }}) です。反射の読み方は [VSWR とリターンロス]({{ '/learn/vswr-return-loss/' | relative_url }}) です。

## 推奨の締付トルクは、資料で分かれる

次の表は、公開資料が推奨、またはレンチの設定として書く値です。1 N·cm は 0.01 N·m なので、56 N·cm は 0.56 N·m、90 N·cm は 0.90 N·m、135 N·cm は 1.35 N·m です。インチポンドを、資料が N·m と併記していない行で、このページが換算して推奨値にはしません。

<div class="table-scroll" markdown="1">

| 系列 | 資料が書く目安 | どこが違うか |
| --- | --- | --- |
| SMA | Keysight の SMA 用レンチは 56 N·cm（5 in-lb）。Maury の SMA 用レンチと色分けも 5 in-lb。Rosenberger はステンレス鋼または CuBe で 0.8–1.1 N·m、真鍮（CuZn）で 0.5 N·m。Cinch はステンレスを 8 inch-pounds（0.90 N·m）、真鍮を 5 inch-pounds（0.57 N·m）。Anritsu のケア資料は 0.9 N·m（8 lbf·in） | 5 in-lb 側と、0.8–1.1 N·m や 8 lbf·in 側が並ぶ。材質でも分かれる |
| 3.5 mm | Keysight の標準は 90 N·cm（8 in-lb）。Anritsu は 0.9 N·m（8 lbf·in）。Maury の該当レンチは 8 in-lb。Rosenberger の RPC-3.50 は推奨 0.80–1.10 N·m | 一点の 0.9 N·m と、幅 0.80–1.10 N·m。試験トルク 1.70 N·m は推奨ではない |
| 2.92 mm | Keysight の標準は 90 N·cm（8 in-lb）。別手順は上限の設定を 8 in-lb（0.9 N·m）と書く。Anritsu の K は 0.9 N·m。Maury は 8 in-lb。Rosenberger の RPC-2.92 は推奨 0.80–1.10 N·m | オスが SMA のとき、Keysight は 56 N·cm 側。試験トルク 1.70 N·m は推奨ではない |
| 2.4 mm | Keysight の標準は 90 N·cm（8 in-lb）。Anritsu は 0.9 N·m。Maury は 8 in-lb。Rosenberger の RPC-2.40 は推奨 0.80–1.10 N·m | シリーズ資料の試験トルクは 1.6 N·m。推奨ではない。テストポート用は別行がある |
| N | Keysight の表は 135 N·cm と 12 in-lb を併記。Anritsu は 1.35 N·m（12 lbf·in）。Maury の Type N 用は 12 in-lb。Rosenberger の RPC-N は 0.70–1.10 N·m。Amphenol RF の標準 N は 8–12 inch-pounds | 12 in-lb 前後と、0.70–1.10 N·m は重ならない。指締め、と書く注意もある |

</div>

SMA は、一つの数字に揃いません。Keysight は、SMA 用 8710-1582 を 56 N·cm（5 in-lb）、3.5 mm 用 8710-1765 を 90 N·cm（8 in-lb）とし、開口はどちらも 5/16 インチでも結合トルクは別、と書いています。オスの SMA を 3.5 mm または 2.92 mm のメスへ締めるときは 56 N·cm、オスの 3.5 mm またはオスの 2.92 mm をメスへ締めるときは 90 N·cm、と同社は分けています。Maury の製品表も、SMA 用を 5 in-lb、3.5 mm・2.92 mm・2.4 mm・1.85 mm 用を 8 in-lb とし、六角はいずれも 0.312 インチです。同社の ColorConnect 冊子は、PTFE が合わせ面に当たり、真鍮とステンレスで材料が分かれ、従来型 SMA は外壁が薄いことがあるため、損傷を限るには一般に 5 in-lb、と書きます。空気誘電体の系列は壁がより厚く、オスでは 0.021 インチの例を挙げ、8 in-lb を推奨する、とも書きます。

同じ SMA でも、Rosenberger は材料で分け、ステンレス鋼または CuBe を 0.8–1.1 N·m、真鍮を 0.5 N·m とします。Cinch のステンレス 0.90 N·m と真鍮 0.57 N·m は、この幅と完全には一致しません。真鍮側は、0.5 N·m と 0.57 N·m の資料がある、と [数値早見]({{ '/learn/quick-reference/' | relative_url }}) と同じ読み方にします。Anritsu のケア資料は、SMA を 0.9 N·m（8 lbf·in）とします。注では、WSMA・3.5 mm・2.92 mm・K は SMA と電気的に互換で、ナット寸法（8 mm）もトルク要求も同じ、と書きます。別の注は、2.4 mm・1.85 mm・V もナット寸法とトルク要求は同じだが、SMA とは機械的に互換ではない、と書きます。開口と設定が同じでも、嵌合してよい相手は別です。ねじとピン位置は [2.4 mm と 1.85 mm]({{ '/learn/2-4-185/' | relative_url }}) です。2.92 mm と 2.4 mm のあいだのねじとアダプタは [2.92 mm と 2.4 mm]({{ '/learn/2-92-24/' | relative_url }}) です。1.0 mm のトルクと開口は、この 0.9 N·m と 8 mm とは別の行です。[1.85 mm と 1.0 mm]({{ '/learn/1-85-10/' | relative_url }}) です。1.35 mm は、開口が 8 mm 級でも、この行の相手ではありません。資料ごとのトルクは [1.35 mm と 1.85 mm・1.0 mm]({{ '/learn/1-35/' | relative_url }}) です。0.8 mm は、開口が 6 mm でも、1.0 mm の相手ではありません。資料ごとのトルクは [0.8 mm と 1.0 mm]({{ '/learn/0-8-10/' | relative_url }}) です。機械的に差さることと、その周波数まで保証されることの違いは [深掘り]({{ '/learn/master/' | relative_url }}) です。SMA、3.5 mm、2.92 mm の誘電体、ピン径、ピン位置は [互換のページ]({{ '/learn/sma-35-292-compat/' | relative_url }}) です。精密系列に SMA 用の 5 in-lb レンチを流用しない、は Keysight と Maury の工具の分け方です。Anritsu のその表は、SMA と精密系列を同じ 8 lbf·in に置きます。すべてのメーカーの共通指示ではありません。使うレンチは、相手の機器と、コネクタの指定です。Rosenberger の SMA Reverse は、推奨を 0.5 N·m、試験の上限を 0.6 N·m と書きます。ステンレスの 0.8–1.1 N·m を、この系列へ写しません。中心コンタクトの違いと、左ねじの部品図は [SMA と RP-SMA]({{ '/learn/sma-rp-sma/' | relative_url }}) です。

3.5 mm、2.92 mm、2.4 mm は、計測器メーカーの標準ナットでは 8 in-lb（0.9 N·m）付近に寄ります。Rosenberger の精密系列は、推奨を 0.80–1.10 N·m の幅で書きます。0.90 N·m はその幅の中にあります。結合の試験トルクは別の数字です。RPC-3.50 と RPC-2.92 は 1.70 N·m、RPC-2.40 のシリーズ資料は 1.6 N·m です。SMA の資料は、試験トルクの上限をステンレス鋼または CuBe で 1.7 N·m 以下、真鍮で 0.6 N·m 以下と書きます。試験トルクを、毎日のレンチ設定としては読みません。

テストポートと NMD は、標準の 5/16 インチとは行が分かれることがあります。Keysight の表では、3.5 mm オスのテストポートは 90 N·cm（8 in-lb）、二面幅 20 mm です。2.4 mm オスの別行も 90 N·cm、二面幅 20 mm で、レンチ番号は同じ 8710-1764 です。標準の 5/16 インチの行とは開口が違います。Anritsu の校正キット向けの表は、K・V・2.4 mm のテストポートアダプタを 4.1 N·m（36 lbf·in）、レンチは 1/2 インチ、と別行にします。これは、同じ資料群の標準ナット 0.9 N·m ではありません。Maury の 2698C2 は 12 in-lb、六角 0.750 インチで、対象に Type N と NMD の 3.5 mm・2.92 mm・2.4 mm を含みます。TW-12 は Type N 用の 12 in-lb で、同じ 0.750 インチです。標準の 8 in-lb、0.312 インチのレンチとは別の工具です。開口が似ている、だけでは締めません。

N 型も、一つに揃いません。Keysight は、手で締めることもできるが、再現性のためには 135 N·cm までトルクをかける、と書きます。表の併記は 12 in-lb です。Anritsu の表は、平面のある Type N と 20 GHz の Type N を 1.35 N·m（12 lbf·in）とします。同じケア資料の別の注意は、Type N は指締めで足りる、とも書きます。ねじって留める型はトルクの指定が無く、指で締め、レンチやペンチは使わない、とあります。Rosenberger の RPC-N の 0.70–1.10 N·m は、1.35 N·m より低い側です。Amphenol RF の 8–12 inch-pounds は、同じ表に N·m がありません。インチポンドのまま読み、ここで換算した値を推奨にはしません。SMA の 8 mm のレンチを、N の大きいナットへは掛けません。ねじの呼びの違いは [N型とSMA]({{ '/learn/n-sma/' | relative_url }}) です。7/16 と 4.3-10 の推奨トルクは別の行です。手締めの 4.3-10 にトルクを書かない案内もあります。開き方は [7/16と4.3-10]({{ '/learn/7-16-43-10/' | relative_url }}) です。N 型の推奨と、7/16 の 25–30 N·m を一つのレンチ設定にしない読みは [N型と7/16]({{ '/learn/n-7-16/' | relative_url }}) です。N 型の推奨と、4.3-10 のねじの 5 N·m、手締めのトルクなしを一つのレンチ設定にしない読みは [N型と4.3-10]({{ '/learn/n-43-10/' | relative_url }}) です。NEX10 のねじの推奨は、その 5 N·m とは別の行です。手締めの有無も、資料で分かれます。開き方は [4.3-10とNEX10]({{ '/learn/43-10-nex10/' | relative_url }}) です。7/16 の 25–30 N·m と、NEX10 側の資料で分かれる締付を一つのレンチ設定にしない読みは [7/16とNEX10]({{ '/learn/7-16-nex10/' | relative_url }}) です。N 型の 0.70–1.10 N·m や 1.5 N·m や 8–12 inch-pounds と、NEX10 側の資料で分かれる 1.5 N·m と 5 N·m を一つのレンチ設定にしない読みは [N型とNEX10]({{ '/learn/n-nex10/' | relative_url }}) です。F 型の結合トルクは、資料ごとに別の行です。SMA や N 型の設定を写しません。[F型コネクタ]({{ '/learn/f-type/' | relative_url }}) です。

## トルクレンチの使い方

ねじ結合は、手の感覚だけで締めません。Keysight は、先に軸を合わせ、まっすぐ押し、回すのはコネクタのナットだけで、本体は回さない、と書いています。最後は、その系列のトルクレンチで、ハンドルが折れ始める点まで締め、最初の折れを過ぎて押さない、とも書きます。本体が回るのを止めるときは、もう一本のレンチを使います。Anritsu は、二本の角度を 90 度未満にし、トルクレンチは柄の端を持つ、と書きます。端以外を持つと、かかるトルクが分からなくなり、接触やコネクタを傷めうる、とも書きます。ハンドルを完全に折ると、反動で接続が緩むことがある、とも書きます。Maury の校正キット手順も、ナットだけを回し、装置そのものは回さない、ハンドルが折れ始めるところで止める、と書きます。

締めすぎについて、Anritsu は、測定のために正しく締める必要はあるが、中心ピンを傷めるほど締めてはならない、と書きます。本体をひねると、中心導体と外部導体に大きな損傷が出うる、とも書きます。ペンチやモンキーレンチは使わない、とも書きます。締め不足について、同資料は、トルクが足りないと測定の再現性に影響する、と書きます。Keysight は、折れ始めを過ぎて押さない、ことに加えて、ねじをかじらせない、違う系列を嵌合しない、を禁止側に置いています。

開口が 5/16 インチや 8 mm で同じでも、設定トルクは工具ごとに違います。SMA 用の 5 in-lb と、3.5 mm 用の 8 in-lb を、見た目が同じだからと取り違えない、が Keysight の分け方です。どのレンチを使うかは、オス側の系列と、相手ポートの指定で変わります。

## 清掃

嵌合を重ねると、ねじと外部導体の合わせ面に、汚れや金属の粉が付きます。Anritsu は、これが電気と機械の性能を落とし、良い接続に必要なトルクを上げ、合わせ面を傷めうると書きます。測る前に、きれいであるかを見ます。

先に、低い圧力の乾いた空気で、浮いた粒子を飛ばします。Keysight は、60 psi を超える高圧の空気を使わない、と書きます。Anritsu は、油も溶剤も無い空気で、上限を 40 PSI とし、斜めに当てて、汚れを奥へ押し込まない、と書きます。上限の書き方が違います。パワーセンサには圧縮空気を使わない、とも Anritsu は書きます。最終的には、その機器の手順に従います。

次に、イソプロピルアルコールを、糸くずの出にくい綿棒に、わずかに含ませます。Anritsu は濃度を 90%、別の清掃手順では 90% より高い、とし、コネクタへ直接スプレーしない、綿棒を浸しすぎない、工業用溶剤や水は使わない、と書きます。Keysight はイソプロピルアルコールと書き、量は最小、支持ビーズへアルコールを入れない、と書きます。濃度の百分率は、Anritsu の手順にある数字です。Keysight のそのページは百分率を書いていません。

綿棒は、中心ピンを横から押さない大きさにします。Anritsu は、斜めに入れない、太すぎる綿棒は中心ピンを傷める、中心ピンには触らない、と書きます。Keysight は、中心導体へ横向きの力をかけない、メスの中心導体に繊維を残さない、と書きます。一部の部品には、合わせ面の近くにテフロンの調整座金があります。Anritsu は、綿棒でも空気でも動かさず、アルコールも付けない、と書きます。位置が性能に効く、ためです。

アルコールが乾いてから、もう一度、低い圧力の空気で飛ばし、拡大して、粒子と残りが無いかを見ます。Keysight は、空気や窒素を使うときは保護眼鏡、アルコールは火気を避けて換気、静電気を避けるため接地したリストストラップ、と書きます。機器のコネクタをアルコールで拭くときは、電源コードを外し、残ったアルコールと蒸気が消えてから電源を入れる、とも書きます。合わせ面を指で触らない、とも書きます。皮脂と微細な汚れは落ちにくい、ためです。

## 外観点検

電気を測る前に、目で落とせるものがあります。Keysight は、10 倍を超える拡大で、めっきの強い摩耗や深い傷、ねじの変形、合わせ面とねじの金属粉、中心導体の曲がり・折れ・芯のずれ、ナットの回りが悪いこと、を見ると書きます。明らかな欠陥があるものは、廃棄するか修理へ出す印を付ける、とも書きます。傷んだ一本は、最初の嵌合で、相手の良いコネクタを壊しうる、とも書きます。Anritsu は、中心ピンの同心と、ピンの曲がり、フィンガの広がりや潰れ、折れを分けて見ます。光沢が落ちたことや、浅い化粧の傷だけでは、交換の理由にしない、とも書きます。

疑わしいものを、計測器のポートへは差しません。差し込む前の視線は [現場の見方]({{ '/learn/field/' | relative_url }}) の外観の節と同じです。

## ピン深さゲージ

ピン深さは、中心導体が合わせ面に対してどれだけ引っ込み、または突き出しているかです。Keysight は、合わせ面（基準面）から中心導体の端まで、または段付きのオスピンでは肩までの距離、と定義しています。基準面より奥が引っ込み（負）、基準面より前が突き出し（正）です。Maury の冊子は、許容を外れて隙間が残る接続をギャップフィット、突き出しすぎて干渉する接続をインターフェアレンスフィットと呼び、前者は性能、後者は部品の損傷、と分けています。突き出したピンは、相手を傷つけます。

ゲージは、その系列のものを使います。ゼロは、付属するマスタで取ります。Keysight は、使う前にゲージとマスタと測定対象を点検して清掃する、ダイヤルではなく胴を持つ、複数回測って記録する、と書きます。時期の目安は、初めて使う前、外観や電気が範囲外を疑わせるとき、使い方により嵌合 100 回ごと、です。100 回は寿命の回数ではなく、ゲージを当て直す間隔として書かれた数字です。校正キット付属のゲージは、繰り返しの不確かさのため、粗い確認にとどまります。許容のミリメートルは、そのコネクタの仕様を見ます。

N 型は、中心導体の合わせ面がコネクタの基準面からずれています。Keysight は、マスタがその分を織り込んでいる、と書きます。次の大きな数字を、3.5 mm の引っ込みと同じ読み方にはしません。

Anritsu のケア資料が、ゲージの読みの許容として示す例です。正の側で許容を外れるとピンが長すぎ、相手を傷めうる、負の側で許容を外れるとピンが短すぎ、接続が悪くなりうる、と同資料は書きます。窓の内側の符号は、その系列の基準です。2.4 mm の行は、この表にはありません。このページにも置きません。

<div class="table-scroll" markdown="1">

| 資料の呼び | ゲージ読みの例 | 読み方 |
| --- | --- | --- |
| WSMA オス／メス（表は 3.5 mm と併記） | −0.0025 〜 −0.0035 インチ（−0.0635 〜 −0.0889 mm） | 許容の窓は、ゼロより短い側にある |
| K オス／メス（2.92 mm） | −0.0005 〜 −0.0050 インチ（−0.0127 〜 −0.1270 mm） | 同じ資料の符号。窓の幅は上の行より広い |
| N オス | −0.2070 〜 −0.2100 インチ（−5.2578 〜 −5.3340 mm） | 基準面からのずれを含む。窓の幅は 0.003 インチ |
| N メス | +0.2070 〜 +0.2040 インチ（+5.2578 〜 +5.1816 mm） | オスと符号が逆。ずれの分であり、突き出し不良そのものではない |

</div>

この表は、一つのケア資料の例です。製品の合否は、図面とメーカー指定です。精密ではないコネクタは公差が緩く、計測器のポートへ差す前にピン深さを見る、と Anritsu は書いています。

## 嵌合寿命

コネクタには、使える回数の限りがあります。Keysight は、校正標準もケーブルもテストポートも、通常の使用で摩耗して不良になりうる、と書きます。回数の一つの数字は、そのページにはありません。グレードは三つに分け、量産グレードが最も緩い公差、計測器グレードがその中間、メトロロジグレードが最も厳しく、寿命も最も長い、と書きます。一般に、メトロロジグレードを量産グレードと嵌合しない、とも書きます。

回数の下限を資料が書く例は、次です。Rosenberger の SMA は、CuBe 相当またはステンレス鋼で 500 回以上、真鍮で 100 回以上です。同じ社の QMA の製品案内は、嵌合回数を 100 回以上とし、結合ナットを締めるトルクレンチは要らない、と書きます。SMA の 500 回や、ステンレスの 0.8–1.1 N·m を、このクイックロックへは写しません。分けは [QMAとSMA]({{ '/learn/qma-sma/' | relative_url }}) です。RPC-3.50、RPC-2.92、RPC-2.40 のシリーズ資料は、いずれも 500 回以上です。これは、そのシートが機械データに置く耐久の下限であり、傷んだあともその回数まで使える、という意味ではありません。Maury は、ColorConnect の精密アダプタについて、補償したメス接触が使える寿命を 500 回を超えて延ばす、と書きます。その製品の説明です。Anritsu は、PIM 測定器の 7/16 DIN ポートについて、コネクタの寿命は通常 500 回の嵌合、と書きます。系列をまたいだ共通の寿命ではありません。

使ったあとの外観と、上のゲージの間隔で、早い劣化を見ます。寿命の回数だけを数えて、傷を後回しにはしません。

## コネクタセーバー {#connector-saver}

計測器のテストポートは、それ自体が精密なコネクタです。Keysight は、被測定物がポートと同じ系列でも、高品質のアダプタを挟むと寿命が延び、ポートを損傷と高い修理から守れる、と書きます。グレードは計測器グレード以上、と書きます。校正標準はそのアダプタに付くので、アダプタ側の品質が反射にも効く、とも書きます。ポートへ付ける前に点検し、その後もこまめに清掃する、とあります。

Anritsu は、PIM 測定器の 7/16 DIN メスの出力に、7/16 DIN のメスからオスへの 50 Ω アダプタを付け、そのアダプタを作業側にする、と書きます。ソフトケースに入れたまま残してよい、とも書きます。このセーバーを機器へ付ける推奨トルクは 25 N·m です。7/16 の推奨として [コネクタの種類]({{ '/learn/connector-types/' | relative_url }}) にある 25–30 N·m の下限側であり、SMA や 2.4 mm のトルクではありません。

セーバーは、アッセンブリそのものではありません。ポートの代わりに摩耗する側です。傷んだセーバーを残すと、次に差す良いコネクタを傷めます。外観とピン深さが範囲を外れたら、セーバーの方を外します。現場での位置づけは [業界を知る]({{ '/industry/' | relative_url }}) の計測器の節にもあります。

## この先

図面から電気試験までの地図は [現場の見方]({{ '/learn/field/' | relative_url }}) です。ケーブルとコネクタを組む構成と製作の流れは [アッセンブリの構造と製作工程]({{ '/learn/assembly-basics/' | relative_url }}) です。差さることと、差してよいことの違いは [深掘り]({{ '/learn/master/' | relative_url }}) です。言葉の短さは [用語集]({{ '/glossary/' | relative_url }}) です。

## 出典

トルク、清掃、ゲージ、寿命、セーバーは、次の公開資料で確認しました。資料の図と本文は転載していません。表は、ここへ書いた数値の並べ替えです。

- Keysight、Connector Care（ナットだけを回す、折れ始めで止める、清掃、ピン深さの定義、100 回ごとのゲージ、セーバーとしてのアダプタ、グレード）: https://helpfiles.keysight.com/csg/e5080a/tutorials/connector_care.htm
- Keysight、推奨トルクとスパナ（Type N は手締めも可、再現性のため 135 N·cm。オス SMA を 3.5 mm または 2.92 mm へは 56 N·cm、オス 3.5 mm またはオス 2.92 mm は 90 N·cm）: https://docs.keysight.com/kkbopen/what-torque-wrenches-and-open-ended-wrenches-does-keysight-recommend-for-connecting-rf-connectors-589732212.html
- Keysight、トルクレンチ一覧（SMA 56 N·cm / 5 in-lb、3.5 mm・2.92 mm・2.4 mm・1.85 mm の標準は 90 N·cm / 8 in-lb、Type N は 135 N·cm / 12 in-lb。テストポートのオスは 20 mm で同じ 90 N·cm）: https://www.keysight.com/us/en/assets/9022-00126/miscellaneous/EPSG086082.html
- Keysight、SMA 用と 3.5 mm 用のトルクレンチは別（8710-1582 は 56 N·cm、8710-1765 は 90 N·cm、開口はいずれも 5/16 インチ）: https://docs.keysight.com/kkbopen/is-an-sma-torque-wrench-equivalent-to-a-3-5-mm-torque-wrench-589746928.html
- Keysight、2.92 mm の取り扱い（その前面コネクタの上限の設定は 8 in-lb、0.9 N·m）: https://helpfiles.keysight.com/scopes/FlexDCA-UG/Content/Topics/Connector-Care/connectors_2_92_mm.htm
- Anritsu、RF and Microwave Connector Care、10100-00031D（清掃、ピン深さの表、ナットだけを回す、SMA・3.5 mm・K・2.4 mm は 0.9 N·m、Type N は 1.35 N·m、指締めの注意、ねじって留める N 型）: https://dl.cdn-anritsu.com/en-us/test-measurement/files/Manuals/Instruction-Sheet/10100-00031D.pdf
- Anritsu、校正キット向けのトルク（3.5 mm と K は 0.9 N·m。K・V・2.4 mm のテストポートアダプタは 4.1 N·m）: https://dl.cdn-anritsu.com/en-us/test-measurement/ohs/10450-00040AE/Calibration_and_Measurement/MG_Ch01_Cal_Overview.06.11.html
- Anritsu、コネクタの清掃手順（90% より高いイソプロピルアルコール、空気は 40 PSI まで）: https://dl.cdn-anritsu.com/en-us/test-measurement/ohs/10450-00040AE/Calibration_and_Measurement/MG_Ch01_Cal_Overview.06.10.html
- Anritsu、PIM 測定器のコネクタケア（7/16 DIN のセーバー、寿命の例は 500 回、セーバー取付は 25 N·m）: https://dl.cdn-anritsu.com/en-us/test-measurement/ohs/10450-00050N/User_Guide/Ch1_General.02.3.html
- Rosenberger、SMA シリーズ技術資料（推奨 0.8–1.1 N·m / CuZn 0.5 N·m、嵌合回数 500 以上 / 真鍮 100 以上、試験トルクの上限）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/COM/SMA/32-000-000_TD_01.pdf
- Rosenberger、QMA 製品案内（嵌合回数 100 回以上。結合ナットを締めるトルクレンチは要らない。SMA とは嵌合しない）: https://www.rosenberger.com/product/qma/
- Rosenberger、SMA Reverse 技術資料（推奨トルク 0.5 N·m、試験の上限 0.6 N·m）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/COM/Reverse_SMA_BNC_TNC/32R-000-000_TD_01.pdf
- Rosenberger、RPC-3.50 技術資料（推奨 0.80–1.10 N·m、試験 1.70 N·m、嵌合回数 500 以上）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/TM/RPC-3.50/03-000-000_TD.pdf
- Rosenberger、RPC-2.92 技術資料（推奨 0.80–1.10 N·m、試験 1.70 N·m、嵌合回数 500 以上）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/TM/RPC-2.92/02-000-000_TD.pdf
- Rosenberger、RPC-2.40 技術資料（推奨 0.80–1.10 N·m、試験 1.6 N·m、嵌合回数 500 以上）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/TM/RPC-2.40/09-000-000_TD.pdf
- Rosenberger、RPC-N 50 Ω 技術資料（推奨 0.70–1.10 N·m）: https://www.rosenberger.com/fileadmin/content/headquarter/Products_Services/TM/RPC-N_50_75/05-000-000_TD.pdf
- Cinch、トルクレンチ資料（ステンレス 0.90 N·m、真鍮 0.57 N·m、IEEE P287 を参照）: https://media.digikey.com/pdf/Data%20Sheets/Cinch%20PDFs/141-0000-9xx_Ds.pdf
- Amphenol RF、N-Type（8–12 inch-pounds。同じ表に N·m の併記はない）: https://www.amphenolrf.com/en-us/products/rf-connectors/n-type-connectors/
- Maury Microwave、トルクレンチの製品表（SMA は 5 in-lb、3.5 mm・2.92 mm・2.4 mm・1.85 mm は 8 in-lb、Type N は 12 in-lb。NMD 用の 12 in-lb は 0.750 インチ）: https://maurymw.com/products/measurement-tools/torque-wrench-series/
- Maury Microwave、ColorConnect 冊子 1G-009（SMA は一般に 5 in-lb、空気誘電体は 8 in-lb、ピン深さのギャップと干渉、精密アダプタの 500 回を超える寿命の説明）: https://res.cloudinary.com/iwh/image/upload/q_auto,g_center/assets/1/26/Maury-Microwave-ColorConnect-Booklet.pdf
- Maury Microwave、校正キット 8050-531 のコネクタケア（ナットだけを回し、装置は回さない）: https://maurymw.com/wp-content/uploads/8050-531.pdf

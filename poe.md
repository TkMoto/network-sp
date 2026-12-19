---
layout: article
title: "PoE / PoE+ / PoE++"
description: "LANケーブルで通信と電力を届けるPoEの仕組みを、PSEとPD、規格ごとの電力、電力クラスから学びます。"
chapter: "第3章 Ethernet LAN"
kicker: "Ethernet LAN"
lead: "PoEは、LANケーブル1本で通信と電力の両方を届ける仕組みです。無線LANアクセスポイント、IP電話、監視カメラのように、置きたい場所の近くにコンセントがない機器で役立ちます。"
key1_title: "PSEが給電する"
key1_text: "PoEスイッチやインジェクタなど、電力を供給する側です。"
key2_title: "PDが受電する"
key2_text: "無線APやIP電話など、電力を受け取る側です。"
---

<section markdown="1" id="overview">
    <div class="section-head"><div class="num">1</div><h2>まずは全体像</h2></div>
    <div class="diagram" aria-label="PSEからLANケーブルを通してPDへデータと電力を届ける図">
      <div class="node router"><div class="icon">🔌</div><strong>PSE</strong><small>給電する側<br>PoEスイッチ / インジェクタ</small></div>
      <div class="arrow">→</div>
      <div class="node"><div class="icon">⚡</div><strong>データ ＋ 電力</strong><small>LANケーブル<br>原則100mまで</small></div>
      <div class="arrow">→</div>
      <div class="node"><div class="icon">📡</div><strong>PD</strong><small>受電する側<br>無線AP / IP電話 / カメラ</small></div>
    </div>

PSEは、いきなり電力を流すわけではありません。相手が受電機器かどうかを検出し、必要な電力クラスを確認してから給電します。そのため、PoEスイッチにPoE非対応のPCをつないでも、通常は電力は供給されず、通信だけが行われます。

    <p class="point"><strong>覚え方：</strong>PSEは「Power Sourcing Equipment（供給する機器）」、PDは「Powered Device（給電される機器）」です。</p>
  </section>

  <section markdown="1" id="standards">
    <div class="section-head"><div class="num">2</div><h2>規格は3世代</h2></div>

供給できる電力は、規格が新しくなるほど大きくなります。数字の流れは「15.4 → 30 → 60 / 90」です。

    <div class="table-wrap">
      <table>
        <thead><tr><th>規格</th><th>通称</th><th>PSEが供給できる最大電力</th><th>PD側で使える最大電力</th><th>用途の目安</th></tr></thead>
        <tbody>
          <tr><td>IEEE 802.3af</td><td>PoE</td><td>15.4W</td><td>12.95W</td><td>IP電話、簡易な無線AP</td></tr>
          <tr><td>IEEE 802.3at</td><td>PoE+</td><td>30W</td><td>25.5W</td><td>高性能な無線AP、PTZカメラ</td></tr>
          <tr><td>IEEE 802.3bt Type 3</td><td>PoE++</td><td>60W</td><td>51W</td><td>照明、サイネージなど</td></tr>
          <tr><td>IEEE 802.3bt Type 4</td><td>PoE++</td><td>90W</td><td>71.3W</td><td>大電力の端末・機器</td></tr>
        </tbody>
      </table>
    </div>
    <p class="point"><strong>ここが引っかけポイント：</strong>「PSEが供給できる電力」と「PD側で使える電力」は同じではありません。ケーブルで失われる分だけ、機器側で使える電力は少なくなります。問題文がどちらの数字を聞いているかを確認しましょう。</p>
  </section>

  <section markdown="1" id="classes">
    <div class="section-head"><div class="num">3</div><h2>電力クラスは、必要な量の申告</h2></div>

PDは接続時に、自分がどのくらい電力を必要とするかをクラスで伝えます。PSEはそれに合わせて電力を割り当てます。

    <div class="table-wrap">
      <table>
        <thead><tr><th>クラス</th><th>0</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th><th>6</th><th>7</th><th>8</th></tr></thead>
        <tbody>
          <tr><td>PSE側の電力</td><td>15.4W</td><td>4W</td><td>7W</td><td>15.4W</td><td>30W</td><td>45W</td><td>60W</td><td>75W</td><td>90W</td></tr>
          <tr><td>対応する規格</td><td colspan="4">802.3af</td><td>802.3at</td><td colspan="2">802.3bt Type 3</td><td colspan="2">802.3bt Type 4</td></tr>
        </tbody>
      </table>
    </div>

クラス0は、必要な電力が分からない機器のための既定値で、クラス3と同じ15.4Wとして扱われます。また、スイッチ全体で供給できる総量（電力バジェット）にも上限があるため、「ポート数 × 最大電力」がそのまま使えるとは限りません。

  </section>

  <section markdown="1" id="design">
    <div class="section-head"><div class="num">4</div><h2>設計で確認する順番</h2></div>
    <ol class="steps">
      <li><strong>PDが必要とする電力を確認する</strong>機器側で必要なW数を見ます。PSE側の数字と取り違えないことが大切です。</li>
      <li><strong>対応する規格を選ぶ</strong>必要な電力に合わせて、802.3af / at / btのどれが必要か決めます。</li>
      <li><strong>電力バジェットを確認する</strong>接続台数分を合計し、スイッチ全体の供給上限に収まるか見ます。</li>
      <li><strong>ケーブルと距離を確認する</strong>カテゴリ5e以上のケーブルを前提に、配線長が原則100m以内か確認します。</li>
    </ol>

Catalyst系のスイッチでは、給電状態を `show power inline` で確認できます。ポートごとに給電を止めたい場合は `power inline never` を使います。

  </section>

  <section markdown="1" id="quiz">
    <div class="section-head"><div class="num">5</div><h2>確認問題</h2></div>
    <details><summary>1. PoE+（IEEE 802.3at）で、PSEが1ポートから供給できる最大電力は？</summary><p>30Wです。ただし、PD側で使えるのは最大25.5Wまでです。</p></details>
    <details><summary>2. PoEスイッチに、PoE非対応のPCを接続したらどうなりますか？</summary><p>PSEが受電機器ではないと判断するため、電力は供給されず、通常の通信だけが行われます。</p></details>
    <details><summary>3. 全ポートがPoE+対応のスイッチなら、全ポート同時に30W給電できますか？</summary><p>できるとは限りません。スイッチ全体の電力バジェットが上限になるため、合計で確認が必要です。</p></details>
  </section>

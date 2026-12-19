---
layout: article
title: "ルーターの仕組み"
description: "異なるネットワークへパケットを届けるルーターの動作を、IPアドレスとMACアドレスの変化から学びます。"
chapter: "第3章 Ethernet LAN"
kicker: "ネットワークの基礎"
lead: "ルーターは、異なるネットワーク同士をつなぎ、宛先IPアドレスを見て「次にどこへ渡すか」を決める機器です。"
key1_title: "IPアドレスは変わらない"
key1_text: "最終目的地を表すため、途中で書き換えられません。"
key2_title: "MACアドレスは変わる"
key2_text: "次に渡す相手を表すため、区間ごとに書き換わります。"
---

<section markdown="1" id="overview">
    <div class="section-head"><div class="num">1</div><h2>まずは全体像</h2></div>
    <div class="diagram" aria-label="ホストAからルーターを経由してホストBへ通信する図">
      <div class="node"><div class="icon">💻</div><strong>ホストA</strong><small>192.168.1.10</small></div>
      <div class="arrow">→</div>
      <div class="node router"><div class="icon">🛜</div><strong>ルーター</strong><small>192.168.1.254<br>192.168.2.254</small></div>
      <div class="arrow">→</div>
      <div class="node"><div class="icon">💻</div><strong>ホストB</strong><small>192.168.2.10</small></div>
    </div>
    <div class="network-labels"><span>192.168.1.0/24</span><span>ネットワークの境界</span><span>192.168.2.0/24</span></div>

ホストAとホストBはネットワークアドレスが違うため、同じLAN内では直接届きません。そこでAは、出口であるデフォルトゲートウェイ、つまりルーターへパケットを渡します。

  </section>

  <section markdown="1" id="flow">
    <div class="section-head"><div class="num">2</div><h2>パケットが届くまでの流れ</h2></div>
    <ol class="steps">
      <li><strong>同じネットワークかどうか判断する</strong>Aは自分のIPアドレスとサブネットマスクから、Bが別ネットワークにいると判断します。</li>
      <li><strong>ゲートウェイのMACアドレスを調べる</strong>Ethernetで送るには宛先MACアドレスが必要です。AはARPでルーターのMACアドレスを問い合わせます。</li>
      <li><strong>ルーターへ渡す</strong>宛先IPはBのまま、宛先MACはルーターにしてフレームを送ります。</li>
      <li><strong>ルーティングテーブルを見る</strong>ルーターは宛先IPを確認し、どのインターフェースから出すべきか決めます。</li>
      <li><strong>次の宛先MACを調べる</strong>出力先のネットワークで、必要ならARPを使ってBのMACアドレスを調べます。</li>
      <li><strong>MACアドレスを書き換えて転送する</strong>送信元MACはルーターの出力インターフェース、宛先MACはBに変わります。</li>
    </ol>
  </section>

  <section markdown="1" id="addresses">
    <div class="section-head"><div class="num">3</div><h2>何が変わって、何が変わらない？</h2></div>
    <div class="table-wrap">
      <table>
        <thead><tr><th>項目</th><th>A → ルーター</th><th>ルーター → B</th><th>変化</th></tr></thead>
        <tbody>
          <tr><td>送信元IP</td><td>192.168.1.10</td><td>192.168.1.10</td><td class="same">変わらない</td></tr>
          <tr><td>宛先IP</td><td>192.168.2.10</td><td>192.168.2.10</td><td class="same">変わらない</td></tr>
          <tr><td>送信元MAC</td><td>ホストA</td><td>ルーター</td><td class="change">変わる</td></tr>
          <tr><td>宛先MAC</td><td>ルーター</td><td>ホストB</td><td class="change">変わる</td></tr>
        </tbody>
      </table>
    </div>
    <p class="point"><strong>覚え方：</strong>IPアドレスは「最終目的地」、MACアドレスは「次に渡す相手」を表します。</p>
  </section>

  <section markdown="1" id="routing-table">
    <div class="section-head"><div class="num">4</div><h2>ルーティングテーブルの見方</h2></div>

ルーターは、宛先ネットワークごとに「どの出口から出すか」を表で持っています。今回の例では、192.168.2.0/24宛てのパケットをホストB側のインターフェースから出します。

    <div class="table-wrap">
      <table>
        <thead><tr><th>宛先ネットワーク</th><th>出力先</th><th>意味</th></tr></thead>
        <tbody>
          <tr><td>192.168.1.0/24</td><td>ホストA側</td><td>Aがいるネットワーク</td></tr>
          <tr><td>192.168.2.0/24</td><td>ホストB側</td><td>Bがいるネットワーク</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <section markdown="1" id="switch">
    <div class="section-head"><div class="num">5</div><h2>スイッチとの違い</h2></div>
    <div class="compare">
      <div class="compare-card">
        <span class="tag">L2スイッチ</span>
        <h3>MACアドレスで届ける</h3>

主にMACアドレスを見て、同じLANの中でフレームを届けます。

      </div>
      <div class="compare-card">
        <span class="tag">ルーター</span>
        <h3>IPアドレスで道を選ぶ</h3>

IPアドレスを見て、異なるネットワークへパケットを転送します。

      </div>
    </div>

実際の製品では、L3スイッチのように両方の役割を持つ機器もあります。まずはこの違いを押さえると整理しやすくなります。

  </section>

  <section markdown="1" id="quiz">
    <div class="section-head"><div class="num">6</div><h2>確認問題</h2></div>
    <details><summary>1. 別ネットワークの相手へ送るとき、ホストは最初に誰へパケットを渡しますか？</summary><p>デフォルトゲートウェイであるルーターへ渡します。</p></details>
    <details><summary>2. ルーターを通過するとき、宛先IPアドレスは変わりますか？</summary><p>通常は変わりません。変わるのは、区間ごとの送信元・宛先MACアドレスです。</p></details>
    <details><summary>3. ルーターは何を見て出力先を決めますか？</summary><p>宛先IPアドレスとルーティングテーブルを見て決めます。</p></details>
  </section>

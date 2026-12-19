---
layout: article
title: "ネットワークとは"
description: "コンピュータ同士をつなぐネットワークの意味と、LAN・WAN・インターネット・イントラネットの違いを学びます。"
chapter: "第1章 ネットワーク基礎とOSI参照モデル"
kicker: "第1章 ネットワーク基礎"
lead: "ネットワークとは、複数のコンピュータや機器をつないで、情報をやり取りできるようにする仕組みです。まずは「つなぐと何がうれしいのか」と、規模による分類を押さえます。"
key1_title: "つなぐ目的は共有"
key1_text: "ファイル、プリンター、サービスをみんなで使えるようになります。"
key2_title: "規模で名前が変わる"
key2_text: "近い範囲はLAN、離れた拠点同士はWAN、世界中をつなぐのがインターネットです。"
---

<section markdown="1">
    <div class="section-head"><div class="num">1</div><h2>スタンドアロンからネットワークへ</h2></div>

コンピュータを1台だけで使う形態を**スタンドアロン**と言います。この場合、データの受け渡しは手作業になり、プリンターのような機器も1台ごとに用意しなければなりません。


そこで、ケーブルや無線でコンピュータ同士をつなぎ、情報をやり取りできるようにしたものが**コンピュータネットワーク**です。普段は単に「ネットワーク」と呼ばれます。

    <div class="diagram" aria-label="PC、サーバ、プリンターがつながる図">
      <div class="node"><div class="icon">💻</div><strong>PC</strong><small>利用する側</small></div>
      <div class="arrow">↔</div>
      <div class="node router"><div class="icon">🗄️</div><strong>サーバ</strong><small>ファイルやサービスを提供</small></div>
      <div class="arrow">↔</div>
      <div class="node"><div class="icon">🖨️</div><strong>プリンター</strong><small>みんなで共有</small></div>
    </div>
  </section>

  <section markdown="1">
    <div class="section-head"><div class="num">2</div><h2>つなぐと何がうれしい？</h2></div>
    <div class="compare">
      <div class="compare-card"><span class="tag">機器の共有</span><h3>ハードウェアを共有できる</h3><p>プリンターやストレージを、ネットワーク上の複数のPCから利用できます。</p></div>
      <div class="compare-card"><span class="tag">情報の共有</span><h3>データを一元管理できる</h3><p>サーバ上のファイルを共有すれば、誰が見ても同じ最新データを使えます。</p></div>
      <div class="compare-card"><span class="tag">距離を超える</span><h3>離れた場所ともつながる</h3><p>支店から本社のサーバへアクセスするなど、場所が違っても仕事ができます。</p></div>
      <div class="compare-card"><span class="tag">外部とつながる</span><h3>Webやメールが使える</h3><p>インターネットへ接続すれば、世界中の情報や人とやり取りできます。</p></div>
    </div>
  </section>

  <section markdown="1">
    <div class="section-head"><div class="num">3</div><h2>規模による分類</h2></div>

ネットワークは、つながっている範囲の大きさで呼び方が変わります。

    <div class="table-wrap"><table>
      <thead><tr><th>種類</th><th>範囲</th><th>イメージ</th></tr></thead>
      <tbody>
        <tr><td>LAN</td><td>建物の中や敷地内など、限られた範囲</td><td>家庭内LAN、企業内LAN、キャンパスLAN</td></tr>
        <tr><td>WAN</td><td>地理的に離れた場所同士</td><td>本社と支店を通信事業者のサービスで接続</td></tr>
        <tr><td>インターネット</td><td>世界中のネットワーク同士</td><td>家庭・企業・大学などのLANが相互接続</td></tr>
        <tr><td>イントラネット</td><td>組織の内部</td><td>インターネットの技術を使った、社内向けの閉じたネットワーク</td></tr>
      </tbody>
    </table></div>
    <div class="point"><strong>覚え方：</strong>LANは「近く」、WANは「離れた拠点」、インターネットは「世界中」、イントラネットは「組織の中」です。</div>
  </section>

  <section markdown="1">
    <div class="section-head"><div class="num">4</div><h2>インターネットとイントラネット</h2></div>

インターネットは、世界中のネットワークが相互につながった巨大な仕組みです。全体を1台のコンピュータが管理しているわけではなく、分散した無数の機器やサービスが少しずつ役割を担っています。


一方、イントラネットはTCP/IPやWeb、メールといったインターネット標準の技術を使いながら、利用者を組織のメンバーに限ったネットワークです。外部と接続する場合は、ファイアウォールなどを境界に置いて守ります。

  </section>

  <section markdown="1">
    <div class="section-head"><div class="num">5</div><h2>確認問題</h2></div>
    <details><summary>1. コンピュータを単体で使う形態を何と言いますか？</summary><p>スタンドアロンです。</p></details>
    <details><summary>2. 同じ建物の中のPCやプリンターをつなぐネットワークは何ですか？</summary><p>LANです。</p></details>
    <details><summary>3. 本社と支店のように、離れた拠点同士をつなぐネットワークは何ですか？</summary><p>WANです。多くの場合、通信事業者のサービスを利用します。</p></details>
    <details><summary>4. インターネットの技術を使った組織内ネットワークは何ですか？</summary><p>イントラネットです。</p></details>
  </section>

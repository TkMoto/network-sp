---
layout: article
title: "ネットワークストレージ"
description: "ストレージの接続形態であるDAS・NAS・SANの違いと、ファイル共有とブロック共有の考え方を学びます。"
chapter: "第1章 ネットワーク基礎とOSI参照モデル"
kicker: "第1章 ネットワーク基礎"
lead: "ストレージとは、データを保存する装置のことです。サーバへ直接つなぐのか、ネットワーク越しに共有するのかで、DAS・NAS・SANという3つの形に分かれます。"
key1_title: "NASはファイルを共有"
key1_text: "LAN越しにファイルサーバとして使います。"
key2_title: "SANはストレージ自体を共有"
key2_text: "専用ネットワークで高速に接続します。"
---

<section markdown="1">
  <div class="section-head"><div class="num">1</div><h2>まずは全体像</h2></div>

ストレージの接続形態は、大きく**DAS・NAS・SAN**の3種類です。このうち、ネットワーク越しに利用するNASとSANで使われるストレージを、まとめて**ネットワークストレージ**と呼びます。

  <div class="diagram" aria-label="サーバとストレージの接続形態の図">
    <div class="node"><div class="icon">🖥️</div><strong>サーバ</strong><small>データを使う側</small></div>
    <div class="arrow">↔</div>
    <div class="node router"><div class="icon">🌐</div><strong>ネットワーク</strong><small>LAN / 専用ネットワーク</small></div>
    <div class="arrow">↔</div>
    <div class="node"><div class="icon">🗄️</div><strong>ストレージ</strong><small>データを保存する側</small></div>
  </div>
</section>

<section markdown="1">
  <div class="section-head"><div class="num">2</div><h2>DAS：直接つなぐ</h2></div>

**DAS（Direct Attached Storage）**は、ストレージを1台のサーバへ直接接続する形です。接続にはSATAやSASなどが使われます。

構成がシンプルで増設も容易ですが、ほかのサーバから直接共有できません。あるサーバで余っている容量を、別のサーバで使うこともできません。
</section>

<section markdown="1">
  <div class="section-head"><div class="num">3</div><h2>NAS：LAN越しにファイルを共有</h2></div>

**NAS（Network Attached Storage）**は、LANへ接続して使うファイルサーバ専用機です。ハードディスク、LANインターフェース、簡易OSなどで構成され、Windows・Mac・Linuxのファイル共有に対応します。

USBでつなぐ外付けHDDとは違い、ネットワーク上の複数の機器から同時にアクセスできます。家庭用から企業用まで、身近なネットワークストレージの代表格です。
</section>

<section markdown="1">
  <div class="section-head"><div class="num">4</div><h2>SAN：ストレージ専用ネットワーク</h2></div>

**SAN（Storage Area Network）**は、サーバとストレージの間をファイバチャネル（FC）などで結ぶ、ストレージ専用のネットワークです。LANとは独立して構築するため高速で、データベースなど幅広い用途に対応します。

その分、導入コストが高く、専門知識も必要です。iSCSIを使う**IP-SAN**では、FCスイッチの代わりにイーサネットスイッチで構成できます。
</section>

<section markdown="1">
  <div class="section-head"><div class="num">5</div><h2>3つを比べる</h2></div>

  <div class="table-wrap">
    <table>
      <thead><tr><th>形態</th><th>接続方法</th><th>共有の単位</th><th>特徴</th></tr></thead>
      <tbody>
        <tr><td>DAS</td><td>サーバへ直接接続</td><td>共有しない</td><td>シンプルだが、ほかのサーバと分け合えない</td></tr>
        <tr><td>NAS</td><td>LANへ接続</td><td>ファイル</td><td>ファイルサーバとして手軽に共有できる</td></tr>
        <tr><td>SAN</td><td>ストレージ専用ネットワーク</td><td>ストレージ装置そのもの</td><td>高速で幅広い用途に対応するが、高コスト</td></tr>
      </tbody>
    </table>
  </div>

  <p class="point"><strong>覚え方：</strong>NASは「ファイルを共有」、SANは「ストレージ自体を共有」です。ここが一番の違いです。</p>
</section>

<section markdown="1">
  <div class="section-head"><div class="num">6</div><h2>確認問題</h2></div>
  <details><summary>1. ストレージを1台のサーバへ直接接続する形態は何ですか？</summary><p>DASです。</p></details>
  <details><summary>2. LAN越しにファイルサーバとして共有する形態は何ですか？</summary><p>NASです。</p></details>
  <details><summary>3. NASとSANの大きな違いは何ですか？</summary><p>NASはファイルシステムを介してファイルを共有し、SANはストレージ装置そのものを共有します。</p></details>
  <details><summary>4. iSCSIを使うSANを何と呼びますか？</summary><p>IP-SANです。イーサネットスイッチで構成できます。</p></details>
</section>

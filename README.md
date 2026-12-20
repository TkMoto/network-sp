# ネットワークスペシャリスト

ネットワークスペシャリストの勉強内容を、1テーマずつ自分の言葉でまとめるWEBサイトです。

公開URL: https://tkmoto.github.io/network-sp/

GitHub Pages標準のJekyllと既製テーマ（jekyll-theme-minimal）を使い、記事はMarkdownだけで書いています。

## 記事

### 第1章 ネットワーク基礎とOSI参照モデル

- [ネットワークとは](https://tkmoto.github.io/network-sp/network.html)
- [ネットワークストレージ](https://tkmoto.github.io/network-sp/storage.html)
- [ネットワークトポロジー](https://tkmoto.github.io/network-sp/topology.html)
- [プロトコル](https://tkmoto.github.io/network-sp/protocol.html)
- [OSI参照モデル](https://tkmoto.github.io/network-sp/osi.html)
- [2進数と10進数の変換](https://tkmoto.github.io/network-sp/binary-decimal.html)
- [2進数と16進数の変換](https://tkmoto.github.io/network-sp/binary-hex.html)
- [ユニキャスト/マルチキャスト/ブロードキャスト](https://tkmoto.github.io/network-sp/unicast-multicast-broadcast.html)

### 第2章 TCP/IPプロトコル

- [TCP/IPの階層モデル](https://tkmoto.github.io/network-sp/tcpip-model.html)
- [IPとは](https://tkmoto.github.io/network-sp/ip.html)
- [ARP/RARP/GARPとは](https://tkmoto.github.io/network-sp/arp.html)
- [ARPキャッシュとARPテーブル](https://tkmoto.github.io/network-sp/arp-cache.html)
- [ICMPとは、pingコマンド](https://tkmoto.github.io/network-sp/icmp.html)
- [TCPとは](https://tkmoto.github.io/network-sp/tcp.html)
- [UDPとは](https://tkmoto.github.io/network-sp/udp.html)
- [DHCPとは](https://tkmoto.github.io/network-sp/dhcp.html)
- [DNSとは](https://tkmoto.github.io/network-sp/dns.html)

### 第3章 Ethernet LAN

- [ルーターの仕組み](https://tkmoto.github.io/network-sp/router.html)
- [PoE / PoE+ / PoE++](https://tkmoto.github.io/network-sp/poe.html)

## ファイル構成

```text
_config.yml   サイト名とテーマの指定（最初に一度だけ）
index.md      トップページ
network.md    ネットワークとは
storage.md    ネットワークストレージ
topology.md   ネットワークトポロジー
protocol.md   プロトコル
osi.md        OSI参照モデル
binary-decimal.md  2進数と10進数の変換
binary-hex.md      2進数と16進数の変換
unicast-multicast-broadcast.md  ユニキャスト/マルチキャスト/ブロードキャスト
tcpip-model.md  TCP/IPの階層モデル
ip.md         IPとは
arp.md        ARP/RARP/GARPとは
arp-cache.md  ARPキャッシュとARPテーブル
icmp.md       ICMPとは、pingコマンド
tcp.md        TCPとは
udp.md        UDPとは
dhcp.md       DHCPとは
dns.md        DNSとは
router.md     ルーターの仕組み
poe.md        PoE / PoE+ / PoE++
template.md   新しい記事のひな形
```

## 新しい記事の増やし方

1. `template.md` をコピーして、`lldp.md` のようなファイル名にする
2. 先頭の見出しと本文をMarkdownで書く
3. `index.md` にリンクを1行足す
4. `main` にpushすると、GitHub PagesがMarkdownをHTMLへ変換して公開する
   - 例：`lldp.md` の公開URLは `lldp.html` になる

HTMLやCSSを触る必要はありません。

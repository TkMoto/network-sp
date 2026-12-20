# ネットワークスペシャリスト

ネットワークスペシャリストの勉強内容を、1テーマずつ自分の言葉でまとめるサイトです。

丸暗記ではなく、「なぜそう動くのか」を少しずつ理解していくことを目指します。

## 第1章 ネットワーク基礎とOSI参照モデル

- [ネットワークとは](network.html)
  - コンピュータ同士をつなぐ意味と、LAN・WAN・インターネット・イントラネットの違い
- [ネットワークストレージ](storage.html)
  - DAS・NAS・SANの違いと、ファイル共有・ストレージ共有の考え方
- [ネットワークトポロジー](topology.html)
  - バス型・スター型・リング型・メッシュ型のつながり方と弱点
- [プロトコル](protocol.html)
  - 通信の約束ごとと、HTTP・TCP・IP・Ethernetの役割分担
- [OSI参照モデル](osi.html)
  - 通信を7階層に分ける考え方、カプセル化、PDU
- [2進数と10進数の変換](binary-decimal.html)
  - IPアドレスを理解するための2進数と10進数の変換
- [2進数と16進数の変換](binary-hex.html)
  - MACアドレスやIPv6で使う16進数との変換
- [ユニキャスト/マルチキャスト/ブロードキャスト](unicast-multicast-broadcast.html)
  - 通信相手の数による3つの方式と届く範囲

## 第2章 TCP/IPプロトコル

- [TCP/IPの階層モデル](tcpip-model.html)
  - 4階層の役割とOSI参照モデルとの対応
- [IPとは](ip.html)
  - アドレス付けとルーティング、ベストエフォート
- [ARP/RARP/GARPとは](arp.html)
  - IPアドレスからMACアドレスを調べる仕組み
- [ARPキャッシュとARPテーブル](arp-cache.html)
  - 調べた結果を覚えておく仕組みと見方
- [ICMPとは、pingコマンド](icmp.html)
  - エラー通知と、pingによる疎通確認
- [TCPとは](tcp.html)
  - 信頼性のある伝送と3ウェイハンドシェイク
- [UDPとは](udp.html)
  - 軽くて速い、コネクションレスな伝送
- [DHCPとは](dhcp.html)
  - IPアドレスなどの設定を自動で配る仕組み
- [DNSとは](dns.html)
  - ドメイン名からIPアドレスを調べる名前解決
- [HTTPとは](http.html)
  - Webアクセスの流れ、メソッドとステータスコード
- [CGIとは](cgi.html)
  - サーバ側でプログラムを動かして動的ページを作る仕組み
- [Cookieとは](cookie.html)
  - ステートレスなHTTPで状態を覚える仕組み
- [SMTP/POPとは、メールサーバとは](smtp-pop.html)
  - メールの配送と受信、メールサーバの役割
- [Telnet/SSHとは](telnet-ssh.html)
  - 遠隔ログインと、平文か暗号化かの違い
- [FTP/TFTPとは](ftp-tftp.html)
  - ファイル転送の2つの方式と使い分け
- [SNMPとは](snmp.html)
  - ネットワーク機器の監視と管理
- [NTPとは](ntp.html)
  - 機器同士の時刻合わせとストラタム
- [syslogとは](syslog.html)
  - ログを集約する仕組みと重要度の分類

## 第3章 Ethernet LAN

- [Ethernetとは](ethernet.html)
  - LANの標準規格と、共有型からスイッチ中心への変化
- [FastEthernet/GigabitEthernet/10GigabitEthernet](ethernet-speeds.html)
  - 速度・規格・媒体・距離の比較
- [マルチギガビットイーサネット](multi-gigabit.html)
  - 2.5G/5Gで既存ケーブルを活かす考え方
- [伝送メディア](transmission-media.html)
  - 同軸・ツイストペア・光ファイバ・無線の特性
- [LANケーブル](lan-cable.html)
  - カテゴリと速度・距離、結線の種類
- [イーサネットフレーム/MACアドレス](ethernet-frame.html)
  - フレームの構成とMACアドレスの読み方
- [CSMA/CD](csma-cd.html)
  - 衝突を避けながら送る仕組み
- [リピータ/ブリッジ/スイッチ/ルータ](network-devices.html)
  - 機器ごとの動作層と役割の違い
- [L2スイッチング](l2-switching.html)
  - MACアドレステーブルの学習と転送
- [半二重通信/全二重通信](duplex.html)
  - 同時に送受信できるかどうかの違い
- [LLDP](lldp.html)
  - 隣接機器同士が情報を交換し、ネットワーク構成を把握する仕組み
- [ルーターの仕組み](router.html)
  - 異なるネットワークへパケットを届ける流れと、IPアドレス・MACアドレスの変化
- [PLC](plc.html)
  - 電力線を使って通信する仕組み
- [PoE / PoE+ / PoE++](poe.html)
  - LANケーブルで電力も届ける仕組みと、規格ごとの給電能力の違い

## 第4章 VLANとスパニングツリー

- [VLANの概要](vlan.html)
  - ネットワークを論理的に分ける考え方
- [VLANのアクセスポートとトランクポート](vlan-trunk.html)
  - IEEE 802.1Qタグとポートの役割
- [IEEE802.1Q トンネリング（Q-in-Q）とは](q-in-q.html)
  - 二重タグでVLANを透過させる仕組み
- [STP - スパニングツリープロトコルの概要](stp-overview.html)
  - ループを防ぐ考え方と全体像
- [STP - スパニングツリープロトコルの動作](stp-operation.html)
  - BPDUとポート選出の基準
- [STP - スパニングツリープロトコルのポート状態](stp-port-states.html)
  - 5つの状態とタイマー、収束時間
- [STP - CST、PVSTとは](cst-pvst.html)
  - 全VLAN共通か、VLANごとか
- [RSTP（IEEE 802.1W）とは](rstp.html)
  - 高速に収束する改良版STP
- [MSTP（IEEE 802.1s）とは](mstp.html)
  - 複数VLANをまとめて扱うSTP
- [リンクアグリゲーションとは](link-aggregation.html)
  - 複数回線を束ねる仕組みとLACP
- [チーミングとは](teaming.html)
  - サーバ側NICの冗長化
- [スタックとは](stack.html)
  - 複数スイッチを1台として管理する

## 第5章 IPアドレスとサブネット

- [IPアドレスとは](ip-address.html)
  - 32ビット表記、ネットワーク部とホスト部、クラス
- [ネットワークアドレスとブロードキャストアドレス](network-broadcast-address.html)
  - ホスト部が全0・全1のアドレスの役割
- [グローバルIPアドレスとプライベートIPアドレス](global-private-ip.html)
  - プライベート範囲とNATの必要性
- [サブネットマスクとサブネット](subnet-mask.html)
  - プレフィックス長とネットワークの分割
- [サブネット数／アドレス数の算出方法](subnet-calculation.html)
  - 2の累乗で数える公式と逆算
- [VLSMとは、CIDRとは、サブネットゼロとは](vlsm-cidr.html)
  - 可変長サブネットと経路集約
- [NATとは](nat.html)
  - アドレス変換の種類と用語
- [NATの仕組み](nat-operation.html)
  - 往路・復路の書き換えと変換テーブル
- [NAPT（IPマスカレード）の仕組み](napt.html)
  - ポート番号による多対1変換
- [IP Unnumbered（IPアンナンバード）とは](ip-unnumbered.html)
  - ポイントツーポイントでのアドレス節約

## 第6章 WANとインターネット

- [WAN（Wide Area Network）とは](wan.html)
  - LANとの違いと事業者回線を使う理由
- [WANの基本構成とデバイス](wan-devices.html)
  - ONU、モデム、責任分界点など
- [WAN回線の種類（専用線・PSTN・ISDN）](wan-lines-1.html)
  - 帯域保証とダイヤルアップの時代
- [WAN回線の種類（フレームリレー、ATM）](wan-lines-2.html)
  - 仮想回線とセル中継
- [WAN回線の種類（IP-VPN、広域イーサネット）](wan-lines-3.html)
  - L3接続とL2接続の違い
- [HDLCとPPP](hdlc-ppp.html)
  - WANリンクのプロトコルと認証
- [ADSLインターネット／CATVインターネット](adsl-catv.html)
  - 電話線と同軸ケーブルを使う接続
- [FTTHインターネット](ftth.html)
  - 光ファイバとPON構成、IPoE
- [PPPoEとは](pppoe.html)
  - 認証・セッション管理とMTU 1492
- [IX（Internet Exchange）とは](ix.html)
  - ピアリングとトランジット

## 第7章 ルーティング

- [ルーティングとは](routing.html)
- [ルーティングテーブルの見方](routing-table.html)
- [スタティックルーティング](static-routing.html)
- [ダイナミックルーティング（概要）](dynamic-routing-overview.html)
- [ダイナミックルーティング（詳細）](dynamic-routing-detail.html)
- [ルーティング - ADとは](administrative-distance.html)
- [ルーティング - メトリックとは](routing-metric.html)
- [フローティングスタティックルートとは](floating-static-route.html)
- [ECMPとは](ecmp.html)
- [デフォルトゲートウェイの冗長化](default-gateway-redundancy.html)
- [VRRPとは　HSRP/VRRP/GLBP比較](vrrp-hsrp-glbp.html)
- [ICMPリダイレクトとは](icmp-redirect.html)
- [Proxy ARP（プロキシARP）とは](proxy-arp.html)
- [BGPとは](bgp.html)
- [BGP - スタブAS、トランジットAS、ノントランジットAS](bgp-as-types.html)
- [BGP - パス属性（パスアトリビュート）の一覧](bgp-path-attributes.html)
- [BGP完全解説：ベストパス選定の流れ](bgp-complete-guide.html)
- [NW仮想化技術 - VRFとは](vrf.html)
- [NW仮想化技術 - VPLSとは](vpls.html)

## 第8章 ディスタンスベクタルーティング

- [ディスタンスベクタルーティングプロトコル - 動作](distance-vector-operation.html)
- [ディスタンスベクタルーティングプロトコル - 問題点](distance-vector-problems.html)
- [ディスタンスベクタルーティングプロトコル - 機能](distance-vector-features.html)
- [ディスタンスベクタルーティングプロトコル - 機能 2](distance-vector-features-2.html)
- [ディスタンスベクタルーティングプロトコル - タイマー](distance-vector-timers.html)

## 第9章 リンクステートルーティング

- [リンクステートルーティングプロトコルとは](link-state-routing.html)
- [OSPF - 基本動作](ospf-basic-operation.html)
- [OSPF - トポロジ変更時の動作](ospf-topology-change.html)
- [OSPF - エリアとは、ABR/ASBRとは](ospf-area-abr-asbr.html)
- [OSPF - パケットフォーマット、5種類のパケット](ospf-packets.html)
- [OSPF - ネイバー関係、アジャセンシー関係](ospf-neighbor-adjacency.html)
- [OSPF - DR/BDR](ospf-dr-bdr.html)
- [OSPF - LSA Type 1、2、3](ospf-lsa-type-1-2-3.html)
- [OSPF - LSA Type 4、5、7](ospf-lsa-type-4-5-7.html)
- [OSPF - 仮想リンク（バーチャルリンク）とは](ospf-virtual-link.html)

## 第10章 ネットワークセキュリティ

- [セキュリティ用語・マルウェア・攻撃手法の一覧](security-terms-malware.html)
- [オープンネットワークとクローズドネットワーク](open-closed-network.html)
- [攻撃者（クラッカー）と攻撃手法（DoS/DDoS）](dos-ddos.html)
- [Firewallとは、IDSとは、IPSとは、DMZとは](firewall-ids-ips-dmz.html)
- [Firewall - Stateful Inspection / Stateful Failover](stateful-inspection.html)
- [WAFとは](waf.html)
- [UTM（統合脅威管理）とは](utm.html)
- [暗号化と暗号化アルゴリズム](encryption-algorithms.html)
- [PKI（デジタル署名）](pki-digital-signature.html)
- [PKI（デジタル証明書を使用したデジタル署名）](pki-certificate-signature.html)
- [検疫ネットワークとは](quarantine-network.html)
- [プロキシサーバとは](proxy-server.html)
- [プロキシサーバの設定 - WPADプロトコルとPACファイル](wpad-pac.html)
- [Kerberos認証とは](kerberos.html)
- [LDAP認証とは](ldap.html)
- [RADIUS認証とは](radius.html)
- [DHCPスプーフィングとは](dhcp-spoofing.html)
- [DHCPスヌーピングとは](dhcp-snooping.html)
- [ARPスプーフィングとは](arp-spoofing.html)
- [BGP Flowspecとは - DDoS対策](bgp-flowspec.html)
- [なりすましメール対策（SPF、DKIM、DMARC、S/MIME、PGP）](email-authentication.html)

## 第11章 VPN

- [VPN (Virtual Private Network) とは](vpn.html)
- [VPN - VPNの基礎知識](vpn-basics.html)
- [VPN - 暗号システムの概要](vpn-cryptography.html)
- [VPN - 共通鍵暗号と公開鍵暗号](symmetric-public-key.html)
- [IPsec - AH と ESP](ipsec-ah-esp.html)
- [IPsec - トランスポートモードとトンネルモード](ipsec-modes.html)
- [IPsec - SA（Security Association）](ipsec-sa.html)
- [IPsec - IKE：ISAKMPメッセージ](ipsec-ike-isakmp.html)
- [IPsec - IKE：IKEフェーズ1、IKEフェーズ2](ipsec-ike-phases.html)
- [DMVPNとは](dmvpn.html)
- [MPLSとは](mpls.html)
- [MPLS-TE（Traffic Engineering）とは](mpls-te.html)

## 第12章 SSL／TLS

- [SSL/TLSとは](ssl-tls.html)
- [SSL/TLSサーバ証明書とは その1](ssl-tls-server-certificate-1.html)
- [SSL/TLSサーバ証明書とは その2](ssl-tls-server-certificate-2.html)
- [SSL/TLSクライアント証明書とは](ssl-tls-client-certificate.html)
- [SSL-VPNとは](ssl-vpn.html)
- [CRL（証明書失効リスト）とは](crl.html)

## 第13章 無線LAN

- [無線LANとは](wireless-lan.html)
- [無線LAN - IEEE802.11b / 11a / 11g / 11n / 11ac / 11ax](ieee80211-standards.html)
- [無線LAN - チャネルとは](wireless-channel.html)
- [無線LAN - セル範囲と伝送速度](wireless-cell-speed.html)
- [無線LAN - BSS, ESS, BSSID, ESSID](bss-ess.html)
- [無線LAN - CSMA/CA](csma-ca.html)
- [無線LAN - IEEE802.11フレームフォーマット](ieee80211-frame.html)
- [無線LAN - 初心者でもわかる無線LAN通信の流れ](wireless-flow.html)
- [セキュリティ - WEP](wep.html)
- [セキュリティ - ESSID隠蔽、WEP脆弱性](essid-hiding-wep-weakness.html)
- [セキュリティ - 高度セキュリティ / Wi-Fiアライアンス](wifi-alliance-security.html)
- [セキュリティ - WPA](wpa.html)
- [セキュリティ - WPA2](wpa2.html)
- [セキュリティ - WPA3](wpa3.html)
- [セキュリティ - IEEE802.1X認証](ieee8021x.html)
- [セキュリティ - IEEE802.1X認証 その2](ieee8021x-2.html)
- [IEEE802.11n（Wi-Fi 4）とは](ieee80211n.html)
- [IEEE802.11e](ieee80211e.html)
- [無線LANスイッチ（WLC）とは](wlc.html)
- [無線技術 - WiMAXとは](wimax.html)
- [無線技術 - LTEとは](lte.html)
- [無線技術 - NFCとは](nfc.html)
- [IEEE802.11ac（Wi-Fi 5）とは](ieee80211ac.html)
- [IEEE802.11ax（Wi-Fi 6 / Wi-Fi 6E）とは](ieee80211ax.html)
- [デュアルバンド、トライバンド、クアッドバンドとは](dual-tri-quad-band.html)

## 第14章 負荷分散技術

- [ロードバランサとは、DNSラウンドロビンとは](load-balancer-dns-round-robin.html)
- [ロードバランサ＋DNSラウンドロビンの組合せ](load-balancer-dns-combination.html)
- [ロードバランサ＋DNSラウンドロビン＋回線負荷分散](load-balancer-line-balancing.html)
- [ロードバランシングの種類](load-balancing-methods.html)
- [パーシステンスの種類](persistence.html)
- [モニターの種類](health-monitor.html)
- [基本構成、IPアドレス割当、アドレス変換内容](load-balancer-basic-config.html)
- [ロードバランサ - ワンアーム構成とは](one-arm.html)
- [ロードバランサ - XFF（X-Forwarded-For）とは](xff.html)
- [ロードバランサ - DSR（Direct Server Return）](dsr.html)
- [広域負荷分散 - GSLBとは](gslb.html)
- [CDN（Contents Delivery Network）とは](cdn.html)

## 第15章 IPv6

- [IPv6とは](ipv6.html)
- [IPv6アドレス - 表記方法と省略表記](ipv6-notation.html)
- [IPv6アドレス - ユニキャストアドレス](ipv6-unicast.html)
- [IPv6アドレス - マルチキャストアドレス](ipv6-multicast.html)
- [IPv6アドレス - エニーキャストアドレス](ipv6-anycast.html)
- [IPv6アドレス - EUI-64 / 特殊なIPv6アドレス](ipv6-eui64.html)
- [IPv6 - ICMPv6](icmpv6.html)
- [IPv6アドレス - Neighbor Discovery（IPv4のARPに相当）](neighbor-discovery.html)
- [ルータのIPv6アドレス設定](ipv6-router-config.html)
- [ホストのIPv6アドレス設定とDHCPv6](ipv6-host-dhcpv6.html)
- [IPv6移行技術：デュアルスタックとトランスレータ](ipv6-dual-stack.html)
- [IPv6移行技術：トンネリング](ipv6-tunneling.html)

## 第16章 ストレージネットワーキング

- [DAS、NAS、SANの違い](das-nas-san.html)
- [NASとSANの比較](nas-vs-san.html)
- [SAN - FC-SAN、IP-SANの違い](fc-san-ip-san.html)
- [FCoE - FC-SANとEthernet LANの統合](fcoe.html)
- [サーバ基礎知識：クラスタシステムとは](cluster-system.html)
- [サーバ基礎知識：RAID0、RAID1、RAID5、RAID6、RAID10](raid.html)
- [サーバ基礎知識：フルバックアップ、差分・増分バックアップ](backup-types.html)
- [システムの信頼性：フォールトトレランス、RASIS、MTBF/MTTR](system-reliability.html)

## 第17章 IPテレフォニー

- [IP電話](ip-telephony.html)
- [IP電話 - 音声の符号化](voice-codec.html)
- [IP電話 - RTPとは](rtp.html)
- [IP電話 - SIPとは](sip.html)
- [IP電話 - 呼量、呼損率、呼損率表、アーランの計算方法](erlang.html)
- [IP電話 - QoS による音声品質の確保](voice-qos.html)
- [IP電話 - QoS DiffServモデルの処理フロー](diffserv.html)
- [IPテレフォニーシステムの構成、全体の理解](ip-telephony-system.html)

## 第18章 マルチキャスト

- [マルチキャストとは](multicast.html)
- [マルチキャスト - クライアント側の受信処理](multicast-client.html)
- [マルチキャスト - マルチキャストIPアドレス](multicast-ip-address.html)
- [マルチキャスト - マルチキャストMACアドレス](multicast-mac-address.html)
- [マルチキャスト - トラフィックの転送処理（ルータとスイッチ）](multicast-forwarding.html)
- [マルチキャスト - マルチキャスト用語、マルチキャストの概念図](multicast-terms.html)
- [マルチキャスト - ディストリビューションツリーの特徴、作成](distribution-tree-features.html)
- [マルチキャスト - IGMPとは](igmp.html)
- [マルチキャスト - IGMPv1](igmpv1.html)
- [マルチキャスト - IGMPv2](igmpv2.html)
- [マルチキャスト - IGMPv3](igmpv3.html)
- [マルチキャスト - IGMPスヌーピング](igmp-snooping.html)
- [マルチキャスト - ディストリビューションツリー](distribution-tree.html)
- [マルチキャスト - ルーティングプロトコル](multicast-routing.html)
- [マルチキャスト - RPFチェックとは](rpf-check.html)
- [マルチキャスト - SSM（Source Specific Multicast）とは](ssm.html)

## 第19章 仮想化技術

- [サーバ仮想化 - 仮想化とは](server-virtualization.html)
- [サーバ仮想化 - 仮想サーバのネットワーク接続](virtual-server-network.html)
- [サーバ仮想化 - ハイパーバイザー型とコンテナ型の違い](hypervisor-container.html)
- [VDI（デスクトップ仮想化）とは](vdi.html)
- [VXLANとは、EVPN/VXLANとは](vxlan-evpn.html)
- [クラウドとは、SaaS、PaaS、IaaSとは](cloud-saas-paas-iaas.html)
- [IoT（Internet of Things：モノのインターネット）とは](iot.html)
- [ネットワーク仮想化 - SDN](sdn.html)
- [ネットワーク仮想化 - SDN - ホップバイホップ、オーバーレイ](sdn-hop-by-hop-overlay.html)
- [ネットワーク仮想化 - SDN - OpenFlowとは](openflow.html)
- [ネットワーク仮想化 - NFV (Network Functions Virtualization)](nfv.html)
- [ネットワーク自動化とプログラマビリティ - REST APIとは](rest-api.html)
- [ネットワーク自動化とプログラマビリティ - Ansible/Puppet/Chef](ansible-puppet-chef.html)
- [SD-WANとは](sd-wan.html)

## このサイトについて

- **1テーマずつ**：範囲を小さく区切り、1ページで理解できる形にします。
- **自分の言葉で書く**：参考資料を写すのではなく、理解した内容を再構成します。
- **小さく増やす**：完成形を待たず、書けたものから少しずつ公開します。

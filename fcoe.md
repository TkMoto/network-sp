# FCoE - FC-SANとEthernet LANの統合

FCoEは、ファイバチャネルのフレームをEthernetに載せて運ぶ技術です。ストレージ専用だったFC-SANと、通常のLANを1つのネットワークに統合することを目指します。

[トップページへ戻る](./)

## なぜ統合したいのか

従来のデータセンターでは、サーバ1台に2種類のネットワークが必要でした。

- LAN用：Ethernet（NIC、LANスイッチ、ケーブル）
- SAN用：ファイバチャネル（HBA、FCスイッチ、ケーブル）

機器・配線・管理が二重になるため、コストも運用負担も大きくなります。ここをEthernetに一本化しようというのがFCoEの発想です。

## FCoEの仕組み

**FCoE（Fibre Channel over Ethernet）**は、FCフレームをEthernetフレームで包んで（カプセル化して）伝送します。IPは経由せず、Ethernet上で直接運ぶのが特徴です。

```text
サーバ[CNA] ── Ethernet（LANトラフィック＋FCoE）── 統合スイッチ ── FC-SAN / LAN
```

- サーバ側には、NICとHBAの機能を合わせた**CNA（Converged Network Adapter）**を使います
- スイッチ側はFCoEに対応した機器が必要です

## ロスレスEthernetが前提

ファイバチャネルは、フレームを落とさない（ロスレスな）前提で設計されています。一方、通常のEthernetは混雑時にフレームを破棄します。そのためFCoEでは、DCB（Data Center Bridging）という拡張で、優先度ごとのフロー制御（PFC）などを使い、ストレージ通信のフレームを落とさないようにします。

## iSCSIとの違い

| 項目 | FCoE | iSCSI |
| --- | --- | --- |
| 運ぶもの | FCフレーム | SCSIコマンド |
| IPの利用 | 使わない（Ethernet直載せ） | TCP/IPを使う |
| 既存FC-SANとの親和性 | 高い | 別物として構築 |
| ルーティング | できない（同一ネットワーク内） | IPでルーティング可能 |

## 位置づけ

FCoEは、既存のFC-SAN資産を活かしながら配線を統合したい大規模データセンター向けの技術です。一方で、Ethernetの高速化とiSCSIやNVMe over Fabricsの普及により、新規構築ではそちらが選ばれる場面も増えています。

> **覚え方：** FCoEは「FCをEthernetの箱に入れて運ぶ」技術で、箱を落とさない仕組み（DCB）がセットです。

## 確認問題

1. FCoEは何をEthernetフレームで包んで運びますか？
2. サーバ側で使う、NICとHBAを統合したカードを何と呼びますか？
3. FCoEでフレームを落とさないために使われるEthernet拡張の総称は何ですか？
4. FCoEとiSCSIの違いを1つ挙げてください。

### 答え

1. ファイバチャネル（FC）のフレームです。
2. CNA（Converged Network Adapter）です。
3. DCB（Data Center Bridging）です。
4. FCoEはIPを使わずEthernetに直接載せ、iSCSIはTCP/IPを使う、などです。

# openwrt-mape-snat

[English](README.en.md)

公式の `map.sh` を変更せずに、OpenWrt で MAP-E（v6プラスなど）を市販の v6プラス対応ルーターと同様に使えるようにする hotplug スクリプトです。共有 IPv4 アドレスの全ポート（v6プラスでは 15 ポートセット × 16 ポート = 240 ポート）を使いつつ、自宅側では送信元ごとの UDP 外部ポートを宛先にかかわらず一定に保てます。

| 構成 | 使用できる IPv4 ポート（v6プラス） | Tailscale（実測） |
|---|---|---|
| 市販の v6プラス対応ルーター | 240（全ポートセット） | 直接接続（OpenWrt 移行前の同一回線） |
| OpenWrt（公式の `map.sh` のまま） | 16（[openwrt/openwrt#11972](https://github.com/openwrt/openwrt/issues/11972)） | `tailscale netcheck` で `MappingVariesByDestIP: false` |
| OpenWrt（全ポートを順番に使う改変版 `map.sh`。例: [fakemanhk/openwrt-jp-ipoe](https://github.com/fakemanhk/openwrt-jp-ipoe) の `map.sh.new`） | 240（全ポートセット） | DERP 経由（`MappingVariesByDestIP: true`） |
| OpenWrt（公式の `map.sh` + このスクリプト） | 240（全ポートセット） | `direct` 接続（`tailscale netcheck` で `MappingVariesByDestIP: false`） |

## 仕組み

- 公式の `map.sh` はポートセットごとに SNAT エントリを登録しますが、fw4 が同じ条件のルールとして展開するため、最初の 1 ポートセットしか使用されません（[openwrt/openwrt#11972](https://github.com/openwrt/openwrt/issues/11972)）。
- `proto` が `map` のインターフェースで `ifup` / `ifupdate` が発生すると、ubus からポートセットを取得し、fw4 の SNAT より先に実行される NAT チェーンを `/var/run/mape-snat.nft` に書き出します。
- UDP は送信元アドレスとポートのハッシュ（seed は固定）で常に同じポートセットへ振り分けるため、宛先が変わっても外部ポートが変わりません。TCP と ICMP は各ポートセットへ順番に振り分けます。
- 書き出したファイルは適用前に `nft -c` で検証します。エラー時はファイルを削除して syslog（`logread -e mape-snat`）へ出力し、`ifdown` 時もファイルを削除します。

## 対象と要件

- `firewall4`（fw4）と `map` パッケージが必要です。
- ポートセットを使用する MAP-E、MAP-T、lw4o6 が対象です。非共有 IPv4（ポートセットなし）ではルールを生成せず、fw4 標準の SNAT を使用します。
- 対応する MAP インターフェースは 1 つのみです。

## map.sh を置き換えている場合

[fakemanhk/openwrt-jp-ipoe](https://github.com/fakemanhk/openwrt-jp-ipoe) の `map.sh.new` 等で `map.sh` を置き換えている場合は、公式の `map.sh` に戻してからインストールします。

```sh
# OpenWrt 25.12 以降 (apk)
apk del map && apk add map
# OpenWrt 24.10 以前 (opkg)
opkg install --force-reinstall map
```

置き換えた `map.sh` が作成した `table inet mape` はこのスクリプトのチェーンより先に実行されます。ルーターを再起動すると、このテーブルと古いマッピングを持つ conntrack エントリが削除されます。

## インストール

以下はルーター上で実行します。

1. スクリプトを `/etc/hotplug.d/iface/10-mape-snat` にダウンロードします。fw4 を再読み込みする公式の `20-firewall` より先に実行される名前です。

   ```sh
   wget -O /etc/hotplug.d/iface/10-mape-snat https://raw.githubusercontent.com/GeniusJunP/openwrt-mape-snat/main/mape-snat.hotplug
   ```

2. fw4 のインクルードを登録します。

   ```sh
   uci batch <<EOF
   set firewall.mape_snat=include
   set firewall.mape_snat.type=nftables
   set firewall.mape_snat.path=/var/run/mape-snat.nft
   set firewall.mape_snat.position=table-append
   commit firewall
   EOF
   ```

3. sysupgrade の後もスクリプトが残るように、保持するファイルに追加します。`/etc/hotplug.d/` は既定では保持されません。

   ```sh
   echo /etc/hotplug.d/iface/10-mape-snat >> /etc/sysupgrade.conf
   ```

4. MAP インターフェースを再起動します。インターフェース名は `uci show network | grep "proto='map'"` で確認でき、`network.wanmap.proto='map'` と出力された場合は `wanmap` です。再起動の間、MAP 通信は切断されます。

   ```sh
   ifup <interface>
   ```

   `map.sh` を置き換えていた場合は、`ifup` ではなくルーターを再起動します（[map.sh を置き換えている場合](#mapsh-を置き換えている場合)を参照）。

   ```sh
   reboot
   ```

## 確認

ルーター上でログとチェーンを確認します。以下は IPv4 アドレス `192.0.2.10`、インターフェース `wanmap`、デバイス `map-wanmap` の例です。

```sh
logread -e mape-snat
```

正常に適用されると、次のような行が出力されます（v6プラスでは 15 ポートセット）。

```
daemon.info mape-snat: wanmap: SNAT over 15 port sets of 192.0.2.10 on map-wanmap
```

その他のログが出た場合の意味は次のとおりです。

| メッセージ | レベル | 意味 |
|---|---|---|
| `SNAT entries have no port set, leaving SNAT to fw4` | info | IPv4 アドレスが共有ではないため、処理は不要です |
| `no SNAT entry in data.firewall` | err | 公式の `map.sh` ではありません（[map.sh を置き換えている場合](#mapsh-を置き換えている場合)を参照） |
| `generated rules failed nft check: ...` | err | ルールが生成されず、エラー内容がメッセージに含まれます |
| `ubus call network.interface.<interface> status failed: ...` | err | ルールが生成されず、エラー内容がメッセージに含まれます |

続いて、読み込まれたチェーンを確認します。

```sh
nft list chain inet fw4 mape_srcnat
```

`type nat hook postrouting priority srcnat - 1` のチェーンに、UDP 用（`jhash`）と TCP / ICMP 用（`numgen`）の 2 つのルールが表示されます。

```
table inet fw4 {
	chain mape_srcnat {
		type nat hook postrouting priority srcnat - 1; policy accept;
		oifname "map-wanmap" jhash ip saddr . udp sport mod 15 seed 0x4d415045 vmap { ... }
		oifname "map-wanmap" meta nfproto ipv4 meta l4proto { icmp, tcp } numgen inc mod 15 vmap { ... }
	}
}
```

Tailscale を使用している場合は、LAN 側のクライアントで `tailscale netcheck` を複数回実行し、次を確認します。

- `MappingVariesByDestIP: false` と表示されること
- `IPv4: yes, 192.0.2.10:<port>` のポート番号が実行ごとに変わり、最初の 1 ポートセットに限られないこと（公式の `map.sh` のみでは、v6プラスなら 4496-4511 のような最初の 16 ポートに収まります）

## 削除

```sh
rm -f /etc/hotplug.d/iface/10-mape-snat /var/run/mape-snat.nft
sed -i '\#/etc/hotplug.d/iface/10-mape-snat#d' /etc/sysupgrade.conf
uci -q delete firewall.mape_snat && uci commit firewall
fw4 reload
```

## ライセンス

[MIT](LICENSE)

# openwrt-mape-snat

[日本語](README.md)

A hotplug script for OpenWrt on MAP-E (such as v6 Plus) that matches a commercial v6 Plus router without modifying the official `map.sh`. All ports assigned to the shared IPv4 address (15 port sets × 16 ports = 240 ports on v6 Plus) become usable, and each UDP source on the home side keeps the same external port regardless of destination.

| Setup | Usable IPv4 ports (v6 Plus) | Tailscale (observed) |
|---|---|---|
| Commercial v6 Plus router | 240 (all port sets) | Direct (same line before switching to OpenWrt) |
| OpenWrt (official `map.sh` as is) | 16 ([openwrt/openwrt#11972](https://github.com/openwrt/openwrt/issues/11972)) | `MappingVariesByDestIP: false` in `tailscale netcheck` |
| OpenWrt (modified `map.sh` that uses all ports in turn; e.g., `map.sh.new` from [fakemanhk/openwrt-jp-ipoe](https://github.com/fakemanhk/openwrt-jp-ipoe)) | 240 (all port sets) | Via DERP (`MappingVariesByDestIP: true`) |
| OpenWrt (official `map.sh` + this script) | 240 (all port sets) | `direct` (`MappingVariesByDestIP: false` in `tailscale netcheck`) |

## How it works

- The official `map.sh` publishes SNAT entries per port set, but fw4 renders them with identical match conditions, so only the first port set is used ([openwrt/openwrt#11972](https://github.com/openwrt/openwrt/issues/11972)).
- On `ifup` or `ifupdate` of a `map` interface, this script reads the port sets via ubus and writes `/var/run/mape-snat.nft`, defining a NAT chain that runs before fw4's SNAT.
- For UDP, the same source address and port always map to the same port set via a fixed-seed hash, so the external port stays the same for every destination. TCP and ICMP are distributed across the port sets in turn.
- The generated file is checked with `nft -c` before use; on error it is removed and the error is logged to syslog (`logread -e mape-snat`). The file is also removed on `ifdown`.

## Scope and requirements

- Requires `firewall4` (fw4) and the `map` package.
- Applies to MAP-E, MAP-T, and lw4o6 with port sets. For a non-shared IPv4 address (no port sets), it does nothing and leaves SNAT to fw4.
- Supports only one MAP interface.

## If map.sh has been replaced

If `map.sh` has been replaced with `map.sh.new` from [fakemanhk/openwrt-jp-ipoe](https://github.com/fakemanhk/openwrt-jp-ipoe) or similar, restore the official `map.sh` before installing.

```sh
# OpenWrt 25.12 and later (apk)
apk del map && apk add map
# OpenWrt 24.10 and earlier (opkg)
opkg install --force-reinstall map
```

The `table inet mape` created by the replaced `map.sh` runs before this script's chain. Rebooting removes this table and the conntrack entries with old mappings.

## Installation

Run the following on the router.

1. Download the script to `/etc/hotplug.d/iface/10-mape-snat`. The name makes it run before the official `20-firewall`, which reloads fw4.

   ```sh
   wget -O /etc/hotplug.d/iface/10-mape-snat https://raw.githubusercontent.com/GeniusJunP/openwrt-mape-snat/main/mape-snat.hotplug
   ```

2. Register the fw4 include:

   ```sh
   uci batch <<EOF
   set firewall.mape_snat=include
   set firewall.mape_snat.type=nftables
   set firewall.mape_snat.path=/var/run/mape-snat.nft
   set firewall.mape_snat.position=table-append
   commit firewall
   EOF
   ```

3. Add the script to the files kept across sysupgrade. `/etc/hotplug.d/` is not kept by default.

   ```sh
   echo /etc/hotplug.d/iface/10-mape-snat >> /etc/sysupgrade.conf
   ```

4. Restart the MAP interface. `uci show network | grep "proto='map'"` shows its name; for example, `network.wanmap.proto='map'` means `wanmap`. MAP traffic is interrupted during the restart.

   ```sh
   ifup <interface>
   ```

   If `map.sh` was replaced, reboot the router instead (see [If map.sh has been replaced](#if-mapsh-has-been-replaced)):

   ```sh
   reboot
   ```

## Verification

Check syslog and the loaded chain on the router. The examples below use IPv4 address `192.0.2.10`, interface `wanmap`, and device `map-wanmap`.

```sh
logread -e mape-snat
```

On success, a line like the following is logged (15 port sets on v6 Plus):

```
daemon.info mape-snat: wanmap: SNAT over 15 port sets of 192.0.2.10 on map-wanmap
```

Other messages from the script:

| Message | Level | Meaning |
|---|---|---|
| `SNAT entries have no port set, leaving SNAT to fw4` | info | The IPv4 address is not shared; nothing to do |
| `no SNAT entry in data.firewall` | err | `map.sh` is not the official one (see [If map.sh has been replaced](#if-mapsh-has-been-replaced)) |
| `generated rules failed nft check: ...` | err | Rules were not generated; the message includes the error |
| `ubus call network.interface.<interface> status failed: ...` | err | Rules were not generated; the message includes the error |

Next, check the loaded chain:

```sh
nft list chain inet fw4 mape_srcnat
```

You should see a chain with `type nat hook postrouting priority srcnat - 1` and two rules: one using `jhash` for UDP and one using `numgen` for TCP and ICMP.

```
table inet fw4 {
	chain mape_srcnat {
		type nat hook postrouting priority srcnat - 1; policy accept;
		oifname "map-wanmap" jhash ip saddr . udp sport mod 15 seed 0x4d415045 vmap { ... }
		oifname "map-wanmap" meta nfproto ipv4 meta l4proto { icmp, tcp } numgen inc mod 15 vmap { ... }
	}
}
```

If using Tailscale, run `tailscale netcheck` a few times on a LAN client and check that:

- `MappingVariesByDestIP: false` is shown
- the port in `IPv4: yes, 192.0.2.10:<port>` changes between runs and is not limited to the first port set (with the official `map.sh` alone, it stays within the first 16 ports, e.g., 4496-4511 on v6 Plus)

## Removal

```sh
rm -f /etc/hotplug.d/iface/10-mape-snat /var/run/mape-snat.nft
sed -i '\#/etc/hotplug.d/iface/10-mape-snat#d' /etc/sysupgrade.conf
uci -q delete firewall.mape_snat && uci commit firewall
fw4 reload
```

## License

[MIT](LICENSE)

# Testing NSS on RE-CS-02

Releases are published automatically after build checks. They are not confirmed on hardware until the owner tests them.

## First NSS setup after flashing

Keep firewall Flow Offloading at None and leave Packet Steering disabled. Check both in LuCI.

In PuTTY, run:

```sh
uci set ecm.global.acceleration_engine='nss'
uci commit ecm
/etc/init.d/qca-nss-ecm enable
/etc/init.d/qca-nss-ecm start
```

If there is an error, report the full output before changing anything else. The reference source's ECM service deliberately does not enable itself through the usual shebang, so the enable step is needed.

## Verify

```sh
lsmod | grep -E 'qca_nss|ecm|ath11k'
cat /sys/module/ath11k/parameters/nss_offload
logread | grep -Ei 'nss|ecm|firmware.*fail' | tail -80
find /sys/kernel/debug/ecm -type f -name accelerated_count
```

Start a download or speed test from a LAN/Wi-Fi client through the WAN, then read the counters:

```sh
for family in ipv4 ipv6; do
    counter="/sys/kernel/debug/ecm/ecm_nss_$family/accelerated_count"
    if [ -r "$counter" ]; then
        echo "$counter"
        cat "$counter"
    fi
done
nss_stats ipv4
```

Capture the results while traffic is flowing; connections can expire after it stops. A loaded module does not prove offload, so compare the ECM counters with the NSS traffic.

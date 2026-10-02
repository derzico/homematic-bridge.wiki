# Loxone UDP

[Deutsch](Loxone-UDP) | [English](Loxone-UDP-en)

```yaml
loxone:
  miniserver_ip: 192.168.1.100
  udp_port: 7777
  resync_interval_seconds: 300
```

`miniserver_ip` and `udp_port` are the supported keys, not `host`/`port`. An empty address disables forwarding. A zero resync interval disables periodic full sync only.

Device, group and home events are forwarded. A full snapshot is sent after initialization on every connection, periodically, and on `POST /api/loxone/resync` with API key. The dashboard uses a session/CSRF-protected button. Resync transmits cached state, not device commands; UDP cannot acknowledge delivery.

```text
hmip_<DEVICE_ID>_ch<N>_<field>@<value>\r\n
hmip_<DEVICE_ID>_available@1\r\n
hmip_group_<GROUP_ID>_<field>@<value>\r\n
hmip_home_<field>@<value>\r\n
hmip_home_security_<field>@<value>\r\n
hmip_home_weather_<field>@<value>\r\n
hmip_home_security_zone_<ZONE>_groupId@<GROUP_ID>\r\n
shelly_<SOURCE_ID>_ch<N>_power_w@<watts>\r\n
shelly_<SOURCE_ID>_ch<N>_import_kwh@<counter>\r\n
shelly_<SOURCE_ID>_ch<N>_export_kwh@<counter>\r\n
```

Several complete lines may share one bounded UDP datagram. Booleans use 0/1; finite numeric values preserve API units (e.g. dimLevel/shutterLevel 0–1, temperatures °C). Strings use allowlists and safe formatting. Missing values are omitted, not fabricated as zero. Source IDs are stable local Shelly identifiers including meter index; read them from `/api/energy`.

Arming comes from `hmip_group_<SECURITY_ZONE_ID>_active`. The home security `active` flag only means the solution is enabled. Removed devices/groups set availability to 0; gate retained channel values with availability. Field allowlists are in `app/loxone_udp.py`.

In Loxone configure a UDP input on the selected port and extract the full variable prefix up to `@`, terminating at CR. HTTP control uses a virtual HTTP output with POST JSON and `X-API-Key`; see [API reference](API-Reference). Legacy `/hmipRGB` takes R/G/B percentages 0–100, not 0–255.

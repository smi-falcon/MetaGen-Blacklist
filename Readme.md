# MetaGen Blacklist

## Описание

Ежедневно обновляемый чёрный список доменов рекламы и трекеров для блокировщиков рекламы в форматах Hosts, Adblock/AdGuard, DNSmasq, Unbound, RPZ, Privoxy, DualServer, FQDN, IPv6 и сжатых вариантах.

## Назначение

Проект предназначен для объединения ведущих блок-листов рекламы и трекеров в единый ежедневно обновляемый источник. Это позволяет пользователю подключить один URL вместо множества отдельных списков, обеспечить максимальное покрытие и исключить необходимость ручной настройки и сопровождения. Решение ориентировано на пользователей, которым требуется централизованное обновление и минимальная конфигурация.

## Источники

Используемые блок-листы:

| | | |
| :--- | :--- | :--- |
| ✅ **StevenBlack Unified** | ✅ **HaGeZi's Multi Normal** | ✅ **1Hosts Lite** |
| ✅ **OISD Small** | ✅ **Scam Blocklist** | ✅ **NoCoin** |
| ✅ **SmartTV** | ✅ **YouTube Ads** | ✅ **NoTrack Trackers** |
| ✅ **NoTrack Malware** | ✅ **AppWarden Trackers** | ✅ **nobodysu Android** |

## Ссылки

### Для Hosts-файлов

| Формат | Описание | Ссылка |
| :--- | :--- | :--- |
| **Hosts** | Классический формат `0.0.0.0 domain` | [Blacklist_hosts.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_hosts.txt) |
| **IPv6** | То же, но через `::` для IPv6 | [Blacklist_ipv6.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_ipv6.txt) |

### Для браузерных блокировщиков

| Формат | Описание | Ссылка |
| :--- | :--- | :--- |
| **Adblock / AdGuard** | Для uBlock Origin, AdGuard, AdBlock Plus | [Blacklist_adblock.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_adblock.txt) |
| **Privoxy** | Формат `{ +block }` для Privoxy | [Blacklist_privoxy.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_privoxy.txt) |

### Для DNS-серверов

| Формат | Описание | Ссылка |
| :--- | :--- | :--- |
| **DNSmasq** | `server=/domain/` | [Blacklist_dnsmasq.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_dnsmasq.txt) |
| **Unbound** | `local-zone: "domain" always_nxdomain` | [Blacklist_unbound.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_unbound.txt) |
| **RPZ** | Response Policy Zone (BIND, PowerDNS) | [Blacklist_rpz.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_rpz.txt) |
| **DualServer** | Для DualServer DNS/DHCP | [Blacklist_dualserver.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_dualserver.txt) |

### Универсальные доменные списки

| Формат | Описание | Ссылка |
| :--- | :--- | :--- |
| **FQDN** | Просто домены, по одному в строке | [Blacklist_fqdn.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_fqdn.txt) |
| **Reduced FQDN** | FQDN без избыточных поддоменов | [Blacklist_reduced_fqdn.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_reduced_fqdn.txt) |

### Сжатые версии

| Формат | Описание | Ссылка |
| :--- | :--- | :--- |
| **Compressed** | Сжатый FQDN-список | [Blacklist_compressed.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_compressed.txt) |
| **IPv6 Compressed** | Сжатый IPv6-вариант | [Blacklist_ipv6_compressed.txt](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/Blacklist_ipv6_compressed.txt) |

## Структура

```
MetaGen-Blacklist/
├── .github/
│   └── workflows/
│       └── update-blacklist.yml
├── scripts/
│   ├── build-hosts.py
│   ├── add-header.js
│   └── add-header-and-convert.py
├── Blacklist_adblock.txt
├── Blacklist_hosts.txt
├── Blacklist_fqdn.txt
├── Blacklist_reduced_fqdn.txt
├── Blacklist_dualserver.txt
├── Blacklist_dnsmasq.txt
├── Blacklist_unbound.txt
├── Blacklist_rpz.txt
├── Blacklist_privoxy.txt
├── Blacklist_ipv6.txt
├── Blacklist_compressed.txt
├── Blacklist_ipv6_compressed.txt
├── License.md
└── Readme.md
```

## Инструменты

- `@adguard/hostlist-compiler` v3.0.0
- [Hosts-Conversions](https://github.com/ScriptTiger/Hosts-Conversions)

## Лицензия

- [MIT License](https://raw.githubusercontent.com/smi-falcon/MetaGen-Blacklist/refs/heads/main/License.md)

# Cisco Packet Tracer Labs

Коллекция лабораторных работ по сетевым технологиям, маршрутизации, коммутации и информационной безопасности, выполненная в Cisco Packet Tracer.

## Отработанные навыки и технологии
* **Коммутация (L2):** VLAN, Trunk (802.1Q), Inter-VLAN Routing (Router-on-a-Stick и L3 Switch), VTP, EtherChannel (LACP/PAgP), STP / Rapid PVST+, Port Security, защита Native VLAN, Telnet.
* **Маршрутизация (L3):** Статическая маршрутизация, маршрут по умолчанию, RIP, OSPF (Single-Area, Multi-Area, MD5-аутентификация), PPPoE.
* **Сетевые службы:** DHCP, DHCP Relay (`ip helper-address`), DNS, HTTP/Web-серверы.
* **Безопасность и NAT:** Стандартные и расширенные ACL, Static NAT / PAT, настройка DMZ, инспектирование трафика (CBAC).
* **VPN и туннелирование:** GRE-туннели, OSPF поверх GRE, IPSec VPN.
* **IP-телефония (VoIP):** Cisco Unified Communications Manager Express (CME), Voice VLAN, настройка аналоговых, IP- и программных телефонов, dial-peer.

---

## Содержание репозитория

### 01. Коммутация и VLAN

| Лабораторная работа | Ключевые темы | Файлы |
| :--- | :--- | :--- |
| **01. Основы VLAN и межвлановая маршрутизация** | VLAN, Access/Trunk порты, L3 Switch | [Перейти](./01-switching-and-vlans/01-vlan-and-intervlan-routing) |
| **02. Масштабирование VLAN и EtherChannel** | VTP, агрегирование каналов коммутаторов | [Перейти](./01-switching-and-vlans/02-vlan-scaling-and-etherchannel) |
| **03. Протокол Spanning Tree (STP)** | STP, Rapid PVST+ для нескольких VLAN | [Перейти](./01-switching-and-vlans/03-stp-configuration) |
| **04. Фильтрация MAC-адресов** | Port Security, режим Violation Restrict | [Перейти](./01-switching-and-vlans/04-port-security-mac-filtering) |
| **05. Безопасность Native VLAN** | Смена Native VLAN, защита от VLAN Hopping | [Перейти](./01-switching-and-vlans/05-native-vlan-security) |
| **06. Удаленное управление по Telnet** | Настройка SVI, VTY-линий и доступа из другой сети | [Перейти](./01-switching-and-vlans/06-telnet-remote-management) |

### 02. Маршрутизация и провайдер

| Лабораторная работа | Ключевые темы | Файлы |
| :--- | :--- | :--- |
| **01. Маршрут по умолчанию** | Default Route (`0.0.0.0/0`), выход во внешнюю сеть | [Перейти](./02-routing-and-isp/01-default-route) |
| **02. Аутентификация в OSPF** | Динамическая маршрутизация, MD5-аутентификация OSPF | [Перейти](./02-routing-and-isp/02-ospf-authentication) |
| **03. Сеть провайдера и PPPoE** | Эмуляция ISP, PPPoE, PAT и фильтрация трафика | [Перейти](./02-routing-and-isp/03-isp-pppoe-connection) |
| **04. Динамическая маршрутизация RIP** | Настройка протокола RIP, работа с конфигурацией | [Перейти](./02-routing-and-isp/04-rip-dynamic-routing) |
| **05. Многозонный OSPF (Multi-Area)** | Маршрутизация между разными зонами (Area) | [Перейти](./02-routing-and-isp/05-multi-area-ospf) |

### 03. Сетевые службы

| Лабораторная работа | Ключевые темы | Файлы |
| :--- | :--- | :--- |
| **01. DHCP и DHCP Relay** | Выдача IP-адресов в локальной и удаленной подсетях | [Перейти](./03-network-services/01-dhcp-and-dhcp-relay) |
| **02. Инфраструктура с DHCP, DNS и Web** | Комплексная настройка базовых корпоративных сервисов | [Перейти](./03-network-services/02-dhcp-dns-web-infrastructure) |

### 04. Безопасность, NAT и ACL

| Лабораторная работа | Ключевые темы | Файлы |
| :--- | :--- | :--- |
| **01. Списки контроля доступа (ACL)** | Standard и Extended ACL, фильтрация приложений | [Перейти](./04-security-nat-acl/01-standard-and-extended-acl) |
| **02. Статический NAT в сети с VLAN** | Трансляция адресов для внутренних подсетей | [Перейти](./04-security-nat-acl/02-static-nat-with-vlan) |
| **03. Создание демилитаризованной зоны (DMZ)** | Изоляция публичных серверов, правила доступа | [Перейти](./04-security-nat-acl/03-dmz-zone-setup) |
| **04. Скрытая сеть и инспектирование трафика** | CBAC (`ip inspect`), защита административной сети | [Перейти](./04-security-nat-acl/04-cbac-traffic-inspection) |

### 05. VPN-туннели

| Лабораторная работа | Ключевые темы | Файлы |
| :--- | :--- | :--- |
| **01. Объединение филиалов по GRE** | Туннелирование трафика и статическая маршрутизация | [Перейти](./05-vpn-tunnels/01-gre-tunnel-branch-offices) |
| **02. OSPF внутри VPN-туннеля** | Динамическая маршрутизация поверх GRE | [Перейти](./05-vpn-tunnels/02-ospf-over-vpn) |
| **03. Настройка IPSec VPN** | Шифрование трафика, ISAKMP/IPSec политики | [Перейти](./05-vpn-tunnels/03-ipsec-vpn-tunnel) |

### 06. IP-телефония

| Лабораторная работа | Ключевые темы | Файлы |
| :--- | :--- | :--- |
| **01. Корпоративная IP-телефония (CME)** | Номера, отдельный DHCP, Voice VLAN, dial-peer | [Перейти](./06-voip-telephony/01-cme-ip-telephony-inter-network) |


## VxLAN. Аналоги VPC

### Цель:
Настроить отказоустойчивое подключение клиентов с использованием EVPN Multihoming.

### План работ
1. Собрать схему Clos
2. Распределить адресное пространство
3. Настроить EBGP в Underlay-сети
4. Настроить Overlay на основе EVPN
5. Настроить VXLAN
6. Настроить Anycast Gateway, Symmetric IRB
7. Подготовить клиентов к работе. Настроить агрегированный канал со стороны клиента.
8. Настроить multihoming для работы в Overlay сети на коммутаторах Leaf3 и Leaf4.
9. Настроить MC-LAG с поддержкой VXLAN на коммутаторах Leaf1 и Leaf2.
10. Проверка результатов работы

### Краткое oписание объекта
У нас есть ЦОД № 1, в который входит несколько PODов и в частности, POD № 1, схему которого мы и будем собирать по топологии Clos.

На самом верхнем уровне топологии Clos PODы объединяются коммутаторами Super-Spine.

### 1. Сборка схемы Clos

Схема по топологии Clos была собрана в EVE-NG. В качестве основных элементов схемы, Spine- и Leaf-коммутаторов, использовались виртуальные образы Arista vEOS-lab версии 4.29.2F.
В роли клиентов также выступают виртуальные образы Arista vEOS-lab версии 4.29.2F. Именно они будут являться источником трафика, именно их MAC-адреса будут транслироваться соседям по фабрике.

![alt-текст](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-7/images/scheme.png)

В начале работы на каждом коммутаторе активируем в EOS мультиагентную архитектуру для протоколов маршрутизации. Это необходимо для функционирования EVPN.
```
service routing protocols model multi-agent
```

### 2. Распределение адресного пространства

В качестве протокола, на котором будет строиться Underlay, был выбран IPv6. BGP-соседство в Underlay будем строить от Link-Local адресов.

Таким образом, остаётся назначить IPv6-адреса только интерфейсам loopback 0. Пусть IPv6-адреса, назначаемые интерфейсам loopback 0 на Spine-коммутаторах принадлежат сети fd12:dc1:1:0::/63, а на Leaf-коммутаторах сети fd12:dc1:1:2::/63

Также необходимо определиться с номерами автомномных систем (AS). Они будут из диапазона приватных ASN.
Чтобы трафик между Leaf-коммутаторами проходил ровно через один Spine-коммутатор, Spine1 и Spine2 будут иметь одинаковые номера AS. Пусть эти номера будут равными 64520. А Leaf-коммутаторам ASN будем назначать по-порядку: 64521, 64522, 64523 и т.д.

Для того, чтобы заработал anycast-gateway, необходим IP-адрес на VLAN-интефейсе.

Сведём полученные данные в таблицу:

Device|loopback 0|loopback 1|router-id|ASN|VLAN10|VLAN20|
------|----------|----------|---------|---|------|------|
Spine1|fd12:dc1:1::1/128||10.1.1.1|64520||
Spine2|fd12:dc1:1::2/128||10.1.1.2|64520||
Leaf1|fd12:dc1:1:2::3/128|fd12:dc1:100::100|10.1.1.3|64521|10.10.1.223/24|10.20.1.223/24|
Leaf2|fd12:dc1:1:2::4/128|fd12:dc1:100::100|10.1.1.4|64522|10.10.1.224/24|10.20.1.224/24
Leaf3|fd12:dc1:1:2::5/128||10.1.1.5|64523|10.10.1.225/24|10.20.1.225/24
Leaf4|fd12:dc1:1:2::5/128||10.1.1.6|64524|10.10.1.226/24|10.20.1.226/24

где:  
- loopback 0 3-ий и 4-ый октеты - Порядковый номер ЦОДа - dc1;  
- loopback 0 6-ой октет - Порядковый номер POD - 1;  
- loopback 0 16-ый октет Порядковый номер устройства в POD;  
- router-id 2-ой октет Порядковый номер ЦОДа - 1;  
- router-id 3-ой октет Порядковый номер POD - 1;  
- router-id 4-ой октет - Порядковый номер устройства в POD.  

У нас есть также клиенты Host1 и Host2. Они принимают оба VLAN: и 10 и 20. Назначим каждому VLAN-интерфейсу на них IP-адреса, а каждому VLAN свой VNI:

Device|IP-адрес|VLAN ID|VNI
------|--------|-------|--
Host1|10.10.1.3/24|10|1000010
Host1|10.20.1.18/24|20|1000020
Host2|10.10.1.14/24|10|1000010
Host2|10.20.1.5/24|20|1000020

Примечание: Для краткости не будем приводить здесь команды назначения IPv6 адресов на интерфейсы loopback 0 и 1 каждого коммутатора. Они показаны в листингах конфигураций оборудования.

### 3. Настройка EBGP (Underlay)

На примере коммутатора Spine1 покажем как выполнялась конфигурация коммутаторов в POD:

- включаем на коммутаторе маршрутизацию IPv6:
```
Spine1(config)ipv6 unicast-routing vrf default
```

Переводим интерфейсы в режим маршрутизации, устанавливаем MTU равным 9000, включаем IPv6:
```
interface Ethernet1
   mtu 9000
   no switchport
   ipv6 enable
interface Ethernet2
   mtu 9000
   no switchport
   ipv6 enable
interface Ethernet3
   mtu 9000
   no switchport
   ipv6 enable
```

- объявим peer-filter LEAF-AS-NUMBERS, включающий диапазон номеров приватных AS на Leaf 64521-64535;
```
peer-filter LEAF-AS-NUMBERS
   10 match as-range 64521-64535 result accept
```

- далее, в vrf default запускаем процесс BGP и указываем Link-Local адреса интерфейсов Leaf-коммутаторов:
```
router bgp 64520
   router-id 10.1.1.1
   no bgp default ipv4-unicast
   timers bgp 3 9
   maximum-paths 2 ecmp 2
   neighbor UNDERLAY peer group
   redistribute connected route-map rm-connected
   neighbor interface Et1-2 peer-group UNDERLAY peer-filter LEAF-AS-NUMBER
   !
   address-family ipv4
      no neighbor UNDERLAY activate
   !
   address-family ipv6
      neighbor UNDERLAY activate
```
Обращаем внимание на ньюанс, что в peer-group UNDERLAY в качестве соседей мы напрямую указываем интерфейсы ethernet 1,2,3 коммутатора Spine1. Это говорит о том, что мы строим соседство от Link-Local адресов.

- далее необходимо объявить, что мы будем анонсировать нашим соседям. Для этого в настройки процесса BGP добавляем строку с ссылкой на карту маршрутизации:
```
router bgp 64520
   redistribute connected route-map rm-connected
   exit
```
- ну и создаём саму карту маршрутизации, которая указывает, что анонсировать нужно IPv6-адреса интерфейсов Loopback 0:
```
route-map rm-connected permit 10
   match interface Loopback0
```
Аналогичные действия выполняем на всех коммутаторах. На Leaf-коммутаторах нет необходимости создавать peer-filter так, как ASN у наших Spine-коммутаторов один 64520 и для подключения к Spine-коммутаторам у них задействованы только 2 интерфейса Ethernet 1 и Ethernet 2. По окончании мы видим, что соседства поднялись и получены маршруты:
```
Spine1#show ipv6 bgp summary
BGP summary information for VRF default
Router identifier 10.1.1.1, local AS number 64520
Neighbor Status Codes: m - Under maintenance
  Neighbor                    V AS           MsgRcvd   MsgSent  InQ OutQ  Up/Down State   PfxRcd PfxAcc
  fe80::5200:ff:fe03:3766%Et2 4 64522            853       856    0    0 00:36:12 Estab   2      2
  fe80::5200:ff:fe15:f4e8%Et3 4 64523            852       856    0    0 00:36:13 Estab   1      1
  fe80::5200:ff:fed5:5dc0%Et1 4 64521            856       860    0    0 00:36:12 Estab   2      2
  fe80::5200:ff:fef6:ad37%Et4 4 64524            858       853    0    0 00:36:12 Estab   1      1
Spine1#show ipv6 route bgp

VRF: default
Displaying 5 of 9 IPv6 routing table entries
Codes: C - connected, S - static, K - kernel, O3 - OSPFv3,
       B - Other BGP Routes, A B - BGP Aggregate, R - RIP,
       I L1 - IS-IS level 1, I L2 - IS-IS level 2, DH - DHCP,
       NG - Nexthop Group Static Route, M - Martian,
       DP - Dynamic Policy Route, L - VRF Leaked,
       RC - Route Cache Route

 B E      fd12:dc1:1:2::3/128 [200/0]
           via fe80::5200:ff:fed5:5dc0, Ethernet1
 B E      fd12:dc1:1:2::4/128 [200/0]
           via fe80::5200:ff:fe03:3766, Ethernet2
 B E      fd12:dc1:1:2::5/128 [200/0]
           via fe80::5200:ff:fe15:f4e8, Ethernet3
 B E      fd12:dc1:1:2::6/128 [200/0]
           via fe80::5200:ff:fef6:ad37, Ethernet4
 B E      fd12:dc1:100::100/128 [200/0]
           via fe80::5200:ff:fed5:5dc0, Ethernet1
           via fe80::5200:ff:fe03:3766, Ethernet2
```

### 4. Настройка EBGP (Overlay)

Соседство на уровне Overlay будем строить от интерфейсов Loopback 0.
Процедура настройки EVPN на Spine- и Leaf-коммутаторах будут отличаться друг от друга.  
Опишем сначала процедуру настройки на Spine-коммутаторе. В настройках процесса BGP 64520 создаем отдельную peer group OVERLAY и указываем какую сеть IPv6 (Loopback 0) слушать, чтобы установить соседство с указанными в peer-filter номерами AS:
```
router bgp 64520
   bgp listen range fd12:dc1:1:2::/64 peer-group OVERLAY peer-filter LEAF-AS-NUMBERS
   neighbor OVERLAY peer group
   neighbor OVERLAY update-source Loopback0
   neighbor OVERLAY ebgp-multihop 2
   neighbor OVERLAY route-reflector-client
   neighbor OVERLAY send-community extended
   neighbor OVERLAY maximum-routes 0
   !
   address-family evpn
      neighbor OVERLAY activate 
      no neighbor UNDERLAY activate 
   !  
   address-family ipv4 
      no neighbor OVERLAY activate
      no neighbor UNDERLAY activate
   !
   address-family ipv6
      no neighbor OVERLAY activate 
      neighbor UNDERLAY activate 

``` 

Незабываем указать, что наши Spine будут являться клиентами и отражать маршруты, а также то, что максимальное число транзитных хопов для EBGP 2. 

На Leaf-коммутаторах нет необходимости создавать peer-filter так, как ASN у наших Spine-коммутаторов один 64520. Кроме того, мы здесь должны будем указать IPv6 адреса, прописанные на Loopback 0 Spine-коммутаторов (пример для Leaf1):
```
router bgp 64521
   router-id 10.1.1.3
   no bgp default ipv4-unicast
   timers bgp 3 9
   maximum-paths 2 ecmp 2
   neighbor OVERLAY peer group
   neighbor OVERLAY remote-as 64520
   neighbor OVERLAY update-source Loopback0
   neighbor OVERLAY ebgp-multihop 2
   neighbor OVERLAY send-community extended
   neighbor fd12:dc1:1::1 peer group OVERLAY
   neighbor fd12:dc1:1::2 peer group OVERLAY
   !
   address-family evpn
      neighbor OVERLAY activate
      no neighbor UNDERLAY activate
   !
   address-family ipv4
      no neighbor OVERLAY activate
      no neighbor UNDERLAY activate
   !
   address-family ipv6
      no neighbor OVERLAY activate
      neighbor UNDERLAY activate
```
Смотрим что у нас получилось:
- Spine1:
```
Spine1#show bgp summary
BGP summary information for VRF default
Router identifier 10.1.1.1, local AS number 64520
Neighbor                             AS Session State AFI/SAFI                AFI/SAFI State   NLRI Rcd   NLRI Acc
--------------------------- ----------- ------------- ----------------------- -------------- ---------- ----------
fd12:dc1:1:2::3                   64521 Established   L2VPN EVPN              Negotiated              2          2
fd12:dc1:1:2::4                   64522 Established   L2VPN EVPN              Negotiated              2          2
fd12:dc1:1:2::5                   64523 Established   L2VPN EVPN              Negotiated             10         10
fd12:dc1:1:2::6                   64524 Established   L2VPN EVPN              Negotiated              8          8
fe80::5200:ff:fe03:3766%Et2       64522 Established   IPv6 Unicast            Negotiated              2          2
fe80::5200:ff:fe15:f4e8%Et3       64523 Established   IPv6 Unicast            Negotiated              1          1
fe80::5200:ff:fed5:5dc0%Et1       64521 Established   IPv6 Unicast            Negotiated              2          2
fe80::5200:ff:fef6:ad37%Et4       64524 Established   IPv6 Unicast            Negotiated              1          1
```
- Leaf1:
```
Leaf1(config-router-bgp)#show bgp summary
BGP summary information for VRF default
Router identifier 10.1.1.3, local AS number 64521
Neighbor                             AS Session State AFI/SAFI                AFI/SAFI State   NLRI Rcd   NLRI Acc
--------------------------- ----------- ------------- ----------------------- -------------- ---------- ----------
fd12:dc1:1::1                     64520 Established   L2VPN EVPN              Negotiated             20         20
fd12:dc1:1::2                     64520 Established   L2VPN EVPN              Negotiated             20         20
fe80::5200:ff:fecb:38c2%Et2       64520 Established   IPv6 Unicast            Negotiated              4          4
fe80::5200:ff:fed7:ee0b%Et1       64520 Established   IPv6 Unicast            Negotiated              5          5
```
Итак, BGP-соседство установлено, переходим к следующему этапу, а именно к построению VXLAN.

### 5. Настройка VXLAN

На каждом Leaf-коммутаторе создаём интерфейс VXLAN и каждому VLAN сопоставляем его VNI.
Так как, Leaf1 и Leaf2 коммутаторы будут объединены в MC-LAG пару, то они будут выступать в фабрике, как единый VTEP.
Поэтому мы на интерфейс loopback 1 на обоих коммутаторах прописали одинаковый ipv6-адрес и же будет источником для VXLAN-интерфейса:

```
interface Vxlan1
   vxlan source-interface Loopback1
   vxlan udp-port 4789
   vxlan encapsulation ipv6
   vxlan vlan 10 vni 1000010
   vxlan vlan 20 vni 1000020
   vxlan learn-restrict any
```

Leaf3 и Leaf4 коммутаторы будут объединены c помощью технологии Multihoming и нам не требуется, чтобы коммутаторы представлялись единым VTEP. Поэтому на них источником для VXLAN-интерфейса будут традиционно служить loopback 0 интерфейсы с уникальными ipv6-адресами:

```
interface Vxlan1
   vxlan source-interface Loopback1
```

В настройках процесса BGP указываем, что нужно дистрибьютить:
```
router bgp 64521
   vlan 10
      rd auto
      route-target both 10:1000010
      redistribute learned
   !
   vlan 20
      rd auto
      route-target both 20:1000020
      redistribute learned
   !
```

### 6. Настройка Anycast Gateway, Symmetric IRB

Предварительно в режиме глобальной конфигурации включаем маршрутизацию IPv4: ip routing.

#### Anycast Gateway

Для того, чтобы Anycast Gateway заработал создаём VLAN-интерфейсы и в каждом из них пропишем адрес виртуального роутера, свободный адрес из этой подсети (см. Создание плана адресации), а на глобальном уровне зададим его MAC-адрес:
```
interface Vlan10
   ip address 10.10.1.223/24
   ip virtual-router address 10.10.1.1
interface Vlan20
   ip address 10.20.1.223/24
   ip virtual-router address 10.20.1.1
ip virtual-router mac-address 0011.2233.4455 
```

Выполняем эти действия на каждом Leaf-коммутаторе согласно разработанному IP-плану.

#### Symmetric IRB

Создаём VRF-инстанс, VLAN-интерфейсы помещаем в созданный VRF. В настройках интерфейса VXLAN для нового VRF назначаем свой VNI. Включаем IPv4-маршрутизацию в этом VRF и на уровне router bgp создаем соответствующий VRf-контекст, в котором укажем как будут подписаны префиксы, какими community маркироваться будут маршруты при экспорте и фильтроваться при импорте, и чтобы редистрибьютились именно подсети этого VRF.

```
vrf instance VRF2026

interface Vlan10
   vrf VRF2026
   ip address 10.10.1.223/24
   ip virtual-router address 10.10.1.1
!
interface Vlan20
   vrf VRF2026
   ip address 10.20.1.223/24
   ip virtual-router address 10.20.1.1
!
interface Vxlan1
   vxlan vrf VRF2026 vni 1111111
   vxlan learn-restrict any
!
ip routing vrf VRF2026
!
router bgp 64523
   vrf VRF2026
      rd 64523:3
      route-target import evpn 1:1111111
      route-target export evpn 1:1111111
```

### 7. Подготовка клиентов к работе. Настройка агрегированный каналa со стороны клиента.

В ходе выполнения этапа 1 мы уже подключили наших клиентов к Leaf-коммутаторам двумя линками.
Теперь уделим время их настройке. Покажем настройку на примере Host1:

```
vlan 10
   name PROD
!
vlan 20
   name DEV
!
vrf instance DEV
!
vrf instance PROD
!
interface Port-Channel1
   description Host1
   switchport trunk allowed vlan 10,20
   switchport mode trunk
!
interface Ethernet1
   channel-group 1 mode active
!
interface Ethernet2
   channel-group 1 mode active
!
interface Vlan10
   vrf PROD
   ip address 10.10.1.3/24
!
interface Vlan20
   vrf DEV
   ip address 10.20.1.18/24
!
no ip routing
ip routing vrf DEV
ip routing vrf PROD
!
ip route vrf DEV 0.0.0.0/0 10.20.1.1
ip route vrf PROD 0.0.0.0/0 10.10.1.1
```

В двух словах:
- Мы создали на клиентах VLAN и VLAN-интерфейсы, каждый из которых поместили в разные VRF. Разрешили маршрутизацию в этих VRF и прописали маршруты по умолчанию.
- Создали аггрегированные каналы на каждом из клиентов, и поместили в него физические интерфейсы Ethernet 1 и Ethernet 2.

### 8. Настройка multihoming для работы в Overlay сети на коммутаторах Leaf3 и Leaf4.

```
interface Port-Channel10
   switchport trunk allowed vlan 10,20
   switchport mode trunk
   !
   evpn ethernet-segment
      identifier 0000:1111:1111:3333:4444
      designated-forwarder election algorithm preference 100
      route-target import 11:11:11:11:11:11
   lacp system-id 1111.1111.1111
!
interface Ethernet1
   link tracking group TEST upstream
!
interface Ethernet2
   link tracking group TEST upstream
!
interface Ethernet3
   switchport trunk allowed vlan 10,20
   switchport mode trunk
   channel-group 10 mode active
   link tracking group TEST downstream
```

Обращаем внимание, что мы создали интерфейс port-channel 10, в котором разместили основные настройки Multihoming. На физических интерфейсах Ethernet 1 и Ethernet 2, которые подключены к Spine-коммутаторам, мы указали, что они являются восходящими. Интерфейс Ethernet 3, к которому подключен Host1, мы поместили в port-channel 10 и указали, что он нисходящий для трафика.

### 9. Настройка MC-LAG с поддержкой VXLAN на коммутаторах Leaf1 и Leaf2. 

- Создаём VLAN 4094 и помещаем его в группу MLAG
- Создаём VRF-инстанс MGMT 
- Настраиваем аггрегированный интерфейс port-channel 30 и тоже добавляем его в группу MLAG. Этот интерфейс необходим для сетевого взаимодействия с MLAG-партнёром (peer-link).
- Настраиваем аггрегированный интерфейс port-channel 100 для сетевого взаимодействия с клиентом и присваиваем ему mlag-id 100. 
- Помещаем Ethernet 3 в port-channel 100, а Ethernet 4 и 5 в port-channel 30.
- Интерфейс Management 1 помещаем в VRF MGMT и назначаем IP-адрес. Он будет резервировать peer-link
- Прописываем IP-адрес на VLAN-интерфейс 4094.
- Активируем ipv4-маршрутизацию в VRF MGMT.
- Ну и наконец настраиваем сам MC-LAG, указывая VLAN4094 и IP-адреса партнёра в том же VLAN, так и IP-адрес партнёра в VRF MGMT.
```
vlan 4094
   name MLAG
   trunk group MLAG
!
vrf instance MGMT
!
interface Port-Channel30
   description MLAG
   switchport mode trunk
   switchport trunk group MLAG
   spanning-tree link-type point-to-point
!
interface Port-Channel100
   description DWL-HOST1
   switchport trunk allowed vlan 10,20
   switchport mode trunk
   mlag 100
!
interface Ethernet3
   description DWL-HOST1
   speed 100full
   switchport trunk allowed vlan 10,20
   switchport mode trunk
   channel-group 100 mode active
!
interface Ethernet4
   description MLAG
   channel-group 30 mode active
!
interface Ethernet5
   description MLAG
   channel-group 30 mode active
!
interface Management1
   vrf MGMT
   ip address 172.16.30.0/31
!
interface Vlan4094
   ip address 10.230.0.0/31
!
ip routing vrf MGMT
!
mlag configuration
   domain-id LEAVES1-2
   local-interface Vlan4094
   peer-address 10.230.0.1
   peer-address heartbeat 172.16.30.1 vrf MGMT
   peer-link Port-Channel30
   dual-primary detection delay 1 action errdisable all-interfaces
!
```

### 10. Проверка результатов работы

- В начале смотрим разаботал ли у нас MLAG на коммутаторах Leaf1 и Leaf2 (статусы должны быть active и connected):
  - Leaf1:
```
Leaf1#show mlag
MLAG Configuration:
domain-id                          :           LEAVES1-2
local-interface                    :            Vlan4094
peer-address                       :          10.230.0.1
peer-link                          :      Port-Channel30
hb-peer-address                    :         172.16.30.1
hb-peer-vrf                        :                MGMT
peer-config                        :        inconsistent

MLAG Status:
state                              :              Active
negotiation status                 :           Connected
peer-link status                   :                  Up
local-int status                   :                  Up
system-id                          :   52:00:00:03:37:66
dual-primary detection             :          Configured
dual-primary interface errdisabled :               False

MLAG Ports:
Disabled                           :                   0
Configured                         :                   0
Inactive                           :                   0
Active-partial                     :                   0
Active-full                        :                   1
```
  - Leaf2:
```
  Leaf2#show mlag
MLAG Configuration:
domain-id                          :           LEAVES1-2
local-interface                    :            Vlan4094
peer-address                       :          10.230.0.0
peer-link                          :      Port-Channel30
hb-peer-address                    :         172.16.30.0
hb-peer-vrf                        :                MGMT
peer-config                        :        inconsistent

MLAG Status:
state                              :              Active
negotiation status                 :           Connected
peer-link status                   :                  Up
local-int status                   :                  Up
system-id                          :   52:00:00:03:37:66
dual-primary detection             :          Configured
dual-primary interface errdisabled :               False

MLAG Ports:
Disabled                           :                   0
Configured                         :                   0
Inactive                           :                   0
Active-partial                     :                   0
Active-full                        :                   1
```

- Смотрим работает ли у нас Multihoming:
  - маршруты type-4. Оба коммутатора должны транслировать один и тот же ethernet-segment. Для одного ESI — два маршрута Type‑4 от Leaf, с которым установлено соседство:
    - Leaf3:
```
Leaf3#show bgp evpn route-type ethernet-segment
BGP routing table information for VRF default
Router identifier 10.1.1.5, local AS number 64523
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >      RD: 10.1.1.5:1 ethernet-segment 0000:1111:1111:3333:4444 fd12:dc1:1:2::5
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.6:1 ethernet-segment 0000:1111:1111:3333:4444 fd12:dc1:1:2::6
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
 *  ec    RD: 10.1.1.6:1 ethernet-segment 0000:1111:1111:3333:4444 fd12:dc1:1:2::6
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
```
    - Leaf4:
```
Leaf4#show bgp evpn route-type ethernet-segment
BGP routing table information for VRF default
Router identifier 10.1.1.6, local AS number 64524
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 10.1.1.5:1 ethernet-segment 0000:1111:1111:3333:4444 fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:1 ethernet-segment 0000:1111:1111:3333:4444 fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >      RD: 10.1.1.6:1 ethernet-segment 0000:1111:1111:3333:4444 fd12:dc1:1:2::6
                                 -                     -       -       0       i
```
  - маршруты type-1. Одинаковые маршруты от обоих коммутаторов с одним и тем же ethernet-segment id, причём у них уникальные RD:
    -Leaf3:
```
Leaf3#show bgp evpn route-type auto-discovery
BGP routing table information for VRF default
Router identifier 10.1.1.5, local AS number 64523
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >      RD: 10.1.1.5:10 auto-discovery 0 0000:1111:1111:3333:4444
                                 -                     -       -       0       i
 * >      RD: 10.1.1.5:20 auto-discovery 0 0000:1111:1111:3333:4444
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.6:10 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
 *  ec    RD: 10.1.1.6:10 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
 * >Ec    RD: 10.1.1.6:20 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
 *  ec    RD: 10.1.1.6:20 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
 * >      RD: 10.1.1.5:1 auto-discovery 0000:1111:1111:3333:4444
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.6:1 auto-discovery 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
 *  ec    RD: 10.1.1.6:1 auto-discovery 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::6       -       100     0       64520 64524 i
```
    - Leaf4:
```
    Leaf4#show bgp evpn route-type auto-discovery
BGP routing table information for VRF default
Router identifier 10.1.1.6, local AS number 64524
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 10.1.1.5:10 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:10 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >Ec    RD: 10.1.1.5:20 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:20 auto-discovery 0 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >      RD: 10.1.1.6:10 auto-discovery 0 0000:1111:1111:3333:4444
                                 -                     -       -       0       i
 * >      RD: 10.1.1.6:20 auto-discovery 0 0000:1111:1111:3333:4444
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.5:1 auto-discovery 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:1 auto-discovery 0000:1111:1111:3333:4444
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >      RD: 10.1.1.6:1 auto-discovery 0000:1111:1111:3333:4444
                                 -                     -       -       0       i
```

- Проверяем связность хостов:

![alt-текст](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-7/images/hosts_are_pinging_hosts.png)

Как видим хосты пингуют свои шлюзы, и своих соседей в том же VLAN.

- Проверяем наличие связности при отказе линка между Host2 и Leaf3 (Multihoming):

![alt-текст](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-7/images/L2_H2_Link_down.png)

![alt-текст](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-7/images/hosts_are_pinging_hosts_wo_Eth1.png)

- Проверяем наличие связности при отказе линка между Host1 и Leaf1 (MLAG):
- 


- Смотрим маршруты каких типов мы получили по EVPN на Leaf-коммутаторах:
```
Leaf-1#show bgp evpn
BGP routing table information for VRF default
Router identifier 10.1.1.3, local AS number 64521
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >      RD: 10.1.1.3:10 mac-ip 0050.7966.6806
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.4:10 mac-ip 0050.7966.6807
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:10 mac-ip 0050.7966.6807
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 10.1.1.4:20 mac-ip 0050.7966.6808
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:20 mac-ip 0050.7966.6808
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 10.1.1.5:20 mac-ip 0050.7966.6809
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:20 mac-ip 0050.7966.6809
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >      RD: 10.1.1.3:10 imet fd12:dc1:1:2::3
                                 -                     -       -       0       i
 * >      RD: 10.1.1.3:20 imet fd12:dc1:1:2::3
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.4:10 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:10 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 10.1.1.4:20 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:20 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 10.1.1.5:10 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:10 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >Ec    RD: 10.1.1.5:20 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:20 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >      RD: 64521:3 ip-prefix 10.10.1.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 64522:4 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 64522:4 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 64523:5 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 64523:5 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >      RD: 64521:3 ip-prefix 10.20.1.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 64522:4 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 64522:4 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 64523:5 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 64523:5 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
```
```
Leaf-2#show bgp evpn
BGP routing table information for VRF default
Router identifier 10.1.1.4, local AS number 64522
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 10.1.1.3:10 mac-ip 0050.7966.6806
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 10.1.1.3:10 mac-ip 0050.7966.6806
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >      RD: 10.1.1.4:10 mac-ip 0050.7966.6807
                                 -                     -       -       0       i
 * >      RD: 10.1.1.4:20 mac-ip 0050.7966.6808
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.5:20 mac-ip 0050.7966.6809
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:20 mac-ip 0050.7966.6809
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >Ec    RD: 10.1.1.3:10 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 10.1.1.3:10 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >Ec    RD: 10.1.1.3:20 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 10.1.1.3:20 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >      RD: 10.1.1.4:10 imet fd12:dc1:1:2::4
                                 -                     -       -       0       i
 * >      RD: 10.1.1.4:20 imet fd12:dc1:1:2::4
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.5:10 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:10 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >Ec    RD: 10.1.1.5:20 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 10.1.1.5:20 imet fd12:dc1:1:2::5
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >Ec    RD: 64521:3 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 64521:3 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >      RD: 64522:4 ip-prefix 10.10.1.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 64523:5 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 64523:5 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 * >Ec    RD: 64521:3 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 64521:3 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >      RD: 64522:4 ip-prefix 10.20.1.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 64523:5 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
 *  ec    RD: 64523:5 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::5       -       100     0       64520 64523 i
```
```
Leaf-3#show bgp evpn
BGP routing table information for VRF default
Router identifier 10.1.1.5, local AS number 64523
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence
Origin codes: i - IGP, e - EGP, ? - incomplete
AS Path Attributes: Or-ID - Originator ID, C-LST - Cluster List, LL Nexthop - Link Local Nexthop

          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 10.1.1.3:10 mac-ip 0050.7966.6806
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 10.1.1.3:10 mac-ip 0050.7966.6806
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >Ec    RD: 10.1.1.4:10 mac-ip 0050.7966.6807
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:10 mac-ip 0050.7966.6807
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 10.1.1.4:20 mac-ip 0050.7966.6808
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:20 mac-ip 0050.7966.6808
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >      RD: 10.1.1.5:20 mac-ip 0050.7966.6809
                                 -                     -       -       0       i
 * >Ec    RD: 10.1.1.3:10 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 10.1.1.3:10 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >Ec    RD: 10.1.1.3:20 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 10.1.1.3:20 imet fd12:dc1:1:2::3
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >Ec    RD: 10.1.1.4:10 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:10 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >Ec    RD: 10.1.1.4:20 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 10.1.1.4:20 imet fd12:dc1:1:2::4
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >      RD: 10.1.1.5:10 imet fd12:dc1:1:2::5
                                 -                     -       -       0       i
 * >      RD: 10.1.1.5:20 imet fd12:dc1:1:2::5
                                 -                     -       -       0       i
 * >Ec    RD: 64521:3 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 64521:3 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >Ec    RD: 64522:4 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 64522:4 ip-prefix 10.10.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >      RD: 64523:5 ip-prefix 10.10.1.0/24
                                 -                     -       -       0       i
 * >Ec    RD: 64521:3 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 *  ec    RD: 64521:3 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::3       -       100     0       64520 64521 i
 * >Ec    RD: 64522:4 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 *  ec    RD: 64522:4 ip-prefix 10.20.1.0/24
                                 fd12:dc1:1:2::4       -       100     0       64520 64522 i
 * >      RD: 64523:5 ip-prefix 10.20.1.0/24
                                 -                     -       -       0       i
```

- Таблицы MAC-адрессов каждого Leaf:

```
Leaf-1#show mac-address-table
          Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports      Moves   Last Move
----    -----------       ----        -----      -----   ---------
   1    0011.2233.4455    STATIC      Cpu
  10    0011.2233.4455    STATIC      Cpu
  10    0050.7966.6806    DYNAMIC     Et3        1       0:00:09 ago
  10    0050.7966.6807    DYNAMIC     Vx1        1       0:00:09 ago
  20    0011.2233.4455    STATIC      Cpu
  20    0050.7966.6808    DYNAMIC     Vx1        1       0:00:09 ago
  20    0050.7966.6809    DYNAMIC     Vx1        1       0:00:09 ago
4094    0011.2233.4455    STATIC      Cpu
4094    5000.0003.3766    DYNAMIC     Vx1        1       2:00:33 ago
4094    5000.0015.f4e8    DYNAMIC     Vx1        1       2:00:01 ago
Total Mac Addresses for this criterion: 10
```
```
Leaf-2#show mac-address-table
          Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports      Moves   Last Move
----    -----------       ----        -----      -----   ---------
   1    0011.2233.4455    STATIC      Cpu
  10    0011.2233.4455    STATIC      Cpu
  10    0050.7966.6806    DYNAMIC     Vx1        1       0:01:22 ago
  10    0050.7966.6807    DYNAMIC     Et3        1       0:01:22 ago
  20    0011.2233.4455    STATIC      Cpu
  20    0050.7966.6808    DYNAMIC     Et4        1       0:01:22 ago
  20    0050.7966.6809    DYNAMIC     Vx1        1       0:01:22 ago
4094    0011.2233.4455    STATIC      Cpu
4094    5000.0015.f4e8    DYNAMIC     Vx1        1       2:01:15 ago
4094    5000.00d5.5dc0    DYNAMIC     Vx1        1       2:11:14 ago
Total Mac Addresses for this criterion: 10

          Multicast Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       ----        -----
Total Mac Addresses for this criterion: 0
```
```
Leaf-3#show mac-address-table
          Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports      Moves   Last Move
----    -----------       ----        -----      -----   ---------
   1    0011.2233.4455    STATIC      Cpu
  10    0011.2233.4455    STATIC      Cpu
  10    0050.7966.6806    DYNAMIC     Vx1        1       0:02:15 ago
  10    0050.7966.6807    DYNAMIC     Vx1        1       0:02:15 ago
  20    0011.2233.4455    STATIC      Cpu
  20    0050.7966.6808    DYNAMIC     Vx1        1       0:02:15 ago
  20    0050.7966.6809    DYNAMIC     Et3        1       0:02:15 ago
4094    0011.2233.4455    STATIC      Cpu
4094    5000.0003.3766    DYNAMIC     Vx1        1       2:02:39 ago
4094    5000.00d5.5dc0    DYNAMIC     Vx1        1       2:12:07 ago
Total Mac Addresses for this criterion: 10

          Multicast Mac Address Table
------------------------------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       ----        -----
Total Mac Addresses for this criterion: 0
```

- ARP-записи IPv4 в VRF2026 на каждом Leaf-коммутаторе:
```
Leaf-1#show ip arp vrf VRF2026
Address         Age (sec)  Hardware Addr   Interface
10.20.1.5         0:50:47  0050.7966.6809  Vlan20, Vxlan1
10.20.1.18        0:32:44  0050.7966.6808  Vlan20, Vxlan1
```
```
Leaf-2#show ip arp vrf VRF2026
Address         Age (sec)  Hardware Addr   Interface
10.10.1.3         0:31:40  0050.7966.6806  Vlan10, Vxlan1
10.20.1.5         0:31:40  0050.7966.6809  Vlan20, Vxlan1
```
```
Leaf-3#show ip arp vrf VRF2026
Address         Age (sec)  Hardware Addr   Interface
10.10.1.3         0:48:51  0050.7966.6806  Vlan10, Vxlan1
10.10.1.14        0:30:48  0050.7966.6807  Vlan10, Vxlan1
```
Как видим на каждом Leaf получены ARP-записи по хостам подключенным в другие Leaf и в другие VLAN.

- Проверим работу Anycast-gateway:
![alt-text](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-6/leaves_are_pinging_virtual_gw1.png)
![alt-text](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-6/leaves_are_pinging_virtual_gw2.png)
Хосты пингуют IP-адрес виртуалльного шлюза.

- Проверяем работу Symmetric IRB:
![alt-text](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-6/IRB_leaves_are_pinging_leaves1.png)
![alt-text](https://github.com/Gord-Gord/dc-network-design/blob/main/hometasks/dc-ht-6/leaves_are_pinging_leaves2.png)
Хосты обмениваются трафиком с хостами в других коммутаторах и в других VLAN.

Выводы:
1. Настроены VLAN и VNI, к которым подключены клиенты.
2. Настроен Anycast gateway в каждом VLAN и хосты видят его.
3. Настроена маршрутизация по технологии Symmetric IRB - мы получаем маршруты Type 2, хосты в разных VLAN обмениваются трафиком.

#### Листинги

[Spine-1.cfg](./Spine-1.cfg)  
[Spine2-.cfg](./Spine-2.cfg)  
[Leaf-1.cfg](./Leaf-1.cfg)  
[Leaf-2.cfg](./Leaf-2.cfg)  
[Leaf-3.cfg](./Leaf-3.cfg)

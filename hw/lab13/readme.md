# Лабораторная работа 13 - Настройка протоколов CDP, LLDP и NTP
### Топология
![](lab13_1.png)

| Устройство | Интерфейс   | IP-адрес   | Маска подсети   | Шлюз по умолчанию |
|------------|-------------|------------|-----------------|-------------------|
| R1         | Loopback1   | 172.16.1.1 | 255.255.255.0   | —                 |
| R1         | G0/0/1      | 10.22.0.1  | 255.255.255.0   | —                 |
| S1         | SVI VLAN 1  | 10.22.0.2  | 255.255.255.0   | 10.22.0.1         |
| S2         | SVI VLAN 1  | 10.22.0.3  | 255.255.255.0   | 10.22.0.1         |

### Задачи  

Часть 1. Создание сети и настройка основных параметров устройства  
Часть 2. Обнаружение сетевых ресурсов с помощью протокола CDP  
Часть 3. Обнаружение сетевых ресурсов с помощью протокола LLDP  
Часть 4. Настройка и проверка NTP  

### Решение

Часть 1. Создание сети и настройка основных параметров
Базовая настройка R1

```
en
conf t
hostname R1
no ip domain-lookup
enable secret class
line console 0
 password cisco
 login
line vty 0 4
 password cisco
 login
service password-encryption
banner motd # AUTHORIZED ACCESS ONLY! #
interface g0/0/1
 ip address 10.22.0.1 255.255.255.0
 no shutdown
exit
interface loopback 1
 ip address 172.16.1.1 255.255.255.0
 no shutdown
exit
end
write memory
```

Базовая настройка S1
```
en
conf t
hostname S1
no ip domain-lookup
enable secret class
line console 0
 password cisco
 login
line vty 0 4
 password cisco
 login
service password-encryption
banner motd # AUTHORIZED ACCESS ONLY! #
interface vlan 1
 ip address 10.22.0.2 255.255.255.0
 no shutdown
exit
ip default-gateway 10.22.0.1
interface range f0/2-4, f0/6-24, g0/1-2
 shutdown
exit
end
write memory
```

Базовая настройка S2
```
en
conf t
hostname S2
no ip domain-lookup
enable secret class
line console 0
 password cisco
 login
line vty 0 4
 password cisco
 login
service password-encryption
banner motd # AUTHORIZED ACCESS ONLY! #
interface vlan 1
 ip address 10.22.0.3 255.255.255.0
 no shutdown
exit
ip default-gateway 10.22.0.1
interface range f0/2-4, f0/6-24, g0/1-2
 shutdown
exit
end
write memory
```

Настройка ПК
```
PC: IP 10.22.0.10 / 255.255.255.0, шлюз 10.22.0.1
```

Часть 2. Обнаружение сетевых ресурсов с помощью CDP
a. Количество интерфейсов CDP на R1
```
show cdp interface
```

Ответ: В объявлениях CDP участвуют все интерфейсы, на которых включён CDP (по умолчанию — все физические интерфейсы, кроме loopback). Активны (up) — G0/0/1 (подключён к S1); остальные либо down, либо loopback не участвует.

b. Версия IOS на S1
```
show cdp entry S1
```

Ответ: Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.2(4)E8, RELEASE SOFTWARE (fc3).

c. Счётчик пакетов CDP на S1
```
show cdp traffic
```

Ответ: Total packets output: 179 (на момент снятия вывода). Точное число зависит от времени работы — смотрите строку Total packets output.

d. Настройка SVI VLAN 1 и шлюза (уже выполнено в Части 1)

```
! S1
interface vlan 1
 ip address 10.22.0.2 255.255.255.0
 no shutdown
ip default-gateway 10.22.0.1
! S2
interface vlan 1
 ip address 10.22.0.3 255.255.255.0
 no shutdown
ip default-gateway 10.22.0.1
```

e. Дополнительные сведения в show cdp entry S1

```
show cdp entry S1
```

Ответ: Появился раздел Management address(es): IP address: 10.22.0.2 — CDP теперь передаёт IP-адрес управления (SVI VLAN 1) S1.

f. Отключение CDP глобально на всех устройствах
```
! R1, S1, S2
configure terminal
no cdp run
end
write memory
```

Часть 3. Обнаружение сетевых ресурсов с помощью LLDP
a. Включение LLDP на всех устройствах
```
! R1, S1, S2
configure terminal
lldp run
end
write memory
```

b. Подробная информация о S2 с S1
```
show lldp entry S2
```

Ответ: Chassis ID для S2 — c025.5cd7.ef00 (MAC-адрес из вывода).

c. Отображение топологии физической сети
```
! На каждом устройстве
show lldp neighbors
show lldp neighbors detail
```

Ожидаемый вывод (пример):
```
S1# show lldp neighbors
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other

Device ID           Local Intf     Hold-time  Capability      Port ID
S2                  Fa0/1          120        B               Fa0/1
R1                  Fa0/5          120        R               Gi0/0/1
```
```
S2# show lldp neighbors
Device ID           Local Intf     Hold-time  Capability      Port ID
S1                  Fa0/1          120        B               Fa0/1

```
```
R1# show lldp neighbors
Device ID           Local Intf     Hold-time  Capability      Port ID
S1                  Gi0/0/1        120        B               Fa0/5
```

Часть 4. Настройка NTP
Шаг 1. Текущее время на R1
```
show clock
```

Таблица (пример):
Дата	Время	Часовой пояс	Источник времени
```
Mon Jan 1 2024	*00:00:00.000*	UTC	— (не синхронизировано)
```

Шаг 2. Установка времени на R1 (UTC)

```
configure terminal
clock set 12:00:00 1 Jan 2024
end
```


Шаг 3. R1 — сервер NTP (страта 4)
```
configure terminal
ntp master 4
end
write memory
```

Шаг 4. Клиенты NTP — S1 и S2
```
! S1
configure terminal
ntp server 10.22.0.1
end
write memory
```
```
! S2
configure terminal
ntp server 10.22.0.1
end
write memory
```

Шаг 5. Проверка NTP

```
! На S1 и S2
show ntp status
show ntp associations
show clock
```
```
S1# show ntp status
Clock is synchronized, stratum 5, reference is 10.22.0.1
...
S1# show ntp associations
  address         ref clock     st  when  poll reach  delay  offset  disp
*~10.22.0.1       127.127.1.1    4    30    64  377   1.0   0.5   0.5
 * master selected, ~ synchronized
```

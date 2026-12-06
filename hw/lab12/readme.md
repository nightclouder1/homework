# Лабораторная работа 12 - Настройка NAT для IPV4
### Топология

![](lab12_1.png)

### Таблица адресации
| Устройство | Интерфейс | IP-адрес | Маска подсети |
|------------|-----------|----------|---------------|
| R1 | G0/0/0 | 209.165.200.230 | 255.255.255.248   |
| R1 | G0/0/1 | 192.168.1.1 | 255.255.255.0         |
| R2 | G0/0/0 | 209.165.200.225 | 255.255.255.248   |
| R2 | Lo1 | 209.165.200.1 | 255.255.255.224        |
| S1 | VLAN 1 | 192.168.1.11 | 255.255.255.0        |
| S2 | VLAN 1 | 192.168.1.12 | 255.255.255.0        |
| PC-A | NIC | 192.168.1.2 | 255.255.255.0          |
| PC-B | NIC | 192.168.1.3 | 255.255.255.0          |

### Цели 
Часть 1. Создание сети и настройка основных параметров устройства.   
Часть 2. Настройка и проверка NAT для IPv4.   
Часть 3. Настройка и проверка PAT для IPv4.   
Часть 4. Настройка и проверка статического NAT для IPv4.    

### Решение

Часть 1. Создание сети и настройка основных параметров устройства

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
banner motd # NO ENTER! #
interface g0/0/0
 ip address 209.165.200.230 255.255.255.248
 no shutdown
exit
interface g0/0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 209.165.200.225
end
write memory
```

Базовая настройка R2

```
en
conf t
hostname R2
no ip domain-lookup
enable secret class
line console 0
password cisco
login
line vty 0 4
password cisco
login
service password-encryption
banner motd # NO ENTER! #
interface g0/0/0
 ip address 209.165.200.225 255.255.255.248
 no shutdown
exit
interface loopback 1
 ip address 209.165.200.1 255.255.255.224
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 209.165.200.230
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
banner motd # NO ENTER! #
interface vlan 1
 ip address 192.168.1.11 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1.1
interface range f0/2-4, f0/7-24, g0/1-2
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
banner motd # NO ENTER! #
interface vlan 1
 ip address 192.168.1.12 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1.1
interface range f0/2-4, f0/6-17, f0/19-24, g0/1-2
 shutdown
exit
end
write memory
```

Настройка ПК

```
PC-A: IP 192.168.1.2 / 255.255.255.0, шлюз 192.168.1.1
PC-B: IP 192.168.1.3 / 255.255.255.0, шлюз 192.168.1.1
```

Часть 2. Настройка и проверка NAT для IPv4

Шаг 1. Настройка NAT на R1 (пул из трех адресов 209.165.200.226–209.165.200.228)

```
configure terminal
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool PUBLIC_ACCESS 209.165.200.226 209.165.200.228 netmask 255.255.255.248
ip nat inside source list 1 pool PUBLIC_ACCESS
interface g0/0/1
 ip nat inside
exit
interface g0/0/0
 ip nat outside
exit
end
write memory
```
Шаг 2. Проверка конфигурации

С PC-B выполнить ping 209.165.200.1, затем на R1:

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 209.165.200.226    192.168.1.3        ---                ---
226:1 192.168.1.3:1    209.165.200.1:1    209.165.200.1:1    209.165.200.1:1
Total number of translations: 2
```

С PC-A выполнить ping 209.165.200.1, затем на R1:

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 209.165.200.227    192.168.1.2        ---                ---
--- 209.165.200.226    192.168.1.3        ---                ---
227:1 192.168.1.2:1    209.165.200.1:1    209.165.200.1:1    209.165.200.1:1
226:1 192.168.1.3:1    209.165.200.1:1    209.165.200.1:1    209.165.200.1:1
Total number of translations: 4
```

С S1 выполнить ping 209.165.200.1, затем на R1:

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 209.165.200.227    192.168.1.2        ---                ---
--- 209.165.200.226    192.168.1.3        ---                ---
--- 209.165.200.228    192.168.1.11       ---                ---
226:1 192.168.1.3:1    209.165.200.1:1    209.165.200.1:1    209.165.200.1:1
228:0 192.168.1.11:0   209.165.200.1:0    209.165.200.1:0    209.165.200.1:0
Total number of translations: 5
```
С S2 выполнить ping 209.165.200.1 — на консоли R1 появится сообщение:

```
%NAT-6-ADDR_ALLOC_FAILURE: Address allocation failed; pool 1 may be exhausted [2]
```
```
R1# show ip nat translations verbose
Pro Inside global      Inside local       Outside local      Outside global
--- 209.165.200.226    192.168.1.3        ---                ---
  create: 09/23/19 15:35:27, use: 09/23/19 15:35:27, timeout: 23:56:42
  Map-Id(In): 1
<output omitted>
```

Очистка трансляций и статистики

```
R1# clear ip nat translations *
R1# clear ip nat statistics
```

Часть 3. Настройка и проверка PAT для IPv4

Шаг 1. Удаление команды преобразования NAT

```
R1(config)# no ip nat inside source list 1 pool PUBLIC_ACCESS
```

Шаг 2. Добавление команды PAT в пул

```
R1(config)# ip nat inside source list 1 pool PUBLIC_ACCESS overload
```

Шаг 3. Проверка конфигурации

С PC-B выполнить ping 209.165.200.1, затем на R1:

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
226:1 192.168.1.3:1    209.165.200.1:1    209.165.200.1:1    209.165.200.1:1
Total number of translations: 1
```

С PC-A выполнить ping 209.165.200.1, затем на R1:

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
226:1 192.168.1.2:1    209.165.200.1:1    209.165.200.1:1    209.165.200.1:1
Total number of translations: 1
```
```
R1# show ip nat translations verbose
Pro Inside global      Inside local       Outside local      Outside global
icmp 209.165.200.226:1 192.168.1.2:1      209.165.200.1:1    209.165.200.1:1
  create: 09/23/19 16:57:22, use: 09/23/19 16:57:25, timeout: 00:01:00
<output omitted>
```

Шаг 4. Генерация трафика с нескольких устройств

На PC-A и PC-B выполнить ping -t 209.165.200.1, затем на R1:

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 209.165.200.226:1 192.168.1.2:1      209.165.200.1:1    209.165.200.1:1
226:2 192.168.1.3:1    209.165.200.1:1    209.165.200.1:1    209.165.200.1:2
Total number of translations: 2
```
Остановить ping, очистить трансляции и статистику:

```
R1# clear ip nat translations *
R1# clear ip nat statistics
```

Шаг 5. Удаление команд NAT pool и настройка PAT с перегрузкой интерфейса

```
R1(config)# no ip nat inside source list 1 pool PUBLIC_ACCESS overload
R1(config)# no ip nat pool PUBLIC_ACCESS
R1(config)# ip nat inside source list 1 interface g0/0/0 overload
```

Шаг 6. Проверка конфигурации

С PC-B выполнить ping 209.165.200.1, затем на R1:

```
R1# show ip nat translations
Pro Inside global         Inside local       Outside local      Outside global
209.165.200.230:1         192.168.1.3:1      209.165.200.1:1    209.165.200.1:1
Total number of translations: 1
```
На PC-A и PC-B выполнить ping -t 209.165.200.1, на S1 и S2 — ping 209.165.200.1 repeat 2000, затем на R1:
```
R1# show ip nat translations
Pro Inside global         Inside local       Outside local      Outside global
209.165.200.230:3         192.168.1.11:1     209.165.200.1:1    209.165.200.1:3
209.165.200.230:2         192.168.1.2:1      209.165.200.1:1    209.165.200.1:2
209.165.200.230:4         192.168.1.3:1      209.165.200.1:1    209.165.200.1:4
209.165.200.230:1         192.168.1.12:1     209.165.200.1:1    209.165.200.1:1
Total number of translations: 4
```

Часть 4. Настройка и проверка статического NAT для IPv4

Шаг 1. Очистка текущих трансляций и статистики

```
R1# clear ip nat translations *
R1# clear ip nat statistics
```

Шаг 2. Настройка статического сопоставления

```
R1(config)# ip nat inside source static 192.168.1.2 209.165.200.229
```

Шаг 3. Проверка конфигурации

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 209.165.200.229    192.168.1.2        ---                ---
Total number of translations: 1
```

С R2 выполнить ping 209.165.200.229 — пинги должны проходить.

```
R1# show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 209.165.200.229    192.168.1.2        ---                ---
229:3 192.168.1.2:3    209.165.200.225:3  209.165.200.225:3  209.165.200.225:3
Total number of translations: 2
```

Статический NAT работает

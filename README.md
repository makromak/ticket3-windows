# Тикет 3 — починка сети Windows-виртуалки

Арсен Ермаканов, CYB-5 · 15.12.2026

Часть с Linux не делалась — по указанию преподавателя делаем только Windows.

## Проблема

В Windows-виртуалке (UTM) не работает сеть: `ping 8.8.8.8` выдаёт «transmit failed. General failure».

## Шаг 1. Проверка IP

`ipconfig` — у адаптера Ethernet адрес 169.254.114.117 и нет IPv4-шлюза. Такой адрес Windows ставит сама, когда не получила IP от DHCP.

![Шаг 1](step1.png)

## Шаг 2. Поиск причины

`ipconfig -renew` не сработал («no adapter is in the state permissible»). `netsh interface ip show config` показал причину: у адаптера Ethernet `DHCP enabled: No`.

![Шаг 2](step2.png)

## Шаг 3. Включение DHCP

```
netsh interface ip set address ethernet dhcp
netsh interface ip set dns ethernet dhcp
```

Обе команды выполнились без ошибок.

![Шаг 3](step3.png)

## Шаг 4. Проверка нового IP

`ipconfig` — теперь IPv4 192.168.64.4, маска 255.255.255.0, шлюз 192.168.64.1.

![Шаг 4](step4.png)

## Шаг 5. Проверка интернета

`ping 134744072` (это 8.8.8.8 в числовом виде) — пришли ответы от 8.8.8.8, сеть работает.

![Шаг 5](step5.png)

## Итог

На адаптере был выключен DHCP, поэтому Windows не получала IP. После включения DHCP для адреса и DNS виртуалка получила адрес и выходит в интернет.

# Замена Livebox на свой роутер (mifibra / Orange NEBA/VULA)

Инструкция по подключению своего роутера вместо Livebox для провайдеров, использующих инфраструктуру Orange Spain (mifibra и другие).

## Исходная конфигурация

- **ONT**: ZTE F601 (отдельная коробочка с оптикой)
- **Роутер провайдера**: Livebox (Arcadyan)
- **Свой роутер**: GL.iNet Spitz AX (GL-X3000) на OpenWrt

## Ключевые настройки

| Параметр | Значение |
|----------|----------|
| VLAN ID | **20** |
| Протокол | **DHCP** |
| Клонирование MAC | Не требуется |

> **Важно**: VLAN 20 или 24 используется для NEBA/VULA (когда ONT и роутер отдельно). Если у вас прямой Orange — попробуйте VLAN 832.

## Инструкция для GL.iNet / OpenWrt

### 1. Подключитесь к роутеру по SSH

```bash
ssh root@192.168.8.1
```

### 2. Создайте VLAN-устройство

```bash
uci set network.wan20=device
uci set network.wan20.type="8021q"
uci set network.wan20.ifname="eth0"
uci set network.wan20.vid="20"
uci set network.wan20.name="eth0.20"
```

### 3. Настройте WAN на VLAN 20

```bash
uci set network.wan.device="eth0.20"
uci set network.wan.proto="dhcp"
```

### 4. Сохраните и перезапустите сеть

```bash
uci commit network
/etc/init.d/network restart
```

### 5. Физическое подключение

1. Выключите Livebox
2. Кабель из ONT → в WAN-порт вашего роутера
3. Подождите 1-2 минуты

## Проверка

```bash
# Должен показать публичный IP
ifstatus wan | grep address

# Должен пинговаться
ping 8.8.8.8
```

## Если не работает VLAN 20

Попробуйте другие VLAN:

| VLAN | Использование |
|------|---------------|
| 20 | NEBA/VULA (ONT + роутер отдельно) |
| 24 | Альтернатива для NEBA |
| 832 | Прямой Orange |
| 835 | Некоторые регионы Orange |

### Быстрый тест VLAN без сохранения

```bash
ip link add link eth0 name eth0.XX type vlan id XX
ip link set eth0.XX up
udhcpc -i eth0.XX -n -q -t 5
```

Замените `XX` на номер VLAN. Если получите IP — это правильный VLAN.

## Полезные ссылки

- [OpenWrt Forum - Orange fibre Spain](https://forum.openwrt.org/t/connect-to-orange-fibre-in-spain/46874)
- [Bandaancha - Cambiar router por uno neutro](https://bandaancha.eu/articulos/poner-router-neutro-cascada-bridge-9909)

## Оборудование

Протестировано на:
- ONT: ZTE F601
- Роутер: GL.iNet Spitz AX (GL-X3000)
- Провайдер: mifibra (NEBA через Orange Spain)

# Модификации стика v3 ([modkam.ru](https://modkam.ru/?p=1112))

![Модификации стика v3 (modkam.ru)](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/intro.jpg)

Все модификации плат созданы на основе герберов оригинального стика v3.
Поэтому:
1. Контуры плат и посадочные места разьемов аналогичны оригинальному v3 (т.е. корпус от v3 подходит).
2. Могут работать как с USB-A, так и с micro-USB.

Основные отличия:
1. Позиции компонентов изменены для удобства сборки.
2. Трассировка без прямых углов и с толстыми линиями питания.
3. Дополнительная кнопка, замыкающая PA7 на GND (необходима для возможности перепрошивки через USB-UART).
4. РЧ кабель подпаивается непосредственно к контактам антенного разьема (удалены сквозные отверстия и центральный контакт снизу). 
5. Все платы существуют в двух вариантах - для использования ["классических" модулей](https://aliexpress.ru/item/32880588264.html) cc2538+cc2592 и для использования ["альтернативных" модулей](https://aliexpress.ru/item/4000848221784.html).

## "Классическая" модификация стика v3

Оригинальная схема, оригинальная прошивка. Создавался для удобства сборки и для реализации возможности прошивки через USB-UART (нужен адаптер USB-UART на 3.3v, приобретается отдельно).

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_classic_egony.jpg)

Герберы для этой платы [брать тут](https://github.com/egony/MODKAM-STICK-V3/raw/master/v3_egony_rev1.5.zip).

## Плата для альтернативных модулей

Плата аналогична предыдущей, только используются альтернативные модули cc2538+cc2592 [типа этих](https://aliexpress.ru/item/4000848221784.html):

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_alt_module.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_alt.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_alt_sch.png)

Герберы для этой платы [брать тут](https://github.com/egony/MODKAM-STICK-V3/raw/master/v3_egony_rev1.5.zip).

## Модификация стика со встроенным USB-UART

1. Для прошивки с использованием backdoor bootloader не требует переходника USB-UART (он уже распаян на плате).
2. Меньше всего деталей для пайки :)

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_uart.jpg)

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_uart_sch.png)

Использован чип ch340c (именно "с" в конце).

Прошивать прошивкой с поддержкой flow control, например MODKAMRU_V3_UART-flow-control_with_SBL.hex

В конфиге zigbee2mqtt требуется явно указать:

    serial:
      port: /dev/ttyUSB0 # <--- уточнить, какой порт в системе появился при включении стика

    advanced:
      baudrate: 115200
      rtscts: true

Герберы для этой платы [брать тут](https://github.com/egony/MODKAM-STICK-V3/raw/master/v3_egony_rev1.5.zip).

## Универсальная плата (классика или UART на выбор)

Модификация платы, которую можно собрать в двух вариантах:
1. как "классический" стик v3 (который работает через встроенный USB модуля cc2538). Прошивать обычной прошивкой для USB.
2. как стик, работающий через USB-UART (использован чип ch340е). Будет то же самое, что и предыдущий стик на ch340c. Прошивка и конфигурация аналогичны.

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_universal.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_universal_sch.png)

Нужно распаивать ТОЛЬКО те детали, которые требуются для конкретной модификации (см. схему).

Герберы для этой платы [брать тут](https://github.com/egony/MODKAM-STICK-V3/raw/master/v3_egony_rev1.5.zip).

## Шилд для одноплатников (Raspberry Pi, Orange Pi итп)


![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/PiShield.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/PiShield_sch.png)


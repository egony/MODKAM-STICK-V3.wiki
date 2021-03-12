# Модификации стика v3 ([modkam.ru](https://modkam.ru/?p=1112))

![Модификации стика v3 (modkam.ru)](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/intro.jpg)

Все модификации плат созданы на основе [герберов оригинального стика v3](https://modkam.ru/?p=1112).
Поэтому:
1. Контуры плат и посадочные места разьемов аналогичны оригинальному v3 (т.е. корпус от v3 подходит).
2. Могут работать как с USB-A, так и с micro-USB.

Основные отличия:
1. Позиции компонентов изменены для удобства сборки.
2. Трассировка без прямых углов и с толстыми линиями питания.
3. Дополнительная кнопка, замыкающая PA7 на GND (необходима для [возможности перепрошивки через USB-UART](https://modkam.ru/?p=1112#comment-2999)). Памятку по прошивке под Windows можно [скачать тут](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_cc2538-2652-1353_flash_windows.txt).
4. РЧ кабель подпаивается непосредственно к контактам антенного разьема (удалены сквозные отверстия и центральный контакт снизу). 
5. Почти все платы существуют в двух вариантах - как для использования ["классических" модулей](https://aliexpress.ru/item/32880588264.html) cc2538+cc2592, так и для использования ["альтернативных" модулей](https://aliexpress.ru/item/4000848221784.html).

## "Классическая" модификация стика v3

Оригинальная схема. Создавался для удобства сборки и для реализации [возможности перепрошивки через USB-UART](https://modkam.ru/?p=1112#comment-2999) (нужен адаптер USB-UART на 3.3v, приобретается отдельно).

Прошивать [прошивкой для работы в режиме USB](https://github.com/jethome-ru/zigbee-firmware/raw/master/ti/coordinator/cc2538_cc2592/JH_2538_2592_ZNP_USB_20201010.zip). Шить файл с расширением .hex

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_classic_egony.jpg)

[Герберы](https://github.com/egony/MODKAM-STICK-V3/raw/master/files/v3_egony_rev1.5.zip) этой платы.

## "Классическая" модификация для альтернативных модулей

Плата аналогична предыдущей, только используются альтернативные модули cc2538+cc2592 [типа этих](https://aliexpress.ru/item/4000848221784.html):

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_alt_module.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_alt.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_alt_sch.png)

[Герберы](https://github.com/egony/MODKAM-STICK-V3/raw/master/files/v3_egony_rev1.5_alt.zip) этой платы.

## Модификация стика со встроенным USB-UART

1. Для перепрошивки с использованием [backdoor bootloader](https://modkam.ru/?p=1112#comment-2999) не требует переходника USB-UART (он уже распаян на плате).
2. Меньше всего деталей для пайки :)

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_uart.jpg)

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_uart_sch.png)

Использован чип ch340c (именно "с" в конце), на схеме - U3.

Прошивать [прошивкой для UART](https://github.com/jethome-ru/zigbee-firmware/raw/master/ti/coordinator/cc2538_cc2592/JH_2538_2592_ZNP_UART_20201010.zip). Шить файл с расширением .hex

В конфиге zigbee2mqtt порт будет выглядеть примерно так:

    serial:
      port: /dev/ttyUSB0 # <--- уточнить, какой порт в системе появился при включении стика

    advanced:
      baudrate: 115200
      rtscts: false

Можно также прошивать прошивкой с поддержкой **flow control**, например [MODKAMRU_V3_UART-flow-control_with_SBL.hex](https://github.com/egony/MODKAM-STICK-V3/tree/master/firmware/cc2538/Riverieline_2020-02). Эта прошивка нормально работает на Orange Pi PC и в Windows, но не работает на raspberry pi (нужно разбираться почему). В конфиге zigbee2mqtt нужно указать:

    advanced:
      baudrate: 115200
      rtscts: true
 

[Герберы](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/v3_egony_rev1.8_uart.zip) этой платы для классического модуля. Для альтернативного модуля плата не готова.

## Универсальная плата (классика или UART на выбор)

Модификация платы, которую можно собрать в двух вариантах:
1. как "классический" стик v3 (который работает через встроенный USB модуля cc2538). Прошивать обычной прошивкой для USB.
2. как стик, работающий через USB-UART (использован чип ch340е). Будет то же самое, что и предыдущий стик на ch340c, поэтому про прошивку и конфигурирование смотрите выше.

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_universal.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/v3_universal_sch.png)

Нужно распаивать ТОЛЬКО те детали, которые требуются для конкретной модификации (см. схему).

Герберы платы для [классического модуля](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/v3_egony_rev1.7_universal.zip).
Герберы платы для [альтернативного модуля](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/v3_egony_rev1.7_universal_alt.zip) (плата не тестировалась! Для этой платы резисторы R9=R11, R10=R12). 

## Шилд для одноплатников

Шилд для одноплатников типа Raspberry Pi, Orange Pi и совместимых по разьему GPIO.
Функционал аналогичен стику v3. Устанавливается на край гребенки GPIO (для Raspbery Pi 2..4 это пины 1-10).
По мотивам шилда от [@avenit](https://t.me/avenit).

Прошивать прошивкой для UART **без** поддержки flow control, например [этой](https://github.com/jethome-ru/zigbee-firmware/raw/master/ti/coordinator/cc2538_cc2592/JH_2538_2592_ZNP_UART_20201010.zip). Шить файл с расширением .hex

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/PiShield.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/PiShield_sch.png)

Резистор R3 не распаивать! Он планировался для программного ресета шилда, но эта возможность не тестировалась.

Следует также помнить, что использование USB3 на одноплатнике может негативно влиять на работоспособность шилда (впрочем, это справедливо и для стиков).

Для получения базовой информации по конфигурированию одноплатников смотрите [памятку](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_pi_shield.txt).

Герберы шилда для [классического модуля](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/Pi_Shield_v1.2.zip).
Герберы шилда для [альтернативного модуля](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/Pi_Shield_v1.2_alt.zip).

## Бонус. Стик на cc1352 (модуль Ebyte E79)

Эксперементальный стик на cc1352p ([модуль Ebyte E79](https://aliexpress.ru/item/4000321518715.html)).
Изначально модуль был протестирован [@Palco](https://t.me/Co_palko), по мотивам его изысканий родился этот стик.

![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/cc1352_e79.jpg)
![](https://github.com/egony/MODKAM-STICK-V3/blob/master/images/cc1352_e79_sch.png)

Использован чип ch340c (именно "с" в конце), на схеме - U3.

Модули бывают на разную Sub-1GHz частоту, я брал на 433 МГц. 

Работает относительно нормально на внутреннюю антенну, если не поднимать мощность выше 5dBm - усилитель в модуле e79 подключен к тракту 433 MГц и есть рассогласование. Модуль с Sub-1GHz частотой 900 МГц - не тестировался.

Для корректной работы следует принудительно выставить мощность передатчика не более 5. В конфиге zigbee2mqtt это делается так:

    experimental:
      transmit_power: 5
 
Прошивается через jtag [аналогично чипу cc2538](https://modkam.ru/?p=1188) (использовал j-link v8) прошивкой [Z-Stack_3.x.0 от Koenkk](https://github.com/Koenkk/Z-Stack-firmware/blob/master/coordinator/Z-Stack_3.x.0/bin). Следует использовать файл с именем CC1352P2_CC2652P_**launchpad**_*.hex

Возможна перепрошивка без использования программатора (через backdoor bootloader) но первая прошивка - только через JTAG!

Требуется коррекция прошивки для поддержки светодиодов. Пока светодиоды не поддерживаются - не распаивать!

[Герберы](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/cc1352_E79_egony_rev1.0.zip) этой платы.

## Что дальше?

ZigBee координатор на базе чипа cc2652p - новый чип, новый стек, новые проблемы :) Читать на [Wiki проекта](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki).

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.5.jpg)


* [Russian text](#Russian)
* [English text](#English)

<a name="Russian"></a>

# Перед запуском скрипта

---

<a name="Oglavlenie"></a>

**Оглавление**

1. [Введение.](#Start)
2. [Что такое BIOS и UEFI? В чём разница? Почему это важно знать?](#BiosUEFI)
3. [Запись образа диска Archlinux на флешку (в Linux, в Windows).](#WriteImage)
	* [В Windows](#WriteWindows)
	* [В Linux](#WriteLinux)
4. [BIOS и меню запуска ПК.](#BIOSMenu)
5. [Как проверить какой режим запущен (в Linux, в Windows) ?](#UEFI)
6. [Разметка дисков загрузочных разделов в MBR и UEFI (одна ОС, несколько ОС).](#PartedBoot)
7. [Рекомендации по разметке остальных разделов в MBR и UEFI.](#PartedElse)

---

## <a name="Start">Введение.</a>

Arch Linux отличается от других систем минимальным количеством предустановленного ПО и консольным интерфейсом. «Голый» дистрибутив упрощает создание собственных интерфейсов с «окнами» и подборкой программ, развертывание Nginx, SSH, PHP и Python-пакетов, KDE и многого другого.

То же относится к дочерним дистрибутивам, например Manjaro, ArcoLinux, Chakra, Architect Linux, Archbang, Antergos и другие.

Популярность системы обеспечивает совместимость с процессорами x86-64. Принцип распространения Arch Linux включает ряд особенностей: простоту, современность, прагматизм, универсальность и удобство для пользователя.

За счет установки лишь реально необходимых программ снижаются требования к аппаратной части компьютера. Если речь идет об облачном сервере, экономятся его ресурсы, появляется возможность беспрепятственно запускать больше виртуальных машин. На базе системы Arch Linux легко создать «собственный компьютер», выполняющий узкий перечень задач.

Сообщество Arch Linux активно развивается. Там найдется все: от документации по установке и настройке системы до помощи специалистов в решении технических проблем и узких задач по развертыванию специализированных решений. При поддержке участников легко освоить работу с системой «с нуля».

Данный же скрипт предлагает упрощённый вариант преднастройки и сборки системы, так называемым, способом на лету, благодаря псевдографическому интерфейсу контроля выбора необходимых пакетов для установки, которые пользователь с легкостью может пропустить любые из них.

---

[К оглавлению](#Oglavlenie)

---

## <a name="BiosUEFI">Что такое BIOS и UEFI? В чём разница? Почему это важно знать?</a>

Обычно пользователи не задумываются об устройстве ПК или ноутбука, пока он не выйдет из строя. Про UEFI вообще мало кто слышал, а уж тем более чем он отличается от BIOS знают лишь избранные. Например, при слове «биос» некоторые пользователи смутно представляют себе архаичный синий интерфейс, который не поддерживает управление мышью.

Это далеко не так!

BIOS — базовая система ввода-вывода, которая хранится в материнской плате компьютера. BIOS начинает работу сразу при включении ПК, система запускает аппаратные компоненты и программу для загрузки Windows или другой операционной системы.

Новые компьютеры используют UEFI — универсальный интерфейс расширяемой прошивки, но его все равно по старинке называют «биос», чтобы не путать пользователей лишний раз. UEFI — это современное решение, которое поддерживает жесткие диски большего объема, быстрее загружается, имеет понятный графический интерфейс и поддерживает управление мышью!

Существует также ещё и так называемый **«Phoenix Bios»**. Это тот же самый обычный **BIOS**, но сильно урезанный и имеет меньшее количество доступных настраиваемых параметров. Чаще всего встречается только в ноутбуках. 

Самое интересное заключается в том, что в новых ноутбуках уже давно встроен UEFI, а настройка всё ещё может осуществляться через **«Phoenix Bios»**. В наиболее дорогие модели встраивают именно **«EFI Bios Utility»** интерфейс управления глобальными параметрами оборудования ПК.

BIOS используется загрузки ОС, проверки работоспособности «железа» и настройки ПК. Например, для изменения конфигурации жесткого диска, порядка загрузки ОС (с жесткого диска, флешки или другого носителя) и установки системного времени. Эти настройки сохранятся в памяти материнской платы.

Кроме того, **BIOS** проводит **POST** — самотестирование после включения для проверки конфигурации оборудования. Если что-то не в порядке, выводится сообщение об ошибке или звуковой сигнал. 

**BIOS устарел.** Со времени своего создания *BIOS* почти не развивался качественно. 

**UEFI поддерживает эмуляцию BIOS**, так что у пользователей остается возможность работать на устаревших ОС.

Поддержка Secure Boot позволяет проверить, что загрузку ОС не изменила вредоносная программа.  Чаще всего его оключают для возможности установки не сертефицированных ОС.

Также **UEFI** позволяет проводить удаленную настройку и отладку. **BIOS** так не умеет.

По сути, **UEFI** — самостоятельная операционная система, работающая поверх прошивки ПК. Она может храниться во флэш-памяти на материнской плате или загружаться из других источников (жесткий диск и другие носители).

Материнские платы с *UEFI* от разных производителей будут иметь разный интерфейс и функционал. Все зависит от конкретной модели, но базовые настройки будут одинаковыми для любого компьютера.

Старый архаичный **«BIOS»** может выглядеть следующим образом:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/bios.png">

**«Phoenix Bios»** может выглядеть примерно так:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/phoenix.png">

На каждой модели ПК будет свой **EFI** интерфейс и утилита **«EFI Bios Utility»** будет выглядеть по разному в зависимости от производителя. У **Asus** интерфейс может выглядеть примерно так:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/uefi.png">

**Обновить BIOS до UEFI невозможно. Единственный способ перейти на новую технологию – это обновить оборудование.**

BIOS использует основную загрузочную запись (MBR) для сохранения информации о данных жесткого диска, в то время как UEFI – таблицу разделов GUID (GPT).

Основное различие между ними заключается в том, что MBR использует 32-битные записи в своей таблице, что ограничивает общее количество физических разделов. Каждый раздел может иметь размер не более 2 ТБ, а GPT использует 64-битные записи в своей таблице, которые значительно расширяют возможности размера жесткого диска.

Общее количество разделов на диске со структурой MBR - четыре основных, дополнительных - один. Дополнительных разделов может быть до 12. Максимальный объем любого раздела 2 ТБ.

В таблице GPT общее количество основных разделов уже может быть до 128 максимальным объемом до 8 Зета Байт.

**Обратите внимание, что диск размеченный в таблицу GPT никак может не удасться прочитать в системе загруженной в режиме BIOS (например Windows 7). GPT с MBR не совместимы. MBR с GPT вполне себе совместимы и спокойно уживаются. Т.е. прочитать MBR диск в том же Windows 10, загруженной в режиме UEFI - всегда пожалуйста. При этом в Linux не имеет значения в какой таблице размечен диск. Его в любом случае возможно не только прочитать, но и записать на него данные.**

Эти знания важны при разметке дисков. При создании таблицы разделов диска в BIOS (MBR) необходимо выбирать **MBR** или **dos**. При создании таблицы разделов диска в **GPT** соответственно **GPT**.

Загрузочный сектор – это физический сектор или раздел на диске или флеш карте. В этом разделе содержится информация о процессе загрузки для загрузки операционной системы.

Когда компьютер включается, BIOS или UEFI начинает искать подсказки в первом секторе каждого устройства хранения, подключенного к системе для того, чтобы узнать, как запускать систему. 

Для системы, содержащей один жесткий диск, содержит один загрузочный сектор, который может быть либо основной загрузочной записью (MBR), либо загрузочной записью тома (VBR, а точнее её часто называют PBR).

В MBR такой сектор является первым сектором любого отформатированного жесткого диска, поэтому BIOS сначала просматривает память MBR. После загрузки данных MBR, компьютер может найти расположение операционной системы в активном разделе. Если ничего не находит, переходит к PBR.

PBR (Partition Boot Record), так же называют volume boot record (VBR) - микрокод в начальном секторе раздела диска, который тоже содержит информацию, какой загрузчик искать.

Таким образом, мы можем иметь несколько исполняемых кодов. Один основной. И другой, как бы резервный, на случай отсутствия первого. Однако линуксовый **LDLINUX.SYS** требует наличия своего микрокода в **MBR**, чтобы обращаться к нему в процессе загрузки; виндовсовые загрузчики могут обойтись без наличия соответствующего микрокода в **MBR**.

Тип **MBR** - **NT 5.x/6.x**, 1 сектор:

* Файл **io.sys** для **MS-DOS**, **Windows 95/98/МЕ**
* Файл **ntldr** для **Windows XP**
* Файл **bootmgr** для **Windows Vista/7/8/8.1**

Тип **MBR** - **Grub4DOS**, 18 секторов:

* Файл **grldr** для **Grub4DOS**

Тип **MBR** - **LILO/GRUB** и др. линуксовые (к-во секторов по разному):

* Файл **syslinux.sys**
* Файл **ldlinux.sys**
* Файл **isolinux.bin**

Загрузчик является не загрузочной областью, а файлом (типа **ЕХЕ**-шника, бинарный). Загрузочные области содержат исполняемый код для процессора, который файлом не является. Но если такой код поместить в файл, то загрузчик, например, **Grub4DOS**, способен заставить процессор его выполнить. Название файла загрузчика вовсе не обязательно должно совпадать с его **MBR**, таким образом, можно не меняя **MBR/PBR** поменять загрузчик.

**BIOS** выполняет проверку системы, определение и проверку периферийных устройств, затем находит загрузочное устройство. Обычно BIOS проверяет наличие загрузочных носителей USB и в оптических приводах и в случае неудачи обращается к жестким дискам. Порядок опроса дисков можно изменить, но в большинстве случаев сначала проверяется основное IDE-устройство на главной шине IDE или SATA-устройство с установленным флагом загрузки. Затем BIOS загружает в память программу из основной загрузочной записи (MBR), которая находится в первом секторе устройства. MBR имеет размер 512 байт, содержит загрузчик (набор машинных инструкций для загрузки компьютера) и таблицу разделов. Как только BIOS найдет загрузчик и поместит его в память, ему будет передано управление. 

Загрузчик первой стадии представляет собой машинный код в основной загрузочной записи. Его целью является поиск загрузчика второй стадии и загрузка его первой части в память.

Например. При установке Windows 7 мы можем увидеть следующие загрузочные записи в MBR и PBR:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-224.png">

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-225.png">

После установки любого Linux, эти записи изменяться следующим образом:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-226.png">

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-227.png">

В случае использования **EFI** происходит следующее:

1. Запускается загрузчик **EFI**. Его задача — выбрать устройство для дальнейшей загрузки, аналогично выбору пользователем устройства при использовании **BIOS**.
2. После выбора устройства, загрузчик находит на диске системный раздел (**EFI System partition**) и загружает с него файл, отвечающий за дальнейшую загрузку операционной системы. Данный файл всегда расположен по одному адресу. Для **amd64** это **/efi/boot/bootx64.efi**. **ESR** определяется загрузчиком по определенному **GUID** и отформатирована в системе **FAT**.
3. После передачи управления загрузчику ОС из системного раздела **ESR**, дальнейший процесс продолжается как обычно и зависит от операционной системы.

Все эти знания нужны, чтобы, как минимум, правильно записывать **Live CD/DVD/USB** образы дисков не только на устаревшие компакт диски, но и на флеш карты. Ведь дело обстоит ещё и так, что всеми любимая **UltraISO** для этих целей **мягко говоря, не подходит!** Необходимо ведь ещё и понимать как правильно размечать жесткие диски или твердотельные накопители ПК.

Иначе в случае, когда вам необходимо установить **Linux** рядом с **Windows** - о корректной загрузки обоих систем можете забыть. При этом режим загрузки - *BIOS* или *UEFI* уже не будет иметь значения.

Говоря более простыми словами когда мы говорим о загрузке системы в том или ином режиме мы имеем введу заранее определённые ограничения на используемое оборудование. А также способ загрузки системы или мультизагрузочного меню, в котором представленны соответствующие инструкции для передачи дальнейшего управления и загрузки той или иной ОС. 

---

[К оглавлению](#Oglavlenie)

---

## <a name="WriteImage">Запись образа диска Archlinux на флешку (в Linux, в Windows).</a>

### <a name="WriteWindows">В Windows.</a>

Находясь в Windows - первым делом нам понадобится скачать несколько дополнительных утилит. 

* Сам образ ОС - **Archlinux**. 
	+ Скачать можно с [оф. сайта](https://archlinux.org/download/) раздела *Downloads.
	+ Предпочитаю скачивать с [Зеркала Yandex репозитория](https://mirror.yandex.ru/archlinux/iso/). **Обратите Внимание**, что тут есть доп. папки по годам и месяцам. Заходите в самый последний, т.е. самый новый.
* Утилита **Rufus** для записи образа на флеш карту.
	+ [Официальный сайт](https://rufus.ie/ru/)
	+ Скачивайте самую последнюю версию. На данный момент это [Версия 3.20p](https://github.com/pbatard/rufus/releases/download/v3.20/rufus-3.20p.exe). *p* - значит **portable**, портабл, переносная.
* Утилита виртуальных машин **Qemu** для проверки записанной флеш карты в 2 разных режимах - **BIOS** и **UEFI**. Да-да, именно её, т.к. она лучше всех эмулирует запуск ПК в режиме **UEFI**, даже при его полном отсутствии и несовместимости.
	+ Для **Windows** скачиваем версию под вашу архитектуру с [оф. сайта](https://www.qemu.org/download/#windows). 
        - Для 32-битной версии вы скорее всего перейдёте [сюда](https://qemu.weilnetz.de/w32/). **Обратите внимание**, что здесь тоже есть папки для сортировки по годам. **Не рекомендую скачивать прямо отсюда. Лучше зайдите в папку нынешнего года и скачивайте последнюю стабильную версию оттуда**.
        - Для 64-битной версии вы скорее всего перейдёте [сюда](https://qemu.weilnetz.de/w64/). **Обратите внимание**, что здесь тоже есть папки для сортировки по годам. **Не рекомендую скачивать прямо отсюда. Лучше зайдите в папку нынешнего года и скачивайте последнюю стабильную версию оттуда**.
	+ Для проверки флешки в режиме **UEFI** нужны 2 дополнительных файла для програмной эмуляции **UEFI Bios Utility**.
		- [OVMF_CODE-x86](https://github.com/maximalisimus/qemu-notes/blob/main/Qemu-edk2/OVMF_CODE-x86.fd) для эмуляции 32-битного UEFI.
		- [OVMF_CODE-x64](https://github.com/maximalisimus/qemu-notes/blob/main/Qemu-edk2/OVMF_CODE-x64.fd) для эмуляции 64-битного UEFI.

Дело в том, что в **«Rufus»** встроена утилита **«DD»**. Отдельно одна эта утилита для **Windows** толком не работает. По крайней мере мне так и не удалось заставить её работать. Конкретно записывать скачанный **«ISO»** образ системы **Archlinux** на флешку.

Запускаем *Rufus* и выставляем следующие параметры:

1. Устройство - нужная флеш карта;
2. Метод загрузки - выбираем образ диска;
3. Схема раздела - **MBR**;
4. Целевая система - **BIOS или UEFI**;
5. Метку тома можно указать любую, но не более 15 (кажется) символов;
6. Файловая система - **FAT32**;
7. Размер кластера - можете оставить по умолчанию, а можете выбрать 4096к (или 4М);
8. Быстрое форматирование;
9. Создать расширенную метку и значок устройства;
10. 1 проход.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-228.png">

Нажимаем **СТАРТ**. 

**В следующем окне обязательно надо выбрать *Запись в режиме DD-образ*, иначе рискуете не запустить систему ни в одном из режимов в принципе.**

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-229.png">

Затем подтвердите, что хотите записать данный образ на выбранную флеш карту.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-230.png">

Как только запись закончится уставновим Qemu и проверим флеш карту на мультизагрузку. 

**Обратите Внимание!** В установке Qemu есть 1 Нюанс.

Во время установки расположение директории установки не должно содержать пробелов. Т.е. устанавливать в стандартные **Program Files** или **Program Files (x86)** не допустимо, т.к. с запуском утилиты могут возникнуть проблемы. Лучше сразу их избежать.

Если уже успели установить - ничего страшного - удалите и установите заново. Только теперь заранее создайте директорию по пути, например **C:\Qemu\\**. Этого будет вполне достаточно.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-231.png">

Далее, нам необходимо понять - какой диск надо подключить к виртаульной машине **Qemu**. Традиционно при записи образов дисков на флеш карту или компакт диск в ПК должна быть одна флешка. Однако, чаще всего у вас, как и у многих других, в ПК может быть вставлено несколько флеш карт. Например, забыли одну из них извлечь, и теперь не хотите извлекать все подряд, чтобы понять какую надо подключить к виртуальной машине для проверки.

Ничего страшного - нажимайте горячие клавиши на клавиатуре: **Win + R**, затем в появившееся окно введите следующую команду. Можете её прямо скопировать и вставить:

``` cmd
compmgmt.msc
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-232.png">

Для примера я специально вставил дополнительную флешку. Она у меня на 64 ГБ, но со временем будет отображаться как 57 ГБ. Давно пора заменить, жалко. Итак, в данном случае видим, что подключать надо **Диск 1**.

Теперь для проверки в режиме **UEFI** нам понадобится тот самый **OVMF_CODE-x64.fd** файл.

Для упрощения запуска виртуальной машины создайте следующий *Bat*-файл, например, **qemu.bat**, со следующим содержимым в любой удобной для вас папке. Работать одинаково будет как на **Windows 7**, так и на **Windows 10**.

``` cmd
@cd/d "%~dp0"
@echo off
SET PATH=C:\Qemu\;%PATH%
qemu-system-x86_64 ^
-smp cores=1 ^
-m 1024 ^
-machine q35 ^
-device intel-iommu ^
-vga virtio ^
-device e1000,netdev=wan ^
-netdev user,id=wan ^
-boot menu=on ^
-L . ^
-drive file=OVMF_CODE-x64.fd,if=pflash,format=raw,unit=0,readonly=on ^
-hda \\.\PhysicalDrive1
```

Теперь необходимо сделать некоторые пояснения.

* Самая первая строка нужна для возможности запуска файла от имени администратора, чтобы **Windows 10** не задавал каталог по умолчанию - **Program Files (x86)**, на **Windows 7 она никак не влияет. 
* SET PATH - в этой строке указывается полный путь до установленной виртуальной машины **Qemu**.
* qemu-system-x86_64 - сама виртуальная машина. При 32 битной ОС хоста надо пробовать запускать либо с ней, либо с **qemu-system-i386**.
* ^ - галочка - переход строки, иначе остальные параметры всех строк не применяться.
* smp cores - количество ядер для запуска виртуальной машины. Даже если у вас многоядерный ПК - 1 для проверки флешки вполне достаточно. Ну а если у вас всего 1 единственное ядро - никаких изменений не произойдёт.
* m - количество выделяемой оперативной памяти. Для проверки любой флешки надо всегда минимум 512 МБ на случай красивой мультизагрузочной заставки. 1024 - с головой хватит для любого режима.
* machine - тип компьютера. Либо оставьте как есть, либо уберите.
* device - подключить указанное устройство к машине, нужно указать драйвер и его опции. В данном случае блок управления памятью для операций ввод-вывода.
* vga - графическая карта. В данном случае виртуальная.
* device 2-й раз подключает сетевую карту.
* netdev - определяет кто имеет к этой сетевой карте доступ, а также её уникальный идентификатор.
* boot - позволяет настроить порядок загрузки. В данном случае добавляет доступ к меню загрузки устройтсв, которое можно вызвать стандартными клавишами. На ПК и ноутбуках они могут быть различны: F2, F10 или F12.
* L - установите каталог для BIOS, VGA BIOS и ключевых карт.
* drive - здесь подключается тот самый **OVMF_CODE-x64.fd** файл. После лова **file=** надо укзаать полный путь к этому скачанному файлу. **Без него эмуляция UEFI работать не будет!**
* hda - подключить диск.

**Обратите внимание** на последний пункт - **«-hda \\.\PhysicalDrive1»**. Помните на предыдущем скриншоте мы поняли что надо подключить **Диск 1**. **PhysicalDrive** это и есть диск который надо подключить. Соответственно **1** это его номер.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-236.png">

Если убрать 2 строки - **-L** и **-drive ...OVMF_CODE...**, то можно будет проверить флешку в режиме **BIOS**. 

``` cmd
@cd/d "%~dp0"
@echo off
SET PATH=C:\Qemu\;%PATH%
qemu-system-x86_64 ^
-smp cores=1 ^
-m 1024 ^
-machine q35 ^
-device intel-iommu ^
-vga virtio ^
-device e1000,netdev=wan ^
-netdev user,id=wan ^
-boot menu=on ^
-hda \\.\PhysicalDrive1
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-238.png">

---

[К оглавлению](#Oglavlenie)

---

### <a name="WriteLinux">В Linux.</a>

* Сам образ ОС - **Archlinux**. 
	+ Скачать можно с [оф. сайта](https://archlinux.org/download/) раздела *Downloads.
	+ Предпочитаю скачивать с [Зеркала Yandex репозитория](https://mirror.yandex.ru/archlinux/iso/). **Обратите Внимание**, что тут есть доп. папки по годам и месяцам. Заходите в самый последний, т.е. самый новый.

Далее необходимо установить некоторый список пакетов. В частности нужна виртуальная машина **Qemu**, также как и в **Windows** для проверки флешки после записи на неё образа диска системы, а также эмулятор **UEFI Bios Utility**. Все остальные утилиты по умолчанию должны быть встроены в любой **Linux**.

В **Arch**-еподоных системах (Например, Manjaro, Arcolinux) установка производится следующим образом:

``` bash
$ sudo pacman -S qemu qemu-img qemu-base qemu-desktop qemu-tools qemu-ui-gtk edk2-ovmf qemu-full --noconfirm
```

Многие профессионалы могли бы заметить, что пакет **qemu** - это группа пакетов виртуальной машины. Однако, она не включает в себя привычный **GTK** интерфейс отображения работы - **qemu-ui-gtk**, т.е. дисплей работы самой виртуальной машины как таковой.  Плюс к этому вы ещё и не установите пакет **edk2-ovmf** для доступа к микрокоду эмуляции **UEFI Bios Utility**.

Также и **qemu-full** включает в себя все стоящие перед ним пакеты.

Однако, дело всё в том, что в последние годы, все пакеты в Linux системах постоянно дискретизируют, т.е. урезают и разделяют на пакет и библиотеку к пакету. Поэтому вы не можете быть уверены, что установив один лишь **qemu-full** вы установите и привычный **GTK** интерфейс для работы с виртуальной машиной. Иначе вы рискуете получить вместо запуска виртуальной машины - удалённый дисплей на неком порту доступа.

Я с этим удалённым дисплеем полдня промучился, пока не понял, что не хватает одного единственного пакета для запуска **GTK** интерфейса.

**Лучше просто установите полностью весь перечисленный список пакетов и не мучайтесь.**

Далее необходимо определится к какому устройству подключена флешка:

``` bash
$ lsblk
$ fdisk -l
```

Где, 

* lsblk - отобразить все блочный устройства.
* fdisk - отобразить все диски с таблицами разделов.

У меня флешка на **16 ГБ - Silicon Power**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-239.png">

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-240.png">

И здесь мы видим что это блочное устройство - **sdc**, т.к. у меня 2 диска - один твердотельный накопитель со всеми ОС (знаю, что плохо, но работает в разы быстрее), другой жесткий диск, подключенный через салазки в ноутбуке вместо DVD привода в качестве доп. объема для хранения данных.

Блочные устройства обозначаются без букв. Разделы у блочных устройств обозначаются уже цифрами. Когда речь идёт о записи загрузчика или образа на устройство - используется - то самое найденное наименование без цифр.

Перед наименованием блочного устройство обязательно надо дописать **«/dev/»**, т.е. в для данного примера - «/dev/sdc».

Теперь определимся где у нас образ диска. Я для своего удобства пере-запущу консоль находясь в папке загрузок по умоланию.

`$ ls` - отобразить информацию о файлах.

Теперь можно записать образ диска на флешку.

``` bash
$ dd bs=4M if=archlinux-2022.11.01-x86_64.iso of=/dev/sdc status=progress oflag=sync
```

**of=/dev/sdc** - у вас может быть другое блочное устройство. 

После записи можно проверить как автоматически создались 2 раздела на флешке - для BIOS и UEFI режимов.

`$ lsblk`

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-241.png">

Для проверки записанной флешки с помощью виртуальной машины **Qemu** создайте файл с любым наименованием, например - **«qemu.sh»** и поместите в него следующее содержимое для запуска виртуальной машины:

``` bash
#!/bin/bash

qemu-system-x86_64 \
-enable-kvm \
-cpu host \
-smp cores=1 \
-m 1048 \
-machine q35 \
-device intel-iommu \
-vga virtio \
-device e1000,netdev=wan \
-netdev user,id=wan \
-boot menu=on \
-L . \
-drive file=/usr/share/ovmf/x64/OVMF_CODE.fd,if=pflash,format=raw,unit=0,readonly=on \
-hda /dev/sdc
```

Поясним некоторые из пунктов. Остальные объяснены в разделе [«в Windows»](#WriteImage).

* enable-kvm - включаем полную виртуализацию KVM (Kernel Virtual Machine) для ускорения работы виртуальной машины, если таковая поддерживается. Если не поддерживается просто уберите эту строку.
* cpu - процессор. В данном случае - продублировать параметры хоста.
* hda - здесь устройства указываются несколько иначе - способом описанным выше.

Теперь необходимо сделать файл испольняемым, а затем запустить его. Запустите консоль из папки в которой вы создали **«qemu.sh»** файл.

``` bash
$ ls
$ chmod +x ./qemu.sh
$ ./qemu.sh
```

Либо вы можете сразу запустить файл следующей командой: `$ sh ./qemu.sh`

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-243.png">

Теперь также уберем 2 строки - **-L** и **-drive ...OVMF_CODE...**, чтобы можно было проверить флешку в режиме **BIOS**. 

``` bash
#!/bin/bash

qemu-system-x86_64 \
-enable-kvm \
-cpu host \
-smp cores=1 \
-m 1048 \
-machine q35 \
-device intel-iommu \
-vga virtio \
-device e1000,netdev=wan \
-netdev user,id=wan \
-boot menu=on \
-hda /dev/sdc
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-245.png">

---

[К оглавлению](#Oglavlenie)

---

## <a name="BIOSMenu">BIOS и меню запуска ПК.</a>

Как только вы вставили флешку с записанным на неё образом, перед тем как запускать ПК, надо понимать, что просто так вы не запуститесь с этой флешки. Надо зайти либо в BIOS (если у вас BIOS или Phoenix BIOS), либо в настройки UEFI ПК и выставить приоритет загрузки, чтобы первым была загрузка с флешки или компакт диска, и только потом с жесткого диска. Иначе вы не запуститесь с флешки.

В **BIOS** или **UEFI** можно войти либо по кнопке **«F2»**, если у вас ноутбук, либо по соетанию клавишь **«Tab»** + **«Del»**, когда уже увидели самую первую картинку на экране с некими надписями. **Именно в этот момент и надо** по очереди **нажимать на указанные клавиши**. Лучше даже несколько раз, чтобы 100% не ошибиться и попасть в **BIOS / UEFI** меню настроек ПК. Поверьте, хуже не будет.

Вроде такой картинки, без каких либо картинок с надписями **POST** проверок работы оборудования ПК.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/PhonixStart.png" width="800">

Или такой, с любой картинкой производителя и надписями **POST** проверок работы оборудования ПК в самом низу.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Asrock.png" width="800">

Далее необходимо выставить приоритет загрузки, чтобы флеш карта стала первой. У меня в ноутбуке поддерживается **UEFI**, однако, я предпочитаю **BIOS** режим загрузки. Поэтому выставляю приоритет загрузки именно в режиме **«BIOS»**, его ещё именуют как **«Legasy»**, включая строки **«Boot Mode»** и **«Boot Priority»**, если таковые имеются. Иначе просто выбираю 1 из двух вариантов моей флешки, где нет надписи **«EFI»** или **«UEFI»**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Setup-Utility.jpg" width="800">

Здесь же сразу при запуске ПК (когда вы увидели с картинкой или без **POST** надписи проверок оборудования) вместо входа в **BIOS / UEFI** можно нажимать 2 других клавиши - **«F10»** и / или **«F12»**, чтобы попасть в так называемое меню загрузки систем.

Это меню, которое может поддерживаться вашей материнской платой, так и не поддерживаться. Поэтому мы сначала выставили приоритет загрузки систем. Именно на случай отсутствия такого меню. В ноутбуках оно всегда есть.

Когда мы попадаем в это меню - мы можем увидеть там нашу флешку и конкретно задать **BIOS**-у чтобы он производил загрузку именно с этого выбранного устройства, не взирая на приоритет загрузки, который мы ранее задали в настройках.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Boot-Manager.jpg" width="800">

---

[К оглавлению](#Oglavlenie)

---

## <a name="UEFI">Как проверить какой режим запущен (в Linux, в Windows) ?</a>

Для систем под **Windows** нам понадобится одна дополнительная самодельная утилита. Нам потребуются 2 файла - BAT и сама утилита. 

**BAT** файл можете создать самостоятельно. Пусть будет, например, **«cmd.bat»**.

``` cmd
@cd/d "%~dp0"
@echo off
SET PATH=%CD%\;%PATH%
cmd.exe
```

Или же можете скачать это файл [отсюда](https://github.com/maximalisimus/Archivers-Configs-Linux/releases/download/v1.0/cmd.bat).

Далее нужна самодельная утилита.

Вот исходный код этой утилиты.

``` cpp
#include <windows.h>
#include <stdio.h>


int main(int argc, char* argv[])
{
	GetFirmwareEnvironmentVariableA("","{00000000-0000-0000-0000-000000000000}",NULL,0);
	if (GetLastError() == ERROR_INVALID_FUNCTION) { // This.. is.. LEGACY BIOOOOOOOOS....
		printf("Legacy");
		return 1;
	} else {
		printf("UEFI");
		return 0;
	}
	return 0;
}
```

Для компиляции понадобится только **MinGW**. Или же вы можете [скачать уже готовый исполняемый exe-файл](https://github.com/maximalisimus/Archivers-Configs-Linux/releases/download/v1.0/detect-x86.exe).

Использование утилиты консольное, т.е. через командную строку. И выглядит следующим образом. Запустите только что созданный **«cmd.bat»** файл и введите название утилиты **«detect-x86.exe»**.

А далее вы увидите результат. Если у вас **BIOS** - то ниже увидите строку **«Legasy»**. А если **UEFI**, то строку - **«UEFI»**.

Вот пример запуска утилиты в **Windows 7**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Win-7-On-Bios.png">

А так будет выглядеть результат работы утилиты при запуске в **Windows 10**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Win-10-On-UEFI.png">

Для любых **Linux** систем нам вообще ничего кроме консоли не понадобится.

Всё что нам нужно сделать - это открыть консоль и проверить наличие одной единственной директории по пути **«/sys/firmware/efi»**.

Сделать это можно, например так. Если увидите всё что угодно кроме нуля - у вас **UEFI**, иначе **BIOS**.

```
$ find /sys/firmware/ -type d -iname "efi" | wc -l
```

Вот так выглядит проверка в **BIOS**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Linux-On-Bios.png">

А вот выглядит проверка в **UEFI**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Linux-On-UEFI.png">

---

[К оглавлению](#Oglavlenie)

---

## <a name="PartedBoot">Разметка дисков загрузочных разделов в MBR и UEFI (одна ОС, несколько ОС).</a>



---

[К оглавлению](#Oglavlenie)

---

## <a name="PartedElse">Рекомендации по разметке остальных разделов в MBR и UEFI.</a>



---

[К оглавлению](#Oglavlenie)

---

<a name="English"></a>

# Before running the script

---

<a name="EngOglavlenie"></a>

**Table of contents**

1. [Introduction.](#EngStart)
2. [What is BIOS and UEFI? What's the difference? Why is it important to know?](#EngBiosUEFI)
3. [Writing an Archlinux disk image to a USB flash drive (in Linux, in Windows).](#EngWriteImage)
	* [In Windows](#EngWriteWindows)
	* [In Linux](#EngWriteLinux)
4. [BIOS and PC startup menu.](#EngBIOSMenu)
5. [How to check which mode is running (on Linux, on Windows)?](#EngUEFI)
6. [Partitioning of boot partition disks in MBR and UEFI (one OS, multiple OS).](#EngPartedBoot)
7. [Partitioning of disks of other partitions in MBR and UEFI.](#engPartedElse)

---

## <a name="EngStart">Introduction.</a>

Arch Linux differs from other systems with a minimal amount of pre-installed software and a console interface. The "bare" distribution makes it easier to create your own interfaces with windows and a selection of programs, deploy Nginx, SSH, PHP and Python packages, KDE and much more.

The same applies to child distributions, such as Manjaro, ArcoLinux, Chakra, Architect Linux, Archbang, Antergos and others.

The popularity of the system ensures compatibility with x86-64 processors. The distribution principle of Arch Linux includes a number of features: simplicity, modernity, pragmatism, versatility and user-friendliness.

Due to the installation of only really necessary programs, the requirements for the hardware of the computer are reduced. If we are talking about a cloud server, its resources are saved, it becomes possible to run more virtual machines without hindrance. On the basis of the Arch Linux system, it is easy to create a "personal computer" that performs a narrow list of tasks.

The Arch Linux community is actively developing. There you will find everything: from documentation on the installation and configuration of the system to the help of specialists in solving technical problems and narrow tasks for the deployment of specialized solutions. With the support of the participants, it is easy to master working with the system "from scratch".

This script also offers a simplified version of the pre-configuration and assembly of the system, in a so-called on-the-fly way, thanks to a pseudographic interface for controlling the selection of necessary packages for installation, which the user can easily skip any of them.

---

[To the table of contents](#EngOglavlenie)

---

## <a name="EngBiosUEFI">What is BIOS and UEFI? What's the difference? Why is it important to know?</a>

Usually, users do not think about the device of a PC or laptop until it fails. Few people have heard about UEFI at all, and even more so, only a select few know how it differs from the BIOS. For example, when using the word "bios", some users vaguely imagine an archaic blue interface that does not support mouse control.

This is far from the case!

BIOS is the basic input/output system that is stored in the computer's motherboard. The BIOS starts working immediately when the PC is turned on, the system launches hardware components and a program to boot Windows or another operating system.

New computers use UEFI, a universal interface for expandable firmware, but it is still called "bios" in the old way, so as not to confuse users once again. UEFI is a modern solution that supports larger hard drives, loads faster, has a clear graphical interface and supports mouse control!

There is also a so-called **Phoenix Bios**. This is the same regular **BIOS**, but heavily stripped down and has fewer configurable parameters available. Most often found only in laptops. 

The most interesting thing is that UEFI has been built into new laptops for a long time, and configuration can still be done via **Phoenix Bios**. In the most expensive models, it is **EFI Bios Utility** that is integrated into the interface for managing global parameters of PC equipment.

The BIOS is used to boot the OS, check the health of the hardware and configure the PC. For example, to change the configuration of the hard disk, the order of loading the OS (from a hard disk, USB flash drive or other media) and setting the system time. These settings will be saved in the memory of the motherboard.

In addition, **BIOS** conducts **POST** self—testing after switching on to check the hardware configuration. If something is wrong, an error message or a beep is displayed. 

**The BIOS is outdated.** Since its creation, *BIOS* has hardly developed qualitatively. 

**UEFI supports BIOS emulation**, so users still have the opportunity to work on legacy OS.

Secure Boot support allows you to check that the OS boot has not been changed by malware.  Most often it is turned on for the possibility of installing non-certified OS.

Also **UEFI** allows remote configuration and debugging. **BIOS** can't do that.

In fact, **UEFI** is an independent operating system running on top of the PC firmware. It can be stored in flash memory on the motherboard or downloaded from other sources (hard disk and other media).

Motherboards with *UEFI* from different manufacturers will have different interface and functionality. It all depends on the specific model, but the basic settings will be the same for any computer.

The old archaic **BIOS** may look like this:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/bios.png">

**"Phoenix Bios"** may look something like this:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/phoenix.png">

Each PC model will have its own **EFI** interface and utility **"EFI Bios Utility"** will look different depending on the manufacturer. The **Asus** interface may look something like this:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/uefi.png">

**It is not possible to update the BIOS to UEFI. The only way to switch to a new technology is to upgrade the equipment.**

The BIOS uses the master boot record (MBR) to store information about the hard disk data, while the UEFI uses the GUID partition table (GPT).

The main difference between the two is that MBR uses 32-bit entries in its table, which limits the total number of physical partitions. Each partition can have a size of no more than 2 TB, and GPT uses 64-bit entries in its table, which significantly expand the possibilities of the size of the hard disk.

The total number of partitions on a disk with an MBR structure is four main, additional - one. There can be up to 12 additional sections. The maximum volume of any partition is 2 TB.

In the GPT table, the total number of main partitions can already be up to 128 with a maximum volume of up to 8 Zeta bytes.

**Please note that the disk marked up in the GPT table may not be able to be read in any way in a system loaded in BIOS mode (for example, Windows 7). GPT is not compatible with MBR. MBR with GPT are quite compatible and get along well. I.e., you are always welcome to read the MBR disk in the same Windows 10 loaded in UEFI mode. At the same time, in Linux, it does not matter in which table the disk is marked up. In any case, it is possible not only to read it, but also to write data to it.**

This knowledge is important when partitioning disks. When creating a disk partition table in the BIOS (MBR), you must select **MBR** or **dos**. When creating a disk partition table in **GPT** respectively **GPT**.

A boot sector is a physical sector or partition on a disk or flash card. This section contains information about the boot process to boot the operating system.

When the computer turns on, the BIOS or UEFI starts looking for hints in the first sector of each storage device connected to the system in order to find out how to start the system. 

For a system containing one hard disk, it contains one boot sector, which can be either a master boot record (MBR) or a volume boot record (VBR, or rather it is often called PBR).

In MBR, such a sector is the first sector of any formatted hard disk, so the BIOS first scans the MBR memory. After downloading the MBR data, the computer can find the location of the operating system in the active partition. If it finds nothing, it goes to PBR.

PBR (Partition Boot Record), also called volume boot record (VBR) is a microcode in the initial sector of the disk partition, which also contains information about which bootloader to look for.

So we can have multiple executable codes. One main one. And another, as if a backup, in case the first one is missing. However, linux **LDLINUX.SYS ** requires its own microcode in **MBR** to access it during the boot process; Windows boot loaders can do without the presence of the corresponding microcode in **MBR**.

Type **MBR** - **NT 5.x/6.x**, 1 sector:

* File **io.sys** for **MS-DOS**, **Windows 95/98/ME**
* File **ntldr** for **Windows XP**
* File **bootmgr** for **Windows Vista/7/8/8.1**

Type **MBR** - **Grub4DOS**, 18 sectors:

* File **grldr** for **Grub4DOS**

Type **MBR** - **LILO/GRUB** and other Linux (number of sectors in different ways):

* File **syslinux.sys**
* File **ldlinux.sys**
* File **isolinux.bin**

The loader is not a boot area, but a file (like **EXE**-shnik, binary). Boot areas contain executable code for the processor, which is not a file. But if such code is placed in a file, then the loader, for example, **Grub4DOS**, is able to force the processor to execute it. The name of the loader file does not necessarily have to match its **MBR**, so you can change the loader without changing **MBR/PBR**.

**BIOS** performs a system check, identifies and checks peripherals, then finds the boot device. Usually, the BIOS checks for USB bootable media in optical drives and, in case of failure, accesses hard drives. The order of disk polling can be changed, but in most cases, the main IDE device on the main IDE bus or the SATA device with the boot flag set is checked first. The BIOS then loads the program into memory from the master boot record (MBR), which is located in the first sector of the device. The MBR has a size of 512 bytes, contains a loader (a set of machine instructions for booting a computer) and a partition table. As soon as the BIOS finds the bootloader and puts it in memory, control will be transferred to it. 

The loader of the first stage is the machine code in the master boot record. Its purpose is to find the loader of the second stage and load its first part into memory.

For example. When installing Windows 7, we can see the following boot records in MBR and PBR:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-224.png">

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-225.png">

After installing any Linux, these entries change as follows:

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-226.png">

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-227.png">

When using **EFI**, the following happens:

1. The bootloader **EFI** starts. Its task is to select a device for further booting, similar to the user's choice of a device when using **BIOS**.
2. After selecting the device, the bootloader finds the system partition on the disk (**EFI System partition**) and loads from it the file responsible for further loading of the operating system. This file is always located at the same address. For **amd64** this is **/efi/boot/bootx64.efi**. **ESR** is determined by the loader by a specific **GUID** and formatted in the **FAT** system.
3. After transferring control to the OS loader from the system partition **ESR**, the further process continues as usual and depends on the operating system.

All this knowledge is needed to, at least, correctly burn **Live CD/DVD/USB** disk images not only to outdated CDs, but also to flash cards. After all, the situation is also such that everyone's favorite **UltraISO** is not suitable for these purposes ** to put it mildly!** It is also necessary to understand how to properly mark up hard drives or PC solid-state drives.

Otherwise, if you need to install **Linux** next to **Windows**, you can forget about the correct boot of both systems. In this case, the boot mode - *BIOS* or *UEFI* will no longer matter.

---

[To the table of contents](#EngOglavlenie)

---

## <a name="EngWriteImage">Writing an Archlinux disk image to a USB flash drive (in Linux, in Windows).</a>

### <a name="EngWriteWindows">In Windows.</a>

Being in Windows - the first thing we need to download a few additional utilities. 

* The OS image itself is **Archlinux**. 
	+ You can download from [of. site](https://archlinux.org/download/) of the *Downloads section.
	+ I prefer to download from [Yandex Repository Mirror](https://mirror .yandex.ru/archlinux/iso /). **Please note** that there are additional folders by year and month. Go to the latest one, i.e. the newest one.
* Utility ** Rufus** for writing an image to a flash card.
	+ [Official Website](https://rufus.ie/)
	+ Download the latest version. At the moment it is [Version 3.20p](https://github.com/pbatard/rufus/releases/download/v3.20/rufus-3.20p.exe). *p* means **portable**, portable, portable.
* Virtual Machine utility **Qemu** for checking a recorded flash card in 2 different modes - **BIOS** and **UEFI**. Yes, it is her, because she emulates the best of all PC startup in ** mode with UEFI**, even with its complete absence and incompatibility.
	+ For **Windows** download the version for your architecture from [of. site](https://www.qemu.org/download/#windows). 
        - For the 32-bit version, you will most likely go [here](https://qemu.weilnetz.de/w32 /). **Please note** that there are also folders for sorting by year. ** I do not recommend downloading directly from here. It is better to go to the folder of this year and download the latest stable version from there **.
        - For the 64-bit version, you will most likely go [here](https://qemu.weilnetz.de/w64 /). **Please note** that there are also folders for sorting by year. ** I do not recommend downloading directly from here. It is better to go to the folder of this year and download the latest stable version from there **.
	+ To check the flash drive in **UEFI** mode, 2 additional files are needed for software emulation ** UEFI Bios utility **.
		- [OVMF_CODE-x86](https://github.com/maximalisimus/qemu-notes/blob/main/Qemu-edk2/OVMF_CODE-x86.fd) to emulate 32-bit UEFI.
		- [OVMF_CODE-x64](https://github.com/maximalisimus/qemu-notes/blob/main/Qemu-edk2/OVMF_CODE-x64.fd) to emulate 64-bit UEFI.

The fact is that the **«Rufus»** has a built-in utility **«DD»**. Separately, this one utility for **Windows** does not really work. At least I never managed to make it work. Specifically record the downloaded **«ISO»** system image **Archlinux** on a USB flash drive.

Run *Rufus* and set the following parameters:

1. Device - the desired flash card;
2. Download method - select the disk image;
3. Partition scheme - **MBR**;
4. Target system - **BIOS or UEFI**;
5. You can specify any volume label, but no more than 15 (it seems) characters;
6. File system - **FAT32**;
7. Cluster size - you can leave it by default, or you can choose 4096k (or 4M);
8. Quick formatting;
9. Create an extended label and device icon;
10. 1 pass.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-228.png">

Press **START**. 

**In the next window, you must select * Recording in DD-image mode*, otherwise you risk not starting the system in any of the modes in principle.**

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-229.png">

Then confirm that you want to burn this image to the selected flash card.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-230.png">

As soon as the recording is over, we will install the camera and check the flash card for multiloading. 

**Please Note!** There is 1 nuance in installing Qemu.

During installation, the location of the installation directory should not contain spaces. I.e. install in standard **program files** or **program files (x86)** not allowed, because problems may arise with the launch of the utility. It is better to avoid them immediately.

If you have already installed it, it's okay - delete and install it again. Only now create a directory along the path in advance, for example **C:\Qemu \\**. This will be quite enough.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-231.png">

Next, we need to understand which disk should be connected to the virtual machine **Qemu**. Traditionally, when writing disk images to a flash card or CD, there should be one USB flash drive in the PC. However, most often you, like many others, can have several flash cards inserted into your PC. For example, you forgot to extract one of them, and now you don't want to extract everything in a row in order to understand which one you need to connect to a virtual machine for verification.

It's okay - press hot keys on the keyboard: **Win + R**, then enter the following command in the window that appears. You can copy and paste it directly:

``` cmd
compmgmt.msc
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-232.png">

For example, I specifically inserted an additional USB flash drive. I have it on 64 GB, but over time it will be displayed as 57 GB. It's time to replace it, it's a pity. So, in this case, we see that it is necessary to connect ** Disk 1 **.

Now, to check in **UEFI** mode, we will need the same **OVMF_CODE-x64.fd** file.

To simplify the virtual machine startup, create the following *Bat* file, for example, **qemu.bat**, with the following contents in any folder convenient for you. It will work the same on both **Windows 7** and **Windows 10**.

``` cmd
@cd/d "%~dp0"
@echo is off
SET PATH=C:\Qemu\;%way%
qemu-system-x86_64 ^
-smp cores=1 ^
-m 1024 ^
-q35 car ^
-intel-iommu device ^
-vga virtio ^
-device e1000,netdev=wan ^
-user netdev,id=wan ^
-boot menu=enabled ^
- L. ^
-file on disk=OVMF_CODE-x64.fd,if=pflash,format=raw,unit=0,read-only=on ^
- hda\\.\Physical drive1
```

Now it is necessary to make some explanations.

* The very first line is needed to be able to run the file as an administrator, so that **Windows 10** does not set the default directory - **Program files (x86)**, it does not affect **Windows 7 in any way. 
* SET THE PATH - this line specifies the full path to the installed virtual machine **Qemu**.
* qemu-system-x86_64 - the virtual machine itself. With a 32-bit host OS, you should try to run either with it or with **qemu-system-i386**.
* ^ - tick - line transition, otherwise the remaining parameters of all lines will not be applied.
* smp cores - the number of cores to run the virtual machine. Even if you have a multi-core PC - 1, it is quite enough to check the flash drive. Well, if you have only 1 single core, no changes will occur.
* m - the amount of allocated RAM. To check any USB flash drive, you always need at least 512 MB in case of a beautiful multi-boot screensaver. 1024 is enough for any mode.
* machine - a type of computer. Either leave it as it is, or remove it.
* device - connect the specified device to the machine, you need to specify the driver and its options. In this case, the memory management unit for I/O operations.
* VGA graphics card. In this case, virtual.
* the device connects the network card for the 2nd time.
* netdev - determines who has access to this network card, as well as its unique identifier.
* download - allows you to configure the download order. In this case, it adds access to the device boot menu, which can be called with standard keys. On PCs and laptops, they can be different: F2, F10 or F12.
* L - Install the directory for BIOS, VGA BIOS and key cards.
* disk - the same **OVMF_CODE-x64.fd** file is connected here. After fishing ** file =** it is necessary to ukzaat the full path to this downloaded file. **UEFI emulation won't work without it!**
* hda - connect the disk.

**Pay attention** to the last point - **"-hda \\.\PhysicalDrive1"**. Remember in the previous screenshot we realized that we need to connect ** Disk 1**. **Physical drive** this is the disk that needs to be connected. Accordingly **1** this is his number.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-236.png">

If you remove 2 lines - **-L** and **-drive ...OVMF_CODE...**, then it will be possible to check the flash drive in **BIOS** mode. 

``` cmd
@cd/d "%~dp0"
@echo is off
SET PATH=C:\Qemu\;%way%
qemu-system-x86_64 ^
-smp cores=1 ^
-m 1024 ^
-q35 car ^
-intel-iommu device ^
-vga virtio ^
-device e1000,netdev=wan ^
-user netdev,id=wan ^
-boot menu =enabled ^
- hda\\.\Physical drive1
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-238.png">

---

[To the table of contents](#EngOglavlenie)

---

### <a name="EngWriteLinux">In Linux.</a>

* The OS image itself is **Archlinux**. 
	+ You can download from [of. site](https://archlinux.org/download /) of the *Downloads section.
	+ I prefer to download from [Yandex Repository Mirror](https://mirror .yandex.ru/archlinux/iso/). **Please note** that there are additional folders by year and month. Go to the latest one, i.e. the newest one.

Next, you need to install some list of packages. In particular, a virtual machine **Qemu** is needed, as well as in ** Windows** to check the flash drive after writing the system disk image to it, as well as the emulator **UEFI Bios Utility **. All other utilities should be built into any **Linux** by default.

In **Arch**-based systems (For example, Manjaro, Arcolinux), the installation is performed as follows:

``` bash
$ sudo pacman -S qemu qemu-img qemu-base qemu-desktop qemu-tools qemu-ui-gtk edk2-ovmf qemu-full --noconfirm
```

Many professionals might notice that the **qemu** package is a group of virtual machine packages. However, it does not include the usual **GTK** interface for displaying work - **qemu-ui-gtk**, i.e. the display of the operation of the virtual machine itself as such.  Plus, you haven't installed the **edk2-ovmf** package to access the **UEFI Bios Utility** emulation microcode yet.

Also **qemu-full** includes all the packages in front of it.

However, the thing is that in recent years, all packages in Linux systems are constantly being discretized, i.e. cut down and divided into a package and a library to a package. Therefore, you cannot be sure that by installing only **qemu-full** you will also install the familiar **GTK** interface for working with a virtual machine. Otherwise, you risk getting a remote display on a certain access port instead of running a virtual machine.

I was tormented with this remote display for half a day until I realized that there was not enough one single package to run the **GTK** interface.

**It is better to just install the entire list of packages listed and do not suffer.**

Next, you need to determine which device the USB flash drive is connected to:

``` bash
$ lsblk
$ fdisk -l
```

Where, 

* lsblk - display all block devices.
* fdisk - display all disks with partition tables.

I have a flash drive on **16 GB - Silicon Power**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-239.png">

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-240.png">

And here we see that this is a block device - **sdc**, because I have 2 disks - one solid-state drive with all OS (I know it's bad, but it works much faster), another hard disk connected via a sled in a laptop instead of a DVD drive as an additional volume for data storage.

Block devices are designated without letters. Sections of block devices are already indicated by numbers. When it comes to writing a bootloader or an image to a device, the same name found without numbers is used.

Before naming the block device, it is necessary to add **«/dev/»**, i.e. in this example - «/dev/sdc».

Now let's determine where we have the disk image. For my convenience, I will restart the console while in the default downloads folder.

`$ls` - display information about files.

Now you can burn the disk image to a USB flash drive.

``` bash
dd bs=4M if=archlinux-2022.11.01-x86_64.iso of=/dev/sdc status=progress oflag=sync
```

**of=/dev/sdc** - you may have another block device. 

After recording, you can check how 2 partitions were automatically created on the flash drive - for BIOS and UEFI modes.

`$ lsblk`

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-241.png">

To check the recorded flash drive using a virtual machine **Qemu** create a file with any name, for example - **«qemu.sh»** and put the following contents in it to start the virtual machine:

``` bash
#!/bin/bash

qemu-system-x86_64 \
-enable-kvm \
-cpu host \
-smp cores=1 \
-m 1048 \
-machine q35 \
-device intel-iommu \
-vga virtio \
-device e1000,netdev=wan \
-netdev user,id=wan \
-boot menu=on \
-L . \
-drive file=/usr/share/ovmf/x64/OVMF_CODE.fd,if=pflash,format=raw,unit=0,readonly=on \
-hda /dev/sdc
```

Let's explain some of the points. The rest are explained in the section ["in Windows"](#WriteImage).

* enable-kvm - enable full virtualization of KVM (Kernel Virtual Machine) to speed up the virtual machine, if supported. If it is not supported, just remove this line.
* cpu - processor. In this case, duplicate the host parameters.
* hda - devices are indicated here in a slightly different way - in the way described above.

Now you need to make the file executable, and then run it. Launch the console from the folder where you created **"qemu.sh "** file.

``` bash
$ ls
$ chmod +x ./qemu.sh
$ ./qemu.sh
```

Or you can immediately run the file with the following command: `$sh./qemu.sh `

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-243.png">

Now we will also remove 2 lines - **-L** and **-drive...OVMF_CODE...** so that you can check the flash drive in **BIOS** mode. 

``` bash
#!/bin/bash

qemu-system-x86_64 \
-enable-kvm \
-cpu host \
-smp cores=1 \
-m 1048 \
-machine q35 \
-device intel-iommu \
-vga virtio \
-device e1000,netdev=wan \
-netdev user,id=wan \
-boot menu=on \
-hda /dev/sdc
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-245.png">

---

[To the table of contents](#EngOglavlenie)

---

## <a name="EngBIOSMenu">BIOS and PC startup menu.</a>

As soon as you have inserted a flash drive with the image recorded on it, before starting the PC, you need to understand that you will not just start from this flash drive. You need to go either to the BIOS (if you have a BIOS or Phoenix BIOS), or to the UEFI settings of the PC and set the boot priority so that the first boot is from a USB flash drive or CD, and only then from the hard disk. Otherwise, you will not start from a USB flash drive.

You can enter **BIOS** or **UEFI** either by pressing **«F2»** if you have a laptop, or by pressing **«Tab»** + **«Del»** when you have already seen the very first picture on the screen with some inscriptions. ** It is at this moment that it is necessary to ** take turns ** to press the specified keys **. It is even better to do it several times so as not to make a 100% mistake and get into the **BIOS / UEFI** PC settings menu. Believe me, it won't get any worse.

It looks like such a picture, without any pictures with the inscriptions **POST** checking the operation of PC equipment.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/PhonixStart.png" width="800">

Or such, with any picture of the manufacturer and the inscriptions **POST** of PC hardware checks at the very bottom.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Asrock.png" width="800">

Next, you need to set the download priority so that the flash card becomes the first. My laptop supports **UEFI**, however, I prefer **BIOS** boot mode. Therefore, I set the boot priority in the **«BIOS»** mode, it is also referred to as **«Legacy»**, including the lines **«Boot Mode»** and **«Boot Priority»**, if any. Otherwise, I just choose 1 of the two options of my flash drive, where there is no inscription **«EFI»** or **«UEFI»**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Setup-Utility.jpg" width="800">

Here, immediately when starting the PC (when you saw with or without a picture **POST** inscriptions of hardware checks), instead of entering **BIOS / UEFI**, you can press 2 other keys - **«F10»** and /or **«F12»** to get into the so-called system boot menu.

This is a menu that may or may not be supported by your motherboard. Therefore, we first set the priority of loading systems. Just in case there is no such menu. Laptops always have it.

When we get to this menu, we can see our flash drive there and specifically set **BIOS ** so that it downloads from this selected device, regardless of the boot priority that we previously set in the settings.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Boot-Manager.jpg" width="800">

---

[To the table of contents](#EngOglavlenie)

---

## <a name="EngUEFI">How to check which mode is running (on Linux, on Windows)?</a>

For systems under **Windows** we will need one additional homemade utility. We will need 2 files - BAT and the utility itself. 

**BAT** file can be created by yourself. Let it be, for example, **«cmd.bat»**.

``` cmd
@cd/d "%~dp0"
@echo off
SET PATH=%CD%\;%PATH%
cmd.exe
```

Or you can download this file [from here](https://github.com/maximalisimus/Archivers-Configs-Linux/releases/download/v1.0/cmd.bat).

Next, you need a homemade utility.

Here is the source code of this utility.

``` cpp
#include <windows.h>
#include <stdio.h>


int main(int argc, char* argv[])
{
	GetFirmwareEnvironmentVariableA("","{00000000-0000-0000-0000-000000000000}",NULL,0);
	if (GetLastError() == ERROR_INVALID_FUNCTION) { // This.. is.. LEGACY BIOOOOOOOOS....
		printf("Legacy");
		return 1;
	} else {
		printf("UEFI");
		return 0;
	}
	return 0;
}
```

To compile, you will only need **MinGW**. Or you can [download a ready-made executable exe-файл](https://github.com/maximalisimus/Archivers-Configs-Linux/releases/download/v1.0/detect-x86.exe).

Using the utility is console-based, i.e. via the command line. And it looks like this. Run the newly created **«cmd.bat»** file and enter the name of the utility **«detect-x86.exe»**.

And then you will see the result. If you have **BIOS**, then you will see the line **«Legacy»** below. And if **UEFI**, then the string is **«UEFI»**.

Here is an example of running the utility in **Windows 7**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Win-7-On-Bios.png">

And this is how the result of the utility will look when running in **Windows 10**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Win-10-On-UEFI.png">

For any **Linux** systems, we don't need anything at all except the console.

All we need to do is open the console and check for a single directory along the path **«/sys/firmware/efi»**.

You can do this, for example, like this. If you see anything but zero, you have **UEFI**, otherwise **BIOS**.

``` bash
$ find /sys/firmware/ -type d -iname "efi" | wc -l
```

This is what the check in **BIOS** looks like.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Linux-On-Bios.png">

And here is the check in **UEFI**.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/else-scr/Linux-On-UEFI.png">

---

[To the table of contents](#EngOglavlenie)

---

## <a name="EngPartedBoot">Partitioning of boot partition disks in MBR and UEFI (one OS, multiple OS).</a>



---

[To the table of contents](#EngOglavlenie)

---

## <a name="engPartedElse">Recommendations for marking up the remaining partitions in MBR and UEFI.</a>



---

[To the table of contents](#EngOglavlenie)

---


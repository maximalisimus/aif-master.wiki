* [Russian text.](#Russian)
* [English text.](#English)

<a name="Russian"></a>

# Запуск скрипта

---

<a name="Oglavlenie"></a>

**Оглавление**

1. [Утилиты, без которых ничего не будет работать.](#Depends)
	1. [Обязательные утилиты.](#requires)
2. [Установка с помощью Makefile.](#makefile)
3. [Сборка пакета с помощью PKGBUILD.](#pkgbuild)
4. [Установка / удаление пакета.](#zst)
5. [Запуск скрипта.](#run)

---

## <a name="Depends">1. Утилиты, без которых ничего не будет работать.</a>

### <a name="requires">1.1. Обязательные утилиты.</a>

Это список обязательных пакетов, без которых данный скрипт не будет работать.

* arch-install-scripts
* dialog
* ncurses
* lib32-ncurses
* util-linux
* pacman-contrib
* python
* wget
* curl
* sed
* gawk
* grep
* parted
* gptfdisk

Т.е. их обязательно необходимо установить. Сделать это можно следующим образом.

``` bash
$ sudo pacman -S arch-install-scripts dialog ncurses lib32-ncurses util-linux pacman-contrib python wget curl sed gawk grep parted gptdisk --noconfirm
```

Теперь сделаем некоторые пояснения к каждой утилите для понимания её необходимости.

Пакет **arch-install-scripts** содержит в себе 3 наиболее важных утилиты:

* Bash-скрипт **arch-chroot** - перед запуском **/usr/bin/chroot** он монтирует нужные виртуальные файловые системы, например **/proc**, и делает **/etc/resolv.conf** доступным из **chroot**.
* **genfstab** - помогает заполнить файл fstab, автоматически определяя все текущие подключения ниже заданной точки подключения и распечатывая их в формате, совместимом с fstab, для стандартного вывода. Т.е. он как раз и занимается генерацией таблицы монтирования дисков заданной директории подключения в нужном формате для установки в новую ОС.
* **pacstrap** - предназначен для создания новой установки системы с нуля. Указанные пакеты будут установлены в заданный каталог после настройки некоторых базовых точек монтирования.

Пакет **dialog** предоставляет псевдографический интерфейс для использования в данном скрипте. В **ncurses** и **lib32-ncurses** содержутся библиотеки, необходимыя для работы пакета **dialog**. Возможно **lib32-ncurses** и не нужна, но лучше не рисковать.

В **util-linux** содержится множество важных утилит для просмотра, поиска и разметки любых дисков (как в **MBR**, так и в **GPT**), а также многие другие полезные утилиты, включая форматирование в выбранную файловую систему, подключение (монтирование) разделов отформатированных дисков и многое другое.

Если быть более конкретным, то вот эти утилиты: 

* blkid
* cfdisk
* fdisk
* lsblk
* mkfs
* mount
* umount
* И множество других важных утилит.

**parted** - это программа для создания и редактирования таблиц разделов. GParted это GUI (графический интерфейс управления) для неё. Она одинаково может работать как с таблицами MBR, так и с GPT. Утилита **cgdisk** (вместо использования **cfdisk**) содержится именно в этом пакете.

Утилита **gptfdisk** - нужна только в режиме **UEFI**. Это утилита для разметки дисков с таблицей **GPT**. Однако, **cfdisk** поддерживает разметку дисков с таблицей **GPT**.

Утилита **python** любой версии нужна для работы системы фильтрации и проверки пакетов во время установки.

Внутри пакета **pacman-contrib** содержится утилита для фильтрации серверов по скорости для менеджера пакетов.

Утилиты **wget** и **curl** нужны для загрузок различных стандартных конфигураций и последующего их изменения и применения, предоставляя пользователю соответствующее меню выбора.

Утилиты **sed**, **gawk**, и **grep** нужны для регулярных выражений процесса автоматического применения конфигураций, вабрынных пользователем.

---

[К оглавлению](#Oglavlenie)

---

## <a name="makefile">2. Установка с помощью Makefile.</a>

Вы всегда можете установить данный мастер с помощью **Makefile**. У него есть несколько важных параметров, от которых будет зависеть директория установки, а также параметры запуска утилиты или её упаковки в собственный пакет.

Вот эти параметры:

* **DESTDIR** - директория, куда будет производиться сборка скрипта (установка) для его автономной работы.
* **SETUPDIR** - директория, куда будет произведена установка (сборка скрипта). По умолчанию она начинается с **DESTDIR** и заканчивается на «usr/share». Например «DESTDIR=./post/», тогда «SETUPDIR=./post/usr/share».
* **DESKTOPEXEC** - по умолчанию она равна «/usr/share». Т.е. это директория где находятся папки со всеми иконками системы, всеми ярлыками приложений, и т.д. и т.п. Например «/usr/share/applications/», «/usr/share/icons/hicolor/».
* **EXEC** - Файл-источник, т.е. куда должны ссылаться ссылка (ярлык). Т.е. по умолчанию запуск скрипта производится отсюда - «/usr/share/aif-master/aif».
* **SETUPEXEC** - Полный путь к файлу ссылки, куда его нужно положить. По умолчанию это «$(DESTDIR)usr/bin/$(LABEL_NAME)». Т.е. например «DESTDIR=./post/», тогда «SETUPEXEC=./post/usr/bin/aif-master». «LABEL_NAME» не описывается. По умолчанию она равна «aif-master». Не рекомендуется менять последнюю переменную для корректной работы **Makefile**.

**Остальные переменные не имеют влияния на какие-либо параметры установок или сборок и их не рекомендутся менять для корректной работы Makefile.**

Произведём пробную установку. Для этого создадим отдельную директорию и произведём установку в эту директорию. А затем посмотрим на содержимое этой директории.

``` bash
$ mkdir -p ./post/
$ make DESTDIR=./post/ all
$ make DESTDIR=./post/ install
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-247.png">

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-248.png">

Таким образом мы создали директорию «./post» и произвели сборку и установку в эту директорию. Теперь её содержимое выглядит следующим образом.

```
mikl ~/002/aif-master $ tree ./post
./post
└── usr
    ├── bin
    │   └── aif-master -> /usr/share/aif-master/aif
    └── share
        ├── aif-master
        │   ├── aif
        │   ├── config
        │   │   ├── dependences_function.sh
        │   │   ├── dialogrc-conf.sh
        │   │   ├── installer-variables.sh
        │   │   ├── list_in_list.py
        │   │   ├── list-pkg-forms.sh
        │   │   └── setup_function.sh
        │   ├── lang
        │   │   ├── danish.trans
        │   │   ├── dutch.trans
        │   │   ├── english.trans
        │   │   ├── french.trans
        │   │   ├── german.trans
        │   │   ├── greek.trans
        │   │   ├── hungarian.trans
        │   │   ├── italian.trans
        │   │   ├── portuguese.trans
        │   │   ├── russian.trans
        │   │   └── turkish.trans
        │   └── modules
        │       ├── bootloader_functions.sh
        │       ├── configuration-functions.sh
        │       ├── core-functions.sh
        │       ├── devices-config.sh
        │       ├── gep_functions.sh
        │       ├── graphics_card.sh
        │       ├── installation-functions.sh
        │       ├── luks.sh
        │       ├── lvm.sh
        │       ├── main-interfaces.sh
        │       ├── mount_options.sh
        │       ├── network.sh
        │       ├── ntp_configuration.sh
        │       ├── shell_installer.sh
        │       ├── swappiness-config.sh
        │       ├── system-partitioning.sh
        │       ├── wireless_networks.sh
        │       ├── xkb-models.conf
        │       └── xkb-variant.conf
        ├── applications
        │   └── aif-master.desktop
        └── icons
            └── hicolor
                ├── 128x128
                │   └── apps
                │       └── aif-icon.png
                ├── 16x16
                │   └── apps
                │       └── aif-icon.png
                ├── 24x24
                │   └── apps
                │       └── aif-icon.png
                ├── 32x32
                │   └── apps
                │       └── aif-icon.png
                ├── 64x64
                │   └── apps
                │       └── aif-icon.png
                └── 96x96
                    └── apps
                        └── aif-icon.png

22 directories, 45 files
mikl ~/002/aif-master $
```

Теперь попробуем произвести удаление утилиты из этой директории, при помощи того же **Makefile**: `$ make DESTDIR=./post/ uninstall`.

После удаления содержимое директории выглядит следующим образом.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-249.png">

Как видите - некоторые каталоги специально не затрагиваются во избежание проблем с самой системой как таковой, т.к. в них могут присутствовать системные файлы и папки, которые не принадлежат данному установщику. 

---

[К оглавлению](#Oglavlenie)

---

## <a name="pkgbuild">3. Сборка пакета с помощью PKGBUILD.</a>

Для использования **PKGBUILD** воспользуйтесь следующей командой:

``` bash
$ makepkg -sCc
```

Параметры данной команды:

* **-s** - Установить недостающие зависимости с помощью 'pacman'.
* **C** - Удалять директорию '$srcdir/' перед сборкой пакета.
* **c** - Удалять ненужные файлы после сборки.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-201-250/scr-250.png">

Данные ключи используются только для того, чтобы у вас не оставалось в системе никакого дополнительного мусора. Таким образом при корректной сборке у вас в директории должен появится установочный пакет, который можно будет в последствии установить в систему. И при этом мусор будет автоматически удалён.

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-250-300/scr-251.png">

---

[К оглавлению](#Oglavlenie)

---

## <a name="zst">4. Установка / удаление пакета.</a>

Установку пакета можно произвести с помощью стандартной команды и ключа «-U» для установки пакета вручную из файла. Если хотите установить сразу без подтверждения воспользуйтесь дополнительным ключом «--noconfirm».

Общая команда для установки.

``` bash
$ sudo pacman -U aif-master-2.8-1-any.pkg.tar.zst --noconfirm
```

<img src="https://github.com/maximalisimus/aif-master/blob/master/image/scr-250-300/scr-252.png">

Удаление пакета можно произвести простой командой.

``` bash
$ sudo pacman -R aif-master --noconfirm
```

---

[К оглавлению](#Oglavlenie)

---

## <a name="run">5. Запуск скрипта.</a>



---

[К оглавлению](#Oglavlenie)

---

<a name="English"></a>

# Running the script

---

<a name="EngOglavlenie"></a>

**Table of contents**

1. [Utilities without which nothing will work.](#EngDepends)
	1. [Required utilities.](#Engrequires)
2. [Installation using Makefile.](#Engmakefile)
3. [Building a package using PKGBUILD.](#Engpkgbuild)
4. [Installing/removing a package.](#Engzst)
5. [Running the script.](#Engrun)

---

## <a name="EngDepends">1. Utilities without which nothing will work.</a>

### <a name="Engrequires">1.1. Required utilities.</a>



---

[To the table of contents](#EngOglavlenie)

---

## <a name="Engmakefile">2. Installation using Makefile.</a>



---

[To the table of contents](#EngOglavlenie)

---

## <a name="Engpkgbuild">3. Building a package using PKGBUILD.</a>



---

[To the table of contents](#EngOglavlenie)

---

## <a name="Engzst">4. Installing/removing a package.</a>



---

[To the table of contents](#EngOglavlenie)

---

## <a name="Engrun">5. Running the script.</a>



---

[To the table of contents](#EngOglavlenie)

---


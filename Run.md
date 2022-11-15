* [Russian text.](#Russian)
* [English text.](#English)

<a name="Russian"></a>

# Запуск скрипта

---

<a name="Oglavlenie"></a>

**Оглавление**

1. [Утилиты, без которых ничего не будет работать.](#Depends)
	1. [Обязательные утилиты.](#requires)
	2. [Необязательные утилиты.](#notreq)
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

Т.е. их обязательно необходимо установить. Сделать это можно следующим образом.

``` bash
$ sudo pacman -S arch-install-scripts dialog ncurses lib32-ncurses python wget curl pacman-contrib --noconfirm
```

Теперь сделаем некоторые пояснения к каждой утилите для понимания её необходимости.

Пакет **arch-install-scripts** содержит в себе 3 наиболее важных утилиты:

* Bash-скрипт **arch-chroot** - перед запуском **/usr/bin/chroot** он монтирует нужные виртуальные файловые системы, например **/proc**, и делает **/etc/resolv.conf** доступным из **chroot**.
* **genfstab** - помогает заполнить файл fstab, автоматически определяя все текущие подключения ниже заданной точки подключения и распечатывая их в формате, совместимом с fstab, для стандартного вывода. Т.е. он как раз и занимается генерацией таблицы монтирования дисков заданной директории подключения в нужном формате для установки в новую ОС.
* **pacstrap** - предназначен для создания новой установки системы с нуля. Указанные пакеты будут установлены в заданный каталог после настройки некоторых базовых точек монтирования.

Пакет **dialog** предоставляет псевдографический интерфейс для использования в данном скрипте. В **ncurses** и **lib32-ncurses** содержутся библиотеки, необходимыя для работы пакета **dialog**. Возможно **lib32-ncurses** и не нужна, но лучше не рисковать.

В **util-linux** содержится множество важных утилит для просмотра, поиска и разметки любых дисков (и в **MBR**, и в **GPT**) и многие другие полезные утилиты, включая форматирование в заданную файловую систему и монтирование (подключение) разделов дисков.

* blkid
* cfdisk
* fdisk
* lsblk
* mkfs
* mount
* umount
* И множество других важных утилит.

Утилита **python** любой версии нужна для работы системы фильтрации и проверки пакетов во время установки.

Внутри пакета **pacman-contrib** содержится утилита для филтрации серверов по скорости для менеджера пакетов.

**curl** - нужен для работы с зеркалами менеджера пакетов и других загрузок конфигураций.

**wget** используется для автоматической загрузки дополнительных компонентов после установки **Xorg**.

---

[К оглавлению](#Oglavlenie)

---

### <a name="notreq">1.2. Необязательные утилиты.</a>

Не обязательными являются следующие пакеты.

* parted
* gptfdisk

Теперь о каждом из них поподробнее.

**parted** - это программа для создания и редактирования таблиц разделов. GParted это GUI для неё. Она одинаково может работать как с таблицами MBR, так и с GPT. Утилита **cgdisk** содержится именно в этом пакете.

Утилита **gptfdisk** - нужна только в режиме **UEFI**. Это утилита для разметки дисков с таблицей **GPT**.

Установить эти утилиты можно так.

``` bash
$ sudo pacman -S parted gptfdisk --noconfirm
```

---

[К оглавлению](#Oglavlenie)

---

## <a name="makefile">2. Установка с помощью Makefile.</a>



---

[К оглавлению](#Oglavlenie)

---

## <a name="pkgbuild">3. Сборка пакета с помощью PKGBUILD.</a>



---

[К оглавлению](#Oglavlenie)

---

## <a name="zst">4. Установка / удаление пакета.</a>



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
	2. [Optional utilities.](#Engnotreq)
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

### <a name="Engnotreq">1.2. Optional utilities.</a>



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


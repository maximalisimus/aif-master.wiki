* [Russian text](#Russian)
* [English text](#English)

<a name="Russian"></a>

# Перед запуском скрипта

---

<a name="Oglavlenie"></a>

**Оглавление**

1. [Введение.](#Start)
2. [Что такое BIOS и UEFI? В чём разница? Почему это важно знать?](#BiosUEFI)
3. [Запись образа диска Archlinux на флешку (в Linux, в Windows, BIOS, UEFI).](#WriteImage)
4. [BIOS и меню запуска ПК.](#BIOSMenu)
5. [Как проверить какой режим запущен (в Linux, в Windows) ?](#UEFI)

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

BIOS используется загрузки ОС, проверки работоспособности «железа» и настройки ПК. Например, для изменения конфигурации жесткого диска, порядка загрузки ОС (с жесткого диска, флешки или другого носителя) и установки системного времени. Эти настройки сохранятся в памяти материнской платы.

Кроме того, BIOS проводит POST — самотестирование после включения для проверки конфигурации оборудования. Если что-то не в порядке, выводится сообщение об ошибке или звуковой сигнал. 

BIOS устарел. Со времени своего создания BIOS почти не развивался качественно. 

UEFI поддерживает эмуляцию BIOS, так что у пользователей остается возможность работать на устаревших ОС.

Поддержка Secure Boot позволяет проверить, что загрузку ОС не изменила вредоносная программа. UEFI позволяет проводить удаленную настройку и отладку. BIOS так не умеет.

По сути, UEFI — самостоятельная операционная система, работающая поверх прошивки ПК. Она может храниться во флэш-памяти на материнской плате или загружаться из других источников (жесткий диск и другие носители).

Материнские платы с UEFI от разных производителей будут иметь разный интерфейс и функционал. Все зависит от конкретной модели, но базовые настройки будут одинаковыми для любого компьютера.

BIOS использует основную загрузочную запись (MBR) для сохранения информации о данных жесткого диска, в то время как UEFI – таблицу разделов GUID (GPT).

Основное различие между ними заключается в том, что MBR использует 32-битные записи в своей таблице, что ограничивает общее количество физических разделов. Каждый раздел может иметь размер не более 2 ТБ, а GPT использует 64-битные записи в своей таблице, которые значительно расширяют возможности размера жесткого диска.

Общее количество разделов на диске со структурой MBR - четыре основных, дополнительных - один. Дополнительных разделов может быть до 12. Максимальный объем любого раздела 2 ТБ.

В таблице GPT общее количество основных разделов уже может быть до 128 максимальным объемом до 8 Зета Байт.

Обновить BIOS до UEFI невозможно. Единственный способ перейти на новую технологию – это обновить оборудование.

Поэтому говоря про загрузку в режиме BIOS имеется введу запуск ОС или Live диска в данном режиме используя загрузочную запись MBR этой ОС или диска. Говоря про UEFI режим - запуск в данном режиме используя загрузочные записи UEFI и «.efi» файлы запуска для работы в данном режиме. 

Важность ещё заключается в том, что разметка (разбивка) разделов жесктих или твердотельных дисков ПК на разделы будет значительно отличаться друг от друга в каждом из режимов для корретного запуска ОС после установки, а также возможности сосуществования рядом с любыми другими ОС - будь то Windows, Linux или MacOS. 

Также могут значительно отличаться друг от друга и способы записи одного и того же образа диска ОС на флешку для запуска каждого из режимов вашего Live диска. А уж тем более если говорить о поддержке возможности запуска флешки в виде Live диска в обоих режимах.

---

[К оглавлению](#Oglavlenie)

---

## <a name="WriteImage">Запись образа диска Archlinux на флешку (в Linux, в Windows, BIOS, UEFI).</a>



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
3. [Writing an Archlinux disk image to a USB flash drive (in Linux, in Windows, BIOS, UEFI).](#EngWriteImage)
4. [BIOS and PC startup menu.](#EngBIOSMenu)
5. [How to check which mode is running (on Linux, on Windows)?](#EngUEFI)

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

The BIOS is used to boot the OS, check the health of the hardware and configure the PC. For example, to change the configuration of the hard disk, the order of loading the OS (from a hard disk, USB flash drive or other media) and setting the system time. These settings will be saved in the memory of the motherboard.

In addition, the BIOS performs a POST — self-test after switching on to check the hardware configuration. If something is wrong, an error message or a beep is displayed. 

The BIOS is outdated. Since its creation, the BIOS has hardly developed qualitatively. 

UEFI supports BIOS emulation, so users still have the opportunity to work on legacy OS.

Secure Boot support allows you to check that the OS boot has not been changed by malware. UEFI allows remote configuration and debugging. The BIOS can't do that.

In fact, UEFI is an independent operating system running on top of the PC firmware. It can be stored in flash memory on the motherboard or downloaded from other sources (hard disk and other media).

Motherboards with UEFI from different manufacturers will have different interface and functionality. It all depends on the specific model, but the basic settings will be the same for any computer.

The BIOS uses the master boot record (MBR) to store information about the hard disk data, while the UEFI uses the GUID partition table (GPT).

The main difference between the two is that MBR uses 32-bit entries in its table, which limits the total number of physical partitions. Each partition can have a size of no more than 2 TB, and GPT uses 64-bit entries in its table, which greatly expand the possibilities of the size of the hard disk.

The total number of partitions on a disk with an MBR structure is four main, additional - one. There can be up to 12 additional sections. The maximum volume of any partition is 2 TB.

In the GPT table, the total number of main partitions can already be up to 128 with a maximum volume of up to 8 Zeta bytes.

It is not possible to update the BIOS to UEFI. The only way to switch to a new technology is to upgrade the equipment.

Therefore, speaking about booting in BIOS mode, I will enter the launch of the OS or Live disk in this mode using the MBR boot record of this OS or disk. Speaking of UEFI mode - start in this mode using UEFI boot records and ".efi" startup files to work in this mode. 

The importance also lies in the fact that the partitioning (splitting) of partitions of LCD or solid-state PC disks into partitions will differ significantly from each other in each of the modes for the correct launch of the OS after installation, as well as the possibility of coexistence next to any other OS - be it Windows, Linux or macOS. 

The ways of writing the same OS disk image to a USB flash drive to run each of the modes of your Live disk may also differ significantly from each other. And even more so if we talk about supporting the possibility of launching a USB flash drive as a Live disk in both modes.

---

[To the table of contents](#EngOglavlenie)

---

## <a name="EngWriteImage">Writing an Archlinux disk image to a USB flash drive (in Linux, in Windows, BIOS, UEFI).</a>



---

[To the table of contents](#EngOglavlenie)

---



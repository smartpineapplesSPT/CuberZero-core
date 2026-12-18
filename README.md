# CuberZero-core

Отдельный репозиторий для **ядер и слоёв** семейства CuberZero (CuberZ).

## Что здесь лежит (релиз `core-go1`)

| Файл | Что это |
|---|---|
| `gZcore-7.3.9-0-lts-x86_64.tar.gz` | ядро **gZcore** — Linux 7.3.9-0-lts (x86_64) с модулями |
| `lZlayer-go1.sfs` | Linux-слой **lZlayer** для CuberZ go1: squashfs (Alpine Linux + Xorg + Python/Tk + рабочий стол CuberZ) |
| `initrd-go1.gz` | initramfs (init.disk: загрузка установленной системы с диска — ext4 + squashfs + overlay) |
| `SHA256SUMS-core` | контрольные суммы этих файлов |

Скачать: релиз **core-go1** этого репозитория.

## Связанные репозитории

| Репозиторий | Что там |
|---|---|
| [CuberZero-go1](https://github.com/smartpineapplesSPT/CuberZero-go1) | система CuberZ go1: образ диска, установщик-ISO, Windows .exe, VDI для VirtualBox |
| [CuberZero-go2](https://github.com/smartpineapplesSPT/CuberZero-go2) | заготовка под будущую систему CuberZ go2 |

## Сборка

Исходники и скрипты сборки ядра/слоя — в `system/go1/` репозитория CuberZero-go1:
`build-rootfs.sh` (lZlayer), `mkinitrd.py` (initrd), `mkdiskimg.sh` (дисковый образ).

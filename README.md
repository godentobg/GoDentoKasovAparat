# GoDentoKasovAparat

GODENTO - програмата за касовите апарати (GoDentoKasovAparat). Стои на мястото на ECRCommApp: ГОДЕНТО праща командите
към касата през нея (порт 7000 / 7443). Работи с касите Дейзи и Датекс.

## Изтегляне

- **Последната версия:** https://github.com/godentobg/GoDentoKasovAparat/raw/main/GoDentoKasovAparat.exe
- По-стари версии: в историята на файла - https://github.com/godentobg/GoDentoKasovAparat/commits/main/GoDentoKasovAparat.exe
  (`version.json` сочи точно файла на последната версия по номера на записа).

Един файл - `GoDentoKasovAparat.exe` (Windows, 64 бита). Не иска инсталиране и нищо друго до себе си:
`GoDentoKasovAparat.ini` и папката `Logove` програмата си ги прави сама до EXE-то.

## Проверка на файла

`version.json` казва коя е последната версия, линка и SHA-256 на файла. Проверка в Windows:

```
certutil -hashfile GoDentoKasovAparat.exe SHA256
```

Сегашната версия: **2026.12.15.1757**, SHA-256 `ccf007b605e1ded739cea37ef2ef3f37470282f0e82390e991454204e0899f2b`.

## Какво има тук

Само готовото `GoDentoKasovAparat.exe` (последната версия; старите са в историята) и `version.json`. Кодът не е тук.

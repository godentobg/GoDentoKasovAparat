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

Сегашната версия: **2026.12.16.1814**, SHA-256 `4cbeb586cff7006358ed6d162fbc41a2147a794b2c1ee6ead0cac36be25b301d`.

## Какво има тук

Само готовото `GoDentoKasovAparat.exe` (последната версия; старите са в историята) и `version.json`. Кодът не е тук.

# GoDentoKasovAparat

GODENTO - програмата за касовите апарати (GoDentoKasovAparat). Стои на мястото на ECRCommApp: ГОДЕНТО праща командите
към касата през нея (порт 7000 / 7443). Работи с касите Дейзи и Датекс.

## Изтегляне

- **Последната версия:** https://github.com/godentobg/GoDentoKasovAparat/releases/latest/download/GoDentoKasovAparat.exe
- Всички версии: https://github.com/godentobg/GoDentoKasovAparat/releases

Един файл - `GoDentoKasovAparat.exe` (Windows, 64 бита). Не иска инсталиране и нищо друго до себе си:
`GoDentoKasovAparat.ini` и папката `Logove` програмата си ги прави сама до EXE-то.

## Проверка на файла

`version.json` казва коя е последната версия, линка и SHA-256 на файла. Проверка в Windows:

```
certutil -hashfile GoDentoKasovAparat.exe SHA256
```

Сегашната версия: **2026.12.15.1239**, SHA-256 `4bce7de69ba88f935f3fd887ca7c2db343af1c6beaf0171ee43981cfdd5694a8`.

## Какво има тук

Само готовите версии (Releases) и `version.json`. Кодът не е тук.

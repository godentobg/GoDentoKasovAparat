# GoDentoKasovAparat

GODENTO - програмата за касовите апарати (GoDentoKasovAparat). Стои на мястото на ECRCommApp: ГОДЕНТО праща командите
към касата през нея (порт 7000 / 7443). Работи с касите Дейзи и Датекс.

## Изтегляне

- **Последната версия:** https://github.com/godentobg/GoDentoKasovAparat/raw/main/GoDentoKasovAparat.exe
- Определена версия: `https://raw.githubusercontent.com/godentobg/GoDentoKasovAparat/v<версия>/GoDentoKasovAparat.exe`
  (всяка версия е таг - списъкът: https://github.com/godentobg/GoDentoKasovAparat/tags)

Един файл - `GoDentoKasovAparat.exe` (Windows, 64 бита). Не иска инсталиране и нищо друго до себе си:
`GoDentoKasovAparat.ini` и папката `Logove` програмата си ги прави сама до EXE-то.

## Проверка на файла

`version.json` казва коя е последната версия, линка и SHA-256 на файла. Проверка в Windows:

```
certutil -hashfile GoDentoKasovAparat.exe SHA256
```

Сегашната версия: **2026.12.15.1239**, SHA-256 `4bce7de69ba88f935f3fd887ca7c2db343af1c6beaf0171ee43981cfdd5694a8`.

## Какво има тук

Само готовото `GoDentoKasovAparat.exe` (последната версия; старите са в таговете) и `version.json`. Кодът не е тук.

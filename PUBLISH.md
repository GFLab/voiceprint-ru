# Публикация модели GFLab VoicePrint RU

Локальная папка: `D:\DSH\gflab-voiceprint-ru`. Сайт: **gflab.pro**. Аккаунт: **GFLab**.

## 1. Организация и репозиторий

1. GitHub → аккаунт/организация **GFLab** (уже зарегистрирован).
2. **New repository** → имя `voiceprint-ru` → Public.
3. Описание: «Russian speaker embedding model (ECAPA-TDNN, ONNX). Trained on Common Voice 17.0 (ru, CC0). CC BY 4.0. Attribution: GFLab — https://gflab.pro.»
4. Сайт репозитория: `https://gflab.pro`.

## 2. Запушить локальную папку

```powershell
cd D:\DSH\gflab-voiceprint-ru
git remote add origin https://github.com/GFLab/voiceprint-ru.git
git branch -M main
git push -u origin main
```

Репозиторий уже инициализирован, коммиты есть.

## 3. Добавить веса

Модель 30 МБ — кладём в **GitHub Releases**, не в git:

1. **Releases → Draft a new release**, тег `v1.1.0` (уже выпущен с CC BY 4.0).
2. Приложить `ecapa_cv.onnx` (переименовать в `voiceprint-ru-v1.1.0.onnx`), `LICENSE`, `ATTRIBUTION.md`, `NOTICE.md`.
3. В описании: EER 5,43 % (чистые) и 10,12 % («диктофон»), сравнение с TitaNet.
4. Ссылку на релиз добавить в README.

## 4. Проверка перед публикацией

- [ ] в README метрики и ограничения;
- [ ] `LICENSE` (CC BY 4.0) в корне; `ATTRIBUTION.md` с обязательной атрибуцией;
- [ ] `NOTICE.md` с атрибуцией Common Voice;
- [ ] в описании репозитория строка про CC0, CC BY 4.0 и GFLab;
- [ ] релиз с весами и ссылкой из README;
- [ ] домен `gflab.pro` указан в профиле.

## Лицензирование новых релизов

- `v1.0.0` снят с публикации 27.12.2026 (релиз и тег удалены); уже скачанные
  копии сохраняют MIT — отозвать их нельзя.
- `v1.1.0` от 27.12.2026 — единственный актуальный релиз; те же веса под CC BY 4.0:
  `LICENSE`, `ATTRIBUTION.md`, `NOTICE.md` и `voiceprint-ru-v1.1.0.onnx`.
- Для будущих релизов сохранять эту лицензию и обязательную атрибуцию GFLab.

## 5. Плагин

В плагине модель лежит как `models/diarization/ecapa_ru.onnx` (имя файла техническое,
его читает `asr_service.py`). Рядом положить `LICENSE`, `ATTRIBUTION.md` и
`NOTICE.md` из этого репозитория. В описании программы и разделе «О программе»
должна быть строка атрибуции GFLab.

## 6. Что переименовать в будущем

- файл модели в плагине — по желанию, вместе с правкой `ecapa_model` в `asr_service.py`;
- папку `talker-embedding` (код обучения) — не обязательно, это внутренний репозиторий.

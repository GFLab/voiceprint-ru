# Публикация модели GFLab VoicePrint RU

Локальная папка: `D:\DSH\gflab-voiceprint-ru`. Сайт: **gflab.pro**. Аккаунт: **GFLab**.

## 1. Организация и репозиторий

1. GitHub → аккаунт/организация **GFLab** (уже зарегистрирован).
2. **New repository** → имя `voiceprint-ru` → Public.
3. Описание: «Russian speaker embedding model (ECAPA-TDNN, ONNX). Trained on Common Voice 17.0 (ru, CC0). MIT License.»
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

1. **Releases → Draft a new release**, тег `v1.0.0`.
2. Приложить `ecapa_cv.onnx` (переименовать в `voiceprint-ru-v1.0.0.onnx`), `LICENSE`, `NOTICE.md`.
3. В описании: EER 5,43 % (чистые) и 10,12 % («диктофон»), сравнение с TitaNet.
4. Ссылку на релиз добавить в README.

## 4. Проверка перед публикацией

- [ ] в README метрики и ограничения;
- [ ] `LICENSE` (MIT) в корне;
- [ ] `NOTICE.md` с атрибуцией Common Voice;
- [ ] в описании репозитория строка про CC0 и MIT;
- [ ] релиз с весами и ссылкой из README;
- [ ] домен `gflab.pro` указан в профиле.

## 5. Плагин

В плагине модель лежит как `models/diarization/ecapa_ru.onnx` (имя файла техническое,
его читает `asr_service.py`). Рядом положить `LICENSE` и `NOTICE.md` из этого
репозитория — этого достаточно, CC0 не требует ничего сверх.

## 6. Что переименовать в будущем

- файл модели в плагине — по желанию, вместе с правкой `ecapa_model` в `asr_service.py`;
- папку `talker-embedding` (код обучения) — не обязательно, это внутренний репозиторий.

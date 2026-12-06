# Как выложить репозиторий в организацию Glabs

Пока репозиторий живёт локально в `D:\DSH\glabs-ecapa-ru`. Когда модель будет обучена
и появятся веса, публикуем так.

## 1. Создать организацию

1. GitHub → **Settings → Organizations → New organization** → бесплатный план.
2. Ник: `glabs` (или `glabs-soft`, если занято).
3. Аватар, описание, сайт.
4. Репозиторий визитки: `glabs/.github`, файл `profile/README.md`.

## 2. Создать репозиторий

1. В организации: **New repository** → имя `ecapa-ru` → Public.
2. Не добавлять README/LICENSE (они уже есть локально).

## 3. Запушить локальную папку

```powershell
cd D:\DSH\glabs-ecapa-ru
git init
git add .
git commit -m "Карточка модели, лицензия и атрибуция"
git branch -M main
git remote add origin https://github.com/glabs/ecapa-ru.git
git push -u origin main
```

## 4. Добавить веса

Веса весят 9–25 МБ — обычный git подойдёт, но лучше **GitHub Releases**:

1. Откройте **Releases → Draft a new release**, тег `v1.0.0`.
2. Приложите `model.onnx`, `model.onnx.json`, `LICENSE-GOLOS.txt`.
3. Опишите метрики (силуэт, сравнение с TitaNet).
4. В README добавьте ссылку на релиз.

Git LFS не нужен при таком размере, но если появятся чекпойнты — включите.

## 5. Финальная проверка

- [ ] в README указаны метрики и ограничения;
- [ ] `LICENSE-GOLOS.txt` в корне, полный текст;
- [ ] `NOTICE.md` с атрибуцией Golos и SberDevices;
- [ ] в описании репозитория: «Trained on Golos (SberDevices), Sber Public License»;
- [ ] релиз с весами и ссылкой из README;
- [ ] в плагине рядом с моделью лежат те же LICENSE и NOTICE.

## 6. Платный плагин

Код плагина остаётся в приватном репозитории организации. В плагин кладём
`model.onnx`, `LICENSE-GOLOS.txt`, `NOTICE.md`, а в окне «О плагине» — строку
атрибуции со ссылкой на публичный репозиторий. Этого достаточно: получатель весов
автоматически получает предложение лицензии от Сбера (раздел 2(a)(5)).

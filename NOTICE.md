# NOTICE — обязательная атрибуция

## Данные

Модель **TalkerBox ECAPA-RU** обучена на датасете **Golos**.

- Автор данных: **SberDevices** (Sber).
- Источник: https://github.com/sberdevices/golos, зеркало https://www.openslr.org/114/
- Статья: Karpov et al., *Golos: Russian Dataset for Speech Research*, arXiv:2106.10161 (2021).
- Лицензия данных: **Sber Public License** (переработка CC BY-SA 4.0),
  полный текст — в файле [LICENSE-GOLOS.txt](LICENSE-GOLOS.txt).

## Изменения

Исходные аудиозаписи Golos преобразованы в сегменты 1,5–4 секунды, на них обучена
модель ECAPA-TDNN (архитектура и код — TalkerBox). Модель является производным
материалом по отношению к Golos.

## Лицензия модели

Веса модели распространяются под **Sber Public License** (условия атрибуции и
share-alike), как того требует раздел 3(b) лицензии данных. Коммерческое использование
не запрещено.

## Как указать атрибуцию в своём продукте

```
Модель отпечатков голоса: TalkerBox ECAPA-RU.
Обучена на датасете Golos (SberDevices, https://github.com/sberdevices/golos),
лицензия Sber Public License.
Модель: https://github.com/<организация>/ecapa-ru
```

Полный текст лицензии должен прилагаться к любому распространению весов.

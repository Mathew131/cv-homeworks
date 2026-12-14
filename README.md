# Домашние задания по компьютерному зрению

| Ноутбук с результатами | Тема |
| --- | --- |
| [HW1](HW1_Representations/homework.ipynb) | Визуальные представления и перенос обучения |
| [HW2](HW2_Detection_Segmentation/homework.ipynb) | Детекция и сегментация, анализ ошибок двух этапов |
| [HW3](HW3_Video/homework.ipynb) | Временная информация в распознавании действий |
| [HW4](HW4_VLM/homework.ipynb) | Адаптация визуально-языковой модели |

В каждой папке лежат условие задания (`assignment.docx`), ноутбук с решением, загрузчик данных (`data.py`) и список зависимостей. В каталогах `artifacts_hw*` сохранены графики, метрики и параметры экспериментов.

## Запуск

Выполни команды из папки выбранного задания. Для локального запуска использовался Python 3.12.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install torch torchvision jupyterlab scikit-learn -r requirements.txt
python -m jupyter lab homework.ipynb
```

Данные загружаются из ноутбука. Для обучения моделей рекомендуется GPU.

## Сохранённые веса и тензоры

Файлы `.pt` собраны по заданиям в [релизе v1.0](https://github.com/Mathew131/cv-homeworks/releases/tag/v1.0). Чтобы восстановить их, распакуй архив выбранного задания в корне репозитория с сохранением структуры папок.

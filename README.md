# МАМО: прогноз продаж на зиму

Шакиров Т.А. и Марков С.И., ТюмГУ

Прогнозируем продажи 1 656 товаров на декабрь 2021, январь и февраль 2022. В прогнозе смешиваем сезонную регрессию, KNN, последний месяц и среднее за год.

Результат: WAPE на четырёх исторических окнах - **0,26129**, у лучшего бейзлайна - **0,35478**. Kaggle Public - **0,33157**.

[Ноутбук](solution.ipynb) · [Отчёт с графиками и метриками](REPORT.md)

## Запуск с нуля

Понадобится Python 3.12. Расчёт идёт на CPU.

```bash
git clone https://github.com/rixittt/MAMO.git
cd MAMO
```

Положите исходные файлы [со вкладки Data на Kaggle](https://www.kaggle.com/competitions/utmn-sku-sales-forecast-2026/data) в папку `data` рядом с ноутбуком:

- `data/train.csv` - история продаж
- `data/test.csv` - список товаров и месяцев для прогноза

### Linux и macOS

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
MPLBACKEND=Agg .venv/bin/python -m IPython -c "%run solution.ipynb"
```

На Ubuntu для создания окружения нужен пакет `python3.12-venv`. После установки зависимостей для самого расчёта интернет не нужен.

### Windows (PowerShell)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:MPLBACKEND = "Agg"
.\.venv\Scripts\python.exe -m IPython -c "%run solution.ipynb"
Remove-Item Env:MPLBACKEND
```

### Если хочется посмотреть графики

Откройте `solution.ipynb` в VS Code с расширением Jupyter, выберите ядро из `.venv` и нажмите **Run All**. Графики и примеры по отдельным товарам появятся после запуска на своих данных.

В Kaggle можно импортировать тот же ноутбук, подключить папку с двумя CSV через **Add Input** и нажать **Run All**.

## Что получится

- `submission.csv` в папке проекта (на Kaggle - в `/kaggle/working/`)
- 4 968 строк с прогнозами, столбцы `id` и `prediction`, порядок как в `test.csv`
- В разделе 8 ноутбука WAPE ансамбля около **0,26129**, средняя из четырёх медиан MASE - **0,72256**

Данные и посылку оставляем локально. Ноутбук создаёт файл для отправки на Kaggle.

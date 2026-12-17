# МАМО, прогноз продаж

Шакиров Т.А. и Марков С.И., ТюмГУ

Прогнозируем продажи 1 656 товаров на декабрь 2021, январь и февраль 2022. В итоговой модели соединили сезонную регрессию, ближайших соседей, последний месяц и среднее за год.

[Ноутбук](solution.ipynb) · [Отчет](REPORT.md)

## Как запустить

Нужны Python 3.12 и два файла со [вкладки Data на Kaggle](https://www.kaggle.com/competitions/utmn-sku-sales-forecast-2026/data).

```bash
git clone https://github.com/rixittt/MAMO.git
cd MAMO
```

В папку `data` положите `train.csv` и `test.csv`. Дальше запускайте из папки проекта.

**macOS**

Если терминал пишет `command not found: python3.12`, сначала установите Python через [Homebrew](https://formulae.brew.sh/formula/python@3.12). Команды ниже выполняйте в папке `MAMO`.

```bash
brew install python@3.12
"$(brew --prefix python@3.12)/bin/python3.12" -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
MPLBACKEND=Agg .venv/bin/python -m IPython -c "%run solution.ipynb"
```

**Linux**

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
MPLBACKEND=Agg .venv/bin/python -m IPython -c "%run solution.ipynb"
```

**Windows, PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:MPLBACKEND = "Agg"
.\.venv\Scripts\python.exe -m IPython -c "%run solution.ipynb"
Remove-Item Env:MPLBACKEND
```

Установка Python, создание окружения и установка зависимостей нужны один раз. Потом достаточно повторить команду запуска. Если хотите посмотреть все графики, откройте ноутбук в VS Code, выберите ядро из `.venv` и нажмите **Run All**. В Kaggle достаточно подключить оба CSV через **Add Input** и запустить ячейки.

## Как проверить результат

В папке проекта появится `submission.csv`: столбцы `id` и `prediction`, 4 968 прогнозов в порядке `test.csv`. В разделе 8 ноутбука WAPE должен быть около 0,26129. Средняя из четырех медиан MASE - 0,72256, Kaggle Public - 0,33157.

Проверили запуск в чистом Linux-окружении на CPU. Установка зависимостей и расчет заняли вместе около 2 минут 29 секунд. CSV с исходными данными и посылку держим локально.

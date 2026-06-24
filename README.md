# AAPL Time Series Forecasting

- [RU](#ru)
- [EN](#en)

---

## RU

### Навигация

- [Описание проекта](#описание-проекта)
- [Стек](#стек)
- [Структура](#структура)
- [Данные](#данные)
- [Что делает ноутбук](#что-делает-ноутбук)
- [Как запустить](#как-запустить)
- [Результат](#результат)
- [Ограничения](#ограничения)

### Описание проекта

Этот проект посвящен прогнозированию временного ряда акций Apple (`AAPL`) с использованием нейросетевого подхода на основе `TensorFlow/Keras`.

В ноутбуке рассматривается полный базовый пайплайн:

- загрузка и первичный анализ данных;
- предобработка временного ряда;
- разбиение на обучающую, валидационную и тестовую выборки;
- подготовка последовательностей для модели;
- обучение модели для прогнозирования будущих значений;
- визуальная оценка результатов.

Проект оформлен как учебное исследование по теме time series forecasting в машинном обучении.

### Стек

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Statsmodels
- TensorFlow / Keras

### Структура

```text
.
├── aapl_timeseries_forecasting.ipynb
├── AAPL.csv
├── requirements.txt
└── README.md
```

### Данные

В проекте используется исторический датасет `AAPL.csv` со следующими колонками:

- `Date`
- `Open`
- `High`
- `Low`
- `Close`
- `Adj Close`
- `Volume`

Период данных в текущем файле: примерно с января 2014 года по март 2024 года.

### Что делает ноутбук

Ноутбук включает следующие этапы:

1. Загрузка и просмотр данных.
2. Преобразование столбца даты и установка временного индекса.
3. Анализ временного ряда и базовая подготовка признаков.
4. Масштабирование данных.
5. Формирование окон последовательностей для обучения модели.
6. Обучение нейросетевой модели на временном ряде.
7. Построение графиков обучения и сравнение прогноза с реальными значениями.

### Как запустить

1. Клонировать репозиторий:

```bash
git clone https://github.com/himynameisartem/AAPL_timeseries_forecasting.git
cd APPL-timeseries_forecating
```

2. Установить зависимости:

```bash
pip install -r requirements.txt
```

3. Открыть Jupyter Notebook:

```bash
jupyter notebook
```

4. Запустить ноутбук и выполнить ячейки последовательно.

### Результат

Проект показывает базовый пример применения глубокого обучения к задаче прогнозирования финансового временного ряда. Основной результат представлен в виде:

- графиков обучения модели;
- визуального сравнения прогноза и реальных значений;
- вспомогательных функций для анализа качества предсказания.

---

## EN

### Navigation

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [What the Notebook Does](#what-the-notebook-does)
- [How to Run](#how-to-run)
- [Results](#results)
- [Limitations](#limitations)

### Project Overview

This project focuses on forecasting Apple (`AAPL`) stock time series data using a neural-network-based approach built with `TensorFlow/Keras`.

The notebook covers a complete baseline workflow:

- loading and exploring the dataset;
- preprocessing the time series;
- splitting data into train, validation, and test sets;
- preparing sequential windows for the model;
- training a forecasting model;
- visually evaluating the predictions.

This repository is intended as an educational machine learning project in time series forecasting.

### Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Statsmodels
- TensorFlow / Keras

### Repository Structure

```text
.
├── aapl_timeseries_forecasting.ipynb
├── AAPL.csv
├── requirements.txt
└── README.md
```

### Dataset

The project uses a historical `AAPL.csv` dataset with the following columns:

- `Date`
- `Open`
- `High`
- `Low`
- `Close`
- `Adj Close`
- `Volume`

The current dataset spans approximately from January 2014 to March 2024.

### What the Notebook Does

The notebook includes the following steps:

1. Loading and inspecting the data.
2. Converting the date column and setting a time index.
3. Performing basic time series analysis and preprocessing.
4. Scaling the data.
5. Building sliding windows / sequences for training.
6. Training a neural model on the time series.
7. Plotting learning curves and comparing predictions with actual values.

### How to Run

1. Clone the repository:

```bash
git clone https://github.com/himynameisartem/AAPL_timeseries_forecasting.git
cd APPL-timeseries_forecating
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the notebook and run the cells in order.

### Results

This project demonstrates a baseline example of applying deep learning to financial time series forecasting. The main outcomes are presented through:

- training history plots;
- visual comparison of predictions and ground truth values;
- helper functions for analyzing prediction behavior.

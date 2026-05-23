# Какой способ оплаты выгоднее для Olist

Аналитический проект на данных бразильского маркетплейса Olist (~100 тыс. заказов, 2016–2018).

## Цель

Определить, какой способ оплаты выгоднее для площадки

## Что сделано

- Сравнил credit_card и boleto по среднему чеку и возвратам
- Проверил значимость (t-test, z-test)
- Посчитал продуктовые метрики: MAU, GMV, AOV, retention
- Нашёл категории с высокими возвратами

## Стек

Python, Pandas, Matplotlib, SciPy, Statsmodels

## Данные

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

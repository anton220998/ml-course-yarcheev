# Module 2 — House Prices: регрессия

**Датасет:** [House Prices - Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)
**Задача:** регрессия (предсказание `SalePrice`)
**Дата обучения:** 15.12.2026

## Результаты

| Модель | RMSE (log) | R² | RMSE ($) |
|--------|-----------|-----|---------|
| Linear Regression | 0.1256 | 0.8936 | $22 787 |
| Ridge (alpha=1.0) | 0.1251 | 0.8945 | $22 717 |
| **Lasso (alpha=0.0005)** | **0.1222** | **0.8993** | **$22 008** |
| ElasticNet (alpha=0.001, l1_ratio=0.5) | 0.1223 | 0.8991 | $21 982 |

**Лучшая модель:** Lasso - R² = **0.8993**, RMSE = **$22 008**.
**Lasso обнулил** 44 признака из 220 - осталось 176 значимых.

## Структура

- `notebook2.ipynb` - полный отчёт (14 разделов)
- `Data/` - данные (`train.csv`, `test.csv`, `house_prices_info.md`)
- `Models/` - 4 модели + scaler + feature_cols.json + metrics.json
- `requirements.txt` — зависимости

## Как запустить

```bash
pip install -r requirements.txt
jupyter notebook

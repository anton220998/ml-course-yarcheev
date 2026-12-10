# Module 3 - Customer Churn: Ансамблевые методы

**Датасет:** Telco Customer Churn
**Задача:** бинарная классификация (Churn: Yes / No)
**Дата обучения:** 15.12.2026

## Результаты

| Модель | ROC-AUC | Время обучения |
|--------|---------|----------------|
| Random Forest | 0.8383 | 0.357 сек |
| XGBoost | 0.8316 | 0.334 сек |
| LightGBM | 0.8385 | 0.168 сек |
| CatBoost | 0.8381 | 0.685 сек |
| **LightGBM + Optuna** | **0.8460** | 21 сек (тюнинг) |

**Лучшая модель:** LightGBM + Optuna (ROC-AUC = **0.8460**, Recall = **0.7995**)

**Прирост от Optuna:** +0.76 п.п. ROC-AUC на тесте, +1.05 п.п. на CV.

## Структура

- `notebook3.ipynb` - полный отчёт (14 разделов)
- `Data/` - датасет (`WA_Fn-UseC_-Telco-Customer-Churn.csv`) + `churn_info.md`
- `Models/` - 5 моделей, кодировщики, метрики
- `requirements.txt` - зависимости

## Как запустить

```bash
pip install -r requirements.txt
jupyter notebook

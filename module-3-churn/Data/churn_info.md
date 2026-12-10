\*\*Источник:\*\* https://www.kaggle.com/datasets/blastchar/telco-customer-churn



\*\*Имя файла в репозитории:\*\* `WA\_Fn-UseC\_-Telco-Customer-Churn.csv`



\*\*Структура:\*\*

\- Всего примеров: \*\*7043\*\*

\- Признаков: \*\*19\*\* (+ `customerID` + целевая `Churn`)

\- Числовых признаков: \*\*3\*\* (`SeniorCitizen`, `tenure`, `MonthlyCharges`)

\- Категориальных признаков: \*\*16\*\*



\*\*Тип задачи:\*\* бинарная классификация (Churn: Yes / No)



\*\*Описание ключевых столбцов:\*\*



| Столбец | Тип | Описание | Пропуски |

|---------|-----|----------|----------|

| customerID | object | Уникальный ID клиента | 0% |

| gender | object | Пол (Male / Female) | 0% |

| SeniorCitizen | int (0/1) | Пенсионер (1 = да) | 0% |

| Partner | object | Есть партнёр (Yes / No) | 0% |

| Dependents | object | Есть иждивенцы (Yes / No) | 0% |

| tenure | int | Месяцев с компанией (0–72) | 0% |

| PhoneService | object | Телефонная связь | 0% |

| MultipleLines | object | Несколько линий | 0% |

| InternetService | object | Тип интернета (DSL / Fiber / No) | 0% |

| OnlineSecurity | object | Онлайн-безопасность | 0% |

| OnlineBackup | object | Онлайн-бэкап | 0% |

| DeviceProtection | object | Защита устройства | 0% |

| TechSupport | object | Техподдержка | 0% |

| StreamingTV | object | Стриминг ТВ | 0% |

| StreamingMovies | object | Стриминг фильмов | 0% |

| Contract | object | Тип контракта (Month-to-month / 1 year / 2 year) | 0% |

| PaperlessBilling | object | Бумажный счёт (Yes / No) | 0% |

| PaymentMethod | object | Способ оплаты | 0% |

| MonthlyCharges | float | Ежемесячная плата ($) | 0% |

| TotalCharges | object | Общая сумма ($)  \*\*строковый тип, 11 пробелов\*\* | 0% → \~0.16% после `to\_numeric` |

| Churn | object | \*\*Целевая:\*\* ушёл (Yes) / остался (No) | 0% |



\*\*Распределение классов:\*\*

\- No (остался): \*\*5174\*\* (73.46%)

\- Yes (ушёл): \*\*1869\*\* (26.54%)



\*\*Дисбаланс:\*\* \~\*\*2.77 : 1\*\* в пользу класса `No`. Умеренный дисбаланс — Accuracy будет обманчива (модель «всегда No» даст 73.5%). Используем \*\*ROC-AUC\*\* как основную метрику + `class\_weight='balanced'` в моделях.



\*\*Важно про пропуски:\*\* в исходном CSV `TotalCharges`  строковый тип с \*\*11 пробелами\*\* (`" "`), поэтому `df.isnull().sum()` показывает \*\*0 пропусков\*\*. Реальные `NaN` появятся только после конвертации `pd.to\_numeric(errors='coerce')` в разделе 5  это \*\*11 значений (\~0.16%)\*\*, заполним медианой.



\*\*Файл данных в репозитории:\*\* `module-3-churn/Data/churn\_info.md`


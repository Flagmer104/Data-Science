# Data Science: аналіз і прогноз IMDb-рейтингу Netflix

Проєкт з очищення даних, розвідувального аналізу (EDA) і машинного навчання на датасеті [Netflix IMDB Scores](https://www.kaggle.com/datasets/thedevastator/netflix-imdb-scores) (Kaggle). Мета: прибрати пропуски й повтори, порахувати, скільки записів без пропусків, і навчити моделі прогнозувати `imdb_score`.

## Стек
Python, pandas, NumPy, Matplotlib, scikit-learn, Jupyter.

## Структура
- `analysis.ipynb` — повний код із виводом (очищення, таблиці, графіки, моделі).
- `data/netflix_titles.csv` — вихідні дані з Kaggle; `data/netflix_clean.csv` — очищені.
- `reports/*.csv` — усі таблиці; `reports/figures/*.png` — графіки.
- `requirements.txt` — залежності.

## Запуск
```bash
python -m venv .venv
.venv/Scripts/activate        # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

## Результати

### Очищення
| | до | після |
|---|---|---|
| рядків | 5 283 | 5 263 |
| пропусків (клітинок) | 2 306 | 0 |
| повторів `id` | 0 | 0 |

Пропуски: `age_certification` 2 285 (43,25%), `imdb_votes` 16, `description` 5. Повторів не виявлено (повні рядки, `id`, `imdb_id`, `title + рік + тип`). Рядки без `description`/`imdb_votes` видалено, пропущену вікову категорію заповнено `Unknown`, щоб не втратити 43% даних.

### Скільки записів без пропусків (до очищення)
| тип | усього | без пропусків | частка |
|---|---|---|---|
| MOVIE | 3 407 | 1 318 | 38,7% |
| SHOW | 1 876 | 1 669 | 89,0% |
| **Разом** | **5 283** | **2 987** | **56,5%** |

### Типи (після очищення)
| тип | кількість | середній рейтинг | середня тривалість, хв |
|---|---|---|---|
| MOVIE | 3 388 | 6,27 | 101,8 |
| SHOW | 1 875 | 7,02 | 38,6 |

### Моделі (80/20, `random_state=42`)
| модель | R² | MAE | RMSE |
|---|---|---|---|
| Baseline (середнє) | −0,003 | 0,889 | 1,146 |
| Linear Regression | 0,184 | 0,790 | 1,034 |
| Random Forest | 0,179 | 0,783 | 1,037 |
| **Gradient Boosting** | **0,239** | **0,760** | **0,998** |

Найважливіші ознаки: кількість голосів (log), тривалість, рік випуску. Помірний R² пояснюється відсутністю ознак змісту (жанр, актори).

![EDA](reports/figures/eda.png)
![Моделі](reports/figures/model.png)

Повні висновки — у кінці `analysis.ipynb`.

# PA-S1: Продуктовая аналитика RetailRocket

## Описание проекта
Анализ поведения пользователей e-commerce платформы RetailRocket для улучшения конверсии и удержания.

## Датасет
RetailRocket E-commerce Dataset (Kaggle). Содержит события (view, addtocart, transaction), свойства товаров и дерево категорий.

## Структура проекта
- `data/` - исходные CSV файлы
- `README.md`, `requirements.txt`, `.gitignore`

## Как запустить
1. `git clone https://github.com/seesoshi/product-analysis.git`
2. `pip install -r requirements.txt`
3. Поместите CSV-файлы в папку `data/`
4. Откройте `jupyter notebook pas1.ipynb`

## Результаты
- Воронка: основная утечка на шаге view → addtocart; чекаут (addtocart → transaction) работает относительно хорошо.
- Когортный retention: W1 = 3.5%, W4 = 1.0% — устойчивого ядра лояльных пользователей нет.
- 30-дневный Churn Rate = 96.9% (порог риска 80% превышен существенно).
- LTV/CAC = 0.56 при допущении CAC = 3.0 — модель неустойчива, нужна оптимизация привлечения или рост повторных покупок.

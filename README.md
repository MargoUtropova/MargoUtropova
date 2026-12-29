# Марго Утропова

### Data & HR Operations Analyst

**PostgreSQL, Clickhouse · Python · Product Analytics · Статистика · Визуализация: Power BI, Tableau · Airflow**

Аналитик данных с бэкграундом в HR-операциях и администрировании (5+ лет, штат 1500+ сотрудников). Оптимизирую процессы работы с данными, проектирую ETL-пайплайны, считаю метрики и собираю дашборды в BI.

---

## Проекты
### 📊 HR Recruitment Funnel & SLA Analytics (Airflow + ClickHouse + Tableau)
Сквозной ETL-пайплайн и BI-дашборд для автоматизации отчётности рекрутинга: контроля воронки найма, соблюдения сроков закрытия вакансий (SLA), анализа причин отказов и эффективности каналов привлечения.

* **Стек:** `Python` (`pandas`, `environs`), `Apache Airflow`, `ClickHouse` (`ReplacingMergeTree`, SQL), `Tableau Public`, `Git`
* **Что сделано:**
  * Реализован модульный DAG в **Apache Airflow** для автоматической очистки «грязных» логов ATS (нормализация каналов, приведение смешанных форматов дат) и загрузки в DWH.
  * Спроектированы таблицы в **ClickHouse** с дедупликацией событий через `ReplacingMergeTree(updated_at)` и построена витрина воронки/SLA с помощью оконных функций и встроенных Data Quality проверок.
  * Разработан интерактивный дашборд в **Tableau Public** с ключевыми метриками (`Time-to-Fill`, конверсии по этапам, доля просрочки SLA по отделам, анализ потерь по Парето).
* **Ссылки:** [Код и документация на GitHub](https://github.com/MargoUtropova/hr-recruitment-etl-analytics) | [Интерактивный дашборд в Tableau Public](https://public.tableau.com/app/profile/margo.utro/viz/HR-Analytics_project/SLA_1?publish=yes)


### 📊 Cohort & RFM Analysis
**PostgreSQL · SQL · Cohort Analysis · RFM · LTV**

Анализ поведения клиентов аптечной сети.

- когортный анализ и retention
- LTV, ARPU, ARPPU
- RFM-сегментация
- анализ ценности клиентских сегментов

**[Папка проекта](https://github.com/MargoUtropova/product_analitics_portfolio/tree/master/Cohort_RFM)**

---

### 🤖 Credit Card Reminder Bot
**Python · Aiogram · Telegram API · FSM**

Telegram-бот, разработанный по техническому заданию заказчика.

Основной фокус проекта:

- перевод требований заказчика в функциональность
- итеративная разработка
- доработка функций по обратной связи
- проектирование пользовательских сценариев
- улучшение пользовательского пути
- обработка различных пользовательских сценариев и ошибок

**[Папка проекта](https://github.com/MargoUtropova/credit_bot)**

---

### 📉 Telecom Churn Analysis
**Python · Pandas · Статистика · Сегментация**

Исследование факторов, связанных с оттоком клиентов телеком-компании.

- EDA и анализ поведения клиентов
- сегментация
- исследование churn
- проверка гипотез
- формулирование рекомендаций

**[Папка проекта](https://github.com/MargoUtropova/product_analitics_portfolio/tree/master/telecom)**

---

## Навыки

**Аналитика:**  
Cohort Analysis · Retention · RFM · LTV · ARPU · ARPPU · Churn · Сегментация 

**SQL:**  
PostgreSQL · ClickHouse · CTE · JOIN · Window Functions · Subqueries

**Python:**  
Pandas · NumPy · Matplotlib · Seaborn · Jupyter · Asyncio · Environs

**Визуализация:**  
Tableau · Power BI · Excel · Python

**Разработка и ETL:**  
 Apache Airflow · Git · Aiogram · Telegram Bot API

---

## Контакты
 **Telegram:** [https://t.me/MargoUtro](https://t.me/MargoUtro)
 
 **Email:** utro.margo@gmail.com

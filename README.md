# Мои проекты по анализу данных

Здесь я собираю пет-проекты и учебные исследования. Ссылки на данные собраны в таблицах, полные библиографические записи приведены в конце страницы.

[Telegram @llllebror](https://t.me/llllebror) · [podenisov@isras.ru](mailto:podenisov@isras.ru)

## Покупки, клиенты и доставка

| Проект | Что получилось | Данные |
|---|---|---|
| **[Повторные визиты в интернет-магазин](https://github.com/dudandud300/retail-rocket-analytics)**<br>SQL · DuckDB · R | Из 64 240 посетителей, впервые замеченных в конце мая, 7,19% вернулись с 1 по 18 июня. Показал, как неполные месяцы влияют на сравнение когорт. | [Retail Rocket](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset) |
| **[Кому из клиентов банка позвонить в первую очередь?](https://github.com/dudandud300/bank-customer-analytics)**<br>R · CatBoost · SHAP | Модель выделила 20% клиентов с наибольшей вероятностью отклика. В этой группе на предложение банка откликнулись 35%. Отдельно проверил, как меняется прогноз без данных о длительности звонка. | [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) |
| **[Какие заказы чаще отправляют с опозданием?](https://github.com/dudandud300/supply-chain-analytics)**<br>Python · DuckDB · SHAP | У Standard Class самая низкая доля задержек среди четырех классов доставки. Из-за большого числа заказов на него приходится 41,6% всех поздних отправок. | [DataCo](https://data.mendeley.com/datasets/8gx2fvg2k6/5) |
| **[Можно ли объяснить всплеск продаж чая погодой?](https://github.com/dudandud300/consumer-demand-analysis)**<br>R · CausalImpact · GEE | За три дня число покупок чая в кофейне превысило прогноз на 19%. Разобрал, почему по одному ряду продаж нельзя выделить влияние погоды. | [Coffee Shop Sales](https://www.kaggle.com/datasets/divu2001/coffee-shop-sales-analysis) · [РМЭЗ НИУ ВШЭ](https://www.hse.ru/rlms/spss) |

## Работа, доходы и здоровье

| Проект | Что получилось | Данные |
|---|---|---|
| **[Сколько рабочих мест стоит за одним объявлением о найме?](https://github.com/dudandud300/russian-labor-market)**<br>PostgreSQL · Excel | В среднем 3,6. В 506 852 объявлениях работодатели указали 1 826 754 рабочих места. Больше всего объявлений в здравоохранении, а рабочих мест в строительстве. | [Работа в России](https://trudvsem.ru/opendata) |
| **[Зарплатная премия за высшее образование после колледжа](https://github.com/dudandud300/education-wage-premium)**<br>Python · statsmodels | В группе 30-35 лет выпускники с высшим образованием зарабатывали в среднем на 21,8% больше с учетом других факторов. В группе 24-25 лет статистически значимого разрыва не обнаружил. | [РМЭЗ НИУ ВШЭ](https://www.hse.ru/rlms/spss) |
| **[Калькулятор распределения доходов в 85 регионах](https://github.com/dudandud300/regional-income-distribution)**<br>Excel | Собрал в Excel калькулятор, который оценивает долю жителей с доходом выше заданного порога. Регион и число прожиточных минимумов можно менять. | [Росстат](https://rosstat.gov.ru/) |
| **[Продолжительность здоровой жизни в Тверской области](https://github.com/dudandud300/population-health-and-mortality)**<br>Python · R | Рассчитал ожидаемое число лет в хорошем здоровье с 15 лет. С 2019 по 2022 год у мужчин оно сократилось на 1,63 года, у женщин на 0,10 года. | [РосБРиС](https://www.nes.ru/research-main/research-centers/demogr/demogr-fermort-data) · [Росстат](https://rosstat.gov.ru/) |
| **[Два исследования по данным WVS и ВОЗ](https://github.com/dudandud300/applied-econometrics)**<br>Python · linearmodels | Проверил, как связь числа детей с удовлетворенностью жизнью зависит от финансового положения семьи. В отдельной работе сопоставил потребление алкоголя и продолжительность жизни по странам. | [WVS, волна 5](https://www.worldvaluessurvey.org/WVSDocumentationWV5.jsp) · [Life Expectancy (WHO)](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who) |

## Другие проекты

| Проект | Что получилось | Данные |
|---|---|---|
| **[Что можно предсказать до первого хода в шахматах?](https://github.com/dudandud300/chess-game-prediction)**<br>Python · scikit-learn | По рейтингам игроков и параметрам игры модель верно определила исход 63% партий на тестовой выборке. При прогнозе длины партии средняя абсолютная ошибка составила 25 ходов. | [Lichess on Kaggle](https://www.kaggle.com/datasets/datasnaek/chess) |
| **[От одной таблицы к базе данных оператора связи](https://github.com/dudandud300/relational-database-design)**<br>PostgreSQL · DuckDB · R | Разделил данные 7 043 абонентов на связанные таблицы клиентов и услуг. Отдельно спроектировал базы для отзывов о товарах и опросов ВЦИОМ. | [Telco Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) · [Отзывы о товарах](https://www.kaggle.com/datasets/mexwell/womens-e-commerce-clothing-reviews) · [ВЦИОМ 2024](https://wciom.ru/analytical-reviews/analiticheskii-obzor/schaste-v-rossii-monitoring-20112024) · [ВЦИОМ 2025](https://wciom.ru/analytical-reviews/analiticheskii-obzor/schaste-v-rossii-monitoring-16042025) |

<details>
<summary>Источники данных и цитирование</summary>

**РМЭЗ НИУ ВШЭ**

«Российский мониторинг экономического положения и здоровья населения НИУ ВШЭ (RLMS HSE)», проводимый Национальным исследовательским университетом "Высшая школа экономики" и ООО «Демоскоп» при участии Института социологии Федерального научно-исследовательского социологического центра РАН. (Сайт обследования RLMS HSE: [http://www.hse.ru/rlms](http://www.hse.ru/rlms))».

[Данные обследования](https://www.hse.ru/rlms/spss) · [Правила цитирования](https://www.hse.ru/rlms/reference)

**РосБРиС**

[Российская база данных по рождаемости и смертности](https://www.nes.ru/demogr-fermort-data). Центр демографических исследований Российской экономической школы, Москва, Россия.

Исходные файлы доступны у [Центра демографических исследований РЭШ](https://www.nes.ru/research-main/research-centers/demogr/demogr-fermort-data). [Условия использования](https://www.nes.ru/research-main/research-centers/demogr/demogr-fermort-agreement).

**World Values Survey, волна 5**

Inglehart, R., C. Haerpfer, A. Moreno, C. Welzel, K. Kizilova, J. Diez-Medrano, M. Lagos, P. Norris, E. Ponarin & B. Puranen et al. (eds.). 2018. *World Values Survey: Round Five - Country-Pooled Datafile*. Madrid, Spain & Vienna, Austria: JD Systems Institute & WVSA Secretariat. DOI [10.14281/18241.7](https://doi.org/10.14281/18241.7).

Для анализа использована учебная выборка. Оригинальные файлы и документацию можно получить на [странице пятой волны WVS](https://www.worldvaluessurvey.org/WVSDocumentationWV5.jsp).

**Bank Marketing**

Moro, S., Rita, P., & Cortez, P. (2014). [Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing). UCI Machine Learning Repository. DOI [10.24432/C5K306](https://doi.org/10.24432/C5K306). Лицензия исходного набора [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Это вероятный первоисточник учебного набора. В учебной версии 11 дополнительных полей, часть категорий перекодирована.

**DataCo**

Constante, F., Silva, F., & Pereira, A. (2019). [DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS](https://data.mendeley.com/datasets/8gx2fvg2k6/5). Mendeley Data, версия 5. DOI [10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5). Лицензия исходного набора [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

В работе использована учебная база. Я сгруппировал данные по заказам, рассчитал задержки отправки и подготовил сводные таблицы.

**Другие источники**

- [Росстат](https://rosstat.gov.ru/). Распределение населения по уровню среднедушевых доходов и величина прожиточного минимума по регионам России за 2023 год.
- [Росстат](https://rosstat.gov.ru/). Выборочное наблюдение состояния здоровья населения, 2019 и 2022 годы. Использованы анкеты для населения в возрасте от 15 лет.
- Роструд. [Открытые данные портала «Работа в России»](https://trudvsem.ru/opendata). Вакансии всех регионов России, срез на 30 сентября 2026 года.
- Retailrocket. [Retailrocket recommender system dataset](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset). Kaggle. В работе использована учебная база DuckDB с дополнительными таблицами.
- divu2001. [Coffee Shop Sales Analysis](https://www.kaggle.com/datasets/divu2001/coffee-shop-sales-analysis). Kaggle. В задании этот набор указан как прототип данных о продажах, а РМЭЗ НИУ ВШЭ как прототип панели домохозяйств.
- kumarajarshi. [Life Expectancy (WHO)](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who). Kaggle. Данные по странам за 2000-2015 годы.
- datasnaek. [Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess). Kaggle.
- BlastChar. [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Kaggle. Пример данных IBM.
- mexwell. [Women’s E-Commerce Clothing Reviews](https://www.kaggle.com/datasets/mexwell/womens-e-commerce-clothing-reviews). Kaggle. Пример данных для схемы базы отзывов.
- ВЦИОМ. «Счастье в России: мониторинг». Материалы от [20 ноября 2024 года](https://wciom.ru/analytical-reviews/analiticheskii-obzor/schaste-v-rossii-monitoring-20112024) и [16 апреля 2025 года](https://wciom.ru/analytical-reviews/analiticheskii-obzor/schaste-v-rossii-monitoring-16042025).

</details>

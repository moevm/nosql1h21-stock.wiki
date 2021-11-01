## Модель данных NoSQL
![](https://github.com/moevm/nosql1h21-stock/blob/main/diagrams/er%20diagram/er_diagram2.png)

## Описание назначений коллекций, типов данных и сущностей

БД содержит 1 коллекцию "сompanies"

Коллекция **сompanies** содержит объекты, которые имеют указанную ниже структуру
* _id - уникальный идентификатор документа в коллекции
* symbol - тикер акции компании на бирже
* short name - краткое название компании
* long name - полное название компании
* summary - описание компании
* industry - индустрия, к которой относится компания
* sector - сектор (подкатегория для индустрии), к которой относится компания
* staff - объект хранящий информацию о сотрудниках компании
	* employees - количество сотрудников в компании
	* companyofficers - массив объектов companyofficer
		* companyofficer - руководитель компании (топ-менеджер)
			* name - имя 
			* age  - возраст
			* title - должность
			* year born - год рождения
			* total pay - заработная плата за год
* locate - объект хранящий информацию о месте расположении компании
	* address - адрес
	* city	- город
	* state - штат или регион
	* country - страна
* contacts - объект хранящий информацию о контактах компании
	* phone - телефон компании
	* website - ссылка на сайт компании
* financial data - объект хранящий информацию о финансовых данных компании
	* total cash - общая сумма денежных средств на счетах компании
	* total cash per share - общая сумма денежных средств на акцию
	* ebitda - EBITDA (Earnings before interest, taxes, depreciation and amortization)
	* total debt - совокупный долг компании 
	* quick ratio -коэффициент быстрой ликвидности 
	* current ratio - коэффициент текущей ликвидности
	* total revenue - общий доход
	* revenue per share- общий доход на акцию
	* debt to equity - мультипликатор D/E (Debt to Equity ratio) 
	* roa - Return on Assets, ROA - рентабельность активов
	* roe - Return on Equity, ROE - рентабельность собственного капитала
* earnings
	* yearly - массив данных доходов за последние 4 года
		* date - указанный год
		* revenue - выручка за год
		* earnings - прибыль за год
	* quarterly - массив данных доходов за последние 4 квартала
		* date - указанный год и квартал
		* revenue - выручка за квартал
		* earnings - прибыль за квартал
	* financial currency - валюта в которой указаны доходы

## Оценка объема

#### Объем для одного объекта массива companyofficers
* name - string - 20 символов, 20 байт
* age  - int - 4 байта
* title - string - 30 символов, 30 байт
* year born - int - 4 байта
* total pay - int - 4 байта

V(companyofficer) = 62 байта

#### Объем для одного объекта staff
* employees - int - 4 байта
* companyofficers - массив (приблизительно 10 объектов), 10 * V(companyofficer) = 620 байт

V(staff) = 624 байта

#### Объем для одного объекта locate
* address - string - 30 символов, 30 байт
* city	- string - 20 символов, 20 байт
* state - string - 2 символа, 2 байт
* country - string - 10 символов, 10 байт

V(locate) = 52 байта

#### Объем для одного объекта contacts
* phone - string - 12 символов, 12 байт
* website - string - 25 символов, 25 байт

V(contacts) = 27 байт

#### Объем для одного объекта financial data
* total cash - double - 8 байта
* total cash per share - double - 8 байта
* ebitda - double - 8 байта
* total debt - double - 8 байта
* quick ratio - double - 8 байта
* current ratio - double - 8 байта 
* total revenue - double - 8 байта
* revenue per share - double - 8 байта
* debt to equity - double - 8 байта
* roa - Return on Assets, ROA - double - 8 байта
* roe - Return on Equity, ROE - double - 8 байта
* financial currency - string - 3 символа, 3 байт

V(financial data) = 91 байт

#### Объем для одного объекта year
* date - string - 4 символа, 4 байта
* revenue - выручка - int - 4 байта
* earnings - прибыль - int - 4 байта
V(year) = 12 байт

#### Объем для одного объекта quarter
* date - string - 6 символов, 6 байт
* revenue - выручка - int - 4 байта
* earnings - прибыль - int - 4 байта

V(quarter) = 14 байт

#### Объем для одного объекта earnings
* yearly - массив (4 объекта), 10 * V(year) = 120 байт
* quarterly- массив (4 объекта), 10 * V(quarter) = 140 байт
* financial currency - string - 3 символа, 3 байт

V(earnings) = 263 байта

#### Объем для одного объекта коллекции сompanies
* _id - ObjectId - 12 байт
* symbol - string - 4 символов, 4 байт
* short name - string - 10 символов, 10 байт
* long name - string - 12 символов, 12 байт
* summary - string - 1150 символов, 1150 байт
* industry - string - 10 символов, 10 байт
* sector - string - 10 символов, 10 байт
* staff - Object - V(staff) = 624 байта
* locate - Object - V(locate) = 52 байта
* contacts - Object - V(contacts) = 27 байт
* financial - Object - dataV(financial data) = 91 байт
* earnings - Object - V(earnings) = 263 байта

V(объект коллекции сompanies) = 2265 байт

V(объём данных в коллекции сompanies) = 5078 * V(объект коллекции сompanies) = 5078 * 2265 байт = 10,96 Мб.

При увеличении количества объектов каждой сущности рост модели будет происходить линейно. Размер данных n компаний равен n * 2265 байт.

Избыточность модели низка, повторяющиеся значительные по объему фрагменты данных найти не удается.

Объем коллекции stocks = 15.4MB. Эта величина почти в 1.5 раза больше чем объем данных, что можно объяснить тем что mongo хранить различные служебные данные в том числе ключи объектов (в BSON). 

## Запросы к NoSql

#### Информация о компании с тикером
```js
db.stocks.find({"symbol": "AAPL"})
```
В данном запросе получалась информация о компании с тикером AAPL.

#### Получение списка стран
```js
db.stocks.distinct("locate.country")
```
#### Получение секторов
```js
db.stocks.distinct("sector")
```
#### Получение индустрий в секторе
```js
db.stocks.distinct("industry", {"sector": "Healthcare"})
```
В данном запросе получался список индустрий в секторе Healthcare.

#### Подсчет по заданному критерию
Критерием может быть sector, industry или locate.country
```js
db.stocks.aggregate([{$group: {_id: "$sector", amount: {$sum: 1}}}, {$sort: {amount: -1}}])
```
В данном запросе считалось количество компаний в каждом из секторов.

#### Поиск с фильтрацией
Возвращается краткая характеристика компании.
```js
db.stocks.find(
  {
    "locate.country": {$in: ["United States", "Russia"]},
    sector: "Healthcare",
    industry: "Biotechnology",
    $or: [
      {symbol: {$regex: "pharm", $options: "i"}},
      {"long name": {$regex: "pharm", $options: "i"}},
    ],
  },
  {
    "symbol": 1,
    "short name": 1,
    "industry": 1,
    "sector": 1,
    "locate": {
      country: 1,
    },
  }
)
```
В данном запросе искались компании со следующими характеристиками:
* страна United States или Russia
* сектор Healthcare
* индустрия Biotechnology
* тикер или название компании содержит "pharm"

#### Поиск с фильтрацией с pagination
```js
db.stocks.aggregate([
  {
    $match: {
      "locate.country": {$in: ["United States", "Russia"]},
      sector: "Healthcare",
      industry: "Biotechnology",
      $or: [
        {symbol: {$regex: "pharm", $options: "i"}},
        {"long name": {$regex: "pharm", $options: "i"}},
      ],
    }
  },
  {
    "$facet": {
      "page": [
        { "$skip": 20 }, // 3 страница
        { "$limit": 10 }
      ],
      "totalStocks": [
        { "$count": "count" }
      ]
    }
  }
])
```
Похож на предыдущий запрос, однако возвращается
* вся информация о компании
* только одна страница результата

## Модель данных SQL
![](https://github.com/moevm/nosql1h21-stock/blob/main/diagrams/er%20diagram/sql-er-diargramm.png)

БД содержит 4 таблицы "сompanies", "company_officiers", "years", "quarters"

Таблица **сompanies** содержит информацию о компании
* _id - уникальный идентификатор документа в коллекции
* symbol - тикер акции компании на бирже
* short name - краткое название компании
* long name - полное название компании
* summary - описание компании
* industry - индустрия, к которой относится компания
* sector - сектор (подкатегория для индустрии), к которой относится компания
* address - адрес
* city	- город
* state - штат или регион
* country - страна
* phone - телефон компании
* website - ссылка на сайт компании
* total cash - общая сумма денежных средств на счетах компании
* total cash per share - общая сумма денежных средств на акцию
* ebitda - EBITDA (Earnings before interest, taxes, depreciation and amortization)
* total debt - совокупный долг компании 
* quick ratio -коэффициент быстрой ликвидности 
* current ratio - коэффициент текущей ликвидности
* total revenue - общий доход
* revenue per share- общий доход на акцию
* debt to equity - мультипликатор D/E (Debt to Equity ratio) 
* roa - Return on Assets, ROA - рентабельность активов
* roe - Return on Equity, ROE - рентабельность собственного капитала
* employees - количество сотрудников в компании
* financial currency - валюта в которой указаны доходы

Таблица **company_officers** содержит информацию о топ-менеджерах компании
* name - имя 
* age  - возраст
* title - должность
* year born - год рождения
* total pay - заработная плата за год

Таблица **years** содержит по доходам компании за последние 4 года 
* date - указанный год
* revenue - выручка за год
* earnings - прибыль за год

Таблица **quarters** содержит по доходам компании за последние 4 квартала
* date - указанный год
* revenue - выручка за год
* earnings - прибыль за год

## Оценка объема данных

В качестве SQL базы данных был выбран Postgres:
Замечание
* для строки длины n <= 126, размер равен n+1 байт
* для строки длины n > 126 , размер равен n+4 байт

#### Объем данных для строки таблицы сompanies
* symbol - varchar - 4 символов, 5 байт
* short name - varchar - 10 символов, 11 байт
* long name - varchar - 12 символов, 13 байт
* summary - varchar - 1150 символов, 1154 байт
* industry - varchar - 10 символов, 11 байт
* sector - varchar - 10 символов, 11 байт
* address - varchar - 30 символов, 31 байт
* city	- varchar - 20 символов, 21 байт
* state - varchar - 2 символа, 3 байт
* country - varchar - 10 символов, 11 байт
* phone - varchar - 12 символов, 13 байт
* website - varchar - 25 символов, 26 байт
* total cash - double - 8 байта
* total cash per share - double - 8 байта
* ebitda - double - 8 байта
* total debt - double - 8 байта
* quick ratio - double - 8 байта
* current ratio - double - 8 байта 
* total revenue - double - 8 байта
* revenue per share - double - 8 байта
* debt to equity - double - 8 байта
* roa - Return on Assets, ROA - double - 8 байта
* roe - Return on Equity, ROE - double - 8 байта
* financial currency - varchar - 3 символа, 4 байт
* employees - int - 4 байта

V(сompanies) = 1406 байта

#### Объем данных для строки таблицы companyofficers
* name - varchar - 20 символов, 21 байт
* age  - int - 4 байта
* title - varchar - 30 символов, 31 байт
* year born - int - 4 байта
* total pay - int - 4 байта

V(companyofficers) = 64 байта

#### Объем данных для строки таблицы years
* date - varchar - 4 символа, 5 байта
* revenue - выручка - int - 4 байта
* earnings - прибыль - int - 4 байта

V(years) = 13 байта

#### Объем данных для строки таблицы quarters
* date - varchar - 6 символов, 7 байт
* revenue - выручка - int - 4 байта
* earnings - прибыль - int - 4 байта

V(quarters) = 15 байта



V(всех данных) = 5078 * ( V(сompanies) + 10 * V(companyofficers) + 4 * V(years) + 4 * V(quarters)) = 5078 * (1406 байта + 10 * 64 байта + 4 * 13 байта + 4 * 15 байта) = 5078 * 2158 байт = 10,45 Мб

При увеличении количества объектов каждой сущности рост модели будет происходить линейно. Размер данных n компаний равен n * 2158 байт. 

Избыточность модели низка, повторяющиеся значительные по объему фрагменты данных найти не удается. Однако поле `symbols` дублируется во всех четырех таблицах модели данных, т.е. 3 повторения избыточные - избыточность на одну компанию = 5 байт * 3 = 15 байт. Для всей модели избыточность по данному полю равна 15 байт * 5078 = 76170 байт (0.3%).

## Запросы к Sql

#### Информация о компании с тикером
```sql
SELECT * FROM companies WHERE symbol = 'AAPL';
SELECT * FROM years WHERE symbol = 'AAPL';
SELECT * FROM quarter WHERE symbol = 'AAPL';
SELECT * FROM company_officers WHERE symbol = 'AAPL';
```
В данных 4-х запросах получалась информация о компании с тикером AAPL.

#### Получение списка стран
```sql
SELECT DISTINCT country FROM companies;
```
#### Получение секторов
```sql
SELECT DISTINCT sector FROM companies;
```
#### Получение индустрий в секторе
```sql
SELECT DISTINCT industry FROM companies WHERE sector = 'Healthcare';
```
В данном запросе получался список индустрий в секторе Healthcare.

#### Подсчет по заданному критерию
Критерием может быть sector, industry или country.
```sql
SELECT sector, COUNT(*) amount FROM companies GROUP BY sector ORDER BY amount DESC;
```
В данном запросе считалось количество компаний в каждом из секторов.

#### Поиск с фильтрацией
Возвращается краткая характеристика компании.
```sql
SELECT symbol, "short name", industry, sector, country FROM companies WHERE
  country IN ('United States', 'Russia') AND
  sector = 'Healthcare' AND industry = 'Biotechnology' AND
  (symbol ILIKE '%' || 'pharm' || '%' OR "long name" ILIKE '%' || 'pharm' || '%');
```
В данном запросе искались компании со следующими характеристиками:
* страна United States или Russia
* сектор Healthcare
* индустрия Biotechnology
* тикер или название компании содержит "pharm"

#### Поиск с фильтрацией с pagination
```sql
WITH finded AS (
  SELECT * FROM companies WHERE
    country IN ('United States', 'Russia') AND
    sector = 'Healthcare' AND industry = 'Biotechnology' AND
    (symbol ILIKE '%' || 'pharm' || '%' OR "long name" ILIKE '%' || 'pharm' || '%')
)
SELECT *, COUNT(*) totalStocks FROM finded GROUP BY GROUPING SETS ((symbol), ())
LIMIT 10 OFFSET 20;
```
Похож на предыдущий запрос, однако возвращается
* вся информация о компании
* только одна страница результата

## Сравнение моделей

Объём данных в нереляционной модели оказался немного больше, чем в реляционной за счет того что был удален ключ ObjectID (MongoDB) и заменен на ключ symbol в SQL (т.к. тикер для каждой компании уникален). Избыточность модели в обоих случаях оказалась низка, а также объем данных растет линейно при увеличении объектов каждой сущности. При переходе к реляционной модели, модель была немного упрощена - сделана "площе" для уменьшения количества таблиц. В случае реляционной модели приходилось делать больше запросов к базе данных, поэтому работать удобнее с нереляционной базой данных.

## Пример хранения данных в БД (Apple)
![](https://github.com/moevm/nosql1h21-stock/blob/main/diagrams/er%20diagram/AAPL.png)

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
	* quarterly - массив данных доходов за последние 4 года
		* date - указанный год и квартал
		* revenue - выручка за квартал
		* earnings - прибыль за квартал
	* financial currency - валюта в которой указаны доходы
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
В данном запросе получался список индустрей в секторе Healthcare.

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
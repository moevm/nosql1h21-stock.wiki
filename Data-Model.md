## Модель данных NoSQL
![](https://github.com/moevm/nosql1h21-stock/blob/main/diagrams/er%20diagram/er_diagram2.png)

## Описание назначений коллекций, типов данных и сущностей

БД содержит 1 коллекцию "сompanies"

** Колекция сompanies содержит объекты типа сompany, которые имеют указанную ниже структуру
* _id - уникальный идентификатор документа в коллекции
* symbol - тикер акции компании на бирже
* short name - краткое название компании
* long name - полное название компании
* summary - описание компании
* industry - индустрия, к которой относится компания
* sector - сектор (подкатегория для индустрии), к которой относится компания

*staff - документ хранящий информацию о сотрудниках компании
	* employees - количество сотрудников в компании
	* companyofficers - массив 

		companyofficers
		name
		age
		title
		year born
		total pay

locate
	address
	city	
	state

contacts
	phone
	website

financial data
	total cash
	total cash per share
	ebitda
	total debt
	quick ratio
	current ratio
	total revenue
	revenue per share
	debt to equity
	roa
	roe

earnings
	yearly
		date
		revenue
		earnings
	quarterly
	financial currency
![data](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/data.png)

## Методы
* [__construct]()
* [getRaw]()
* [getData]()
* [balance]()
* [credit]()
* [transaction]()
* [status]()

### Считывание данных ответа
#### __construct
```php
function __construct($raw);
```
### Получить сырье ответа данных API
#### getRaw
```php
function getRaw();
```
### Получить данные ответа API
#### getData
```php
function getData();
```
### Получить баланс
#### balance
```php
function balance($format = false);
```
### Получить кредитный лимит
#### credit
```php
function credit();
```
### Получить ID платежа
#### transaction
```php
function transaction();
```
### Получить статус
#### status
```php
function status();
```
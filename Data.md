![data](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/data.png)

## Методы
* [__construct](https://github.com/martinjack/popolniclub/wiki/Data#__construct)
* [getRaw](https://github.com/martinjack/popolniclub/wiki/Data#getraw)
* [getData](https://github.com/martinjack/popolniclub/wiki/Data#getdata)
* [balance](https://github.com/martinjack/popolniclub/wiki/Data#balance)
* [credit](https://github.com/martinjack/popolniclub/wiki/Data#credit)
* [transaction](https://github.com/martinjack/popolniclub/wiki/Data#transaction)
* [status](https://github.com/martinjack/popolniclub/wiki/Data#status)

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
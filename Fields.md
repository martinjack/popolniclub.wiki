![fields](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/fields.png)

## Методы

* [setSumm]()
* [setTransactionID]()
* [setTemplateID]()
* [setPhone]()
* [setCard]()
* [setPhoneRecipient]()
* [addPayment]()
* [addTransaction]()
* [setDefault]()

### Добавить сумму
#### setSumm
```php
function setSumm($summ);
```
### Создать ID платежа
#### setTransactionID
```php
function setTransactionID($id = 0);
```
### Добавить ID шаблона
#### setTemplateID
```php
function setTemplateID($id = 0);
```
### Добавить телефон
#### setPhone
```php
function setPhone($phone);
```
### Добавить карту
#### setCard
```php
function setCard($card);
```
### Добавить телефон получателя
#### setPhoneRecipient
```php
function setPhoneRecipient($phone);
```
### Добавить платёж
#### addPayment
```php
function addPayment();
```
### Добавить ID платёжа
#### addTransaction
```php
function addTransaction($id);
```
### Сброс данных
#### setDefault
```php
function setDefault();
```
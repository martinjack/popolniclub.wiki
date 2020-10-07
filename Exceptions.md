![exceptions](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/exceptions.png)

Страница описывает все классы исключения для работы с PopolniClub API.

### Основной класс исключения
#### PophoneResponseException
* return `exception`
### Проблемы с обработкой полученных данных
#### PophoneDataException
* return `string`
### Проблемы с API
#### PophoneErrorException
* return `string`
### Проблемы с полями
#### PophoneFieldsException
* return `string`
## Методы

### Вернуть запрос к серверу API
#### getRequest
```php
function getRequest();
```
### Вернуть ответ от сервера API
#### getResponse
```php
function getResponse();
```
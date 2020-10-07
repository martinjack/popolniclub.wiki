![tests](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/tests.png)

Страница описывает, пример тестирование библиотеки PopolniClub API

# Проверка доступности сервера API, а также всех методов.
```sh
composer install
login= password= msis= sandbox= ./phpunit --testdox
```
* `login`: Ваш логин.
* `password`: Ваш пароль API.
* `msis`: Номер телефона или карты.
* `sandbox`: Песочница.

## Пример удачного прохождение тестов
![test](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/test.png)
![wiki](https://raw.githubusercontent.com/martinjack/popolniclub/master/doc/wiki.png)

Welcome to the PopolniClub wiki!

## Список ошибок
| Ответ                                 |
| :-------------                        |
| Insecure connection is not allowed    |
| Incorrect auth data                   |
| API disabled                          |
| IP is not allowed                     |
| Incorrect data format                 |
| Request rejected entered unscheduled  |

## Список кодов статусов
| Код            | Описание                                                                 | Конечный или нет
| :------------- | :-------------                                                           | :-------------
| 0              | Платёж получен и обрабатывается                                          | Нет
| 2              | Платёж в процессе выполнения                                             | Нет
| 3              | Платёж выполнен успешно                                                  | Да
| 101            | Недостаточно денег для выполнения данного платежа                        | Да
| 124            | Невозможно создать платёж – платёж с таким номером уже был создан ранее  | Нет
| 125            | Платёж не найден                                                         | Нет (Да – при повторном запросе)
| 208            | Платёж отменен                                                           | Да
| 215            | Внутренняя ошибка шлюза                                                  | Да
| 423            | Номер из черного списка заблокирован                                     | Да

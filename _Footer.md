### Ценные ссылки:
* https://vk.com/dev/oauth_dialog

### Формат ошибок:
* exception: [String]
* message: [String]

Пример: {"message":"SQL: There are no user with token: c016e0f003498df75a3c1eb9eeef1c9343c6db382602e8b8f1fe3251157ba37c3c2032e2348f63a","exception":"java.util.NoSuchElementException"}

### Получение cообщений:
Все параметры передаются через GET
Доступные параметры: 

type
* send - фильтровать только отправленные сообщения
* receive - только полученные
* all (по-умолчанию)

from - формат yyyy-[m]m-[d]d hh:mm:ss[.f...]. По умолчанию минимальное значение. Получить сообщения начиная с указанного времени (строго больше)

SocialToken - токен

Пример:
https://studentspbstu.tk/messages.get?SocialToken=asd&from=2012-12-09%2007:27:39&type=send

Возвращает массив сообщений:
[{"message":"Привет :)!","id":18,"source":736880,"sendTime":2014-12-09 07:27:39.0,"destination":45},{"message":"Привет :)!","id":19,"source":736880,"sendTime":2014-12-09 07:27:49.0,"destination":45},{"message":"Хайло","id":20,"source":736880,"sendTime":2014-12-09 08:25:41.0,"destination":45}]

Отправка сообщения:
Параметры SocailToken, destination, message.
Пример:
https://studentspbstu.tk/messages.send?SocialToken=a&destination=45&message=Хай

В случае успешного выполнения, возвращает пустую страницу с кодом 200.
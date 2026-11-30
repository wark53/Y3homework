# Задание 5. API Reference для DemoQA Book Store

Базовый URL — `https://demoqa.com`. Каталог книг доступен гостям. Для добавления книг в личную коллекцию нужен тестовый аккаунт и действующий JWT, полученный через `POST /Account/v1/GenerateToken`. В веб-интерфейсе каталог открывается через **Book Store**, а сохранённые книги отображаются в **Profile** после входа.

## GET /BookStore/v1/Books

Возвращает текущий каталог книг. Токен, параметры пути, параметры запроса и тело запроса отсутствуют.

```http
GET /BookStore/v1/Books HTTP/1.1
Host: demoqa.com
Accept: application/json
```

**200 OK.** Ниже пять полей первой записи из фактического ответа каталога. Сервер вернул объект с массивом `books`.

```json
{
  "books": [
    {
      "isbn": "9781449325862",
      "title": "Git Pocket Guide",
      "author": "Richard E. Silverman",
      "publisher": "O'Reilly Media",
      "pages": 234
    }
  ]
}
```

## POST /BookStore/v1/Books

Добавляет одну или несколько книг из каталога в коллекцию указанного пользователя. Передайте `Content-Type: application/json` и `Authorization: Bearer <token>`. Подставьте фактический `userId` своего учебного аккаунта и ISBN из каталога. Параметров пути и строки запроса нет.

```http
POST /BookStore/v1/Books HTTP/1.1
Host: demoqa.com
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json

{
  "userId": "<userId>",
  "collectionOfIsbns": [
    { "isbn": "9781449325862" }
  ]
}
```

**201 Created.** Пример ответа с ISBN добавленной книги. Обёртка `books` соответствует опубликованному примеру ToolsQA. В схеме Swagger у ответа `201` указан тип `array` и ссылка на `CollectionOfIsbn`, поэтому описание корневой структуры в схеме отличается от примера.

```json
{
  "books": [
    { "isbn": "9781449325862" }
  ]
}
```

## Параметры и поля

| Метод и часть | Имя | Тип | Обязательность | Назначение |
| --- | --- | --- | --- | --- |
| GET, запрос | Параметры и тело | — | Отсутствуют | Запросить весь каталог. |
| GET, ответ | `books` | array of objects | В примере ответа, `required` отсутствует | Список книг из каталога. |
| GET, ответ | `books[].isbn` | string | `required` отсутствует | ISBN издания, передаётся строкой. |
| GET, ответ | `books[].title` | string | `required` отсутствует | Название издания. |
| GET, ответ | `books[].author` | string | `required` отсутствует | Имя автора или авторов. |
| GET, ответ | `books[].publisher` | string | `required` отсутствует | Название издательства. |
| GET, ответ | `books[].pages` | number | `required` отсутствует | Количество страниц. В каталоге значение целое. |
| GET, ответ | `books[].subTitle` | string | `required` отсутствует | Подзаголовок издания. |
| GET, ответ | `books[].publish_date` | string (`date-time`) | `required` отсутствует | Дата и время публикации. |
| GET, ответ | `books[].description` | string | `required` отсутствует | Описание книги. |
| GET, ответ | `books[].website` | string | `required` отсутствует | Адрес сайта книги. |
| POST, заголовок | `Authorization` | string | Да для Bearer-аутентификации | Токен в формате `Bearer <token>`. |
| POST, заголовок | `Content-Type` | string | Да для JSON-тела | Значение `application/json`. |
| POST, запрос | Тело `addListOfBooks` | object | Да, `required: true` в Swagger | Данные пользователя и список книг. |
| POST, тело | `userId` | string | Да для добавления, в модели `required` отсутствует | Идентификатор аккаунта, которому принадлежит коллекция. |
| POST, тело | `collectionOfIsbns` | array of objects | Да для добавления, в модели `required` отсутствует | Массив записей. Для добавления передайте хотя бы одну книгу. |
| POST, тело | `collectionOfIsbns[].isbn` | string | Да для каждой добавляемой книги, в модели `required` отсутствует | ISBN существующей книги из каталога. |
| POST, ответ | `books` | array of objects | В опубликованном примере ответа | Добавленные книги. |
| POST, ответ | `books[].isbn` | string | `required` отсутствует в `CollectionOfIsbn` | ISBN добавленной книги. |

## Ошибки

В Swagger у `GET` указан только код `200`. У `POST` указаны `201`, `400` и `401`. Для обеих ошибок `POST` схема `MessageModal` описывает JSON-объект с полями `code` (`number`, прикладной код) и `message` (`string`, описание ошибки). Конкретные значения `code` и `message` в схеме операции не перечислены. HTTP-статус берите из ответа HTTP.

| Статус | Возможная причина | Формат по Swagger | Действие клиента |
| --- | --- | --- | --- |
| `401 Unauthorized` | Заголовок авторизации отсутствует, JWT недействителен или истёк. | `MessageModal` | Получите действующий токен для своего аккаунта, проверьте префикс `Bearer` и повторите запрос один раз. Если авторизация снова не прошла, запросите повторный вход. |
| `400 Bad Request` | Некорректное тело, например ISBN отсутствует в каталоге или книга уже есть в коллекции. | `MessageModal` | Покажите пояснение из `message`, сверьте ISBN с каталогом и составом коллекции. Повторите запрос после исправления данных. |

## Источники

- [Swagger DemoQA — GET Books](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksGet)
- [Swagger DemoQA — POST Books](https://demoqa.com/swagger/#/BookStore/BookStoreV1BooksPost)
- [Swagger DemoQA — GenerateToken](https://demoqa.com/swagger/#/Account/AccountV1GenerateTokenPost)
- [Официальная схема Swagger DemoQA](https://demoqa.com/swagger/swagger-ui-init.js)
- [Фактический ответ каталога DemoQA](https://demoqa.com/BookStore/v1/Books)
- [Пример обработки ответа POST Books от ToolsQA](https://www.toolsqa.com/rest-assured/json-response-body-to-java-object/)

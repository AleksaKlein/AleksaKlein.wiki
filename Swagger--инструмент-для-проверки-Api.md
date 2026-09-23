В чем суть, 
ты заранее прописываешь команды 

"Добавить в корзину"
"Выгрузить данные" 

И тд 

Но! Фронтенда нет, шо делать? 

Правильно, разработчик высылает файлик Swagger, ты с ним заходишь на специальный сайт 

И смотришь, все ли команды обработаны 

 И типа, по идее ты можешь тестить это в любое время 

Вот я могу написать вот такое ТЗ 
API для корзины:

1. Добавить товар
   - Вход: ID товара, количество
   - Выход: обновлённая корзина
   - Ошибка: товара нет на складе

2. Удалить товар
   - Вход: ID товара
   - Выход: обновлённая корзина

3. Получить корзину
   - Вход: ничего
   - Выход: список товаров, итоговая сумма

Во первых, я проверяю, что все команды выполнены 
На выходе получится вот такая штука: 
openapi: 3.0.0
info:
  title: API магазина
  version: 1.0.0
  description: Сервис для работы с товарами интернет-магазина

paths:
  /items:
    get:
      summary: Получить список товаров
      description: Возвращает список товаров. Можно отфильтровать по категории.
      parameters:
        - name: category
          in: query
          description: Категория товара (например, "книги")
          required: false
          schema:
            type: string
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    name:
                      type: string
                      description: Название товара
                    price:
                      type: number
                      description: Цена в рублях
                    stock:
                      type: integer
                      description: Остаток на складе
        '400':
          description: Неверная категория
<img width="2556" height="1179" alt="FUA4FiW9_wYUieXAzTN0081nHZmXFffTmexhuuy0yufBRx_9b-NNOhoAcvNxdpQ-472jT26SIfr-PrPy1spOewir" src="https://github.com/user-attachments/assets/1d5354e7-a4ea-4804-9167-18ae27edc9c1" />


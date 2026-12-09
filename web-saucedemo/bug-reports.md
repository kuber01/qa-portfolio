# Баг-репорты - saucedemo.com
Для всех баг-репортов повторяются следующие значения:   

**Предусловие:** Залогиниться как `problem_user`   
**Окружение:**  Google Chrome 158.0.8127.108 (официальная сборка) (64 бит)   
**Тестовое устройство:** 
- Windows 11 Home
- Версия - 26H2
- Сборка ОС - 26300.10075

**Исполнитель:** Коновалов Ярослав

## BUG-01: В каталоге товаров отображаются неправильные фото товаров

**Шаги:**
1. Открыть страницу https://www.saucedemo.com/inventory.html

**Текущий результат:** На всех товарах показано одно и то же фото собаки

<details>
<summary><b>Вложение:</b></summary>
  
![Фото собаки на всех товарах](bug-screenshots/bug-01.png)

</details>

**Ожидаемый результат:** У каждого товара показано свое соответствующее фото

**Серьёзность:** Normal   
**Приоритет:** High

## BUG-02: На некоторых товарах не работает кнопка "Add to cart"

**Шаги:**
1. Зайти на страницу https://www.saucedemo.com/inventory.html
2. Нажать "Add to cart" на всех 6 товарах

**Текущий результат:** Товары "Sauce Labs Bolt T-Shirt", "Sauce Labs Fleece Jacket" и "Test.allTheThings() T-Shirt (Red)" не добавились в корзину

<details>
<summary><b>Вложение:</b></summary>

![Три товара не добавились в корзину](bug-screenshots/bug-02.png)

</details>

**Ожидаемый результат:** Все 6 товаров должны были добавиться в корзину

**Серьёзность:** Critical   
**Приоритет:** High

## BUG-03: Ссылки на товары в каталоге открывают неверные страницы

**Шаги:**
1. Зайти на страницу https://www.saucedemo.com/inventory.html
2. Нажать на название или изображение товара

**Текущий результат:** Открылась страница другого товара. Например: клик по «Sauce Labs Backpack» открывает страницу «Sauce Labs Fleece Jacket»

<details>
<summary><b>Вложение:</b></summary>

![Открылась страница другого товара](bug-screenshots/bug-03.png)

</details>

**Ожидаемый результат:** Открылась страница соответствующего товара

**Серьёзность:** Critical   
**Приоритет:** High

## BUG-04: Удаление товара из корзины на странице каталога товаров не работает

**Шаги:**
1. Зайти на страницу https://www.saucedemo.com/inventory.html
2. Нажать "Add to cart" на карточке товара Sauce Labs Backpack
3. Нажать "Remove" на карточке товара Sauce Labs Backpack

**Текущий результат:** Товар остался в корзине, кнопка "Remove" не меняется

<details>
<summary><b>Вложение:</b></summary>

![Товар не удаляется из корзины](bug-screenshots/bug-04.png)

</details>

**Ожидаемый результат:** Товар удалился из корзины, кнопка "Remove" поменялась на "Add to cart"

**Серьёзность:** Normal   
**Приоритет:** Medium

## BUG-05: Сортировка товаров не работает

**Шаги:**
1. Зайти на страницу https://www.saucedemo.com/inventory.html
2. Нажать на поле сортировки
3. Поменять сортировку на любую другую

**Текущий результат:** Сортировка не поменялась

<details>
<summary><b>Вложение:</b></summary>

![Сортировка не поменялась](bug-screenshots/bug-05.png)

</details>

**Ожидаемый результат:** Сортировка поменялась на выбранную

**Серьёзность:** Minor   
**Приоритет:** Low

## BUG-06: На странице Checkout: Your Information ввод в поле Last Name вводит символы в First Name

**Шаги:**
1. Зайти на страницу https://www.saucedemo.com/checkout-step-one.html
2. Ввести `John` в поле First Name
3. Ввести `Big` в поле Last Name

**Текущий результат:** В поле First Name значение `g`, поле Last Name пустое

<details>
<summary><b>Вложение:</b></summary>

![В First Name написано "g"](bug-screenshots/bug-06.png)

</details>

**Ожидаемый результат:** В поле First Name введено значение `John`, в поле Last Name введено значение `Big`

**Серьёзность:** Blocker   
**Приоритет:** High

## BUG-07: Кнопка "About" ведет на страницу 404

**Шаги:**
1. Зайти на страницу https://www.saucedemo.com/inventory.html
2. Нажать на иконку меню слева сверху
3. Нажать "About"

**Текущий результат:** Открылась страница https://saucelabs.com/error/404

<details>
<summary><b>Вложение:</b></summary>

![Страница 404](bug-screenshots/bug-07.png)

</details>

**Ожидаемый результат:** Открылась страница https://saucelabs.com/

**Серьёзность:** Trivial   
**Приоритет:** Low
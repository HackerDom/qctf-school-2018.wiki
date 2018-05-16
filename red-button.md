# Красная кнопка

* **55** решений
* **Средняя** сложность
* [**Репозиторий**](https://github.com/HackerDom/qctf-school-2018/tree/master/tasks/red-button)

## Описание:
Говорят, что именно с этой кнопки всё и началось.

За много лет она запылилась и потеряла свой цвет, но её функции остались неизменными.

А вот и она.

## Что даётся:
- ссылка на сайт с кнопкой

## Решение
![Кнопка](https://github.com/HackerDom/qctf-school-2018/blob/master/task-screenshots/red-button/button.png)

На сайте мы видим кнопку, обёрнутую в скобки флага. Заглянув в HTML, мы не находим ничего интересного, кроме формы, которой кнопка и принадлежит.

```html

<!DOCTYPE html>
<html>
    <head>
        <title>Red Button</title>
    </head>
    <body>
        
<form method="POST" action="">
    QCTF{<input type="submit" style="width: 150px" value="press me"/>}
</form>

    </body>
</html>
```

При нажатии на кнопку страница просто обновляется. Странное поведение, ведь HTML тег `<form>` предполагает, что на сервер отправляются какие-то данные. Стоит взглянуть на трафик!

![Трафик](https://github.com/HackerDom/qctf-school-2018/blob/master/task-screenshots/red-button/traffic.png)

Сервер просто прокидывает нас по каким-то ссылкам и возвращает обратно к кнопке. Очевидно, что кнопка просто кидает нас по символам флага! Осталось только обернуть его в **QCTF{}** и отправить.
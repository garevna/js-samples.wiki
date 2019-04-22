[cap-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-20.png
[cap-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-25.png
[cap-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/coffee-30.png
[link-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/link-20.png
[ico20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-20.png
[ico25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/a-level-25.png
[yes-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/yes-30.png
[wink-25]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/wink-25.png
[hw-20]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-20.png
[hw-30]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-30.png
[hw-40]: https://raw.githubusercontent.com/garevna/a-level-js-lessons/master/ico/briefcase-40.png

<a name="top"></a>
# ![ico25] Модель наследования JS

Модель наследования **_JS_** основана на понятии **прототипа**

**Прототип** - это **объект**

> Предшественником JS в плане прототипной модели наследования является язык [<img src="http://www.selflanguage.org/img/self-logo.png" width="50"/>](http://www.selflanguage.org/)

<sup>Стремление сделать синтаксис Javascript похожим на **Java** привело к появлению в языке таких "рудиментов", как ключевое слово **`new`**, лишенное практического смысла в языках с прототипной моделью наследования и создающее иллюзию наличия классов</sup>

Класс - это абстракция, объект - это воплощение

<table><tr><td>
  <table><tr><td><img src="https://github.com/garevna/js-course/blob/master/images/lessons/smoke-monkey.gif?raw=true" width="200"/></td><td><h3>
        :bangbang: Уважаемые дамы и господа<br/> 
        Курение вредит вашему здоровью,<br/>
        а курение конкретно в этом подъезде может вообще резко подорвать его
  </h3></td></tr></table>
</td></tr></table>

| ![cap-25] Класс и объект |
|:-|
| <br/>Чашка - это абстракция, но чашка, из которой ты в данный момент пьешь чай - это объект, т.е. конкретное воплощение абстракции "чашка"<br/><br/>Для создания конкретного экземпляра класса "чашка" в классической модели используется ключевое слово **`new`**<p><br/></p> |

| ![cap-25] Наследование в классической модели |
|:-|
| <br/>Абстракция "чашка" вложена в другую абстракцию - "емкость", поскольку емкостью также является кастрюля, и цистерна, и колба<br/><br/>Таким образом, класс "чашка" наследует от класса "емкость"<p><br/></p> |

Так вот:
 
![yes-30] **в JS наследование происходит от объекта, а не класса**, 

**т.е. от конкретного воплощения, а не от абстракции**

Другими словами, **JS** - очень конкретный язык ![wink-25] 

______________________________________________________________________________________________________


[![link-20] MDN](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects)
[![link-20] MDN](https://developer.mozilla.org/ru/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript)
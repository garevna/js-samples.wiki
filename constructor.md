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


## ![ico20] constructor

Теперь обратим внимание на первое, что мы видим в объекте [**`prototype`**](#prototype) и в свойстве [**`__proto__`**](#proto) экземпляра

Это свойство **`constructor`**

Значение у него `ƒ Object()`

Буковка `ƒ` говорит нам, что это функция

`Object()` говорит нам, что эта функция - **`Object`**

Итак, мы выяснили, что встроенный нативный объект **`Object`**:

* является функцией
* выступает в роли **`constructor`**

Таким образом, в объекте "наследства" ( **`prototype`** ) есть ссылка на "дедушку", от которого наследство получено

Кроме того, "дедушка" является функцией

И у "дедушки" вполне конкретная роль - он **`constructor`**

Теперь вопрос: а что сделало его "конструктором" ?

___________________________________________________________________

#### ![cap-25] 2

Проделаем следующий "финт":

```javascript
console.dir ( function Sigma () {} )
```

и обратим внимание на наличие свойства **`prototype`**,

в котором есть свойство **`constructor`**

```console
▼ ƒ Sigma()
    arguments: null
    caller: null
    length: 0
    name: "Sigma"
  ▼ prototype:
    ► constructor: ƒ Sigma()
    ► __proto__: Object
  ► __proto__: ƒ ()
```

Куда показывает свойство **`constructor`** ? - на функцию **_`Sigma`_**

То есть она по дефолту уже конструктор

У нее есть все, чтобы выступать в роли "дедушки"

Давайте именовать такие объекты "**конструкторы**", а не "_дедушки_" - это ближе к семантике языка

И опять обращаю ваше внимание на тот факт, что у нас все совершенно конкретно, нет никаких абстракций, никаких классов - только объекты ( функции тоже объекты )

Совершенно конкретная функция **_`Sigma`_** уже готова предоставить своим наследникам свой совершенно конкретный объект **`prototype`** в качестве наследства

Осталось только вызвать ее с ключевым словом **`new`**:

```javascript
var obj = new Sigma
```

и мы получим наследника...

А можно ли без **`new`** передать наследство ?

```javascript
function Sigma () {}
Sigma.prototype.say = function () {
    console.log ( "I'm the instance of Sigma: ", this instanceof Sigma )
}
var obj = {}
obj.__proto__ = Sigma.prototype
```

И у нас все в шоколаде!

Одна строчка:

```javascript
obj.__proto__ = Sigma.prototype
```

сделала объект **`obj`** наследником **`Sigma`**

Причем оператор **_`instanceof`_** совершенно благопристойно возвращает нам `true`, как будто **`obj`** является экземпляром класса **`Sigma`**:

```javascript
obj.say()
```

###### Результат в консоли:

```
I'm the instance of Sigma:  true
```

Но ведь не существует никакого класса **`Sigma`** - совершенно справедливо заметите вы

И правильно сделаете

**`Sigma`** - просто функция, а не класс

Мы ей дали имя, начинающееся с литеры в верхнем регистре, чтобы придать ей "статус класса" - чистая липа

На самом деле все, что произошло - это помещение ссылки на объект **`prototype`** функции **`Sigma`** в свойство **_`__proto__`_** объекта **`obj`**

Зачем же имитировать классовую модель, пряча "под капот" истинную природу наследования в JS ?

Это сбивает с толку, приводит к непониманию истинной природы происходящего

В этом примере мы столкнулись с еще одним важным явлением - **_`this`_**

Ранее мы уже сталкивались с ключевым словом **_`this`_** в контексте исполнения функций

Давайте [заглянем еще разок](this)

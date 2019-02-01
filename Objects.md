# :mortar_board: ООП

* [`Конструктор`](#constructor)
* [`Прототип`](#prototype)
* [`Создание объекта`](#create_object")
* [`Публичные и приватные свойства объекта`](#public_private)
    * [`Публичные свойства объекта`](#public_property)
    * [`Публичные методы объекта`](#public_method)
* [`Собственные перечислимые свойства объекта`](#own_enumerable)
* [`Инкапсуляция`](#encapsulation)
* [`Объекты глубокой структуры`](#structure)
* [`Встроенный объект Date`](#date)

***

<a name="native"></a>

## 📖 Нативные объекты JS

Нативные объекты определяются спецификацией языка

Нативные объекты представлены встроенными объектами и объектами, которые создаются в процессе работы кода

Встроенные объекты:

```javascript
     Object
     Date
     Math
     Array
     Error
     Function
     String
     ...
```

***

[🔗 MDN](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects)

***

<a name="date"></a>

## 📖 Встроенный объект  `Date`

Создать объект даты и времени можно с помощью конструктора **`Date()`**

Если вызвать конструктор без аргументов, будет создан объект даты с текущими значениями даты и времени

Если передать аргументы год, месяц и день месяца 

```
( нумерация месяцев начинается с нуля, 
поэтому декабрь будет иметь номер 11,  
а январь - 0 )
```

то будет создан объект даты с указанным значением даты

Например, в результате выполнения кода:
 
```javascript
var newData = new Date ( 2017,  11,  10 )
```

в переменной   **newData**  будет:

```
Sun Dec 10 2017 00:00:00 GMT+0200 (Финляндия (зима))
```

Конструктор принимает аргументы: год, месяц, число, час, минуты, секунды ( и миллисекунды )

```javascript
var myData = new Date ( year,  month, day, hours, minutes, seconds, milliseconds )
```

Но можно и проще:

```javascript
var newData = new Date ( год, месяц, число )
```

:warning: Переменная  **newData**  является экземпляром класса **`Date`** ( _объектом_ )

```javascript
typeof  newData  // "object"
```

У этого объекта есть ряд свойств и методов

| Метод | Описание |
|-|-|
| `getDay()` | `вернет порядковый номер дня недели ( начиная с  0 - воскресенье )` |
| `getFullYear()` | `вернет год` |
| `getMonth()` | `вернет порядковый номер месяца ( начиная с  0 )` |
| `getDate()` | `вернет день месяца ( начиная с  1 )` |
| `getHours()` | `вернет час` |
| `getMinutes()` | `вернет минуты` |
| `getSeconds()` | `вернет секунды` |

![](https://lh4.googleusercontent.com/EMuVsGqNc-XuyXjcxXSLQnptA23BBjLf5ytZ68smNLP71io3xny8zVs8TzZv2bcxp6hfXFFmGU4JSAJrtuqM-2rquVkjkG8_0Xer4HhZF4mqgIyGTcZqKl7JSwiH9fKDIk4CDqCG9qjG460)

***

| [:link: `MDN`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | [:link: `w3schools`](https://www.w3schools.com/js/js_date_methods.asp) |
|-|-|

***

<a name="host"></a>

## 📖 host-объекты

`host-объекты` - это объекты среды, в которой функционирует код

Из того, что мы уже знаем, к host-объектам относятся объекты  `window`  и  `console`

Далее нам предстоит познакомиться с такими host-объектами, как

```javascript
     Event
     XMLHttpRequest
     ...
```
но пока...

***

<a name="create_object"></a>

## 📖 Создание объекта

Создать объект можно двумя способами

Первый - это записать литерал объекта:

```javascript
var figure = {
    type: "circle",
    size: 100,
    color: "red"
}
```

Второй способ - это использование конструктора

**Конструктор** - это функция, возращающая объект с определенными свойствами

>> Для всех встроенных нативных объектов существуют одноименные конструкторы

***

<a name="own_enumerable"></a>

## 📖 Собственные перечислимые свойства объекта

Для создания объекта достаточно сделать объявление:

```javascript
var   obj = {}
```
У созданного объекта   obj   нет  собственных свойств

Но он не пустой - выведите его в консоль, и вы увидите, что у него есть свойство:

```javascript
__proto__: Object
```

Однако при итерировании объекта с помощью оператора `for ... in`

```javascript
for ( var x in obj ) {
    console.log ( x )
}
```

мы не увидим в консоли ничего...

потому что свойство `__proto__` не является перечислимым свойством объекта

Для получения свойств объекта можно использовать не только оператор `for ... in`

Встроенный объект `Object` имеет ряд методов, с помощью которых можно добраться до собственных свойств объекта

Массив с именами собственных перечислимых свойств можно получить с помощью метода 

```javascript
Object.keys ( obj )
``` 

Массив с именами собственных свойств можно получить с помощью метода 

```javascript
Object.getOwnPropertyNames ( obj )
```

Однако оба эти методы вернут нам пустой массив

Из этого следует, что свойство `__proto__` не является ни собственным, ни перечислимым свойством объекта

:warning: Это ссылка на прототип объекта

Как вы уже поняли, свойство `__proto__` есть у любого объекта, и это свойство - *объект*

Давайте добавим ему свойство name:

```javascript
obj.__proto__.name = "google"
```

Выведите в консоль 

```javascript
Object.keys ( obj )
```
 и 

```javascript
Object.getOwnPropertyNames ( obj )
```

Оба они вернут пустой массив

А вот если итерировать *obj* с помощью цикла `for ... in`, мы получим свойство **name**

Это означает, что свойство, добавленное нами в прототип объекта, не является **собственным**, но является **перечислимым**

***

<a name="public_property"></a>

### Публичные свойства объекта

Итак, свойства объекту можно добавить динамически:

```javascript
obj.firstProperty = "***"
obj.secondProperty = 50
obj.thirdProperty = false
```

![](https://lh6.googleusercontent.com/wB_Ix7dk7Zwb0cMCtp1GNmDTEy0QX39uRgTLGuRtijDXlrTFwKaGsJZ8uv16He7J9-wG9bEGQ_DJ5NDJvOV76T1WEw07pQPNUBOWj751imHkEdR1hvDESO36hOSqhDobVoupdo2TVKO3Gqg)

В примере ниже объявлен объект **human**, который имеет 4 свойства:  **_name_**,  **_age_**,  **_job_**  и  **_hobby_**

![](https://lh3.googleusercontent.com/yuhZy0zjkoRV6Jj_CmiLBOpsRpuI6NOIcm4Be7itsHCG86WX2lQ_beAv85cCax6vgKVHvIkXPy2mKx9kydttJwo0bxyibW6zExQ_zRqgfc9kyvumv6J4WTRhHwLtbQOoBYLl13V--LYDQZw)

Свойства объекта представляют собой пары **`ключ : значение`**, где **`ключ`** - имя свойства

Пары **`ключ : значение`** перечисляются через запятую внутри фигурных скобок

***

<a name="public_method"></a>

## 📖 Публичные методы объекта

###### ECMAScript® 2016 Language Specification:

"Функция является вызываемым объектом"

"Функция, связанная с объектом через свойство, называется методом" 

***

Таким образом, метод объекта - это свойство, объявленное как анонимная функция

`Анонимная функция - это функция без имени`

Здесь свойство   **_changename_**   объекта   **myFriend**   объявлено как анонимная функция:

```javascript
var myFriend = {
    name: "Николай",
    changename:   function ( newName ) {
        this.name = newName
    }
}
```

Публичные методы объекта - это методы, к которым есть доступ извне

Метод  **_changename_**  объявлен как публичное свойство объекта  **myFriend**

Его значением установлена анонимная функция

Таким образом, **_changename_** становится публичным методом объекта **myFriend**, который можно вызвать из внешнего контекста:

```javascript
myFriend.changename ( "Георгий" )
```

При вызове метода нужно использовать круглые скобки, и ( при необходимости ) передавать аргументы

```javascript
myFriend.changename ( "Василий" )
```

После этого значение свойства **_name_*** объекта **myFriend** будет изменено на "_Василий_"

В коде метода **_changename_** использовано ключевое слово **`this`**

Это равносильно использованию прямой ссылки на объект **myFriend**:

```javascript
var myFriend = {
    name: "Николай",
    changename:   function ( newName ) {
        myFriend.name = newName
    }
}
```

Ключевое слово **`this`** указывает на контекст вызова метода  **_changename_**,  то есть на объект  **myFriend**

Прямое указание имени объекта, в контексте которого вызывается метод, предпочтительнее заменять на **`this`** потому, что:

* в случае переименования объекта это не отразится на работе метода
* методы можно "заимствовать"  у других объектов
* при создании конструкторов, что мы рассмотрим далее, мы уже не сможем использовать прямое указание имени объекта. Использование  ключевого слова **`this`** станет неизбежным

![](https://lh5.googleusercontent.com/6VMjcI_V94dmO_SriVYuEM9KHW68rBK5CTimb1a44fYb4eaLDOgRE2VzEEu85pDwFLQPAf3buhYerxrpecUnPN6HL4JuGmp_0vuwTB_pCvsked3NiaJmyVKvnjes-z3G4x8LMNwqWWpb68A)

***

#### 📖 Доступ к публичным свойствам объекта

При обращению к публичному свойству объекта сначала нужно указать имя объекта, затем, через точку, имя свойства

Для того, чтобы получить значение свойства name из предыдущего примера:

```javascript
var human = {
    name: "Ivan",
    age: 25,
    hobby: [ "football", "fising" ]
}

human.name   // Ivan
```

| ![](https://lh3.googleusercontent.com/HQhVzoC6F-62tCfUuPo6H3X_xlqxkfJFci6-HWx98Xjl6Mp8ENEv5lB9RX9zt4QLNrwQGFsWs5MVZm8GwL-hvsZ68A93MuYIvTxDFGaGspPhpbG90piq1yoSkHoCh1VwvjjuPpky942334E) |
|-|

В примере свойство  *hobby*  объекта  **human** является массивом

Для того, чтобы получить значение элемента с индексом 0 массива *hobby*, мы используем следующую запись:

```javascript
human.hobby [ 0 ]
```

Можно динамически изменить свойство объекта с помощью оператора присваивания:

```javascript
human.name = "Евгений"
```
:warning: Свойства объекта, к которым есть такой доступ извне, являются **публичными свойствами** объекта

***

<a name="structure"></a>

## 📖 Глубина структуры объекта

| <img src="https://lh5.googleusercontent.com/ql06xqE6Q0M-RXE0kfz4544tdAjw-SqTFl2DppECKNtUDcJok4DPfkohhATA8wETJrDlafB7Qjg7M9fVoPfyqyL0nSIg2oogD_mO0w_XkPcodmLVhBiBoQT3HAtptXiVCGWvBx1IMlCpIPA" width="200"/> |
|-|

Когда свойства объекта сами являются объектами или массивами, то мы имеем дело с объектом **_глубокой структуры_** 

Если свойство *prop* объекта **obj** является объектом, имеющим свойство *childprop*, то доступ к этому свойству будет несколько длиннее:

```javascript
obj.prop.childprop
```
Это объект глубокой структуры

Для доступа к свойству *childprop* мы записываем "путь" к нему в структуре объекта **obj**, разделяя точкой отдельные "участки" маршрута

#### :coffee: 1

```javascript
var   parentObject = {
    childObject:  {
        name: "number",
        val: 5
    }
}

console.log ( parentObject.childObject.name )  

// в консоли будет    "number"

console.log ( parentObject.childObject.val )

// в консоли будет    5
```

***

#### :coffee: 2

Наберем в консоли:
```javascript
var nature = {
    trees: {
        oak: { areal: "Europe" },
        sequoia: { areal: "Asia" },
        aspen: { areal: "America" }
    },
    flowers: {
        orchid: { areal: "Europe" },
        sequoia: { areal: "Asia" },
        chrysanthemum: { areal: "America" }
    },
    other: {
        dogrose: { areal: "Europe" },
        raspberries: { areal: "Asia" },
        chrysanthemum: { areal: "America" }
    }
}
```

![](https://lh3.googleusercontent.com/ouV5hR1-k4fHAem4rsOAQIF6yIGOZ-TVZWnY156HYK7Z8KyI8Ev-nKWiyuGmZkGK6gAJbmmy_bAQx9EU9bYxYnV456bZ8mgHKH2g2pIqSy5rvLAFMSzQ4bfyAOjawAe8eTuA4J-wu3DeUf4)

***

## :mortar_board: Конструктор

Конструктор - это функция, описывающая класс

Имя конструктора, по сути - это имя класса

Имена конструкторов принято начинать с заглавной литеры

Конструктор описывает публичные и приватные свойства и методы класса

:coffee:

```javascript
var  Girl = function () {
    var defaultName = "Jane"
    this.name = ""
    this.age = 0
    this.setName = function ( newName ) {
        this.name = newName
    }
    this.setNameToDefault = function ( ) {
        this.name = defaultName
    }
}
```

Все объекты, созданные с помощью конструктора, будут экземплярами данного класса

При вызове конструктора обязательно нужно использовать ключевое слово **`new`**

```javascript
var lena = new Girl ()
```

При выводе в консоль объекта, созданного конструктором, мы увидим сначала имя класса ( конструктора ), а затем - перечень свойств и методов объекта, созданного данным конструктором

:warning: Все конструкторы являются объектами, но не все объекты являются конструкторами

Для каждого типа данных в JS ( кроме `undefined` ) существует конструктор:

![](https://lh5.googleusercontent.com/GqyYfdzflt5KOoJggjd5Q-DhmBkyncGIrNPjGTt4T28ZV5ka7A_-8HdRz4rceszIXJZ3QVJ3sG7sq99R_w4YnChGcxGPnszbJRj39pbFTtLfvIWHAiiV-XbDDJ8Fa6pg0yq6SWAGai6zXmM)

***

## :mortar_board: Экземпляры класса

С помощью конструктора можно создать сколько угодно объектов 
с заданными свойствами и методами
Эти объекты будут экземплярами класса

:coffee:

```javascript
var  Girl = function () {
    var defaultName = "Jane"
    this.name = ""
    this.age = 0
    this.setName = function ( newName ) {
        this.name = newName
    }
    this.setNameToDefault = function ( ) {
        this.name = defaultName
    }
}

var lena = new Girl ()
var sima = new Girl ()
```

В этом примере конструктор **`Girl`** создает экземпляры **lena** и **sima** класса **`Girl`**  с публичными свойствами **_name_** и **_age_**

Публичными их делает объявление с ключевым словом **`this`**, указывающим на контекст экземпляра

Это обеспечивает доступ к этим свойствам из внешнего контекста

```javascript
lena.name = "Lena"
sima.name = "Sima"
```

Свойство  **_defaultName_**  не является публичным, поскольку объявлено с помощью ключевого слова **`var`**, и доступ к нему из внешнего контекста закрыт

Это **_приватное свойство_** экземпляра

Его значение может быть изменено только внутри экземпляра класса

Это свойство не будет отражено при выводе в консоль экземпляра класса

![](https://lh6.googleusercontent.com/_eYT_lA8PteiCzUKxNoKyWjG-lpYmSuZv1FPOACg1DDG5Ses26s20Yb3Lqm1sMTJ7ZR0RejcXg2rNqzBGzlQE_r6Z6xYhP-VRCNsqL5-91uuNIDui9nfRXN5rdVTwjKkouHpksFEFDPa9ao)

***

<a name="public_private"></a>

## :mortar_board: Публичные и приватные методы класса

Аналогично создаются публичные методы:

```javascript
var CosmosEntity = function ( planet ) {
    this.name      = planet.name  ||  "***"
    this.satellites = planet.satellites  ||  []
    this.addSatellite = function ( newSatellite ) {
        this.satellites.push ( newSatellite )
    }
}
```

Здесь ключевое слово **`this`** обеспечивает "связь с внешним миром", т.е. "прокладывает дорожку" к методу **_addSatellite_** из внешнего контекста

Однако если мы объявим метод объекта без этого "магического" **`this`**, он  станет недоступен извне, так же, как и свойства, объявленные с помощью **`var`**  вместо **`this`**

:coffee:

```javascript
var Bag = function () {
    var money = 3000
    var documents = [ "Паспорт", "Водительские права", "Диплом ВУЗа" ]
    var accessories = [ "Ключи", "Билеты в кино", "Лекарство" ]
    this.content = null
    function getMoney ( sum ) {
        money -= sum
    }
    this.pay = function ( sum ) {
        getMoney ( sum )
        console.info ( "Осталось денег в кошельке: " + money + " грн" )
        return "Уплачено: " + sum + " грн"
    }
    this.rummage = function () {
        this.content = [ documents, accessories, money  ]
        console.log ( "Протокол обыска. Содержимое сумочки: \n", this.content )
    }
}

var myCase = new Bag()
```

![](https://lh5.googleusercontent.com/4Jq7brKrXTdnSIWkXKK253unS3IbK2L1EA9LpAhq536F3l95uuHCdbFRdm1G4ii92_qzu6P4vwPfSj6zpsfpcMXueiXIdkoSvK93IXX8EsTIgJdB404TqYM5qmScsdkpXL-vwiyGKzdpfQU)

Конструктор **`Bag`** создает объект с приватными свойствами **_money_**, **_documents_** и **_accessories_**

С его помощью создаем объект **myCase** ( "Сумка" )

Поскольку свойства  **_money_**, **_documents_** и **_accessories_** приватные, "сумка закрыта"

Посторонним нет доступа к ее содержимому

Публичное свойство **_content_**  изначально имеет значение  **`null`**

Это все, что вы можете увидеть в закрытой сумке

Если хозяин сумки захочет показать ее содержимое, то оно будет помещено в публичное свойство **_content_** для обозрения

Функция **_getMoney()_** доступа к деньгам  ( приватному свойству **_money_** ) также является приватной, поскольку никто, кроме хозяина, не должен иметь возможность взять деньги из сумки

И есть два публичных метода: 

* **_pay( sum )_** - оплата
* **_rummage()_** - таможенный досмотр

В случае совершения платежа из публичного метода **_pay()_**  вызывается приватный метод **_getMoney()_**, который уменьшает приватное свойство **_money_** на сумму платежа,  после  чего публичный метод  **_pay()_** с чистой совестью возвращает изъятую сумму

В случае таможенного досмотра срабатывает публичный метод  **_rummage()_**, который "выкладывает на обозрение" содержимое сумочки ( помещает его в публичное свойство **_content_** )

Теперь работники таможни могут посмотреть содержимое:

```javascript
console.log ( myCase.content )
```

***

<a name="encapsulation"></a>

## Инкапсуляция

В примере выше мы увидели, что приватные и публичные свойства и методы можно поместить в одну "капсулу" - объект

Это и есть инкапсуляция ( `encapsultion` )

Мы агрегировали под одним именем ( именем объекта ) всю совокупность переменных и функций, определяющих и изменяющих его ( объекта ) состояние

![](https://lh4.googleusercontent.com/EN0tQxvt7R-kjzUeN5hB9m62-mvFeRnTvEZRE4bKI5U9oLJCNRVGFvsRuCaIYgH9t2kGELcMd0LNvKcZGK3LJt1koi-xAZbJz92xRuc0PW5KKeiP1Zg7FMvdwlI6ctT67KzzkdtHpfKakQ8)

***

| :link: https://developer.mozilla.org/ru/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript | :link: http://learn.javascript.ru/internal-external-interface |
|-|-|

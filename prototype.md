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

## ![ico20] prototype

Для создания объекта в JS нам достаточно сделать следующее:

#### ![cap-25] 1

```javascript
var sample = {
    name: "master"
}
```

При этом у нашего объекта "магическим образом" появляется свойство **_`__proto__`_**:

```console
▼ { name: "master" }
    name: "master"
  ► __proto__: Object
```

Это свойство является ссылкой на объект **`prototype`**, который реально существует

внутри встроенного нативного объекта **`Object`**

На мой взгляд, это вполне соотносится с реальностью:

<table><tr><td>можно ли получить наследство от класса "дедушка" ? </td><td>
<img src="https://github.com/garevna/js-course/blob/master/images/lessons/cat-no.gif?raw=true" width="100"/>
</td><td>
Даже кошке понятно, что только конкретный дедушка может оставить вам наследство
</td></tr></table>

Таким образом, **`sample`** наследовал от **`Object`**

Чтобы посмотреть, что же унаследовал **`sample`** от **`Object`**, давайте развернем его свойство **_`__proto__`_** в консоли:

<a name="proto"></a>

```console
▼ { name: "master" }
    name: "master"
  ► __proto__:
      ► constructor: ƒ Object()
      ► hasOwnProperty: ƒ hasOwnProperty()
      ► isPrototypeOf: ƒ isPrototypeOf()
      ► propertyIsEnumerable: ƒ propertyIsEnumerable()
      ► toLocaleString: ƒ toLocaleString()
      ► toString: ƒ toString()
      ► valueOf: ƒ valueOf()
      ► __defineGetter__: ƒ __defineGetter__()
      ► __defineSetter__: ƒ __defineSetter__()
      ► __lookupGetter__: ƒ __lookupGetter__()
      ► __lookupSetter__: ƒ __lookupSetter__()
      ► get __proto__: ƒ __proto__()
      ► set __proto__: ƒ __proto__()
```

Сам "дедушка" **`Object`** не является наследством

Логично, что наследство "дедушки" где-то хранится...

Оно хранится в свойстве **`prototype`** "дедушки" ( объекта **`Object`** )

Проверим:

<a name="prototype"></a>
###### Object.prototype

```console
▼ {constructor: ƒ, __defineGetter__: ƒ, __defineSetter__: ƒ, hasOwnProperty: ƒ, __lookupGetter__: ƒ, …}
  ► constructor: ƒ Object()
  ► hasOwnProperty: ƒ hasOwnProperty()
  ► isPrototypeOf: ƒ isPrototypeOf()
  ► propertyIsEnumerable: ƒ propertyIsEnumerable()
  ► toLocaleString: ƒ toLocaleString()
  ► toString: ƒ toString()
  ► valueOf: ƒ valueOf()
  ► __defineGetter__: ƒ __defineGetter__()
  ► __defineSetter__: ƒ __defineSetter__()
  ► __lookupGetter__: ƒ __lookupGetter__()
  ► __lookupSetter__: ƒ __lookupSetter__()
  ► get __proto__: ƒ __proto__()
  ► set __proto__: ƒ __proto__()
```

Например, "наследство" включает метод **_`hasOwnProperty`_**

Давайте попробуем его использовать:

```javascript
sample.hasOwnProperty( "name" )   // true
```

О-па, мы получили `true`, т.е. метод работает!

Значит, наследство благополучно получено :smile_cat:

:interrobang: зачем нам вообще нужно ключевое слово **`new`** ?

Итак, сделаем выводы:

* "наследство" хранится в свойстве **`prototype`** "дедушки"
* "наследник" получает свойство **`__proto__`**
* свойство **`__proto__`** является ссылкой на объект "наследство" ( **`prototype`** )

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


## ![ico20] Конструктор `Object`


**`Object`** - это "Адам" всех объектов в JS

Корень, от которого все произрастает

Ссылка на его свойство **_`prototype`_** будет последним звеном в любой цепочке прототипов,

перед "жирной точкой" в конце - **`null`**

Однако у вас полная свобода творить

Вы можете создать объект без прототипа, например, так:

```javascript
var obj = Object.create( null )
```

( сразу поставили "жирую точку" )

или так:

```javascript
var obj = {}
obj.__proto__ = null
```

_________________________________________________________________________________________


### ![ico20] Статические свойства `Object`
###### собственные свойства конструктора `Object`

Свойства и методы объекта  **Object**, которые не находятся в свойстве  **`prototype`**, не наследуются экземплярами, и могут быть вызваны только как свойства и методы объекта  **Object**:

```
▼ Object()
    arguments: (...)
  ► assign: ƒ assign()
    caller: (...)
  ► create: ƒ create()
  ► defineProperties: ƒ defineProperties()
  ► defineProperty: ƒ defineProperty()
  ► entries: ƒ entries()
  ► freeze: ƒ freeze()
  ► fromEntries: ƒ fromEntries()
  ► getOwnPropertyDescriptor: ƒ getOwnPropertyDescriptor()
  ► getOwnPropertyDescriptors: ƒ getOwnPropertyDescriptors()
  ► getOwnPropertyNames: ƒ getOwnPropertyNames()
  ► getOwnPropertySymbols: ƒ getOwnPropertySymbols()
  ► getPrototypeOf: ƒ getPrototypeOf()
  ► is: ƒ is()
  ► isExtensible: ƒ isExtensible()
  ► isFrozen: ƒ isFrozen()
  ► isSealed: ƒ isSealed()
  ► keys: ƒ keys()
    length: 1
    name: "Object"
  ► preventExtensions: ƒ preventExtensions()
  ► prototype: {constructor: ƒ, __defineGetter__: ƒ, __defineSetter__: ƒ, hasOwnProperty: ƒ, __lookupGetter__: ƒ, …}
  ► seal: ƒ seal()
  ► setPrototypeOf: ƒ setPrototypeOf()
  ► values: ƒ values()
  ► __proto__: ƒ ()
```

Поскольку они не передаются экземплярам, их называют **_статическими_**

#### ![cap-25] 3

Воспользуемся методом **`Object.create`** для создания нового экземпляра объекта:

```javascript
var sample = Object.create ( { type: "figure" } )
sample.name = "circle"
```

и выведем его в консоль:

```console
▼ { name: "circle" }
    name: "circle"
  ▼ __proto__: 
        type: "figure"
      ► __proto__: Object
```

Как видите, мы опять обошлись без ключевого слова **`new`**, 

и благополучно создали экземпляр **`sample`**, 

у которого первым звеном в цепочке прототипов является ссылка на безымянный объект `{ type: "figure" }`, 

а далее следует ссылка на свойство **`prototype`** конструктора **`Object`**

_________________________________________

#### ![cap-25] 4

Воспользуемся методом **`Object.setPrototypeOf()`**:

```javascript
var sample = {
    name: "circle"
}
var sample = Object.setPrototypeOf (
    sample,
    { type: "figure" }
)
```

Результат будет абсолютно такой же, как в предыдущем примере, и мы опять обошлись без ключевого слова **`new`**

"Похимичим" далее:

```javascript
var test = Object.create ( sample )
test.draw = function () {
    console.log ( this.name )
}
```

Новый экземпляр `test` наследует от объекта `sample` все, включая его цепочку прототипов:

```console
▼ { draw: ƒ }
    draw: ƒ ()
  ▼ __proto__: 
        name: "circle"
      ► __proto__: 
            type: "figure"
          ► __proto__: Object
```

Правда, при этом у нас нет имитации классов ( в цепочке прототипов отсутствует свойство **`constructor`** ) и оператор **`instanceof`** становится бесполезен

Зато все по-честному :wink:

_______________________________________________________________________

### ![ico20] `Object`._`__proto__`_

Выведем в консоль свойство **_`__proto__`_** конструктора **`Object`**

```console
▼ __proto__: ƒ ()
    ► apply: ƒ ()
      arguments: (...)
    ► bind: ƒ ()
    ► call: ƒ ()
      caller: (...)
    ► constructor: ƒ ()
      length: 0
      name: ""
    ► toString: ƒ ()
    ► Symbol(Symbol.hasInstance): ƒ ()
    ► get arguments: ƒ ()
    ► set arguments: ƒ ()
    ► get caller: ƒ ()
    ► set caller: ƒ ()
    ► __proto__: Object
```

а теперь выведем в консоль свойство **`prototype`** конструктора **Function**

```console
▼ prototype: ƒ ()
    ► apply: ƒ ()
      arguments: (...)
    ► bind: ƒ ()
    ► call: ƒ ()
      caller: (...)
    ► constructor: ƒ ()
      length: 0
      name: ""
    ► toString: ƒ ()
    ► Symbol(Symbol.hasInstance): ƒ ()
    ► get arguments: ƒ ()
    ► set arguments: ƒ ()
    ► get caller: ƒ ()
    ► set caller: ƒ ()
    ► __proto__: Object
```

Очевидно, что **Object** наследует от **Function**, что логично, поскольку **Object** - это конструктор, т.е. функция

```javascript
console.dir ( Object.__proto__.constructor.name )
// Function
```

При этом объект **Function.prototype** наследует от **Object** 

( свойство **`Function.prototype.__proto__`** является ссылкой на **`Object.prototype`** )

Вот такие "сиамские близнецы" :wink:

| | ссылка на |
|-|-| 
| `Object.__proto__` | `Function.prototype` |
| `Function.prototype.__proto__` | `Object.prototype` |


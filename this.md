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


## ![ico20] this

Итак, мы уже поняли, что любая функция в JS является конструктором по своей сути, поскольку имеет контейнер для "наследства" - свойство **`prototype`**

Но что еще мы знаем о функциях JS ?

Мы знаем, что в момент вызова у них появляется ссылка на контекст вызова - **`this`**

Вы заметили, что в примере выше внутри функции **_`say`_** использовано это ключевое слово ?

Сама функция **_`say`_** находится внутри объекта **`prototype`** функции **`Sigma`**

Давайте изменим функцию **_`say`_**, не трогая все остальное:

```javascript
Sigma.prototype.say = function () {
    console.log ( "My name is ", this.name )
}
```

и добавим объекту **`obj`** свойство **_`name`_**:

```javascript
obj.name = "Google"
```

Теперь вызовем метод **_`say`_**, который унаследовал объект **`obj`**:

```javascript
obj.say()
```

###### Результат в консоли:

```
My name is  Google
```

Тыц, _`this.name`_ оказался "Google" !

т.е. `this` является ссылкой на **`obj`** !

Это как?

Да все правильно и закономерно:

* во-первых, метод **_`say`_** доступен объекту **`obj`**, потому что унаследован
* а во-вторых, при вызове

```javascript
obj.say()
```

мы конкретно указали контекст вызова

Другими словами, когда один из наследников вызывает унаследованный метод, то контекстом вызова этого метода будет данный конкретный наследник

Кто вызвал - на того и покажет **`this`** внутри метода

Ведь **`this`** - это же ссылка на **контекст вызова**

То есть каждый наследник может попользоваться, и в момент, когда он пользуется, этот метод принадлежит ему

ферштейн? ![wink-25]


# 🎓 Оператор ```in```

    Операнд слева -  строка, содержащая имя свойства
    Операнд справа - объект, в котором проверяется наличие свойства
    Возвращает true, если указанное свойство есть в объекте

```javascript
var obj = {
     name: "google",
     category: "API",
     type: "service"
}

"name" in obj     // true
"age" in obj      // false
```
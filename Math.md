# 🎓 Объект *Math*

Встроенный нативный объект `Math` является библиотекой математических функций
>```javascript
>Объект Math не является конструктором, 
>т.е. с его помощью нельзя создать новый экземпляр 
>( к нему не применим оператор new )
>Попытка вызвать его с оператором new 
>приведет к генерации исключения: 
>⛔️ Uncaught TypeError: Math is not a constructor
>```

Каждая функция - это статический метод объекта `Math`, и может быть вызвана только как метод объекта `Math`

☕
```javascript
Math.random ()             // возвращает случайное число от 0 до 1
Math.pow ( num, degree )   // возвращает число num, возведенное в степень degree
Math.cbrt ( num )          // возвращает квадратный корень из числа num
Math.log ( num )           // возвращает натуральный логарифм числа num
```
[🔗 w3schools](https://www.w3schools.com/jsref/jsref_obj_math.asp)
[🔗 MDN](https://developer.mozilla.org/uk/docs/Web/JavaScript/Reference/Global_Objects/Math)

## 📖 Округление чисел

Для округления чисел в объекте `Math` есть три метода:
```javascript
Math.round ( num )  // округляет до ближайшего целого
Math.ceil ( num )   // возвращает наименьшее целое, которое больше или равно *num*
Math.floor ( num )  // возвращает наибольшее целое, которое меньше или равно *num*
```
Одинаковый результат они вернут только в случае, когда *num* - целое число

>В ES6 появился метод 
>```javascript
>Math.trunc ( num )
>```
>позволяющий получить целую часть числа
>```javascript
>Math.trunc ( 5.99 )   // вернет 5
>```

☕ 1
```javascript
console.log ('round: ', Math.round ( 5.45 ) )
console.log ('ceil: ', Math.ceil ( 5.45 ) )
console.log ('floor: ', Math.floor ( 5.45 ) )
```
Результат:
```javascript
round:  5
ceil:  6
floor:  5
```
☕ 2
```javascript
console.log ('round: ', Math.round ( 5.5 ) )
console.log ('ceil: ', Math.ceil ( 5.5 ) )
console.log ('floor: ', Math.floor ( 5.5 ) )
```
Результат:
```javascript
round:  6
ceil:  6
floor:  5
```
☕ 3
```javascript
console.log ('round: ', Math.round ( 5 ) )
console.log ('ceil: ', Math.ceil ( 5 ) )
console.log ('floor: ', Math.floor ( 5 ) )
```
Результат:
```javascript
round:  5
ceil:  5
floor:  5
```
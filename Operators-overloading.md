# Перегрузка операторов

C++ позволяет для собственных составных типов данных использовать стандартные **операторы** языка путём их переопределения в виде методов класса (структуры) или свободных функций. В соответствие со стандартом языка C++17, могут быть переопределены следующие операторы: `=`, `+`, `+=`, `-`, `-=`, `*`, `*=`, `/`, `/=`, `%`, `%=`, `++`, `--`, `&`, `&=`, `|`, `|=`, `^`, `^=`, `~`, `<<`, `<<=`, `>>`, `>>=`, `>`, `<`, `>=`, `<=`, `==`, `!=`, `()`, `[]`, `&&`, `||`, `->`, `->*`, `,`.

### Операторы, связанные с арифметическими действиями

<table>
<thead>
<tr>
<th>Оператор</th>
<th>В виде метода</th>
<th>В виде функции</th>
</tr>
</thead>
<tdoby>
<tr>
<td>

Унарный плюс `+`

</td><td>

```c++
T T::operator+() const
```

</td><td>

```c++
T operator+(const Type& obj)
```

</td></tr>
<tr>
<td>

Унарный минус `-`

</td><td>

```c++
T T::operator-() const
```

</td><td>

```c++
T operator-(const Type& obj)
```

</td></tr>
<tr><td colspan='3'>

Применяются к числовым объектам. По аналогии с привычным поведением для _фундаментальных числовых типов_, **унарный плюс** возвращает копию собственного значения, а **унарный минус** - значение, противоположное своему операнду. Второй оператор может быть полезен для таких объектов, как вектора и/или матрицы, для более краткой записи выражения `-1 * my_var`. Поскольку ожидается, что значение операнда не поменяется, то при реализации в виде свободной функции используется _констнтная ссылка_ в списке параметров.

```c++
T var1, var2;
var2 = +var1;
T var3 = -var1;
```

</td></tr>
<tr>
<td>

Префиксный инкремент
`++`

</td><td>

```c++
T& T::operator++()
```

</td><td>

```c++
T& operator++(T& obj)
```

</td></tr>
<tr>
<td>

Префиксный декремент
`--`

</td><td>

```c++
T& T::operator--()
```

</td><td>

```c++
T& operator--(T& obj)
```

</td></tr>
<tr>
<td>

Постфиксный инкремент
`++`

</td><td>

```c++
T& T::operator++(int)
```

</td><td>

```c++
T& operator++(T& obj, int)
```

</td></tr>
<tr>
<td>

Постфиксный декремент
`--`

</td><td>

```c++
T& T::operator--(int)
```

</td><td>

```c++
T& operator--(T& obj, int)
```

</td></tr>
<tr><td colspan='3'>

Второй параметр (**int**) в постфиксных операторах является **фиктивным** параметром, реализованным специально для операций инкремента/декремента.

```c++
T var1, var2;
var1++;
var2 = var1--;
```

</td></tr>
<tr>
<td>

Сложение
`+`

</td><td>

```c++
T T::operator+(const T2& rhs)
```

</td><td>

```c++
T operator+(const T& lhs, const T2&rhs)
```

</td></tr>
<tr>
<td>

Вычитание
`-`

</td><td>

```c++
T T::operator-(const T2& rhs)
```

</td><td>

```c++
T operator-(const T& lhs, const T2&rhs)
```

</td></tr>
<tr>
<td>

Умножение
`*`

</td><td>

```c++
T T::operator*(const T2& rhs)
```

</td><td>

```c++
T operator*(const T& lhs, const T2&rhs)
```

</td></tr>
<tr>
<td>

Деление
`/`

</td><td>

```c++
T T::operator/(const T2& rhs)
```

</td><td>

```c++
T operator/(const T& lhs, const T2&rhs)
```

</td></tr>
<tr>
<td>

Взятие остатка
`%`

</td><td>

```c++
T T::operator%(const T2& rhs)
```

</td><td>

```c++
T operator%(const T& lhs, const T2&rhs)
```

</td></tr>
<tr><td colspan='3'>

Соответствующий второму операнду параметр (**rhs**) может быть любого типа (обозначен как **T2**), в том числе и совпадать с основным типом **T**.

```c++
T var1;
double scale = 24.5;
T var2 = var1 * scale;
```

</td></tr>
<tr>
<td>

Побитовая инверсия
`~`

</td><td>

```c++
T T::operator~()
```

</td><td>

```c++
T operator~(const T& obj)
```

</td></tr>
<tr><td colspan='3'>

Для целочисленных типов данный оператор выполняет операцию побитового инвертирования - значение каждого бита меняется на противоположное. Для собственных типов, особенно в численном моделировании, данный оператор может упростить запись действий для получения "обратного" значения некого числового объекта (если оно, конечно же, математически определено). Для примера, если вы реализовали тип для работы с квадратными матрицами, то, в зависимости от потребностей, перегрузку данного оператора можно использовать для получения транспонированной или обратной матрицы.

</td></tr>
<tr>
<td>

Побитовое И
`&`

</td><td>

```c++
T T::operator&(const T2& rhs)
```

</td><td>

```c++
T operator&(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

Побитовое ИЛИ
`|`

</td><td>

```c++
T T::operator|(const T2& rhs)
```

</td><td>

```c++
T operator|(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

Побитовое исключающее ИЛИ
`^`

</td><td>

```c++
T T::operator^(const T2& rhs)
```

</td><td>

```c++
T operator^(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

Побитовый сдвиг влево
`<<`

</td><td>

```c++
T T::operator<<(const T2& rhs)
```

</td><td>

```c++
T operator<<(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

Побитовый сдвиг вправо
`>>`

</td><td>

```c++
T T::operator>>(const T2& rhs)
```

</td><td>

```c++
T operator>>(const T& lhs, const T2& rhs)
```

</td></tr>

</tbody>
</table>

### Операторы, выполняющие присвоение

<table>
<thead>
<tr>
<th>Оператор</th>
<th>В виде метода</th>
<th>В виде функции</th>
</tr>
</thead>
<tdoby>
<tr>
<td>

Присвоение `=`

</td><td>

```c++
T& T::operator=(const T2& obj)
```

</td><td>

**Не определяется** через свободную функцию

</td></tr>
<tr><td colspan='3'>

Оператор присвоения имеет две специальные формы при использовании с объектами того же типа:
```c++
// Копирующее присвоение
T& T::operator=(const T& obj)

// Перемещающее присвоение
T& T::operator=(T&& obj)
```
В остальных случаях на тип **T2** не накладывается никаких ограничений.

</td></tr>
<tr>
<td rowspan='10'>

Комбинированные присвоения: <br/> `+=` <br/> `-=` <br/> `*=` <br/> `/=` <br/> `%=` <br/> `&=` <br/> `|=` <br/> `^=` <br/> `<<=` <br/> `>>=` 

</td><td>

```c++
T& T::operator+=(const T2& rhs)
```

</td><td>

```c++
T& operator+=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator-=(const T2& rhs)
```

</td><td>

```c++
T& operator-=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator*=(const T2& rhs)
```

</td><td>

```c++
T& operator*=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator/=(const T2& rhs)
```

</td><td>

```c++
T& operator/=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator%=(const T2& rhs)
```

</td><td>

```c++
T& operator%=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator&=(const T2& rhs)
```

</td><td>

```c++
T& operator&=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator|=(const T2& rhs)
```

</td><td>

```c++
T& operator|=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator^=(const T2& rhs)
```

</td><td>

```c++
T& operator^=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator<<=(const T2& rhs)
```

</td><td>

```c++
T& operator<<=(const T& lhs, const T2& rhs)
```

</td></tr>
<tr>
<td>

```c++
T& T::operator>>=(const T2& rhs)
```

</td><td>

```c++
T& operator>>=(const T& lhs, const T2& rhs)
```

</td></tr>

</tbody>
</table>
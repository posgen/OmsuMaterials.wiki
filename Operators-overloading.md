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

Составные присвоения: <br/> `+=` <br/> `-=` <br/> `*=` <br/> `/=` <br/> `%=` <br/> `&=` <br/> `|=` <br/> `^=` <br/> `<<=` <br/> `>>=` 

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

### Операторы сравнения и логические операторы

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

Равенство `==`

</td><td>

```c++
bool T::operator==(const T2& rhs) const
```

</td><td>

```c++
bool operator==(const T& lhs, 
                const T2& rhs) const
```

</td></tr>
<tr>
<td>

Неравенство `!=`

</td><td>

```c++
bool T::operator!=(const T2& rhs) const
```

</td><td>

```c++
bool operator!=(const T& lhs, 
                const T2& rhs) const
```

</td></tr>
<tr>
<td>

Меньше `<`

</td><td>

```c++
bool T::operator<(const T2& rhs) const
```

</td><td>

```c++
bool operator<(const T& lhs, 
               const T2& rhs) const
```

</td></tr>
<tr>
<td>

Больше `>`

</td><td>

```c++
bool T::operator>(const T2& rhs) const
```

</td><td>

```c++
bool operator>(const T& lhs, 
               const T2& rhs) const
```

</td></tr>
<tr>
<td>

Меньше или равно `<=`

</td><td>

```c++
bool T::operator<=(const T2& rhs) const
```

</td><td>

```c++
bool operator<=(const T& lhs, 
                const T2& rhs) const
```

</td></tr>
<tr>
<td>

Больше или равно `>=`

</td><td>

```c++
bool T::operator>=(const T2& rhs) const
```

</td><td>

```c++
bool operator>=(const T& lhs, 
                const T2& rhs) const
```

</td></tr>
<tr>
<td>
Логическое НЕ `!`

</td><td>

```c++
bool T::operator!() const
```

</td><td>

```c++
bool operator!(const T& obj) const
```

</td></tr>
<tr>
<td>
Логическое И `&&`

</td><td>

```c++
bool T::operator&&(const T2& rhs) const
```

</td><td>

```c++
bool operator&&(const T& lhs, 
                const T2& rhs) const
```

</td></tr>
<tr>
<td>
Логическое ИЛИ `||`

</td><td>

```c++
bool T::operator||(const T2& rhs) const
```

</td><td>

```c++
bool operator||(const T& lhs, 
                const T2& rhs) const
```

</td></tr>
<tr><td colspan='3'>

**Предупреждение**. Если требуется использовать собственный тип **T** в контекстах, где требуется логическое знаение, вместо переопределения трёх последних операторов, предпочтительнее определить преобразование к типу **bool** (чуть далее в данное справке). Тогда стандартные логические операторы будут ожидаемо работать без их явной перегрузки.

Иногда есть соблазн использовать унарный оператор `!` для определения какой-нибудь математической операции в собственном типе. Чтобы он уже не логическим был, а возвращал какое-нибудь значение. Общий совет здесь такой: если вы единственный человек, который понимет смысл переопределённого оператора, то перегрузку делать не стоит. Лучше предпочесть отдельный метод с прозрачным именованием. 

</td></tr>

</tbody>
</table>


### Другие полезные операторы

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

Функциональный вызов `()`

</td><td>

```c++
T2 T::operator()(arguments...) const
```

</td><td>

**Не определяется** через свободную функцию

</td></tr>
<tr>
<tr><td colspan='3'>

Позволяет объектам типа **T** мимикрировать под обычные функции. Такие объекты называют _функциональными_. Помимо содержания в себе некоторого вычислительного алгоритма с возвратом значения (то есть - некой функции), они позволяют сохранять/менять дополнительное состояние, влияющее на результат работы алгоритма. Для примера, функциональный объект для линейной функции `y(x) = ax + b`:

```c++
class LinearFn
{
public:
  double a, b;

  double operator()(double x)
  { return a * x + b; }
};

LinearFn fn_2_3 = {2.0, 3.0};
LinearFn fn_n4_8 = {-4.0, 8.0};

std::cout << "fn_2_3(5) = " << fn_2_3(5) << std::endl;
std::cout << "fn_2_3(-1.5) = " << fn_2_3(-1.5) << std::endl;
std::cout << "fn_n4_8(5) = " << fn_n4_8(5) << std::endl;
```

</td></tr>
<tr>
<td>

Оператор индексации `[]`

</td><td>

```c++
TR& T::operator[](TI index)
```

</td><td>

**Не определяется** через свободную функцию

</td></tr>
<tr><td colspan='3'>

Как правило, оператор индексации применяется к типам, которые создаются для хранения некоторого набора значений другого типа. К таким относятся все возможные контейнеры. Для примера: динамические массивы (в виде классов, не специальные типы языка), списки, ассоциативные массивы. Выше под **TR** понимается тип хранимого значения, а буква **R** указывает на то, что оператор возвращает ссылку на конкретный элемент (объект) хранимого набора. Под **TI** - понимается тип, определяющий индекс. 

</td></tr>
<tr>
<td>

Оператора косвенного обращения `*`
</td><td>

```c++
TR& T::operator*() 
```

</td><td>

TR& operator*(T obj)

</td></tr>
<tr><td colspan='3'>

Он же - оператор _разыменования_. Унарный оператор, который который применяется для подражания работе с указателями (если не менять его семантику). Должен возвращать ссылку на объект (тип **TR**), который скрывает объект типа **T**. Полезен при создании собственных обёрток над динамическими объектами C++:

```c++
class AutoIntPtr
{
public:
  AutoIntPtr(int *obj) : dyn_onj_{obj}
  {}

  ~AutoIntPtr()
  { delete dyn_obj_; }

  int& operator*()()
  { return *dyn_obj_; }
private:
  int *dyn_obj_;
};

AutoIntPtr obj1{new int};
*obj1 = 567;
std::cout << "obj1 refer to " << *obj1 << " int value" << std::endl;

AutoIntPtr obj2{new int{101}};
std::cout << "obj2 refer to " << *obj2 << " int value" << std::endl;
*obj2 += -88;
std::cout << "now obj2 refer to " << *obj2 << " int value" << std::endl;
```

Не сказать, что очень содержательный пример, но автоматическое удаление динамического объекта при выходе из области видимости продемонстрировать способен.

</td></tr>

</tbody>
</table>
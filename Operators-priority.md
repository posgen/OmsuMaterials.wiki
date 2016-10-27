<table>
<thead>
<tr>
<th></th>
<th>Оператор</th>
<th>Что делает?</th>
<th>Ассоциативность</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td><strong>::</strong></td>
<td>Разрешение области видимости <strong>(C++)</strong></td>
<td>слева направо</td>
</tr>
<tr>
<td rowspan="7">2</td>
<td>
<strong>value++</strong>
</td>
<td>
Постфиксный инкремент
</td>
<td rowspan="7">слева направо</td>
</tr>
<tr>
<td>
<strong>value--</strong>
</td>
<td>
Постфиксный декремент
</td>
</tr>
<tr>
<td>
<strong>fun()</strong>
</td>
<td>
Вызов функции
</td>
</tr>
<tr>
<td>
<strong>arr[]</strong>
</td>
<td>
Индексация
</td>
</tr>
<tr>
<td>
<strong>.</strong>
</td>
<td>
Доступ к членам (полям и методам) экземпляра структуры или класса
</td>
</tr>
<tr>
<td>
<strong>-&gt;</strong>
</td>
<td>
Доступ к членам экземпляра структуры или класса через указатель
</td>
</tr>
<tr>
<td>
<strong>type() &nbsp; type{}</strong>
</td>
<td>
Приведение типов в функциональном стиле <strong>(C++)</strong>
</td>
</tr>
<tr>
<td rowspan="12">3</td>
<td>
<strong>++value</strong>
</td>
<td>
Префиксный инкремент
</td>
<td rowspan="12">справа налево</td>
</tr>
<tr>
<td>
<strong>--value</strong>
</td>
<td>
Префиксный декремент
</td>
</tr>
<tr>
<td>
<strong>sizeof</strong>
</td>
<td>
Оператор определения размера
</td>
</tr>
<tr>
<td>
<strong>+value</strong>
</td>
<td>
Унарный плюс
</td>
</tr>
<tr>
<td>
<strong>-value</strong>
</td>
<td>
Унарный минус
</td>
</tr>
<tr>
<td>
<strong>*p</strong>
</td>
<td>
Разыменование указателя
</td>
</tr>
<tr>
<td>
<strong>&amp;var</strong>
</td>
<td>
Взятие адреса переменной
</td>
</tr>
<tr>
<td>
<strong>(type)</strong>
</td>
<td>
Приведение типов в стиле языка C
</td>
</tr>
<tr>
<td>
<strong>new &nbsp; new[]</strong>
</td>
<td>
Получение блока динамической памяти от ОС <strong>(C++)</strong>
</td>
</tr>
<tr>
<td>
<strong>delete<br>delete[]</strong>
</td>
<td>
Возврат блока динамической памяти ОС <strong>(C++)</strong>
</td>
</tr>
<tr>
<td>
<strong>!</strong>
</td>
<td>
Логическое отрицание (NOT)
</td>
</tr>
<tr>
<td>
<strong>~</strong>
</td>
<td>
Побитовое отрицание
</td>
</tr>
<tr>
<td>4</td>
<td><strong>.* &nbsp;&nbsp;&nbsp; -&gt;*</strong></td>
<td>Указатель на член экземпляра структуры или класса <strong>(C++)</strong></td>
<td>справа налево</td>
</tr>
<tr>
<td>5</td>
<td><strong>* / %</strong></td>
<td>Умножение, деление, остаток от деления</td>
<td>слева направо</td>
</tr>
<tr>
<td>6</td>
<td><strong>+ -</strong></td>
<td>Сложение, вычитание</td>
<td>слева направо</td>
</tr>
<tr>
<td>7</td>
<td><strong>&lt;&lt; &nbsp;&nbsp; &gt;&gt;</strong></td>
<td>Побитовый сдвиг влево / вправо</td>
<td>слева направо</td>
</tr>
<tr>
<td>8</td>
<td>
<strong>&lt; &nbsp;&nbsp; &lt;=</strong><br><strong>&gt; &nbsp;&nbsp; &gt;=</strong>
</td>
<td>Сравнение: меньше, меньше либо равно, больше, больше либо равно</td>
<td>слева направо</td>
</tr>
<tr>
<td>9</td>
<td>
<strong>==</strong><br><strong>!=</strong>
</td>
<td>Проверка на равенство<br>Проверка на неравенство</td>
<td>слева направо</td>
</tr>
<tr>
<td>10</td>
<td><strong>&amp;</strong></td>
<td>Побитовое И</td>
<td>слева направо</td>
</tr>
<tr>
<td>11</td>
<td><strong>^</strong></td>
<td>Побитовое исключающее ИЛИ (XOR)</td>
<td>слева направо</td>
</tr>
<tr>
<td>12</td>
<td><strong>|</strong></td>
<td>Побитовое ИЛИ</td>
<td>слева направо</td>
</tr>
<tr>
<td>13</td>
<td><strong>&amp;&amp;</strong></td>
<td>Логическое И</td>
<td>слева направо</td>
</tr>
<tr>
<td>14</td>
<td><strong>||</strong></td>
<td>Логическое ИЛИ</td>
<td>слева направо</td>
</tr>
<tr>
<td rowspan="6">15</td>
<td>
<strong>? :</strong>
</td>
<td>
Условный тернарный оператор
</td>
<td rowspan="6">справа налево</td>
</tr>
<tr>
<td>
<strong>=</strong>
</td>
<td>
Присваивание значения переменным
</td>
</tr>
<tr>
<td>
<strong>+= &nbsp;&nbsp; -=</strong>
</td>
<td>
Составное присваивание: сложение, вычитание
</td>
</tr>
<tr>
<td>
<strong>*= &nbsp; \= &nbsp; %= </strong>
</td>
<td>
Составное присваивание: умножение, деление, взятие остатка
</td>
</tr>
<tr>
<td>
<strong>&lt;&lt;= &nbsp;&nbsp; &gt;&gt;=</strong>
</td>
<td>
Составное присваивание: сдвиги влево / вправо
</td>
</tr>
<tr>
<td>
<strong>&amp;= &nbsp; |= &nbsp; ^=</strong>
</td>
<td>
Составное присваивание: побитовые операции
</td>
</tr>
<tr>
<td>16</td>
<td><strong>,</strong></td>
<td>Группировка выражений</td>
<td>слева направо</td>
</tr>
</tbody>
</table>
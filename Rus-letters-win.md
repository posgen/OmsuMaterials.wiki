# Настройка печати и ввода русского текста в командной строке

Из-за особенностей кодировки текстовых символов в операционных системах семейства Windows, в программах на C/C++ нужно сделать дополнительные манипуляции. Они связаны во-первых, с добавление специальной библиотеки и использованием функций из неё:

```c++
#include <windows.h>
```

А во-вторых, требуется изменить свойства программы, представляющей команную строку.

Рассмотрим такой пример:

```c++
#include <iostream>

using namespace std;

int main()
{
  cout << "Нам всё даётся очень легко!" << endl;
}
```
Она же на языке C:
```c
#include <stdio.h>

int main()
{
  printf("Нам всё даётся очень легко!");
}
```
Если скомпилировать эту программу с ОС Windows, то результат будет следующим:
![dev-c++: страница загрузки](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/4wiki/rus_letters_cpp_win_2.png)
<p align="center">Рис. 1 Печать русского текста в командной строке по умолчанию.</p>

Одни непонятные символы. Связано это с тем, что файл с исходным кодом находится в кодировке CP1251 (в ОС Windows она включает в себя кириллицу), а командная строка мало того, что по умолчанию использует кодировку CP866. Так ещё и шрифт по умолчанию не умеет показывать CP1251. Кодировку можно поменять програмно, шрифт - руками в настройках. Для этого на окне командной строки кликаем _правой кнопкой мыши_ и выбираем пункт меню - **Свойства** (рис. 1). В появляющемся окошке со свойствами выбираем вкладку "Шрифт" (рис. 2):
![dev-c++: страница загрузки](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/4wiki/rus_letters_cpp_win_3.png)
<p align="center">Рис. 2 Вкладка со свойствами шрифта командной строки.</p>

И во вкладке меняем шрифт с "Точечные шрифты" на "Lucida Console" (рис. 3).

![dev-c++: страница загрузки](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/4wiki/rus_letters_cpp_win_4.png)
<p align="center">Рис. 3 Выбор шрифта в комндной строке.</p>

После этого меняем исходный код программы на 
```c++
#include <iostream>
#include <windows.h>

using namespace std;

int main()
{
  SetConsoleCP(1251);
  SetConsoleOutputCP(1251);

  cout << "Нам всё даётся очень легко!" << endl;
}
```
Версия на языке C:
```c
#include <stdio.h>
#include <windows.h>

int main()
{
  SetConsoleCP(1251);
  SetConsoleOutputCP(1251);

  printf("Нам всё даётся очень легко!");
}
```
Сделанные изменения: подключили стандартную библиотеку для ОС Windows, и вызвали две функции - **SetConsoleCP** и **SetConsoleOutputCP** для программного задания нужной кодировки. Этими двумя функциями мы установили одинаковую кодировку как для текста, который будет напечатан в командной строке, так и для текста, которой может вводиться с неё. Они должны идти **первой попытки печати текста**. Результат будет следующий:
![dev-c++: страница загрузки](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/4wiki/rus_letters_cpp_win_6.png)
<p align="center">Рис. 6 Успешная печать русского текста в командной строке.</p>

### Бонус

Продемонстрируем ввод текста в командной строке и его печать.

```c++
#include <iostream>
#include <string>
#include <windows.h>

using namespace std;

int main()
{
  SetConsoleCP(1251);
  SetConsoleOutputCP(1251);

  string word;
  cout << "Введите слово: ";
  cin >> word;

  cout << "Вы ввели: " << word << endl;
}
```
Версия на C:
```c
#include <stdio.h>
#include <windows.h>

int main()
{
  SetConsoleCP(1251);
  SetConsoleOutputCP(1251);

  char word[80];
  printf("Введите слово: ");
  scanf("%80s", word);

  printf("Вы ввели: %s", word);
}
```
# Настройка Codeblocks IDE в Windows

Написание программ на языке C++ значительно упрощается при использовании специальных **сред разработки** (точнее: интегрированная среда разработки, от англ. integrated development environment - IDE). Такие среды с одной стороны выступают как текстовые редакторы, предоставляя полсветку синтаксиса для языка программирования, с другой - как система сборки программы (компиляция исходного кода и получение исполняемого файла).

## Установка Codeblocks

Для языков C/C++ одной из таких сред является Codeblocks. Это свободно распостраняемая среда, не требующая оплат или получения лицензий при её использовании. Основной сайт данной IDE  [находится тут](http://www.codeblocks.org). На нём находим кликаем по ссылке "Downloads", а затем по - "Download the binary release" (рис. 1).

![codeblocks: страница загрузки](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_install_win_1.png)
<p align="center">Рис. 1 Страница загрузки Codeblocks IDE</p>

Для операционных систем Windows (начиная с XP и заканчивая 10-ой) на странице загрузки ищем файл **codeblocks-16.01mingw-setup.exe** и нажимаем рядом на ссылку "Sourceforge.net" (рис. 2). Указанный установочный файл кроме самой среды разработки содержит ещё и компилятор gcc для языков C/C++. 

![codeblocks: файл загрузки](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_install_win_2.png)
<p align="center">Рис. 2 Выбор установочного файла</p>

> <b>Актуальную версию среды Codeblocks</b> для Windows также можно [загрузить отсюда](https://yadi.sk/d/f_IKAwcXKB2M7A).

Установка самой среды не должна вызвать проблем, основные шаги проиллюстрированы далее.

![codeblocks: установка-1](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_install_win_3.png)
<p align="center">Рис. 3 Начало установки</p>

![codeblocks: установка-2](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_install_win_3.png)
<p align="center">Рис. 4 Принимаем лицензию</p>

![codeblocks: установка-3](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_install_win_5.png)
<p align="center">Рис. 5 Выбор типа установки - для первого раза выбираем "Full"</p>

![codeblocks: установка-4](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_install_win_6.png)
<p align="center">Рис. 6 Выбор места на диске, куда будет установлена программа</p>

## Первый запуск и настройка

После успешной установки и запуска среды разработки, её стартовый экран выглядит так:

![codeblocks: настройка-1](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_1.png)
<p align="center">Рис. 7 Начальная страница Codeblocks</p>

Обычно, при разработке программ с помощью IDE оперируют понятием **проекта**. Под ним понимается директория с собственным именем, в котором собраны все необходимые файлы: исходный код программы, настройки проекта / компиляторы, выходной исполняемый файл. Для создания нового проекта в Codeblocks следует выбрать через меню: "File" -> "New" -> "Project..." (или кликнуть по ссылке "Create a new project" на стартовом экране).

![codeblocks: настройка-2](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_2.png)
<p align="center">Рис. 8 Создание нового проекта</p>

Далее нужно выбрать тип создаваемого приложения. Нас интересует "Console application" - это программы, предназначенные для выполнения в командной строке (консоли).

![codeblocks: настройка-3](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_3.png)
<p align="center">Рис. 9 Выбор типа приложения</p>

Далее следует выбор языка. Указываем C++.

![codeblocks: настройка-4](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_4.png)
<p align="center">Рис. 10 Выбор языка программирования</p>

На следующем шаге придумываем имя проекта ("Project title"). Оно же будет использовано в качестве имени директории, в которой будут находиться все файлы данного проекта. Так же следует указать место, где будет создана новая директория - поле "Folder to create project in". Остальные поля - будут установлены автоматически.

![codeblocks: настройка-5](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_5.png)
<p align="center">Рис. 11 Указание имени и места расположения проекта</p>

Далее идёт выбор компилятора. Ничего не трогаем, оставляя настройки по умолчанию. Кроме того, на данном шаге имеется возможность сменить директории, где будут сохраняться исполняемые файлы программы, но эти поля лучше пока оставлять неизменными.

![codeblocks: настройка-6](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_6.png)
<p align="center">Рис. 12 Выбор компилятора и выходных директорий</p>

После клика по кнопке "Finish", Codeblocks откроет только что созданный проект. Слева будет видна структура проекта - входящие в него директории и файлы (окно "Management"). Следуем инструкции на рис. 13.

![codeblocks: настройка-7](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_7.png)
<p align="center">Рис. 13 Первый взгляд на созданный проект</p>

После раскрытия директории "Sources" и двойного клика на файле "main.cpp" мы увидим шаблонный код, который среда добавила по умолчанию.

![codeblocks: настройка-8](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_8.png)
<p align="center">Рис. 14 Консольная программа, создаваемая по умолчанию Codeblocks'ом</p>

Теперь надо скомпилировать и запустить программу. Для этого предназначены три кнопки, показанные на рис. 15.

![codeblocks: настройка-9](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_9_1.png)
<p align="center">Рис. 15 Блок кнопок компиляции и запуска программ</p>

Слева направо предназначение трёх выделенных кнопок следующее:
1. Компиляция и сборка исполняемого файла (*.exe в Windows-среде).
2. Запуск программы.
3. Компиляция, сборка и немедленный запуск.
Иллюстрация выше сказанного:

![codeblocks: настройка-10](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_9_2.png)
<p align="center">Рис. 16 Блок кнопок компиляции и запуска программ - кто за что отвечает</p>

После нажатия первой кнопки ("Build", №1 в списке выше) снизу будет выведено сообщение об успешной компиляции.

![codeblocks: настройка-11](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_10.png)
<p align="center">Рис. 17 Успешная компиляция программы</p>

Обратите внимание на вкладку "Build log" - здесь можно увидеть все команды, которые запускает IDE для сборки программы. Если хочется в первой программе напечатать сообщение на русском языке, то придётся немного изменить код программы - рис. 18.

![codeblocks: настройка-12](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_11.png)
<p align="center">Рис. 18 Первая программа, дубль два</p>

Что будет в случае неуспешной компиляции можно увидеть, намеренно создав ошибку в программе. Скажем, заменив "return " на "xreturn", попытка компиляции закончится следующим образом:

![codeblocks: настройка-13](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_12.png)
<p align="center">Рис. 19 Пример компиляции с ошибкой</p>

Сообщения об ошибках печатаются во вкладке "Build messages" окна "Logs & others".

### Рекомендация: настройка флагов компилятора

Для правильного освоения современного C++ стоит добавить две полезные опции к компилятору. Для этого в верхнем меню следует выбрать "Settings" -> "Compiler...".

![codeblocks: настройка-14](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_13.png)
<p align="center">Рис. 20 Установка настроек компилятора - 1</p>

В открывшемся окне, на вкладке "Compiler settings" стоит выбрать 2 опции - "Have g++ follow the C++11 ISO C++ language standard..." и "Enable all common compiler warnings...".

![codeblocks: настройка-15](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/codeblocks/codeblocks_first_run_14.png)
<p align="center">Рис. 21 Установка настроек компилятора - 2</p>
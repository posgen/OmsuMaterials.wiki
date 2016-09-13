# Настройка Dev-C++ IDE в Windows

Данная среда является одной из альтернативных IDE для Codeblocks.

## Установка среды

Загрузить среду Dev-C++ можно по [адресу](https://sourceforge.net/projects/orwelldevcpp/). На странице находим кнопку "Download", кликаем, загружаем.

![dev-c++: страница загрузки](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_install_1.png)
<p align="center">Рис. 1 Страница загрузки Dev-C++ IDE</p>

Далее ищем место, куда сохранился скачанный файл и устанавливаем среду.

![dev-c++: установка1](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_install_2.png)
<p align="center">Рис. 2 Для начала выбираем язык для программы-установщика</p>

![dev-c++: установка2](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_install_3.png)
<p align="center">Рис. 3 Принимаем пользовательское соглашение</p>

![dev-c++: установка3](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_install_4.png)
<p align="center">Рис. 4 Тип установки - при отсутствии тяги к экспериментам и ручной настройке, выбираем "Full"</p>

![dev-c++: установка4](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_install_5.png)
<p align="center">Рис. 5 Выбираем место на диске, куда будет установлена среда</p>

![dev-c++: установка5](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_install_6.png)
<p align="center">Рис. 6 Квест по установке успешно пройден</p>

## Первый запуск и настройка

При первом запуске Dev-C++ IDE попросит выбрать язык интерфейса.

![dev-c++:настройка1](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_1.png)
<p align="center">Рис. 7 Выбор языка интерфейса</p>

Для данного руководства был всё-таки оставлен английский язык, однако русский в списке поставляемых тоже имеется. Затем настройщик среды предлагает поиграться с иконками, шрифтами и цветами среды.

![dev-c++:настройка2](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_2.png)
<p align="center">Рис. 8 Настройка внешнего вида</p>

Логично согласиться на настройки по умолчанию, не понравится - позже измените.

При первом запуске для написания этой заметки на Windows 7 программа предложила некоторую директорию удалить и создать новую. Если получили аналогичное сообщение - следуем рекоммендации.

![dev-c++:настройка3](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_3.png)
<p align="center">Рис. 9 Программа чего-то перезаписать хочет</p>

И наконец появляется рабочее окно среды разработки.

![dev-c++:настройка4](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_4.png)
<p align="center">Рис. 10 Внешний вид рабочего окна программы при первом запуске</p>

Обычно, при разработке программ с помощью IDE оперируют понятием **проекта**. Под ним понимается директория с собственным именем, в котором собраны все необходимые файлы: исходный код программы, настройки проекта / компиляторы, выходной исполняемый файл. Для создания нового проекта в Dev-C++ следует выбрать через меню: **"File" -> "New" -> "Project..."** (если при настройке выбрали русский язык для интерфейса, вероятно последовательность комманд меню будет выглядеть как **"Файл" -> "Новый" -> "Проект..."**).

![dev-c++:настройка5](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_5.png)
<p align="center">Рис. 11 Создание нового проекта</p>

Следующим шагом выбираем тип создаваемого проекта. Для начала нам нужен только "Console application" - программа, которая должна запускаться через командную строку.

![dev-c++:настройка6](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_6.png)
<p align="center">Рис. 12 Выбор языка программирования, имени и типа проекта</p>

Указываем, где создать директорию с проектом.

![dev-c++:настройка7](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_7.png)
<p align="center">Рис. 13 Выбор места, где будет располагаться папка с проектом</p>

И наконец среда показывает созданный проект. На следующем рисунке код будет отличаться от того, который создаёт сама среда в качестве шаблона - добавлен вывод русских букв в консоль. На следующем рисунке выделены основные кнопки для компиляции/запуска программы.

![dev-c++:настройка8](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_9.png)
<p align="center">Рис. 14 Созданный проект с открытым файлом для кода</p>

Если после компиляции и сборки exe-ника запустить программу на выполнение (вторая кнопка с рис. 14), то увидите окно вида:

![dev-c++:настройка9](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_10.png)
<p align="center">Рис. 15 Запуск первой набранной программы</p>

Если же сделать намеренно ошибку, как указано на следующем рисунке (слово **return** заменено на **xreturn**), то в нижней части окна будет выведено сообщение об ошибке.

![dev-c++:настройка10](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_11.png)
<p align="center">Рис. 16 Вывод сообщений об ошибках в исходном коде</p>

### Рекомендация: настройка флагов компилятора для современного C++

Будет неплохо добавить пару полезных опций для компиляции програмы. Для этого в Dev-C++ следует выбрать пункт меню "Tools" -> "Compiler Options...".

![dev-c++:настройка11](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_12.png)
<p align="center">Рис. 17 Открытие окна для редактирования настроек компилятора</p>

В открывшемся окне найти вкладку "Settings", а на вкладке в свою очередь другую - "Code Generation". Там у пункта "Language standard (-std)" выбрать "ISO C++11".

![dev-c++:настройка12](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_13.png)
<p align="center">Рис. 18 Установка поддержки современного стандарта для C++ при компиляции</p>

Затем перебраться на соседную вкладку "Warnings" и там поменять "Show most warnings (-Wall)" c "No" на "Yes".

![dev-c++:настройка13](https://github.com/posgen/OmsuMaterials/blob/master/2course/Programming/docs/images/dev_c++/devcpp_first_run_14.png)
<p align="center">Рис. 19 Добавление более строгих предупреждений от компилятора</p>
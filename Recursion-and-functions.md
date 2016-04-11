# Рекурсивные функции: основы и примеры

В информатике под **рекурсией** понимается метод, в котором решение исходной задачи зависит от набора решений частных случаев этой же задачи. В языках C/C++ (да и не только) для реализации подобных методов была предоставлена возможность внутри функции делать вызов самой себя. Такие функции называются **рекурсивными**.

Рассмотрим следующую программу
```c++
#include <iostream>

using namespace std;

int rec_func(int num)   // (1)
{
    static int calls_count = 0;
    cout << "Called " << ++calls_count << " time" << endl;

    return rec_func(num);  // (2)
}


int main(void)
{
    cout << "Start infinite recursion!" << endl;
    rec_func(10);
    cout << "End infinite recursion!" << endl; // (3)

    return 0;
}
```
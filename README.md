# PZ-10
<img width="988" height="356" alt="2026-04-10_13-40-12" src="https://github.com/user-attachments/assets/4059cb4a-d6c9-4dec-b3b9-b71bcbae0240" />
Задание 1

~~~

#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    for (int i = 1; i <= N; ++i) {
        cout << i;
        if (i < N) {
            cout << " ";
        }
    }
    cout << endl;

    return 0;
}

~~~

Задание 2

~~~
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    for (int i = N; i >= 1; --i) {
        cout << i;
        if (i > 1) {
            cout << " ";
        }
    }
    cout << endl;

    return 0;
}
~~~

Задание 3

~~~
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    int sum = 0;
    for (int i = 1; i <= N; ++i) {
        sum += i;
    }
    cout << sum << endl;

    return 0;
}
~~~

Задание 4

~~~
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    bool isFirst = true; // флаг для контроля пробелов
    for (int i = 1; i <= N; ++i) {
        if (i % 2 == 0) { // проверяем, чётное ли число
            if (!isFirst) {
                cout << " "; // добавляем пробел перед числом, если это не первое число в выводе
            }
            cout << i;
            isFirst = false;
        }
    }
    cout << endl;

    return 0;
}
~~~

Задание 5

~~~
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    int count = 0;
    for (int i = 1; i <= N; ++i) {
        if (i % 2 == 0) {
            ++count;
        }
    }
    cout << count << endl;

    return 0;
}
~~~

Задание 6

~~~
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    long long factorial = 1; // используем long long для поддержки больших значений
    for (int i = 1; i <= N; ++i) {
        factorial *= i;
    }
    cout << factorial << endl;

    return 0;
}
~~~

Задание 7

~~~
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    for (int i = 1; i <= 10; ++i) {
        cout << N << " * " << i << " = " << (N * i) << endl;
    }

    return 0;
}
~~~

Задание 8

~~~
#include <iostream>

using namespace std;

int main() {
    setlocale(LC_ALL, "Russian");

    int N;
    cin >> N;

    // Ваш код:
    for (int i = 0; i < N; ++i) {
        for (int j = 0; j < N; ++j) {
            cout << "*";
        }
        cout << endl;
    }

    return 0;
}
~~~

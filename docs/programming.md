## 23 Программирование и разработка

!!! abstract ""
    [Основы C](#231-основы-c) | [Примеры C](#232-пример-на-c) | [Основы C++](#233-основы-cpp) | [Пример C++](#234-пример-на-cpp) | [Makefile](#235-простой-makefile) | [Python](#236-python) | [Golang](#237-golang)

Раздел содержит справочные материалы, примеры кода, шаблоны и паттерны реализации для языков C, C++, Python и Go, а также инструменты автоматизации сборки (Make).

---

### 23.1 Основы C

!!! example ""
    ```c
    strncpy(newstr, str, sizeof(newstr) - 1);   /* безопасное копирование строки str в newstr */
    expr1 ? expr2 : expr3                       /* тернарный оператор: если (expr1), то expr2, иначе expr3 */
    x = (y > z) ? y : z;                        /* если (y > z), то x = y, иначе x = z */
    int a[] = {0, 1, 2};                        /* инициализированный массив */
    int i = 12345;                              /* преобразование числа i в строку char str */
    char str[16];
    snprintf(str, sizeof(str), "%d", i);
    ```

---

### 23.2 Пример на C

Простая программа на C:

!!! example ""
    ```c
    #include <stdio.h>

    int main(void) {
        int number = 42;
        printf("Ответ: %d\n", number);
        return 0;
    }
    ```

Компиляция и запуск:

!!! example ""
    **# gcc -Wall -Wextra simple.c -o simple**  
    **# ./simple**  
    *Ответ: 42*  

---

### 23.3 Основы C++ {#233-основы-cpp}

!!! example ""
    ```cpp
    *pointer                                    // Объект, на который указывает указатель
    &obj                                        // Адрес объекта obj в памяти
    obj.x                                       // Поле x объекта obj
    pobj->x                                     // Поле x объекта, на который указывает pobj
    ```

---

### 23.4 Пример на C++ {#234-пример-на-cpp}

Модульная программа на C++: заголовочный файл (`IPv4.h`), реализация (`IPv4.cpp`) и приложение (`simplecpp.cpp`), преобразующее 32-битный IPv4-адрес в точечно-десятичный формат (*dotted-quad*).

!!! example "IPv4.h"
    ```cpp
    #ifndef IPV4_H
    #define IPV4_H

    #include <cstdint>
    #include <string>

    namespace GenericUtils {
    class IPv4 {
    public:
        IPv4();
        ~IPv4();
        std::string IPint_to_IPquad(uint32_t ip);
    };
    } // namespace GenericUtils

    #endif // IPV4_H
    ```

!!! example "IPv4.cpp"
    ```cpp
    #include "IPv4.h"
    #include <sstream>

    using namespace std;
    using namespace GenericUtils;

    IPv4::IPv4() {}
    IPv4::~IPv4() {}

    string IPv4::IPint_to_IPquad(uint32_t ip) {
        ostringstream ipstr;
        ipstr << ((ip & 0xff000000) >> 24)
              << "." << ((ip & 0x00ff0000) >> 16)
              << "." << ((ip & 0x0000ff00) >> 8)
              << "." << ((ip & 0x000000ff));
        return ipstr.str();
    }
    ```

!!! example "simplecpp.cpp"
    ```cpp
    #include "IPv4.h"
    #include <iostream>
    #include <string>

    using namespace std;

    int main(int argc, char* argv[]) {
        (void)argc;
        (void)argv;
        uint32_t ipint = 1347861486;
        GenericUtils::IPv4 iputils;
        string ipstr = iputils.IPint_to_IPquad(ipint);
        cout << ipint << " = " << ipstr << endl;
        return 0;
    }
    ```

Компиляция и выполнение:
**# g++ -c IPv4.cpp simplecpp.cpp**  
**# g++ IPv4.o simplecpp.o -o simplecpp**  
**# ./simplecpp** (`1347861486 = 80.86.187.238`)

---

### 23.5 Простой Makefile

Минимальный `Makefile` для многофайловой сборки C++. Строки с командами внутри целей должны начинаться с **табуляции**.

!!! example "Makefile"
    ```makefile
    CXX = g++
    CXXFLAGS = -O2 -Wall -Wextra
    TARGET = simplecpp
    OBJS = IPv4.o simplecpp.o

    ${TARGET}: ${OBJS}
    	${CXX} ${CXXFLAGS} -o ${TARGET} ${OBJS}

    %.o: %.cpp
    	${CXX} ${CXXFLAGS} -c $< -o $@

    .PHONY: clean
    clean:
    	rm -f ${TARGET} ${OBJS}
    ```

---

### 23.6 Python

Python — высокоуровневый язык для автоматизации, DevOps и скриптинга.

#### Управление виртуальными окружениями
**$ python3 -m venv .venv**  
**$ source .venv/bin/activate** (Linux) / **> .venv\Scripts\Activate.ps1** (Windows)  
**$ pip install -r requirements.txt**  

#### Пример CLI-утилиты для проверки узлов (`check_nodes.py`)
```python
#!/usr/bin/env python3
import argparse
import json
import subprocess
import sys

def ping_host(host: str, timeout: int = 1) -> bool:
    cmd = ["ping", "-c", "1", "-W", str(timeout), host]
    result = subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    return result.returncode == 0

def main() -> int:
    parser = argparse.ArgumentParser(description="Проверка доступности узлов по ICMP")
    parser.add_argument("hosts", nargs="+", help="Список IP-адресов или доменов")
    parser.add_argument("-t", "--timeout", type=int, default=1, help="Таймаут (сек)")
    args = parser.parse_args()

    report = {host: ("online" if ping_host(host, args.timeout) else "offline") for host in args.hosts}
    print(json.dumps(report, indent=2, ensure_ascii=False))
    return 0 if all(status == "online" for status in report.values()) else 1

if __name__ == "__main__":
    sys.exit(main())
```

---

### 23.7 Golang

Go — компилируемый язык со статической типизацией и встроенной конкурентностью.

#### Сборка и кросс-компиляция
**$ go mod init example.com/netcheck**  
**$ go build -ldflags="-s -w" -o netcheck .**  
**$ GOOS=linux GOARCH=amd64 go build -o netcheck-linux .**  

#### Пример утилиты для параллельной проверки портов (`main.go`)
```go
package main

import (
	"flag"
	"fmt"
	"net"
	"os"
	"sync"
	"time"
)

func checkTCP(target string, timeout time.Duration, wg *sync.WaitGroup) {
	defer wg.Done()
	conn, err := net.DialTimeout("tcp", target, timeout)
	if err != nil {
		fmt.Printf("[FAIL] %s (%v)\n", target, err)
		return
	}
	_ = conn.Close()
	fmt.Printf("[OK]   %s открыт\n", target)
}

func main() {
	timeout := flag.Duration("t", 2*time.Second, "Таймаут подключения")
	flag.Parse()

	targets := flag.Args()
	if len(targets) == 0 {
		fmt.Fprintln(os.Stderr, "Использование: portcheck [-t 2s] host1:port host2:port ...")
		os.Exit(1)
	}

	var wg sync.WaitGroup
	for _, target := range targets {
		wg.Add(1)
		go checkTCP(target, *timeout, &wg)
	}
	wg.Wait()
}
```

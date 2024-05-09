# Keyword explicit
## 목적
- 특정한 생성자에 대한 암시적 변환을 방지하기 위해 사용됨
- 주로 단일 인자를 받는 생성자에서 많이 사용되며, 이를 통해 의도하지 않은 형 변환으로 인한 오류를 방지할 수 있음.
- 일반적으로 생성자는 해당 클래스의 객체를 초기화하는 역할을 합니다. 그러나 생성자가 한 개의 인자만 받는 경우에는 해당 인자의 타입에 대해 암시적 형 변환이 일어날 수 있습니다. 이것은 예상치 못한 동작을 초래할 수 있기 때문에 explicit 키워드를 사용하여 이를 방지할 수 있습니다.

## 예 
```cpp
class MyClass {
public:
    // 암시적 형 변환을 방지하기 위해 explicit 키워드 사용
    explicit MyClass(int value) : data(value) {}

    int getData() const {
        return data;
    }

private:
    int data;
};

void processMyClass(const MyClass& obj) {
    // MyClass의 객체를 사용하는 함수
}

int main() {
    // 암시적 형 변환을 방지하기 위해 explicit 키워드가 없으면
    // 아래 코드에서 int가 MyClass로 암시적으로 변환될 수 있음
    MyClass obj1 = 42;  // 에러 발생 (explicit 생성자 방지)
    
    // 명시적으로 생성자를 호출하여 객체를 초기화해야 함
    MyClass obj2(42);

    processMyClass(obj2);  // 암시적 변환이 일어나지 않음

    return 0;
}
```
---

# lambda function(람다 함수)

## 목적
### 1. 콜백 함수 (Callback Functions)
 함수를 다른 함수의 매개변수로 전달하여 특정 이벤트나 조건이 발생했을 때 호출되도록 하는 경우. 이는 이벤트 핸들링이나 비동기 작업에서 흔하게 발생.

### 2. 함수 객체 (Function Objects 또는 Functors)
 함수를 객체로 감싸고, 이 객체를 다른 함수에 전달함.

### 3. 일반화된 알고리즘 사용 (Generic Algorithms)
  함수를 매개변수로 전달하여 일반적으로 사용 가능한 알고리즘을 작성하는 경우. 예를 들어, STL의 알고리즘 함수들은 함수나 함수 객체를 매개변수로 받아 사용함.

## 예
### 1. 콜백 함수 (Callback Functions)
```cpp
void performOperation(int x, int y, int (*operation)(int, int)) {
    int result = operation(x, y);
    std::cout << "Result: " << result << std::endl;
}

int add(int a, int b) {
    return a + b;
}

int multiply(int a, int b) {
    return a * b;
}

int main() {
    performOperation(3, 4, add);       // 덧셈 콜백
    performOperation(3, 4, multiply);  // 곱셈 콜백

    return 0;
}
```

### 2. 함수 객체 (Function Objects 또는 Functors)
```cpp
// 함수 객체를 사용한 예제
struct AddFunctor {
    int operator()(int a, int b) const {
        return a + b;
    }
};

struct MultiplyFunctor {
    int operator()(int a, int b) const {
        return a * b;
    }
};

void performOperation(int x, int y, const std::function<int(int, int)>& operation) {
    int result = operation(x, y);
    std::cout << "Result: " << result << std::endl;
}

int main() {
    performOperation(3, 4, AddFunctor());          // 덧셈 함수 객체
    performOperation(3, 4, MultiplyFunctor());     // 곱셈 함수 객체

    return 0;
}
```

### 3. 일반화된 알고리즘 사용 (Generic Algorithms)
```cpp
#일반화된 경우
#include <algorithm>
#include <vector>

bool isEven(int x) {
    return x % 2 == 0;
}

int main() {
    std::vector<int> numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

    // isEven 함수를 매개변수로 전달하여 짝수만 필터링
    std::vector<int> evenNumbers;
    std::copy_if(numbers.begin(), numbers.end(), std::back_inserter(evenNumbers), isEven);

    return 0;
}
```

---

# keyword friend

## 목적
클래스의 특정 함수나 클래스를 다른 클래스의 "친구(friend)"로 지정하는 데 사용. 
해당 함수나 클래스가 친구 클래스의 private 및 protected 멤버에 접근할 수 있게 하는 권한을 부여합니다.

friend 선언은 클래스의 선언 내부에 작성될 수 있고, 일반적으로 함수나 클래스를 지정합니다. friend 함수는 해당 클래스의 private 멤버에 접근할 수 있게 되며, friend 클래스는 해당 클래스의 모든 멤버에 접근할 수 있게 됩니다.

예시를 통해 살펴보겠습니다:

## 예
B 클래스는 A 클래스의 private 멤버에 접근하기 위해 friend로 지정. 
또한, displayPrivateData 함수도 friend로 지정되어 A 클래스의 private 멤버에 접근할 수 있음.

```cpp
#include <iostream>

class B;  // 전방 선언

class A {
private:
    int privateData;

    // B 클래스를 friend로 지정
    friend class B;

    // 특정 함수를 friend로 지정
    friend void displayPrivateData(const A& obj);

public:
    A(int data) : privateData(data) {}
};

class B {
public:
    void accessPrivateData(const A& obj) {
        // B 클래스는 A 클래스의 private 멤버에 접근 가능
        std::cout << "B accessing private data of A: " << obj.privateData << std::endl;
    }
};

// friend 함수 정의
void displayPrivateData(const A& obj) {
    // friend 함수는 A 클래스의 private 멤버에 접근 가능
    std::cout << "Friend function accessing private data of A: " << obj.privateData << std::endl;
}

int main() {
    A aObject(42);
    B bObject;

    // B 클래스의 멤버 함수에서 A 클래스의 private 멤버에 접근
    bObject.accessPrivateData(aObject);

    // friend 함수에서 A 클래스의 private 멤버에 접근
    displayPrivateData(aObject);

    return 0;
}
```
---
# posix_sigevent

## 목적
struct sigevent는 POSIX 시스템에서 시그널 발생 이벤트를 나타내기 위한 구조체. 
이 구조체는 주로 타이머, 메시지 큐 및 스레드 등과 함께 사용되어 특정 이벤트가 발생할 때 알림을 받을 때 사용됨.

```cpp
struct sigevent {
    int sigev_notify;            // 통지 방법
    int sigev_signo;             // 통지 시그널 번호
    union sigval sigev_value;    // 통지 값
    void (*sigev_notify_function)(union sigval);  // 콜백 함수
    pthread_attr_t *sigev_notify_attributes;       // 쓰레드 특성
};
```
- sigev_notify: 통지 방법을 지정하는 정수 값입니다. 주로 SIGEV_NONE, SIGEV_SIGNAL, SIGEV_THREAD 중 하나의 값을 갖습니다.
- sigev_signo: SIGEV_SIGNAL으로 설정된 경우, 이 필드는 발생한 이벤트를 알리기 위한 시그널 번호를 나타냅니다.
- sigev_value: 통지에 사용되는 추가 값으로, sigval 유니언으로 정의되어 있습니다.
- sigev_notify_function: SIGEV_THREAD로 설정된 경우, 콜백 함수를 지정하는 포인터입니다.
- sigev_notify_attributes: SIGEV_THREAD로 설정된 경우, 쓰레드의 특성을 설정하는데 사용됩니다.


#### sigev_value.sival_ptr
struct sigevent에서 사용되는 필드 중 하나로, 타이머나 시그널 등의 이벤트를 처리할 때 추가 정보를 전달하기 위한 포인터입니다.
struct sigevent는 다양한 이벤트를 처리할 수 있도록 설계된 구조체이며, 그 중 sigev_value 필드는 유연성을 제공합니다. sigev_value는 union으로 정의되어 있어 여러 종류의 값을 저장할 수 있습니다. 그 중 sival_ptr는 포인터 타입으로, 원하는 데이터의 메모리 주소를 저장할 수 있습니다.
보통 sigev_value.sival_ptr는 사용자가 정의한 데이터를 타이머 이벤트와 관련된 핸들러 함수로 전달하기 위해 활용됩니다. 예를 들어, 타이머가 만료될 때 호출되는 핸들러 함수에서 이 포인터를 통해 사용자가 지정한 데이터나 구조체에 접근할 수 있습니다.

## 예
struct sigevent를 사용한 예시 중 하나는 타이머를 설정하여 특정 시간 간격으로 통지 받음.

```cpp
#include <iostream>
#include <ctime>
#include <cstdlib>
#include <signal.h>
#include <unistd.h>

void timerHandler(union sigval sv) {
    std::cout << "Timer expired!" << std::endl;
}

int main() {
    struct sigevent sev;
    timer_t timerid;

    // 초기화
    sev.sigev_notify = SIGEV_THREAD;
    sev.sigev_notify_function = timerHandler;
    sev.sigev_value.sival_ptr = &timerid;

    // 타이머 생성 및 설정
    if (timer_create(CLOCK_REALTIME, &sev, &timerid) == -1) {
        perror("timer_create");
        return 1;
    }

    struct itimerspec its;
    its.it_value.tv_sec = 2;   // 초기 딜레이 (2초)
    its.it_value.tv_nsec = 0;
    its.it_interval.tv_sec = 1;  // 반복 간격 (1초)
    its.it_interval.tv_nsec = 0;

    // 타이머 설정
    if (timer_settime(timerid, 0, &its, nullptr) == -1) {
        perror("timer_settime");
        return 1;
    }

    // 일시정지
    while (true) {
        pause();
    }

    return 0;
}
```
struct sigevent를 사용하여 타이머를 설정하고, 타이머가 만료될 때 timerHandler 함수가 호출
---
# signal
## 목적
signal은 UNIX 및 UNIX 계열 운영 체제에서 사용되는 시그널을 처리하기 위한 함수입니다. 시그널은 운영 체제나 프로세스에 발생한 이벤트를 나타내는 소프트웨어 인터럽트로서, 예기치 않은 상황이나 특정 이벤트가 발생했을 때 프로세스에 알리는 메커니즘입니다.

signal 함수는 다음과 같은 형식을 가집니다:

```cpp
#include <csignal>
void (*signal(int signum, void (*handler)(int)))(int);
```
- signum: 처리할 시그널의 번호입니다. 예를 들어, SIGINT는 사용자에 의한 인터럽트 시그널을 나타냅니다.
- handler: 시그널이 발생했을 때 호출될 함수(시그널 핸들러)의 포인터입니다. SIG_DFL로 설정하면 기본 동작을 수행하고, SIG_IGN으로 설정하면 시그널을 무시합니다.
- signal 함수는 이전에 등록된 시그널 핸들러를 반환합니다. 반환된 핸들러를 저장하고 나중에 원래의 핸들러로 복원하고 싶을 때 사용할 수 있습니다.

## 예제

예를 들어, SIGINT 시그널을 처리하는 간단한 예제는 다음과 같습니다:

```cpp
#include <iostream>
#include <csignal>
#include <cstdlib>

void signalHandler(int signum) {
    std::cout << "Interrupt signal (" << signum << ") received.\n";
    exit(signum);
}

int main() {
    // SIGINT 시그널에 대한 핸들러 등록
    signal(SIGINT, signalHandler);

    std::cout << "Try pressing Ctrl+C to generate a SIGINT signal.\n";

    // 무한 루프 대신 사용자 입력을 대기
    std::cin.get();

    return 0;
}
```
이 예제에서는 signal 함수를 사용하여 SIGINT 시그널에 대한 핸들러를 등록하고 있습니다. 프로그램이 실행 중일 때 Ctrl+C를 누르면 시그널 핸들러인 signalHandler 함수가 호출되어 프로그램이 종료됩니다.

## 고찰
HW -> SW : interrupt
Sw -> SW( = process -> process) : signal(= SW의 interrupt)

내가 만든 프로그램과 운영체제 간의 통신 중 하나로 타이머를 쓰는데
내가 만든 프로그램의 프로세스 A와
운영체제의 프로세스 P가 있을 때
특정 시간 후 P --> A 로의 signal을 전달하는 것이다.

signal은 표라고 생각하면 쉬운데
|signal|동작=handler|
|---|---|
|1|func|
|2|func|
|SIGUSR1|user func|

과 같이 동작토록 하는 것이다.
그렇기 때문에 timer를 이용할 때 signal 등록을 해주고 그 signal 발생 시 우리가 custom 한 동작을 행하도록 꾸미는 것이
timer_create 이다.
그리고 실제 특정 시간 간격을 설정해주고 그 시간이 끝나면 운영체제로부터 프로그램으로 signal이 전달 되었을 때 특정행동을 할 수 있게 하는 것이
timer_settime 이다.
timer에 signal num 대신 thread 처리를 가능하도록 할 수도 있다.

---

# timer_settime 함수와 sleep 함수의 차이


## timer_settime() 함수:

timer_settime 함수는 POSIX 표준 라이브러리에 포함된 함수로, 타이머를 설정하고 만료되면 시그널을 생성하거나 쓰레드를 실행시킬 수 있습니다.
정밀한 타이밍 제어가 가능하며, 주로 특정 시간 간격으로 작업을 수행하는 경우에 사용됩니다.
블로킹되지 않고 다른 작업을 동시에 수행할 수 있으며, 타이머 이벤트가 발생하면 해당 이벤트에 대한 핸들러나 쓰레드가 실행됩니다.
```cpp
// 예제에서는 1초 간격의 타이머를 생성하고 설정
struct itimerspec its;
its.it_value.tv_sec = 1;
its.it_value.tv_nsec = 0;
its.it_interval.tv_sec = 1;
its.it_interval.tv_nsec = 0;

timer_settime(timerid, 0, &its, nullptr);
```

## sleep() 함수:

sleep 함수는 특정 시간 동안 프로세스를 블로킹시킵니다. 따라서 해당 시간 동안 다른 작업을 수행하지 않고 대기하게 됩니다.
정밀도가 낮고, 단순한 딜레이를 구현할 때 사용됩니다.
프로세스 전체가 블로킹되므로 다른 작업을 수행할 수 없습니다.
```cpp
// 예제에서는 1초 동안 블로킹
sleep(1);
```

따라서, timer_settime 함수는 정밀도가 높고, 비동기적으로 타이머 이벤트를 처리할 수 있는 반면, sleep 함수는 단순한 블로킹 딜레이를 제공하며 다른 작업을 수행하지 않습니다. 선택은 사용하려는 기능 및 상황에 따라 다르며, 더 정확한 정보는 프로그램의 요구 사항에 따라 결정됩니다.

## android-base/logging.h

LOG(FATAL)

로그 출력 후 sigabrt 를 전송함

안드로이드에서 SIGKILL과 SIGABRT는 둘 다 시그널(signal)이라는 운영 체제 수준의 통지를 나타냅니다. 이 시그널들은 프로세스 간 통신 및 오류 처리와 같은 다양한 용도로 사용됩니다. 하지만 SIGKILL과 SIGABRT는 다른 목적을 가지고 있습니다.

SIGKILL (Kill Signal, 시그널 번호 9):

프로세스에게 즉시 종료를 명령하는 시그널입니다.
프로세스가 이 시그널을 받으면, 해당 프로세스는 아무런 정리 작업 없이 바로 종료됩니다. 어떠한 예외 처리도 할 수 없고, 종료될 때 어떠한 자원도 해제하지 않습니다.
주로 시스템이나 사용자가 프로세스를 강제로 종료해야 할 때 사용됩니다.
SIGABRT (Abort Signal, 시그널 번호 6):

프로세스가 자신을 중단시키고 코어 덤프(core dump)를 생성하도록 요청하는 시그널입니다.
일반적으로 프로그램 내부에서 오류를 감지하고 오류 처리를 할 수 없을 때 사용됩니다. 프로세스는 종료되지만, 종료 전에 디버깅을 돕기 위해 코어 덤프를 생성하여 현재 메모리 상태 및 프로그램 상태를 기록합니다.
SIGABRT는 예상치 못한 상황에서 프로그램이 중단되는 경우 디버깅을 도와주기 위해 사용됩니다.
따라서, SIGKILL은 단순히 프로세스를 종료하는 데 사용되지만, SIGABRT는 프로세스를 종료하면서 디버깅 정보를 생성하는 데 사용됩니다. 일반적으로 SIGABRT는 프로그램 내부에서 오류를 감지한 경우에 사용되며, 개발 및 디버깅 단계에서 유용합니다.

---
# 240123

# c++에서 using A::B; 와 using B; 의 차이

```cpp
using A::B;
```

이 문법은 특정 네임스페이스 A 안에 있는 식별자 B를 현재 스코프에서 사용 가능하게 합니다. 즉, A 네임스페이스 내의 B에 대한 접근을 현재 스코프에서 허용하는 것입니다. 이것은 특정한 네임스페이스에서 원하는 식별자만을 현재 스코프로 가져오는 데 사용됩니다.

```cpp
namespace A {
    int B = 42;
}

int main() {
    using A::B; // A 네임스페이스의 B를 현재 스코프에 가져옴
    std::cout << B << std::endl; // 42 출력
    return 0;
}
```
```cpp
using B;
```

이 문법은 B가 정의된 네임스페이스에 대한 모든 것을 현재 스코프로 가져옵니다. 즉, B와 관련된 모든 식별자를 현재 스코프에서 사용 가능하게 합니다. 이것은 특정 네임스페이스의 모든 내용을 현재 스코프로 가져오는 데 사용됩니다.

```cpp
namespace A {
    int B = 42;
}

int main() {
    using namespace A; // A 네임스페이스의 모든 것을 현재 스코프에 가져옴
    std::cout << B << std::endl; // 42 출력
    return 0;
}
```
주의할 점은 using B;를 사용할 때는 B가 어떤 네임스페이스에 속해 있는지 명확하지 않으므로, 네임스페이스 충돌이 발생할 수 있습니다. 가능하면 using A::B;와 같이 명시적으로 특정 식별자만을 가져오는 것이 좋습니다.


---
# 멤버함수만 있고 생성자 delete 하는  클래스


클래스의 생성자를 삭제하고, 멤버 함수만을 가지고 있는 클래스를 만들려면 다음과 같이 할 수 있습니다. 클래스의 생성자를 삭제하려면 = delete를 사용하면 됩니다.

예를 들어, 다음과 같은 클래스가 생성자를 삭제하고 멤버 함수만을 가지고 있는 예제입니다:

```cpp
#include <iostream>

class Example {
public:
    // 멤버 함수들만 선언
    void memberFunction1();
    void memberFunction2(int value);

    // 생성자를 삭제
    Example() = delete;
};

// 멤버 함수들의 정의
void Example::memberFunction1() {
    std::cout << "Member function 1 called." << std::endl;
}

void Example::memberFunction2(int value) {
    std::cout << "Member function 2 called with value: " << value << std::endl;
}

int main() {
    Example obj;

    // 컴파일 에러: Example 클래스의 생성자가 삭제되어 객체를 생성할 수 없음
    // Example obj2;

    obj.memberFunction1();
    obj.memberFunction2(42);

    return 0;
}
```
이 예제에서 Example 클래스의 생성자를 = delete로 명시적으로 삭제하였습니다. 그러므로 Example 클래스의 객체를 생성하려고 하면 컴파일 에러가 발생합니다. 클래스의 멤버 함수들은 정상적으로 사용할 수 있습니다.


# 이런 클래스를 만드는 이유와 용도

클래스의 생성자를 삭제하고 멤버 함수만을 가지는 클래스를 만들 때는 다양한 상황에서의 유연성과 디자인 선택에 관련된 이유들이 있을 수 있습니다. 몇 가지 일반적인 상황과 그에 따른 용도에 대해 알아봅시다:

정적 클래스 (Static Class): 모든 멤버 함수가 정적(static)이고 생성자가 삭제된 클래스는 주로 정적 클래스로 간주됩니다. 이런 클래스는 객체의 상태를 가지지 않고, 주로 유틸리티 함수나 도우미 함수의 모음을 제공합니다.

```cpp
class MathUtility {
public:
    static int add(int a, int b);
    static int multiply(int a, int b);

    // 생성자를 삭제
    MathUtility() = delete;
};

// 사용 예시
int result = MathUtility::add(3, 4);
```

Namespace 대용: 특정한 기능을 가진 함수들을 묶어서 네임스페이스 대용으로 사용할 수 있습니다.

```cpp
class StringManipulator {
public:
    static std::string reverse(const std::string& str);
    static bool isPalindrome(const std::string& str);

    // 생성자를 삭제
    StringManipulator() = delete;
};

// 사용 예시
std::string reversed = StringManipulator::reverse("hello");
```


컴파일 타임 계산: 생성자를 삭제하고 컴파일 타임에 계산되는 함수들만을 가지는 클래스는 컴파일 타임 계산에 사용될 수 있습니다.

```cpp
class CompileTimeCalculator {
public:
    template <int N>
    static constexpr int square() {
        return N * N;
    }

    // 생성자를 삭제
    CompileTimeCalculator() = delete;
};

// 사용 예시
constexpr int result = CompileTimeCalculator::square<5>();
```

이러한 클래스들은 주로 객체 지향 프로그래밍의 개념에서 벗어나 정적인 유틸리티 기능을 제공하거나 특정 동작을 컴파일 타임에 수행하기 위한 용도로 활용됩니다. 디자인 선택은 프로그램의 구조와 사용하는 패러다임에 따라 다르므로, 상황에 맞게 적절한 선택을 하는 것이 중요합니다.


# namespace 안에 static 함수를 모으는 것과 생성자없는 클래스에서 static 함수를 선언하는 것의 차이

namespace 안에 static 함수를 모으는 것과 생성자가 없는 클래스에서 static 함수를 선언하는 것 간에는 기능적으로 큰 차이가 없습니다. 두 가지 방법은 모두 정적(static) 함수를 논리적으로 그룹화하고 이름 충돌을 방지하기 위해 사용됩니다.

namespace 안에 static 함수:

```cpp
namespace Math {
    static int add(int a, int b) {
        return a + b;
    }

    static int multiply(int a, int b) {
        return a * b;
    }
}
```

이 방법은 Math::add(3, 4)와 같이 namespace를 통해 함수에 접근할 수 있게 합니다. namespace를 사용하여 함수들을 묶음으로서 구성함으로써 코드의 논리적인 구조를 개선할 수 있습니다.

생성자가 없는 클래스에 static 함수:

```cpp
class Math {
public:
    static int add(int a, int b) {
        return a + b;
    }

    static int multiply(int a, int b) {
        return a * b;
    }
};
```
이 경우에도 Math::add(3, 4)와 같이 클래스를 통해 static 함수에 접근할 수 있습니다. 클래스를 사용하는 것은 객체 지향 프로그래밍에서 조금 더 자연스러운 구조를 제공할 수 있습니다. 또한, 클래스 내에는 public, protected, private 등의 접근 제어자를 사용하여 멤버 함수의 접근 권한을 지정할 수 있습니다.

따라서, 두 방법은 기본적으로 동일한 목적을 달성하는 데 사용됩니다. 선택은 코드의 일관성, 가독성, 그리고 개발자의 개인적인 기호 등에 따라 달라질 수 있습니다. 개발 팀이나 프로젝트의 코딩 스타일에 따라서 어떤 방식을 사용할지 결정하면 됩니다.

# 생성자를 삭제하는 클래스에서 private 함수를 외부에서 사용할 수 없는데, 이 경우 어떻게 사용할 수 있으며 어떤경우에 사용할 수 있는지


생성자가 삭제된 클래스의 private 함수는 외부에서 직접 호출할 수 없습니다. 그러나 private 함수를 호출하기 위해서는 해당 클래스의 public static 함수나 friend 함수를 통해 간접적으로 호출하는 방법이 있습니다.

아래는 생성자가 삭제된 클래스의 private 함수를 외부에서 호출하는 예시입니다:

```cpp
class Example {
private:
    // private 함수
    static void privateFunction() {
        std::cout << "Private function called." << std::endl;
    }

    // 생성자를 삭제
    Example() = delete;

public:
    // public static 함수를 통해 private 함수 호출
    static void callPrivateFunction() {
        privateFunction();
    }
};

int main() {
    // 생성자가 삭제된 클래스의 private 함수 호출
    Example::callPrivateFunction();

    // 생성자가 삭제되어 객체를 직접 생성할 수 없음
    // Example obj; // 컴파일 에러

    return 0;
}
```
위 예시에서 callPrivateFunction이라는 public static 함수를 통해 private 함수를 호출할 수 있습니다. 이렇게 함으로써 private 함수를 외부에서 간접적으로 사용할 수 있게 됩니다.

이러한 방법을 사용하는 경우는 주로 다음과 같습니다:

유틸리티 함수 호출: 클래스의 private 함수가 어떤 유틸리티나 도우미 기능을 수행하는 경우, public static 함수를 통해 이를 외부에서 호출할 수 있습니다.

설정 및 초기화: private 함수가 클래스의 내부 설정이나 초기화를 담당하는 경우, public static 함수를 통해 이를 외부에서 초기화할 수 있습니다.

팩토리 메서드 패턴: 생성자가 삭제된 클래스에서 객체를 생성하는 대신, 팩토리 메서드를 제공하여 객체 생성 및 초기화를 관리할 수 있습니다.

이러한 경우에는 클래스의 사용 목적에 따라 public static 함수나 friend 함수를 통해 private 함수에 간접적으로 접근하는 패턴을 채택할 수 있습니다.

---
# 생성자 없는 클래스의 명칭


생성자가 없는 클래스를 "Static Class" 또는 "Utility Class"라고 부르는 경우가 많습니다. 이러한 클래스는 객체의 상태를 가지지 않고 주로 유틸리티 함수나 도우미 함수의 모음을 제공하거나, 특정 기능을 수행하는 함수들을 논리적으로 묶어둔 클래스입니다.

정적(static) 멤버 함수만을 가진 클래스는 객체 생성 없이 직접 클래스 이름을 통해 함수를 호출할 수 있습니다. 이러한 클래스는 주로 객체의 인스턴스를 생성하거나 관리하는 것이 아니라, 함수 호출을 통해 특정 기능을 수행합니다.

예를 들어, 아래와 같이 사용될 수 있습니다:

```cpp
class MathUtility {
public:
    static int add(int a, int b);
    static int multiply(int a, int b);
    // ... 다른 유틸리티 함수들

private:
    // 생성자를 삭제하여 객체 생성을 방지
    MathUtility() = delete;
};

// 사용 예시
int result = MathUtility::add(3, 4);
```
이러한 클래스는 객체 지향 프로그래밍에서 객체의 인스턴스를 생성하지 않고도 유틸리티 기능을 사용할 수 있도록 하는 패턴으로 사용됩니다.


# 240305
##  vector를 unsigned char * buffer 와 unsigned int * buffer_len 에 채우는 예제
> 인터페이스가 C 언어 형식을 따르는 함수의 파라미터가 unsigned char * buffer 와 unsigned int * buffer_len 가 있는데, 함수 내에서 buffer에 값을 채우고 채워진 크기를 buffer_len에 업데이트 하는 동작이 있다면 자료형이 vector인 A를 buffer와 buffer_len에 할당하는 예제

C 언어 스타일의 인터페이스를 사용하는 함수에서 std::vector<unsigned char>를 unsigned char* buffer와 unsigned int* buffer_len 파라미터로 사용하여 데이터를 채우고, 채워진 크기를 buffer_len에 업데이트하는 예제를 아래와 같이 구현할 수 있습니다. 이 예제에서는 std::vector를 사용하여 메모리 관리를 자동화하고, C 스타일의 인터페이스를 통해 데이터를 전달합니다.

예제 코드
cpp
Copy code
#include <vector>
#include <iostream>

// 이 함수는 buffer와 buffer_len을 사용하여 데이터를 채우고, 채워진 크기를 buffer_len에 업데이트합니다.
// buffer는 std::vector<unsigned char> 타입의 데이터를 가리키며, buffer_len은 그 크기를 나타냅니다.
void fillData(unsigned char* buffer, unsigned int* buffer_len) {
    // 예제 데이터
    std::vector<unsigned char> exampleData = {0x01, 0x02, 0x03, 0x04};

    // buffer_len이 nullptr이 아니라고 가정
    if (buffer_len != nullptr) {
        *buffer_len = exampleData.size(); // 채워진 데이터의 크기를 buffer_len에 업데이트
    }

    // buffer가 nullptr이 아니고, 충분한 크기의 공간이 있다고 가정
    if (buffer != nullptr && *buffer_len >= exampleData.size()) {
        // exampleData의 내용을 buffer로 복사
        std::copy(exampleData.begin(), exampleData.end(), buffer);
    }
}

int main() {
    std::vector<unsigned char> myVector(4); // 충분한 크기로 초기화
    unsigned int myVectorSize = 0; // 실제 데이터 크기

    // fillData 함수 호출
    fillData(myVector.data(), &myVectorSize);

    // 업데이트된 크기로 벡터의 크기 조정
    myVector.resize(myVectorSize);

    // 결과 출력
    std::cout << "Vector contents: ";
    for (unsigned char byte : myVector) {
        std::cout << static_cast<int>(byte) << " ";
    }
    std::cout << "\nVector size: " << myVectorSize << std::endl;

    return 0;
}
이 예제에서 fillData 함수는 unsigned char* buffer와 unsigned int* buffer_len 파라미터를 받습니다. 함수 내에서는 예제 데이터를 buffer에 채우고, 채워진 데이터의 크기를 buffer_len에 업데이트합니다. std::vector<unsigned char>의 data() 메서드는 벡터의 내부 배열을 가리키는 포인터를 반환하므로, 이를 unsigned char* buffer 파라미터로 사용할 수 있습니다. 함수 호출 후, 벡터의 resize 메서드를 사용하여 실제 채워진 데이터 크기에 맞게 벡터의 크기를 조정합니다.

이 방법은 C 언어 스타일의 인터페이스를 사용하는 동시에 C++의 std::vector를 통해 메모리 관리의 안전성과 편의성을 확보할 수 있게 해줍니다.

User
myVectorSize 변수를 사용하지 않는 방법은?
ChatGPT
myVectorSize 변수를 사용하지 않고 std::vector<unsigned char>의 내용을 unsigned char* buffer와 unsigned int* buffer_len 파라미터를 통해 업데이트하는 경우, 벡터의 size() 메서드를 직접 사용하여 현재 벡터의 크기를 파라미터로 전달하고, 함수 내에서 벡터의 크기를 조정할 수 있습니다. 하지만, buffer_len 파라미터가 필요 없다는 조건 하에 벡터를 직접 업데이트하는 예제를 제공하겠습니다.


# c++ 에서 M객체가 생성될 때 C객체의 thread가 추가로 생성되고, C객체의 함수 continuousTask 는 M객체의 특정 부분에서 시작하되 M객체가 종료 요청을 하기 전까지 반복하는 함수를 구현하는데,  M객체는 M객체의 A 함수 호출 뒤 continuousTask 동작을 요청하고 M객체의 B 함수를 호출하기 위해 continousTask 종료요청을 하고 종료를 확인한 뒤 B 함수를 실행해, continuousTask 는 여러번 호출 될 수 있고 c thread 생성 시 초기화 된 값을 유지해서 사용해야하므로 c thread는 M 생성자 호출 시 한번만 생성되고 재사용


여러분의 요구사항에 맞추어 C 클래스의 스레드가 M 클래스의 인스턴스가 생성될 때 한 번만 시작되고, 이후에 continuousTask가 여러 번 호출될 수 있도록 스레드를 재사용하는 방법을 적용한 코드를 수정해 보겠습니다. 이 경우, C의 작업을 제어하기 위해 std::condition_variable과 std::mutex를 사용하여 스레드가 작업 유무를 대기하고 재개할 수 있도록 할 것입니다.

아래는 수정된 예제 코드입니다:

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <atomic>
#include <chrono>

class C {
private:
    std::mutex mtx;
    std::condition_variable cv;
    std::atomic<bool> running;
    bool readyForWork = false;

public:
    C() : running(true) {
        workerThread = std::thread(&C::run, this);
    }

    ~C() {
        stopThread();
    }

    void stopThread() {
        running = false;
        {
            std::lock_guard<std::mutex> lk(mtx);
            readyForWork = true; // Ensure that the thread wakes up to exit.
        }
        cv.notify_one();
        workerThread.join();
    }

    void startTask() {
        std::lock_guard<std::mutex> lk(mtx);
        readyForWork = true;
        cv.notify_one();
    }

    void run() {
        while (running) {
            std::unique_lock<std::mutex> lk(mtx);
            cv.wait(lk, [this]{ return readyForWork; });

            if (!running) break; // Exit if the thread is being stopped.

            std::cout << "Running continuous task..." << std::endl;
            std::this_thread::sleep_for(std::chrono::seconds(1)); // Simulate work.
            
            readyForWork = false; // Work done, waiting for next start command.
        }
    }

private:
    std::thread workerThread;
};

class M {
private:
    C c;

public:
    M() {}
    ~M() {}

    void A() {
        std::cout << "Function A called. Signaling continuous task to start..." << std::endl;
        c.startTask();
    }

    void B() {
        std::cout << "Function B requires all tasks stopped to proceed." << std::endl;
        // B function logic here, assuming all tasks are complete.
    }
};

int main() {
    M m;
    m.A(); // M객체의 A 함수 호출, continuousTask 시작
    std::this_thread::sleep_for(std::chrono::seconds(3)); // 예시를 위한 대기 시간.
    m.A(); // 다시 A 함수 호출, 새로운 작업 시작
    std::this_thread::sleep_for(std::chrono::seconds(3)); // 예시를 위한 대기 시간.
    m.B(); // B 함수 실행, 모든 작업이 완료되었다고 가정
    return 0;
}
```
위 코드에서 C 클래스는 내부적으로 std::thread를 사용하여 run 함수를 실행하고, 이 함수는 std::condition_variable을 통해 신호를 받을 때까지 대기하며 작업을 시작합니다. startTask() 함수는 run 함수 내의 대기 상태를 해제하여 작업을 시작하도록 합니다.

M 클래스는 C 클래스의 인스턴스를 관리하며, A 함수와 B 함수를 통해 작업을 시작하고 다루는 로직을 구현합니다. A 함수는 C 클래스의 작업을 시작하고, B 함수는 모든 작업이 완료되었다고 가정하고 실행됩니다. 이러한 구조는 C의 스레드가 필요할 때 작업을 수행하고 다시 대기 상태로 돌아가도록 합니다.




---
## M 객체는 A 함수 동작 완료 후 C객체의 continuousTask 동작을 요청하고 M객체의 B함수 호출 전에 continuousTask 동작을 끊어, 그리고 B함수 동작 완료 후 continuousTask  동작을 요청하고 M객체의 AA함수 호출 전에 continuousTask 동작을 끊어, 이 때 thread는 계속 재사용 되

### 기존의 설명과 예제 코드에 기반하여 M 클래스에서 요청하는 작업 흐름을 보다 명확하게 구현하겠습니다. 여기서 중요한 것은 C 객체의 스레드가 continuousTask의 실행을 시작하고 중지하는 동안 계속해서 재사용된다는 점입니다. 이를 위해 condition_variable을 사용하여 작업 실행 상태를 제어하고, 필요할 때 작업을 중단하도록 할 것입니다.

아래는 수정된 예제 코드입니다. 이 코드는 M 객체의 A, B, 그리고 추가된 AA 함수 사이에서 C의 continuousTask를 제어하는 방법을 보여줍니다.

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <atomic>

class C {
private:
    std::mutex mtx;
    std::condition_variable cv;
    std::atomic<bool> running;
    std::atomic<bool> continueWork;

public:
    C() : running(true), continueWork(false) {
        workerThread = std::thread(&C::run, this);
    }

    ~C() {
        running = false;
        continueWork = true;
        cv.notify_one();
        workerThread.join();
    }

    void startTask() {
        continueWork = true;
        cv.notify_one();
    }

    void stopTask() {
        continueWork = false;
    }

    void run() {
        while (running) {
            std::unique_lock<std::mutex> lk(mtx);
            cv.wait(lk, [this] { return continueWork || !running; });
            if (!running) break;

            while (continueWork) {
                std::cout << "Running continuous task..." << std::endl;
                std::this_thread::sleep_for(std::chrono::seconds(1));
            }
        }
    }

private:
    std::thread workerThread;
};

class M {
private:
    C c;

public:
    M() {}
    ~M() {}

    void A() {
        std::cout << "Function A called. Signaling continuous task to start..." << std::endl;
        c.startTask();
    }

    void B() {
        std::cout << "Function B called. Signaling continuous task to stop before executing B..." << std::endl;
        c.stopTask();
        // Execute logic specific to B here.
        std::cout << "Executing logic in B with tasks stopped." << std::endl;
    }

    void AA() {
        std::cout << "Function AA called. Signaling continuous task to start again after B..." << std::endl;
        c.startTask();
    }
};

int main() {
    M m;
    m.A(); // Start continuous task
    std::this_thread::sleep_for(std::chrono::seconds(5));
    m.B(); // Stop continuous task, execute B, then resume task
    m.AA(); // Start continuous task again
    std::this_thread::sleep_for(std::chrono::seconds(5));
    m.B(); // Final cleanup, assuming an ending scenario

    return 0;
}
```
이 코드에서 C 클래스는 run() 메서드에서 condition_variable을 사용하여 작업의 시작과 중지를 대기하고 있습니다. M 클래스의 메서드들은 이러한 시작과 중지를 적절히 제어하여 C 객체의 continuousTask를 원하는 대로 실행하거나 중지합니다.

A 함수와 AA 함수는 startTask()를 호출하여 continuousTask의 실행을 요청합니다. B 함수는 stopTask()를 호출하여 작업을 일시 중지하고, 필요한 작업을 수행한 후에 다시 시작할 수 있습니다. 이러한 방식으로 M 객체는 C 객체의 스레드를 효율적으로 재사용할 수 있습니다.

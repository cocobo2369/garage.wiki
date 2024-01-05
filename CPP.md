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
## posix_sigevent

### 목적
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

### 예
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
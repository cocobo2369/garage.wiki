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
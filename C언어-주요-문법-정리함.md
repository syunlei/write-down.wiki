### **C언어 주요 문법 정리**

### 1. **주석 (Comment)**
- 주석은 코드에 대한 설명을 추가하는데 사용됩니다.
- 한 줄 주석: `//`
- 여러 줄 주석: `/* 주석 내용 */`

```c
// 이것은 한 줄 주석입니다.
int a = 5; /* 이 코드는 변수 a를 5로 초기화합니다. */
```

### 2. **변수 선언 및 초기화**
- 변수 선언은 데이터 타입과 변수 이름을 포함해야 합니다.
- 데이터 타입: `int`, `float`, `char`, `double`, `long`, `short` 등

```c
int a = 10;      // 정수형 변수
float b = 3.14;  // 실수형 변수
char c = 'A';    // 문자형 변수
```

### 3. **자료형 (Data Types)**
- C에서는 다양한 자료형을 사용하여 데이터를 저장할 수 있습니다.
  - `int` : 정수형
  - `float` : 실수형 (소수점이 있는 숫자)
  - `double` : 더 높은 정밀도의 실수형
  - `char` : 문자형
  - `long` : 긴 정수형
  - `short` : 짧은 정수형

### 4. **연산자 (Operators)**
- C 언어는 다양한 연산자를 지원합니다.
  - **산술 연산자**: `+`, `-`, `*`, `/`, `%`
  - **비교 연산자**: `==`, `!=`, `>`, `<`, `>=`, `<=`
  - **논리 연산자**: `&&` (AND), `||` (OR), `!` (NOT)
  - **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`
  - **증감 연산자**: `++`, `--`

```c
int x = 10;
int y = 5;
int z = x + y;  // 산술 연산
x++;            // x는 1 증가
```

### 5. **조건문 (Conditional Statements)**
- 조건문은 프로그램의 흐름을 제어하는 데 사용됩니다.
  - `if`, `else if`, `else`
  - `switch` (다중 선택문)

```c
if (a > b) {
    printf("a는 b보다 큽니다.");
} else {
    printf("a는 b보다 작습니다.");
}
```

### 6. **반복문 (Loops)**
- 반복문은 특정 조건에 따라 코드 블록을 반복 실행합니다.
  - `for`, `while`, `do while`

```c
// for 문 예시
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

// while 문 예시
int j = 0;
while (j < 5) {
    printf("%d\n", j);
    j++;
}
```

### 7. **함수 (Functions)**
- 함수는 특정 작업을 수행하는 코드 블록입니다. 함수는 코드의 재사용을 가능하게 합니다.

```c
#include <stdio.h>

// 함수 선언
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 5);
    printf("%d", result); // 8 출력
    return 0;
}
```

### 8. **배열 (Arrays)**
- 배열은 같은 타입의 데이터를 여러 개 저장하는 자료 구조입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};  // 크기 5인 배열
printf("%d", arr[0]);  // 배열의 첫 번째 요소 출력
```

### 9. **포인터 (Pointers)**
- 포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int x = 10;
int *ptr = &x;  // 포인터 ptr은 x의 주소를 가리킴
printf("%d", *ptr);  // 포인터가 가리키는 값 출력 (10)
```

### 10. **구조체 (Struct)**
- 구조체는 서로 다른 데이터 타입을 하나로 묶어주는 사용자 정의 데이터 타입입니다.

```c
struct Person {
    char name[50];
    int age;
};

struct Person p1 = {"John", 25};
printf("%s\n", p1.name);  // "John" 출력
```

### 11. **파일 입출력 (File I/O)**
- C 언어는 파일을 읽고 쓸 수 있는 기능도 제공합니다.
  - `fopen()`, `fprintf()`, `fscanf()`, `fclose()` 등

```c
FILE *file = fopen("test.txt", "w");
if (file != NULL) {
    fprintf(file, "Hello, World!\n");
    fclose(file);
}
```

### 12. **메모리 할당 (Dynamic Memory Allocation)**
- C에서는 동적 메모리 할당을 통해 프로그램 실행 중에 메모리를 동적으로 할당할 수 있습니다.
  - `malloc()`, `calloc()`, `free()`

```c
int *arr = (int*)malloc(sizeof(int) * 5);  // 크기 5인 배열 동적 할당
free(arr);  // 메모리 해제
```

### 13. **헤더 파일 (Header Files)**
- 헤더 파일은 함수 선언, 매크로, 구조체 정의 등을 포함합니다.
  - 예: `#include <stdio.h>`, `#include <stdlib.h>`

### 14. **매크로 (Macros)**
- 매크로는 컴파일 시에 코드가 미리 처리되는 방법입니다.
  - `#define`을 사용하여 상수나 함수처럼 사용할 수 있습니다.

```c
#define PI 3.14
float area = PI * radius * radius;  // PI는 3.14로 대체됩니다.
```

이 외에도 C 언어는 매우 다양한 기능을 제공합니다. 여기서 언급된 문법을 잘 활용하면 C 언어를 효과적으로 다룰 수 있습니다!
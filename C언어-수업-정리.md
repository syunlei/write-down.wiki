# 250324 4주차 C언어 수업 정리

### 저번 주차 복습코드
```C
#include <stdio.h>

int main()
{
	printf("%d\n", 10);
	int n = 10;
	printf("%d\n", n);
}

```
#### 예습 연산 코드(중요하지 않음)
```C
#include <stdio.h>

int main()
{
	int n = 10;
	int a = 1 + 2;
	int b = 10 / 3; //정수만 출력

	printf("%d\n", n);
	printf("%d\n", a);
	printf("%d\n", b);
}
```

## 하드웨어에서의 중요한 장치 top3
```
*각각 100만 씩의 속도 차이가 남(disk <-> cpu 제외)

cpu -> 모든 명령은 여기서 처리함(연산 장치)
	alu, register(가장 빠른 메모리), qc, RAM ,,, (전기 나가면 날라감)

RAM -> 메모리 (전기 나가면 날라감)

disk -> hdd, ssd (전기가 나가도 보관됨) [disk도 메모리 종류, 영구 저장에 쓰임]
```

```
RAM에 올라와야 사용 가능한 프로그램 상태가 된다.
우리가 실행하는 모든 프로그램은 RAM에 저장 되어야 실행 가능함

프로세스 = 지금 당장 실행 중인 프로그램
프로그램은 여러 개일 수 없지만 프로세스는 여러 개일 수 있다.
[아마 구글은 하나지만, 구글 여러 번 누르면 창이 여러 개 뜨는 느낌?]

cpu는 RAM 하고 만 대화한다.
cpu가 명령을 처리할 때, RAM에 저장되어 있는 명령 만을 처리한다.
cpu는 disk와 대화하지 않음 (오류, 속도, 보안 등의 문제로 인해)

[그니까 RAM은 데이터 저장, cpu는 명령어 실행, disk는 데이터 보관이며, cpu는 RAM에 있는 명령 만을 실행함]

```

## RAM 중요한 용어 정리
```
* address = 주소
* value = 값
* capacity = 용량

address(위치가 있어야 데이터를 꺼내든 보관하든 하니까)[약간 ram의 위치 주소 같은 거인 듯]
   보관 save, write
   꺼냄 read

4GB는 4개에 주소가 있다.[왜지?]

아직까지는 64bt 이상의 처리를 필요로 하는 컴퓨터는 필요하지 않음

c언어에서는 주소를 직접 처리함

```
> ### address 응용 코드
```C
#include <stdio.h>

int main()
{
	int n = 10;
	int a = 1 + 2;
	int b = 10 / 3; 

	printf("%d\n", n, sizeof(n) );
	printf("%p %d\n", &n, sizeof(&n) ); // &는 p(주소)를 출력하는듯?
	printf("%d\n", b);
	printf("%d\n", b);
}
```

## C언어 주요 문법 정리
```
1. I/O 입/출력 함수
2. 연산자
3. 제어문
4. 포인터 + 배열 + 문자열
5. 구조체
6. 함수
7. 파일 입출력
```
```
연산자는 단항과 이항이 있음, 
단항 = +a, -a , / , *, ++, --
이항 = ==, <= >= ,+,-

사칙연산 계산 우선 순위처럼, 연산자도 우선 순위가 있음, ++, --가 최우선, =이 가장 나중
```
### 산술 연산자
```C
#include <stdio.h>

int main()
{
	//산술연산자
	int a = 10;
	int b = 3;

	printf("%d\n", a + b);
	printf("%d\n", a - b);
	printf("%d\n", a * b);
	printf("%d\n", a / b); //정수의 결과 값만 냄
	printf("%d\n", a % b); //%는 나머지 연산

}
```
### 산술 연산자 result
```C
#include <stdio.h>

int main()
{
	//산술연산자
	int a = 10;
	int b = 3;

	printf("%d\n", a + b);
	int result = a + b; //result에 임시저장함
	printf("%d\n", result); //result에서 꺼내옴

	printf("%d\n", a + b);
	printf("%d\n", a - b);
	printf("%d\n", a * b);
	printf("%d\n", a / b); 
	printf("%d\n", a % b); 
}
```
### 비교 연산자(이항연산자)
```C
#include <stdio.h>

int main()
{
	//비교연산자(이항연산자)
	int a = 10;
	int b = 3;

	printf("%d\n", a == b); //같다
	printf("%d\n", a != b); //같지 않다
	printf("%d\n", a <= b); //같거나 b가 큼
	printf("%d\n", a >= b); //같거나 a가 큼
	printf("%d\n", a < b); //b가 큼
	printf("%d\n", a > b); //a가 큼 
}

```
### 단항 연산자 (+a, -a)
```C
#include <stdio.h>

int main()
{
	//단항연산자(+, -)
	int a = 10;
	int b = 3;

	printf("%d\n", a);
	printf("%d\n", +a); //양수a
	printf("%d\n", -a); //음수a

}
```
### 단항 연산자 (++, --)
```C
#include <stdio.h>

int main()
{
	//단항연산자(++, --)
	int a = 10;
	int b = 3;

	++a; //a에 1을 더함(더 간단한 코드) //읽기 연산
	printf("%d\n", a);
	a = a + 1; //a에 1을 더함(동일 코드) //쓰기 연산
	printf("%d\n", a);
}
```
### 단항 연산자 (전이, 후이 ++, -- 분별)
```C
#include <stdio.h>

int main()
{
	//단항연산자(전이++, --) 프리픽스(전이) 포스픽스(후이)
	int a = 10;
	int b = 0;

	//b = ++a; //결과값 11, 11-> ++을 먼저 계산해서 1을 증가 후 b값을 출력함
	b = a++; //결과값 11, 10 -> b값 출력 후 나중에 1을 증가, 정확한 설명으로는 1증가 전에 b에 저장, 1증가 후에 a에 저장하기 때문에 저런 결과값이 나옴
	printf("%d %d", a, b);
}
```

### 논리 연산자
```
1. and(이항 연산)
>
2. or(이항 연산)
>
3. not(단항 연산) 
```

> #### 논리 연산자 코드
```C
#include <stdio.h>

int main()
{
	//논리 연산자(값) //참과 거짓만을 가지고 수행, 참고 거짓만으로 결과값을 출력, 참은 1, 거짓은 0 (not true, false)
	int a = 1;
	int b = 0;

	printf("%d\n", a && b); //and (a와 b가 참인가?)
	printf("%d\n", a || b); //or (a 또는 b가 참인가?)
	printf("%d\n", !a); //not (참인 a가 아니라 했으니, 거짓의 결과를 만들어라)
	printf("%d\n", !b); //not (거짓인 b가 아니라 했으니, 참의 결과를 만들어라)


}
```
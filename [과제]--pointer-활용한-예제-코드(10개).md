# 최이설 예제 코드
* 포인터로 간단한 정수/주소 출력
```c
#include <stdio.h>
int main()
{
	int a = 10;
	int* b = &a;

	printf("%d %p", *b, b);
	return 0;
}
```
* 포인터를 사용해 정수값 1증가 후 출력
```c
#include <stdio.h>
int main()
{
	int d = 20;
	int* p = &d;

	*p = *p + 1;
	printf("%d\n", *p);
	return 0;
}
```
* 사용자가 입력한 세 개의 수 중 포인터를 이용해 짝수만 출력하기
```c
#include <stdio.h>
int main()
{
    int num1, num2, num3;
    int* p1 = &num1;
    int* p2 = &num2;
    int* p3 = &num3;

    printf("세 개의 수를 입력하시오 : ");
    scanf_s("%d %d %d", p1, p2, p3);

    if (*p1 % 2 == 0)
        printf("입력하신 수 중 % d는(은) 짝수입니다.\n", *p1);
    if (*p2 % 2 == 0)
        printf("입력하신 수 중 % d는(은) 짝수입니다.\n", *p2);
    if (*p3 % 2 == 0)
        printf("입력하신 수 중 % d는(은) 짝수입니다.\n", *p3);
    else
        printf("입력하신 수는 모두 홀수입니다.\n");
    return 0;
}
```
# 이시현 예제 코드
* 변수의 제곱값 저장하기
```c
#include <stdio.h>

int main()
{
	int a = 5;
	int* p = &a;

	*p = (*p) * (*p);

	printf("x의 제곱: %d\n", a);
	return 0;
}

```
* 두 값 중 더 큰 값 출력하기
```c
#include <stdio.h>

int main()
{
	int a = 20;
	int b = 22;

	int* p1 = &a;
	int* p2 = &b;

	if (*p1 > *p2)
	{
		printf("더 큰 값: %d\n", *p1);
	}
	else
	{
		printf("더 큰 값: %d\n", *p2);
	}

	return 0;
}
```
* 두 수를 나누고 몫과 나머지 출력하기
```c
#include <stdio.h>

int main()
{
	int a = 26;
	int b = 7;

	int* p1 = &a;
	int* p2 = &b;

	int q = *p1 / *p2;
	int r = *p1 % *p2;

	printf("몫: %d\n", q);
	printf("나머지: %d\n", r);

	return 0;
}

```
***

# 이혜원 예제코드
* 포인터로 두 변수 더하기
```c
#include <stdio.h>
int main()
{
int n=5;
int k=7;
int *pn =&n;
int *pk= &k;
int sum= *pn +*pk;
printf_s("합: %d\n", sum);
return0;
}
```
* 포인터를 통한 곱셈연산
```c
# include<stdio.h>
int main()
{
int a= 4;
int b=5;
int *pa= &a;
int *pb= &b;
int result =(*pa) * (*pb);
printf_s("곱셈결과: %d\n", result);
return 0;
}
```

* 포인터를 이용한 값 증가
```c
#include<stdio.h>
int main()
{int a =3;
int *pa=&a;
(*pa)++;
printf_s("a:%d\n",a);
return 0;
}
```
# 고령경 예제 코드
* 포인터로 값 바꾸기
```c
#include <stdio.h>

int main() {
    int a = 5;
    int *p = &a;

    *p = 20; 

    printf("a의 값: %d\n", a);

    return 0;
}
```
* 포인터로 사용자 입력 받기
```c
#include <stdio.h>

int main() {
    int num;
    int *p = &num;

    printf("숫자를 입력하세요: ");
    scanf("%d", p);

    printf("입력한 숫자: %d\n", *p);

    return 0;
}
```
//사용자 정의 함수 1
#include <stdio.h>
#include <conio.h>
void Something()
{
	int n = 1;
	while (n)
	{
		printf("문자를 입력하시오(q,w,e,r) : ");
		char c = _getch();
		int lhs = 10;
		int rhs = 20;
		if (c == 'q')
		{
			printf("%d\n", lhs);
		}
		else if (c == 'w')
		{
			printf("%p\n", &lhs);
		}
		else if (c == 'e')
		{
			printf("%d\n", rhs);
		}
		else if (c == 'r')
		{
			printf("%p\n", &rhs);
		}
		else
			n = 0;
	}
}
int main()
{
	Something();
}


//사용자 정의 함수 2
#include <stdio.h>
void Operator(int a, int b, int* r)
{
	*r = (a * b) / 2;
	printf("result : % d\n", *r);
}
int main()
{
	int a = 4;
	int b = 7;
	int r = NULL;

	Operator(a,b,&r);
}
-김세아-

//사용자 정의 함수 3
#include <stdio.h>

void hello() {
    printf("Hello, world!\n");
}

int main() {
    // 함수 포인터 선언
    void (*func_ptr)() = hello;

    // 함수 포인터를 통해 함수 호출
    func_ptr();

    return 0;
}

//사용자 정의 함수 4
#include <stdio.h>

void greet() {
    printf("Greetings!\n");
}

// 함수를 반환하는 함수
void (*get_function())() {
    return greet;
}

int main() {
    void (*func_ptr)() = get_function();
    func_ptr();  // greet() 호출됨
    return 0;
}
-단비-

//사용자 정의 함수 5
#include <stdio.h>

void calculate_sum_diff(int num1, int num2, int* sum_result, int* diff_result)
{
    *sum_result = num1 + num2;
    *diff_result = num1 - num2;
    printf("합 = %d, 차 = %d\n", *sum_result, *diff_result);
}

int main()
{
    int a = 15;
    int b = 7;
    int sum;
    int diff;

    calculate_sum_diff(a, b, &sum, &diff);

    printf("결과: 합 = %d, 차 = %d\n", sum, diff);

    return 0;
}

//사용자 정의 함수 6
#include <stdio.h>

void increment(int* num)
{
    (*num)++;
}

int main()
{
    int count = 5;

    printf("증가 전: count = %d\n", count);

    increment(&count);

    printf("증가 후: count = %d\n", count);

    return 0;
}
-박선호-

//사용자 정의 함수 7
#include <stdio.h>

void checkPointer(int* a)  
{
    if (a == NULL)  
    {
        printf("Hello.\n"); 
    } 
    else  
    {
        printf("%d\n", *a); 
    }
}

int main() 
{
    int* b = NULL; 
    int c = 20; 

    checkPointer(b);  
    checkPointer(&c); 

    return 0;
}

//사용자 정의 함수 8
#include <stdio.h>

void doubleNumber(int* num) 
{
    *num = *num * 2;  
}

int main() 
{
    int a = 3;
     
    printf("%d\n", a);
  
    doubleNumber(&a);
  
    printf("%d\n", a);
 
    return 0;
}
-이수빈-

//사용자 정의함수9
#include <stdio.h>
int add(int a, int b)
{
    return a + b;
}

int main()
{
    int x, y;
    printf("두 정수를 입력하세요: ");
    scanf("%d %d", &x, &y);

    int sum = add(x, y);
    printf("두 수의 합: %d\n", sum);

    return 0;
}
//사용자 정의함수10
#include <stdio.h>
bool isEven(int num) {
    return num % 2 == 0;
}

int main() {
    int number;
    printf("정수를 입력하세요: ");
    scanf("%d", &number);

    if (isEven(number)) {
        printf("%d는 짝수입니다.\n", number);
    } else {
        printf("%d는 홀수입니다.\n", number);
    }

    return 0;
}
-이우림-
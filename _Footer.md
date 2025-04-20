````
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


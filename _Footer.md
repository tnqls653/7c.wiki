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


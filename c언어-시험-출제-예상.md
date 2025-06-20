***
#include <stdio.h>

int main() {

	char* s = "ABC";

	printf("%c %c\n", s[0], "ABC"[0]); //정수면 %d
	printf("%s %s\n", s, "ABC");
	printf("%s %s\n", s+1, "ABC"+1);
	printf("%p %p\n", s, "ABC");

}

***
**결과** 
***
A A <br>
ABC ABC <br>
BC BC <br>
00007FF692FFACA4 00007FF692FFACA4 <br>
***

2. 
***
#include <stdio.h>
int main()
{
	char p[4] = "ABC"; //널문자 포함 4개, char형 메모리 4개, 배열은 문자 자체를 담음

	printf("string : %s\n", p); // 배열의 이름은 배열의 시작주소
	printf("string : %s\n", &p[0]);// 배열의 이름은 배열의 0번의 시작주소
	printf(" % c\n", p[0]);
	printf(" % c\n", p[1]);
	printf(" % c\n", p[2]);
} // 배열로 저장할 때 - 변수, 포인터로 저장할 때- 상수
***
**결과**
***
string : ABC <br>
string : ABC <br>
 A <br>
 B <br>
 C <br>
***
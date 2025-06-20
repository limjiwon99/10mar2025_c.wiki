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
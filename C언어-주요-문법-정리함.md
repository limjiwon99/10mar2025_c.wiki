1. 기본 문법

* 주석
-한 줄 주석: // 뒤에 작성된 내용은 주석으로 처리됩니다.
-여러 줄 주석: /*로 시작하고 */로 끝납니다.
c
복사
// 한 줄 주석
/* 여러 줄 주석 */
1.2. 출력과 입력
출력: printf() 함수로 화면에 출력을 합니다.
입력: scanf() 함수로 사용자의 입력을 받습니다.
c
복사
#include <stdio.h>

int main() {
    printf("Hello, World!\n");  // 출력
    int x;
    scanf("%d", &x);  // 입력
    return 0;
}
1.3. 데이터 타입
기본 데이터 타입: int, char, float, double 등.
int: 정수형.
char: 문자형.
float: 실수형.
double: 고정소수점 실수형.
c
복사
int a = 10;
char ch = 'A';
float pi = 3.14;
double value = 123.456;
2. 연산자
산술 연산자: +, -, *, /, %
비교 연산자: ==, !=, >, <, >=, <=
논리 연산자: &&, ||, !
대입 연산자: =, +=, -=, *=, /=, %=
증감 연산자: ++, --
c
복사
int x = 5, y = 3;
int result = x + y;  // 8
if (x > y) {
    printf("x는 y보다 큽니다.\n");
}
3. 조건문
3.1. if문
c
복사
if (조건) {
    // 조건이 참일 때 실행되는 코드
} else {
    // 조건이 거짓일 때 실행되는 코드
}
3.2. switch문
c
복사
switch (변수) {
    case 값1:
        // 값1일 때 실행되는 코드
        break;
    case 값2:
        // 값2일 때 실행되는 코드
        break;
    default:
        // 모든 경우에 해당하지 않으면 실행되는 코드
}
4. 반복문
4.1. for문
c
복사
for (초기화; 조건; 증감) {
    // 조건이 참일 때 실행되는 코드
}
4.2. while문
c
복사
while (조건) {
    // 조건이 참일 때 실행되는 코드
}
4.3. do-while문
c
복사
do {
    // 조건이 참일 때 실행되는 코드
} while (조건);
5. 배열
배열은 동일한 타입의 데이터가 연속적으로 저장되는 자료구조입니다.

c
복사
int arr[5] = {1, 2, 3, 4, 5};  // 5개의 정수 배열
printf("%d\n", arr[0]);  // 첫 번째 원소 출력
6. 포인터
포인터는 변수의 메모리 주소를 저장하는 변수입니다.

c
복사
int a = 10;
int *ptr = &a;  // ptr은 a의 주소를 저장
printf("%d\n", *ptr);  // ptr이 가리키는 값 출력 (10)
7. 함수
C에서 함수는 코드의 재사용을 위해 사용됩니다. 함수는 정의 후 호출하여 사용할 수 있습니다.

c
복사
#include <stdio.h>

void greet() {
    printf("Hello, World!\n");
}

int main() {
    greet();  // 함수 호출
    return 0;
}
8. 구조체
구조체는 서로 다른 데이터 타입을 하나로 묶어서 하나의 단위로 다룰 수 있게 해주는 자료형입니다.

c
복사
struct Person {
    char name[50];
    int age;
};

struct Person p1 = {"John", 30};
printf("%s, %d\n", p1.name, p1.age);
9. 파일 입출력
파일을 읽거나 쓸 때는 fopen(), fclose(), fread(), fwrite() 등의 함수를 사용합니다.

c
복사
#include <stdio.h>

int main() {
    FILE *file = fopen("example.txt", "w");  // 파일 열기 (쓰기 모드)
    if (file != NULL) {
        fprintf(file, "Hello, File!\n");  // 파일에 내용 쓰기
        fclose(file);  // 파일 닫기
    }
    return 0;
}
10. 동적 메모리 할당
동적 메모리 할당을 위해 malloc(), calloc(), realloc(), free() 함수를 사용합니다.

c
복사
int *ptr = (int *)malloc(sizeof(int) * 5);  // 5개의 정수를 저장할 메모리 할당
if (ptr != NULL) {
    ptr[0] = 10;  // 동적 메모리에 값 저장
    free(ptr);  // 메모리 해제
}
11. 헤더 파일
헤더 파일은 외부 라이브러리와의 연결을 제공하고, 함수 선언 및 상수 정의 등을 포함합니다. 표준 라이브러리를 사용할 때는 #include 지시어를 사용합니다.

c
복사
#include <stdio.h>  // 표준 입출력 라이브러리
#include <stdlib.h>  // 표준 라이브러리 (메모리 할당 등)
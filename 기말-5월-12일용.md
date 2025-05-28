# 내용정리
## 5월 12일용
### 코드 1
```c
#include <stdio.h>
int main()
{
  int n = 10; // 정수형 변수 n선언-> 10으로 초기화
  int n2 = n; // n2= 10
  int* p = &n; // 포인터 변수 p가 n의 주소 저장
  int* p2 = p; // 포인터 p2도 n을 가리킴
```
- 결과 

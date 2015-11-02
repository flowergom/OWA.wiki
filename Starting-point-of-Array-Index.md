####문제 0.i#####
#####Q. 대부분의 프로그래밍 언어에서 배열의 인덱스는 0부터 시작한다. 개체에 번호를 붙일 때, 0부터 세는 것과 1부터 세는 것의 장점은 각각 무엇인가?#####
#####S. kcased #####
1. 컴퓨터는 이진수를 사용하여 데이터를 표현한다. 숫자를 표현할 때 0부터 세는 것은 1을 더 셀 수 있는 장점이 있다.
일반적인 1byte = 8bit 공간에 숫자 계산한다고 가정할 때 부호없이 
```
0부터 셀 때 255 : 1111 1111
1부터 셀 때 255 : 1000 0000 0 > 2byte 필요 0000 0001 0000 0000
```

2. 배열계산에서의 0부터 시작

![chapter0](https://github.com/flowergom/OWA/blob/master/Exercise/Week1/kcased/chapter0.jpg)


###### 참고(by swookpark)
0으로 시작하는 언어 : C++, C#, C, D, Java, python

1으로 시작하는 언어 : Algol, Fortran, Pascal


#### 0으로 시작할때 장점(Dijkstra)
http://www.cs.utexas.edu/users/EWD/transcriptions/EWD08xx/EWD831.html
# 5. 코드의 흐름을 제어하기
 
<br/>
 
## 5.2 반복문
### foreach

배열 또는 컬렉션을 순회하며 각 데이터 요소에 차례대로 접근하도록 해준다.

```csharp
foreach( 데이터형식 변수명 in 배열_또는_컬렉션)
    코드_또는 _코드블록
```

위와 같이 foreach문은 `in` 키워드와 함께 사용한다.

```csharp
int[] arr = new int[]{0, 1, 2, 3, 4}; // 배열 선언

foreach (int a in arr)
{
    Console.WriteLine(a);
}
```

<br/>

## 5.3 점프문
- break
- continue
- goto
- return
- throw

### goto

goto문은 점프문 중에서도 가장 터프한 점프문이다.

```csharp
goto 레이블;

레이블 :
    // 이어지는 코드
```

- 레이블(Label)
    - 코드 안의 위치를 나타내는 표지판 같은 존재
- goto문은 레이블이 가리키는 곳으로 뛰어 넘어 감
- but, goto문은 흐름을 자주 끊어 가독성이 좋지 않기때문에 잘 사용하지 않음


<br/>


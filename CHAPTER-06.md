# 6. 메소드로 코드 간추리기
 
<br/>
 
## 6.4 참조에 의한 매개 변수 전달
값에 의한 전달이 매개 변수가 변수나 상수로부터 값을 복사하는 것과는 달리, 참조에 의한 전달은 매개 변수가 메소드에 넘겨진 원본 변수를 직접 참조한다.

따라서 *메소드 안에서 매개 변수를 수정하면 이 매개 변수가 참조하고 있는 원본 변수에 수정이 이루어지게 된다.*

### ref 키워드

C#에서의 참조에 의한 매개 변수 전달은 다음과 같이 ref 키워드를 매개 변수 앞에 붙여주면 된다.

```csharp
static void Swap(ref int a, ref int b)
{
    int temp = b;
    b = a;
    a = temp;
}
```

메소드 호출할 때도 마찬가지로 ref 키워드를 매개변수 앞에 붙여주면 된다.

```csharp
int x = 3;
int y = 4;

Swap(ref x, ref y);
```

 
<br/>
 
## 6.5 출력 전용 매개변수
하나의 메소드에서 여러 개의 결과를 반환받고 싶다면 ref만으로도 가능하지만, out 키워드를 사용한 출력 전용 매개변수를 이용하면 더욱 안전하게 결과를 얻을 수 있다.

```csharp
void Divide(int a, int b, out int quotient, out int remainder) 
{
    quotient = a/b;
    remainder = a%b;
}
```

다음은 out 키워드를 이용하여 Divide() 메소드를 호출하는 코드다.

```csharp
int a = 20;
int b = 3;
int c;
int d;

Divide (a, b, out c, out d);
Console.WriteLine("Quotient : {0}, Remainder {1}", c, d);
```

- out 키워드와 ref 키워드의 차이
    - ref 키워드를 이용해 매개변수를 넘기는 경우 메소드가 해당 매개변수에 결과를 저장하지 않아도 컴파일러는 아무런 경고를 하지 않음
    - out 키워드를 이용해 매개변수를 넘기는 경우 메소드가 해당 매개변수에 결과를 저장하지 않으면 컴파일러가 에러 메시지를 출력함
- 메소드를 호출하는 쪽에서는 초기화하지 않은 지역 변수를 out 매개변수로 넘기는 것이 가능함
 
<br/>
 
## 6.7 가변길이 매개변수
가변길이 매개 변수란, 그 개수가 유연하게 변할 수 있는 매개 변수를 말한다.

가변길이 매개 변수는 다음과 같이 `params 키워드`와 배열을 이용해 선언한다.

```csharp
int Sum( params int[] args)
{
    int sum = 0;

    for(int i=0; i<args.Length; i++)
    {
        sum += args[i];
    }
    
    return sum;
}
```

가변길이 매개 변수를 이용하여 메소드를 선언하면, 다음과 같이 매개 변수를 달리해서 호출할 수 있다.

```csharp
int total = 0;

total = Sum(1, 2);
total = Sum(1, 2, 3);
total = Sum(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
```
# 델리게이트와 이벤트

<br/>

## 13.1 델리게이트란?
델리게이트는 콜백을 구현하기 위해 사용된다. 

델리게이트에 메소드의 주소를 할당한 후 델리게이트를 호출하면 이 델리게이트가 메소드를 호출해준다.

```csharp
한정자 delegate 반환형식 델리게이트이름 ( 매개_변수_목록 );
```

델리게이트는 메소드에 대한 참조이기 때문에 자신이 참조한 메소드의 반환 형식과 매개 변수를 명시해줘야 한다.

💡 델리게이트를 이용하여 콜백을 구현하는 과정

1. 델리게이트를 선언한다.
2. 델리게이트의 인스턴스를 생성한다. 인스턴스를 생성할 때는 델리게이트가 참조할 메소드를 매개 변수로 넘긴다.
3. 델리게이트를 호출한다.

ex.

MyDelegate 선언

```csharp
delegate int MyDelegate( int a, int b );
```

델리게이트가 참조할 메소드

```csharp
int Plus( int a, int b )
{
    return a + b;
}

int Minus( int a, int b ) 
{
    return a - b;
}
```

이 메소드들을 MyDelegate가 참조하도록 하여 델리게이트를 호출해보자.

```csharp
MyDelegate Callback;

// 델리게이트는 형식(Type)이기 때문에 인스턴스를 생성해야 함
Callback = new MyDelegate( Plus ); 
Console.WriteLine( Callback( 3, 4 ) );  // 7 출력

Callback = new MyDelegate( Minus );
Console.WriteLine( Callback( 7, 5 ) );  // 2 출력
```

<br/>

## 13.2 델리게이트는 왜, 그리고 언제 사용하나요?
값이 아닌 코드 자체를 매개 변수를 넘기고 싶을 때에 델리게이트를 사용한다.

ex. *배열을 정렬하는 메소드를 만들 때, 어떤 기준으로 정렬하도록 만들것인가?*

이럴 때 델리게이트를 사용한다면, 비교 메소드를 참조할 델리게이트를 매개 변수로 받도록 정렬 메소드를 작성해 놓으면 고민이 해결된다.

1) 델리게이트를 선언한다

```csharp
delegate int Compare(int a, int b);
```

2) Compare 델리게이트가 참조할 비교 메소드를 작성한다.

```csharp
static int AscendComparer(int a, int b)
{
    if (a > b)
        return 1;
    else if( a == b )
        return 0;
    else
        return -1;
} 
```

3) 정렬할 배열과 비교 메소드를 참조할 델리게이트를 매개 변수로 받는 정렬 메소드를 작성한다.

```csharp
static void BubbleSort(int[] DataSet, Compare Comparer)
{
    int i = 0;
    int j = 0;
    int temp = 0;
    
    for (i=0; i < DataSet.Length-1; i++)
    {
        for (j=0; j < DataSet.Length - (i + 1); j++)
        {
            if ( Comparer( DataSet[j], DataSet[j+1] ) > 0 )
            {
                temp = DataSet[j+1];
                DataSet[j+1] = DataSet[j];
                DataSet[j] = temp;
            }
        }
    }
}
```

4) 정렬 메소드를 호출하면 정렬 방식이 분리된 정렬 코드를 얻을 수 있다.

```csharp
int[] array = { 3, 7, 4, 2, 10 };
BubbleSort(array, new Compare(AscendComparer)); 
```

내림차순으로 정렬하고 싶다면 Comparer가 참조할 메소드를 새로 구현해 BubbleSort를 호출 할 때 매개 변수를 넘기면 됨

<br/>

## 13.3 일반화 델리게이트
델리게이트를 형식 매개 변수를 이용해 선언하면 일반화 메소드도 참조할 수 있다.

```csharp
delegate int Compare<T>(T a, T b);
```

델리게이트를 매개변수로 사용하는 메소드에서도 형식 매개 변수를 받아들이도록 변경해야 한다.

```csharp
static void BubbleSort<T>( T[] DataSet, Compare<T> Comparer ) { }
```

델리게이트가 참조할 메소드 또한 일반화 메소드여야 한다.

```csharp
static int AscendCompare<T>(T a, T b) where T : IComparable<T>
{
    return a.CompareTo(b);
}
```

<br/>

## 13.3 일반화 델리게이트
델리게이트를 형식 매개 변수를 이용해 선언하면 일반화 메소드도 참조할 수 있다.

```csharp
delegate int Compare<T>(T a, T b);
```

델리게이트를 매개변수로 사용하는 메소드에서도 형식 매개 변수를 받아들이도록 변경해야 한다.

```csharp
static void BubbleSort<T>( T[] DataSet, Compare<T> Comparer ) { }
```

델리게이트가 참조할 메소드 또한 일반화 메소드여야 한다.

```csharp
static int AscendCompare<T>(T a, T b) where T : IComparable<T>
{
    return a.CompareTo(b);
}
```

<br/>

## 13.4 델리게이트 체인
델리게이트 하나가 여러 개의 메소드를 동시에 참조할 수 있다.

ex.

```csharp
delegate void ThereIsAFire( string location );

void Call119( string location )
{
    Console.WriteLine("소방서죠? 불났어요! 주소는 {0}", location);
}

void ShoutOut( string location )
{
    Console.WriteLine("피하세요! {0}에 불이 났어요!", location);
}

void Escape( string location )
{
    Console.WriteLine("{0}에서 나갑시다!");
}
```

이렇게 선언한 메소드들은 ThereIsAFire 델리게이트의 인스턴스가 자신들을 동시에 참조할 수 있도록 `+=` 연산자를 이용해 결합할 수 있다.

```csharp
ThereIsAFire Fire = new ThereIsAFire ( Call119 );
Fire += new ThereIsAFire ( ShoutOut );
Fire += new ThereIsAFire ( Escape );
```

이렇게 결합해놓은 델리게이트는 다음과 같이 호출하면 자신이 참조하고 있는 메소드 모두를 호출한다.

```csharp
Fire( "우리집" );
```

→ 델리게이트 체인은 여러 개의 콜백을 호출해야 할 때 유용하다.

💡 **+= 연산자 외에 델리게이트 체인 만드는 방법**

```csharp
ThereIsAFire Fire = new ThereIsAFire ( Call119 )
                  + new ThereIsAFire ( ShoutOut )
                  + new ThereIsAFire ( Escape );

// Delegate.Combine() 메소드 사용하기
ThereIsAFire Fire = (ThereIsAFire) Delegate.Combine(
                             new ThereIsAFire ( Call119 ),
                             new ThereIsAFire ( ShoutOut ),
                             new ThereIsAFire ( Escape ) );
```

💡 **델리게이트 체인에서 특정 델리게이트를 끊어내야 하는 경우**

-= 연산자를 이용하면 된다. 물론 체인을 만들때와 같이 - 와 =를 이용하는 방법도 있고, `Delegate.Remove()` 메소드를 이용하는 방법도 있다.

<br/>

## 13.5 익명 메소드
익명 메소드란, 이름이 없는 메소드를 말하며 delegate 키워드를 이용하여 선언한다.

```csharp
델리게이트 인스턴스 = delegate ( 매개변수_목록 )
                    {
                       // 실행하고자 하는 코드
                    }
```

ex.

```csharp
delegate int Calculate( int a, int b );
```

다음은 델리게이트가 익명 메소드를 참조한다.

```csharp
public static void Main()
{
    Calculate Calc;

    Calc = delegate ( int a, int b )
           {
               return a + b;
           }
    Console.WriteLine( "3 + 4 : {0}", Calc( 3, 4 ) );
}
```

익명 메소드는 당연히 자신을 참조할 델리게이트의 형식과 동일한 형식으로 선언되어야 한다.

<br/>

## 13.6 이벤트 : 객체에서 일어난 사건 알리기

이벤트의 동작 원리는 델리게이트와 거의 비슷하며, 델리게이트를 event 한정자로 수식해서 만든다.

다음은 이벤트를 선언하고 사용하는 절차다.

<br/>

① 델리게이트를 선언한다. 이 델리게이트는 클래스 밖에 선언해도 되고 안에 선언해도 된다.

```csharp
delegate void EventHandler(string message);
```

② 클래스 내에 ①에서 선언한 델리게이트의 인스턴스를 event 한정자로 수식해서 선언한다.

```csharp
class MyNotifier
{
    public event EventHandler SomethingHappend;
    public void DoSomething(int number)
    {
        int temp = number % 10;
        
        if ( temp != 0 && temp % 3 == 0)
        {
            SomethingHappend(String.Format("{0} : 짝", number));
        }
    }
}
```

③ 이벤트 핸들러를 작성한다. 이벤트 핸들러는 ①에서 선언한 델리게이트와 일치하는 메소드면 된다.

```csharp
class MainApp
{
    static public void MyHandler(String message)
    {
        Console.WriteLine(message);
    }
    
    // ...
}
```

④ 클래스의 인스턴스를 생성하고 이 객체의 이벤트에 ③에서 작성한 이벤트 핸들러를 등록한다.

```csharp
class MainApp
{
    static public void MyHandler(string message)
    {
        Console.WriteLine(message);
    }
    
    static void Main(string[] args)
    {
        MyNotifier notifier = new MyNotifier();
        notifier.SomethingHappened += new EventHandler( MyHandler );
        
        for (int i = 1; i < 30; i++) 
        {
            notifier.DoSomething(i);
        }
    }
}
```

⑤ 이벤트가 발생하면 이벤트 핸들러가 호출된다.

```csharp
class MainApp
{
    static public void MyHandler(string message)
    {
        Console.WriteLine(message);
    }
    
    static void Main(string[] args)
    {
        MyNotifier notifier = new MyNotifier();
        notifier.SomethingHappened += MyHandler;
        
        for (int i = 1; i < 3-; i++)
        {
            notifier.DoSomething(i);
        }
    }
}
```

<br/>

## 13.7 델리게이트와 이벤트
**이벤트는 public 한정자로 선언되어 있어도 자신이 선언되어 있는 클래스 외부에서는 호출이 불가능하다.** 반면 델리게이트는 public이나 internal로 수식되어 있으면 클래스 외부에서라도 얼마든지 호출이 가능하다.

```csharp
delegate void EventHandler(string message);

class MyNotifier
{
    public event EventHandler SomethingHappened;
    // ...
}

class MainApp
{
    static void Main(string[] args)
    {
        MyNotifier notifier = new MyNotifier();
        notifier.SomethingHappend("테스트");    // 에러! 객체 외부에서 직접 호출할 수 없음
    }
}
```

외부에서 이벤트가 호출될 수 없다는 사실은 견고한 이벤트 기반 프로그래밍에 대한 기대를 가능하게 한다. 

델리게이트는 델리게이트대로 콜백 용도로 사용하고, 이벤트는 이벤트대로 객체의 상태 변화나 사건의 발생을 알리는 용도로 구분해서 사용해야 한다.

<br/>
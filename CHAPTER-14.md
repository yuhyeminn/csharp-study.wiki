# 14. 람다식

<br/>

## 14.2 처음 만드는 람다식
람다식으로 만드는 익명 메소드는 무명 함수(Anonymous Function)라는 이름으로 부른다. 

```csharp
매개_변수_목록 => 식
```

=> 연산자는 입력 연산자다. 이 연산자는 그저 매개 변수를 전달하는 역할을 한다.

ex.

두 개의 int 형식 매개 변수 a, b를 받아 둘을 더해 반환하는 익명 메소드를 람다식으로 생성

```csharp
delegate int Calculate(int a, int b);

// ...
static void Main(string[] args)
{
    Calculate calc = (int a, int b) => a + b;
}
```

C# 컴파일러는 위 코드를 한층 더 간결하게 만들 수 있는 `형식 유추(Type Inference)` 라는 기능을 제공한다. 

형식 유추를 이용하면 다음과 같이 람다식에서 매개 변수의 형식을 제거할 수 있다.

```csharp
Calculate calc = (a, b) => a + b;
```

<br/>


## 14.3 문 형식의 람다식

식 형식의 람다식으로는 반환 형식이 없는 무명 함수를 만들 수 없지만, 문 형식의 람다식을 이용하면 가능하다.

```csharp
(매개_변수_목록) => {
                       문장1;
                       문장2;
                   }
```

<br/>

## 14.4 Func와 Action으로 더 간편하게 무명 함수 만들기
.NET 프레임워크는 Func와 Action 델리게이트를 미리 선언해뒀다.

Func 델리게이트는 결과를 반환하는 메소드를 참조하기 위해, Action 델리게이트는 결과를 반환하지 않은 메소드를 참조한다.

### Func 델리게이트

Func 델리게이트는 결과를 반환하는 메소드를 참조하기 위해 만들어졌으며, .NET 프레임워크에는 모두 17가지 버전의 Func 델리게이트가 준비되어 있다.

```csharp
public delegate TResult Func<out TResult>()
public delegate TResult Func<in T, out TResult>(T arg)
public delegate TResult Func<in T1, in T2, out TResult>(T1 arg1, T2 arg2)
public delegate TResult Func<int T1, in T2, in T3, out TResult>(T1 arg1, T2 arg2, T3 arg3)
...
```

모든 Func 델리게이트의 형식 매개변수 중 가장 마지막에 있는 것이 반환 형식이다.

ex. 

Func<TResult> 사용 예

```csharp
Func<int> fun1 = () => 10;    // 입력 매개 변수는 없으며, 무조건 10을 반환
Console.WriteLine(func1());   // 10 출력
```

Func<T1, TResult> 사용 예

```csharp
Func<int, int> func2 = (x) => x*2;
Console.WriteLine(func2(3));
```

### Action 델리게이트

Action 델리게이트도 Func 델리게이트와 거의 똑같지만, Action 델리게이트는 반환 형식이 없다는 차이점이 있다. Action 델리게이트도 17개의 버전이 .NET 프레임워크에 선언되어 있다.

```csharp
public delegate void Action<>()
public delegate void Action<in T>(T arg)
public delegate void Action<in T1, in T2>(T1 arg1, T2 arg2)
public delegate void Action<in T1, in T2, in T3>(T1 arg1, T2 arg2, T3 arg3)
...
```

Func와 달리 어떤 결과를 반환하는 것을 목적으로 하지 않고, 일련의 작업을 수행하는 것이 목적이다.

ex.

Action 사용 예

```csharp
Action act1 = () => Console.WriteLine("Action()");
act1();
```

Action<T>의 사용 예

```csharp
int result = 0;
Action<int> act2 = (x) => result = x * x;

act2(3);
Console.WriteLine("result : {0}", result);
```

<br/>

## 14.5 식트리
식 트리란, 식을 트리로 표현한 자료 구조를 말한다. **식 트리는 한 부모 노드가 단 두개만의 자식 노드를 가질 수 있는 이진 트리(Binary Tree)**이다.

식 트리에서 **연산자는 부모 노드**가 되며, **피연산자는 자식 노드**가 된다.

**💡 식 트리 자료구조는 컴파일러나 인터프리터를 제작하는 데도 응용된다.**

컴파일러는 프로그래밍 언어의 문법을 따라 작성된 소스 코드를 분석해서 식 트리로 만든 후 이를 바탕으로 실행 파일을 만든다.

C#은 프로그래머가 C# 코드 안에서 직접 식 트리를 조립하고 컴파일해서 사용할 수 있는 기능을 제공한다. 즉, 프로그램 실행 중에 동적으로 무명 함수를 만들어 사용할 수 있게 해준다.

**💡 .NET 프레임워크의 System.Linq.Expressions 네임스페이스에서 식 트리를 다루는 데 필요한 클래스를 제공한다.**

바로 Expression 클래스와 그의 파생클래스들이다.

- Expression 클래스
    - 식 트리를 구성하는 노드를 표현함
    - abstract로 선언되어 자신의 인스턴스는 만들 수 없지만, 파생 클래스의 인스턴스를 제공함
    - Expression 클래스의 정적 팩토리 메소드들은 Expression 클래스의 파생 클래스들의 인스턴스를 생성하는 기능을 제공함

```csharp
Expression const1 = Expression.Constant(1);                 // 상수 1
Expression param1 = Expression.Parameter(typeof(int), "x"); // 매개 변수 x

Expression exp = Expression.Add(const1, param1);            // 1 + x
```

- exp는 실행 가능한 상태가 아니라 그저 '데이터' 상태임
    - 식 트리는 결국 '식'을 트리에 표현한 것에 불과함
- exp가 자신의 트리 자료 구조 안에 정의되어 있는 식을 실행하려면 람다식으로 컴파일되어야 함
    - 람다식으로의 컴파일은 Expression<TDelegate> 클래스를 이용함

```csharp
Expression<Func<int, int>> lambda1 =
    Expression<Func<int, int>>.Lambda<Func<int, int>>(
        exp, new ParameterExpression[]{ (ParameterExpression)param1 });

// 실행 가능한 코드로 컴파일
Func<int, int> compiledExp = lambda1.Compile();

// 컴파일한 무명 함수 실행
Console.WriteLine( compiledExp(3) ); // x = 3이면 1+x=4이므로 4 출력
```

**💡 람다식 이용해서 식 트리 만들기**

```csharp
using System;
using System.Linq.Expressions;

namespace ExpressionTreeViaLambda
{
    class MainApp
    {
        static void Main(string[] args)
        {
            Expression<Func<int, int, int>> expression = 
                (a, b) => 1 * 2 + (a-b);
            Func<int, int, int> func = expression.Compile();
            
            // x = 7, y = 8
            Console.WriteLine("1*2+({0}-{1}) = {2}", 7, 8, func(7, 8));
        }
    }
}
```

<br/>
# 17. dynamic 형식
 
<br/>
 
## 17.1 dynamic 형식 소개
dynamic 형식도 int, string처럼 또 하나의 데이터 형식이며, 형식 검사가 컴파일할 때 이루어지는 다른 형식과는 달리 실행할 때 이루어진다.

```csharp
class MyClass
{
    public void FuncAAA()
    {  // Do Noting }
}

class MainApp
{
    static void Main(string[] args)
    {
        dynamic obj = new MyClass();
        obj.FuncAAA();
        obj.FuncBBB();
    }
}
```

→ MyClass에 FuncBBB 메소드가 선언되어있지 않지만, dynamic 형식으로 선언된 obj는 일단 컴파일러의 형식 검사는 피한다.

→ 컴파일러가 dynamic 키워드를 만나면 형식 검사를 실행할 때 하도록 미루기 때문이다.

→ dynamic 형식으로 인해 형식 검사를 못하는 문제는 바로 이 테스트 단계에서 발견하여 제거할 수 있다.
 
<br/>
 
### 17.1.1 오리 타이핑

객체 지향 프로그래밍에서는 C#에서 어떤 형식이 오리(Duck)라고 인정받으려면 그 형식의 조상 중에 오리가 있어야 한다.

But, 오리 타이핑에서 어떤 형식이 오리로 인정을 받으려면 어느 형식으로부터 상속받는지는 전혀 중요하지 않고 오리처럼 걷고, 오리처럼 헤엄치고, 오리처럼 꽉꽉거리기만 하면 된다.

```csharp
class Duck
{
    public void Walk()
    { Console.WriteLine("Duck.Walk"); }
    
    public void Swim()
    { Console.WriteLine("Duck.Swim"); }
    
    public void Quack()
    { Console.WriteLine("Duck.Quack"); }
}

class Mallard : Duck
{

}

class Robot
{
    public void Walk()
    { Console.WriteLine("Duck.Walk"); }
    
    public void Swim()
    { Console.WriteLine("Duck.Swim"); }
    
    public void Quack()
    { Console.WriteLine("Duck.Quack"); }
}
```

오리타이핑 관점에서 보면 Duck도 오리이고, Robot도 오리이다.

But, C# 컴파일러는 Robot을 오리로 인정하지 않는다. 다음과 같이 Duck 배열에 Robot을 넣는다면 에러 메시지를 내뱉을 것이다.

```csharp
Duck[] arr = new Duck[]{ new Duck(), new Mallard(), new Robot() };
```

이런 경우 dynamic 형식을 통해 해결할 수 있다. dynamic 형식이 형식 검사를 실행할 때로 미룬다는 점을 이용한다.

```csharp
dynamic[] arr = new dynamic[] {new Duck(), new Mallard(), new Robot()};

foreach (dynamic duck in arr)
{
    Console.WriteLine(duck.GetType());
    duck.Walk();
    duck.Swim();
    duck.Quack();

    Console.WriteLine();
}
```
 
<br/>
 
**💡 오리 타이핑은 왜 사용할까?**

인터페이스를 잘 설계하려면 추상화를 잘 해야하는데, 이를 잘못 설계했다가는 나중에 파생 클래스를 수정해야 할 일이 생기면 인터페이스부터 자신의 파생 클래스들, 형제 클래스들을 줄줄히 수정해야 하는 일이 생긴다. 오리 타이핑은 이런 문제를 만났을 때 좀 더 유연하게 해결할 수 있도록 돕는다.

<br/>

## 17.2 동적 언어와의 상호 운용성을 위한 dynamic 형식
CLR(Common Language Runtime)은 IL(Intermediate Language)로 컴파일할 수 있는 언어들은 지원하지만, 파이썬이나 루비처럼 실행할때 코드를 해석해서 실행하는 동적언어는 지원할 수 없었다.

그래서 마이크로 소프트는 동적 언어를 실행할 수 있도록 해주는 플랫폼인 DLR(Dynamic Language Runtime)을 선보였다. 다음은 DLR의 특징(장점)이다.

- DLR은 CLR 위에서 동작함
- 파이썬이나 루비와 같은 동적 언어를 .NET 플랫폼에서 실행할 수 있음
- 동적 언어의 코드에서 만들어진 객체를 정적 언어의 코드에서 접근할 수 있게 해줌
- CLR 관점에서 DLR API를 기반으로 구현된 동적언어라도 호스팅할 수 있음
 
<br/>
 
💡 **dynamic을 CLR과 DLR 사이의 상호 운용성 문제를 해결하는 데도 사용할 수 있다.**

미리 형식 검사를 할 수 없는 동적 형식 언어에서 만들어진 객체를 C#의 dynamic 형식이 받아낼 수 있다.
 
<br/>
 
💡 **DLR이 제공하는 클래스**

- ScriptRuntime
    - 동적 언어를 호스팅하는 시작점
- ScriptScope
    - 네임스페이스를 나타냄. 호스트는 ScriptScope 객체 안에 동적 언어 코드에서 사용하는 변수에 값을 대입하거나 읽을 수 있음
- ScriptEngine
    - 스크립트 엔진은 언어의 구문을 나타냄. 코드를 실행하고 ScriptScope와 ScriptSource를 생성하는 다양한 방법을 제공함
- ScriptSource
    - 소스 코드를 읽어들이는 여러 메소드와 읽어들인 소스 코드를 다양한 방법으로 실행하는 메소드를 제공함
- CompiledCode
    - 컴파일된 코드를 나타냄. 한 번 컴파일해놓고 여러 번 반복해서 실행하는 코드를 나타내는 데 사용됨
    
 
<br/>
 
ex. **파이썬 소스 코드 파일을 ScriptRuntime 객체가 읽어 실행하는 예제**

ScriptRuntime 객체는 소스 코드 파일의 경로를 넘겨받아 실행할 수 있다.

```csharp
ScriptRuntime runtime = Python.CreateRuntime();
dynamic result = runtime.ExecuteFile("namecard.py");
```
 
<br/>
 
ex. **문자열에 담긴 파이썬 코드를 실행하는 예제**

ScriptEngine, ScriptScope, ScriptSource 클래스를 이용하면 된다.

```csharp
ScriptEngine engine = Python.CreateEngine();
ScriptScope scope = engine.CreateScope();
scope.SetVariable("n", "박상현");
scope.SetVariable("p", "010-123-4566");

ScriptSource source = engine.CreateScriptSourceFromString(
		@"
class NameCard :
    name = ''
    phone = ''
    
    def __init__(self, name, phone) :
        self.name = name
        self.phone = phone
        
    def printNameCard(self) :
        print self.name + ', ' + self.phone
        
NameCard(n,p)
");

dynamic result = source.Execute(scope);
result.printNameCard();

Console.WriteLine("{0}, {1}", result.name, result.phone);
```

→ 이렇게 받아낸 파이썬 출신의 객체는 C# 코드에서 직접 메소드를 호출할 수도 있고 필드에 접근하는 것도 가능하다.

 
<br/>
 
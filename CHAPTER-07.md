# 7. 클래스
 
<br/>
 
## 7.6 this 키워드
### this() 생성자

this가 객체 자신을 지칭하는 키워드인 것 처럼, this()는 자기 자신의 생성자를 가리킨다.

this()는 생성자에서만 사용될 수 잇고, 생성자의 코드 블록의 안쪽이 아닌 앞쪽에서만 사용이 가능하다.

```csharp
class MyClass
{
    int a, b, c;
    
    public MyClass()
    {
        this.a = 5425;
    }

    public MyClass(int b) : this()
    {
        this.b = b;
    }

    public MyClass(int b, int c) : this( b )
    {
        this.c = c;
    }
}

```

<br/>

## 7.8 상속으로 코드 재활용하기
파생 클래스의 이름 뒤에 콜론(:)을 붙여주고 그 뒤에 상속받을 기반 클래스의 이름을 붙여주면 된다.

```csharp
Class 기반 클래스
{
    // 멤버 선언
}

class 파생 클래스 : 기반 클래스
{
    // 아무 멤버를 선언하지 않아도 기반 클래스의 모든 것을 물려받아 갖게 된다.
    // 단, private로 선언된 멤버는 제외된다.
}
```

### base() 키워드

this()가 자기 자신의 생성자인 것 처럼, base()는 기반 클래스의 생성자다. base()에 매개 변수를 넘겨 호출하면 기반 클래스의 생성자를 통해 원하는 결과를 얻을 수 있다.

```csharp
class Base
{
    protected string Name;
    public Base(string Name)
    {
        this.Name = Name;
    }
}

class Derived : Base
{
    public Derived(string Name) : base(Name)
    {
        Console.WriteLine("{0}.Derived()", this.Name);
    }
}
```

### sealed 한정자 : 상속 불가

seal 한정자를 이용하면 의도하지 않은 상속이나 파생 클래스의 구현을 막기 위해 상속이 불가능하도록 클래스를 선언할 수 있다. 

```csharp
sealed class Base
{
    // ...
}

class Derived : Base
{
    // ...
}
```

이 클래스는 '상속 봉인'이 되어 (봉인클래스) 이로부터 상속받으려는 시도가 컴파일러로부터 발견됐을 때 에러 메시지가 출력된다.

<br/>

## 7.9 기반 클래스와 파생 클래스 사이의 형식 변환, 그리고 is와 as
### is 연산자

객체가 해당 형식에 해당하는지를 검사하여 그 결과를 bool 값으로 반환한다.

```csharp
Mammal mammal = new Dog();
Dog dog;

if (mammal is Dog)
{
    dog = (Dog)mammal;
    dog.Bark();
}
```

### as 연산자

형식 변환 연산자와 같은 역할을 한다. 다만 형변환 연산자가 변환에 실패하는 경우 예외를 던지는 반면에 as 연산자는 객체 참조를 null로 만든다는 것이 다르다.

```csharp
Mammal mammal2 = new Cat();

Cat cat = mammal2 as Cat;
if (cat != null)
{
    cat.Meow();
}
```

일반적으로 as 연산자를 사용하는 쪽이 더 권장된다.

단, as 연산자는 참조 형식에 대해서만 사용이 가능하므로 값 형식의 객체는 기존의 형식 변환 연산자를 사용해야 한다.

<br/>

## 7.10 오버라이딩과 다형성
### 오버라이딩(overriding)

오버라이딩을 할 메소드는 virtual 키워드로 한정되어 있어야 한다.

오버라이딩하는 측에서는 기반 클래스에 선언되어 있던 Initialize() 메소드를 재정의하고 있음을 컴파일러에게 알려야 하므로 override로 한정해줘야 한다.

```csharp
class ArmorSuit
{
    public virtual void Initialize()
    {
        Console.WriteLine("Armored");
    }
}

class IronMan : ArmorSuit
{
    public override void Initialize()
    {
        base.Initialize();
        Console.WriteLine("Repulsor Rays Armed");
    }
}
```

<br/>

## 7.11 메소드 숨기기
메소드 숨기기란, CLR에게 기반 클래스에서 구현된 버전의 메소드를 감추고 파생 클래스에서 구현된 버전만을 보여주는 것을 말한다. 메소드 숨기기는 파생 클래스 버전의 메소드를 `new 한정자` 로 수식함으로써 할 수 있다.

```csharp
class Base
{
    public void MyMethod()
    {
        Console.WriteLine("Base.MyMethod()");
    }
}

class Derived : Base
{
    public new void MyMethod()
    {
        // Base.MyMethod()를 감추고 Derived 클래스에서 구현된 MyMethod()만 노출합니다.
        Console.WriteLine("Derived.MyMethod()");
    }

}
```

Derived 클래스에서 메소드 숨기기를 한 MyMethod()는 다음과 같이 호출할 수 있다.

```csharp
Derived derived = new Derived();
derived.MyMethod();
```

<br/>

## 7.12 오버라이딩 봉인하기
클래스를 상속이 안 되도록 봉인하는 것처럼 메소드도 오버라이딩되지 않도록 봉인할 수 있다.

모두 봉인할 수 있는 것은 아니고, virtual로 선언된 가상 메소드를 오버라이딩한 메소드만 봉인 가능하다.

```csharp
class Base
{
    public virtual void SealMe()
    {

    }
}

class Derived : Base
{
    public sealed void SealMe()
    {

    }
}
```

봉인 메소드는 파생 클래스의 작성자를 위한 기반 클래스 작성자의 배려다. 오작동을 할 위험이 있거나 잘못 오버라이딩함으로써 발생할 수 있는 문제가 예상된다면, 봉인 메소드를 이용해서 상속을 막는 것이 좋다.

💡 **virtual**

virtual로 선언한다는 것은 기반 클래스의 작성자가 해당 메소드를 오버라이딩할 수 있도록 준비해 놨다는 의미이다.


<br/>

## 7.14 분할 클래스
분할 클래스(Partial Class)란, 여러 번에 나눠서 구현하는 클래스를 말한다.

클래스의 구현이 길어질 경우 여러 파일에 나눠서 구현할 수 있게 함으로써 소스 코드 관리의 편의를 제공하는 데 그 의미가 있다.

분할 클래스는 다음과 같이 partial 키워드를 이용해서 작성한다.

```csharp
partial class MyClass 
{
    public void Method1() { }
    public void Method2() { }
}

partial class MyClass
{
    public void Method3() { }
    public void Method4() { }
}
```

<br/>

## 7.16 구조체
구조체 선언

```csharp
struct 구조체이름
{
    // 필드
    // 메소드
}
```

### 구조체와 클래스의 차이

- 클래스는 참조형식이며, 구조체는 값 형식으로 stack에 할당됨
    - 따라서 구조체는 인스턴스가 선언된 블록이 끝나는 지점에서 메모리에서 사라짐
- 인스턴스의 사용이 끝나면 즉시 메모리에서 제거된다는 점과 가비지 컬렉터를 덜 귀찮게 한다는 점에서 구조체는 클래스에 비해 성능의 이점을 가짐
- 구조체는 값 형식이기 때문에 할당 연산자 =를 통해 모든 필드가 그대로 복사됨
- 구조체는 생성자를 호출할 때가 아니면 굳이 new 연산자를 사용하지 않아도 인스턴스를 만들 수 있음
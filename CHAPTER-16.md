# 리플렉션과 애트리뷰트

<br/>

## 16.1 리플렉션
💡 **리플렉션**

- 객체의 형식(Type) 정보를 들여다보는 기능
- 프로그램 실행 중에 객체의 형식 이름부터 프로퍼티 목록, 메소드 목록, 필드, 이벤트 목록까지 열어볼 수 있음
- 형식의 이름만 있다면 동적으로 인스턴스를 만들 수 있으며, 그 인스턴스의 메소드를 호출할 수도 있음
 
<br/>
 
### 16.1.1 **Object.GetType() 메소드와 Type 클래스**

- GetType() 메소드는 .NET에서 사용되는 데이터 형식의 모든 정보를 담고 있는 Type 형식을 반환함
    - 형식 이름, 소속되어 있는 어셈블리 이름, 프로퍼티 목록, 메소드 목록, 필드 목록, 이벤트 목록, 이 형식이 상속하고 있는 인터페이스의 목록 등을 담고 있음

```csharp
int a = 0;

Type type = a.GetType();
FieldInfo[] fields = type.GetFields();  // 필드 목록 조회

foreach(FieldInfo field in fields)
    Console.WriteLine("Type:{0}, Name:{!}", field.FieldType.Name, field.Name);
```

💡 **System.Reflection.BindingFlags 열거형을 이용해서 GetFields()나 GetMethods()같은 메소드에 검색 옵션을 지정할 수 있다.**

```csharp
Type type = a.GetType();

// public 인스턴스 필드 조회
var fields1 = type.GetFields(BindingFlags.Public | BindingFlags.Instance);

// 비 public 인스턴스 필드 조회
var fields2 = type.GetFields(BindingFlags.NonPublic | BindingFlags.Instance);

// public 정적 필드 조회
var fields3 = type.GetFields(BindingFlags.Public | BindingFlags.Static);

// 비 public 정적 필드 조회
var fields4 = type.GetFields(BindingFlags.NonPublic | BindingFlags.Static);
```
 
<br/>
 
### 16.1.2 **리플렉션을 이용해서 객체 생성하고 이용하기**

리플렉션을 이용해서 동적으로 인스턴스를 만들기 위해서는 System.Activator 클래스의 도움이 필요하다. 인스턴스를 만들고자 하는 형식의 Type 객체를 매개 변수로 넘기면, `Activator.CreateInstance()` 메소드는 입력받은 형식의 인스턴스를 생성하여 반환한다.

```csharp
object a = Activator.CreateInstance(typeof(int));

// 일반화를 지원
List<int> list = Activator.CreateInstance<List<int>>();
```

객체의 프로퍼티에 값을 할당하는 것도 동적으로 할 수 있다.

PropertyInfo 객체의 SetValue()를 호출하면 프로퍼티에 값을 할당할 수 있고, GetValue()를 호출하면 프로퍼티로부터 값을 읽을 수 있다.

```csharp
Class Profile
{
    public string Name { get; set; }
    public string Phone { get; set; }
}

static void Main()
{
    Type type = typeof(Profile);
    Object profile = Activator.CreateInstance(type);

    PropertyInfo name = type.GetProperty("Name");
    PropertyInfo phone = type.GetProperty("Phone");

    name.SetValue(profile, "박찬호", null);
    phone.SetValue(profile, "997-5511", null);

    Console.WriteLine("{0}, {1}",
                 name.GetValue(profile, null),
                 phone.GetValue(profile, null));
}
```

PropertyInfo클래스의 SetValue()와 GetValue()의 마지막 매개변수는 인덱서의 인덱스를 위해 사용된다.

💡 **리플렉션을 이용해 메소드를 호출하는 방법**

메소드의 정보를 담는 MethodInfo 클래스에는 Invoke()라는 메소드가 있다. 이 메소드를 이용하면 동적으로 메소드를 호출하는 것이 가능해진다.

```csharp
class Profile
{
    public string Name{ get; set; }
    public string Phone{ get; set; }

    public void Print()
    {
        Console.WriteLine("{0}, {1}", Name, Phone );
    }
}

static void Main()
{
    Type type = typeof(Profile);
    Profile profile = (Profile)Activator.CreateInstance(type);
    profile.Name = "류현진";
    profile.Phone = "010-1412-2222";

    MethodInfo method = type.GetMethod("Print");

    method.Invoke( profile, null );
}
```
 
<br/>
 
### 16.1.3 형식 내보내기

C#은 프로그램 실행 중에 새로운 형식을 만들어 낼 수 있는 기능도 제공하고 있다.

💡 **System.Reflection.Emit** 

동적으로 새로운 형식을 만드는 작업은 System.Reflection.Emit 네임스페이스에 있는 클래스를 통해 이루어진다. 리플렉션에서의 Emit은 프로그램이 실행 중에 만들어낸 새 형식을 CLR의 메모리에 '내보낸다'는 의미로 생각하면 이해하기 쉽다.

이 네임스페이스의 클래스를 사용하는 요령은 다음 순서와 같다.

1. `AssemblyBuilder`를 이용해서 동적으로 어셈블리를 만든다.
2. `ModuleBuilder`를 이용해서 1에서 생성한 어셈블리 안에 모듈을 만들어 넣는다.
3. `TypeBuilder`를 2에서 생성한 모듈 안에 클래스(형식)를 만들어 넣는다.
4. 3에서 생성한 클래스 안에 메소드(`MethodBuilder` 이용)나 프로퍼티(`PropertyBuilder` 이용)를 만들어 넣는다.
5. 4에서 생성한 것이 메소드라면, ILGenerator를 이용해서 메소드 안에 CPU가 실행할 IL 명령들을 넣는다.
 
<br/>
 
💡 **~Builder와 ILGenerator를 이용해서 새 형식을 만들어보자.**

1) 먼저 어셈블리를 만들자. 

AssemblyBuilder는 스스로를 생성하는 생성자가 없고, AppDomain이 AssemblyBuilder 객체를 만들 수 있다.

```csharp
AssemblyBuilder newAssembly = 
    AppDomain.CurrentDomain.DefineDynamicAssembly(
        new AssemblyName("CalculatorAssembly"), AssemblyBuilderAccesss.Run);
```

2) 모듈을 만들자.

모듈은 어셈블리 내부에 생성되므로 AssemblyBuilder의 동적 모듈을 생성하는 DefineDynamicModule() 메소드를 호출해 모듈을 만들면 된다.

```csharp
ModuleBuilder newModule = newAssembly.DefineDynamicModule("Calculator");
```

3) 클래스를 만들자.

ModuleBuilder의 DefineType()을 이용해 클래스를 생성한다.

```csharp
TypeBuilder newType = newModule.DefineType("Sum1To100");
```

4) 메소드를 만들자.

TypeBuilder 클래스의 DefineMethod() 메소드를 호출해서 메소드를 생성한다.

```csharp
MethodBuilder newMethod = newType.DefineMethod(
    "Calculate",
    MethodAttributes.Public,
    typeof(int),   // 반환 형식
    new Type[0]);  // 매개 변수
```

5) 메소드가 실행할 코드(IL 명령어)를 채워 넣자.

이 작업은 ILGenerator 객체를 통해 이루어진다. ILGenerator 객체는 MethodBuilder 클래스의 GetILGenerator() 메소드를 통해 얻을 수 있다.

```csharp
ILGenerator generator = newMethod.GetILGenerator();
generator.Emit(OpCodes.Ldc_I4, 1);

for(int i=2; i<=100; i++) 
{
    generator.Emit(OpCodes.Ldc_I4, i);
    generator.Emit(OpCodes.Add);
}
generator.Emit(OpCodes.Ret); // 계산 스택에 담겨 있는 값을 반환함
```

6) 클래스를 CLR에 제출하자.

```csharp
newType.CreateType();
```

7) 새로운 형식의 인스턴스를 동적으로 생성해서 이용해보기

```csharp
object sum1To100 = Activator.CreateInstance(newType);
MethodInfo Calculate = sum1To100.GetType().GetMethod("Calculate");
Console.WriteLine(Calculate.Invoke(sum1To100, null));
```

<br/>

## 16.2 애트리뷰트
애트리뷰트(Attribute)는 코드에 대한 부가 정보를 기록하고 읽을 수 있는 기능이다.

주석은 사람이 읽고 쓰는 정보라면, 애트리뷰트는 사람이 작성하고 컴퓨터가 읽는다.

애트리뷰트를 이용해서 클래스나 구조체, 메소드, 프로퍼티 등에 데이터를 기록해두면 이 정보를 C# 컴파일러나 C#으로 작성된 프로그램이 이 정보를 읽어 사용할 수 있다.
 
<br/>
 
### 16.2.1 애트리뷰트 사용하기

애트리뷰트를 사용할 때는 설명하고자 하는 코드 요소 앞에 [와 ]의 괄호 쌍을 붙이고 그 안에 애트리뷰트의 이름을 넣으면 된다.

```csharp
[ 애트리뷰트_이름( 애트리뷰트_매개_변수 ) ]
public void MyMethod()
{
    // ...
}
```
 
<br/>
 
### 16.2.2 호출자 정보 애트리뷰트

C# 5.0 버전부터 호출자 정보(Caller Information)라는 애트리뷰트가 도입됐다.

호출자 정보는 메소드의 매개 변수에 사용되며, 메소드의 호출자 이름, 호출자 메소드가 정의되어 있는 소스 파일 경로, 심지어 소스 파일 내의 행 번호까지 알 수 있다.

- CallerMemberNameAttribute
    - 현재 메소드를 호출한 메소드 또는 프로퍼티의 이름을 나타냄
- CallerFilePathAttribute
    - 현재 메소드가 호출된 소스 파일 경로를 나타냄. 이 때 경로는 소스 코드를 컴파일 할 때의 전체 경로를 나타냄
- CallerLineNumberAttribute
    - 현재 메소드가 호출된 소스 파일 내의 행 번호를 나타냄

```csharp
public static class Trace
{
    public static void WriteLine(string message,
        [CallerFilePath] string file = "",
        [CallerLineNumber] int line = 0,
        [CallerMemberName] string member = "")
    {
        Console.WriteLine("{0}(Line:{1}) {2}:{3}", file, line, member, message);
    }
}

void SomeMethod()
{
Trace.WriteLine("즐거운 프로그래밍~");
}
```
 
<br/>
 
### 16.2.3 내가 만드는 애트리뷰트

모든 애트리뷰트는 System.Attribute 클래스로부터 상속을 받아 만들어진다.

```csharp
class History : System.Attribute
{
    //
}
```

Obsolete 애트리뷰트처럼 [와 ] 괄호 안에 애트리뷰트 이름을 넣어 사용하면 된다.

```csharp
[History]
class MyClass
{
    // ...
}
```

History 애트리뷰트가 클래스의 변경 이력을 나타내도록 해보자.

```csharp
// 클래스의 작성자, 버전, 변경 내용 등을 나타내도록 필드 및 프로퍼티를 추가함
class History : System.Attribute
{
    private string programmer;

    public double Version
    {
        get;
        set;
    }

    public string Changes
    {
        get;
        set;
    }

    public History(string programmer)
    {
        this.programmer = programmer;
        Version = 1.0;
        Changes = "First release";
    }
    
    public string Programmer
    {
        get { return programmer; }
    }
}
```

```csharp
[History("Sean", Version = 0.1, Changes = "2012-11-01 Created class stub")]
class MyClass
{
    public void Func()
    {
        Console.WriteLine("Func()");
    }
}
```

→ 지금의 History 애트리뷰트는 단 한번밖에 사용할 수 없다.

→ 이 문제를 해결하려면 System.AttributeUsage라는 애트리뷰트의 도움을 받아야 한다.

```csharp
[System.AttributeUsage(System.AttributeTargets.Class, AllowMultiple=true)]
class History : System.Attribute
{
}
```

- 첫번째 매개변수는 애트리뷰트의 설명 대상이 무엇인지 나타냄 → AttributeTarget
- AttributeTarget은 논리합 연산자를 이용해 결합할 수도 있음
- 두번째 매개변수는 애트리뷰트를 여러번 사용할 수 있도록 함 → AttributeMultiple
# 2. 처음 만드는 C# 프로그램

<br/>

## 2.1 Hello, World!
🔍 **HelloWorld/HelloWorld.cs**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace BrainCSharp
{
    class HelloWorld
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");
            Console.WriteLine("Hello {0}!", args[0]);
        }
    }
}
```

🔍 **컴파일**

`F6` 버튼 눌러 컴파일하면 프로젝트 디렉토리 안의 bin\Debug 디렉토리에 exe 실행파일을 생성함

🔍 **실행**

1. cmd 창에서 해당 exe파일이 있는 디렉토리로 이동
    
    > cd 디렉토리 경로
    > 
2. 실행 파일의 이름 뒤에 매개변수 넣어서 실행
    
    > HelloWorld C#
    > 
3. 출력 결과
    
    > Hello, World!
    Hello, C#!
    >
 
<br/>
 
## 2.2 첫 번째 프로그램 뜯어보기
### 2.2.1 using System;

- using - C#의 키워드 중 하나
- System - 숫자, 텍스트와 같은 데이터를 다룰 수 있는 기본적인 데이터 처리 클래스를 비롯하여 C# 코드가 기본적으로 필요로 하는 클래스를 담고 있는 네임스페이스

*→ System 네임스페이스 안에 있는 클래스를 사용하겠다고 컴파일러에게 알리는 역할을 함*

### 2.2.2 namespace BrainCSharp {  }

네임스페이스(namespace)란 성격이나 하는 일이 비슷한 클래스, 구조체, 인터페이스, 델리게이트, 열거 형식 등을 하나의 이름 아래 묶는 일을 한다.

```csharp
namespace 네임스페이스 이름
{
    // 클래스
    // 구조체
    // 인터페이스 등
}
```

- .NET 프레임워크의 [System.IO](http://System.IO) 네임스페이스
    - 파일 입출력을 다루는 각종 클래스, 구조체, 델리케이트, 열거 형식들이 있음
- System.Printing 네임스페이스
    - 인쇄에 관련된 일을 하는 클래스 등이 소속되어 있음

*→ BrainCSharp이라는 네임스페이스를 만들고, 괄호 안에는 HelloWorld 클래스를 담음*

### 2.2.3 class HelloWorld {  }

→ HelloWorld라는 이름의 클래스를 만든다.

### 2.2.4 // 프로그램 실행이 시작되는 곳

// 로 시작되는 코드는 주석을 뜻한다. 여러줄의 주석은 /* 내용 */ 으로 표현한다.

but, 주석이 깨질 위험이 있으니 // 하나만 사용하길 권장한다.
 
<br/>
 
## 2.3 CLR에 대하여
### CLR (Common Language Runtime)

C#으로 만든 프로그램은 CLR위에서 실행된다.

- 자바의 가상머신(JVM)과 비슷한 역할을 함
- .NET 프레임워크와 함께 OS위에 설치됨
- LI 언어로 변환 후 플랫폼에 최적화시켜 컴파일 함

💡 **JIT(Just In Time) 컴파일 - 적시 컴파일**

C# 컴파일러는 C# 소스 코드를 IL(Intermediate Language)이라는 중간 언어로 작성된 실행 파일을 만들어 낸다. 사용자가 이 파일을 실행시키면 CLR이 중간 코드를 읽어 들여 다시 OS가 이해할 수 있는 네이티브 코드로 컴파일 한 후 실행시킨다.

💡 **그 외 특징**

- 예외 처리를 도와줌
- 언어간의 상속 지원
- COM과의 상호 운영성 지원
- 가비지 컬렉션 지원
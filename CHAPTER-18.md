# 18. 파일 다루기

<br/>

## 18.1 파일 정보와 디렉토리 정보 다루기
**💡 [System.IO](http://System.IO) 네임스페이스**

- File - 파일의 생성, 복사, 삭제, 이동, 조회를 처리하는 정적 메소드를 제공
- FileInfo - File 클래스와 하는 일은 동일하지만 정적 메소드 대신 인스턴스 메소드를 제공
- Directory - 디렉토리의 생성, 삭제, 이동, 조회를 처리하는 정적 메소드를 제공
- DirectoryInfo - Directory 클래스와 하는 일은 동일하지만 정적 메소드 대신 인스턴스 메소드 제공

하나의 파일에 한두가지 작업을 할 때는 File클래스를, 여러 작업을 할 때는 FileInfo 클래스를 이용하는 편이며, Directory와 DirectoryInfo 클래스도 마찬가지이다.

```csharp
// ------ File 클래스 ------
// 생성
FileStream fs = File.Create("a.dat");
// 복사
File.Copy("a.dat", "b.dat");
// 삭제
File.Delete("a.dat");
// 이동
File.Move("a.dat", "b.dat");
// 존재 여부 확인
if(File.Exists("a.dat")) {...}
// 속성 조회
Console.WriteLine(File.GetAttributes("a.dat"));

// ----- FileInfo 클래스 -----
// 생성
FileInfo file = new FileInfo("a.dat");
FileStream fs = file.Create();
// 복사
FileInfo dst = file.CopyTo("b.dat");
// 삭제
file.Delete();
// 이동
file.MoveTo("b.dat");
// 존재 여부 확인
if( file.Exists ) {..}
// 속성 조회
Console.WriteLine(file.Attributes);
```

```csharp
//------ Directory 클래스 ------
// 생성
DirectoryInfo dir = Directory.CreateDirectory("a");
// 삭제
Directory.Delete("a");
// 이동
Directory.Move("a", "b");
// 존재 여부 확인
if(Directory.Exists("a.dat")) { ... }
// 속성 조회
Console.WriteLine(Directory.GetAttributes("a"));
// 하위 디렉토리 조회
string[] dirs = Directory.GetDirectories("a");
// 하위 파일 조회
string[] files = Directory.GetFiles("a");

//------ DirectoryInfo 클래스 ------
// 생성
DirectoryInfo dir = new DirectoryInfo("a");
dir.Create();
// 삭제
dir.Delete();
// 이동
dir.MoveTo("b");
// 존재 여부 확인
if(dir.Exists) {..}
// 속성 조회
Console.WriteLine(dir.Attributes);
// 하위 디렉토리 조회
DirectoryInfo[] dirs = dir.GetDirectories();
// 하위 파일 조회
FileInfo[] files = dir.GetFiles();
```

<br/>

## 18.2 파일을 읽고 쓰기 위해 알아야 할 것들
### 스트림(Stream)

메모리에서 하드디스크로 데이터를 옮길 때는 먼저 스트림을 만들어 둘 사이를 연결한 뒤에 메모리에 있는 데이터를 바이트 단위로 하드디스크로 옮겨 넣는다.

스트림을 이용하여 파일을 다룰 때는 처음부터 끝까지 순서대로 읽고 쓰는 순차 접근(Sequential Access) 방식을 이용한다. 이러한 구조는 네트워크나 데이터 백업 장치의 데이터 입/출력 구조와도 통하기 때문에 스트림을 이용하면 파일이 아닌 네트워크를 향해서 데이터를 흘려 보낼 수 있고, 테이프 백업 장치를 통해 데이터를 기록하거나 읽을 수 있다.

하드디스크는 데이터의 흐름이 단방향성인 네트워크나 자기 테이프 장치와는 달리 암과 헤드를 움직여 디스크의 어떤 위치에 기록된 데이터에라도 즉시 찾아갈 수 있다. 이렇게 임의의 주소에 있는 데이터에 접근하는 것을 가리켜 임의 접근(Random Access) 방식이라고 한다.

**💡 System.IO.Stream 클래스**

- 입력 스트림, 출력 스트림의 역할을 모두 할 수 있으며 순차 접근 방식과 임의 접근 방식 모두를 지원함
- 추상 클래스이기 때문에 인스턴스를 직접 만들어 사용할 수 없음
    - 이 클래스로부터 파생된 클래스를 이용해야 함
    - 스트림이 다루는 다양한 매체나 장치에 대한 파일 입출력을 스트림 모델 하나로 다룰 수 있도록 하기 위함
    - FileStream, NetworkStream, GZipStream, BufferedStream

**💡 FileStream 클래스**

1) FileStream의 인스턴스 생성하기

```csharp
Stream stream1 = new FileStream("a.dat", FileMode.Create);   // 새 파일 생성
Stream stream2 = new FileStream("b.dat", FileMode.Open);     // 파일 열기
// 파일을 열거나 파일이 없으면 생성
Stream stream3 = new FileStream("c.dat", FileMode.OpenOrCreate); 
Stream stream4 = new FileStream("d.dat", FileMode.Truncate); // 파일을 비워서 열기
Stream stream5 = new FileStream("e.dat", FileMode.Append);   // 덧붙이기 모드로 열기
```

2) 파일에 데이터를 기록하기

```csharp
public override void Write(
    byte[] array,  // 쓸 데이터가 담겨 있는 byte 배열
    int offset,    // byte 배열 내의 시작 오프셋
    int count      // 기록할 데이터의 총 길이(단위:바이트)
);
public override void WriteByte(byte value);
```

- BitConverter 클래스가 임의의 형식의 데이터를 byte 배열로 변환해줌 (반대도 가능)

```csharp
long someValue = 0x123456789ABCDEF0;

// 1) 파일 스트림 생성
Stream outStream = new FileStream("a.dat", FileMode.Create);

// 2) someValue(long 형식)을 byte 배열로 변환
byte[] wBytes = BitConverter.GetBytes(someValue);

// 3) 변환한 byte 배열을 파일 스트림을 통해 파일에 기록
outStream.Write(wBytes, 0, wBytes.Length);

// 4) 파일 스트림 닫기
outStream.Close();
```

4) 파일에서 데이터를 읽어오기

```csharp
public override int Read(
    byte[] array,  // 읽은 데이터를 담을 byte 배열
    int offset,    // byte 배열 내의 시작 오프셋
    int count      // 읽을 데이터의 최대 바이트 수
);
```

```csharp
byte[] rBytes = new byte[8];

// 1) 파일 스트림 생성
Stream inStream = new FileStream("a.dat", FileMode.Open);

// 2) rBytes의 길이만큼(8바이트) 데이터를 읽어 rBytes에 저장
inStream.Read(rBytes, 0, rBytes.Length);

// 3) BitConverter를 이용하여 rBytes에 담겨 있는 값을 long 형식으로 변환
long readValue = BitConverter.ToInt64(rbytes, 0);

// 4) 파일 스트림 닫기
inStream.Close();
```

<br/>

## 18.3 이진 데이터 처리를 위한 BinaryWriter/BinaryReader
BinaryWriter는 스트림에 이진 데이터(Binary Data)를 기록하기 위한 목적으로, BinaryReader는 스트림으로부터 이진 데이터를 읽어들이기 위한 목적으로 만들어진 클래스이다. 이 두 클래스를 이용하려면 Stream으로부터 파생된 클래스의 인스턴스가 있어야 한다.

```csharp
BinaryWriter bw = new BinaryWriter(new FileStream("a.dat", FileMODE.Create));

// C#이 제공하는 모든 데이터 형식에 대해 오버로딩하고 있어서 형변환 필요 없음
bw.Write(32);
bw.Write("Good Morning!");
bw.Write(3.14);

bw.Close();

BinaryReader br = new BinaryReader(new FileStream("a.dat", FileMode.Open));

int a = br.ReadInt32();
string b = br.ReadString();
double c = br.ReadDouble();

br.Close();
```

→ FileStream만으로 데이터를 기록할 때는 BitConverter를 이용해서 각 데이터를 바이트 단위로 나눠서 따로 저장했지만, BinaryWriter는 각 데이터 타입을 알아서 바이트 단위로 저장해준다.

→ BinaryWriter는 첫 번째 바이트를 문자열의 길이로 사용한다.

<br/>

## 18.4 텍스트 파일 처리를 위한 StreamWriter/StreamReader
.NET 프레임워크가 바이너리 파일 쓰기/읽기를 위해 BinaryWriter/BinaryReader를 제공했던 것처럼, 텍스트 파일을 쓰고 읽을 수 있게 하기 위해 StreamWriter/StreamReader를 제공한다.

StreamWriter와 StreamReader의 사용법은 BinaryWriter와 BinaryReader의 사용법과 유사하다.

```csharp
StreamWriter sw = new StreamWriter(new FileStream("a.dat", FileMode.Create));

sw.Write(32);
sw.WriteLine("Good Morning!");
sw.WriteLine(3.14);

sw.Close();

// --------------------------------------------

StreamReader sr = new StreamReader(new FileStream("a.dat", FileMode.Open));
while(sr.EndOfStream == false)
{
    Console.WriteLine(sr.ReadLine());
}

sr.Close();
```

<br/>

## 18.5 객체 직렬화하기
스트림으로 클래스나 구조체 같은 복합 데이터 형식을 기록하고 읽으려면 그 형식이 갖고 있는 필드의 값을 저장할 순서를 정한 후, 이 순서대로 저장하고 읽는 코드를 작성해야 한다. C#은 복합 데이터 형식을 쉽게 스트림에 쓰기/읽기를 하게 할 수 있는 직렬화(Serialization)라는 메커니즘을 제공한다.

> **직렬화란, 객체의 상태를 메모리나 영구 저장 장치에 저장이 가능한 0과 1의 순서로 바꾸는 것을 말한다.**
> 

**💡 C# 에서 객체를 직렬화하는 방법**

[Serializable] 애트리뷰트를 클래스 선언부 앞에 붙여주면 이 클래스는 메모리나 영구 저장 장치에 저장이 가능한 형식이 된다.

```csharp
[Serializable]
class MyClass
{
    // ...
}
```

이렇게 선언한 형식은 다음과 같이 Stream 클래스와 BinaryFormatter를 이용해 간단히 저장할 수 있다.

```csharp
Stream ws = new FileStream("a.dat", FileMode.Create);
// 객체를 직렬화하거나 역직렬화하는 역할을 함
BinaryFormatter serializer = new BinaryFormatter();

MyClass obj = new MyClass();
// obj의 필드에 값 저장

serializer.Serialize(ws, obj);
ws.Close();
```

**💡 직렬화하고 싶지 않은 필드가 있다면?**

해당 필드만 NonSerialized 애트리뷰트로 수식해주면 된다.

```csharp
[Serializable]
class MyClass
{
    public int myField1;
    public int myField2;

    [NonSerialized]
    public int myField3;
}
```

⚠ 직렬화하지 못하는 필드도 NonSerialized 애트리뷰트로 수식해야 한다.

<br/>

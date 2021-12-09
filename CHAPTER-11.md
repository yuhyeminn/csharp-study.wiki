# 11. 일반화 프로그래밍

<br/>

## 11.2 일반화 메소드
일반화 프로그래밍은 **데이터 형식(Type)을 일반화 하는 프로그래밍 기법**이다.

일반화 메소드는 **데이터 형식을 일반화한 메소드**이다.

일반화 메소드를 선언할 때는 형식이 들어갈 자리에 형식 매개변수(Type Parameter)가 들어간다.

```
한정자 반환형식 메소드이름<**형식매개 변수**> ( 매개 변수 목록 )
{
    // ...
}
```

ex.

형식별로 오버로딩한 메소드 CopyArray()

```csharp
void CopyArray (int[] source, int[] target)
{
    for (int i=0; i<source.Length; i++)
        target[i] = source[i];
}

void CopyArray (string[] source, string[] target)
{
    for (int i=0; i<source.Length; i++)
        target[i] = source[i];
}
```

일반화 메소드 CoppyArray()

```csharp
void CopyArray<T> ( T[] source, T[] target)
{
    for (int i=0; i<source.Length; i++)
        target[i] = source[i];
}
```

```csharp
int[] source = { 1, 2, 3, 4, 5 };
int[] target = new int[source.Length];

// 호출 시엔 형식 매개변수 T에 int를 대입함
CopyArray<int>(source, target);

foreach (int element in target)
    Console.WriteLine(element);
```

<br/>

## 11.3 일반화 클래스
일반화 클래스도 메소드와 마찬가지로 데이터 형식을 일반화한 클래스이다.

```csharp
class 클래스이름 < 형식 매개 변수>
{
    // ...
}
```

ex. 자료 구조 클래스

```csharp
class Array_Int
{
    private int[] array;
    public int GetElement( int index ) { return array[index]; }
}

class Array_Double
{
    private double[] array;
    public double GetElement( int index ) { return array[index]; }
}
```

일반화 클래스로 바꿔보자.

```csharp
class Array_Generic<T>
{
    private T[] array;
    // ...
    public T GetElement( int index ) { return array[index]; }
}
```

<br/>

## 11.4 형식 매개 변수 제약시키기
종종 특정 조건을 갖춘 형식에만 대응하는 형식 매개 변수가 필요할 때, 형식 매개 변수의 조건에 제약을 줄 수 있다.

형식 제약 문법은 다음과 같으며 일반화 클래스나 일반화 메소드에 모두 동일하게 사용된다.

```csharp
where 형식 매개 변수 : 제약조건
```

ex.

MyList<T> 클래스의 형식 매개 변수 T에 "MyClass로부터 상속받는 형식이어야 할 것" 이라는 제약을 준다면?

→ 클래스 선언문의 헤더에 where 절을 추가해주면 된다.

```csharp
class MyList<T> where T : MyClass {}
```

💡 where 절과 함께 사용할 수 있는 제약 조건

- where T : struct
    - T는 값 형식이어야 함
- where T : class
    - T는 참조 형식이어야 함
- where T : new()
    - T는 반드시 매개 변수가 없는 생성자가 있어야 함
- where T : 기반_클래스_이름
    - T는 명시한 기반 클래스의 파생 클래여야 함
- where T : 인터페이스_이름
    - T는 명시한 인터페이스를 반드시 구현해야 함
    - 여러 개의 인터페이스를 명시할 수 있음
- where T : U
    - T는 또 다른 형식 매개 변수 U로부터 상속받은 클래스여야 함

<br/>

## 11.5 일반화 컬렉션
일반화 컬렉션은 object 형식 기반의 컬렉션이 갖고 있던 문제를 말끔히 해결한다.

일반화 컬렉션은 컴파일할 때 컬렉션에서 사용할 형식이 결정되고, 쓸데 없는 형식 변환을 일으키지 않는다. 또한 잘못된 형식의 객체를 담게 될 위험도 피할 수 있다.

**💡 System.Collections.Generic 네임스페이스**

- List<T>
- Queue<T>
- Stack<T>
- Dictionay<TKey, TValue>

각각 ArrayList, Queue, Stack, Hashtable을 일반화 한 버전이다.

<br/>

## 11.6 foreach를 사용할 수 있는 일반화 클래스
일반화 클래스도 IEnumerable과 IEnumerator 인터페이스를 상속하여 이들의 메소드와 프로퍼티를 구현하면 foreach문을 통해 순회할 수 있지만, 요소를 순회할 때마다 형식 변환을 수행하는 오버로드가 발생한다는 문제가 있다.

System.Collections.Generic의 IEnumerable, IEnumerator의 일반화 버전인 IEnumerable<T>와 IEnumerator<T> 인터페이스를 사용하여 구현하면 위의 문제를 해결할 수 있다.

- IEnumerable<T>
    - IEnumerator GetEnumerator() : IEnumerator 형식의 객체를 반환
    - IEnumerator<T> GetEnumerator() : IEnumerator<T> 형식의 객체를 반환
- IEnumerator<T>
    - boolean MoveNext() : 다음 요소로 이동함
    - void Reset() : 컬렉션의 첫 번째 위치의 앞으로 이동
    - Object Current { get; } : 컬렉션의 현재 요소를 반환 (IEnumerator로부터 상속받은 프로퍼티)
    - T Current{ get; } : 컬렉션의 현재 요소를 반환

<br/>
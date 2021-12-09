# 10. 배열과 컬렉션, 그리고 인덱서

<br/>
 
## 10.2 배열을 초기화하는 세 가지 방법
1) 배열의 원소 개수를 명시하고, 그 뒤에 괄호 {와 }로 둘러싸인 블록을 붙인 뒤, 블록 사이에 배열의 각 원소에 입력될 데이터를 입력한다.

```csharp
string[] array1 = new string[3]{ "안녕", "Hello", "Halo" };
```

2) 1과 비슷하나 배열의 용량을 생략한다.

```csharp
string[] array2 = new string[] { "안녕", "Hello", "Halo" };
```

3) new 연산자, 형식과 괄호 [와 ], 배열의 용량 모두를 생략하고 코드 블록 사이에 배열의 각 원소에 할당할 데이터를 넣는다.

```csharp
string[] array3 = { "안녕", "Hello", "Halo" };
```

<br/>
 
## 10.3 System.Array
.NET 프레임워크의 CTS(Common Type System)에서 배열은 System.Array 클래스에 대응된다.

**💡 Array 클래스의 주요 메소드와 프로퍼티**

- 정적 메소드
    - Sort()
    - BinarySearch<T>()
    - indexOf()
    - TrueForAll<T>()
        - 배열의 모든 요소가 지정한 조건에 부합하는지의 여부를 반환
    - FindIndex<T>()
        - 배열에서 지정한 조건에 부합하는 첫 번째 요소의 인덱스를 반환
    - Resize<T>()
        - 배열의 크기를 재조정함
    - Clear()
    - ForEach<T>()

- 인스턴스 메소드
    - GetLength()
        - 배열에서 지정한 차원의 길이를 반환
        - 다차원 배열에서 유용하게 사용됨
    
- 프로퍼티
    - Length
    - Rank
        - 배열의 차원을 반환

> <T>는 형식 매개변수(Type Parameter)라고 하는데, 이들 메소드를 호출 할 때는 T 대신 배열의 기반 자료형을 매개 변수로 입력하면 컴파일러가 해당 형식에 맞춰 동작하도록 위 메소드들을 컴파일한다.
>

<br/>
 
## 10.4 2차원 배열
2차원 배열은 다음과 같이 선언한다.

```csharp
데이터형식[,] 배열이름 = new 데이터형식[2차원길이, 1차원길이]
```

2차원 배열도 1차원 배열과 같이 세 가지 초기화 방법을 같은 형태로 사용할 수 있다.

```csharp
int[,] arr = new int[2, 3]{ {1, 2, 3}, {4, 5, 6} };
int[,] arr2 = new int[,] { {1, 2, 3}, {4, 5, 6} };
int[,] arr3 = { {1, 2, 3}, {4, 5, 6} };
```

<br/>
 
## 10.6 가변 배열
가변 배열은 배열을 요소로 갖는 배열이다.

가변 배열은 2차원 배열이나 3차원 배열의 요소를 선언할 때 명시한 데이터 형식의 인스턴스다.

```csharp
데이터형식[][] 배열이름 = new 데이터형식[가변배열의 용량][];
```

가변 배열의 요소로 입력되는 배열은 그 길이가 모두 같을 필요가 없다.

```csharp
int[][] jagged = new int[3][];
jagged[0] = new int[5] {1, 2, 3, 4, 5};
jagged[1] = new int[] {10, 20, 30};
jagged[2] = new int[] {100, 200};
```

<br/>

## 10.7 컬렉션 맛보기
컬렉션(Collection)이란 같은 성격을 띄는 데이터의 모음을 담는 자료구조를 말한다. (ICollection을 상속)

### ArrayList

가장 배열과 닮은 컬렉션이며 용량을 미리 지정할 필요 없어 필요에 따라 자동으로 용량이 늘어나거나 줄어든다.

가장 중요한 메소드는 다음과 같은 세가지이다.

- Add() : 컬렉션 가장 마지막 요소 뒤에 새 요소 추가
- RemoveAt() : 특정 인덱스에 있는 요소를 제거
- Insert() : 원하는 위치에 새 요소를 삽입

### Queue

선입선출의 자료구조

- Enqueue() : 데이터 추가
- Dequeue() : 데이터 꺼냄

### Stack

후입선출의 자료구조

- Push() : 데이터 추가
- Pop() : 데이터 꺼냄

### Hashtable

키(key)와 값(value)의 쌍으로 이루어진 데이터를 다룰 때 사용한다.

```csharp
Hashtable ht = new Hashtable();
ht["book"] = "책";
ht["cook"] = "요리사";
ht["tweet"] = "지저귀다";
```

해시테이블은 탐색 속도가 거의 소요되지 않으며, 키를 이용해서 단번에 데이터가 저장되어 있는 컬렉션 내의 주소를 계산해낸다. 이 작업을 해싱(Hashing)이라고 한다.

### 인덱서

인덱서(Indexer)는 인덱스를 이용해서 객체 내의 데이터에 접근하게 해주는 프로퍼티며 객체를 마치 배열처럼 사용할 수 있게 해준다.

```csharp
class 클래스이름
{
    한정자 인덱서형식 this[형식 index]
    {
        get
        {
            // index를 이용하여 내부 데이터 반환
        }

        set
        {
            // index를 이용하여 내부 데이터 저장
        }
    }
}
```

인덱서는 프로퍼티처럼 식별자를 따로 가지지 않는다. 프로퍼티가 이름을 통해 객체 내의 데이터에 접근하게 해준다면, 인덱서는 인덱스를 통해 객체 내의 데이터에 접근하게 해준다.

ex. 

- MyList는 내부에 정수 형식 배열을 갖고 있음
- 인덱서를 통해 데이터를 저장하고자 하는 시도가 이뤄질 때 인덱스보다 배열의 크기가 작다면 인덱스에 맞춰 배열의 크기를 재조정함

```csharp
class MyList
{
    private int[] array;
    
    public MyList() 
    {
        array = new int[3];
    }
    
    public int this[int index]
    {
        get
        {
            return array[index];
        }
        
        set
        {
            if (index >= array.Length)
            {
                Array.Resize<int>(ref array, index + 1);
                Console.WriteLine("Array Resized : {0}", array.Length);
            }
            
            array[index] = value;
        }
    }
}
```

<br/>

## 10.9 foreach가 가능한 객체 만들기
foreach문은 IEnumerable과 IEnumerator를 상속하는 형식만 지원한다.

foreach문을 사용할 수 있는 객체를 만드려면 IEnumerable과 IEnumerator를 상속하고, 이들의 메소드와 프로퍼티를 구현해야 한다.

- IEnumerable
    - GetEnumerator() : IEnumerator 형식의 객체를 반환함
- IEnumerator
    - boolean MoveNext() : 다음 요소로 이동. 컬렉션의 끝을 지나면 false 반환
    - void Rest() : 컬렉션의 첫 번째 위치의 앞으로 이동
    - Object Current { get; } : 컬렉션의 현재 요소를 반환함

<br/>

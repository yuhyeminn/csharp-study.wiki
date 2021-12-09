# 15. LINQ

<br/>

## 15.1 데이터! 데이터! 데이터!
LINQ는 Language INtegrated Query의 약어로, C# 언어에 통합된 데이터 질의 기능을 말한다.

- From : 어떤 데이터 집합에서 찾을 것인가?
- Where : 어떤 값의 데이터를 찾을 것인가?
- Select : 어떤 항목을 추출할 것인가?

ex.

```csharp
class Profile
{
    public string Name {get; set;}
    public int Height {get; set;}
}
```

arrProfile에서 Height 프로퍼티가 175 미만인 데이터만 골라 새 컬렉션으로 추출해야 한다면?

```csharp
Profile[] arrProfile = {
                           new Profile(){Name="정우성", Height=186},
                           ...
                       };

var profiles = from   profile in arrProfile  
               where  profile.Height < 175
               orderby profile.Height
               select profile;

foreach (var profile in profiles)
    Console.WriteLine("{0}, {1}", profile.Name, profile.Height);
```

<br/>

## 15.2 LINQ의 기본: from, where, orderby, select
### from

- 모든 LINQ 쿼리식은 반드시 from 절로 시작함
- 쿼리식의 대상이 될 데이터 원본과 데이터 원본 안에 들어있는 각 요소 데이터를 나타내는 범위 변수를 from 절에서 지정해줘야 함
    - 범위 변수는 쿼리 변수라고도 하며, 범위 변수는 실제로 데이터를 담지 않음
    - 범위 변수는 LINQ 질의 안에서만 통용됨
- from의 데이터 원본은 IEnumerable<T> 인터페이스를 상속하는 형식이어야 함
- from <범위 변수> in <데이터 원본>의 형식으로 사용함

```csharp
int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
var result = from n in numvers
              where n % 2 == 0
              orderby n
              select n;
```

### where

- where는 필터 역할을 하는 연산자
- from  절이 데이터 원본으로부터 뽑아낸 범위 변수가 가져야 하는 조건을 where 연산자에 매개 변수로 입력하면 LINQ는 해당 조건에 부합하는 데이터만을 걸러냄

### orderby

- 데이터의 정렬을 수행하는 연산자
- 기본이 오름차순 정렬이지만 `ascending` 키워드를 명시해도 됨
- 내림차순 정렬은 `descending` 키워드를 이용

### select

- 최종 결과를 추출하는 쿼리식의 마침표와 같은 존재
- from으로부터 범위 변수를 뽑아내고 where 절에서 이 범위 변수의 조건을 검사한 후, 그 결과를 orderby 절에서 정렬한 다음 select 문을 이용해서 최종 결과를 추출해냄

💡 **var 형식으로 선언된 profiles의 실제 형식은?**

```csharp
var profiles = from    profile in arrProfile
               where   profile.Height < 175
               orderby profile.Height
               select  profile;
```

→ IEnumerable<Profile>

- LINQ 질의 결과는 IEnumerable<T>로 반환되는데, 이 T가 select문에 의해 결정됨
- select문에서 Name 프로퍼티만 출력한다면 반환값이 IEnumerable<string>형식으로 컴파일됨

💡 **select문은 무명 형식을 이용해서 새로운 형식을 즉석으로 만들어낼 수 있다.**

```csharp
var profiles = from    profile in arrProfile
               where   profile.Height < 175
               orderby profile.Height
               select new { Name = profile, Name, InchHeight = profile.Height * 0.393 };
```

<br/>

## 15.3 여러 개의 데이터 원본에 질의하기
여러 개의 데이터 원본에 접근하려면 from문을 중첩해서 사용하면 된다.

ex.

```csharp
class Class 
{
    public string Name { get; set; }
    public int[] Source { get; set; }
}
```

```csharp
Class[] arrClass = 
{
    new Class() {Name="연두반", Score=new int[](99, 80, 70, 24}},
    ...
}
```

위 배열에서 점수가 60점 미만인 학생이 소속되어 있는 학급과 그 학생의 점수를 중첩한 from 절을 이용해서 뽑아보자.

```csharp
var classes = from c in arrClass
                  from s in c.Score
                  where s < 60
              select new { c.Name, Lowest = s};
```

→ arrClass 객체에 from절로 접근해서 범위 변수 c를 뽑고, 다시 그 c 객체의 Score 필드에 또 다른 from절로 접근해서 새로운 범위 변수인 s를 뽑음

<br/>

## 15.4 group by로 데이터 분류하기
group by 절을 이용해 분류 기준에 따라 데이터를 그룹화 한다.

```csharp
group A by B int C
```

- A : from 절에서 뽑아 낸 범위 변수
- B : 분류 기준
- C : 그룹 변수

ex. 앞서 사용한 arrProfile를 기반으로 한 분류 예제

분류 기준 - 175 미만인가? 또는 175 이상인가?

```csharp
profile[] arrProfile = {
    new Profile(){Name = "저우성", Height = 186},
    ...
}
```

```csharp
var listProfile = from profile in arrProfile
                  group profile by profile.Height < 175 into g
                  select new { GroupKey = g.Key, Profiles = g};
```

select문이 추출하는 새로운 무명 형식은 컬렉션의 컬렉션이 된다. 무명 형식의 Profiles 필드는 바로 이 그룹 변수 g를 담게될 것이다.

<br/>

## 15.4 group by로 데이터 분류하기
group by 절을 이용해 분류 기준에 따라 데이터를 그룹화 한다.

```csharp
group A by B int C
```

- A : from 절에서 뽑아 낸 범위 변수
- B : 분류 기준
- C : 그룹 변수

ex. 앞서 사용한 arrProfile를 기반으로 한 분류 예제

분류 기준 - 175 미만인가? 또는 175 이상인가?

```csharp
profile[] arrProfile = {
    new Profile(){Name = "저우성", Height = 186},
    ...
}
```

```csharp
var listProfile = from profile in arrProfile
                  group profile by profile.Height < 175 into g
                  select new { GroupKey = g.Key, Profiles = g};
```

select문이 추출하는 새로운 무명 형식은 컬렉션의 컬렉션이 된다. 무명 형식의 Profiles 필드는 바로 이 그룹 변수 g를 담게될 것이다.

<br/>

## 15.5 두 데이터 원본을 연결하는 join
### 내부 조인

```csharp
from a in A
join b in B on a.XXX equals b.YYY
```

- a는 from절에서 뽑아낸 범위 변수, b는 join 절에서 뽑아낸 변수
- on 키워드는 조인 조건을 수반함 (동등만 허용)

### 외부 조인

- join 절을 이용해서 조인을 수행한 후 그 결과를 임시 컬렉션에 저장하고, 이 임시 컬렉션에 대해 DefaultIsEmpty 연산을 수행해서 비어 있는 조인 결과에 빈 값을 채워 넣음
- DefaultIsEmpty 연산을 거친 임시 컬렉션에서 from 절을 통해 범위 변수를 뽑아내고, 이 범위 변수와 기준 데이터 원본에서 뽑아낸 범위 변수를 이용해서 결과를 추출하면 됨

<br/>

## 15.6 LINQ의 비밀과 LINQ 표준 연산자
C# 컴파일러는 LINQ 쿼리식을 분석해서 일반적인 메소드 호출 코드로 만들어낸다.

```csharp
var profiles = from profile in arrProfile
               where profile.Height < 175
               orderby profile.Height
               select new { Name = profile.Name, InchHeight = profile.Height 8 0.393 };
```

C# 컴파일러는 다음과 같은 코드로 번역한다.

```csharp
var profiles = arrProfile
                  .While( profile => profile.Height < 175 )
                  .OrderBy( profile => profile.Height )
                  .Select( profile =>
                         new
                         {
                             Name = profile.Name,
                             InchHeight = profile.Height * 0.393
                         });
```

- Where, OrderBy, Select 등의 메소드는 System.Linq 네임스페이스에 정의되어 있는 IEnumerable<T>의 확장 메소드임

💡 **LINQ 쿼리식과 LINQ 연산 메소드를 함께 사용하는 방법**

ex. 키가 180cm 미만인 연예인들의 키 평균

```csharp
Profile[] arrProfile =
{
    new Profile(){Name="정우성", Height=186},
    new Profile(){Name="김태희", Height=158},
    ...
}
```

180미만의 데이터만 갖고 있는 IEnumerable<Profile> 형식의 컬렉션인 profiles을 쿼리식으로 구해보자.

```csharp
var profiles = from profile in arrProfile
               where profile.Height < 180
               select profile;
```

profiles에 대해 Average() 메소드를 호출해 평균을 구해보자.

```csharp
double Average = profiles.Average(profile => profile.Height);
Console.WriteLine(Average);   
```

다음과 같이 한 문장으로 묶을 수도 있다.

```csharp
double Average = (from profile in arrProfile
                  where profile.Height < 180
                  select profile).Average(profile => profile.Height);
Console.WriteLine(Average);
```

<br/>
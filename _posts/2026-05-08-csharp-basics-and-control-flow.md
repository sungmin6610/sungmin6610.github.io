---
layout: post
title: "[C#] 기초 문법, 자료형 변환 및 제어 흐름(조건문/반복문) 정리"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/basics-and-control-flow/
tags: [C#, Basics]
toc: true
---

# 1. C# 기초 문법 및 프로그램 구조

C#은 마이크로소프트에서 개발한 강력한 객체 지향 언어로, .NET 런타임(CLR) 위에서 동작합니다.

```csharp
using System;

namespace BasicApp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, C# World!");
        }
    }
}
```

---

# 2. 자료형 및 형변환 (Type Casting)

C#은 강력한 타입 검사(Strongly Typed)를 수행합니다. 데이터의 손실 가능성에 따라 암시적 변환과 명시적 변환이 구분됩니다.

### 2.1 기본 자료형과 크기
- **정수형**: `sbyte`(1B), `short`(2B), `int`(4B), `long`(8B)
- **실수형**: `float`(4B), `double`(8B), `decimal`(16B, 금융 연산용)
- **문자/논리형**: `char`(2B 유니코드), `bool`(1B)
- **문자열**: `string` (참조 타입)

### 2.2 형변환 실습 (`26_4_1_자료형변환`)
```csharp
// 1. 큰 범위 정수 연산 및 명시적 캐스팅 (Casting)
long longNumber = 2147483647L + 2147483647L;
int intNumber = (int)longNumber; // 오버플로우 발생 주의

// 2. 문자열 파싱 (Parse)
string numberString = "52273";
int parsedInt = int.Parse(numberString);
float parsedFloat = float.Parse("52.273");

// 3. ToString() 변환 및 타입 확인
Console.WriteLine((777).ToString());
Console.WriteLine((777).ToString().GetType()); // System.String

// 4. unchecked 키워드 (오버플로우 검사 생략)
unchecked
{
    Console.WriteLine(-(-2147483648));
}
```

---

# 3. 제어문 (Conditional Statements)

### 3.1 `if-else` 및 중첩 조건문 (`26_4_1_조건문`)
```csharp
int input = int.Parse(Console.ReadLine());

// 짝수/홀수 판별
if (input % 2 == 0)
{
    Console.WriteLine("짝수입니다.");
}
else
{
    Console.WriteLine("홀수입니다.");
}

// 시간 기반 중첩 조건문
if (DateTime.Now.Hour < 12)
{
    Console.WriteLine("오전 수업 시간입니다.");
}
else
{
    if (DateTime.Now.Hour <= 18)
    {
        Console.WriteLine("오후 수업 시간입니다.");
    }
    else
    {
        Console.WriteLine("수업 종료");
    }
}
```

### 3.2 `switch-case` 조건문
```csharp
int score = int.Parse(Console.ReadLine());

switch (score / 10)
{
    case 10:
    case 9:
        Console.WriteLine("A학점");
        break;
    case 8:
        Console.WriteLine("B학점");
        break;
    case 7:
        Console.WriteLine("C학점");
        break;
    default:
        Console.WriteLine("F학점");
        break;
}
```

---

# 4. 반복문 (Loops) 및 콘솔 제어

### 4.1 `for`, `while`, `do-while`
- **`for`**: 반복 횟수가 명확할 때 (예: 1부터 100까지의 합)
- **`while`**: 특정 조건이 만족하는 동안 지속할 때
- **`break`**: 루프 즉시 탈출
- **`continue`**: 현재 루프의 나머지 코드를 건너뛰고 다음 반복으로 이동

### 4.2 콘솔 애니메이션 실습: 이동하는 달팽이 (`26_4_15_이동하는_달팽이`)
`Console.SetCursorPosition`과 `Thread.Sleep`을 활용한 실시간 콘솔 애니메이션 렌더링 실습:

```csharp
using System;
using System.Threading;

namespace MovingSnail
{
    class Program
    {
        static void Main(string[] args)
        {
            int x = 1;
            while (x < 50)
            {
                Console.Clear();
                Console.SetCursorPosition(x, 5);

                // 달팽이 모션 프레임 제어
                if (x % 3 == 0)
                    Console.WriteLine("__@");
                else if (x % 3 == 1)
                    Console.WriteLine("_^@");
                else
                    Console.WriteLine("^_@");

                Thread.Sleep(300);
                x++;
            }
        }
    }
}
```

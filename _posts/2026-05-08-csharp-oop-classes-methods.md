---
layout: post
title: "[C#] 객체 지향 프로그래밍(OOP) 기초: 클래스, 메서드, 생성자 및 접근제한자"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/oop-classes-methods/
tags: [C#, OOP]
toc: true
---

# 1. 객체 지향 프로그래밍(OOP) 핵심 개념

객체 지향 프로그래밍은 현실 세계의 사물과 개념을 **데이터(속성, Field)**와 **동작(기능, Method)**을 결합한 객체 단위로 모델링하는 패러다임입니다.

- **클래스(Class)**: 객체를 생성하기 위한 설계도 (틀)
- **인스턴스(Instance)**: 클래스를 통해 힙(Heap) 메모리에 할당된 실체

---

# 2. 클래스 정의와 생성자 (Constructor)

생성자는 객체가 `new` 연산자로 생성될 때 자동으로 호출되어 초기 상태를 설정하는 특수한 메서드입니다.

### 2.1 메서드 오버로딩 (Method Overloading)
동일한 이름의 메서드나 생성자를 매개변수의 타입과 개수에 따라 여러 개 정의할 수 있습니다.

```csharp
class Calculator
{
    // 1. 정수 덧셈
    public int Add(int a, int b)
    {
        return a + b;
    }

    // 2. 실수 덧셈 (오버로딩)
    public double Add(double a, double b)
    {
        return a + b;
    }

    // 3. 세 정수 덧셈 (오버로딩)
    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }
}
```

---

# 3. 접근 제한자 (Access Modifiers)

C#에서는 데이터 은닉(Information Hiding)과 캡슐화를 위해 5가지 접근 제한자를 제공합니다.

| 접근 제한자 | 설명 |
| :--- | :--- |
| `public` | 어디서나 접근 가능 |
| `private` | 클래스 내부에서만 접근 가능 (기본값) |
| `protected` | 해당 클래스 및 파생(자식) 클래스에서 접근 가능 |
| `internal` | 동일한 어셈블리(프로젝트) 내부에서 접근 가능 |
| `protected internal` | 동일 어셈블리 또는 파생 클래스에서 접근 가능 |

---

# 4. 캡슐화 실습: `Box` 클래스 (`26_6_10_Box_class`)

외부에서 무결성을 해치는 비정상적인 값(음수 등)을 직접 할당하지 못하도록 필드를 은닉하고, Getter/Setter 및 생성자에서 유효성 검사를 수행합니다.

```csharp
using System;

namespace OOP_Practice
{
    internal class Box
    {
        // 캡슐화 대상 필드
        public int width;
        public int height;

        // 생성자: 유효성 검증을 통한 안전한 초기화
        public Box(int width, int height)
        {
            if (width > 0 && height > 0)
            {
                this.width = width;
                this.height = height;
            }
            else
            {
                Console.WriteLine("너비와 높이는 자연수로 초기화해주세요!");
            }
        }

        // 넓이 계산 메서드
        public int Area()
        {
            return this.width * this.height;
        }

        // Getter
        public int GetWidth() => this.width;
        public int GetHeight() => this.height;

        // Setter (유효성 검사)
        public void SetWidth(int width)
        {
            if (width > 0)
                this.width = width;
            else
                Console.WriteLine("너비는 자연수를 입력해주세요.");
        }

        public void SetHeight(int height)
        {
            if (height > 0)
                this.height = height;
            else
                Console.WriteLine("높이는 자연수를 입력해주세요.");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Box box = new Box(10, 20);
            Console.WriteLine($"Box 넓이: {box.Area()}"); // 200
        }
    }
}
```

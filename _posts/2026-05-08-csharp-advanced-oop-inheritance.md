---
layout: post
title: "[C#] OOP 심화: 값 복사와 참조 복사, 재귀/메모화, 상속과 다형성(Polymorphism)"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/advanced-oop-inheritance/
tags: [C#, OOP, Inheritance]
toc: true
---

# 1. 값 복사(Value Type) vs 참조 복사(Reference Type)

C#에서 메모리는 **스택(Stack)**과 **힙(Heap)**으로 관리됩니다.

- **값 타입 (Value Type)**: `struct`, `int`, `double` 등. 변수에 실제 데이터가 복사됨.
- **참조 타입 (Reference Type)**: `class`, `string`, `Array` 등. 변수에 힙 메모리 주소(참조)가 저장됨.

### 1.1 참조 전달 실습 (`26_6_10_값복사와_참조복사`)
```csharp
using System;

namespace ValueVsRef
{
    class Program
    {
        class Test
        {
            public int value = 10;
        }

        // 객체의 참조(주소)가 전달되어 내부 필드 값이 영구 변경됨
        static void Change(Test input)
        {
            input.value = 20;
        }

        static void Main(string[] args)
        {
            Test test = new Test();
            test.value = 10;
            Change(test);

            Console.WriteLine(test.value); // 출력: 20
        }
    }
}
```

---

# 2. 재귀 알고리즘과 메모이제이션 (Memoization)

단순 재귀로 피보나치 수를 구할 경우 $O(2^n)$의 지수 시간 복잡도를 갖게 됩니다. 이미 계산된 부분 문제를 `Dictionary`에 캐싱하여 $O(n)$으로 최적화합니다.

### 2.1 피보나치 메모화 실습 (`26_6_10_메모화`)
```csharp
using System;
using System.Collections.Generic;

namespace Memoization
{
    class Fibonacci
    {
        // 이미 계산된 결과를 저장하는 정적 캐시
        private static Dictionary<int, long> memo = new Dictionary<int, long>();

        public static long Get(int i)
        {
            if (i <= 0) return 0;
            if (i == 1) return 1;

            if (memo.ContainsKey(i))
            {
                return memo[i];
            }
            else
            {
                long value = Get(i - 2) + Get(i - 1);
                memo[i] = value;
                return value;
            }
        }
    }
}
```

---

# 3. 클래스 상속(Inheritance)과 다형성(Polymorphism)

상속은 부모 클래스의 멤버(필드, 메서드)를 자식 클래스가 물려받아 재사용 및 확장하는 OOP의 핵심 기능입니다. 다형성은 부모 타입의 참조 변수로 자식 객체를 일관되게 다룰 수 있게 합니다.

### 3.1 다형성 실습 (`26_6_24_상속&다형성`)
```csharp
using System;
using System.Collections.Generic;

namespace Polymorphism
{
    public class Animal
    {
        public void Eat() => Console.WriteLine("먹이를 먹습니다.");
        public void Sleep() => Console.WriteLine("잠을 잡니다.");
    }

    public class Dog : Animal
    {
        public void Bark() => Console.WriteLine("멍멍!");
    }

    public class Cat : Animal
    {
        public void Meow() => Console.WriteLine("야옹~");
    }

    class Program
    {
        static void Main(string[] args)
        {
            // 부모 타입 Animal 리스트에 다양한 자식 객체 할당
            List<Animal> animals = new List<Animal>()
            {
                new Dog(), new Cat(), new Dog(), new Cat()
            };

            foreach (var item in animals)
            {
                item.Eat();
                item.Sleep();

                // 패턴 매칭 또는 타입 캐스팅
                if (item is Dog dog)
                    dog.Bark();
                else if (item is Cat cat)
                    cat.Meow();
            }
        }
    }
}
```

---

# 4. 메서드 하이딩(`new`) vs 오버라이딩(`virtual`/`override`)

부모 클래스의 메서드를 자식 클래스에서 재정의할 때 두 가지 방식이 있습니다.

- **하이딩 (`new`)**: 부모의 메서드를 숨김. 부모 타입으로 캐스팅 시 부모 메서드가 호출됨.
- **오버라이딩 (`virtual` / `override`)**: 가상 메서드 테이블(vtable)을 통해 런타임에 실제 인스턴스 타입의 메서드가 호출됨 (동적 바인딩).

### 4.1 비교 실습 (`26_6_24_하이딩과오버라이딩`)
```csharp
using System;

namespace MethodHidingAndOverriding
{
    class Parent
    {
        public virtual void Method()
        {
            Console.WriteLine("부모의 가상 메서드");
        }
    }

    class Child : Parent
    {
        public override void Method()
        {
            Console.WriteLine("자식의 오버라이드 메서드");
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Child child = new Child();
            child.Method();           // 출력: 자식의 오버라이드 메서드
            ((Parent)child).Method(); // 출력: 자식의 오버라이드 메서드 (다형성 유지)
        }
    }
}
```

---
layout: post
title: "[C# Project] 객체 지향 설계를 적용한 매장 및 재고 관리 시스템(LM Stock System)"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/stock-management-system-project/
---

# 1. 프로젝트 개요

- **프로젝트명**: LM Stock & Store Management System
- **목표**: 객체 지향 프로그래밍(OOP)의 상속, 캡슐화, 다형성을 실무 매장 및 재고 관리 비즈니스 도메인에 적용
- **기술 스택**: C#, .NET Framework, Console Application

---

# 2. 클래스 구조 및 도메인 모델링

매장 운영에 참여하는 주체(직원, 고객)와 자원(상품, 협력업체)을 클래스로 분리하고, 공통 속성을 가진 `Person` 베이스 클래스를 상속받도록 설계했습니다.

```
Person (기본 인적 정보)
  ├── Employee (직원: 출퇴근, 재고 관리, 매장 청소, 직무/직급)
  └── Customer (고객: 포인트 적립, 상품 구매, 교환, 환불)

Product (상품: 코드, 단가, 유통기한, 재고 수량, 카테고리)
Partner_Company (협력사: 공급 계약, 납품 정보)
```

---

# 3. 핵심 코드 구현

### 3.1 공통 베이스 클래스 (`Person.cs`)
```csharp
namespace LM_Stock_Management_System
{
    public class Person
    {
        public string id { get; set; }
        public string name { get; set; }
        public string phone { get; set; }
        public string gender { get; set; }
        public string resident_number { get; set; }
        public string account { get; set; }
        public string address { get; set; }
    }
}
```

### 3.2 상속 및 역할 확장 (`Employee.cs`, `Customer.cs`)
```csharp
public class Employee : Person
{
    public string employee_rank { get; set; }
    public string employee_status { get; set; }

    public void Go_To_Work() => Console.WriteLine($"{name} 사원이 출근하였습니다.");
    public void Stock_Management() => Console.WriteLine("부품 및 상품 재고 조사를 수행합니다.");
    public void Check_Out() => Console.WriteLine("정산 및 마감 업무를 진행합니다.");
}

public class Customer : Person
{
    public int customer_point { get; set; }

    public void Buy_Product(string productName, int count)
    {
        Console.WriteLine($"{name} 고객님이 {productName} {count}개를 구매하였습니다.");
        customer_point += (count * 10);
    }

    public void Return_Product(string productName, int count)
    {
        Console.WriteLine($"{name} 고객님의 {productName} {count}개 반품 처리가 완료되었습니다.");
    }
}
```

---

# 4. 실습 결과 및 의의

- 복잡한 도메인 엔티티를 OOP 원칙에 따라 깔끔하게 추상화하였습니다.
- 확장성이 뛰어난 설계를 통해 향후 데이터베이스 연동 및 WinForms GUI 도입이 용이한 구조를 확립했습니다.

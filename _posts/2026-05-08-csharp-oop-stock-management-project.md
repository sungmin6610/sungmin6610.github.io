---
layout: post
title: "[C# Project] 객체 지향 설계를 적용한 매장 및 재고 관리 시스템(LM Stock System)"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/stock-management-system-project/
tags: [C#, OOP, Project]
toc: true
---

# 1. 프로젝트 개요

- **프로젝트명**: LM Stock & Store Management System
- **목표**: 객체 지향 프로그래밍(OOP)의 상속(Inheritance), 캡슐화(Encapsulation), 다형성(Polymorphism)을 실제 매장 및 재고 관리 비즈니스 도메인에 적용
- **기술 스택**: `C#`, `.NET Framework`, `Console Application`

---

# 2. 클래스 구조 및 도메인 모델링

매장 운영에 참여하는 인적 주체(직원, 고객)와 자원(상품, 협력업체)을 클래스로 분리하고, 공통 속성을 가진 `Person` 베이스 클래스를 상속받도록 설계했습니다.

```
Person (기본 인적 정보 베이스 클래스)
  ├── Employee (직원: 출퇴근, 재고 관리, 매장 청소, 직무/직급)
  └── Customer (고객: 포인트 적립, 상품 구매, 교환, 환불)

Product (상품: 코드, 단가, 유통기한, 재고 수량, 카테고리)
Partner_Company (협력사: 공급 계약, 생산, 발주 접수, 납품 및 대금 정산)
```

---

# 3. 전체 소스 코드 (Full Source Code)

### 3.1 공통 인적 베이스 클래스 (`Person.cs`)
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace LM_Stock_Management_System
{
    class Person
    {
        public string name { get; set; }
        public string gender { get; set; }
        public string Resident_number { get; set; }
        public string address { get; set; }
        public string phone { get; set; }
        public string id { get; set; }
        public string account { get; set; }
    }
}
```

---

### 3.2 직원 엔티티 및 업무 관리 (`Employee.cs`)
`Person`을 상속받아 직원의 직급, 상태, 출퇴근 및 재고 조사/마감/청소 업무 메서드를 캡슐화합니다.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace LM_Stock_Management_System
{
    class Employee : Person
    {
        public string employee_rank { get; set; }
        public string employee_birth { get; set; }
        public string employee_job { get; set; }
        public string employee_status { get; set; }

        public void Go_To_Work()
        {
            employee_status = "출근";
            Console.WriteLine($"id-{id}: {name}직원이 {employee_status}하였습니다.");
        }

        public void Stock_Management()
        {
            employee_job = "재고관리";
            Console.WriteLine($"id-{id}: {name}직원이 {employee_job}하고 있습니다.");
        }

        public void Check_Out()
        {
            employee_job = "계산";
            Console.WriteLine($"id-{id}: {name}직원이 {employee_job}하고 있습니다.");
        }

        public void Cleaning()
        {
            employee_job = "청소";
            Console.WriteLine($"id-{id}: {name}직원이 {employee_job}하고 있습니다.");
        }

        public void Go_To_Home()
        {
            employee_status = "퇴근";
            Console.WriteLine($"id-{id}: {name}직원이 {employee_status}하였습니다.");
        }
    }
}
```

---

### 3.3 고객 엔티티 및 구매/반품 로직 (`Customer.cs`)
`Person`을 상속받으며 포인트 관리와 상품 구매, 반품, 교환, 환불 인터랙션을 처리합니다.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace LM_Stock_Management_System
{
    class Customer : Person
    {
        public int customer_point { get; set; }

        public void Buy_Product(string product_name, int product_count)
        {
            Console.WriteLine($"{id} {name}고객이 {product_name} {product_count}개를 구매했습니다.");
        }

        public void Return_Product(string product_name, int product_count)
        {
            Console.WriteLine($"{id} {name}고객이 {product_name} {product_count}개를 반품했습니다.");
        }

        public void Exchange_Product(string product_id1, string product_name1, string product_id2, string product_name2)
        {
            Console.WriteLine($"{id} {name}고객이 {product_id1} {product_name1}을(를) {product_id2} {product_name2}로 교환했습니다.");
        }

        public void Refunding(string product_name, int product_count)
        {
            Console.WriteLine($"{id} {name}고객이 {product_name} {product_count}개를 환불했습니다.");
        }
    }
}
```

---

### 3.4 협력사 공급망 관리 (`Partner_Company.cs`)
납품처와의 상품 생산, 발주 접수, 물류 납품 및 대금 수납 프로세스를 모델링합니다.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace LM_Stock_Management_System
{
    class Partner_Company
    {
        public string company_name { get; set; }
        public string company_phone { get; set; }
        public string company_president { get; set; }
        public string business_registration_number { get; set; }
        public string company_product_name { get; set; }
        public string company_account { get; set; }
        public int company_product_count { get; set; }

        public void Production(string product_id)
        {
            Console.WriteLine($"{product_id} {company_product_name}상품을(를) {company_product_count}개 생산 합니다.");
        }

        public void Order_Receive(string product_id)
        {
            Console.WriteLine($"{product_id} {company_product_name}상품을(를) {company_product_count}개 주문 합니다.");
        }

        public void Delivering(string product_id)
        {
            Console.WriteLine($"{product_id} {company_product_name}상품을(를) {company_product_count}개 납품중 입니다.");
        }

        public void Collect_Money(string company_name, string company_account)
        {
            Console.WriteLine($"{company_name} {company_account}계좌로 입금합니다.");
        }
    }
}
```

---

### 3.5 상품 정보 관리 (`Product.cs`)
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace LM_Stock_Management_System
{
    class Product
    {
        public string product_id { get; set; }
        public string product_name { get; set; }
        public int product_count { get; set; }
        public int product_price { get; set; }
        public string product_expiration_date { get; set; }
        public string product_category { get; set; }
    }
}
```

---

### 3.6 메인 실행 시나리오 (`Program.cs`)
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace LM_Stock_Management_System
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1. 직원 인스턴스 생성 및 업무 시뮬레이션
            Employee employee1 = new Employee
            {
                id = "001",
                name = "송성민",
                phone = "010-9999-9999",
                employee_rank = "사원",
                employee_birth = "01-03-13",
                gender = "남성",
                Resident_number = "010101-010101",
                account = "110-481-097869",
                address = "경기 화성시 동탄구",
                employee_job = "없음",
                employee_status = "퇴근"
            };

            employee1.Go_To_Work();
            employee1.Stock_Management();
            employee1.Check_Out();
            employee1.Cleaning();
            employee1.Go_To_Home();

            // 2. 고객 인스턴스 생성 및 구매/환불 인터랙션
            Customer customer1 = new Customer
            {
                id = "C-001",
                name = "서준원",
                phone = "010-1111-1111",
                account = "123-45-67890123",
                address = "경기 화성시 동탄구",
                gender = "남성",
                customer_point = 20,
                Resident_number = "000202-020202"
            };

            customer1.Buy_Product("홈런볼", 10);
            customer1.Return_Product("홈런볼", 10);
            customer1.Exchange_Product("P-001", "진라면", "P-002", "홈런볼");
            customer1.Refunding("진라면", 5);

            // 3. 협력사 발주 및 납품 처리
            Partner_Company partner = new Partner_Company
            {
                company_name = "오뚜기",
                company_president = "김동영",
                company_phone = "02-3333-3333",
                company_account = "987-65-43210987",
                company_product_name = "진라면",
                company_product_count = 1000
            };

            partner.Production("P-001");
            partner.Order_Receive("P-001");
            partner.Delivering("P-001");
            partner.Collect_Money("오뚜기", "987-65-43210987");

            // 4. 재고 상품 등록
            Product product1 = new Product
            {
                product_id = "P-001",
                product_category = "식품",
                product_name = "진라면",
                product_count = 1000,
                product_price = 5000
            };

            Product product2 = new Product
            {
                product_id = "P-002",
                product_category = "식품",
                product_name = "홈런볼",
                product_count = 500,
                product_price = 1500
            };
        }
    }
}
```

---

# 4. 프로젝트 성과 및 배운 점

- 복잡한 도메인 엔티티를 OOP의 상속과 캡슐화 원칙에 따라 명확한 책임 단위로 추상화하였습니다.
- 확장성이 뛰어난 구조 설계를 통해 향후 데이터베이스 연동(SQL) 및 WinForms GUI 도입이 용이한 구조를 확립했습니다.

---
layout: post
title: "[C#] Windows Forms GUI 프로그래밍 및 이벤트 기반 아키텍처"
date: 2026-05-08
category: C# Programming Study
permalink: /csharp/winforms-gui/
tags: [C#, WinForms, GUI]
toc: true
---

# 1. Windows Forms (WinForms) 개요

Windows Forms는 .NET 환경에서 풍부한 데스크톱 그래픽 사용자 인터페이스(GUI)를 신속하게 개발할 수 있는 프레임워크입니다. 윈도우 OS의 Win32 메시지 루프를 이벤트 기반(Event-Driven) 아키텍처로 래핑하여 제공합니다.

---

# 2. 이벤트 기반 프로그래밍 (Event-Driven Programming)

사용자의 버튼 클릭, 마우스 이동, 키보드 입력 등의 사용자 인터랙션은 이벤트 핸들러(Event Handler) 델리게이트를 통해 처리됩니다.

```csharp
// 디자이너 자동 생성 또는 수동 바인딩
this.buttonSubmit.Click += new System.EventHandler(this.buttonSubmit_Click);

private void buttonSubmit_Click(object sender, EventArgs e)
{
    MessageBox.Show("데이터가 성공적으로 저장되었습니다.", "알림");
}
```

---

# 3. 메시지 박스와 대화상자 처리 (`26_6_24_winform상속과다형성`)

`MessageBox.Show`는 다양한 버튼 옵션(`MessageBoxButtons`)과 결과 확인(`DialogResult`)을 제공하여 사용자의 의사 결정을 제어할 수 있습니다.

```csharp
// 재시도-취소 대화상자 처리
DialogResult result;
do
{
    result = MessageBox.Show("서버 연결에 실패했습니다. 다시 시도하시겠습니까?", "통신 오류", MessageBoxButtons.RetryCancel);
} while (result == DialogResult.Retry);
```

---

# 4. 커스텀 폼 상속과 다이얼로그 팝업

모든 Windows 폼은 `System.Windows.Forms.Form` 클래스를 상속받습니다. 이를 커스텀 클래스로 상속받아 공통 스타일이나 동작을 재사용할 수 있습니다.

### 4.1 모달(`ShowDialog`) vs 모달리스(`Show`)
- **`ShowDialog()` (모달)**: 자식 폼이 닫힐 때까지 부모 폼과의 상호작용을 차단. 확인/설정 창에 적합.
- **`Show()` (모달리스)**: 부모 폼과 자식 폼이 동시에 활성화 상태로 독립 동작.

```csharp
namespace WinForm_Inheritance
{
    public partial class Form1 : Form
    {
        // Form 클래스를 상속받은 커스텀 다이얼로그 폼
        class CustomForm : Form
        {
            public CustomForm()
            {
                this.Text = "시스템 설정 - 커스텀 폼";
                this.Size = new Size(400, 300);
            }
        }

        public Form1()
        {
            InitializeComponent();
        }

        private void btnOpenModal_Click(object sender, EventArgs e)
        {
            using (CustomForm form = new CustomForm())
            {
                form.ShowDialog(); // 모달 팝업 실행
            }
        }
    }
}
```

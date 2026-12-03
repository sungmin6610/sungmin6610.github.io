---
layout: post
title: "Python 오픈 API를 활용한 끝말잇기 게임 만들기"
date: 2026-05-07
category: Python Programming Study
tags: [Python, REST API, OpenAPI, Mini Project]
toc: true
---

국립국어원 **우리말샘 Open API**를 연동하여 사용자가 입력한 단어의 마지막 글자로 시작하는 명사를 실시간으로 조회하고, 컴퓨터가 응답하는 콘솔 기반 끝말잇기 실습입니다.

## 1. 핵심 동작 흐름

1. **API 인증키 보안 관리**: 소스코드에 인증키를 직접 넣지 않고 환경변수(`OPENDICT_API_KEY`, `OPENDICT_CERTKEY_NO`)로 주입합니다.
2. **단어 검색 요청**: `requests.get()`으로 마지막 글자(`player[-1]`)로 시작하는 명사(`pos=1`, `method=start`) 목록을 JSON 형식으로 조회합니다.
3. **응답 파싱 및 예외 방어**: API 응답의 `sense` 필드가 단일 `dict` 또는 `list`로 내려오는 두 가지 케이스를 모두 처리하고, 하이픈(`-`)·기호(`^`)를 정제합니다.
4. **종료 조건**: 사용자가 `'끝'`을 입력하거나, 컴퓨터가 이어갈 단어를 찾지 못하면 게임을 종료합니다.

## 2. 구현 코드

```python
import os
import random
import requests

API_KEY = os.getenv("OPENDICT_API_KEY", "")
CERTKEY_NO = os.getenv("OPENDICT_CERTKEY_NO", "")


def fetch_next_word(last_char: str) -> str | None:
    """우리말샘 Open API에서 last_char로 시작하는 단어를 조회해 무작위로 반환합니다."""
    if not API_KEY or not CERTKEY_NO:
        raise RuntimeError("환경변수 OPENDICT_API_KEY와 OPENDICT_CERTKEY_NO를 설정해주세요.")

    url = "https://opendict.korean.go.kr/api/search"
    params = {
        "certkey_no": CERTKEY_NO,
        "key": API_KEY,
        "target_type": "search",
        "req_type": "json",
        "part": "word",
        "sort": "popular",
        "start": 1,
        "num": 100,
        "method": "start",
        "pos": 1,
        "q": last_char,
    }

    response = requests.get(url, params=params, timeout=5)
    response.raise_for_status()
    data = response.json()

    items = data.get("channel", {}).get("item", [])
    candidates = []

    for item in items[:10]:
        sense = item.get("sense")
        # sense가 리스트 또는 단일 딕셔너리로 내려오는 구조 모두 대응
        word = sense[0]["word"] if isinstance(sense, list) else sense["word"]
        cleaned = word.replace("-", "").replace("^", " ")
        if cleaned.startswith(last_char):
            candidates.append(cleaned)

    return random.choice(candidates) if candidates else None


def play():
    player = input("사용자: ").strip()

    # 종료 조건 1: 사용자가 '끝' 입력
    if not player or player == "끝":
        print("게임 종료")
        return

    next_word = fetch_next_word(player[-1])

    # 종료 조건 2: 컴퓨터가 단어를 찾지 못한 경우
    if not next_word:
        print("컴퓨터: 단어를 찾지 못했습니다. 당신의 승리!")
        return

    print(f"컴퓨터: {next_word}")


if __name__ == "__main__":
    play()
```

## 3. 개선 포인트

- `requests.get()`에 쿼리스트링을 직접 문자열로 이어 붙이는 대신 `params` 딕셔너리를 사용해 URL 인코딩과 가독성을 개선했습니다.
- API 키를 코드에서 분리해 공개 저장소 유출 위험을 제거했습니다.
- 추후 확장 시 `while` 반복문으로 다회전 게임 루프를 구성하고, 이미 사용한 단어 중복 체크(`set`) 및 두음법칙 매핑을 추가할 수 있습니다.

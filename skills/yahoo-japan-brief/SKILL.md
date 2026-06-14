---
name: yahoo-japan-brief
description: >-
  Yahoo! JAPAN 뉴스에서 일본의 경제·IT·디자인 이슈를 조사해 요약하고 카카오톡 '나와의 채팅'으로 전송한다.
  Claude for Chrome으로 세 분야를 병렬 서브에이전트로 동시에 조사하는 것이 핵심이다.
  "야후재팬 이슈 정리해줘", "일본 경제·IT·디자인 조사해서 카톡으로 보내줘",
  "Yahoo Japan 뉴스 브리핑", "일본 뉴스 요약 카카오톡" 등의 요청에 사용한다.
  일본 뉴스가 아닌 일반 웹 조사나, 카카오톡 전송이 없는 단순 검색에는 사용하지 않는다.
---

# Yahoo! JAPAN 경제·IT·디자인 브리핑

## 개요

Claude for Chrome으로 Yahoo! JAPAN 뉴스의 **경제 / IT / 디자인** 세 분야를 조사하고,
각 분야 핵심 이슈를 한국어로 요약해 **카카오톡 '나와의 채팅'**으로 전송한다.
세 분야 조사는 반드시 **병렬 서브에이전트**로 동시에 수행해 시간을 단축한다.

## 사전 준비

1. **폴더 접근** — docx 등 파일 산출물이 필요하면 `mcp__cowork__request_cowork_directory`로 폴더를 확보한다. (전송만 할 경우 불필요)
2. **분량 확인** — 기본은 분야별 핵심 이슈 3개(제목 + 1줄 요약). 사용자가 분량/깊이를 지정하면 따른다.

## 1단계 — 병렬 조사 (가장 중요)

세 분야를 **하나의 메시지에서 Task(Agent) 도구를 3번 호출**해 동시에 띄운다. 순차로 돌리지 말 것.

| 에이전트 | 분야 | 시작 URL |
|----------|------|----------|
| A | 경제 | `https://news.yahoo.co.jp/categories/business` |
| B | IT | `https://news.yahoo.co.jp/categories/it` |
| C | 디자인 | `https://news.yahoo.co.jp/search?p=デザイン&ei=utf-8` |

각 서브에이전트에 전달할 지침(공통):

```
너는 Yahoo! JAPAN 뉴스의 [분야] 담당 조사원이다. Claude for Chrome 도구를 사용한다.
1. mcp__Claude_in_Chrome__tabs_context_mcp { createIfEmpty: true } 로 탭 확보
2. mcp__Claude_in_Chrome__navigate 로 [시작 URL] 이동
3. mcp__Claude_in_Chrome__get_page_text 로 본문 추출
4. '토픽스'와 '신착' 기사에서 그 분야의 핵심 이슈 3개를 고른다.
   - 광고, 연예/가십, 쇼핑/제품 홍보, 단순 스포츠 결과는 제외
   - 정책·기업·산업·규제·트렌드 등 분야 본질 이슈 위주
   - 디자인 분야는 자동차/모빌리티 디자인, 스포츠 유니폼, 그래픽·IP 협업,
     건축/공간, 굿디자인상 등 '디자인 관점'의 이슈를 우선한다.
5. 각 이슈를 '제목 — 한 줄 요약(한국어)' 형식으로 정리해 반환한다.
   기사 URL이 있으면 함께 반환한다.
```

병렬 호출 시 각 에이전트가 **자기 탭을 새로 만들도록**(`createIfEmpty: true`) 지시해 서로 간섭하지 않게 한다.

## 2단계 — 요약 컴파일

세 에이전트의 반환 결과를 모아 **1) 경제, 2) IT, 3) 디자인** 순서로 정리한다.
분야별 이슈 3개, 각 이슈는 한 줄로. 상단에 날짜·출처(Yahoo! JAPAN)를 표기한다.

## 3단계 — 카카오톡 전송

사용자에게 전송 대상을 확인한다(기본: '나와의 채팅'). 그 후:

1. `mcp__computer-use__request_access`
   - apps: `["com.kakao.KakaoTalkMac"]` (표시명 "카카오톡"은 매칭 실패할 수 있으니 **번들 ID 사용**)
   - clipboardWrite: true
2. `mcp__computer-use__open_application` → `com.kakao.KakaoTalkMac`
3. 스크린샷으로 '나와의 채팅(본인)' 창과 메시지 입력창 위치 확인
4. 입력창 클릭 → `mcp__computer-use__type`으로 본문 입력
5. **줄바꿈 주의 (중요):**
   - 카카오톡은 **Enter = 전송**, **Shift+Enter = 줄바꿈**이다.
   - `type`에 개행이 들어가면 도중에 전송될 수 있으므로, 줄을 나눌 때는
     `type`(한 줄) → `key: "shift+Return"` → `type`(다음 줄) … 식으로 조립한다.
   - `cmd+v` 붙여넣기는 이 앱에서 동작하지 않을 때가 있으니 의존하지 말 것.
   - `computer_batch`로 type/shift+Return 시퀀스를 한 번에 실행하면 빠르다.
6. 마지막에 `key: "Return"`으로 전송하고, 스크린샷으로 전송 결과를 확인한다.

> 전송은 부수효과 작업이므로 사용자 승인(또는 명시적 요청) 후 진행한다.

## 4단계 (선택) — docx 리포트

사용자가 문서 저장을 원하면 `docx` 스킬을 읽고 1)경제 2)IT 3)디자인 구조의
리포트를 작성해 폴더에 저장한 뒤 `mcp__cowork__present_files`로 공유한다.

## 체크리스트

- [ ] 세 분야를 병렬 Task로 동시에 조사했는가
- [ ] 각 분야 핵심 이슈 3개를 광고·가십 제외하고 추렸는가
- [ ] 1)경제 2)IT 3)디자인 순서로 정리했는가
- [ ] 카카오톡 줄바꿈을 Shift+Enter로 처리했는가
- [ ] 전송 후 스크린샷으로 결과를 확인했는가

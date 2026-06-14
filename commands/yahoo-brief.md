---
description: Yahoo! JAPAN 경제·IT·디자인 이슈를 병렬 조사해 요약하고 카카오톡으로 전송
argument-hint: "[전송 대상 (기본: 나와의 채팅)]"
---

`yahoo-japan-brief` 스킬을 사용해 다음을 수행한다.

1. Yahoo! JAPAN 뉴스의 **경제 / IT / 디자인** 세 분야를 Claude for Chrome으로
   **병렬 서브에이전트(Task 3개 동시 호출)**로 조사한다.
   - 경제: https://news.yahoo.co.jp/categories/business
   - IT: https://news.yahoo.co.jp/categories/it
   - 디자인: https://news.yahoo.co.jp/search?p=デザイン&ei=utf-8
2. 분야별 핵심 이슈 3개(제목 + 한 줄 요약)를 광고·가십 제외하고 추린다.
3. **1) 경제 2) IT 3) 디자인** 순서로 요약을 정리한다.
4. 카카오톡 '나와의 채팅'(또는 $ARGUMENTS 로 지정된 대상)으로 전송한다.
   - 줄바꿈은 반드시 **Shift+Enter**, 전송은 Enter.

전송은 사용자 승인 후 진행한다.

# yahoo-japan-brief

Claude for Chrome으로 **Yahoo! JAPAN 뉴스**의 일본 경제·IT·디자인 이슈를 조사해
요약하고, **카카오톡 '나와의 채팅'**으로 전송하는 Cowork 플러그인입니다.
세 분야 조사는 **병렬 서브에이전트**로 동시에 수행해 시간을 단축합니다.

## 구성

```
yahoo-japan-brief/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   └── yahoo-brief.md        # /yahoo-brief 슬래시 커맨드
├── skills/
│   └── yahoo-japan-brief/
│       └── SKILL.md          # 조사→요약→전송 워크플로우
└── README.md
```

## 사용법

- 슬래시 커맨드: `/yahoo-brief` (선택: 전송 대상 지정)
- 자연어: "야후재팬 경제·IT·디자인 이슈 정리해서 카톡으로 보내줘"

## 워크플로우

1. **병렬 조사** — 경제/IT/디자인을 Task 도구 3개 동시 호출로 조사
2. **요약 컴파일** — 1)경제 2)IT 3)디자인, 분야별 이슈 3개
3. **카카오톡 전송** — 나와의 채팅으로 전송 (줄바꿈은 Shift+Enter)
4. (선택) docx 리포트 저장

## 요구 사항

- Claude for Chrome 확장(연결됨)
- 카카오톡 데스크톱 앱 (`com.kakao.KakaoTalkMac`)
- 컴퓨터 제어 권한(전송 단계)

## 설치

이 폴더 상위(`ccode_kakaoTalk`)가 마켓플레이스로 구성되어 있습니다.
`.claude-plugin/marketplace.json`을 마켓플레이스로 추가한 뒤
`yahoo-japan-brief` 플러그인을 설치하세요.

## 참고

- 카카오톡은 Enter가 '전송'이라, 메시지 내 줄바꿈은 **Shift+Enter**로 넣어야 합니다.
- 앱 표시명("카카오톡")은 권한 요청 시 매칭에 실패할 수 있어 번들 ID(`com.kakao.KakaoTalkMac`)를 사용합니다.
- 전송 등 부수효과 작업은 사용자 승인 후 진행합니다.

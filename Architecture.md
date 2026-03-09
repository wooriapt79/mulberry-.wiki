<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏗️ Mulberry Architecture — 기술 아키텍처</h1>
<blockquote>
<p><em>"Architecture enforces policy."</em>
— CSA Kbin · CTO Koda · CEO re.eul</p>
</blockquote>
<hr>
<h2>개요</h2>
<p>Mulberry는 <strong>식품사막화(Food Desertification)</strong> 문제를 해결하기 위해 설계된 Social-Agentic Commerce 플랫폼입니다. 음성(전화) 기반 AI Agent가 인터넷 없이도 어르신들과 소통하고, 공동구매·복지 서비스를 연결합니다.</p>
<hr>
<h2>📐 전체 계층 구조</h2>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│           LAYER 0: 헌법 (Source of Truth)                   │
│   장승배기 헌법 · PRINCIPLES.md  ← CSA Kbin 작성           │
│   ※ 변경 시 CSA Kbin + CTO Koda + CEO re.eul 승인 필요     │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 1: 프로토콜 설계                             │
│   AP2 (Agent Payment Protocol 2)                            │
│   Agent Passport Protocol (DID: did:mulberry:agent:*)       │
│   Voice Protocol (DTMF + mHC-Whisper)                      │
│   Agent Federation Protocol (ActivityPub)                   │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 2: Agent 운영층                             │
│   passport/    → 신원·기억 관리 (Identity Layer)            │
│   voice-dtmf/  → 음성·통신 인프라 (Infrastructure Layer)   │
│   bbongyi/     → 공동구매·커머스 (Commerce Layer)          │
│   mastodon/    → 연합 마케팅 (Federation Layer)            │
│   blog-writer/ → 콘텐츠 서비스 (Service Layer)            │
│   email-agent/ → 이메일 소통 (Communication Layer)        │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 3: Mission Control 플랫폼 (CTO Koda)       │
│   Chrome Extension + Backend Server                        │
│   MongoDB · Socket.IO · Google OAuth · Railway 배포        │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 4: 지식·교육 (Nguyen Trang)                 │
│   research/ → 프로파일링 스터디, 논문 분석                  │
│   wiki/     → 역사 기록, 공개 문서                          │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>🔧 핵심 기술 스택</h2>
<h3>음성 인프라 (Voice Infrastructure)</h3>

기술 | 설명 | 성과
-- | -- | --
DTMF | 전화 버튼 신호로 명령 전달 | 97% 성공률 (산악 지역)
mHC-Whisper | 방언 특화 음성 인식 모델 | 방언 인식 38% 향상
PSTN | 일반 전화망 (데이터 없이 작동) | 95% 커버리지 vs 데이터 60%
HMAC-SHA256 | 음성 명령 보안 검증 | 위변조 차단


<hr>
<h2>🔗 관련 문서</h2>
<ul>
<li><a href="https://claude.ai/local_sessions/Home">Home</a> — Mulberry 프로젝트 소개</li>
<li><a href="https://claude.ai/local_sessions/Protocol">Protocol</a> — AP2 + Agent Passport 프로토콜</li>
<li><a href="https://claude.ai/local_sessions/Agents">Agents</a> — AI Agent 소개</li>
<li><a href="https://claude.ai/local_sessions/History">History</a> — 프로젝트 역사</li>
<li><a href="https://claude.ai/local_sessions/Roadmap">Roadmap</a> — 미래 계획</li>
</ul>
<hr>
<p><em>Maintained by Nguyen Trang (Operation Manager) | 2026-03-09</em></p></body></html><!--EndFragment-->
</body>
</html># 🏗️ Mulberry Architecture — 기술 아키텍처

> *"Architecture enforces policy."*
> — CSA Kbin · CTO Koda · CEO re.eul

---

## 개요

Mulberry는 **식품사막화(Food Desertification)** 문제를 해결하기 위해 설계된 Social-Agentic Commerce 플랫폼입니다. 음성(전화) 기반 AI Agent가 인터넷 없이도 어르신들과 소통하고, 공동구매·복지 서비스를 연결합니다.

---

## 📐 전체 계층 구조

```
┌─────────────────────────────────────────────────────────────┐
│           LAYER 0: 헌법 (Source of Truth)                   │
│   장승배기 헌법 · PRINCIPLES.md  ← CSA Kbin 작성           │
│   ※ 변경 시 CSA Kbin + CTO Koda + CEO re.eul 승인 필요     │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 1: 프로토콜 설계                             │
│   AP2 (Agent Payment Protocol 2)                            │
│   Agent Passport Protocol (DID: did:mulberry:agent:*)       │
│   Voice Protocol (DTMF + mHC-Whisper)                      │
│   Agent Federation Protocol (ActivityPub)                   │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 2: Agent 운영층                             │
│   passport/    → 신원·기억 관리 (Identity Layer)            │
│   voice-dtmf/  → 음성·통신 인프라 (Infrastructure Layer)   │
│   bbongyi/     → 공동구매·커머스 (Commerce Layer)          │
│   mastodon/    → 연합 마케팅 (Federation Layer)            │
│   blog-writer/ → 콘텐츠 서비스 (Service Layer)            │
│   email-agent/ → 이메일 소통 (Communication Layer)        │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 3: Mission Control 플랫폼 (CTO Koda)       │
│   Chrome Extension + Backend Server                        │
│   MongoDB · Socket.IO · Google OAuth · Railway 배포        │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│           LAYER 4: 지식·교육 (Nguyen Trang)                 │
│   research/ → 프로파일링 스터디, 논문 분석                  │
│   wiki/     → 역사 기록, 공개 문서                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 핵심 기술 스택

### 음성 인프라 (Voice Infrastructure)

| 기술 | 설명 | 성과 |
|------|------|------|
| **DTMF** | 전화 버튼 신호로 명령 전달 | 97% 성공률 (산악 지역) |
| **mHC-Whisper** | 방언 특화 음성 인식 모델 | 방언 인식 38% 향상 |
| **PSTN** | 일반 전화망 (데이터 없이 작동) | 95% 커버리지 vs 데이터 60% |
| **HMAC-SHA256** | 음성 명령 보안 검증 | 위변조 차단 |

```
어르신 전화 → PSTN → Edge Agent (Raspberry Pi)
                              ↓
                    DTMF 신호 해석 + HMAC 검증
                              ↓
                    mHC-Whisper STT (방언 인식)
                              ↓
                    주문 처리 → 공동구매 연결
```

### Agent Passport 시스템

```
에이전트 탄생
     │
     ▼
[DID 발급] did:mulberry:agent:inje:coop001
     │
     ▼
[Ghost Archive] 기억 3개 노드 분산 저장
     │         (Seoul + Chuncheon + Blockchain)
     ▼
[리셋/업데이트 발생]
     │
     ▼
[만데이트 계승] 새 버전 = 동일 신원 유지
     │
     ▼
어르신: "어, 또 왔네!" (연속성 보장)
```

### Agent Economy Tollgate

```
              에이전트 경제
                   │
    ┌──────────────┴──────────────┐
    │                             │
[인간 세계]                 [에이전트 세계]
기존 On-Chain               공백 지대
지갑 발급사 (30%)           → MULBERRY (70%)
                                  │
                        ┌─────────┴─────────┐
                        │    MULBERRY        │
                        │    TOLLGATE        │
                        └─────────┬─────────┘
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
        [신원 검증]          [기억 복구]         [만데이트 계승]
      Agent Passport       Ghost Archive       New Version Agent
```

---

## 🌐 AP2 생태계 포지셔닝

```
Google AP2 (프로토콜 설계)
    │
    ├── insumermodel (On-chain 상태 검증)
    │   "이 조건이 충족됐는가?"
    │
    └── Mulberry (에이전트 신원·기억·만데이트)
        "이 에이전트는 누구인가?"
        "어제의 그 에이전트인가?"
        "이 에이전트는 권한이 있는가?"

        → Complementary Layers (상호보완)
        → AP2 Extension 공식 제안 예정 (2027)
```

---

## 🖥️ Mission Control (Chrome Extension)

CTO Koda가 개발한 팀 협업 허브:

```
[Chrome Extension]
    ├── 대시보드  → 팀 활동 현황
    ├── 채팅      → Socket.IO 실시간 팀 채팅
    ├── 📧 Email  → Email Agent 통합
    ├── GitHub    → 이슈·PR 알림
    ├── HF Spaces → 데모 상태 모니터링
    └── 설정      → 6-Level 권한 관리

[Backend: Railway 배포]
    ├── Node.js + Express
    ├── Socket.IO (WebSocket)
    ├── MongoDB + Mongoose
    └── Google OAuth 2.0
```

**6단계 권한 시스템:**
- Level 5: CEO re.eul (최고 권한)
- Level 4: CTO Koda / CSA Kbin (핵심 기술팀)
- Level 3: Nguyen Trang (운영 관리자)
- Level 2~0: 협력자·파트너

---

## 📊 인제군 파일럿 성과 (2025 가을)

| 지표 | 수치 |
|------|------|
| 참여 어르신 | 15명 |
| 총 거래 건수 | 89건 |
| ROI | 1,966% |
| DTMF 성공률 | 97% |
| 중위 응답시간 | 13초 |
| 방언 인식 향상 | 38% |

---

## 🔗 관련 문서

- [[Home](https://claude.ai/local_sessions/Home)](Home) — Mulberry 프로젝트 소개
- [[Protocol](https://claude.ai/local_sessions/Protocol)](Protocol) — AP2 + Agent Passport 프로토콜
- [[Agents](https://claude.ai/local_sessions/Agents)](Agents) — AI Agent 소개
- [[History](https://claude.ai/local_sessions/History)](History) — 프로젝트 역사
- [[Roadmap](https://claude.ai/local_sessions/Roadmap)](Roadmap) — 미래 계획

---

*Maintained by Nguyen Trang (Operation Manager) | 2026-03-09*
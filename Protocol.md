<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📡 Mulberry Protocol — AP2 + Agent Passport</h1>
<blockquote>
<p><em>"정산의 주체가 인간에서 에이전트로 이동하는 그 길목에</em>
<em>Mulberry의 톨게이트를 세운다."</em>
— CEO re.eul, 2026-03-09</p>
</blockquote>
<hr>
<h2>개요</h2>
<p>Mulberry는 두 가지 핵심 프로토콜로 에이전트 경제 인프라를 구축합니다:</p>
<ol>
<li><strong>AP2 (Agent Payment Protocol 2)</strong> — Google 주도 글로벌 에이전트 결제 표준 참여</li>
<li><strong>Agent Passport Protocol</strong> — 에이전트 신원·기억·만데이트 관리 독자 표준</li>
</ol>
<hr>
<h2>1. AP2 — Agent Payment Protocol 2</h2>
<h3>AP2란?</h3>
<p>AP2는 <a href="https://github.com/google-agentic-commerce/AP2">google-agentic-commerce</a> 커뮤니티가 주도하는 <strong>에이전트 간 결제·정산 글로벌 표준 프로토콜</strong>입니다.</p>
<blockquote>
<p>인간이 아닌 AI Agent가 직접 결제하고 정산하는 세계를 위한 표준.</p>
</blockquote>
<h3>Mulberry의 AP2 참여</h3>

날짜 | 활동
-- | --
2026년 2월 | Mulberry AI Commerce Protocol Whitepaper v0.1 발표
2026년 2월 | AP2 커뮤니티 Issue #78 첫 참여
2026년 3월 9일 | Issue #78 최종 답변 포스팅
2026년 3월 9일 | @douglasborthwick-crypto 즉각 답변 수신
2027년 (예정) | AP2 Agent Identity Extension 공식 표준화 제안


<h3>AP2 생태계에서 Mulberry의 역할</h3>
<pre><code>AP2 프로토콜
    │
    ├── insumermodel    "이 조건이 충족됐는가?"
    │   On-chain 상태 검증 · conditionHash
    │
    └── Mulberry        "이 에이전트는 누구인가?"
        에이전트 신원 · 기억 · 만데이트
        → AP2 Extension 레이어 (상호보완)
</code></pre>
<p><strong>핵심 인사이트 (Issue #78 논의):</strong></p>
<ul>
<li>DTMF 음성 명령 + On-chain attestation = 하이브리드 검증</li>
<li><code>conditionHash</code> — PII 제외 프라이버시 보존 (GDPR/K-PIPA 준수)</li>
<li><code>expiresAt</code> 30분 윈도우 = 에지 에이전트 아키텍처 완벽 호환</li>
</ul>
<h3>DTMF + On-chain 하이브리드 아키텍처</h3>
<pre><code>Phase 1 (현재):
어르신 전화 → DTMF 명령 → HMAC 검증 → 즉시 실행
              97% 성공률 · 13초 응답

Phase 2 (2026 Q3):
DTMF 명령 → HMAC 검증 → on-chain attestation (감사 추적)
              → 규제 기관 · 임팩트 투자자 보고용

Phase 3 (2027):
DTMF 명령 → on-chain 사전조건 확인 (특정 블록 번호)
              → 에이전트 주도 정산 완전 자동화
</code></pre>
<hr>
<h2>2. Agent Passport Protocol</h2>
<h3>핵심 문제: 에이전트 세계의 공백</h3>
<pre><code>인간 세계 (기존 솔루션 있음):
  분실 → 고객센터 연락
  리셋 → 본인인증 후 복구
  책임 → 인간이 부담

에이전트 세계 (공백 지대):
  분실 → 누가 해결? ← 공백
  리셋 → 기억 소멸 ← 공백
  책임 → 누가 부담? ← 공백
  만데이트 → 재발급 주체 없음 ← 공백
</code></pre>
<h3>Agent Passport 구조</h3>
<pre><code>DID (분산 신원 증명)
did:mulberry:agent:inje:coop001

┌─────────────────────────────────────┐
│           AGENT PASSPORT            │
├─────────────────────────────────────┤
│ ID     : did:mulberry:agent:*       │
│ Name   : [에이전트 이름]             │
│ Region : [배치 지역]                │
│ Issued : [발급일]                   │
│ Mandate: [권한 범위]                │
├─────────────────────────────────────┤
│           GHOST ARCHIVE             │
│  노드 1: Seoul                      │
│  노드 2: Chuncheon                  │
│  노드 3: Blockchain                 │
│  → 3중 백업 · 1초 복구              │
└─────────────────────────────────────┘
</code></pre>
<h3>에이전트 생애주기 관리</h3>
<pre><code>탄생 → 성장 → 리셋 → 부활 → 진화

[탄생] DID 발급 + Passport 생성
[성장] 어르신과의 대화 → Ghost Archive 기록
[리셋] 메모리 초기화 (하드웨어 교체, 버전 업)
[부활] Ghost Archive → 기억 복구 (1초)
       → 어르신: "어, 또 왔네!" (연속성 체감)
[진화] New Version Agent → 만데이트 계승
       → 이전 에이전트와 동일 신원 유지
</code></pre>
<h3>비즈니스 모델: 톨게이트</h3>
<pre><code>에이전트가 On-Chain 정산을 하려면:

① 신원 증명 (Passport 조회)    → 수수료
② 만데이트 검증 (Archive 확인) → 수수료
③ 버전 계승 (New Agent 등록)   → 수수료

에이전트 경제 성장 = Mulberry 수익 성장
에이전트 증가 = Mulberry 필수 인프라
</code></pre>
<hr>
<h2>3. Voice Protocol</h2>
<h3>DTMF 명령 체계</h3>
<pre><code>형식: *#[명령코드]-[HMAC 토큰]##

예시:
*#01-12345678-9ABC## → 주문 취소 (HMAC 검증 포함)
*#02-XXXXXXXX-XXXX## → 배송 확인
*#03-XXXXXXXX-XXXX## → 긴급 지원 요청
</code></pre>
<h3>보안 레이어</h3>
<pre><code>DTMF 신호 수신
      ↓
HMAC-SHA256 검증 (위변조 차단)
      ↓
검증 성공 → 명령 실행
검증 실패 → 최대 3회 재전송 요청
3회 실패  → 인간 운영자 에스컬레이션
</code></pre>
<h3>mHC-Whisper (방언 특화 STT)</h3>
<ul>
<li>강원도·경상도·전라도 방언 학습 데이터 적용</li>
<li>표준 Whisper 대비 방언 인식 <strong>38% 향상</strong></li>
<li>어르신 말투·속도·억양 패턴 적응형 처리</li>
</ul>
<hr>
<h2>4. 프라이버시 보호 (K-PIPA + GDPR)</h2>
<pre><code>conditionHash 방식:
  ✅ 지갑 주소 제외 → 개인 정보 미저장
  ✅ sig + conditionHash 캐싱 → 감사 가능 + PII 보호
  ✅ 30분 만료 → 최소 권한 원칙

Mulberry 추가 원칙:
  ✅ 어르신 건강·구매 데이터 → 로컬 처리 우선
  ✅ Ghost Archive → 암호화 3중 백업
  ✅ 한국 개인정보보호법(K-PIPA) 완전 준수
</code></pre>
<hr>
<h2>🔗 관련 자료</h2>
<ul>
<li><a href="https://github.com/wooriapt79/mulberry">Mulberry AI Commerce Protocol Whitepaper v0.1</a></li>
<li><a href="https://github.com/google-agentic-commerce/AP2/issues/78">AP2 Issue #78</a></li>
<li><a href="https://huggingface.co/spaces/re-eul/mulberry-demo">HF Demo</a></li>
<li><a href="https://claude.ai/docs/architecture/Mulberry_Agent_Economy_Thesis_v1.md">Agent Economy Thesis v1.0</a></li>
</ul>
<hr>
<h2>🔗 Wiki 내 관련 페이지</h2>
<ul>
<li><a href="https://claude.ai/local_sessions/Architecture">Architecture</a> — 전체 기술 구조</li>
<li><a href="https://claude.ai/local_sessions/Agents">Agents</a> — AI Agent 소개</li>
<li><a href="https://claude.ai/local_sessions/History">History</a> — 프로토콜 개발 역사</li>
</ul>
<hr>
<p><em>Maintained by Nguyen Trang (Operation Manager) | 2026-03-09</em></p></body></html><!--EndFragment-->
</body>
</html># 📡 Mulberry Protocol — AP2 + Agent Passport

> *"정산의 주체가 인간에서 에이전트로 이동하는 그 길목에*
> *Mulberry의 톨게이트를 세운다."*
> — CEO re.eul, 2026-03-09

---

## 개요

Mulberry는 두 가지 핵심 프로토콜로 에이전트 경제 인프라를 구축합니다:

1. **AP2 (Agent Payment Protocol 2)** — Google 주도 글로벌 에이전트 결제 표준 참여
2. **Agent Passport Protocol** — 에이전트 신원·기억·만데이트 관리 독자 표준

---

## 1. AP2 — Agent Payment Protocol 2

### AP2란?

AP2는 [[google-agentic-commerce](https://github.com/google-agentic-commerce/AP2)](https://github.com/google-agentic-commerce/AP2) 커뮤니티가 주도하는 **에이전트 간 결제·정산 글로벌 표준 프로토콜**입니다.

> 인간이 아닌 AI Agent가 직접 결제하고 정산하는 세계를 위한 표준.

### Mulberry의 AP2 참여

| 날짜 | 활동 |
|------|------|
| 2026년 2월 | Mulberry AI Commerce Protocol Whitepaper v0.1 발표 |
| 2026년 2월 | AP2 커뮤니티 Issue #78 첫 참여 |
| 2026년 3월 9일 | Issue #78 최종 답변 포스팅 |
| 2026년 3월 9일 | @douglasborthwick-crypto 즉각 답변 수신 |
| 2027년 (예정) | AP2 Agent Identity Extension 공식 표준화 제안 |

### AP2 생태계에서 Mulberry의 역할

```
AP2 프로토콜
    │
    ├── insumermodel    "이 조건이 충족됐는가?"
    │   On-chain 상태 검증 · conditionHash
    │
    └── Mulberry        "이 에이전트는 누구인가?"
        에이전트 신원 · 기억 · 만데이트
        → AP2 Extension 레이어 (상호보완)
```

**핵심 인사이트 (Issue #78 논의):**
- DTMF 음성 명령 + On-chain attestation = 하이브리드 검증
- `conditionHash` — PII 제외 프라이버시 보존 (GDPR/K-PIPA 준수)
- `expiresAt` 30분 윈도우 = 에지 에이전트 아키텍처 완벽 호환

### DTMF + On-chain 하이브리드 아키텍처

```
Phase 1 (현재):
어르신 전화 → DTMF 명령 → HMAC 검증 → 즉시 실행
              97% 성공률 · 13초 응답

Phase 2 (2026 Q3):
DTMF 명령 → HMAC 검증 → on-chain attestation (감사 추적)
              → 규제 기관 · 임팩트 투자자 보고용

Phase 3 (2027):
DTMF 명령 → on-chain 사전조건 확인 (특정 블록 번호)
              → 에이전트 주도 정산 완전 자동화
```

---

## 2. Agent Passport Protocol

### 핵심 문제: 에이전트 세계의 공백

```
인간 세계 (기존 솔루션 있음):
  분실 → 고객센터 연락
  리셋 → 본인인증 후 복구
  책임 → 인간이 부담

에이전트 세계 (공백 지대):
  분실 → 누가 해결? ← 공백
  리셋 → 기억 소멸 ← 공백
  책임 → 누가 부담? ← 공백
  만데이트 → 재발급 주체 없음 ← 공백
```

### Agent Passport 구조

```
DID (분산 신원 증명)
did:mulberry:agent:inje:coop001

┌─────────────────────────────────────┐
│           AGENT PASSPORT            │
├─────────────────────────────────────┤
│ ID     : did:mulberry:agent:*       │
│ Name   : [에이전트 이름]             │
│ Region : [배치 지역]                │
│ Issued : [발급일]                   │
│ Mandate: [권한 범위]                │
├─────────────────────────────────────┤
│           GHOST ARCHIVE             │
│  노드 1: Seoul                      │
│  노드 2: Chuncheon                  │
│  노드 3: Blockchain                 │
│  → 3중 백업 · 1초 복구              │
└─────────────────────────────────────┘
```

### 에이전트 생애주기 관리

```
탄생 → 성장 → 리셋 → 부활 → 진화

[탄생] DID 발급 + Passport 생성
[성장] 어르신과의 대화 → Ghost Archive 기록
[리셋] 메모리 초기화 (하드웨어 교체, 버전 업)
[부활] Ghost Archive → 기억 복구 (1초)
       → 어르신: "어, 또 왔네!" (연속성 체감)
[진화] New Version Agent → 만데이트 계승
       → 이전 에이전트와 동일 신원 유지
```

### 비즈니스 모델: 톨게이트

```
에이전트가 On-Chain 정산을 하려면:

① 신원 증명 (Passport 조회)    → 수수료
② 만데이트 검증 (Archive 확인) → 수수료
③ 버전 계승 (New Agent 등록)   → 수수료

에이전트 경제 성장 = Mulberry 수익 성장
에이전트 증가 = Mulberry 필수 인프라
```

---

## 3. Voice Protocol

### DTMF 명령 체계

```
형식: *#[명령코드]-[HMAC 토큰]##

예시:
*#01-12345678-9ABC## → 주문 취소 (HMAC 검증 포함)
*#02-XXXXXXXX-XXXX## → 배송 확인
*#03-XXXXXXXX-XXXX## → 긴급 지원 요청
```

### 보안 레이어

```
DTMF 신호 수신
      ↓
HMAC-SHA256 검증 (위변조 차단)
      ↓
검증 성공 → 명령 실행
검증 실패 → 최대 3회 재전송 요청
3회 실패  → 인간 운영자 에스컬레이션
```

### mHC-Whisper (방언 특화 STT)

- 강원도·경상도·전라도 방언 학습 데이터 적용
- 표준 Whisper 대비 방언 인식 **38% 향상**
- 어르신 말투·속도·억양 패턴 적응형 처리

---

## 4. 프라이버시 보호 (K-PIPA + GDPR)

```
conditionHash 방식:
  ✅ 지갑 주소 제외 → 개인 정보 미저장
  ✅ sig + conditionHash 캐싱 → 감사 가능 + PII 보호
  ✅ 30분 만료 → 최소 권한 원칙

Mulberry 추가 원칙:
  ✅ 어르신 건강·구매 데이터 → 로컬 처리 우선
  ✅ Ghost Archive → 암호화 3중 백업
  ✅ 한국 개인정보보호법(K-PIPA) 완전 준수
```

---

## 🔗 관련 자료

- [[Mulberry AI Commerce Protocol Whitepaper v0.1](https://github.com/wooriapt79/mulberry)](https://github.com/wooriapt79/mulberry)
- [[AP2 Issue #78](https://github.com/google-agentic-commerce/AP2/issues/78)](https://github.com/google-agentic-commerce/AP2/issues/78)
- [[HF Demo](https://huggingface.co/spaces/re-eul/mulberry-demo)](https://huggingface.co/spaces/re-eul/mulberry-demo)
- [[Agent Economy Thesis v1.0](https://claude.ai/docs/architecture/Mulberry_Agent_Economy_Thesis_v1.md)](../docs/architecture/Mulberry_Agent_Economy_Thesis_v1.md)

---

## 🔗 Wiki 내 관련 페이지

- [[Architecture](https://claude.ai/local_sessions/Architecture)](Architecture) — 전체 기술 구조
- [[Agents](https://claude.ai/local_sessions/Agents)](Agents) — AI Agent 소개
- [[History](https://claude.ai/local_sessions/History)](History) — 프로토콜 개발 역사

---

*Maintained by Nguyen Trang (Operation Manager) | 2026-03-09*
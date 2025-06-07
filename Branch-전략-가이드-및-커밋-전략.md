## 개요
**본 프로젝트는 이슈 기반 브랜치 전략을 채택하여 체계적이고 추적 가능한 개발 워크플로우를 구성합니다.**

**각 기능 개발과 버그 수정은 GitHub 이슈와 연동된 전용 브랜치에서 진행됩니다.**

## 브랜치 구조
### 🌟 Main Branch (main)

목적: 운영 환경에 배포되는 안정화된 코드

- 항상 배포 가능한 상태 유지
- 직접 커밋 금지 (PR을 통한 병합만 허용)
- 태그를 통한 릴리즈 버전 관리


#### 보호 규칙
- 리뷰 승인 필수
- CI/CD 통과 필수
- Github Action 작업 통과

### 🔧 Development Branch (dev)

목적: 로컬 개발 환경용 통합 브랜치

- 개발 중인 기능들의 통합 테스트 환경
- 기능 브랜치들의 중간 병합 지점
- 개발팀 내부 검증 완료 후 main으로 병합

#### 보호 규칙
- 리뷰 승인 필수
- CI/CD 통과 필수
- Github Action 작업 통과

## 🎯 Issue-based Feature Branches

명명 규칙: #{이슈번호}-{간단한-설명}
예시: #1-인증-인가-구성, #15-사용자-프로필-API, #23-버그-로그인-오류-수정

- GitHub 이슈와 1:1 대응
- 이슈 해결을 위한 모든 작업 포함
- 작업 완료 후 dev 브랜치로 병합

## 브랜치 워크플로우

```mermaid
graph TD
    subgraph "🌟 Main Branch (Production)"
        M1[Initial Setup] --> M2[Release v1.0.0]
        M2 --> M3[Hotfix v1.0.1]
    end
    
    subgraph "🔧 Dev Branch (Development)"
        D1[Dev Environment Setup] --> D2[Merge #1: 인증-인가-구성]
        D2 --> D3[Merge #2: 사용자-API-구현]
        D3 --> D4[Merge #3: 데이터베이스-설정]
        D4 --> D5[Merge #4: 버그-로그인-오류-수정]
        D5 --> D6[Sync hotfix from main]
    end
    
    subgraph "🎯 Feature Branches"
        F1[#1-인증-인가-구성<br/>├─ Add JWT config<br/>├─ Implement auth middleware<br/>└─ Add auth tests]
        F2[#2-사용자-API-구현<br/>├─ Create User model<br/>├─ Add User controller<br/>└─ Add validation logic]
        F3[#3-데이터베이스-설정<br/>├─ Configure DB connection<br/>└─ Add migration scripts]
        F4[#4-버그-로그인-오류-수정<br/>└─ Fix login validation bug]
    end
    
    subgraph "🚨 Hotfix Branch"
        H1[#5-hotfix-보안-패치<br/>└─ Security patch]
    end
    
    %% Connections
    M1 -.-> D1
    D1 --> F1
    F1 -.-> D2
    D2 --> F2
    D2 --> F3
    F2 -.-> D3
    F3 -.-> D4
    D4 --> F4
    F4 -.-> D5
    D5 -.-> M2
    
    M2 --> H1
    H1 -.-> M3
    M3 -.-> D6
    
    %% Styling
    style M1 fill:#ffcdd2
    style M2 fill:#ffcdd2
    style M3 fill:#ffcdd2
    style D1 fill:#e8f5e8
    style D2 fill:#e8f5e8
    style D3 fill:#e8f5e8
    style D4 fill:#e8f5e8
    style D5 fill:#e8f5e8
    style D6 fill:#e8f5e8
    style F1 fill:#e1f5fe
    style F2 fill:#e1f5fe
    style F3 fill:#e1f5fe
    style F4 fill:#fff3e0
    style H1 fill:#ffebee
``

# 개발 프로세스
## 1. 이슈 생성 및 브랜치 생성

##  2. 로컬에서 dev 브랜치 최신화
```
git checkout dev
git pull origin dev
```

## 3. 이슈 기반 브랜치 생성
```
git checkout -b "#이슈번호-간단한-설명"
```

## 4. 개발 작업
```
git add .
git commit -m "feat: 구체적인 작업 내용
```

## 5. 코드 리뷰 및 병합

팀원 리뷰 완료
CI/CD 검증 통과
dev 브랜치로 병합
기능 브랜치 삭제

## 6.운영 배포
dev에서 main으로 병합 (정기 배포)

### 6-1. 릴리즈 태그 생성
```
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

## 개발 워크플로우
```mermaid
graph TD
    A[🎯 GitHub 이슈 생성] --> B[📝 이슈 번호 확인]
    B --> C[🔄 dev 브랜치 최신화]
    C --> D[🌿 이슈 기반 브랜치 생성<br/>#이슈번호-간단한-설명]
    
    D --> E[💻 로컬 개발 작업]
    E --> F[📝 커밋 작성<br/>feat/fix/docs: 설명<br/>Closes #이슈번호]
    F --> G[⬆️ 원격 브랜치 푸시]
    
    G --> H[🔀 Pull Request 생성<br/>Target: dev 브랜치]
    H --> I[👥 코드 리뷰 요청]
    I --> J{✅ 리뷰 승인?}
    
    J -->|❌ 수정 필요| K[🔧 피드백 반영]
    K --> F
    
    J -->|✅ 승인| L[🤖 CI/CD 검증]
    L --> M{✅ 테스트 통과?}
    
    M -->|❌ 실패| N[🐛 테스트 오류 수정]
    N --> F
    
    M -->|✅ 통과| O[🔀 dev 브랜치 병합]
    O --> P[🗑️ 기능 브랜치 삭제]
    P --> Q[✅ 이슈 자동 클로즈]
    
    Q --> R{🚀 배포 준비?}
    R -->|개발 계속| A
    R -->|✅ 배포| S[🔀 dev → main 병합]
    
    S --> T[🏷️ 릴리즈 태그 생성<br/>v1.0.0]
    T --> U[🌍 운영 환경 배포]
    
    V[🚨 긴급 수정 필요] --> W[🔥 main에서 hotfix 브랜치 생성<br/>#이슈번호-hotfix-설명]
    W --> X[⚡ 긴급 수정 작업]
    X --> Y[🔀 main & dev 양쪽 병합]
    
    style A fill:#e1f5fe
    style D fill:#f3e5f5
    style H fill:#fff3e0
    style O fill:#e8f5e8
    style S fill:#ffebee
    style V fill:#ffcdd2
    style W fill:#ffcdd2
```

## 브랜치 명명 규칙
### ✅ 올바른 예시

```
#1-인증-인가-구성
#15-사용자-프로필-API
#23-버그-로그인-오류-수정
#8-데이터베이스-마이그레이션
```

### ❌ 잘못된 예시

```
feature/auth (이슈 번호 없음)
#1_auth_config (언더스코어 사용)
#1-AuthConfig (카멜케이스 사용)
fix-login-bug (이슈 번호 없음)
```

## 커밋 메시지 규칙

```
<type>: <description>

[optional body]
```

### Type 종류

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
style: 코드 포맷팅, 세미콜론 누락 등
refactor: 코드 리팩토링
test: 테스트 코드 추가/수정
chore: 빌드 프로세스 또는 보조 도구 변경
```
---
## ❗️유의사항
- 직접 main 브랜치 수정 금지: 모든 변경사항은 PR을 통해서만 병합
- 이슈 없는 브랜치 생성 금지: 모든 작업은 GitHub 이슈와 연동
- 브랜치명 일관성 유지: 정해진 명명 규칙 준수
- 정기적인 dev 동기화: 충돌 방지를 위한 주기적 병합
- 작업 완료 후 브랜치 정리: 병합된 기능 브랜치는 즉시 삭제
---
## 💡FAQ
Q: Hotfix는 어떻게 처리하나요?
A: 긴급 수정이 필요한 경우, main에서 직접 브랜치를 생성합니다. 이때 **ISSUE_TEMPLATE**은 `BUG_TEMPLATE`을 이용합니다.
```
git checkout main
git checkout -b "#이슈번호-hotfix-설명"
```

Q: 여러 이슈가 연관된 작업은 어떻게 처리하나요?
A: 상위 이슈(Epic)를 생성하고, 하위 작업들을 별도 이슈로 분리하여 각각 브랜치를 생성합니다.

Q: 브랜치명이 너무 길어지면 어떻게 하나요?
A: 핵심 키워드만 사용하여 간결하게 작성합니다. 상세 내용은 이슈 설명에 작성합니다.

----
마지막 업데이트: 2025년 6월 8일
문서 관리자: @seonghoo1217


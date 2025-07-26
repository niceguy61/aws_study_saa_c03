# ![IAM](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Security-Identity-Compliance/32/Arch_AWS-Identity-and-Access-Management_32.svg) Day 2-1: IAM 개념 및 구성 요소

## 📚 학습 목표
- IAM(Identity and Access Management)의 핵심 개념 이해
- 사용자, 그룹, 역할, 정책의 관계와 차이점 파악
- 회사 출입카드 시스템으로 IAM 구조 이해
- 루트 사용자와 IAM 사용자의 차이점 습득
- **SAA-C03 시험 관련**: IAM 구성 요소별 특징 및 보안 모범 사례 숙지

---

## 🎓 학술적 배경: 접근 제어 모델 (15분)

### 접근 제어의 발전사
```
1970s: 임의 접근 제어 (DAC - Discretionary Access Control)
  ↓
1980s: 강제 접근 제어 (MAC - Mandatory Access Control)
  ↓
1990s: 역할 기반 접근 제어 (RBAC - Role-Based Access Control)
  ↓
2000s: 속성 기반 접근 제어 (ABAC - Attribute-Based Access Control)
  ↓
현재: 제로 트러스트 보안 모델 (Zero Trust Security)
```

### IAM의 이론적 기반

#### 1. AAA 프레임워크 (RFC 2903 표준)
```
Authentication (인증): "누구인가?"
- 신원 확인 과정
- 사용자명/비밀번호, 생체인식, 토큰 등
- NIST SP 800-63에서 정의한 인증 강도 레벨
- AWS에서는 MFA를 통한 강화된 인증 제공

Authorization (인가): "무엇을 할 수 있는가?"
- 인증된 사용자의 권한 결정
- RBAC, ABAC 모델 기반
- AWS IAM 정책을 통한 세밀한 권한 제어
- 최소 권한 원칙 (Saltzer & Schroeder, 1975) 적용

Accounting (계정): "무엇을 했는가?"
- 사용자 활동 추적 및 감사
- 규정 준수 및 보안 모니터링
- AWS CloudTrail을 통한 API 호출 로깅
- 비용 추적 및 리소스 사용량 모니터링
```

#### 2. 접근 제어 모델의 진화
```
DAC (Discretionary Access Control, 1970년대):
- 리소스 소유자가 접근 권한 결정
- 유연하지만 보안 위험 존재
- 권한 전파 문제 (Trojan Horse 공격)

MAC (Mandatory Access Control, 1980년대):
- 시스템이 중앙에서 접근 권한 결정
- Bell-LaPadula 모델 기반
- 높은 보안성, 낮은 유연성
- 군사/정부 시스템에서 주로 사용

RBAC (Role-Based Access Control, 1990년대):
- 역할 기반 권한 관리
- ANSI INCITS 359-2004 표준
- 조직 구조와 일치하는 권한 모델
- AWS IAM 그룹의 이론적 기반

ABAC (Attribute-Based Access Control, 2000년대):
- 속성 기반 동적 권한 결정
- 사용자, 리소스, 환경 속성 고려
- NIST SP 800-162에서 표준화
- AWS IAM 조건부 정책의 기반
```

#### 3. 보안 원칙 (Saltzer & Schroeder 설계 원칙)
```
최소 권한 원칙 (Principle of Least Privilege):
- 1975년 Saltzer & Schroeder가 제시
- 업무 수행에 필요한 최소한의 권한만 부여
- 보안 침해 시 피해 최소화
- AWS IAM의 핵심 설계 철학

직무 분리 (Separation of Duties):
- Clark & Wilson 무결성 모델 (1987)
- 중요한 작업을 여러 사람이 나누어 수행
- 내부자 위협 방지
- AWS Organizations SCP로 구현

방어 심층화 (Defense in Depth):
- 다층 보안 제어 적용
- 단일 실패점 제거
- 네트워크, 호스트, 애플리케이션 계층 보안
- AWS 공동 책임 모델의 기반
```

#### 4. 현대 보안 패러다임
```
제로 트러스트 아키텍처 (NIST SP 800-207):
- "절대 신뢰하지 말고, 항상 검증하라"
- 네트워크 위치에 관계없이 모든 접근 검증
- 최소 권한 접근 (Least Privileged Access)
- 마이크로 세그멘테이션 및 지속적 모니터링

주요 원칙:
1. 모든 데이터 소스와 컴퓨팅 서비스는 리소스로 간주
2. 네트워크 위치에 관계없이 모든 통신 보안
3. 개별 엔터프라이즈 리소스에 대한 접근은 세션별로 부여
4. 리소스 접근은 동적 정책에 의해 결정
5. 모든 소유 및 관련 시스템의 무결성과 보안 상태 모니터링
6. 모든 리소스 인증 및 권한 부여는 동적이고 엄격하게 시행
7. 자산, 네트워크 인프라, 통신에 대한 가능한 많은 정보 수집
```

---

## 🚀 스타트업 성장 스토리: IAM이 필요해진 이유 (20분)

### 스타트업 "클라우드마켓"의 성장 여정

#### 1단계: 창업 초기 (직원 3명)
```
2020년 1월, 클라우드마켓 창업
├── 김대표 (CEO) - 루트 계정 사용
├── 이개발 (CTO) - 루트 계정 공유 😱
└── 박디자인 (디자이너) - 루트 계정 공유 😱

문제점:
- 모든 사람이 루트 계정 비밀번호 공유
- 누가 무엇을 했는지 추적 불가
- 실수로 중요한 리소스 삭제 위험
- 퇴사자 발생 시 비밀번호 변경 필요
```

#### 2단계: 성장기 (직원 30명)
```
2021년 6월, 시리즈 A 투자 유치 후
├── 개발팀 (15명) - EC2, S3, RDS 접근 필요
├── 디자인팀 (5명) - S3 이미지 업로드만 필요
├── 마케팅팀 (5명) - CloudWatch 모니터링만 필요
├── 경영진 (3명) - 비용 대시보드만 필요
└── 인턴 (2명) - 제한적 접근만 필요

문제점:
- 개발자가 실수로 프로덕션 DB 삭제 😱
- 디자이너가 EC2 인스턴스 생성해서 비용 폭증
- 마케팅팀이 개발 서버에 접근해서 장애 발생
- 인턴이 중요한 설정 변경해서 서비스 다운
```

#### 3단계: 확장기 (직원 300명)
```
2023년 현재, 글로벌 서비스 확장
├── 한국 개발팀 (50명)
├── 미국 개발팀 (30명)
├── 유럽 개발팀 (20명)
├── 데이터 분석팀 (40명)
├── 보안팀 (10명)
├── 운영팀 (30명)
├── 고객지원팀 (80명)
└── 기타 부서 (40명)

복잡한 요구사항:
- 지역별로 다른 AWS 리전 접근 권한
- 개발/스테이징/프로덕션 환경 분리
- 시간대별 접근 제한 (업무시간만)
- 규정 준수 (GDPR, SOX 등)
- 감사 로그 및 보안 모니터링
```

### 실제 사고 사례: "GitHub 키 유출 사건"

#### 사건 발생 (2021년 3월)
```
오후 2시 30분: 신입 개발자 최주니어가 코드 커밋
├── 실수로 AWS Access Key를 GitHub에 업로드
├── 키가 포함된 config.js 파일 공개 저장소에 푸시
└── "AKIA..."로 시작하는 키가 그대로 노출

오후 2시 32분: GitHub 자동 스캔 시스템이 키 탐지
├── 악성 봇이 키를 자동으로 수집
├── 2분 만에 키 정보가 다크웹에 유통
└── 해커들이 즉시 키 유효성 테스트 시작

오후 2시 35분: 공격 시작
├── 해커가 EC2 인스턴스 100대 생성 (암호화폐 채굴)
├── 대용량 S3 버킷 생성 후 불법 콘텐츠 저장
├── RDS 인스턴스 생성 후 데이터 유출 시도
└── 5분 만에 $50,000 상당의 리소스 생성
```

#### 사후 분석
```
근본 원인:
- 개발자가 개인 Access Key를 코드에 하드코딩
- 해당 키가 AdministratorAccess 권한 보유
- MFA 설정 없어서 키만으로 모든 작업 가능
- 실시간 모니터링 부재로 즉시 탐지 실패

해결책 (IAM 도입):
- 개발자별 개별 IAM 사용자 생성
- 최소 권한 원칙 적용 (필요한 권한만)
- EC2 인스턴스에는 IAM 역할 사용 (키 불필요)
- CloudTrail로 모든 API 호출 추적
- 비정상적 활동 시 자동 알림
```

---

## 🏢 IAM = 회사 출입카드 시스템 (15분)

![IAM Components](../images/iam-components.svg)

### 왜 출입카드 시스템이 필요할까?

#### 전통적인 회사 (열쇠 방식)
```
문제점:
- 모든 직원이 마스터키 공유
- 누가 언제 들어왔는지 모름
- 퇴사자 발생 시 모든 자물쇠 교체
- 부서별 접근 제한 불가능

실제 사례:
- 전 직원이 사장실 출입 가능
- 청소 아주머니가 기밀 서류실 접근
- 퇴사한 직원이 여전히 출입 가능
- 도난 사고 발생 시 범인 특정 불가
```

#### 현대적인 회사 (카드키 시스템)
```
해결책:
- 개인별 고유 카드키 발급
- 출입 기록 자동 저장
- 부서별 접근 권한 차등 부여
- 분실/퇴사 시 해당 카드만 비활성화

IAM과의 연결:
- 카드키 = IAM 사용자
- 부서 = IAM 그룹
- 방문증 = IAM 역할
- 출입 규칙 = IAM 정책
```

### AWS IAM의 탄생 배경

#### Amazon 내부의 문제 (2006년 이전)
```
Amazon 내부 개발팀의 고민:
- 수천 명의 개발자가 AWS 서비스 개발
- 각 팀마다 다른 권한 필요
- 서비스 간 안전한 통신 방법 필요
- 고객에게도 동일한 문제 발생 예상

해결 과정:
2003년: Amazon 내부 권한 관리 시스템 개발
2005년: AWS 서비스 출시 준비 중 권한 관리 필요성 대두
2006년: S3, EC2 출시와 함께 기본적인 권한 관리 제공
2011년: IAM 정식 서비스 출시
2014년: IAM 역할 기능 대폭 강화
```

### IAM이란?
```
Identity and Access Management
- Identity: 누구인가? (신원 확인)
- Access: 무엇을 할 수 있는가? (권한 관리)
- Management: 어떻게 관리하는가? (정책 수립)

실제 기업 사례:
- Netflix: 수천 명의 엔지니어가 안전하게 AWS 사용
- Airbnb: 전 세계 팀이 지역별 권한으로 서비스 운영
- Spotify: 개발팀별로 독립적인 AWS 리소스 관리
```

---

## 👤 IAM 사용자 (User): 개별 신원의 중요성 (30분)

### 실제 사례: "누가 서버를 삭제했을까?" 미스터리

#### 사건 발생 (2022년 5월, 어느 스타트업)
```
금요일 오후 6시: 프로덕션 서버 갑자기 종료
├── 고객들이 서비스 접속 불가 신고
├── 개발팀 긴급 소집
├── 확인 결과: EC2 인스턴스 3대 모두 삭제됨
└── 백업에서 복구하는데 4시간 소요

월요일 오전: 범인 찾기 시작
├── CloudTrail 로그 확인
├── 모든 API 호출이 "root" 계정으로 기록
├── 5명이 루트 계정 비밀번호 공유 중
└── 누가 삭제했는지 특정 불가능 😱

결과:
- 4시간 서비스 중단으로 매출 손실 $50,000
- 고객 신뢰도 하락
- 팀 내 의심과 갈등 발생
- 진짜 범인은 끝까지 밝혀지지 않음
```

#### 해결책: 개별 IAM 사용자 도입
```
개선 후:
├── 김개발 (kim.developer) - 개발 권한만
├── 이운영 (lee.operations) - 운영 권한만
├── 박디자인 (park.designer) - S3 업로드만
├── 최마케팅 (choi.marketing) - 읽기 권한만
└── 정인턴 (jung.intern) - 제한적 권한만

장점:
- 모든 작업이 개인별로 추적 가능
- 문제 발생 시 즉시 책임자 특정
- 퇴사자 발생 시 해당 계정만 비활성화
- 개인별 권한 맞춤 설정 가능
```

### 루트 사용자의 위험성: 실제 사례들

#### 사례 1: "실수로 계정 삭제" (2021년)
```
상황: 신입 개발자가 루트 계정으로 작업
실수: AWS 계정 삭제 버튼 클릭
결과: 전체 인프라 영구 삭제, 회사 파산 위기

교훈: 루트 계정은 계정 삭제 권한까지 보유
```

#### 사례 2: "해킹당한 루트 계정" (2020년)
```
상황: 루트 계정 비밀번호가 피싱으로 유출
공격: 해커가 모든 리소스 삭제 후 랜섬웨어 요구
피해: 복구 불가능한 데이터 손실

교훈: 루트 계정은 MFA 필수, 일상 사용 금지
```

### IAM 사용자의 장점

#### 개별 추적 가능성
```
CloudTrail 로그 예시:
{
  "eventTime": "2024-01-15T14:30:00Z",
  "userIdentity": {
    "type": "IAMUser",
    "principalId": "AIDACKCEVSQ6C2EXAMPLE",
    "arn": "arn:aws:iam::123456789012:user/kim.developer",
    "accountId": "123456789012",
    "userName": "kim.developer"
  },
  "eventName": "TerminateInstances",
  "sourceIPAddress": "203.0.113.12"
}

분석 결과:
- 누가: kim.developer
- 언제: 2024년 1월 15일 오후 2시 30분
- 무엇을: EC2 인스턴스 종료
- 어디서: IP 203.0.113.12 (회사 사무실)
```

#### 최소 권한 원칙 적용
```
개발자 권한 예시:
✅ 허용:
- 개발 환경 EC2 인스턴스 관리
- 개발용 S3 버킷 읽기/쓰기
- CloudWatch 로그 조회

❌ 거부:
- 프로덕션 환경 접근
- 결제 정보 조회
- IAM 사용자 생성/삭제
- 계정 설정 변경
```

### 사용자 인증 방법의 진화

#### 1세대: 비밀번호만 (2006-2011)
```
문제점:
- 비밀번호 유출 시 즉시 계정 탈취
- 무차별 대입 공격에 취약
- 사용자들이 약한 비밀번호 사용

실제 통계:
- 가장 많이 사용되는 비밀번호: "123456", "password"
- 평균 비밀번호 크래킹 시간: 2분
```

#### 2세대: MFA 도입 (2011-현재)
```
개선점:
- 비밀번호 + 추가 인증 요소
- 계정 탈취 확률 99.9% 감소
- 실시간 인증 코드로 보안 강화

성공 사례:
- Google: MFA 도입 후 계정 해킹 99.9% 감소
- Microsoft: MFA 사용자는 해킹 피해 거의 없음
```

#### 3세대: 생체 인증 (미래)
```
발전 방향:
- 지문, 얼굴 인식 등 생체 정보 활용
- 하드웨어 보안 키 (FIDO2/WebAuthn)
- 행동 패턴 기반 인증 (타이핑 패턴 등)
```

### 사용자 인증 방법
```
1. 콘솔 액세스 (웹 브라우저):
   - 사용자명 + 비밀번호
   - MFA (다중 인증) 권장

2. 프로그래밍 액세스 (API/CLI):
   - Access Key ID
   - Secret Access Key
   - 코드에서 AWS 서비스 호출 시 사용
```

---

## 👥 IAM 그룹 (Group): 효율적인 권한 관리의 비밀 (20분)

### 실제 사례: "권한 관리의 악몽" (2021년, 중견 IT 기업)

#### 개별 권한 관리의 한계
```
상황: 직원 100명, 각자 개별 권한 설정
├── 김개발: EC2, S3, RDS 권한 개별 부여
├── 이개발: EC2, S3, RDS 권한 개별 부여 (김개발과 동일)
├── 박개발: EC2, S3, RDS 권한 개별 부여 (김개발과 동일)
└── ... (개발자 30명 모두 동일한 권한 개별 설정)

문제점:
- 새 개발자 입사 시 30개 권한을 일일이 설정
- 권한 변경 시 30명 모두 개별 수정 필요
- 실수로 일부 개발자만 권한 누락
- 퇴사자 권한 회수 시 놓치는 경우 발생
```

#### 그룹 도입 후 개선
```
해결책: 역할 기반 그룹 생성
├── Developers 그룹 (30명)
│   ├── EC2FullAccess 정책 연결
│   ├── S3FullAccess 정책 연결
│   └── RDSFullAccess 정책 연결
│
├── QA 그룹 (10명)
│   ├── EC2ReadOnlyAccess 정책 연결
│   └── S3ReadOnlyAccess 정책 연결
│
└── Managers 그룹 (5명)
    ├── BillingReadOnlyAccess 정책 연결
    └── CloudWatchReadOnlyAccess 정책 연결

효과:
- 새 개발자 입사: Developers 그룹에 추가만 하면 끝
- 권한 변경: 그룹 정책만 수정하면 모든 멤버에게 적용
- 관리 시간: 90% 단축 (하루 → 10분)
- 실수 확률: 95% 감소
```

### 실제 기업의 그룹 설계 사례

#### Netflix의 IAM 그룹 전략
```
Netflix 조직 구조 (15,000명 직원):
├── Engineering (엔지니어링)
│   ├── Backend-Developers
│   ├── Frontend-Developers
│   ├── Mobile-Developers
│   ├── DevOps-Engineers
│   └── Security-Engineers
│
├── Data (데이터)
│   ├── Data-Scientists
│   ├── Data-Engineers
│   ├── ML-Engineers
│   └── Analytics-Team
│
├── Content (콘텐츠)
│   ├── Content-Creators
│   ├── Video-Editors
│   └── Content-Analysts
│
└── Business (비즈니스)
    ├── Product-Managers
    ├── Marketing-Team
    └── Finance-Team

특징:
- 팀별로 필요한 AWS 서비스만 접근 가능
- 지역별 권한 분리 (미국, 유럽, 아시아)
- 환경별 권한 분리 (개발, 스테이징, 프로덕션)
```

#### Airbnb의 다국가 그룹 관리
```
지역별 그룹 구조:
├── US-Developers (미국 개발팀)
│   ├── us-east-1, us-west-2 리전만 접근
│   └── 미국 법규 준수 리소스만 관리
│
├── EU-Developers (유럽 개발팀)
│   ├── eu-west-1, eu-central-1 리전만 접근
│   ├── GDPR 준수 리소스만 관리
│   └── 개인정보 처리 제한
│
└── APAC-Developers (아시아 개발팀)
    ├── ap-northeast-1, ap-southeast-1 리전만 접근
    └── 현지 법규 준수 리소스만 관리

장점:
- 데이터 주권 법규 자동 준수
- 지역별 비용 관리 용이
- 시차를 고려한 권한 관리
```

### 그룹 설계 실패 사례

#### 안티패턴 1: "개인별 그룹" (실제 사례)
```
잘못된 설계:
├── 김철수-그룹 (김철수만 포함)
├── 박영희-그룹 (박영희만 포함)
├── 이민수-그룹 (이민수만 포함)
└── ... (직원 수만큼 그룹 생성)

문제점:
- 그룹의 의미 상실
- 개별 사용자 관리와 동일한 복잡성
- 권한 변경 시 여전히 일일이 수정 필요
- AWS 그룹 한도 (300개) 초과 위험
```

#### 안티패턴 2: "만능 그룹" (실제 사례)
```
잘못된 설계:
└── AllUsers 그룹 (전 직원 포함)
    └── AdministratorAccess 정책 연결

문제점:
- 최소 권한 원칙 위반
- 보안 사고 위험 극대화
- 감사 추적 어려움
- 규정 준수 실패
```

### 올바른 그룹 설계 원칙

#### 1. 직무 기반 그룹 (Job Function Based)
```
✅ 권장 구조:
├── Developers
│   ├── 개발 환경 완전 접근
│   ├── 스테이징 환경 읽기 권한
│   └── 프로덕션 환경 읽기 권한
│
├── DevOps-Engineers
│   ├── 모든 환경 인프라 관리
│   ├── CI/CD 파이프라인 관리
│   └── 모니터링 및 로깅 관리
│
├── Data-Analysts
│   ├── 데이터 웨어하우스 읽기 권한
│   ├── BI 도구 접근 권한
│   └── 보고서 생성 권한
│
└── Security-Team
    ├── 보안 서비스 관리
    ├── 감사 로그 접근
    └── 규정 준수 모니터링
```

#### 2. 환경별 권한 분리
```
개발자의 다중 그룹 소속:
김개발 사용자:
├── Developers (기본 개발 권한)
├── Dev-Environment (개발 환경 완전 접근)
├── Staging-ReadOnly (스테이징 읽기 권한)
└── Prod-ReadOnly (프로덕션 읽기 권한)

권한 계산:
최종 권한 = Developers + Dev-Environment + Staging-ReadOnly + Prod-ReadOnly
```

### 그룹 관리 자동화 사례

#### Spotify의 자동화 시스템
```
자동 그룹 할당:
1. 신입사원 입사 → HR 시스템에 정보 입력
2. 부서 정보 기반으로 자동 그룹 할당
3. Slack 봇이 매니저에게 권한 승인 요청
4. 승인 시 자동으로 AWS IAM 그룹에 추가
5. 퇴사 시 자동으로 모든 그룹에서 제거

결과:
- 수동 작업 시간 95% 단축
- 권한 부여 실수 99% 감소
- 퇴사자 권한 회수 누락 0건
```

---

## 🎭 IAM 역할 (Role): 임시 권한의 마법 (30분)

### 실제 사례: "하드코딩된 키의 재앙" (2020년, 핀테크 스타트업)

#### 사건의 시작
```
개발자 A의 코드:
// 절대 이렇게 하지 마세요! 😱
const AWS = require('aws-sdk');
const s3 = new AWS.S3({
  accessKeyId: 'AKIAIOSFODNN7EXAMPLE',
  secretAccessKey: 'wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY',
  region: 'us-east-1'
});

문제점:
- AWS 키가 소스코드에 직접 입력
- 이 키는 S3FullAccess 권한 보유
- 코드가 GitHub 공개 저장소에 업로드
- 전 세계 누구나 이 키를 볼 수 있음
```

#### 해커의 공격
```
오후 3시: 코드 커밋 후 GitHub에 푸시
오후 3시 2분: 자동 스캔 봇이 AWS 키 탐지
오후 3시 5분: 해커가 키 유효성 확인
오후 3시 10분: 공격 시작
├── 모든 S3 버킷 내용 다운로드 (고객 개인정보 포함)
├── 중요 데이터 삭제 후 랜섬웨어 메시지 업로드
├── 대용량 EC2 인스턴스 생성 (암호화폐 채굴)
└── 15분 만에 $100,000 피해 발생

결과:
- 고객 개인정보 10만 건 유출
- 서비스 3일간 중단
- 규제 기관 조사 및 과징금 $500만
- 회사 신뢰도 추락으로 투자 유치 실패
```

#### IAM 역할로 해결
```
개선된 코드:
// 안전한 방법 ✅
const AWS = require('aws-sdk');
// EC2 인스턴스에 연결된 IAM 역할 자동 사용
const s3 = new AWS.S3({
  region: 'us-east-1'
});

장점:
- 코드에 키가 전혀 없음
- EC2 인스턴스가 자동으로 임시 자격 증명 획득
- 자격 증명이 15분마다 자동 갱신
- 키 유출 위험 완전 제거
```

### 역할의 작동 원리: "임시 출입증" 시스템

#### 전통적인 방식 (영구 키)
```
비유: 회사 마스터키 복사본 지급
문제점:
- 키를 잃어버리면 모든 자물쇠 교체 필요
- 퇴사 후에도 키 사용 가능
- 키 복사본이 여러 개 존재
- 누가 언제 사용했는지 추적 어려움

실제 AWS 환경:
- Access Key가 코드에 하드코딩
- 키가 유출되면 계정 전체 위험
- 키 교체 시 모든 애플리케이션 수정 필요
- 키 사용 내역 추적 복잡
```

#### IAM 역할 방식 (임시 자격 증명)
```
비유: 시간 제한 방문증 시스템
장점:
- 방문증은 정해진 시간 후 자동 만료
- 필요할 때마다 새로운 방문증 발급
- 분실해도 곧 만료되므로 위험 최소
- 모든 출입 기록 자동 저장

실제 AWS 환경:
- STS(Security Token Service)가 임시 토큰 발급
- 토큰은 15분~12시간 후 자동 만료
- 새로운 토큰이 필요할 때마다 자동 갱신
- 모든 API 호출이 CloudTrail에 기록
```

### 실제 기업의 역할 활용 사례

#### Netflix의 마이크로서비스 아키텍처
```
Netflix 서비스 구조:
├── User Service (사용자 관리)
│   └── UserService-Role
│       ├── DynamoDB 사용자 테이블 접근
│       └── S3 프로필 이미지 버킷 접근
│
├── Recommendation Service (추천 시스템)
│   └── RecommendationService-Role
│       ├── ML 모델 S3 버킷 접근
│       ├── ElastiCache 캐시 접근
│       └── Kinesis 스트림 읽기 권한
│
├── Video Service (동영상 스트리밍)
│   └── VideoService-Role
│       ├── S3 동영상 버킷 접근
│       ├── CloudFront 배포 관리
│       └── 트랜스코딩 작업 큐 접근
│
└── Billing Service (결제 시스템)
    └── BillingService-Role
        ├── 결제 데이터베이스 접근
        ├── 외부 결제 API 호출
        └── 감사 로그 S3 버킷 접근

특징:
- 각 서비스는 필요한 권한만 보유
- 서비스 간 직접적인 데이터베이스 접근 금지
- 모든 권한이 최소 권한 원칙 적용
- 장애 시 영향 범위 최소화
```

#### Uber의 교차 계정 역할 전략
```
Uber 계정 구조:
├── Production Account (프로덕션)
│   ├── 실제 서비스 운영
│   └── 매우 제한적 접근 권한
│
├── Staging Account (스테이징)
│   ├── 프로덕션과 동일한 환경
│   └── 개발팀 테스트 권한
│
├── Development Account (개발)
│   ├── 개발자 자유로운 실험
│   └── 비용 제한 설정
│
└── Security Account (보안)
    ├── 모든 계정 감사 로그 수집
    └── 보안팀만 접근 가능

교차 계정 역할:
개발자가 프로덕션 문제 해결 시:
1. 개발 계정에서 작업 시작
2. 매니저 승인 후 스테이징 계정 역할 전환
3. 추가 승인 후 프로덕션 계정 읽기 전용 역할 전환
4. 문제 해결 후 자동으로 원래 계정으로 복귀
```

### 역할 사용 시나리오별 상세 분석

#### 시나리오 1: EC2 → S3 접근
```
기존 방식 (위험):
1. 개발자가 S3 접근용 IAM 사용자 생성
2. Access Key를 EC2 인스턴스에 저장
3. 애플리케이션이 하드코딩된 키로 S3 접근

문제점:
- 키가 EC2 인스턴스에 평문으로 저장
- 인스턴스 해킹 시 키 유출 위험
- 키 교체 시 모든 인스턴스 수동 업데이트

역할 방식 (안전):
1. S3 접근 권한을 가진 IAM 역할 생성
2. EC2 인스턴스 시작 시 역할 연결
3. AWS SDK가 자동으로 임시 자격 증명 획득

장점:
- 코드에 키 정보 전혀 없음
- 자격 증명 자동 갱신 (15분마다)
- 인스턴스별 다른 권한 부여 가능
```

#### 시나리오 2: Lambda → DynamoDB 접근
```
서버리스 환경의 특징:
- Lambda 함수는 상태를 저장하지 않음
- 실행 시마다 새로운 환경에서 시작
- 전통적인 키 저장 방식 불가능

역할 기반 해결:
1. DynamoDB 접근 권한을 가진 역할 생성
2. Lambda 함수 생성 시 역할 연결
3. 함수 실행 시 자동으로 임시 자격 증명 획득
4. 함수 종료 시 자격 증명 자동 소멸

실제 코드 예시:
```python
import boto3

# 역할 기반 자동 인증 ✅
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('users')

def lambda_handler(event, context):
    # 별도 인증 코드 없이 바로 사용 가능
    response = table.get_item(Key={'id': event['user_id']})
    return response['Item']
```

#### 시나리오 3: 교차 계정 접근
```
상황: A 회사가 B 회사의 AWS 리소스에 접근 필요
예시: 컨설팅 회사가 고객사 AWS 계정 관리

전통적 방식 (위험):
- 고객사가 컨설팅 회사에 IAM 사용자 생성
- Access Key를 이메일로 전송
- 컨설팅 완료 후 수동으로 사용자 삭제

역할 방식 (안전):
1. 고객사가 컨설팅용 IAM 역할 생성
2. 컨설팅 회사 AWS 계정을 신뢰 관계에 추가
3. 컨설팅 회사 직원이 역할 전환으로 접근
4. 작업 완료 후 역할만 삭제하면 접근 차단

보안 강화 옵션:
- External ID로 추가 보안 계층
- 시간 제한 조건 (업무 시간만 접근)
- MFA 필수 조건
- IP 주소 제한
```

---

## 📋 IAM 정책 (Policy) (30분)

### 정책이란?
```
정의: 누가 무엇을 할 수 있는지 정의하는 JSON 문서
구조: 
- Effect: Allow 또는 Deny
- Action: 허용/거부할 작업
- Resource: 대상 리소스
- Condition: 추가 조건 (선택사항)
```

### 정책 예시
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

### 정책 유형
```
1. AWS 관리형 정책:
   - AWS에서 미리 만든 정책
   - 일반적인 사용 사례 커버
   - 자동 업데이트
   - 예: ReadOnlyAccess, PowerUserAccess

2. 고객 관리형 정책:
   - 사용자가 직접 생성
   - 특정 요구사항에 맞춤
   - 버전 관리 가능
   - 재사용 가능

3. 인라인 정책:
   - 특정 사용자/그룹/역할에만 직접 연결
   - 일회성 정책
   - 재사용 불가
   - 관리 복잡성 증가
```

---

## 🔗 IAM 구성 요소 관계도 (15분)

### 전체 구조
```
AWS 계정 (Root)
├── IAM 사용자들
│   ├── 김개발 → 개발자그룹 → 개발자정책
│   ├── 박운영 → 운영자그룹 → 운영자정책
│   └── 이분석 → 분석가그룹 → 분석가정책
│
├── IAM 그룹들
│   ├── 개발자그룹 → [개발자정책, 공통정책]
│   ├── 운영자그룹 → [운영자정책, 공통정책]
│   └── 분석가그룹 → [분석가정책, 공통정책]
│
├── IAM 역할들
│   ├── EC2-S3-Role → S3접근정책
│   ├── Lambda-DynamoDB-Role → DynamoDB접근정책
│   └── CrossAccount-Role → 교차계정정책
│
└── IAM 정책들
    ├── AWS 관리형 정책 (ReadOnlyAccess 등)
    ├── 고객 관리형 정책 (회사 맞춤형)
    └── 인라인 정책 (특수 목적)
```

### 권한 상속 및 결합
```
사용자 권한 = 개별 정책 + 그룹 정책들

예시: 김개발 사용자
├── 개인 정책: 특정 S3 버킷 접근
├── 개발자그룹 정책: EC2 관리 권한
├── 전체직원그룹 정책: 기본 조회 권한
└── 최종 권한: 위 모든 정책의 합집합
```

---

## 🔧 실습 준비 (15분)

### 실습 환경 확인
```
1. AWS 콘솔 로그인 확인
2. 현재 루트 계정으로 로그인 상태 확인
3. IAM 서비스 접속 (Services → IAM)
4. IAM 대시보드 확인
```

### IAM 대시보드 둘러보기
```
좌측 메뉴:
├── Users (사용자 관리)
├── Groups (그룹 관리)
├── Roles (역할 관리)
├── Policies (정책 관리)
├── Identity providers (외부 인증)
└── Account settings (계정 설정)

보안 상태 확인:
- Security recommendations
- 루트 계정 MFA 설정 여부
- IAM 사용자 생성 여부
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### IAM 구성 요소 특징 (필수 암기)
```
사용자 (User):
- 영구적 자격 증명 (Access Key ID + Secret Access Key)
- 최대 2개의 액세스 키 보유 가능
- 콘솔 액세스와 프로그래밍 액세스 분리 가능

그룹 (Group):
- 사용자만 포함 가능 (그룹 안에 그룹 불가)
- 정책을 그룹에 연결하여 권한 관리
- 사용자는 여러 그룹에 속할 수 있음

역할 (Role):
- 임시 보안 자격 증명 (STS Token)
- AssumeRole API를 통한 권한 위임
- EC2, Lambda 등 AWS 서비스에서 주로 사용

정책 (Policy):
- JSON 형태의 권한 정의 문서
- Effect, Action, Resource, Condition 요소
- AWS 관리형 vs 고객 관리형 vs 인라인 정책
```

#### 보안 모범 사례 (시험 빈출)
1. **루트 사용자 보호**
   - MFA 활성화 필수
   - 일상적 사용 금지
   - 액세스 키 생성 금지

2. **최소 권한 원칙**
   - 필요한 최소한의 권한만 부여
   - 정기적 권한 검토 및 정리
   - 임시 권한은 역할 사용

3. **자격 증명 관리**
   - 강력한 비밀번호 정책
   - 정기적 액세스 키 순환
   - 하드코딩된 자격 증명 금지

### 🔍 시험 문제 유형 예시

**문제**: 개발팀에서 EC2 인스턴스가 S3 버킷에 접근해야 합니다. 가장 안전한 방법은?

A) EC2 인스턴스에 IAM 사용자의 액세스 키를 저장
B) EC2 인스턴스에 IAM 역할을 연결
C) S3 버킷을 퍼블릭으로 설정
D) EC2 보안 그룹에서 S3 접근 허용

**정답**: B) EC2 인스턴스에 IAM 역할을 연결
**해설**: 역할을 사용하면 임시 자격 증명으로 안전하게 접근 가능

### 📊 시험 대비 체크리스트
- [ ] IAM 4대 구성 요소 특징 암기
- [ ] 루트 사용자 vs IAM 사용자 차이점 이해
- [ ] 역할과 사용자의 사용 시나리오 구분
- [ ] 정책 JSON 구조 (Effect, Action, Resource) 이해
- [ ] AWS 관리형 정책 vs 고객 관리형 정책 차이점
- [ ] IAM 보안 모범 사례 숙지
- [ ] MFA, 액세스 키 순환 등 보안 기능 이해

---

## 📝 핵심 정리

### IAM 4대 구성 요소
1. **사용자 (User)**: 개별 개체의 신원
2. **그룹 (Group)**: 사용자들의 집합
3. **역할 (Role)**: 임시 권한 위임
4. **정책 (Policy)**: 권한 규칙 정의

### IAM 설계 원칙
- **최소 권한**: 필요한 최소한의 권한만 부여
- **역할 기반**: 업무 역할에 따른 권한 그룹화
- **정기 검토**: 권한의 정기적 점검 및 정리
- **MFA 적용**: 중요 계정에 다중 인증 설정

### 보안 모범 사례
- 루트 계정 일상 사용 금지
- 개별 IAM 사용자 계정 생성
- 강력한 비밀번호 정책 적용
- 정기적 액세스 키 순환

---

## 🤔 토론 주제

1. **회사에서 IAM을 어떻게 설계할까?**
   - 부서별 권한 구조
   - 임시직/인턴 권한 관리

2. **역할과 사용자 중 언제 무엇을 사용할까?**
   - 각각의 장단점과 적용 시나리오

---

## 📚 다음 시간 예고

**IAM 사용자 및 그룹 관리 실습**
- IAM 사용자 생성 및 권한 설정
- 그룹 생성 및 사용자 할당
- MFA(다중 인증) 설정
- 프로그래밍 방식 액세스 설정

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. IAM에서 그룹 안에 다른 그룹을 포함할 수 있나요?
2. EC2 인스턴스가 S3에 접근할 때 사용자와 역할 중 어느 것이 더 안전한가요?
3. 루트 사용자에게 반드시 설정해야 하는 보안 기능은?

### 오늘의 학습 목표 달성도
- [ ] IAM 4대 구성 요소 개념 이해
- [ ] 회사 출입카드 시스템 비유로 IAM 구조 파악
- [ ] 루트 사용자와 IAM 사용자 차이점 습득
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 📚 학술 자료 및 연구 논문
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://csrc.nist.gov/publications/detail/sp/800-162/final) - 속성 기반 접근 제어 가이드
- [NIST SP 800-63: Digital Identity Guidelines](https://csrc.nist.gov/publications/detail/sp/800-63/3/final) - 디지털 신원 인증 가이드라인
- [IEEE Access Control Models and Technologies](https://ieeexplore.ieee.org/document/8675906) - 접근 제어 모델 연구
- [ACM Computing Surveys - Access Control](https://dl.acm.org/doi/10.1145/3236009) - 접근 제어 종합 조사
- [RBAC 표준 (ANSI INCITS 359-2004)](https://profsandhu.com/journals/tissec/TISSEC-02-01-11.pdf) - 역할 기반 접근 제어 표준
- [Zero Trust Architecture - NIST SP 800-207](https://csrc.nist.gov/publications/detail/sp/800-207/final) - 제로 트러스트 아키텍처

### 🏢 AWS 공식 문서
- [AWS IAM 사용자 가이드](https://docs.aws.amazon.com/iam/) - IAM 완전 가이드
- [IAM 사용자 관리](https://docs.aws.amazon.com/iam/latest/userguide/id_users.html) - 사용자 생성 및 관리
- [IAM 그룹 관리](https://docs.aws.amazon.com/iam/latest/userguide/id_groups.html) - 그룹 생성 및 관리
- [IAM 역할 가이드](https://docs.aws.amazon.com/iam/latest/userguide/id_roles.html) - 역할 생성 및 사용
- [IAM 정책 및 권한](https://docs.aws.amazon.com/iam/latest/userguide/access_policies.html) - 정책 작성 가이드
- [IAM 모범 사례](https://docs.aws.amazon.com/iam/latest/userguide/best-practices.html) - 보안 모범 사례
- [AWS 보안 모범 사례](https://aws.amazon.com/architecture/security-identity-compliance/) - 전체 보안 가이드

### 📝 SAA-C03 시험 자료
- [AWS Certified Solutions Architect Associate 시험 가이드](https://aws.amazon.com/certification/certified-solutions-architect-associate/) - 공식 시험 가이드
- [AWS IAM 시험 준비](https://aws.amazon.com/training/classroom/exam-readiness-aws-certified-solutions-architect-associate/) - 시험 준비 과정
- [AWS 보안 백서](https://docs.aws.amazon.com/whitepapers/latest/aws-security-best-practices/) - 보안 모범 사례 백서
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/) - 보안 설계 원칙

### 🔒 보안 표준 및 규정 준수
- [ISO/IEC 27001:2013](https://www.iso.org/isoiec-27001-information-security.html) - 정보보안 관리 시스템
- [SOC 2 Type II](https://aws.amazon.com/compliance/soc/) - 서비스 조직 통제 보고서
- [PCI DSS](https://aws.amazon.com/compliance/pci-dss-level-1-faqs/) - 결제카드 산업 데이터 보안 표준
- [GDPR 준수 가이드](https://aws.amazon.com/compliance/gdpr-center/) - 개인정보보호 규정

---

## 🏠 과제 (선택사항)

### 개념 정리 과제
1. **IAM 구성 요소 비교표** 작성 (사용자 vs 그룹 vs 역할 vs 정책)
2. **우리 회사/팀의 IAM 설계안** 작성 (조직도 기반)
3. **보안 사고 시나리오 분석** - IAM 설정 오류로 인한 보안 사고 사례 조사

### 실습 준비
- AWS 계정의 IAM 대시보드 탐색
- 현재 보안 권장사항 확인
- 다음 시간 실습을 위한 환경 점검

---

> 💡 **오늘의 핵심**: IAM은 AWS 보안의 핵심입니다. 회사의 출입카드 시스템처럼 누가 어떤 리소스에 접근할 수 있는지를 체계적으로 관리하는 서비스입니다. 올바른 IAM 설계가 AWS 보안의 첫걸음입니다!

> 🎯 **SAA 시험 TIP**: IAM 구성 요소의 특징과 사용 시나리오를 명확히 구분하여 암기하세요. 특히 '언제 역할을 사용하고 언제 사용자를 사용하는가'는 시험에서 자주 출제됩니다!
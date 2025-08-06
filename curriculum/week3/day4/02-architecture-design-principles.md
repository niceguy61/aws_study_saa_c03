# 🏗️ Day 4-2: 아키텍처 설계 원칙

## 📚 학습 목표
- 클라우드 네이티브 아키텍처 설계 원칙 완전 이해
- 확장 가능하고 유지보수 가능한 아키텍처 설계 방법 습득
- 마이크로서비스 vs 모놀리식 아키텍처 선택 기준 학습
- **SAA-C03 시험 관련**: 아키텍처 설계 의사결정 근거 및 트레이드오프 분석

---

## 🎯 클라우드 아키텍처 설계 원칙

![Design Principles](images/design-principles.svg)

### 1. 단일 장애점 제거 (Eliminate Single Points of Failure)

```mermaid
graph TB
    subgraph "❌ 단일 장애점 존재"
        A1[사용자] --> B1[단일 로드밸런서]
        B1 --> C1[단일 웹서버]
        C1 --> D1[단일 데이터베이스]
        B1 --> E1[❌ 장애 시 전체 서비스 중단]
    end
    
    subgraph "✅ 단일 장애점 제거"
        A2[사용자] --> B2[ALB Multi-AZ]
        B2 --> C2[Auto Scaling Group]
        C2 --> D2[EC2 인스턴스들]
        D2 --> E2[RDS Multi-AZ]
        E2 --> F2[✅ 고가용성 달성]
    end
```

#### 실제 구현 전략
**강사 설명 포인트:**
```
Netflix의 SPOF 제거 사례:

1. 데이터베이스 계층:
   - Master-Slave → Multi-Master 구조
   - 샤딩을 통한 부하 분산
   - 자동 페일오버 메커니즘

2. 애플리케이션 계층:
   - 상태 비저장(Stateless) 설계
   - 세션 데이터 외부 저장 (Redis)
   - 서비스 간 느슨한 결합

3. 인프라 계층:
   - Multi-AZ 배포
   - Auto Scaling으로 자동 복구
   - Circuit Breaker 패턴 적용

결과: 99.99% 가용성 달성
```

### 2. 확장성 설계 (Design for Scalability)

#### 수직 확장 vs 수평 확장
```mermaid
graph LR
    subgraph "수직 확장 (Scale Up)"
        A1[t3.micro] --> A2[t3.small]
        A2 --> A3[t3.medium]
        A3 --> A4[t3.large]
        A4 --> A5[❌ 한계점 존재]
    end
    
    subgraph "수평 확장 (Scale Out)"
        B1[t3.micro] --> B2[t3.micro + t3.micro]
        B2 --> B3[+ t3.micro]
        B3 --> B4[+ t3.micro]
        B4 --> B5[✅ 무제한 확장]
    end
```

#### 확장성 패턴
**강사 설명 포인트:**
```
확장성 설계 패턴:

1. 상태 비저장 설계:
   - 세션 데이터를 외부 저장소에 보관
   - 인스턴스 간 데이터 공유 최소화
   - 로드 밸런서를 통한 트래픽 분산

2. 데이터베이스 확장:
   - 읽기 복제본으로 읽기 부하 분산
   - 샤딩으로 쓰기 부하 분산
   - 캐싱으로 데이터베이스 부하 감소

3. 비동기 처리:
   - 메시지 큐를 통한 작업 분리
   - 이벤트 기반 아키텍처
   - 배치 처리와 실시간 처리 분리

AWS 서비스 활용:
- Auto Scaling: 자동 확장/축소
- SQS/SNS: 비동기 메시징
- ElastiCache: 캐싱 계층
- RDS 읽기 복제본: 읽기 확장
```

### 3. 느슨한 결합 (Loose Coupling)

```mermaid
graph TB
    subgraph "❌ 강한 결합"
        A1[Frontend] --> A2[Backend API]
        A2 --> A3[Database]
        A2 --> A4[Payment Service]
        A2 --> A5[Email Service]
        A6[하나 실패 시 전체 영향]
    end
    
    subgraph "✅ 느슨한 결합"
        B1[Frontend] --> B2[API Gateway]
        B2 --> B3[User Service]
        B2 --> B4[Order Service]
        B2 --> B5[Payment Service]
        B3 --> B6[SQS/SNS]
        B4 --> B6
        B5 --> B6
        B6 --> B7[독립적 확장 가능]
    end
```

#### 마이크로서비스 아키텍처
**강사 설명 포인트:**
```
Uber의 마이크로서비스 전환 사례:

1. 모놀리식 → 마이크로서비스 (2014-2016):
   - 단일 애플리케이션 → 2000+ 마이크로서비스
   - 개발팀 확장: 100명 → 2000명
   - 배포 주기: 주 1회 → 일 1000회

2. 서비스 분리 기준:
   - 비즈니스 도메인별 분리
   - 데이터 소유권 명확화
   - 독립적 배포 가능

3. 통신 방식:
   - 동기: REST API, GraphQL
   - 비동기: Apache Kafka, RabbitMQ
   - 서비스 메시: Istio, Linkerd

장점:
- 독립적 개발 및 배포
- 기술 스택 다양성
- 장애 격리

단점:
- 복잡성 증가
- 네트워크 지연시간
- 분산 시스템 문제
```

### 4. 보안 우선 설계 (Security by Design)

#### 심층 방어 전략
```mermaid
graph TB
    A[인터넷] --> B[WAF/Shield]
    B --> C[CloudFront]
    C --> D[ALB]
    D --> E[VPC]
    E --> F[Private Subnet]
    F --> G[Security Groups]
    G --> H[EC2 Instances]
    H --> I[IAM Roles]
    I --> J[Encrypted Storage]
    
    K[각 계층별 보안 통제] --> L[Zero Trust 원칙]
```

**강사 설명 포인트:**
```
보안 설계 원칙:

1. 최소 권한 원칙:
   - IAM 정책 최소화
   - 임시 자격 증명 사용
   - 정기적 권한 검토

2. 데이터 보호:
   - 전송 중 암호화 (TLS)
   - 저장 시 암호화 (KMS)
   - 키 순환 정책

3. 네트워크 보안:
   - VPC 격리
   - Security Groups 최소화
   - NACLs 추가 보안

4. 모니터링 및 감사:
   - CloudTrail 로깅
   - GuardDuty 위협 탐지
   - Config 규정 준수
```

---

## 🏗️ 아키텍처 패턴별 설계 가이드

![Architecture Patterns](images/architecture-patterns.svg)

### 1. 3-Tier 아키텍처

```mermaid
graph TB
    subgraph "Presentation Tier"
        A[CloudFront] --> B[ALB]
        B --> C[Web Servers]
    end
    
    subgraph "Application Tier"
        C --> D[App Servers]
        D --> E[API Gateway]
        E --> F[Lambda Functions]
    end
    
    subgraph "Data Tier"
        F --> G[RDS]
        F --> H[DynamoDB]
        F --> I[S3]
    end
```

#### 적용 시나리오
**강사 설명 포인트:**
```
전통적인 웹 애플리케이션:
- 전자상거래 사이트
- 기업 포털
- CMS 시스템

장점:
- 명확한 계층 분리
- 이해하기 쉬운 구조
- 검증된 패턴

단점:
- 확장성 제한
- 계층 간 의존성
- 단일 장애점 가능성

AWS 구현:
- Presentation: CloudFront + S3
- Application: EC2 + Auto Scaling
- Data: RDS + ElastiCache
```

### 2. 마이크로서비스 아키텍처

```mermaid
graph TB
    A[API Gateway] --> B[User Service]
    A --> C[Order Service]
    A --> D[Payment Service]
    A --> E[Inventory Service]
    
    B --> F[User DB]
    C --> G[Order DB]
    D --> H[Payment DB]
    E --> I[Inventory DB]
    
    J[Event Bus] --> B
    J --> C
    J --> D
    J --> E
```

#### 설계 고려사항
**강사 설명 포인트:**
```
마이크로서비스 설계 원칙:

1. 서비스 경계 정의:
   - Domain-Driven Design (DDD)
   - 비즈니스 기능별 분리
   - 데이터 소유권 명확화

2. 통신 패턴:
   - 동기: API Gateway + REST
   - 비동기: SQS/SNS + EventBridge
   - 서비스 메시: App Mesh

3. 데이터 관리:
   - Database per Service
   - Event Sourcing
   - CQRS 패턴

4. 운영 고려사항:
   - 서비스 디스커버리
   - 분산 추적 (X-Ray)
   - 중앙 집중식 로깅

AWS 서비스 매핑:
- 컨테이너: ECS/EKS
- 서버리스: Lambda
- 메시징: SQS/SNS
- 모니터링: CloudWatch/X-Ray
```

### 3. 서버리스 아키텍처

```mermaid
graph TB
    A[CloudFront] --> B[S3 Static Website]
    B --> C[API Gateway]
    C --> D[Lambda Functions]
    D --> E[DynamoDB]
    D --> F[S3]
    
    G[EventBridge] --> D
    H[SQS] --> D
    I[SNS] --> D
```

#### 서버리스 설계 패턴
**강사 설명 포인트:**
```
서버리스 아키텍처 패턴:

1. 이벤트 기반 처리:
   - S3 이벤트 → Lambda 트리거
   - DynamoDB Streams → 데이터 동기화
   - CloudWatch Events → 스케줄링

2. API 중심 설계:
   - API Gateway + Lambda
   - REST/GraphQL API
   - 인증/권한 부여 통합

3. 데이터 처리 파이프라인:
   - Kinesis → Lambda → S3
   - SQS → Lambda → DynamoDB
   - Step Functions 워크플로우

장점:
- 자동 확장
- 사용량 기반 과금
- 운영 부담 최소화

단점:
- 콜드 스타트 지연
- 실행 시간 제한
- 벤더 종속성

적용 사례:
- 이미지 처리 서비스
- 실시간 데이터 분석
- IoT 데이터 수집
```

---

## 🎯 아키텍처 의사결정 프레임워크

### 1. 요구사항 분석 매트릭스

```mermaid
graph TB
    A[비즈니스 요구사항] --> B[기능 요구사항]
    A --> C[비기능 요구사항]
    
    B --> B1[사용자 스토리]
    B --> B2[비즈니스 로직]
    B --> B3[데이터 모델]
    
    C --> C1[성능]
    C --> C2[확장성]
    C --> C3[가용성]
    C --> C4[보안]
    C --> C5[비용]
```

#### 요구사항별 아키텍처 선택
**강사 설명 포인트:**
```
아키텍처 선택 기준:

1. 트래픽 패턴:
   - 예측 가능 → 전통적 3-Tier
   - 급변하는 트래픽 → 서버리스
   - 대용량 처리 → 마이크로서비스

2. 팀 구조:
   - 소규모 팀 → 모놀리식/서버리스
   - 대규모 팀 → 마이크로서비스
   - 다양한 기술 스택 → 마이크로서비스

3. 비용 고려사항:
   - 예산 제한 → 서버리스
   - 예측 가능한 비용 → Reserved Instance
   - 최적화 우선 → 하이브리드

4. 규정 준수:
   - 엄격한 보안 → 전용 인프라
   - 데이터 주권 → 특정 리전
   - 감사 요구사항 → 로깅 강화
```

### 2. 아키텍처 결정 기록 (ADR)

#### ADR 템플릿
```
제목: [결정 번호] [간단한 제목]

상태: [제안됨 | 승인됨 | 폐기됨 | 대체됨]

컨텍스트:
- 현재 상황 설명
- 해결해야 할 문제
- 제약 조건

결정:
- 선택한 옵션
- 선택 이유

결과:
- 긍정적 결과
- 부정적 결과
- 위험 요소

대안:
- 고려했던 다른 옵션들
- 각 옵션의 장단점
```

#### 실제 ADR 예시
**강사 설명 포인트:**
```
ADR 예시: 데이터베이스 선택

제목: ADR-001 사용자 데이터 저장을 위한 데이터베이스 선택

상태: 승인됨

컨텍스트:
- 사용자 프로필, 주문 내역 저장 필요
- 일일 활성 사용자 10만명 예상
- 강한 일관성 필요
- 복잡한 쿼리 요구사항

결정: Amazon RDS (PostgreSQL) 선택

이유:
- ACID 트랜잭션 지원
- 복잡한 조인 쿼리 가능
- 기존 팀의 SQL 경험 활용
- 관리형 서비스로 운영 부담 감소

결과:
긍정적:
- 빠른 개발 가능
- 데이터 일관성 보장
- 백업/복구 자동화

부정적:
- NoSQL 대비 확장성 제한
- 상대적으로 높은 비용

대안:
- DynamoDB: 확장성 우수하지만 쿼리 제한
- MongoDB: 유연하지만 관리 복잡성
- Aurora: 성능 우수하지만 비용 높음
```

---

## 🎯 SAA-C03 시험 빈출 패턴 및 Best Practices

![Exam Patterns](images/exam-patterns.svg)

### 핵심 설계 원칙 (시험 빈출)
```
클라우드 아키텍처 설계 원칙:
1. 단일 장애점 제거 (SPOF Elimination)
2. 확장성 설계 (Design for Scalability)
3. 느슨한 결합 (Loose Coupling)
4. 보안 우선 설계 (Security by Design)
5. 자동화 우선 (Automation First)
6. 실패 대비 설계 (Design for Failure)

아키텍처 패턴 선택:
- 3-Tier: 전통적 웹 애플리케이션
- 마이크로서비스: 복잡한 비즈니스 로직
- 서버리스: 이벤트 기반 처리
- 하이브리드: 기존 시스템 통합
```

### 시험 문제 예시 및 해설

#### 문제 1: 확장성 설계
**문제**: 회사에서 급격한 트래픽 증가에 대응할 수 있는 웹 애플리케이션을 설계해야 합니다. 가장 적절한 설계 원칙은?

A) 수직 확장을 통한 성능 향상
B) 상태 저장 설계로 세션 관리
C) 수평 확장과 상태 비저장 설계
D) 단일 AZ 배포로 지연시간 최소화

**정답**: C) 수평 확장과 상태 비저장 설계

**해설**: 
- 급격한 트래픽 증가에는 Auto Scaling을 통한 수평 확장이 필요
- 수평 확장을 위해서는 상태 비저장(Stateless) 설계가 필수
- 세션 데이터는 ElastiCache나 DynamoDB 등 외부 저장소 활용
- A는 확장성 제한, B는 수평 확장 방해, D는 가용성 문제

#### 문제 2: 고가용성 설계
**문제**: 99.99% 가용성이 필요한 웹 애플리케이션의 데이터베이스 계층 설계 시 가장 적절한 방법은?

A) 단일 AZ에 RDS 배포
B) Multi-AZ RDS 배포
C) 단일 AZ에 EC2 기반 데이터베이스
D) 읽기 복제본만 사용

**정답**: B) Multi-AZ RDS 배포

**해설**:
- 99.99% 가용성은 연간 52분 이하의 다운타임을 의미
- Multi-AZ 배포는 자동 페일오버로 고가용성 제공
- 하드웨어 장애, AZ 장애 시 자동 복구
- A, C는 단일 장애점, D는 읽기 전용으로 쓰기 가용성 미보장

#### 문제 3: 비용 최적화
**문제**: 예측 가능한 워크로드를 실행하는 EC2 인스턴스의 비용을 최적화하는 가장 효과적인 방법은?

A) Spot Instances 사용
B) Reserved Instances 구매
C) 더 큰 인스턴스 타입 사용
D) On-Demand Instances 유지

**정답**: B) Reserved Instances 구매

**해설**:
- 예측 가능한 워크로드는 Reserved Instances의 이상적 사용 사례
- 1년 또는 3년 약정으로 최대 75% 비용 절감 가능
- A는 중단 가능한 워크로드에 적합
- C는 비용 증가, D는 최적화 없음

### 아키텍처 결정 매트릭스

#### 워크로드 특성별 아키텍처 선택
```
트래픽 패턴:
• 예측 가능 + 안정적 → 3-Tier + Reserved Instances
• 급변하는 트래픽 → 서버리스 + Auto Scaling
• 대용량 처리 → 마이크로서비스 + 컨테이너

팀 구조:
• 소규모 팀 (< 10명) → 모놀리식 또는 서버리스
• 중규모 팀 (10-50명) → 모듈형 모놀리식
• 대규모 팀 (> 50명) → 마이크로서비스

비용 고려사항:
• 예산 제한 → 서버리스 우선
• 예측 가능한 비용 → Reserved Instances
• 최적화 우선 → 하이브리드 접근

규정 준수:
• 엄격한 보안 → 전용 인프라 (Dedicated Hosts)
• 데이터 주권 → 특정 리전 제한
• 감사 요구사항 → 로깅 및 모니터링 강화
```

### 실제 기업 사례 분석

#### 사례 1: Netflix - 마이크로서비스 전환
```
전환 배경:
- 모놀리식 아키텍처의 확장성 한계
- 개발팀 규모 확장 (100명 → 2000명)
- 글로벌 서비스 확장 필요

아키텍처 변화:
Before: 단일 애플리케이션
After: 2000+ 마이크로서비스

핵심 기술:
• 컨테이너: Docker + Kubernetes
• 서비스 메시: Istio
• 메시징: Apache Kafka
• 모니터링: 자체 개발 도구

결과:
✅ 배포 주기: 주 1회 → 일 1000회
✅ 개발 속도 300% 향상
✅ 99.99% 가용성 달성
❌ 복잡성 증가로 운영 비용 상승
```

#### 사례 2: Airbnb - 비용 최적화
```
최적화 목표:
- 연간 AWS 비용 30% 절감
- 성능 저하 없이 효율성 향상

주요 전략:
1. Reserved Instances 활용 (40% 절감)
2. Spot Instances로 배치 작업 (80% 절감)
3. 데이터 전송 최적화 (20% 절감)
4. 자동화된 리소스 관리

구현 방법:
• 사용하지 않는 리소스 자동 탐지
• 개발 환경 스케줄링 (업무 시간만 운영)
• 실시간 비용 모니터링 및 알림

결과:
✅ 연간 $30M 비용 절감
✅ 절감된 비용을 신규 기능 개발에 투자
✅ 엔지니어링 팀의 비용 의식 향상
```

#### 사례 3: Capital One - 클라우드 보안
```
보안 전략:
- 클라우드 우선 보안 정책
- Zero Trust 아키텍처 구현
- 자동화된 보안 대응

핵심 구현:
• 모든 접근을 검증하는 Zero Trust
• 최소 권한 원칙 엄격 적용
• 실시간 위협 탐지 및 자동 대응
• 보안 정책 위반 시 자동 차단

AWS 서비스 활용:
• IAM: 세밀한 권한 관리
• GuardDuty: 위협 탐지
• Config: 규정 준수 모니터링
• CloudTrail: 모든 API 호출 로깅

결과:
✅ 온프레미스 대비 50% 보안 사고 감소
✅ 자동화로 대응 시간 90% 단축
❌ 2019년 데이터 유출 사고로 보안 강화 필요성 재확인
```

### 아키텍처 안티패턴 (피해야 할 설계)

#### 안티패턴 1: 분산 모놀리식 (Distributed Monolith)
```
문제점:
❌ 마이크로서비스처럼 보이지만 강하게 결합
❌ 하나의 서비스 변경이 다른 서비스에 영향
❌ 배포 시 전체 시스템 중단 필요

해결방안:
✅ 서비스 간 느슨한 결합 설계
✅ 비동기 메시징 활용
✅ 독립적 배포 가능한 구조
```

#### 안티패턴 2: 데이터베이스 공유
```
문제점:
❌ 여러 서비스가 하나의 데이터베이스 공유
❌ 스키마 변경 시 모든 서비스 영향
❌ 확장성 및 성능 병목

해결방안:
✅ Database per Service 패턴
✅ API를 통한 데이터 접근
✅ 이벤트 소싱 활용
```

#### 안티패턴 3: 동기식 체인 호출
```
문제점:
❌ 서비스 A → B → C → D 순차 호출
❌ 하나의 서비스 장애가 전체 영향
❌ 지연시간 누적으로 성능 저하

해결방안:
✅ 비동기 메시징 활용
✅ 이벤트 기반 아키텍처
✅ Circuit Breaker 패턴 적용
```

---

## 💡 실무 적용 가이드

### 아키텍처 설계 체크리스트
1. **요구사항 분석**
   - [ ] 기능 요구사항 명확화
   - [ ] 비기능 요구사항 정의 (성능, 가용성, 보안)
   - [ ] 제약 조건 식별 (예산, 기술, 규정)
   - [ ] 확장성 요구사항 분석

2. **아키텍처 선택**
   - [ ] 트래픽 패턴 분석
   - [ ] 팀 역량 및 구조 고려
   - [ ] 비용 예산 검토
   - [ ] 기술 스택 호환성 확인

3. **설계 검증**
   - [ ] 확장성 테스트 계획
   - [ ] 장애 시나리오 검토
   - [ ] 보안 위험 평가
   - [ ] 성능 벤치마크 설정

4. **운영 고려사항**
   - [ ] 모니터링 및 로깅 전략
   - [ ] 배포 및 롤백 계획
   - [ ] 재해 복구 전략
   - [ ] 비용 모니터링 설정

### 일반적인 설계 실수와 해결방안
```
실수 1: 과도한 엔지니어링
문제: 필요 이상의 복잡한 설계
해결: YAGNI (You Aren't Gonna Need It) 원칙 적용

실수 2: 확장성 무시
문제: 초기 규모에만 맞춘 설계
해결: 확장 가능한 아키텍처 패턴 적용

실수 3: 보안 후순위
문제: 기능 구현 후 보안 고려
해결: Security by Design 원칙 적용

실수 4: 모니터링 부족
문제: 운영 관점 미고려
해결: 관찰 가능성(Observability) 설계
```

---

## 🔗 AWS 공식 문서 참고 자료

### 아키텍처 설계 가이드
- [AWS 아키텍처 센터](https://aws.amazon.com/architecture/)
- [Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [클라우드 설계 패턴](https://aws.amazon.com/architecture/reference-architecture-diagrams/)

### 서비스별 아키텍처 가이드
- [마이크로서비스 아키텍처](https://aws.amazon.com/microservices/)
- [서버리스 아키텍처](https://aws.amazon.com/serverless/)
- [컨테이너 아키텍처](https://aws.amazon.com/containers/)

### 시험 준비 자료
- [SAA-C03 시험 가이드](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf)
- [AWS 아키텍처 모범 사례](https://aws.amazon.com/architecture/reference-architecture-diagrams/)
- [AWS 설계 원칙 백서](https://docs.aws.amazon.com/wellarchitected/latest/framework/design-principles.html)
# 📚 Day 5-1: 전체 도메인 통합 복습 (1부)

## 📚 학습 목표
- SAA-C03 시험 4개 도메인의 통합적 이해 및 정리
- 도메인 간 연관성 및 상호 의존성 파악
- 실제 시험 문제 유형별 접근 전략 습득
- **SAA-C03 시험 관련**: 전체 도메인 통합 사고력 및 문제 해결 능력 개발

---

## 🎯 SAA-C03 시험 도메인 개요

### 시험 구성 및 가중치
```mermaid
pie title SAA-C03 도메인별 가중치
    "보안 아키텍처 설계" : 30
    "복원력 있는 아키텍처 설계" : 26
    "고성능 아키텍처 설계" : 24
    "비용 최적화 아키텍처 설계" : 20
```

### 도메인 간 상호 관계
```mermaid
graph TB
    A[보안 아키텍처 30%] --> E[통합 아키텍처 설계]
    B[복원력 아키텍처 26%] --> E
    C[고성능 아키텍처 24%] --> E
    D[비용 최적화 20%] --> E
    
    A --> A1[IAM, VPC, 암호화]
    B --> B1[Multi-AZ, Auto Scaling, 백업]
    C --> C1[인스턴스 최적화, 캐싱, CDN]
    D --> D1[Right Sizing, 구매 옵션, 모니터링]
    
    E --> F[Well-Architected Framework]
```

---

## 🔒 도메인 1: 보안 아키텍처 설계 (30%)

### 핵심 개념 총정리

#### 1.1 AWS 리소스에 대한 보안 액세스 설계
**핵심 서비스 및 개념:**
```
IAM (Identity and Access Management):
✅ 사용자, 그룹, 역할, 정책의 4대 구성 요소
✅ 최소 권한 원칙 (Principle of Least Privilege)
✅ 임시 자격 증명 (STS) 활용
✅ MFA (Multi-Factor Authentication) 필수 적용
✅ 역할 기반 액세스 제어 (RBAC)

다중 계정 전략:
✅ AWS Organizations: 중앙 집중식 계정 관리
✅ SCP (Service Control Policies): 계정별 권한 제한
✅ Control Tower: 랜딩 존 자동 설정
✅ 계정 분리 전략: 환경별, 팀별, 프로젝트별

페더레이션 및 SSO:
✅ SAML 2.0 기반 페더레이션
✅ AWS SSO (Identity Center): 중앙 집중식 액세스
✅ Active Directory 통합
✅ 외부 IdP (Identity Provider) 연동
```

#### 1.2 안전한 워크로드 및 애플리케이션 설계
**네트워크 보안:**
```mermaid
graph TB
    subgraph "인터넷"
        A[사용자]
    end
    
    subgraph "AWS 클라우드"
        B[CloudFront + WAF]
        C[Internet Gateway]
        
        subgraph "VPC"
            D[Public Subnet]
            E[Private Subnet]
            F[Database Subnet]
            
            D --> G[ALB]
            E --> H[EC2 Instances]
            F --> I[RDS]
            
            J[NAT Gateway]
            K[VPC Endpoints]
        end
    end
    
    A --> B
    B --> C
    C --> D
    G --> H
    H --> I
    E --> J
    E --> K
```

**보안 서비스 매핑:**
```
애플리케이션 보안:
✅ WAF: 웹 애플리케이션 방화벽 (SQL 인젝션, XSS 방지)
✅ Shield: DDoS 보호 (Standard/Advanced)
✅ GuardDuty: 위협 탐지 및 모니터링
✅ Inspector: 애플리케이션 취약점 평가
✅ Macie: 데이터 분류 및 보호

네트워크 보안:
✅ VPC: 논리적 네트워크 격리
✅ Security Groups: 인스턴스 레벨 방화벽 (Stateful)
✅ NACLs: 서브넷 레벨 방화벽 (Stateless)
✅ VPC Flow Logs: 네트워크 트래픽 모니터링
✅ PrivateLink: 안전한 서비스 간 통신
```

#### 1.3 적합한 데이터 보안 제어 결정
**데이터 암호화 전략:**
```
저장 데이터 암호화 (Encryption at Rest):
✅ S3: SSE-S3, SSE-KMS, SSE-C
✅ EBS: 볼륨 암호화 (KMS 키 사용)
✅ RDS: 데이터베이스 암호화
✅ DynamoDB: 테이블 암호화
✅ Redshift: 클러스터 암호화

전송 중 데이터 암호화 (Encryption in Transit):
✅ TLS/SSL: HTTPS, SSL/TLS 인증서
✅ VPN: Site-to-Site VPN, Client VPN
✅ Direct Connect: 전용 네트워크 연결
✅ Certificate Manager: SSL/TLS 인증서 관리

키 관리:
✅ KMS: 암호화 키 생성, 관리, 순환
✅ CloudHSM: 하드웨어 보안 모듈
✅ Parameter Store: 보안 파라미터 저장
✅ Secrets Manager: 자격 증명 자동 순환
```

### 시험 출제 패턴 및 핵심 포인트
**자주 출제되는 시나리오:**
1. **IAM 정책 설계**: 최소 권한 원칙 적용
2. **VPC 보안 설계**: 다층 보안 아키텍처
3. **데이터 암호화**: 저장/전송 중 암호화 선택
4. **규정 준수**: GDPR, HIPAA, PCI DSS 요구사항
5. **사고 대응**: 보안 이벤트 탐지 및 대응

**핵심 암기 사항:**
```
보안 모범 사례:
- 루트 계정 사용 금지 (MFA 설정 후 봉인)
- IAM 사용자보다 역할 우선 사용
- 정기적인 액세스 키 순환
- CloudTrail 로깅 필수 활성화
- 모든 데이터 암호화 (저장/전송)
- 네트워크 분할 및 최소 권한 네트워크 액세스
```

---

## 🏢 도메인 2: 복원력 있는 아키텍처 설계 (26%)

### 핵심 개념 총정리

#### 2.1 확장 가능하고 느슨하게 결합된 아키텍처 설계
**확장성 패턴:**
```mermaid
graph TB
    subgraph "수직 확장 (Scale Up)"
        A1[t3.micro] --> A2[t3.small]
        A2 --> A3[t3.medium]
        A3 --> A4[한계점 존재]
    end
    
    subgraph "수평 확장 (Scale Out)"
        B1[Auto Scaling Group]
        B2[Load Balancer]
        B3[Multiple Instances]
        B4[무제한 확장]
        
        B1 --> B2
        B2 --> B3
        B3 --> B4
    end
```

**느슨한 결합 아키텍처:**
```
메시징 서비스:
✅ SQS: 메시지 큐 서비스 (비동기 처리)
✅ SNS: 발행-구독 메시징 (팬아웃 패턴)
✅ EventBridge: 이벤트 기반 아키텍처
✅ Step Functions: 워크플로우 오케스트레이션

API 및 서비스 통합:
✅ API Gateway: API 관리 및 보안
✅ AppSync: GraphQL API 서비스
✅ Lambda: 서버리스 컴퓨팅
✅ ECS/EKS: 컨테이너 오케스트레이션

캐싱 전략:
✅ ElastiCache: 인메모리 캐싱 (Redis/Memcached)
✅ CloudFront: CDN 캐싱
✅ DAX: DynamoDB 가속기
✅ 애플리케이션 레벨 캐싱
```

#### 2.2 고가용성 및 내결함성 아키텍처 설계
**고가용성 설계 원칙:**
```
Multi-AZ 배포:
✅ EC2: 여러 AZ에 인스턴스 분산
✅ RDS: Multi-AZ 자동 페일오버
✅ ELB: 여러 AZ에 로드 밸런싱
✅ S3: 기본적으로 Multi-AZ 복제

자동 복구 메커니즘:
✅ Auto Scaling: 인스턴스 자동 교체
✅ ELB Health Check: 비정상 인스턴스 제외
✅ Route 53: DNS 페일오버
✅ Lambda: 자동 재시도 및 DLQ

백업 및 복원:
✅ AWS Backup: 중앙 집중식 백업 관리
✅ EBS Snapshots: 볼륨 백업
✅ RDS Automated Backup: 자동 백업
✅ S3 Cross-Region Replication: 리전 간 복제
```

**재해 복구 전략:**
```mermaid
graph LR
    A[RTO/RPO 요구사항] --> B{DR 전략 선택}
    
    B --> C[Backup & Restore]
    B --> D[Pilot Light]
    B --> E[Warm Standby]
    B --> F[Multi-Site Active/Active]
    
    C --> C1[RTO: 시간~일, RPO: 시간, 비용: 낮음]
    D --> D1[RTO: 10분~시간, RPO: 분, 비용: 중간]
    E --> E1[RTO: 분, RPO: 분, 비용: 높음]
    F --> F1[RTO: 실시간, RPO: 실시간, 비용: 매우 높음]
```

### 시험 출제 패턴 및 핵심 포인트
**자주 출제되는 시나리오:**
1. **Auto Scaling 설계**: 트래픽 변동 대응
2. **로드 밸런싱**: ALB vs NLB vs CLB 선택
3. **데이터베이스 가용성**: RDS Multi-AZ vs 읽기 복제본
4. **재해 복구**: RTO/RPO 요구사항별 DR 전략
5. **서비스 간 통신**: 동기 vs 비동기 통신

**핵심 암기 사항:**
```
고가용성 모범 사례:
- 단일 장애점(SPOF) 제거
- 여러 AZ에 리소스 분산
- 자동 복구 메커니즘 구현
- 정기적인 백업 및 복원 테스트
- 느슨한 결합 아키텍처 설계
- 상태 비저장(Stateless) 애플리케이션
```

---

## 📊 도메인별 연관성 분석

### 보안 + 복원력 통합 시나리오
**실제 시험 문제 유형:**
```
시나리오: 금융 서비스 회사에서 고가용성과 보안을 모두 만족하는 
웹 애플리케이션을 설계해야 합니다.

요구사항:
- 99.99% 가용성 목표
- PCI DSS 규정 준수
- 데이터 암호화 필수
- 자동 페일오버 지원

해결 방안:
1. Multi-AZ ALB + Auto Scaling Group
2. WAF + Shield Advanced (DDoS 보호)
3. RDS Multi-AZ + 암호화 활성화
4. VPC + Private Subnet 배치
5. CloudTrail + GuardDuty 모니터링
6. KMS 키 관리 및 순환
```

### 도메인 간 트레이드오프 분석
```mermaid
graph TB
    A[보안 강화] --> B[성능 영향]
    C[고가용성] --> D[비용 증가]
    E[성능 최적화] --> F[복잡성 증가]
    G[비용 절감] --> H[가용성 위험]
    
    B --> I[암호화 오버헤드]
    D --> J[Multi-AZ 비용]
    F --> K[운영 복잡성]
    H --> L[단일 AZ 위험]
```

---

## 🎯 시험 대비 핵심 전략

### 문제 유형별 접근법
1. **시나리오 기반 문제**: 요구사항 → 제약조건 → 최적 솔루션
2. **서비스 선택 문제**: 기능 비교 → 비용 고려 → 적합성 판단
3. **트러블슈팅 문제**: 문제 원인 → 해결 방안 → 예방 조치
4. **최적화 문제**: 현재 상태 → 개선점 → 최적화 방안

### 시간 관리 전략
```
130분 / 65문항 = 평균 2분/문항

시간 배분 전략:
- 1차 풀이: 90분 (확실한 문제 우선)
- 검토 및 수정: 30분 (어려운 문제 재검토)
- 마킹 및 최종 확인: 10분

문제별 시간 할당:
- 쉬운 문제 (40%): 1분 이내
- 보통 문제 (40%): 2-3분
- 어려운 문제 (20%): 4-5분
```

---

## 💡 실무 연결 포인트

### 실제 업무에서의 적용
1. **보안 아키텍처**: 제로 트러스트 모델 구현
2. **복원력 설계**: 장애 시나리오 기반 테스트
3. **성능 최적화**: 지속적인 모니터링 및 튜닝
4. **비용 관리**: FinOps 문화 정착

### 지속적 학습 방향
- AWS 신규 서비스 및 기능 업데이트
- 실제 장애 사례 및 해결 방안 연구
- 다른 클라우드 플랫폼과의 비교 분석
- 업계 모범 사례 및 트렌드 파악

---

## 📝 1부 정리 퀴즈

### 문제 1: 보안 아키텍처
회사에서 민감한 고객 데이터를 처리하는 웹 애플리케이션을 AWS에 배포하려고 합니다. 가장 적절한 보안 아키텍처는?

A) Public Subnet에 EC2 배치 + Security Group 설정
B) Private Subnet에 EC2 배치 + WAF + GuardDuty
C) Public Subnet에 EC2 배치 + CloudFront + Shield
D) Private Subnet에 EC2 배치 + NAT Instance

**정답: B) Private Subnet에 EC2 배치 + WAF + GuardDuty**

### 문제 2: 복원력 아키텍처
RTO 15분, RPO 5분 요구사항을 만족하는 재해 복구 전략은?

A) Backup and Restore
B) Pilot Light
C) Warm Standby
D) Multi-Site Active/Active

**정답: C) Warm Standby**

---

## 🔗 참고 자료

### AWS 공식 문서
- [SAA-C03 시험 가이드](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [보안 모범 사례](https://aws.amazon.com/architecture/security-identity-compliance/)
- [고가용성 아키텍처](https://aws.amazon.com/architecture/reliability/)

### 추가 학습 자료
- [AWS 백서 모음](https://aws.amazon.com/whitepapers/)
- [아키텍처 센터](https://aws.amazon.com/architecture/)
- [고객 사례 연구](https://aws.amazon.com/solutions/case-studies/)

---

> 🎯 **1부 핵심**: 보안과 복원력은 AWS 아키텍처의 기본 토대입니다. 이 두 도메인을 확실히 이해하고 통합적으로 적용할 수 있어야 나머지 도메인도 자연스럽게 연결됩니다!

> 📚 **학습 TIP**: 각 도메인을 독립적으로 보지 말고, 실제 비즈니스 시나리오에서 어떻게 통합되는지 항상 생각하며 학습하세요!
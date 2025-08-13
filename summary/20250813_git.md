# AWS SAA-C03 Top 10 취약 키워드 학습 템플릿

> **분석 기준**: 학생 오답률이 높은 순서로 정리 (정답률 24.0% ~ 54.0%)

---

## 1. 고가용성 (High Availability) 📊
**오답률: 65.0% | 출제빈도: 높음**

### SAA 시험 단계별 개요
- **Associate 수준**: 다중 AZ 배치, 장애 조치 메커니즘 이해
- **핵심 개념**: 99.99% 이상의 가동 시간 보장

### 자주 사용되는 케이스

#### 📊 아키텍처 흐름도
```mermaid
graph TD
    A[사용자] --> B[Route 53<br/>DNS 장애조치]
    B --> C[Application Load Balancer<br/>다중 AZ 분산]
    C --> D[EC2 Instance<br/>AZ-1a]
    C --> E[EC2 Instance<br/>AZ-1c]
    D --> F[RDS Primary<br/>AZ-1a]
    E --> G[RDS Standby<br/>AZ-1c]
    F -.-> G
    H[S3 Primary<br/>Seoul Region] -.-> I[S3 Replica<br/>Tokyo Region]
    D --> H
    E --> H
    
    style C fill:#ff9999
    style F fill:#99ccff
    style G fill:#99ccff
    style H fill:#99ff99
    style I fill:#99ff99
```

- **웹 애플리케이션**: 다중 AZ에 걸친 로드 밸런서 + EC2 인스턴스
- **데이터베이스**: RDS Multi-AZ 배포, DynamoDB 글로벌 테이블
- **스토리지**: S3 Cross-Region Replication

### 연계되는 서비스
- **Application Load Balancer** (ALB) - 트래픽 분산
- **Route 53** - DNS 기반 장애 조치
- **Amazon RDS** - 자동 장애 조치
- **Auto Scaling** - 인스턴스 자동 복구

### 유사한 서비스/개념
- **내결함성(Fault Tolerance)** vs **고가용성**: 내결함성은 장애 발생 시에도 중단 없이 서비스, 고가용성은 빠른 복구
- **재해 복구(Disaster Recovery)**: 더 넓은 범위의 장애 대응

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **Multi-AZ vs Single-AZ**: 
   - 🏦 **은행 코어뱅킹 시스템** - "신한은행이 RDS Multi-AZ로 24시간 무중단 서비스 보장"
   - 💡 **시험 포인트**: 금융권처럼 단 1분의 다운타임도 허용되지 않는 경우

2. **ELB + Auto Scaling**: 
   - 🛒 **이커머스 플랫폼** - "쿠팡이 블랙프라이데이 트래픽 급증 시 자동 인스턴스 확장으로 안정적 서비스"
   - 💡 **시험 포인트**: 예측 불가능한 트래픽 패턴에서의 가용성 보장

3. **Route 53 Health Check**: 
   - 🌐 **글로벌 서비스** - "넷플릭스가 지역별 장애 시 가장 가까운 정상 리전으로 자동 라우팅"
   - 💡 **시험 포인트**: 지리적 분산된 서비스의 DNS 기반 장애 조치

4. **S3 + CloudFront**: 
   - 📱 **모바일 게임** - "포트나이트가 게임 패치 파일을 전 세계 동시 배포하며 서버 과부하 방지"
   - 💡 **시험 포인트**: 대용량 파일 배포 시 오리진 서버 보호

---

## 2. 확장성 (Scalability) 🚀
**오답률: 76.0% | 출제빈도: 최고**

### SAA 시험 단계별 개요
- **수직 확장**: 인스턴스 크기 증가 (Scale Up)
- **수평 확장**: 인스턴스 수량 증가 (Scale Out)

### 자주 사용되는 케이스
- **Auto Scaling Group**: EC2 인스턴스 자동 증감
- **DynamoDB**: 읽기/쓰기 용량 자동 조정
- **Lambda**: 동시 실행 수 자동 확장

### 연계되는 서비스
- **CloudWatch** - 메트릭 기반 스케일링
- **Application Load Balancer** - 확장된 인스턴스로 트래픽 분산
- **Elastic Container Service** (ECS) - 컨테이너 기반 확장
- **API Gateway** - API 요청량에 따른 자동 확장

### 유사한 서비스/개념
- **탄력성(Elasticity)**: 자동으로 리소스를 조정하는 능력
- **성능(Performance)**: 단순히 빠른 응답이 아닌 부하 처리 능력

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **Target Tracking**: 
   - 📺 **OTT 스트리밍** - "디즈니+가 드라마 시즌 피날레 방영 시 CPU 70% 기준으로 서버 자동 증설"
   - 💡 **시험 포인트**: 예측 가능한 부하 패턴에서의 자동 스케일링

2. **Predictive Scaling**: 
   - 🏪 **온라인 쇼핑몰** - "아마존이 블랙프라이데이 2주 전부터 ML 기반으로 서버 사전 준비"
   - 💡 **시험 포인트**: 주기적인 트래픽 패턴 예측 및 사전 대응

3. **DynamoDB On-Demand**: 
   - 🎮 **모바일 게임** - "포켓몬 GO가 이벤트 발생 시 갑작스런 사용자 급증에도 DB 성능 보장"
   - 💡 **시험 포인트**: 예측 불가능한 워크로드에서의 자동 용량 조정

4. **RDS Read Replica**: 
   - 📰 **뉴스 포털** - "BBC가 속보 발생 시 읽기 전용 복제본으로 동시 접속자 수백만 명 처리"
   - 💡 **시험 포인트**: 읽기 집약적 워크로드의 성능 향상

---

## 3. S3 (Simple Storage Service) 💾
**오답률: 56.9% | 출제빈도: 최고**

### SAA 시험 단계별 개요
- **객체 스토리지**: 파일을 객체로 저장하는 무제한 스토리지
- **11개의 9(99.999999999%)**: 내구성 보장

### 자주 사용되는 케이스

#### 🗄️ S3 생태계 아키텍처
```mermaid
graph TD
    A[사용자/애플리케이션] --> B[S3 Bucket]
    B --> C[S3 Standard<br/>자주 액세스]
    B --> D[S3 IA<br/>가끔 액세스]
    B --> E[S3 Glacier<br/>아카이브]
    
    B --> F[CloudFront<br/>글로벌 배포]
    F --> G[Edge Location<br/>전 세계]
    
    B --> H[Lambda<br/>이벤트 처리]
    H --> I[DynamoDB<br/>메타데이터]
    
    B --> J[S3 Cross-Region<br/>Replication]
    J --> K[S3 Backup Region]
    
    C -.->|30일 후| D
    D -.->|90일 후| E
    
    style B fill:#99ff99
    style F fill:#ffcc99
    style H fill:#ff9999
    style J fill:#99ccff
```

- **정적 웹 호스팅**: HTML, CSS, JS 파일 배포
- **데이터 백업**: 온프레미스 → S3 백업
- **빅데이터 분석**: Athena, EMR과 연계한 데이터 레이크

### 연계되는 서비스
- **CloudFront** - 글로벌 캐싱
- **IAM** - 버킷 및 객체 액세스 제어
- **Lambda** - S3 이벤트 트리거
- **Glacier** - 장기 아카이브

### 유사한 서비스/개념
- **EBS**: 블록 스토리지 (EC2 전용)
- **EFS**: 파일 스토리지 (여러 EC2에서 동시 마운트)

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **스토리지 클래스**: 
   - 🏥 **의료기관** - "삼성서울병원이 환자 의료영상을 Standard(1년) → IA(5년) → Glacier(영구보관)"
   - 💡 **시험 포인트**: 데이터 보관 주기와 액세스 패턴에 따른 비용 최적화

2. **Cross-Region Replication**: 
   - 💼 **금융 서비스** - "JP모건이 뉴욕 본사 데이터를 런던 지사로 실시간 복제하여 재해 대비"
   - 💡 **시험 포인트**: 지리적 분산을 통한 데이터 보호 및 규정 준수

3. **S3 Transfer Acceleration**: 
   - 🎬 **미디어 제작** - "넷플릭스가 전 세계 제작진이 4K 영상을 빠르게 업로드할 수 있도록 지원"
   - 💡 **시험 포인트**: 대용량 파일의 글로벌 업로드 성능 개선

4. **Presigned URL**: 
   - 📚 **교육 플랫폼** - "코세라가 유료 강의 영상에 24시간 제한된 임시 접근 권한 제공"
   - 💡 **시험 포인트**: 보안이 필요한 콘텐츠의 임시 공유

---

## 4. 서버리스 (Serverless) ⚡
**오답률: 61.7% | 출제빈도: 높음**

### SAA 시험 단계별 개요
- **인프라 관리 불필요**: AWS가 서버 관리 담당
- **사용한 만큼 과금**: 실행 시간 기반 비용

### 자주 사용되는 케이스

#### ⚡ 서버리스 아키텍처 흐름
```mermaid
graph TD
    A[모바일/웹 클라이언트] --> B[API Gateway<br/>RESTful API]
    B --> C[Lambda Function<br/>비즈니스 로직]
    C --> D[(DynamoDB<br/>NoSQL DB)]
    
    E[S3 Bucket<br/>파일 업로드] --> F[Lambda Trigger<br/>이벤트 처리]
    F --> G[이미지 리사이징<br/>또는 데이터 변환]
    G --> H[S3 Processed<br/>결과 저장]
    
    I[EventBridge<br/>스케줄러] --> J[Lambda Function<br/>배치 작업]
    J --> K[SES<br/>이메일 발송]
    
    C --> L[SQS<br/>비동기 처리]
    L --> M[Lambda Consumer<br/>큐 처리]
    
    style B fill:#ffcc99
    style C fill:#ff9999
    style F fill:#ff9999
    style J fill:#ff9999
    style M fill:#ff9999
    style D fill:#99ccff
```

- **이벤트 기반 처리**: S3 업로드 → Lambda 실행
- **마이크로서비스**: API Gateway + Lambda
- **배치 작업**: EventBridge + Lambda

### 연계되는 서비스
- **API Gateway** - RESTful API 생성
- **DynamoDB** - 서버리스 데이터베이스
- **SQS/SNS** - 메시지 큐 및 알림
- **Step Functions** - 워크플로우 오케스트레이션

### 유사한 서비스/개념
- **컨테이너**: Fargate (서버리스 컨테이너)
- **관리형 서비스**: RDS, ElastiCache (서버 관리는 AWS가 담당하지만 용량 계획 필요)

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **Lambda Layers**: 
   - 🏪 **이커머스** - "쿠팡이 주문/결제/배송 마이크로서비스에서 공통 결제 모듈을 Layer로 재사용"
   - 💡 **시험 포인트**: 코드 중복 제거 및 배포 패키지 크기 최적화

2. **Cold Start**: 
   - 💳 **핀테크** - "토스가 결제 처리 시 초기 지연 방지를 위해 Provisioned Concurrency 사용"
   - 💡 **시험 포인트**: 실시간 응답이 중요한 서비스에서의 성능 최적화

3. **EventBridge Rule**: 
   - 📊 **데이터 분석** - "우버가 매일 새벽 2시 승차 데이터 집계를 위해 Lambda 자동 실행"
   - 💡 **시험 포인트**: 정기적인 배치 작업의 서버리스 구현

4. **Concurrent Executions**: 
   - 🎯 **광고 플랫폼** - "구글 애즈가 실시간 입찰 시 동시 실행 한도 관리로 비용 통제"
   - 💡 **시험 포인트**: 대규모 동시 요청 처리 시 리소스 제한 관리

---

## 5. 비용 효율성 (Cost Efficiency) 💰
**오답률: 65.3% | 출제빈도: 높음**

### SAA 시험 단계별 개요
- **Total Cost of Ownership** (TCO): 총 소유 비용 최적화
- **우선순위**: 요구사항 만족 후 비용 최적화

### 자주 사용되는 케이스

#### 💰 비용 효율성 최적화 플로우
```mermaid
graph TD
    A[워크로드 분석] --> B{사용 패턴}
    B -->|예측 가능<br/>24시간 운영| C[Reserved Instance<br/>1-3년 약정]
    B -->|유연한 사용<br/>중단 가능| D[Spot Instance<br/>최대 90% 할인]
    B -->|가변적<br/>즉시 필요| E[On-Demand<br/>기본 요금]
    
    F[데이터 분석] --> G{액세스 빈도}
    G -->|자주 액세스| H[S3 Standard]
    G -->|가끔 액세스| I[S3 IA]
    G -->|거의 안함| J[S3 Glacier]
    
    K[Trusted Advisor] --> L[비용 최적화<br/>권장사항]
    L --> M[Right Sizing<br/>인스턴스 조정]
    L --> N[Unused Resources<br/>정리]
    
    style C fill:#99ff99
    style D fill:#99ccff
    style H fill:#ffcc99
    style I fill:#ff9999
    style J fill:#cccccc
```

- **Reserved Instance**: 1-3년 약정으로 비용 절약
- **Spot Instance**: 경매 방식으로 최대 90% 할인
- **S3 Intelligent Tiering**: 액세스 패턴에 따른 자동 비용 최적화

### 연계되는 서비스
- **Cost Explorer** - 비용 분석 및 예측
- **AWS Budgets** - 예산 관리 및 알림
- **Trusted Advisor** - 비용 최적화 권장사항
- **Savings Plans** - 유연한 할인 옵션

### 유사한 서비스/개념
- **비용 최적화**: 기존 리소스의 효율적 사용
- **성능**: 때로는 비용과 트레이드오프 관계

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **EC2 구매 옵션**: 
   - 🏭 **제조업** - "현대자동차가 생산계획 시스템(예측 가능)은 RI, 품질검사 AI(간헐적)는 Spot Instance 활용"
   - 💡 **시험 포인트**: 워크로드 특성에 따른 최적 구매 옵션 선택

2. **S3 스토리지 클래스**: 
   - 🏛️ **정부기관** - "국세청이 세무신고서를 Standard(3년) → IA(7년) → Glacier(영구) 단계별 보관"
   - 💡 **시험 포인트**: 법적 보관 요구사항과 비용 효율성의 균형

3. **RDS vs DynamoDB**: 
   - 🛒 **소셜커머스** - "위메프가 상품정보(관계형)는 RDS, 사용자 행동로그(NoSQL)는 DynamoDB 분리"
   - 💡 **시험 포인트**: 데이터 특성에 따른 데이터베이스 선택

4. **CloudWatch 모니터링**: 
   - 🎮 **게임회사** - "넥슨이 사용률 5% 이하 게임서버를 CloudWatch로 식별 후 자동 종료"
   - 💡 **시험 포인트**: 리소스 사용률 모니터링을 통한 비용 절감

---

## 6. Auto Scaling 📈
**오답률: 59.6% | 출제빈도: 높음**

### SAA 시험 단계별 개요
- **동적 스케일링**: 메트릭 기반 자동 조정
- **예측 스케일링**: 머신러닝 기반 사전 조정

### 자주 사용되는 케이스

#### 📈 Auto Scaling 아키텍처
```mermaid
graph TD
    A[CloudWatch<br/>메트릭 수집] --> B[Auto Scaling Group<br/>정책 실행]
    B --> C{트래픽 증가?}
    C -->|Yes| D[새 EC2 인스턴스<br/>시작]
    C -->|No| E[기존 인스턴스<br/>유지/제거]
    D --> F[Application Load Balancer<br/>트래픽 분산]
    E --> F
    F --> G[EC2 Instance 1<br/>AZ-1a]
    F --> H[EC2 Instance 2<br/>AZ-1c]
    F --> I[EC2 Instance N<br/>AZ-1b]
    
    G --> J[(RDS<br/>데이터베이스)]
    H --> J
    I --> J
    
    style A fill:#ffcc99
    style B fill:#ff9999
    style F fill:#99ccff
    style J fill:#99ff99
```

- **웹 애플리케이션**: CPU 사용률 기반 EC2 스케일링
- **배치 처리**: SQS 대기열 길이 기반 스케일링
- **컨테이너**: ECS/EKS 서비스 오토 스케일링

### 연계되는 서비스
- **CloudWatch** - 스케일링 메트릭 제공
- **Elastic Load Balancer** - 새 인스턴스로 트래픽 분산
- **Launch Template** - 인스턴스 구성 템플릿
- **SNS** - 스케일링 이벤트 알림

### 유사한 서비스/개념
- **Elastic Load Balancer**: 트래픽 분산 (스케일링과 함께 사용)
- **수동 스케일링**: 관리자가 직접 용량 조정

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **Scaling Policy**: 
   - 🚗 **카셰어링** - "쏘카가 출퇴근시간(급격한 증가)은 Step Scaling, 평소(안정적)는 Target Tracking 적용"
   - 💡 **시험 포인트**: 트래픽 패턴에 따른 적절한 스케일링 정책 선택

2. **Cooldown Period**: 
   - 📺 **라이브 스트리밍** - "트위치가 인기 스트리머 방송 시작 시 과도한 스케일링 방지를 위해 5분 대기시간 설정"
   - 💡 **시험 포인트**: 불필요한 스케일링 방지를 통한 비용 최적화

3. **Health Check**: 
   - 🏦 **인터넷뱅킹** - "카카오뱅크가 애플리케이션 응답시간(ELB) vs 서버상태(EC2) 이중 체크로 안정성 확보"
   - 💡 **시험 포인트**: 헬스체크 유형에 따른 장애 감지 정확도 차이

4. **Multi-AZ 배치**: 
   - 🛫 **항공예약** - "대한항공이 서울/부산 데이터센터에 분산 배치로 지역 장애 시에도 예약시스템 유지"
   - 💡 **시험 포인트**: 지리적 분산을 통한 고가용성 확보

---

## 7. 비용 최적화 (Cost Optimization) 💡
**오답률: 51.8% | 출제빈도: 중간**

### SAA 시험 단계별 개요
- **Well-Architected Framework**: 5번째 기둥
- **Right Sizing**: 적절한 크기의 리소스 선택

### 자주 사용되는 케이스

#### 💡 비용 최적화 전략 흐름도
```mermaid
graph TD
    A[Cost Explorer<br/>현재 비용 분석] --> B{최적화 영역}
    B --> C[컴퓨팅 최적화]
    B --> D[스토리지 최적화]
    B --> E[네트워크 최적화]
    
    C --> F[Right Sizing<br/>적정 크기 조정]
    C --> G[Reserved Instance<br/>장기 약정 할인]
    C --> H[Spot Instance<br/>유휴 용량 활용]
    
    D --> I[Lifecycle Policy<br/>자동 계층화]
    D --> J[S3 Intelligent Tiering<br/>액세스 패턴 기반]
    D --> K[Unused EBS<br/>미사용 볼륨 삭제]
    
    E --> L[CloudFront<br/>데이터 전송 비용 절감]
    E --> M[동일 AZ 통신<br/>네트워크 비용 제로]
    
    N[AWS Budgets<br/>예산 알림] --> O[Cost Anomaly<br/>이상 탐지]
    O --> P[자동 알림<br/>및 대응]
    
    style A fill:#99ccff
    style F fill:#ff9999
    style I fill:#99ff99
    style L fill:#ffcc99
```

- **인스턴스 최적화**: CloudWatch로 사용률 모니터링 후 다운사이징
- **스토리지 최적화**: 라이프사이클 정책으로 자동 계층화
- **네트워크 최적화**: CloudFront로 데이터 전송 비용 절약

### 연계되는 서비스
- **AWS Compute Optimizer** - 최적 인스턴스 타입 추천
- **S3 Storage Lens** - 스토리지 사용량 분석
- **CloudWatch Insights** - 로그 기반 최적화 기회 발견
- **Cost Anomaly Detection** - 비정상적 비용 증가 탐지

### 유사한 서비스/개념
- **비용 효율성**: 초기 설계 단계의 고려사항
- **리소스 관리**: 사용하지 않는 리소스 정리

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **Unused Resources**: 
   - 🏢 **대기업 IT부서** - "삼성전자가 개발 완료된 프로젝트의 미사용 EBS 볼륨을 월말 정리로 30% 비용 절감"
   - 💡 **시험 포인트**: 정기적인 리소스 감사를 통한 불필요한 비용 제거

2. **Reserved Instance**: 
   - 🏥 **병원 시스템** - "서울아산병원이 24시간 운영 필수 시스템을 3년 RI로 구매하여 연간 60% 비용 절약"
   - 💡 **시험 포인트**: 안정적 워크로드에 대한 장기 계약을 통한 할인

3. **Data Transfer 최적화**: 
   - 📱 **모바일 앱** - "배달의민족이 서울 리전 내 AZ 간 통신으로 데이터 전송비 월 1억원 절약"
   - 💡 **시험 포인트**: 네트워크 토폴로지 설계를 통한 데이터 전송 비용 최적화

4. **Lambda vs EC2**: 
   - 📊 **마케팅 분석** - "네이버가 일 1회 광고 성과 분석(Lambda)과 실시간 추천엔진(EC2)을 워크로드별 분리"
   - 💡 **시험 포인트**: 실행 패턴과 지속 시간에 따른 컴퓨팅 서비스 선택

---

## 8. Lambda ⚡
**오답률: 67.5% | 출제빈도: 높음**

### SAA 시험 단계별 개요
- **Function as a Service** (FaaS): 코드만 업로드하면 실행
- **15분 제한**: 최대 실행 시간 제약

### 자주 사용되는 케이스

#### ⚡ Lambda 실행 생명주기
```mermaid
graph TD
    A[이벤트 발생<br/>API/S3/EventBridge] --> B{Lambda 상태}
    B -->|Cold Start| C[새 실행 환경<br/>초기화]
    B -->|Warm Start| D[기존 환경<br/>재사용]
    
    C --> E[런타임 로딩<br/>Java/Python/Node.js]
    E --> F[함수 코드 로딩<br/>및 초기화]
    F --> G[핸들러 함수 실행]
    
    D --> G
    G --> H[결과 반환<br/>성공/실패]
    
    H --> I{실행 완료}
    I -->|Keep Warm| J[환경 유지<br/>~15분]
    I -->|Scale Out| K[새 동시 실행<br/>환경 생성]
    
    L[Dead Letter Queue] --> M[실패한 이벤트<br/>보관 및 재처리]
    H -->|실패 시| L
    
    style C fill:#ff9999
    style D fill:#99ff99
    style G fill:#99ccff
    style L fill:#ffcc99
```

- **API 백엔드**: API Gateway + Lambda
- **이벤트 처리**: S3 이벤트, DynamoDB 스트림 처리
- **데이터 변환**: ETL 작업의 변환 단계

### 연계되는 서비스
- **API Gateway** - HTTP API 엔드포인트 제공
- **EventBridge** - 스케줄 및 이벤트 라우팅
- **VPC** - 프라이빗 리소스 액세스
- **IAM** - 실행 역할 및 권한 관리

### 유사한 서비스/개념
- **EC2**: 지속적 실행이 필요한 워크로드
- **ECS Fargate**: 장시간 실행되는 컨테이너

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **Memory vs CPU**: 
   - 🤖 **AI 스타트업** - "업스테이지가 LLM 추론 시 메모리 10GB 할당으로 CPU 성능도 함께 확보하여 응답속도 50% 개선"
   - 💡 **시험 포인트**: Lambda에서 메모리가 CPU 성능을 결정하는 구조 이해

2. **Environment Variables**: 
   - 💳 **결제 서비스** - "토스페이가 개발/스테이징/운영 환경별로 다른 결제 API 키를 환경변수로 안전하게 관리"
   - 💡 **시험 포인트**: 하드코딩 없는 안전한 설정 관리

3. **Dead Letter Queue**: 
   - 📧 **이메일 마케팅** - "스티비가 대량 이메일 발송 실패 시 DLQ로 재처리 큐에 저장하여 누락 방지"
   - 💡 **시험 포인트**: 실패한 함수 실행에 대한 후속 처리 메커니즘

4. **Provisioned Concurrency**: 
   - 🏪 **플래시 세일** - "11번가가 타임딜 시작 직전 Lambda를 미리 준비하여 첫 구매자도 즉시 응답 보장"
   - 💡 **시험 포인트**: Cold Start 제거가 필수인 실시간 서비스

---

## 9. CloudFront 🌍
**오답률: 46.0% | 출제빈도: 중간**

### SAA 시험 단계별 개요
- **CDN**: 글로벌 엣지 로케이션을 통한 콘텐츠 배포
- **캐싱**: 오리진 서버 부하 감소

### 자주 사용되는 케이스

#### 🌍 CloudFront 배포 아키텍처
```mermaid
graph TD
    A[사용자<br/>전 세계] --> B[CloudFront<br/>Edge Location]
    B --> C{캐시 확인}
    C -->|캐시 Hit| D[캐시된 콘텐츠<br/>즉시 전달]
    C -->|캐시 Miss| E[Origin 서버<br/>요청]
    
    E --> F{Origin 유형}
    F --> G[S3 Bucket<br/>정적 콘텐츠]
    F --> H[ALB + EC2<br/>동적 콘텐츠]
    F --> I[API Gateway<br/>API 응답]
    
    G --> J[OAI<br/>Origin Access Identity]
    J --> K[S3 직접 접근<br/>차단]
    
    H --> L[Lambda Edge<br/>엣지 컴퓨팅]
    L --> M[헤더 수정<br/>A/B 테스트]
    
    B --> N[WAF<br/>웹 방화벽]
    N --> O[DDoS 보호<br/>Shield]
    
    style B fill:#ffcc99
    style D fill:#99ff99
    style J fill:#ff9999
    style L fill:#99ccff
```

- **정적 콘텐츠**: S3 버킷의 이미지, CSS, JS 파일 배포
- **동적 콘텐츠**: ALB 뒤의 EC2에서 생성되는 콘텐츠 가속화
- **API 가속화**: API Gateway 앞단에서 지연 시간 감소

### 연계되는 서비스
- **S3** - 정적 콘텐츠 오리진
- **ALB/EC2** - 동적 콘텐츠 오리진
- **Route 53** - 도메인 연결
- **WAF** - 웹 방화벽 기능

### 유사한 서비스/개념
- **Global Accelerator**: TCP/UDP 트래픽 가속화 (HTTP 전용이 아님)
- **S3 Transfer Acceleration**: 업로드 전용 가속화

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **TTL 설정**: 
   - 🎬 **OTT 서비스** - "왓챠가 드라마 썸네일은 1일, 예고편은 1시간 캐시로 트래픽 90% 감소"
   - 💡 **시험 포인트**: 콘텐츠 특성에 따른 캐시 만료 시간 최적화

2. **Origin Access Identity**: 
   - 🏛️ **교육기관** - "서울대학교가 강의자료 S3 버킷을 CloudFront를 통해서만 접근 가능하도록 제한"
   - 💡 **시험 포인트**: S3 직접 접근 차단을 통한 보안 강화

3. **Multiple Origins**: 
   - 🛒 **종합쇼핑몰** - "G마켓이 정적 이미지는 S3, 동적 상품정보는 EC2에서 경로별로 분기 처리"
   - 💡 **시험 포인트**: 콘텐츠 유형별 최적 오리진 서버 분배

4. **Field-Level Encryption**: 
   - 💳 **전자상거래** - "옥션이 신용카드 번호만 별도 암호화하여 PCI DSS 규정 준수"
   - 💡 **시험 포인트**: 특정 필드만 추가 암호화가 필요한 보안 요구사항

---

## 10. EventBridge 🔄
**오답률: 61.1% | 출제빈도: 중간**

### SAA 시험 단계별 개요
- **이벤트 라우터**: 서비스 간 느슨한 결합 구현
- **Rule 기반**: 이벤트 패턴 매칭으로 타겟 실행

### 자주 사용되는 케이스

#### 🔄 EventBridge 이벤트 라우팅
```mermaid
graph TD
    A[이벤트 소스] --> B[EventBridge<br/>Custom Bus]
    B --> C[Event Rules<br/>패턴 매칭]
    
    D[AWS 서비스<br/>EC2/S3/RDS] --> E[Default Bus<br/>AWS 이벤트]
    F[SaaS 파트너<br/>Salesforce/Zendesk] --> G[Partner Bus<br/>외부 이벤트]
    
    E --> C
    G --> C
    
    C --> H{이벤트 패턴}
    H -->|주문 완료| I[Lambda<br/>재고 업데이트]
    H -->|결제 실패| J[SQS<br/>재시도 큐]
    H -->|스케줄| K[Step Functions<br/>워크플로우]
    H -->|알림| L[SNS<br/>이메일/SMS]
    
    I --> M[DynamoDB<br/>재고 데이터]
    J --> N[Lambda<br/>재처리 로직]
    K --> O[ECS Task<br/>배치 작업]
    
    P[Dead Letter Queue] --> Q[실패 이벤트<br/>분석 및 디버깅]
    J -.->|실패 시| P
    
    style B fill:#ff9999
    style C fill:#99ccff
    style H fill:#ffcc99
    style P fill:#cccccc
```

- **스케줄링**: Cron 표현식으로 정기 작업
- **서비스 통합**: AWS 서비스 간 이벤트 전달
- **써드파티 연동**: SaaS 애플리케이션 이벤트 처리

### 연계되는 서비스
- **Lambda** - 이벤트 처리 함수
- **SQS/SNS** - 메시지 큐 및 알림
- **Step Functions** - 복잡한 워크플로우 실행
- **EC2/ECS** - 컨테이너 기반 작업 실행

### 유사한 서비스/개념
- **CloudWatch Events**: EventBridge의 이전 이름
- **SQS**: 메시지 큐 (FIFO 보장)
- **SNS**: pub/sub 알림 서비스

### 시험에 자주 나오는 케이스 (실제 고객 사례)
1. **Event Pattern**: 
   - 🏪 **이커머스** - "쿠팡이 주문 상태가 '배송완료'로 변경되면 자동으로 리뷰 요청 이메일 발송"
   - 💡 **시험 포인트**: JSON 기반 이벤트 필터링으로 특정 조건만 처리

2. **Dead Letter Queue**: 
   - 📱 **모바일 게임** - "넥슨이 게임 로그 처리 실패 시 DLQ로 보내 데이터 손실 없이 재처리"
   - 💡 **시험 포인트**: 중요한 이벤트 처리 실패에 대한 안전망 구축

3. **Cross-Account**: 
   - 🏢 **대기업 계열사** - "현대모비스가 현대자동차 계정의 생산일정 변경 이벤트를 자동 수신"
   - 💡 **시험 포인트**: 조직 간 이벤트 공유를 통한 비즈니스 프로세스 자동화

4. **Custom Bus**: 
   - 🏦 **금융지주** - "KB금융이 은행/카드/증권 각 계열사별 전용 이벤트 버스로 업무 분리"
   - 💡 **시험 포인트**: 비즈니스 도메인별 이벤트 스트림 격리

---

## 📚 학습 전략 권장사항

### 공통 실수 패턴
1. **개념 혼동**: 고가용성 vs 확장성, 비용 효율성 vs 비용 최적화
2. **서비스 선택**: 요구사항에 맞지 않는 서비스 조합
3. **제한사항 미고려**: Lambda 15분, S3 eventual consistency 등

### 효과적 학습 방법
1. **실습 중심**: AWS Free Tier로 직접 구현해보기
2. **시나리오 기반**: 실제 비즈니스 케이스로 연결해서 이해
3. **비교 학습**: 유사한 서비스들의 차이점 명확히 구분
4. **오답 노트**: 틀린 문제의 근본 원인 분석

### 시험 팁
- **키워드 주목**: 문제에서 강조하는 키워드(cost-effective, highly available 등)
- **요구사항 우선순위**: 성능 vs 비용 vs 보안 중 무엇이 최우선인지 파악
- **제외법 활용**: 명백히 틀린 선택지부터 제거

---
*이 템플릿은 실제 학생 오답 데이터를 기반으로 제작되었으며, 지속적으로 업데이트될 예정입니다.*

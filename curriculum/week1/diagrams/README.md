# Week 1 아키텍처 다이어그램

## 3-Tier 아키텍처 다이어그램

### 파일: `3-tier-architecture.drawio`

이 다이어그램은 1주차 보안 아키텍처 학습을 위한 표준 3계층 아키텍처를 보여줍니다.

### 아키텍처 구성 요소

#### 🌐 AWS 글로벌 인프라
- **AWS Cloud**: 전체 AWS 클라우드 환경
- **AWS Region**: ap-northeast-2 (서울 리전)
- **Availability Zones**: 2개의 가용 영역 (2a, 2b)

#### 🔒 네트워크 계층
- **VPC**: 10.0.0.0/16 CIDR 블록
- **Public Subnets**: 
  - 10.0.1.0/24 (AZ-A)
  - 10.0.2.0/24 (AZ-B)
- **Private Subnets (App)**:
  - 10.0.3.0/24 (AZ-A)
  - 10.0.4.0/24 (AZ-B)
- **Private Subnets (DB)**:
  - 10.0.5.0/24 (AZ-A)
  - 10.0.6.0/24 (AZ-B)

#### 🏗️ 3-Tier 아키텍처

##### 1. Presentation Tier (프레젠테이션 계층)
- **위치**: Public Subnets
- **구성 요소**:
  - Application Load Balancer (ALB)
  - NAT Gateway (각 AZ별)
- **역할**: 사용자 요청 수신 및 로드 밸런싱

##### 2. Application Tier (애플리케이션 계층)
- **위치**: Private Subnets (App)
- **구성 요소**:
  - EC2 인스턴스 (웹 서버)
  - Web Security Group
- **역할**: 비즈니스 로직 처리

##### 3. Data Tier (데이터 계층)
- **위치**: Private Subnets (DB)
- **구성 요소**:
  - RDS Primary (AZ-A)
  - RDS Standby (AZ-B)
  - DB Security Group
- **역할**: 데이터 저장 및 관리

#### 🔐 보안 구성 요소
- **Security Groups**:
  - Web Security Group (Port 80, 443)
  - DB Security Group (Port 3306)
- **Route Tables**:
  - Public Route Table
  - Private Route Table

#### 🌐 네트워크 구성 요소
- **Internet Gateway**: 인터넷 연결
- **NAT Gateway**: Private 서브넷의 아웃바운드 인터넷 접근

### 트래픽 흐름

1. **사용자** → **Internet Gateway** → **Application Load Balancer**
2. **ALB** → **EC2 인스턴스** (각 AZ별 분산)
3. **EC2 인스턴스** → **RDS 데이터베이스**
4. **RDS Primary** ↔ **RDS Standby** (복제)

### 보안 특징

- **계층별 분리**: 각 계층이 별도의 서브넷에 배치
- **최소 권한 원칙**: Security Group을 통한 포트 제한
- **고가용성**: 다중 AZ 배치
- **데이터 보호**: Private 서브넷에 데이터베이스 배치

### 사용 방법

1. Draw.io에서 `3-tier-architecture.drawio` 파일 열기
2. 각 구성 요소 클릭하여 상세 정보 확인
3. 강의 중 아키텍처 설명 시 참조 자료로 활용

### 학습 포인트

- AWS 글로벌 인프라의 계층적 구조 이해
- VPC와 서브넷의 네트워크 분할 개념
- 3-tier 아키텍처의 보안 설계 원칙
- 고가용성을 위한 다중 AZ 활용
- Security Group을 통한 네트워크 보안 제어

이 다이어그램은 1주차 보안 아키텍처 설계 학습의 핵심 참조 자료로 활용됩니다.
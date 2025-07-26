# Day 5-4: 아키텍처 설계 실습 & 2주차 준비

## 📚 학습 목표
- Draw.io를 활용한 AWS 아키텍처 다이어그램 작성 실습
- 1주차 학습 내용을 통합한 종합 아키텍처 설계
- 2주차 학습 내용 미리보기 및 연결점 파악
- 비용 효율적인 실습 환경 구성 방법 학습

---

## 🎨 아키텍처 다이어그램 작성 실습 (30분)

### Draw.io 소개 및 활용법

#### Draw.io란?
```
Draw.io (현재 diagrams.net):
- 무료 온라인 다이어그램 도구
- AWS 아키텍처 아이콘 라이브러리 제공
- 실시간 협업 가능
- 다양한 형식으로 내보내기 지원

접속 방법:
1. https://app.diagrams.net 접속
2. "Create New Diagram" 클릭
3. "AWS Architecture" 템플릿 선택
4. 또는 빈 다이어그램에서 시작
```

#### AWS 아키텍처 아이콘 활용
```
아이콘 라이브러리 추가:
1. 좌측 패널에서 "More Shapes" 클릭
2. "AWS" 검색 후 관련 라이브러리 선택
3. 주요 카테고리:
   - AWS 19: 최신 AWS 서비스 아이콘
   - AWS 17: 이전 버전 아이콘
   - AWS Simple Icons: 단순화된 아이콘

필수 아이콘:
- VPC, Subnet, Internet Gateway
- EC2, RDS, S3
- Load Balancer, Auto Scaling
- CloudWatch, IAM
- Security Group, NACL
```

### 실습 시나리오: "ShopMart 이커머스 플랫폼"

#### 고객사 정보
```
회사명: ShopMart
업종: 온라인 이커머스 플랫폼
규모: 중소기업 (직원 50명)
현재 상황:
- 온프레미스 서버 3대로 운영 중
- 월 평균 방문자 5만명, 피크 시 20만명
- 주요 트래픽: 오후 8-10시, 주말
- 연간 매출 100억원 목표

마이그레이션 이유:
- 서버 노후화 및 유지보수 비용 증가
- 트래픽 급증 시 서버 다운 빈발
- 보안 강화 필요 (개인정보보호법 대응)
- 글로벌 진출 준비
```

#### 기술 요구사항
```
아키텍처 요구사항:
✅ 3개 가용영역 (AZ-A, AZ-B, AZ-C) 활용
✅ 각 AZ당 퍼블릭 서브넷 1개, 프라이빗 서브넷 1개
✅ Application Load Balancer로 트래픽 분산
✅ EC2 인스턴스에 웹/앱 서버 배치
✅ RDS MySQL (Multi-AZ) 데이터베이스
✅ S3 버킷 (상품 이미지, 정적 파일)

성능 요구사항:
✅ 응답시간 3초 이내
✅ 동시 접속자 5,000명 지원
✅ 99.9% 가용성 보장
✅ 자동 스케일링 (최소 2대, 최대 10대)

보안 요구사항:
✅ 웹 서버는 프라이빗 서브넷 배치
✅ 데이터베이스 직접 인터넷 접근 차단
✅ HTTPS 통신 강제
✅ 관리자 SSH 접근 제한
```

### 실습 1: ShopMart 아키텍처 다이어그램 작성

#### 1단계: VPC 기본 구조 그리기
```
Draw.io에서 작성할 요소:

1. VPC 컨테이너
   - Name: ShopMart-VPC
   - CIDR: 10.0.0.0/16
   - Region: ap-northeast-2 (서울)

2. 가용영역 3개 표시
   - AZ-A: ap-northeast-2a
   - AZ-B: ap-northeast-2b  
   - AZ-C: ap-northeast-2c

3. 인터넷 게이트웨이
   - VPC 상단에 배치
   - 인터넷 연결 표시
```

#### 2단계: 서브넷 구성
```
각 AZ별 서브넷 배치:

AZ-A:
- 퍼블릭 서브넷: 10.0.1.0/24
- 프라이빗 서브넷: 10.0.11.0/24

AZ-B:
- 퍼블릭 서브넷: 10.0.2.0/24
- 프라이빗 서브넷: 10.0.12.0/24

AZ-C:
- 퍼블릭 서브넷: 10.0.3.0/24
- 프라이빗 서브넷: 10.0.13.0/24

색상 구분:
- 퍼블릭 서브넷: 연한 초록색
- 프라이빗 서브넷: 연한 파란색
```

#### 3단계: 핵심 서비스 배치
```
퍼블릭 서브넷 (각 AZ):
- NAT 게이트웨이 (AZ-A, AZ-B만)
- Application Load Balancer (3개 AZ 분산)

프라이빗 서브넷 (각 AZ):
- EC2 웹서버 인스턴스 (Auto Scaling Group)
- RDS 데이터베이스 (Multi-AZ: AZ-A 주, AZ-B 보조)

외부 서비스:
- S3 버킷 (VPC 외부에 표시)
- CloudWatch (모니터링)
- Route 53 (DNS)
```

#### 4단계: 보안 그룹 및 트래픽 흐름
```
보안 그룹 설계:
1. ALB-SG: 80, 443 from 0.0.0.0/0
2. Web-SG: 80, 443 from ALB-SG
3. DB-SG: 3306 from Web-SG
4. Bastion-SG: 22 from 관리자 IP

트래픽 흐름 화살표:
- 인터넷 → ALB → EC2 (인바운드)
- EC2 → NAT → 인터넷 (아웃바운드)
- EC2 → RDS (내부 통신)
- EC2 → S3 (VPC 엔드포인트)
```

### 실습 범위 및 단계별 구현

#### 1주차 실습 범위 (오늘)
```
다이어그램 작성 (Draw.io):
✅ ShopMart VPC 아키텍처 설계도
✅ 서브넷 구성 및 CIDR 할당
✅ 보안 그룹 관계도
✅ 트래픽 흐름도

기본 네트워크 구성 (AWS 콘솔):
✅ VPC 생성 (10.0.0.0/16)
✅ 서브넷 6개 생성 (퍼블릭 3개, 프라이빗 3개)
✅ 인터넷 게이트웨이 및 NAT 게이트웨이
✅ 라우팅 테이블 구성
✅ 보안 그룹 기본 설정

모니터링 기초:
✅ VPC Flow Logs 개념 이해 (오버뷰만)
✅ CloudWatch 기본 설정
```

#### 2주차에서 확장될 내용 (미리보기)
```
컴퓨팅 서비스:
- EC2 인스턴스 배포 및 설정
- Application Load Balancer 구성
- Auto Scaling Group 설정
- 사용자 데이터 스크립트 작성

데이터베이스:
- RDS MySQL Multi-AZ 구성
- 데이터베이스 보안 설정
- 백업 및 복구 전략

스토리지 및 CDN:
- S3 버킷 생성 및 정책 설정
- CloudFront CDN 구성
- 정적 파일 최적화

고급 보안:
- AWS WAF 웹 방화벽
- Certificate Manager SSL 인증서
- Secrets Manager 자격증명 관리
```

---

## 🏗️ 아키텍처 설계 가이드 (45분)

### 네트워크 아키텍처 설계

#### 1단계: VPC 및 CIDR 설계
```
VPC 설계 고려사항:
- 현재 요구사항: 인스턴스 50개 내외
- 향후 확장: 인스턴스 500개까지 확장 가능
- 서브넷 분할: 3-tier × 3-AZ = 9개 서브넷
- 여유 공간: 50% 이상 확보

권장 CIDR 설계:
VPC CIDR: 10.0.0.0/16 (65,536개 IP)

서브넷 설계:
AZ-A (ap-northeast-2a):
- 퍼블릭: 10.0.1.0/24 (256개 IP)
- 프라이빗: 10.0.11.0/24 (256개 IP)
- DB: 10.0.21.0/24 (256개 IP)

AZ-B (ap-northeast-2b):
- 퍼블릭: 10.0.2.0/24
- 프라이빗: 10.0.12.0/24
- DB: 10.0.22.0/24

AZ-C (ap-northeast-2c):
- 퍼블릭: 10.0.3.0/24
- 프라이빗: 10.0.13.0/24
- DB: 10.0.23.0/24

예비 서브넷:
- 관리용: 10.0.100.0/24
- 확장용: 10.0.101.0/24 ~ 10.0.200.0/24
```

#### 2단계: 보안 그룹 설계
```
보안 그룹 구조:

1. ALB-SG (Application Load Balancer)
인바운드:
- HTTP (80): 0.0.0.0/0
- HTTPS (443): 0.0.0.0/0
아웃바운드:
- HTTP (80): WebServer-SG
- HTTPS (443): WebServer-SG

2. WebServer-SG
인바운드:
- HTTP (80): ALB-SG
- HTTPS (443): ALB-SG
- SSH (22): Bastion-SG
아웃바운드:
- HTTP (8080): AppServer-SG
- HTTPS (443): 0.0.0.0/0 (외부 API)

3. AppServer-SG
인바운드:
- HTTP (8080): WebServer-SG
- SSH (22): Bastion-SG
아웃바운드:
- MySQL (3306): Database-SG
- HTTPS (443): 0.0.0.0/0 (외부 API)

4. Database-SG
인바운드:
- MySQL (3306): AppServer-SG
아웃바운드:
- 없음 (기본 거부)

5. Bastion-SG
인바운드:
- SSH (22): [관리자 IP]/32
아웃바운드:
- SSH (22): 10.0.0.0/16
```

### IAM 설계

#### 역할 기반 접근 제어
```
IAM 역할 설계:

1. EC2-WebServer-Role
정책:
- CloudWatchAgentServerPolicy (로그 수집)
- AmazonS3ReadOnlyAccess (정적 파일 접근)
- 커스텀 정책 (필요한 최소 권한)

2. EC2-AppServer-Role
정책:
- CloudWatchAgentServerPolicy
- AmazonS3ReadOnlyAccess
- SecretsManagerReadWrite (DB 연결 정보)
- 커스텀 정책 (외부 API 호출)

3. RDS-MonitoringRole
정책:
- AmazonRDSEnhancedMonitoringRole

4. Lambda-ExecutionRole (향후 사용)
정책:
- AWSLambdaBasicExecutionRole
- VPC 접근 권한

IAM 사용자 그룹:
1. Developers
   - EC2 읽기 권한
   - CloudWatch 로그 읽기
   - 개발 환경 리소스 관리

2. Operators
   - 모든 리소스 읽기 권한
   - 인스턴스 시작/중지
   - 모니터링 및 알림 관리

3. Administrators
   - 전체 권한 (제한적)
   - 보안 정책 관리
   - 비용 관리
```

---

## 🔧 실습 가이드 (60분)

### 실습 1: VPC 및 네트워크 구성

#### VPC 생성 체크리스트
```
□ VPC 생성 (10.0.0.0/16)
□ 인터넷 게이트웨이 생성 및 연결
□ 서브넷 9개 생성 (3-tier × 3-AZ)
□ 라우팅 테이블 생성 및 연결
  - 퍼블릭 라우팅 테이블 (IGW 연결)
  - 프라이빗 라우팅 테이블 (NAT 연결)
  - DB 라우팅 테이블 (로컬만)
□ NAT 게이트웨이 생성 (고가용성 고려)
□ VPC 엔드포인트 생성 (S3, EC2)
```

#### 네트워크 설정 스크립트 (참고용)
```bash
#!/bin/bash
# VPC 생성 스크립트 (AWS CLI 사용)

# VPC 생성
VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=TechMart-VPC}]' \
  --query 'Vpc.VpcId' --output text)

echo "Created VPC: $VPC_ID"

# 인터넷 게이트웨이 생성
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=TechMart-IGW}]' \
  --query 'InternetGateway.InternetGatewayId' --output text)

# IGW를 VPC에 연결
aws ec2 attach-internet-gateway \
  --internet-gateway-id $IGW_ID \
  --vpc-id $VPC_ID

echo "Created and attached IGW: $IGW_ID"

# 서브넷 생성 (예시: AZ-A 퍼블릭 서브넷)
SUBNET_PUBLIC_A=$(aws ec2 create-subnet \
  --vpc-id $VPC_ID \
  --cidr-block 10.0.1.0/24 \
  --availability-zone ap-northeast-2a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=Public-Subnet-AZ-A}]' \
  --query 'Subnet.SubnetId' --output text)

echo "Created subnet: $SUBNET_PUBLIC_A"

# 추가 서브넷들도 동일한 방식으로 생성...
```

### 실습 2: 보안 설정

#### 보안 그룹 생성 실습
```
1. ALB 보안 그룹 생성
   - Name: TechMart-ALB-SG
   - Description: Security group for Application Load Balancer
   - VPC: TechMart-VPC
   - 인바운드 규칙:
     * HTTP (80): 0.0.0.0/0
     * HTTPS (443): 0.0.0.0/0

2. 웹 서버 보안 그룹 생성
   - Name: TechMart-WebServer-SG
   - 인바운드 규칙:
     * HTTP (80): TechMart-ALB-SG
     * HTTPS (443): TechMart-ALB-SG
     * SSH (22): TechMart-Bastion-SG

3. 보안 그룹 체이닝 테스트
   # 보안 그룹 참조가 올바르게 작동하는지 확인
   # 각 계층 간 통신 테스트
```

#### IAM 역할 생성 실습
```
1. EC2 웹 서버 역할 생성
   - 역할 이름: TechMart-WebServer-Role
   - 신뢰 관계: EC2 서비스
   - 정책 연결:
     * CloudWatchAgentServerPolicy
     * AmazonS3ReadOnlyAccess

2. 커스텀 정책 생성
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::techmart-static-assets/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:ap-northeast-2:*:*"
    }
  ]
}
```

### 실습 3: 모니터링 설정

#### VPC Flow Logs 및 CloudWatch 설정
```
1. Flow Logs 활성화
   - 대상: VPC 레벨
   - 필터: All (Accept + Reject)
   - 목적지: CloudWatch Logs
   - 로그 그룹: /aws/vpc/techmart-flowlogs
   - 보존 기간: 7일

2. CloudWatch 대시보드 생성
   - 대시보드 이름: TechMart-Network-Dashboard
   - 위젯 구성:
     * NAT Gateway 트래픽
     * VPC Flow Logs 볼륨
     * 네트워크 연결 수

3. 기본 알림 설정
   - 높은 NAT 트래픽 알림
   - Flow Logs 중단 알림
   - 보안 이벤트 알림
```



---

## 📋 과제 진행 가이드라인 (15분)

### 진행 일정

#### 주간 일정
```
Day 5 (오늘): 과제 시작
- 요구사항 분석 및 설계
- VPC 및 기본 네트워크 구성
- 진행률: 30%

주말: 개별 작업
- 보안 설정 완료
- 모니터링 구성
- 문서화 작업
- 진행률: 80%

다음 주 월요일: 최종 제출
- 최종 검토 및 테스트
- 제출 문서 완성
- 강사 접근 권한 설정
- 진행률: 100%
```

### 제출 요구사항

#### 필수 제출 문서
```
1. 아키텍처 다이어그램
   - 네트워크 구성도
   - 보안 그룹 관계도
   - 트래픽 흐름도

2. 설정 문서
   - 리소스 목록 및 설정값
   - 보안 정책 설명
   - 모니터링 구성 내역

3. 테스트 결과
   - 네트워크 연결 테스트
   - 보안 설정 검증
   - 모니터링 동작 확인

4. 학습 보고서
   - 설계 결정 근거
   - 어려웠던 점과 해결 방법
   - 추가 개선 아이디어
```

### 참고 자료 및 제출 방법

#### 필수 참고 자료
```
1. AWS 아키텍처 센터 (필수)
   - URL: https://aws.amazon.com/ko/architecture/
   - 실제 고객 사례 및 아키텍처 패턴 참고
   - 이커머스 관련 아키텍처 우선 검토
   - Well-Architected Framework 적용 사례

2. AWS 공식 문서
   - VPC 사용자 가이드
   - EC2 사용자 가이드
   - RDS 사용자 가이드
   - 보안 모범 사례

3. Draw.io 템플릿
   - AWS 아키텍처 템플릿 활용
   - 아이콘 라이브러리 적극 활용
```

#### 과제 제출 방법
```
제출 이메일: niceguy61@naver.com

제출 파일:
1. 아키텍처 다이어그램 (PDF 또는 PNG)
   - Draw.io에서 작성한 ShopMart 아키텍처
   - 고해상도로 내보내기

2. 설계 문서 (Word 또는 PDF)
   - 설계 결정 근거
   - CIDR 할당 계획
   - 보안 그룹 설정 내역
   - 참고한 AWS 아키텍처 센터 사례

3. 실습 스크린샷
   - AWS 콘솔 주요 설정 화면
   - 리소스 생성 완료 화면

이메일 제목: [SAA-Week1] 이름_학번_아키텍처설계과제
예시: [SAA-Week1] 홍길동_2024001_아키텍처설계과제
```

#### 지원 채널
```
1. 이메일 문의: niceguy61@naver.com
   - 기술적 질문 및 과제 관련 문의
   - 24시간 내 답변 (평일 기준)

2. 카카오톡 오픈채팅
   - 실시간 질의응답
   - 동료 학습 및 정보 공유

3. 동료 학습 권장
   - 스터디 그룹 구성
   - 서로 아키텍처 리뷰 및 피드백
```

---

## 📝 핵심 정리

### 과제 성공 포인트
1. **요구사항 이해**: 비즈니스 요구사항을 기술적으로 해석
2. **체계적 설계**: 네트워크부터 보안까지 단계적 접근
3. **모범 사례 적용**: AWS Well-Architected 원칙 준수
4. **문서화**: 설계 결정의 근거와 과정 기록

### 평가 관점
- **기능성**: 요구사항 충족 여부
- **보안성**: 보안 모범 사례 적용
- **확장성**: 미래 성장 고려
- **경제성**: 비용 효율적 설계

### 학습 효과
- **실무 경험**: 실제 프로젝트와 유사한 경험
- **통합 사고**: 개별 서비스를 통합한 솔루션 설계
- **문제 해결**: 제약 조건 하에서 최적해 도출
- **커뮤니케이션**: 기술적 내용의 문서화 및 발표

---

## 🚀 과제 시작!

### 지금 시작할 일
1. **요구사항 재검토**: 비즈니스 시나리오 완전 이해
2. **설계 스케치**: 종이에 먼저 아키텍처 그려보기
3. **VPC 생성**: 기본 네트워크 인프라 구축 시작
4. **진행 상황 기록**: 각 단계별 스크린샷 및 메모

### 성공을 위한 팁
- **작은 단위로 진행**: 한 번에 모든 것을 하려 하지 말기
- **테스트 중심**: 각 단계마다 동작 확인
- **문서화 병행**: 나중에 몰아서 하지 말고 진행하면서 기록
- **도움 요청**: 막히면 주저하지 말고 질문하기

---

> 💡 **과제의 의미**: 이 과제는 단순한 실습이 아닙니다. 실제 기업에서 클라우드 인프라를 설계하고 구축하는 과정을 경험하는 소중한 기회입니다. 완벽하지 않아도 괜찮으니 최선을 다해 도전해보세요!

**화이팅! 🎯**
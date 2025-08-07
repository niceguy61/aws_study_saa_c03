# Day 4-5: SAA-C03 고급 서비스 심화 학습

## 🎯 학습 목표
- Route 53 고급 라우팅 정책 및 헬스 체크 완전 마스터
- KMS, ACM을 활용한 데이터 암호화 전략 수립
- SSE 암호화 옵션별 특징 및 선택 기준 이해
- Systems Manager를 통한 인프라 관리 자동화
- Trusted Advisor를 활용한 최적화 권장사항 적용
- **SAA-C03 시험 관련**: 고급 서비스 문제 완벽 대응

---

## 🌐 Route 53 고급 기능

### 1. 라우팅 정책 심화

#### 가중치 기반 라우팅 (Weighted Routing)
> **비유**: 트래픽을 여러 서버에 비율로 분배하는 로드 밸런서

```
사용 사례:
• A/B 테스트: 신규 버전에 10% 트래픽 할당
• 점진적 배포: 새 리전에 트래픽 점진적 증가
• 비용 최적화: 저렴한 리전에 더 많은 트래픽

설정 예시:
• 레코드 A: 가중치 70 (기존 서버)
• 레코드 B: 가중치 30 (신규 서버)
• 결과: 70:30 비율로 트래픽 분배
```

#### 지연시간 기반 라우팅 (Latency-based Routing)
```
작동 원리:
• 사용자 위치에서 각 리전까지의 지연시간 측정
• 가장 낮은 지연시간을 가진 리전으로 라우팅
• 실시간 네트워크 상황 반영

실제 사례:
• 서울 사용자 → ap-northeast-2 (20ms)
• 도쿄 사용자 → ap-northeast-1 (15ms)
• 싱가포르 사용자 → ap-southeast-1 (25ms)
```

#### 지리적 라우팅 (Geolocation Routing)
```
정책 우선순위:
1. 가장 구체적인 위치 (도시/주)
2. 국가 단위
3. 대륙 단위
4. 기본값 (Default)

규정 준수 사례:
• 유럽 사용자 → EU 리전 (GDPR 준수)
• 중국 사용자 → 중국 내 서버
• 미국 사용자 → 미국 리전
```

#### 다중값 응답 라우팅 (Multivalue Answer Routing)
```
특징:
• 최대 8개의 정상 레코드 반환
• 각 레코드에 헬스 체크 연결 가능
• 클라이언트가 여러 IP 중 선택

장점:
• 단순한 로드 밸런싱 효과
• 장애 시 자동 제외
• DNS 레벨에서의 고가용성
```

### 2. 헬스 체크 고급 설정

#### 헬스 체크 유형
```
HTTP/HTTPS 헬스 체크:
• 엔드포인트: 웹 서버, 로드 밸런서
• 체크 간격: 30초 또는 10초 (Fast)
• 실패 임계값: 3회 연속 실패 시 Unhealthy

TCP 헬스 체크:
• 포트 연결 가능 여부만 확인
• 웹 서버가 아닌 서비스에 적합
• 더 빠른 응답 시간

계산된 헬스 체크:
• 여러 헬스 체크 결과를 조합
• AND, OR, NOT 논리 연산 지원
• 복잡한 조건의 헬스 체크 구현
```

#### 실제 구현 예시
```json
{
  "Type": "HTTPS",
  "ResourcePath": "/health",
  "FullyQualifiedDomainName": "api.example.com",
  "Port": 443,
  "RequestInterval": 30,
  "FailureThreshold": 3,
  "SearchString": "OK",
  "CloudWatchAlarmRegion": "us-east-1",
  "InsufficientDataHealthStatus": "Failure"
}
```

---

## 🔐 AWS KMS (Key Management Service)

### 1. KMS 키 유형 및 관리

#### 고객 관리형 키 (Customer Managed Keys)
```
특징:
• 완전한 제어권 (생성, 삭제, 비활성화)
• 키 정책 및 IAM 정책으로 액세스 제어
• 키 순환 자동화 가능 (연 1회)
• CloudTrail로 모든 사용 기록 추적

비용:
• 키당 $1/월
• API 호출당 $0.03/10,000회
• 대용량 사용 시 할인 적용
```

#### AWS 관리형 키 (AWS Managed Keys)
```
특징:
• AWS 서비스별 자동 생성 (aws/s3, aws/rds 등)
• 키 정책 수정 불가
• 자동 키 순환 (3년마다)
• 추가 비용 없음 (API 호출 비용만)

제한사항:
• 삭제 불가
• 다른 계정과 공유 불가
• 키 정책 커스터마이징 불가
```

### 2. 키 정책 및 권한 관리

#### 키 정책 예시
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "Allow use of the key for encryption",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/EncryptionRole"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:DescribeKey"
      ],
      "Resource": "*"
    }
  ]
}
```

### 3. 크로스 계정 키 공유

#### 키 공유 설정
```json
{
  "Sid": "Allow external account access",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::999999999999:root"
  },
  "Action": [
    "kms:Decrypt",
    "kms:GenerateDataKey"
  ],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "s3.us-east-1.amazonaws.com"
    }
  }
}
```

---

## 📜 AWS Certificate Manager (ACM)

### 1. SSL/TLS 인증서 관리

#### 퍼블릭 인증서
```
특징:
• 무료 SSL/TLS 인증서 제공
• 자동 갱신 (60일 전 자동 갱신)
• 도메인 검증 (DV) 방식
• CloudFront, ALB, API Gateway 통합

지원 도메인:
• 단일 도메인: example.com
• 와일드카드: *.example.com
• 다중 도메인: example.com, api.example.com
```

#### 프라이빗 인증서
```
사용 사례:
• 내부 API 통신 암호화
• 마이크로서비스 간 통신
• VPN 클라이언트 인증
• 코드 서명

비용:
• Private CA: $400/월
• 인증서 발급: $0.75/개
• 대량 발급 시 할인
```

### 2. 인증서 검증 방법

#### DNS 검증
```
장점:
• 자동화 가능
• 와일드카드 인증서 지원
• 서버 접근 불필요

과정:
1. ACM이 CNAME 레코드 제공
2. Route 53에 레코드 추가
3. 자동 검증 완료
4. 인증서 발급
```

#### 이메일 검증
```
검증 이메일 주소:
• admin@example.com
• administrator@example.com
• hostmaster@example.com
• postmaster@example.com
• webmaster@example.com

제한사항:
• 수동 검증 필요
• 와일드카드 인증서 미지원
• 자동화 어려움
```

---

## 🔒 데이터 암호화 (SSE)

### 1. S3 서버 측 암호화 옵션

#### SSE-S3 (AES-256)
```
특징:
• AWS가 관리하는 키로 암호화
• 각 객체마다 고유한 키 사용
• 마스터 키로 객체 키 암호화
• 추가 비용 없음

설정:
• 기본 암호화로 설정 가능
• 버킷 정책으로 강제 가능
• 객체 업로드 시 헤더 지정
```

#### SSE-KMS
```
장점:
• 키 사용 감사 가능 (CloudTrail)
• 키 액세스 제어 세밀하게 설정
• 키 순환 자동화
• 크로스 계정 키 공유 가능

제한사항:
• API 호출 제한 (초당 5,500-30,000회)
• 추가 비용 발생
• 리전별 키 관리 필요

비용:
• KMS 키: $1/월
• API 호출: $0.03/10,000회
```

#### SSE-C (Customer-Provided Keys)
```
특징:
• 고객이 암호화 키 직접 제공
• AWS는 키를 저장하지 않음
• 매 요청마다 키 제공 필요
• 최고 수준의 키 제어

사용 사례:
• 규제 요구사항으로 키 직접 관리
• 기존 키 관리 시스템 활용
• 최대한의 보안 제어 필요
```

### 2. 암호화 옵션 선택 가이드

```
SSE-S3 선택 시나리오:
✅ 간단한 암호화 필요
✅ 추가 비용 부담 없이 암호화
✅ 키 관리 복잡성 최소화
✅ 기본 보안 요구사항 충족

SSE-KMS 선택 시나리오:
✅ 키 사용 감사 필요
✅ 세밀한 액세스 제어 필요
✅ 크로스 계정 키 공유
✅ 규정 준수 요구사항

SSE-C 선택 시나리오:
✅ 키 완전 제어 필요
✅ 기존 키 관리 시스템 활용
✅ 최고 수준 보안 요구
✅ 규제 요구사항으로 키 직접 관리
```

---

## 🛠️ AWS Systems Manager

### 1. Parameter Store

#### 파라미터 유형
```
String 파라미터:
• 일반 텍스트 값 저장
• 설정값, URL, 식별자 등
• 최대 4KB 크기

StringList 파라미터:
• 쉼표로 구분된 값들
• 서버 목록, 포트 번호 등
• 최대 4KB 크기

SecureString 파라미터:
• KMS로 암호화된 값
• 비밀번호, API 키 등
• 최대 4KB 크기
```

#### 계층적 파라미터 구조
```
파라미터 명명 규칙:
/myapp/dev/database/url
/myapp/dev/database/password
/myapp/prod/database/url
/myapp/prod/database/password

장점:
• 환경별 설정 분리
• 권한 관리 용이
• 배치 조회 가능
• 버전 관리 지원
```

### 2. Session Manager

#### 보안 원격 접속
```
특징:
• SSH 키 불필요
• 보안 그룹에서 22번 포트 열 필요 없음
• 모든 세션 로깅 가능
• IAM 기반 액세스 제어

요구사항:
• SSM Agent 설치 (Amazon Linux 2 기본 포함)
• IAM 역할: AmazonSSMManagedInstanceCore
• 인터넷 연결 또는 VPC 엔드포인트
```

#### 세션 로깅 설정
```json
{
  "schemaVersion": "1.0",
  "description": "Session Manager configuration",
  "sessionType": "Standard_Stream",
  "inputs": {
    "s3BucketName": "session-logs-bucket",
    "s3KeyPrefix": "session-logs/",
    "s3EncryptionEnabled": true,
    "cloudWatchLogGroupName": "/aws/sessionmanager/sessions",
    "cloudWatchEncryptionEnabled": true
  }
}
```

### 3. Patch Manager

#### 패치 그룹 관리
```
패치 그룹 구성:
• 태그 기반 그룹핑
• 환경별 패치 정책
• 유지보수 창 설정

패치 베이스라인:
• 승인된 패치 정의
• 자동 승인 규칙
• 거부 목록 관리
```

---

## 🔍 AWS Trusted Advisor

### 1. 권장사항 카테고리

#### 비용 최적화
```
주요 권장사항:
• 사용하지 않는 EBS 볼륨
• 유휴 RDS 인스턴스
• 사용률 낮은 EC2 인스턴스
• 예약 인스턴스 권장사항

절약 효과:
• 평균 10-30% 비용 절감
• 연간 수천 달러 절약 가능
• ROI 추적 및 보고
```

#### 성능
```
성능 개선 권장사항:
• EBS 볼륨 IOPS 최적화
• CloudFront 사용 권장
• RDS 읽기 복제본 권장
• EC2 인스턴스 크기 조정

모니터링 지표:
• CPU 사용률
• 네트워크 처리량
• 디스크 I/O
• 메모리 사용률
```

#### 보안
```
보안 권장사항:
• 보안 그룹 열린 포트 점검
• IAM 사용 권장
• MFA 활성화 권장
• 루트 액세스 키 사용 경고

규정 준수:
• 보안 모범 사례 준수
• 취약점 조기 발견
• 자동 알림 설정
```

#### 내결함성
```
고가용성 권장사항:
• Multi-AZ 배포 권장
• EBS 스냅샷 생성 권장
• Route 53 헬스 체크 설정
• Auto Scaling 그룹 설정

백업 및 복구:
• 정기적 백업 확인
• 복구 절차 검증
• 재해 복구 계획
```

### 2. Trusted Advisor API 활용

#### 프로그래밍 방식 접근
```python
import boto3

# Trusted Advisor 클라이언트 생성
support = boto3.client('support', region_name='us-east-1')

# 모든 체크 목록 조회
checks = support.describe_trusted_advisor_checks(language='en')

# 특정 체크 결과 조회
check_result = support.describe_trusted_advisor_check_result(
    checkId='Qch7DwouX1',  # 비용 최적화 체크 ID
    language='en'
)

# 체크 새로고침
support.refresh_trusted_advisor_check(checkId='Qch7DwouX1')
```

---

## 🎯 SAA-C03 시험 빈출 패턴

### Route 53 시험 문제 유형

#### 문제 1: 라우팅 정책 선택
```
시나리오: "A/B 테스트를 위해 신규 버전에 10% 트래픽을 보내려고 합니다."

정답: Weighted Routing Policy
해설: 가중치 기반 라우팅으로 트래픽 비율 제어 가능

함정 선택지:
❌ Latency-based: 지연시간 기반 라우팅
❌ Geolocation: 지리적 위치 기반 라우팅
❌ Failover: 장애 조치용 라우팅
```

#### 문제 2: 헬스 체크 설정
```
시나리오: "여러 리전의 웹 서버 상태를 모니터링하여 장애 시 자동 전환"

정답: Route 53 Health Check + Failover Routing
해설: 헬스 체크로 상태 모니터링, 장애 시 자동 전환

핵심 포인트:
• 헬스 체크 간격: 30초 (기본) 또는 10초 (Fast)
• 실패 임계값: 3회 연속 실패
• CloudWatch 알림 연동 가능
```

### KMS 시험 문제 유형

#### 문제 3: 암호화 키 선택
```
시나리오: "S3 객체 암호화 시 키 사용 감사가 필요하고, 크로스 계정 공유가 필요합니다."

정답: SSE-KMS with Customer Managed Key
해설: 
• CloudTrail로 키 사용 감사 가능
• 키 정책으로 크로스 계정 공유 가능
• 세밀한 액세스 제어 가능

함정 선택지:
❌ SSE-S3: 키 사용 감사 불가
❌ SSE-C: 크로스 계정 공유 복잡
❌ AWS Managed Key: 키 정책 수정 불가
```

### Systems Manager 시험 문제 유형

#### 문제 4: 보안 원격 접속
```
시나리오: "EC2 인스턴스에 SSH 키 없이 안전하게 접속하고 모든 세션을 로깅하려고 합니다."

정답: Systems Manager Session Manager
해설:
• SSH 키 불필요
• 보안 그룹에서 22번 포트 열 필요 없음
• CloudTrail 및 CloudWatch로 세션 로깅
• IAM 기반 액세스 제어

요구사항:
• SSM Agent 설치
• IAM 역할: AmazonSSMManagedInstanceCore
• 인터넷 연결 또는 VPC 엔드포인트
```

---

## 💡 실무 적용 시나리오

### 시나리오 1: 글로벌 웹 애플리케이션

#### 요구사항
```
• 전 세계 사용자 대상 서비스
• 지역별 최적 성능 제공
• 장애 시 자동 전환
• SSL/TLS 인증서 자동 관리
```

#### 솔루션 아키텍처
```
1. Route 53 설정:
   • Latency-based routing으로 최적 리전 선택
   • Health check로 리전별 상태 모니터링
   • Failover routing으로 장애 시 자동 전환

2. ACM 인증서:
   • 와일드카드 인증서 발급 (*.example.com)
   • DNS 검증으로 자동 갱신
   • CloudFront 및 ALB에 적용

3. 보안 설정:
   • KMS 고객 관리형 키로 데이터 암호화
   • Systems Manager로 설정 관리
   • Trusted Advisor로 지속적 최적화
```

### 시나리오 2: 엔터프라이즈 하이브리드 환경

#### 요구사항
```
• 온프레미스와 AWS 연동
• 중앙 집중식 설정 관리
• 보안 패치 자동화
• 규정 준수 모니터링
```

#### 솔루션 구성
```
1. Systems Manager 활용:
   • Parameter Store로 설정 중앙 관리
   • Session Manager로 보안 접속
   • Patch Manager로 패치 자동화

2. 암호화 전략:
   • KMS로 키 중앙 관리
   • 크로스 계정 키 공유
   • 키 순환 자동화

3. 모니터링 및 최적화:
   • Trusted Advisor로 권장사항 확인
   • CloudTrail로 모든 활동 감사
   • 정기적 보안 검토
```

---

## 📝 실습 가이드

### 실습 1: Route 53 고급 라우팅 설정

```bash
# 1. 헬스 체크 생성
aws route53 create-health-check \
    --caller-reference "health-check-$(date +%s)" \
    --health-check-config Type=HTTP,ResourcePath=/health,FullyQualifiedDomainName=api.example.com,Port=80,RequestInterval=30,FailureThreshold=3

# 2. 가중치 기반 레코드 생성
aws route53 change-resource-record-sets \
    --hosted-zone-id Z123456789 \
    --change-batch '{
        "Changes": [{
            "Action": "CREATE",
            "ResourceRecordSet": {
                "Name": "api.example.com",
                "Type": "A",
                "SetIdentifier": "Primary",
                "Weight": 70,
                "TTL": 300,
                "ResourceRecords": [{"Value": "1.2.3.4"}],
                "HealthCheckId": "health-check-id"
            }
        }]
    }'
```

### 실습 2: KMS 키 생성 및 정책 설정

```bash
# 1. 고객 관리형 키 생성
aws kms create-key \
    --description "Application encryption key" \
    --key-usage ENCRYPT_DECRYPT \
    --key-spec SYMMETRIC_DEFAULT

# 2. 키 별칭 생성
aws kms create-alias \
    --alias-name alias/app-encryption-key \
    --target-key-id key-id

# 3. 키 정책 설정
aws kms put-key-policy \
    --key-id key-id \
    --policy-name default \
    --policy file://key-policy.json
```

---

## 🔗 참고 자료

### AWS 공식 문서
- [Route 53 개발자 가이드](https://docs.aws.amazon.com/route53/)
- [KMS 개발자 가이드](https://docs.aws.amazon.com/kms/)
- [ACM 사용자 가이드](https://docs.aws.amazon.com/acm/)
- [Systems Manager 사용자 가이드](https://docs.aws.amazon.com/systems-manager/)
- [Trusted Advisor 가이드](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html)

### 모범 사례 가이드
- [AWS 보안 모범 사례](https://aws.amazon.com/architecture/security-identity-compliance/)
- [암호화 모범 사례](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/encryption-in-transit.html)
- [DNS 모범 사례](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/best-practices-dns.html)

---

## 📝 퀴즈

### 문제 1
회사에서 글로벌 웹 애플리케이션을 운영하며, 유럽 사용자는 GDPR 준수를 위해 반드시 EU 리전으로 라우팅되어야 합니다. 가장 적절한 Route 53 라우팅 정책은?

A) Latency-based routing
B) Weighted routing  
C) Geolocation routing
D) Multivalue answer routing

**정답: C) Geolocation routing**
**해설**: 지리적 위치 기반으로 특정 지역 사용자를 특정 리전으로 라우팅할 때 사용합니다.

### 문제 2
S3 객체 암호화 시 키 사용 내역을 감사하고, 다른 AWS 계정과 키를 공유해야 합니다. 가장 적절한 암호화 방법은?

A) SSE-S3
B) SSE-KMS with AWS managed key
C) SSE-KMS with customer managed key
D) SSE-C

**정답: C) SSE-KMS with customer managed key**
**해설**: 고객 관리형 KMS 키만이 키 정책 수정을 통한 크로스 계정 공유와 CloudTrail을 통한 키 사용 감사를 지원합니다.

### 문제 3
EC2 인스턴스에 SSH 키 없이 안전하게 접속하고 모든 세션을 로깅하려고 합니다. 가장 적절한 솔루션은?

A) EC2 Instance Connect
B) Systems Manager Session Manager
C) AWS Client VPN
D) Direct Connect

**정답: B) Systems Manager Session Manager**
**해설**: Session Manager는 SSH 키 없이 IAM 기반으로 안전한 접속을 제공하며, 모든 세션을 CloudTrail과 CloudWatch로 로깅할 수 있습니다.
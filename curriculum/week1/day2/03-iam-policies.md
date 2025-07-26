# Day 2-3: IAM 정책 설계

## 📚 학습 목표
- IAM 정책의 구조와 작성 방법 이해
- 관리형 정책과 인라인 정책의 차이점 파악
- JSON 정책 문서 작성 및 적용 실습
- 정책 시뮬레이터를 활용한 권한 테스트

---

## 🎓 정책 언어 이론적 배경 (15분)

### 접근 제어 정책 언어의 발전

#### 정책 언어 연구의 역사
```
1970년대: 단순 접근 제어 목록 (ACL)
- 주체-객체-권한의 3요소 모델
- 파일 시스템의 rwx 권한 모델

1980년대: 규칙 기반 정책 언어
- Prolog 기반 논리 규칙
- 복잡한 조건 표현 가능

1990년대: XML 기반 정책 언어
- XACML (eXtensible Access Control Markup Language)
- 표준화된 정책 교환 형식

2000년대: JSON 기반 정책 언어
- 웹 서비스 환경에 최적화
- 가독성과 파싱 효율성 향상
- AWS IAM 정책의 기반
```

#### 정책 언어 설계 원칙 (Jajodia & Sandhu, 1991)
```
1. 표현력 (Expressiveness):
   - 다양한 보안 요구사항 표현 가능
   - 복잡한 조건과 제약 지원

2. 안전성 (Safety):
   - 정책 충돌 방지
   - 예측 가능한 결과 보장

3. 효율성 (Efficiency):
   - 빠른 정책 평가
   - 확장 가능한 성능

4. 관리성 (Manageability):
   - 직관적인 정책 작성
   - 유지보수 용이성
```

#### AWS IAM 정책 언어의 특징
```
JSON 기반 구조:
- 웹 표준 준수
- 프로그래밍 언어 독립적
- 기계 판독 및 인간 가독성 균형

선언적 정책 (Declarative Policy):
- "무엇을" 허용/거부할지 명시
- "어떻게" 구현할지는 시스템이 결정
- 함수형 프로그래밍 패러다임 적용

정책 조합 의미론 (Policy Composition Semantics):
- 여러 정책의 결합 규칙 정의
- Deny 우선 원칙 (Explicit Deny Override)
- 최소 권한 기본값 (Default Deny)
```

---

## 📋 IAM 정책 구조 이해 (30분)

### 정책 = 권한 규칙서 (형식 언어 관점)

#### 정책의 기본 구조 (BNF 표기법 기반)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "StringEquals": {
          "s3:ExistingObjectTag/Department": "Finance"
        }
      }
    }
  ]
}
```

#### 구성 요소 설명 (정책 평가 이론 기반)
```
Version: 정책 언어 버전
- "2012-10-17" (현재 최신 버전)
- 하위 호환성 보장
- 정책 파서의 동작 방식 결정

Statement: 권한 규칙 배열 (논리곱 연산)
- 하나 이상의 권한 규칙 포함
- 모든 Statement가 평가됨
- 집합론적 합집합 연산 적용

Effect: 허용/거부 결정 (이진 논리)
- "Allow": 허용 (긍정 권한)
- "Deny": 거부 (부정 권한, 우선순위 높음)
- 정책 결합 시 Deny가 Allow를 무효화

Action: 수행할 작업 (API 동사)
- "s3:GetObject": S3 객체 읽기
- "ec2:DescribeInstances": EC2 인스턴스 조회
- "*": 모든 작업 (와일드카드 매칭)
- 정규표현식 패턴 매칭 지원

Resource: 대상 리소스 (URI 기반 식별)
- ARN (Amazon Resource Name) 형식
- 계층적 네임스페이스 구조
- "*": 모든 리소스 (전역 매칭)
- 패턴 매칭 및 변수 치환 지원

Condition: 추가 조건 (술어 논리)
- 1차 논리 술어 표현
- 컨텍스트 기반 동적 평가
- 시간, IP, 태그 등 환경 속성
- 논리 연산자 (AND, OR, NOT) 지원
```

#### 정책 평가 알고리즘 (PDP: Policy Decision Point)
```
1. 요청 컨텍스트 수집:
   - 주체 (Subject): 누가
   - 객체 (Object): 무엇을
   - 동작 (Action): 어떻게
   - 환경 (Environment): 언제, 어디서

2. 적용 가능한 정책 식별:
   - 주체와 연결된 모든 정책 수집
   - 리소스 기반 정책 포함

3. 정책 평가 (순서 중요):
   - Explicit Deny 확인 (최우선)
   - Explicit Allow 확인
   - Default Deny 적용 (기본값)

4. 최종 결정:
   - PERMIT, DENY, NOT_APPLICABLE
   - 감사 로그 생성 (CloudTrail)
```

---

## 🔍 정책 유형별 특징 (30분)

### 1. AWS 관리형 정책

#### 특징
```
AWS에서 제공:
- AWS가 생성하고 관리
- 일반적인 사용 사례 커버
- 자동 업데이트
- 버전 관리 자동

장점:
- 즉시 사용 가능
- 모범 사례 적용
- 유지보수 불필요

단점:
- 세밀한 제어 어려움
- 과도한 권한 부여 가능
```

#### 주요 AWS 관리형 정책
```
PowerUserAccess:
- 거의 모든 서비스 접근
- IAM 관리 권한 제외
- 개발자에게 적합

ReadOnlyAccess:
- 모든 서비스 읽기 권한
- 생성/수정/삭제 불가
- 감사자, 모니터링용

AmazonS3FullAccess:
- S3 완전 관리 권한
- 모든 버킷과 객체 접근

AmazonEC2ReadOnlyAccess:
- EC2 서비스 읽기 전용
- 인스턴스 조회만 가능
```

### 2. 고객 관리형 정책

#### 특징
```
사용자가 생성:
- 특정 요구사항에 맞춤
- 세밀한 권한 제어
- 재사용 가능

장점:
- 최소 권한 원칙 적용
- 비즈니스 요구사항 반영
- 버전 관리 가능

단점:
- 작성 복잡성
- 유지보수 필요
- 전문 지식 요구
```

### 3. 인라인 정책

#### 특징
```
직접 연결:
- 특정 사용자/그룹/역할에만 연결
- 일대일 관계
- 재사용 불가

사용 사례:
- 특수한 일회성 권한
- 임시 권한 부여
- 매우 제한적 접근

주의사항:
- 관리 복잡성 증가
- 권한 추적 어려움
- 일반적으로 비추천
```

---

## ✍️ JSON 정책 작성 실습 (45분)

### 실습 1: S3 버킷 읽기 전용 정책

#### 시나리오
```
요구사항:
- 특정 S3 버킷의 객체만 읽기 가능
- 다른 버킷 접근 불가
- 객체 업로드/삭제 불가
```

#### 정책 작성
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::company-documents",
        "arn:aws:s3:::company-documents/*"
      ]
    }
  ]
}
```

#### 실습 과정
```
1단계: 정책 생성
- IAM → Policies → "Create policy"
- JSON 탭 선택
- 위 정책 내용 입력

2단계: 정책 검토
- Policy name: S3-CompanyDocuments-ReadOnly
- Description: 회사 문서 버킷 읽기 전용 접근

3단계: 정책 생성 완료
- "Create policy" 클릭
- 정책 목록에서 확인
```

### 실습 2: EC2 개발 환경 관리 정책

#### 시나리오
```
요구사항:
- 개발용 EC2 인스턴스만 관리
- 태그가 "Environment=Development"인 인스턴스만
- 프로덕션 인스턴스 접근 불가
```

#### 정책 작성
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeKeyPairs",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances",
        "ec2:RebootInstances"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/Environment": "Development"
        }
      }
    }
  ]
}
```

### 실습 3: 시간 제한 접근 정책

#### 시나리오
```
요구사항:
- 업무 시간에만 접근 가능 (09:00-18:00)
- 주말 접근 불가
- 특정 IP 대역에서만 접근
```

#### 정책 작성
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "DateGreaterThan": {
          "aws:CurrentTime": "09:00Z"
        },
        "DateLessThan": {
          "aws:CurrentTime": "18:00Z"
        },
        "ForAllValues:StringEquals": {
          "aws:RequestedRegion": "ap-northeast-2"
        },
        "IpAddress": {
          "aws:SourceIp": "203.0.113.0/24"
        }
      }
    }
  ]
}
```

---

## 🧪 정책 시뮬레이터 활용 (30분)

### IAM Policy Simulator란?

#### 기능
```
정책 테스트:
- 실제 실행 없이 권한 확인
- 여러 정책 조합 테스트
- 조건부 접근 시뮬레이션

장점:
- 안전한 테스트 환경
- 실시간 결과 확인
- 디버깅 정보 제공
```

### 실습: 정책 시뮬레이터 사용

#### 1단계: 시뮬레이터 접속
```
URL: https://policysim.aws.amazon.com/
또는: IAM 콘솔 → Policy simulator
```

#### 2단계: 사용자/역할 선택
```
테스트 대상:
- 앞서 생성한 개발자 사용자 선택
- 또는 특정 역할 선택
```

#### 3단계: 서비스 및 작업 선택
```
테스트할 작업:
- Service: Amazon S3
- Action: GetObject
- Resource: arn:aws:s3:::company-documents/test.txt
```

#### 4단계: 시뮬레이션 실행
```
결과 확인:
- Allowed/Denied 결과
- 적용된 정책 목록
- 거부 이유 (있는 경우)
```

---

## 🔒 정책 보안 모범 사례 (30분)

### 1. 최소 권한 원칙

#### 구현 방법
```
단계적 접근:
1. 필요한 최소 권한부터 시작
2. 사용자 요청 시 점진적 확대
3. 정기적 권한 검토 및 정리

예시:
- 처음: ReadOnlyAccess
- 필요 시: 특정 서비스 쓰기 권한 추가
- 검토: 실제 사용하지 않는 권한 제거
```

### 2. 조건부 접근 활용

#### 보안 강화 조건
```
시간 기반:
- 업무 시간에만 접근
- 특정 날짜 범위 제한

위치 기반:
- 특정 IP 대역에서만
- 특정 국가에서만

MFA 기반:
- 중요 작업 시 MFA 필수
- 관리자 권한 시 MFA 필수
```

#### 조건 예시
```json
{
  "Condition": {
    "Bool": {
      "aws:MultiFactorAuthPresent": "true"
    },
    "NumericLessThan": {
      "aws:MultiFactorAuthAge": "3600"
    },
    "IpAddress": {
      "aws:SourceIp": "203.0.113.0/24"
    }
  }
}
```

### 3. 정책 버전 관리

#### 관리 전략
```
버전 관리:
- 정책 변경 시 새 버전 생성
- 이전 버전 백업 유지
- 변경 사유 문서화

롤백 계획:
- 문제 발생 시 이전 버전 복원
- 테스트 환경에서 먼저 검증
- 단계적 배포
```

---

## 📊 정책 관리 및 모니터링 (15분)

### Access Analyzer 활용

#### 기능
```
정책 분석:
- 과도한 권한 식별
- 사용하지 않는 권한 탐지
- 외부 접근 권한 분석

권장사항:
- 정책 최적화 제안
- 보안 위험 알림
- 규정 준수 확인
```

### CloudTrail을 통한 권한 사용 추적

#### 모니터링 항목
```
권한 사용 패턴:
- 자주 사용하는 권한
- 사용하지 않는 권한
- 실패한 권한 요청

보안 이벤트:
- 권한 상승 시도
- 비정상적 접근 패턴
- 새로운 권한 부여
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### IAM 정책 구조 (필수 암기)
```
JSON 정책 문서 구조:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow" | "Deny",
      "Action": "service:action",
      "Resource": "arn:aws:service:region:account:resource",
      "Condition": { "조건연산자": { "조건키": "값" } }
    }
  ]
}

정책 요소:
- Version: 정책 언어 버전 (2012-10-17 권장)
- Statement: 권한 명세 배열
- Effect: Allow 또는 Deny
- Action: 허용/거부할 작업
- Resource: 대상 리소스 ARN
- Condition: 조건부 권한 (선택사항)
```

#### 정책 유형 (시험 빈출)
1. **AWS 관리형 정책**
   - AWS에서 생성 및 관리
   - 버전 관리 지원
   - 여러 사용자/그룹/역할에 연결 가능

2. **고객 관리형 정책**
   - 고객이 생성 및 관리
   - 버전 관리 지원
   - 재사용 가능

3. **인라인 정책**
   - 단일 사용자/그룹/역할에 직접 연결
   - 버전 관리 미지원
   - 일대일 관계

#### 정책 평가 로직 (시험 출제)
1. **기본 거부**: 명시적 허용이 없으면 거부
2. **명시적 거부**: Deny가 있으면 항상 거부
3. **명시적 허용**: Allow가 있고 Deny가 없으면 허용
4. **조건 평가**: Condition이 있으면 조건 만족 시에만 적용

---

## 📝 핵심 정리

### IAM 정책 설계 원칙
1. **최소 권한**: 필요한 최소한의 권한만 부여
2. **명시적 허용**: 기본은 거부, 필요한 것만 허용
3. **조건부 접근**: 시간, 위치, MFA 등 조건 활용
4. **정기적 검토**: 권한 사용 현황 정기 점검

### 정책 유형 선택 가이드
- **AWS 관리형**: 일반적인 사용 사례, 빠른 구현
- **고객 관리형**: 세밀한 제어, 재사용 필요
- **인라인**: 특수한 일회성 권한, 최소 사용

### 정책 작성 팁
- **명확한 리소스 지정**: 와일드카드(*) 최소 사용
- **조건 활용**: 보안 강화를 위한 조건부 접근
- **테스트**: 정책 시뮬레이터로 사전 검증
- **문서화**: 정책 목적과 변경 이력 기록

---

## 🤔 토론 주제

1. **정책 설계 시 보안과 편의성의 균형점은?**
   - 너무 제한적 vs 너무 관대한 권한

2. **조건부 접근 정책의 실제 적용 사례는?**
   - 업무 환경에서 활용 가능한 조건들

---

## 📚 다음 시간 예고

**MFA 및 보안 강화**
- 다중 인증(MFA) 설정 및 관리
- 액세스 키 로테이션
- IAM 모범 사례 적용
- 보안 강화 실습

---

## 📖 참고 자료

### 📚 학술 자료 및 정책 연구
- [Policy Languages for Access Control - ACM](https://dl.acm.org/doi/10.1145/3236009) - 접근 제어 정책 언어 연구
- [Attribute-Based Access Control (ABAC) - NIST](https://csrc.nist.gov/publications/detail/sp/800-162/final) - 속성 기반 접근 제어
- [Policy Composition and Conflict Resolution](https://ieeexplore.ieee.org/document/8675906) - 정책 구성 및 충돌 해결
- [Fine-Grained Access Control Systems](https://www.sans.org/white-papers/36827/) - 세밀한 접근 제어 시스템

### 🏢 AWS 공식 문서
- [IAM 정책 및 권한](https://docs.aws.amazon.com/iam/latest/userguide/access_policies.html) - 정책 개요 및 유형
- [IAM JSON 정책 요소 참조](https://docs.aws.amazon.com/iam/latest/userguide/reference_policies_elements.html) - JSON 정책 구문
- [IAM 정책 예시 모음](https://docs.aws.amazon.com/iam/latest/userguide/access_policies_examples.html) - 실제 정책 예시
- [IAM 정책 시뮬레이터](https://docs.aws.amazon.com/iam/latest/userguide/access_policies_testing-policies.html) - 정책 테스트 도구
- [IAM 정책 생성기](https://awspolicygen.s3.amazonaws.com/policygen.html) - 정책 자동 생성 도구
- [조건부 접근 정책](https://docs.aws.amazon.com/iam/latest/userguide/reference_policies_condition-keys.html) - 조건 키 참조
- [리소스 기반 정책](https://docs.aws.amazon.com/iam/latest/userguide/access_policies_identity-vs-resource.html) - 신원 vs 리소스 정책

### 🔍 정책 분석 및 최적화 도구
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) - 정책 분석 도구
- [AWS Policy Generator](https://awspolicygen.s3.amazonaws.com/policygen.html) - 정책 생성 도구
- [IAM Policy Simulator](https://policysim.aws.amazon.com/) - 정책 시뮬레이터
- [AWS CloudFormation IAM 템플릿](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-iam-policy.html) - 인프라 코드로 정책 관리

---

> 💡 **오늘의 핵심**: IAM 정책은 AWS 보안의 핵심입니다. JSON 형태의 정책 문서를 통해 세밀한 권한 제어가 가능하며, 최소 권한 원칙과 조건부 접근을 활용하여 보안을 강화할 수 있습니다!
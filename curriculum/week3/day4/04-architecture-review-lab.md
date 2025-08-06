# 🔍 Day 4-4: 아키텍처 리뷰 실습

## 📚 학습 목표
- Well-Architected Tool을 활용한 체계적 아키텍처 리뷰 방법 습득
- 동료 평가를 통한 아키텍처 개선점 도출 능력 개발
- 실제 아키텍처의 강점과 약점 분석 기법 학습
- **SAA-C03 시험 관련**: 아키텍처 평가 및 개선 권장사항 도출 능력

---

## 🛠️ Well-Architected Tool 실습

![Architecture Review](images/architecture-review.svg)

### Tool 개요 및 접근
**강사 시연 내용:**

#### 1. Well-Architected Tool 접속
```
접속 경로:
AWS 콘솔 → Well-Architected Tool → Define workload

워크로드 정의:
- 워크로드 이름: "E-commerce Platform"
- 설명: "온라인 쇼핑몰 플랫폼"
- 환경: Production
- 리전: ap-northeast-2 (Seoul)
- 산업: Retail
```

#### 2. 워크로드 정보 입력
```
아키텍처 개요:
- 사용자: 일일 10만명
- 트래픽 패턴: 피크 시간 20배 증가
- 가용성 요구사항: 99.99%
- 글로벌 서비스: 아시아 태평양 지역

현재 아키텍처:
- Frontend: React SPA on S3 + CloudFront
- Backend: ECS on Fargate + ALB
- Database: RDS MySQL Multi-AZ
- Cache: ElastiCache Redis
- Storage: S3 for images and logs
```

---

## 📊 기둥별 리뷰 실습

### 1. 운영 우수성 (Operational Excellence) 리뷰

#### 핵심 질문 및 평가
**강사 설명 포인트:**
```
질문 1: "운영 절차를 코드로 수행하고 있습니까?"
현재 상태: 부분적 구현
- ✅ Infrastructure as Code (CloudFormation)
- ❌ 수동 배포 프로세스
- ❌ 설정 관리 자동화 부족

개선 권장사항:
• CI/CD 파이프라인 구축 (CodePipeline + CodeDeploy)
• 설정 관리 자동화 (Systems Manager Parameter Store)
• 배포 자동화 및 롤백 전략

질문 2: "운영 이벤트에 대응할 준비가 되어 있습니까?"
현재 상태: 미흡
- ❌ 런북(Runbook) 부재
- ❌ 장애 대응 절차 미정의
- ❌ 정기적인 장애 훈련 부족

개선 권장사항:
• 운영 런북 작성 및 자동화
• 장애 대응 절차 문서화
• Game Days 정기 실시
```

#### 위험도 평가
```
High Risk Issues (HRI):
• 수동 배포로 인한 인적 오류 가능성
• 장애 대응 절차 부재로 복구 시간 지연

Medium Risk Issues (MRI):
• 모니터링 대시보드 부족
• 로그 분석 도구 미구축

개선 우선순위:
1. CI/CD 파이프라인 구축 (즉시)
2. 모니터링 대시보드 구축 (1개월)
3. 장애 대응 절차 수립 (2개월)
```

### 2. 보안 (Security) 리뷰

#### 핵심 질문 및 평가
**강사 설명 포인트:**
```
질문 1: "자격 증명을 안전하게 관리하고 있습니까?"
현재 상태: 부분적 구현
- ✅ IAM 역할 사용
- ❌ 과도한 권한 부여
- ❌ 정기적인 권한 검토 부족

개선 권장사항:
• 최소 권한 원칙 적용
• IAM Access Analyzer 활용
• 정기적인 권한 감사 (분기별)

질문 2: "데이터를 분류하고 보호하고 있습니까?"
현재 상태: 미흡
- ✅ 전송 중 암호화 (HTTPS)
- ❌ 저장 시 암호화 미적용
- ❌ 데이터 분류 체계 부재

개선 권장사항:
• RDS 암호화 활성화
• S3 버킷 암호화 설정
• 데이터 분류 정책 수립
```

#### 보안 개선 로드맵
```
즉시 실행 (High Priority):
• RDS 및 S3 암호화 활성화
• 과도한 IAM 권한 제거
• Security Groups 최소화

1개월 내 (Medium Priority):
• WAF 규칙 강화
• GuardDuty 활성화
• Config 규칙 설정

3개월 내 (Low Priority):
• 데이터 분류 체계 구축
• 보안 교육 프로그램
• 정기적인 보안 감사
```

### 3. 안정성 (Reliability) 리뷰

#### 핵심 질문 및 평가
**강사 설명 포인트:**
```
질문 1: "장애 복구 절차를 테스트하고 검증하고 있습니까?"
현재 상태: 미흡
- ✅ RDS Multi-AZ 구성
- ❌ 장애 복구 테스트 부족
- ❌ RTO/RPO 목표 미정의

개선 권장사항:
• 재해 복구 계획 수립
• 정기적인 장애 복구 테스트
• RTO/RPO 목표 설정 및 측정

질문 2: "변경 사항을 모니터링하고 있습니까?"
현재 상태: 부분적 구현
- ✅ CloudWatch 기본 메트릭
- ❌ 사용자 정의 메트릭 부족
- ❌ 알림 체계 미흡

개선 권장사항:
• 비즈니스 메트릭 모니터링
• 알림 임계값 최적화
• 대시보드 구축
```

#### 안정성 개선 계획
```
Multi-AZ 확장:
• ECS 서비스를 3개 AZ에 분산
• ElastiCache 클러스터 모드 활성화
• ALB를 여러 AZ에 배치

백업 전략:
• RDS 자동 백업 7일 보관
• S3 Cross-Region Replication
• 애플리케이션 데이터 백업 자동화

모니터링 강화:
• 사용자 정의 메트릭 추가
• 알림 규칙 세분화
• 대시보드 구축 및 공유
```

### 4. 성능 효율성 (Performance Efficiency) 리뷰

#### 핵심 질문 및 평가
**강사 설명 포인트:**
```
질문 1: "컴퓨팅 리소스를 효율적으로 사용하고 있습니까?"
현재 상태: 개선 필요
- ✅ Auto Scaling 구성
- ❌ 인스턴스 타입 최적화 부족
- ❌ 성능 모니터링 미흡

개선 권장사항:
• Compute Optimizer 활용
• 워크로드별 인스턴스 타입 최적화
• 성능 테스트 정기 실시

질문 2: "데이터베이스 성능을 최적화하고 있습니까?"
현재 상태: 부분적 구현
- ✅ ElastiCache 사용
- ❌ 읽기 복제본 미사용
- ❌ 쿼리 성능 모니터링 부족

개선 권장사항:
• RDS 읽기 복제본 추가
• Performance Insights 활성화
• 쿼리 최적화 및 인덱스 튜닝
```

#### 성능 최적화 로드맵
```
즉시 개선:
• CloudFront 캐시 정책 최적화
• ElastiCache TTL 조정
• 데이터베이스 연결 풀링

1개월 내:
• RDS 읽기 복제본 구성
• CDN 캐시 히트율 개선
• 이미지 최적화 (WebP 포맷)

3개월 내:
• 성능 테스트 자동화
• A/B 테스트 플랫폼 구축
• 실시간 성능 모니터링
```

### 5. 비용 최적화 (Cost Optimization) 리뷰

#### 핵심 질문 및 평가
**강사 설명 포인트:**
```
질문 1: "사용량을 모니터링하고 비용을 추적하고 있습니까?"
현재 상태: 미흡
- ❌ 비용 모니터링 도구 미사용
- ❌ 리소스 태깅 불완전
- ❌ 예산 알림 미설정

개선 권장사항:
• Cost Explorer 정기 검토
• 리소스 태깅 정책 수립
• AWS Budgets 알림 설정

질문 2: "적절한 크기의 리소스를 사용하고 있습니까?"
현재 상태: 개선 필요
- ❌ 과도한 프로비저닝
- ❌ Reserved Instance 미사용
- ❌ Spot Instance 미활용

개선 권장사항:
• Right Sizing 분석 및 적용
• Reserved Instance 구매 계획
• 개발/테스트 환경 Spot Instance 활용
```

#### 비용 최적화 계획
```
즉시 절감 (30% 목표):
• 미사용 리소스 정리
• Reserved Instance 구매
• S3 Intelligent-Tiering 적용

중장기 절감 (추가 20% 목표):
• Spot Instance 활용 확대
• 개발 환경 스케줄링
• 데이터 전송 비용 최적화

예상 월 절감액:
• 현재 비용: $15,000
• 최적화 후: $7,500 (50% 절감)
• 연간 절감액: $90,000
```

---

## 🎯 실습 시나리오: 문제 상황 분석

### 시나리오 1: 성능 저하 문제
**강사 설명 포인트:**
```
상황:
- 최근 2주간 응답시간이 3초에서 8초로 증가
- 사용자 불만 급증
- 트래픽은 평소와 동일한 수준

Well-Architected 관점 분석:

1. 성능 효율성 관점:
   문제: 데이터베이스 CPU 사용률 90% 지속
   원인: 비효율적인 쿼리, 인덱스 부족
   해결: 쿼리 최적화, 읽기 복제본 추가

2. 안정성 관점:
   문제: 단일 데이터베이스 인스턴스 의존
   원인: 확장성 부족
   해결: 읽기 복제본, 캐싱 전략 강화

3. 비용 최적화 관점:
   문제: 과도한 인스턴스 크기 사용
   원인: Right Sizing 미적용
   해결: 적절한 인스턴스 타입 선택
```

### 시나리오 2: 보안 사고 발생
**강사 설명 포인트:**
```
상황:
- 무단 접근으로 고객 데이터 유출 의심
- 관리자 계정 비정상 활동 탐지
- 규제 기관 보고 필요

Well-Architected 관점 분석:

1. 보안 관점:
   문제: 과도한 권한 부여, MFA 미적용
   원인: 최소 권한 원칙 미준수
   해결: IAM 정책 재검토, MFA 강제 적용

2. 운영 우수성 관점:
   문제: 보안 사고 대응 절차 부재
   원인: 사고 대응 계획 미수립
   해결: 사고 대응 절차 수립, 정기 훈련

3. 안정성 관점:
   문제: 로그 모니터링 부족
   원인: 보안 이벤트 탐지 체계 미흡
   해결: CloudTrail, GuardDuty 활성화
```

---

## 📋 동료 리뷰 실습

### 리뷰 체크리스트
**학생 활동:**
```
팀 구성: 4-5명씩 그룹 구성
리뷰 대상: 각 팀의 아키텍처 설계안
리뷰 시간: 팀당 30분 (발표 15분 + 질의응답 15분)

리뷰 항목:
□ 비즈니스 요구사항 충족도
□ Well-Architected 5개 기둥 준수
□ 확장성 및 가용성 고려
□ 보안 모범 사례 적용
□ 비용 효율성
□ 운영 복잡성
```

### 리뷰 템플릿
```
아키텍처 리뷰 보고서

1. 개요
   - 워크로드명:
   - 리뷰 일자:
   - 리뷰어:

2. 강점 (Strengths)
   - 잘 설계된 부분
   - 모범 사례 적용 사례
   - 혁신적인 접근법

3. 개선 영역 (Areas for Improvement)
   - 위험도별 분류 (High/Medium/Low)
   - 구체적인 개선 방안
   - 예상 효과

4. 권장사항 (Recommendations)
   - 우선순위별 액션 아이템
   - 구현 일정
   - 필요 리소스

5. 다음 단계 (Next Steps)
   - 후속 리뷰 일정
   - 진행 상황 추적 방법
   - 성공 지표 정의
```

---

## 🎯 SAA-C03 시험 관련 핵심 포인트

### 아키텍처 평가 문제 유형

#### 유형 1: 개선 권장사항 문제
**문제**: 현재 아키텍처에서 가장 우선적으로 개선해야 할 부분은?

```
시나리오: 단일 AZ에 배포된 웹 애플리케이션
현재 문제: 가용성 99.5% (목표: 99.9%)

A) 더 큰 인스턴스 타입 사용
B) Multi-AZ 배포로 변경
C) 캐싱 계층 추가
D) 로드 밸런서 추가

정답: B) Multi-AZ 배포로 변경
해설: 가용성 개선을 위해서는 단일 장애점 제거가 최우선
```

#### 유형 2: 비용 최적화 문제
**문제**: 예측 가능한 워크로드의 비용을 최적화하는 방법은?

```
시나리오: 24/7 운영되는 웹 서버
현재: On-Demand 인스턴스 사용
월 비용: $1,000

A) Spot Instance로 변경
B) Reserved Instance 구매
C) 더 작은 인스턴스 사용
D) Auto Scaling 적용

정답: B) Reserved Instance 구매
해설: 예측 가능한 워크로드는 RI로 최대 75% 절감 가능
```

### 시험 준비 팁
```
핵심 암기 사항:
• Well-Architected 5개 기둥별 주요 원칙
• 각 기둥별 대표적인 개선 방안
• 위험도 평가 기준 (High/Medium/Low)
• 일반적인 아키텍처 안티패턴

문제 해결 접근법:
1. 현재 상황 파악 (문제점 식별)
2. 비즈니스 요구사항 확인
3. Well-Architected 관점에서 분석
4. 우선순위 기반 해결책 선택
5. 트레이드오프 고려
```

---

## 💡 실무 적용 가이드

### 정기적인 아키텍처 리뷰 프로세스
```
월간 리뷰:
• 성능 메트릭 검토
• 비용 분석 및 최적화
• 보안 이벤트 검토

분기별 리뷰:
• Well-Architected Tool 재평가
• 아키텍처 개선 계획 수립
• 팀 교육 및 지식 공유

연간 리뷰:
• 전체 아키텍처 재설계 검토
• 기술 스택 업데이트 계획
• 장기 로드맵 수립
```

### 리뷰 결과 추적 방법
```
KPI 대시보드:
• 가용성 SLA 달성률
• 평균 응답시간
• 월간 비용 변화
• 보안 사고 건수
• 배포 성공률

개선 진행 상황:
• 액션 아이템 완료율
• 위험도 감소 추이
• ROI 측정
• 팀 만족도 조사
```

---

## 🔗 참고 자료

### AWS Well-Architected 리소스
- [Well-Architected Tool](https://console.aws.amazon.com/wellarchitected/)
- [Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Well-Architected 백서](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

### 아키텍처 리뷰 도구
- [AWS Trusted Advisor](https://aws.amazon.com/support/trusted-advisor/)
- [AWS Config](https://aws.amazon.com/config/)
- [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)

### 시험 준비 자료
- [SAA-C03 시험 가이드](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf)
- [AWS 아키텍처 모범 사례](https://aws.amazon.com/architecture/reference-architecture-diagrams/)
- [Well-Architected 파트너 프로그램](https://aws.amazon.com/architecture/well-architected/partners/)

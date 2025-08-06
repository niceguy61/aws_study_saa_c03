# 📝 3주차 주간 과제: 스타트업 성장 단계별 아키텍처 최적화

## 🎯 과제 개요

### 과제 목표
실제 스타트업이 성장하면서 겪는 아키텍처 변화와 비용 최적화 과정을 시뮬레이션하여, AWS Well-Architected Framework를 실무에 적용하는 능력을 기릅니다.

### 시나리오 설정
**회사명**: "TechStart"  
**업종**: 온라인 교육 플랫폼  
**서비스**: 동영상 강의 스트리밍 + 실시간 화상 수업

---

## 📈 성장 단계별 요구사항

### 1단계: MVP (Minimum Viable Product) - 창업 초기
```
비즈니스 상황:
- 창업 자금: $50,000
- 목표 사용자: 1,000명
- 월 예상 수익: $5,000
- 개발팀: 3명 (풀스택 개발자)

기술적 요구사항:
- 기본적인 사용자 인증
- 동영상 업로드 및 스트리밍
- 간단한 결제 시스템
- 기본적인 사용자 대시보드

제약 조건:
- 월 AWS 비용 < $500
- 개발 기간: 3개월
- 24/7 운영 불필요 (업무시간만)
- 한국 사용자만 대상
```

### 2단계: 성장기 - 시리즈 A 투자 후
```
비즈니스 상황:
- 투자 유치: $2,000,000
- 목표 사용자: 50,000명
- 월 예상 수익: $100,000
- 개발팀: 15명 (프론트엔드, 백엔드, DevOps 분리)

기술적 요구사항:
- 실시간 화상 수업 기능
- 개인화 추천 시스템
- 모바일 앱 지원
- 고급 분석 대시보드
- 99.9% 가용성 SLA
- 아시아 태평양 지역 확장

제약 조건:
- 월 AWS 비용 < $15,000
- 개발 속도 향상 필요
- 24/7 운영 필수
- 다국어 지원 (한국어, 영어, 일본어)
```

### 3단계: 확장기 - 글로벌 진출
```
비즈니스 상황:
- 시리즈 B 투자: $10,000,000
- 목표 사용자: 500,000명
- 월 예상 수익: $2,000,000
- 개발팀: 50명 (마이크로서비스 팀별 구성)

기술적 요구사항:
- AI 기반 학습 분석
- 실시간 협업 도구
- 기업 고객 대상 B2B 서비스
- 고급 보안 및 규정 준수
- 99.99% 가용성 SLA
- 글로벌 서비스 (미국, 유럽, 아시아)

제약 조건:
- 월 AWS 비용 < $100,000
- 엄격한 데이터 보호 규정 준수
- 지역별 데이터 주권 요구사항
- 실시간 글로벌 동기화
```

---

## 📋 과제 수행 단계

### Step 1: 1단계 MVP 아키텍처 설계 (40점)

#### 1.1 서버리스 우선 아키텍처 설계
**요구사항:**
```
필수 구현 사항:
□ 사용자 인증 시스템 (Cognito)
□ 동영상 스트리밍 (S3 + CloudFront)
□ 결제 처리 (Stripe 연동)
□ 사용자 대시보드 (React SPA)
□ 기본 API (Lambda + API Gateway)

비용 제약:
- 월 $500 이하로 설계
- 서버리스 우선 접근
- 개발 환경 비용 최소화
```

#### 1.2 아키텍처 다이어그램 작성
**제출 형식:**
- AWS 아키텍처 다이어그램 (draw.io 또는 Lucidchart)
- 각 서비스별 예상 비용 계산서
- Well-Architected 5개 기둥 관점에서 설계 근거 설명

#### 1.3 비용 분석 및 최적화
**분석 항목:**
```
서비스별 예상 비용:
□ Lambda 실행 비용
□ API Gateway 호출 비용
□ S3 스토리지 및 전송 비용
□ CloudFront CDN 비용
□ DynamoDB 읽기/쓰기 비용
□ Cognito 사용자 비용

최적화 전략:
□ Free Tier 최대 활용
□ 개발 환경 스케줄링
□ 불필요한 서비스 제거
□ 비용 모니터링 설정
```

### Step 2: 2단계 성장기 아키텍처 전환 (35점)

#### 2.1 확장성 및 가용성 개선
**요구사항:**
```
아키텍처 변화:
□ 서버리스 → 컨테이너 기반 (ECS/EKS)
□ 단일 리전 → Multi-AZ 배포
□ 기본 모니터링 → 고급 관찰 가능성
□ 수동 배포 → CI/CD 파이프라인

새로운 기능:
□ 실시간 화상 수업 (WebRTC)
□ 개인화 추천 시스템 (SageMaker)
□ 모바일 앱 지원 (API 최적화)
□ 고급 분석 (Kinesis + Redshift)
```

#### 2.2 마이크로서비스 아키텍처 도입
**서비스 분리 전략:**
```
마이크로서비스 구성:
□ User Service (사용자 관리)
□ Content Service (동영상 관리)
□ Payment Service (결제 처리)
□ Notification Service (알림)
□ Analytics Service (분석)
□ Recommendation Service (추천)

서비스 간 통신:
□ 동기: API Gateway + ALB
□ 비동기: SQS/SNS + EventBridge
□ 데이터: Database per Service
```

#### 2.3 성능 및 보안 강화
**개선 사항:**
```
성능 최적화:
□ ElastiCache 캐싱 계층
□ RDS 읽기 복제본
□ CloudFront 캐시 최적화
□ 이미지/동영상 압축

보안 강화:
□ WAF 규칙 설정
□ VPC 네트워크 분할
□ 암호화 (전송/저장)
□ IAM 최소 권한 원칙
```

### Step 3: 3단계 글로벌 확장 아키텍처 (25점)

#### 3.1 글로벌 아키텍처 설계
**요구사항:**
```
Multi-Region 배포:
□ Primary: ap-northeast-2 (Seoul)
□ Secondary: us-east-1 (N. Virginia)
□ Tertiary: eu-west-1 (Ireland)

글로벌 서비스:
□ Route 53 지연시간 기반 라우팅
□ CloudFront 글로벌 배포
□ Aurora Global Database
□ DynamoDB Global Tables
```

#### 3.2 데이터 주권 및 규정 준수
**규정 준수 요구사항:**
```
지역별 규정:
□ GDPR (유럽) - 데이터 보호
□ CCPA (캘리포니아) - 개인정보 보호
□ 개인정보보호법 (한국) - 개인정보 처리

구현 방안:
□ 지역별 데이터 격리
□ 암호화 키 관리 (KMS)
□ 감사 로그 (CloudTrail)
□ 규정 준수 모니터링 (Config)
```

#### 3.3 AI/ML 서비스 통합
**고급 기능 구현:**
```
AI/ML 서비스:
□ 학습 진도 분석 (SageMaker)
□ 콘텐츠 자동 태깅 (Rekognition)
□ 실시간 번역 (Translate)
□ 음성 인식 (Transcribe)

데이터 파이프라인:
□ 실시간 스트리밍 (Kinesis)
□ 배치 처리 (EMR)
□ 데이터 레이크 (S3 + Glue)
□ 분석 및 시각화 (QuickSight)
```

---

## 📊 Well-Architected 리뷰 및 개선 계획

### 각 단계별 Well-Architected 평가
**평가 기준:**
```
운영 우수성:
□ 자동화 수준 (배포, 모니터링, 복구)
□ 문서화 및 지식 공유
□ 장애 대응 절차

보안:
□ 자격 증명 관리
□ 데이터 보호 (암호화, 백업)
□ 네트워크 보안
□ 규정 준수

안정성:
□ 장애 복구 능력
□ 확장성 및 탄력성
□ 모니터링 및 알림

성능 효율성:
□ 리소스 최적화
□ 캐싱 전략
□ 네트워크 최적화

비용 최적화:
□ Right Sizing
□ 구매 옵션 활용
□ 비용 모니터링
```

### 단계별 개선 권장사항
**1단계 → 2단계 전환:**
```
주요 개선 사항:
□ 단일 장애점 제거
□ 모니터링 및 알림 강화
□ 자동화 도입 (CI/CD)
□ 보안 강화

예상 효과:
□ 가용성: 99% → 99.9%
□ 배포 시간: 2시간 → 15분
□ 장애 복구: 4시간 → 30분
□ 개발 속도: 2배 향상
```

**2단계 → 3단계 전환:**
```
주요 개선 사항:
□ 글로벌 배포 및 지연시간 최적화
□ 마이크로서비스 완전 분리
□ AI/ML 서비스 통합
□ 고급 보안 및 규정 준수

예상 효과:
□ 가용성: 99.9% → 99.99%
□ 글로벌 지연시간: 50% 감소
□ 개발팀 생산성: 3배 향상
□ 사용자 만족도: 40% 증가
```

---

## 📝 제출 요구사항

### 제출 파일 구성
```
📁 TechStart_Architecture_Assignment/
├── 📄 README.md (과제 개요 및 실행 방법)
├── 📁 stage1_mvp/
│   ├── 📄 architecture_diagram.png
│   ├── 📄 cost_analysis.xlsx
│   ├── 📄 cloudformation_template.yaml
│   └── 📄 well_architected_review.md
├── 📁 stage2_growth/
│   ├── 📄 architecture_diagram.png
│   ├── 📄 migration_plan.md
│   ├── 📄 microservices_design.md
│   └── 📄 performance_optimization.md
├── 📁 stage3_global/
│   ├── 📄 global_architecture.png
│   ├── 📄 compliance_strategy.md
│   ├── 📄 aiml_integration.md
│   └── 📄 disaster_recovery_plan.md
└── 📄 final_presentation.pptx
```

### 각 파일별 요구사항

#### 1. 아키텍처 다이어그램
```
필수 포함 요소:
□ AWS 서비스 아이콘 사용
□ 데이터 흐름 표시
□ 네트워크 구성 (VPC, Subnet)
□ 보안 그룹 및 접근 제어
□ 가용 영역 분산
□ 외부 서비스 연동점
```

#### 2. 비용 분석서
```
분석 항목:
□ 서비스별 월간 예상 비용
□ 사용량 기반 비용 계산
□ Reserved Instance 절감 효과
□ 단계별 비용 증가 추이
□ ROI 분석 및 비용 정당화
```

#### 3. CloudFormation 템플릿
```
구현 범위:
□ 1단계 MVP 인프라 전체
□ 매개변수화된 설정
□ 태깅 전략 적용
□ 보안 모범 사례 준수
□ 주석 및 문서화
```

#### 4. Well-Architected 리뷰
```
각 기둥별 평가:
□ 현재 상태 점수 (1-5점)
□ 주요 위험 요소 식별
□ 개선 권장사항
□ 구현 우선순위
□ 예상 효과 및 ROI
```

---

## 🎯 평가 기준

### 평가 매트릭스 (총 100점)

#### 기술적 정확성 (40점)
```
□ AWS 서비스 선택의 적절성 (10점)
□ 아키텍처 설계의 논리성 (10점)
□ 보안 모범 사례 적용 (10점)
□ 비용 효율성 고려 (10점)
```

#### Well-Architected 적용 (30점)
```
□ 5개 기둥 균형적 고려 (15점)
□ 단계별 개선 계획의 현실성 (10점)
□ 트레이드오프 분석의 깊이 (5점)
```

#### 실무 적용성 (20점)
```
□ 비즈니스 요구사항 충족도 (10점)
□ 확장성 및 유지보수성 (5점)
□ 운영 복잡성 고려 (5점)
```

#### 문서화 및 발표 (10점)
```
□ 문서의 완성도 및 가독성 (5점)
□ 발표 내용의 논리성 (3점)
□ 질의응답 대응 능력 (2점)
```

### 우수 과제 선정 기준
```
혁신성:
□ 창의적인 아키텍처 접근법
□ 새로운 AWS 서비스 활용
□ 독특한 문제 해결 방식

실용성:
□ 실제 구현 가능성
□ 비용 대비 효과
□ 운영 편의성

완성도:
□ 모든 요구사항 충족
□ 상세한 문서화
□ 검증 가능한 설계
```

---

## 🚀 보너스 과제 (추가 10점)

### 실제 구현 및 데모
```
구현 범위:
□ 1단계 MVP 실제 배포
□ 기본 기능 동작 확인
□ 비용 모니터링 설정
□ 간단한 부하 테스트

데모 요구사항:
□ 실제 동작하는 웹 애플리케이션
□ AWS 콘솔에서 리소스 확인
□ 비용 대시보드 시연
□ 장애 시나리오 테스트
```

### 고급 기능 구현
```
선택 구현 항목:
□ Infrastructure as Code (Terraform)
□ CI/CD 파이프라인 구축
□ 컨테이너 기반 배포 (ECS/EKS)
□ 서버리스 프레임워크 활용
□ 모니터링 대시보드 구축
```

---

## 📅 제출 일정

### 마일스톤
```
Week 3 Day 5 (금요일):
□ 1단계 MVP 아키텍처 설계 완료
□ 중간 발표 및 피드백

Week 4 Day 3 (수요일):
□ 2-3단계 아키텍처 설계 완료
□ Well-Architected 리뷰 완료

Week 4 Day 5 (금요일):
□ 최종 제출 및 발표
□ 동료 평가 및 피드백
```

### 제출 방법
```
GitHub Repository:
1. 개인 GitHub 계정에 Public Repository 생성
2. Repository 이름: "aws-saa-week3-assignment"
3. README.md에 과제 개요 및 실행 방법 작성
4. 강사에게 Repository URL 제출

강사 접근 권한:
□ Repository를 Public으로 설정
□ 또는 강사 GitHub 계정 (niceguy61) Collaborator 추가
□ AWS 리소스 확인을 위한 ReadOnlyAccess 역할 부여
```

---

## 🤝 협업 및 지원

### 팀 구성 (선택사항)
```
개인 과제 권장하지만, 팀 과제도 가능:
□ 최대 3명까지 팀 구성
□ 역할 분담 명확히 정의
□ 개인별 기여도 평가 포함
```

### 질의응답 및 지원
```
지원 채널:
□ 카카오톡 오픈채팅: 실시간 질의응답
□ 이메일: niceguy61@naver.com
□ Office Hour: 매일 17:00-18:00

FAQ 문서:
□ 자주 묻는 질문 정리
□ 일반적인 오류 해결 방법
□ 참고 자료 및 링크 모음
```

---

## 📚 참고 자료

### AWS 공식 문서
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS 아키텍처 센터](https://aws.amazon.com/architecture/)
- [AWS 비용 최적화 가이드](https://aws.amazon.com/aws-cost-management/)

### 실습 가이드
- [AWS CloudFormation 사용자 가이드](https://docs.aws.amazon.com/cloudformation/)
- [서버리스 애플리케이션 모델 (SAM)](https://aws.amazon.com/serverless/sam/)
- [AWS CDK 개발자 가이드](https://docs.aws.amazon.com/cdk/)

### 비용 계산 도구
- [AWS 요금 계산기](https://calculator.aws/)
- [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)

---

**과제 성공을 위한 팁:**
1. 비즈니스 요구사항을 정확히 이해하고 기술적 해결책 도출
2. Well-Architected 5개 기둥을 균형있게 고려
3. 단계별 성장에 따른 아키텍처 진화 과정 명확히 설명
4. 실제 구현 가능한 현실적인 설계 제시
5. 비용 효율성과 기술적 우수성의 균형점 찾기

**Good Luck! 🚀**
- 24/7 고객 지원

제약 조건:
- 월 AWS 비용 < $10,000
- 99.9% 가용성 목표
- 아시아 태평양 지역 확장 준비
- 개인정보보호 규정 준수
```

### 3단계: 확장기 - 시리즈 B 투자 후
```
비즈니스 상황:
- 투자 유치: $20,000,000
- 목표 사용자: 500,000명
- 월 예상 수익: $2,000,000
- 개발팀: 50명 (마이크로서비스 팀별 구성)

기술적 요구사항:
- 글로벌 서비스 (미국, 유럽, 아시아)
- AI 기반 학습 분석
- 실시간 협업 도구
- 기업 고객 대상 B2B 서비스
- 다국어 지원

제약 조건:
- 월 AWS 비용 < $50,000
- 99.99% 가용성 목표
- 글로벌 규정 준수 (GDPR, CCPA)
- 실시간 성능 모니터링
```

---

## 📋 과제 수행 가이드

### 단계별 설계 요구사항

#### 1단계: MVP 아키텍처 설계
**제출물 1: MVP 아키텍처 다이어그램**
```
필수 포함 요소:
□ 전체 아키텍처 다이어그램 (draw.io 또는 Lucidchart 사용)
□ 사용된 AWS 서비스 목록 및 선택 이유
□ 예상 월 비용 계산 (AWS Pricing Calculator 활용)
□ 보안 고려사항 (기본 수준)
□ 모니터링 계획 (기본 수준)

권장 서비스 조합:
- 컴퓨팅: Lambda + API Gateway (서버리스 우선)
- 스토리지: S3 (동영상 저장)
- 데이터베이스: DynamoDB (사용자 정보)
- 인증: Cognito
- CDN: CloudFront (동영상 배포)
- 모니터링: CloudWatch (기본)

비용 목표: $300-500/월
```

#### 2단계: 성장기 아키텍처 설계
**제출물 2: 성장기 아키텍처 다이어그램**
```
필수 포함 요소:
□ 확장된 아키텍처 다이어그램
□ MVP에서 성장기로의 마이그레이션 계획
□ 실시간 화상 수업을 위한 아키텍처
□ 개인화 추천 시스템 설계
□ 고가용성 구성 (Multi-AZ)
□ 상세 비용 분석 및 최적화 방안

추가 고려사항:
- 컴퓨팅: EC2 + Auto Scaling (예측 가능한 부하)
- 실시간 통신: Amazon Chime SDK
- 추천 시스템: Amazon Personalize
- 분석: Kinesis + QuickSight
- 보안: WAF + GuardDuty

비용 목표: $5,000-8,000/월
```

#### 3단계: 확장기 아키텍처 설계
**제출물 3: 글로벌 확장 아키텍처**
```
필수 포함 요소:
□ 글로벌 멀티 리전 아키텍처
□ 마이크로서비스 분리 전략
□ AI/ML 파이프라인 설계
□ 규정 준수 아키텍처 (GDPR 등)
□ 재해 복구 계획
□ 성능 최적화 전략
□ 종합 비용 분석 및 ROI 계산

고급 고려사항:
- 컨테이너: EKS (마이크로서비스)
- AI/ML: SageMaker (학습 분석)
- 글로벌: Route 53 + CloudFront
- 보안: Organizations + Control Tower
- 모니터링: X-Ray + CloudWatch Insights

비용 목표: $30,000-45,000/월
```

---

## 📊 평가 기준

### 1. 아키텍처 설계 품질 (40점)
```
평가 항목:
- AWS 서비스 선택의 적절성 (10점)
- 아키텍처 다이어그램의 명확성 (10점)
- 확장성 고려사항 (10점)
- 보안 설계 (10점)

우수 사례:
✅ 비즈니스 요구사항에 맞는 서비스 선택
✅ 명확하고 이해하기 쉬운 다이어그램
✅ 성장 단계별 확장 전략 제시
✅ 심층 방어 보안 전략
```

### 2. 비용 최적화 (25점)
```
평가 항목:
- 비용 계산의 정확성 (10점)
- 비용 최적화 전략 (10점)
- ROI 분석 (5점)

우수 사례:
✅ AWS Pricing Calculator 활용한 정확한 비용 산정
✅ Reserved Instance, Spot Instance 등 최적화 방안
✅ 비즈니스 가치 대비 비용 효율성 분석
```

### 3. Well-Architected 원칙 적용 (25점)
```
평가 항목:
- 5개 기둥 균형 (15점)
- 트레이드오프 분석 (10점)

우수 사례:
✅ 운영 우수성, 보안, 안정성, 성능, 비용 모든 기둥 고려
✅ 단계별 우선순위와 트레이드오프 명확히 제시
```

### 4. 실현 가능성 및 창의성 (10점)
```
평가 항목:
- 기술적 실현 가능성 (5점)
- 창의적 해결방안 (5점)

우수 사례:
✅ 현실적이고 구현 가능한 설계
✅ 혁신적이고 창의적인 아키텍처 패턴
```

---

## 📝 제출 가이드

### 제출 형식
```
폴더 구조:
TechStart_Architecture/
├── README.md (과제 개요 및 요약)
├── Stage1_MVP/
│   ├── architecture_diagram.png
│   ├── cost_calculation.xlsx
│   └── design_document.md
├── Stage2_Growth/
│   ├── architecture_diagram.png
│   ├── migration_plan.md
│   ├── cost_analysis.xlsx
│   └── design_document.md
├── Stage3_Scale/
│   ├── architecture_diagram.png
│   ├── global_strategy.md
│   ├── cost_roi_analysis.xlsx
│   └── design_document.md
└── Presentation/
    └── final_presentation.pptx (10분 발표용)
```

### 문서 작성 가이드
```
각 단계별 design_document.md 포함 내용:

1. 비즈니스 요구사항 분석
2. 아키텍처 설계 결정 및 근거
3. 사용된 AWS 서비스 상세 설명
4. 보안 고려사항
5. 모니터링 및 운영 계획
6. 비용 분석 및 최적화 방안
7. 다음 단계로의 확장 계획
8. 위험 요소 및 완화 방안

작성 분량: 각 단계별 2-3페이지
```

---

## 🎯 강사 접근 권한 설정

### ReadOnlyAccess 역할 부여 가이드
**과제 제출 시 필수 수행 사항**

#### 1. IAM 역할 생성
```bash
# AWS CLI를 통한 역할 생성
aws iam create-role \
    --role-name InstructorReadOnlyRole \
    --assume-role-policy-document '{
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Principal": {
                    "AWS": "arn:aws:iam::INSTRUCTOR-ACCOUNT-ID:root"
                },
                "Action": "sts:AssumeRole",
                "Condition": {
                    "StringEquals": {
                        "sts:ExternalId": "TechStart-Architecture-Review"
                    }
                }
            }
        ]
    }'

# ReadOnlyAccess 정책 연결
aws iam attach-role-policy \
    --role-name InstructorReadOnlyRole \
    --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

#### 2. 콘솔을 통한 설정 (권장)
```
단계별 가이드:

1. IAM 콘솔 접속
2. "역할" → "역할 생성" 클릭
3. "다른 AWS 계정" 선택
4. 계정 ID: [강사 계정 ID 입력]
5. 외부 ID: "TechStart-Architecture-Review"
6. "ReadOnlyAccess" 정책 연결
7. 역할 이름: "InstructorReadOnlyRole"
8. 생성 완료 후 역할 ARN 복사

제출 시 포함 정보:
- 역할 ARN: arn:aws:iam::YOUR-ACCOUNT:role/InstructorReadOnlyRole
- 외부 ID: TechStart-Architecture-Review
- 계정 ID: [본인 AWS 계정 ID]
```

---

## 📅 제출 일정

### 마일스톤 일정
```
Week 3 Day 4 (오늘): 과제 설명 및 시작
Week 3 Day 5: 1단계 MVP 설계 완료 (중간 점검)
Week 4 Day 1: 2단계 성장기 설계 완료
Week 4 Day 2: 3단계 확장기 설계 완료
Week 4 Day 3: 최종 문서 정리 및 발표 준비
Week 4 Day 4: 과제 발표 (팀별 10분)
Week 4 Day 5: 피드백 및 개선사항 논의
```

### 제출 방법
```
제출 방법:
1. GitHub Repository 생성 (Public)
2. 모든 문서 및 다이어그램 업로드
3. README.md에 프로젝트 개요 작성
4. 강사 접근 권한 설정 완료
5. 제출 폼에 Repository URL 및 IAM 정보 입력

제출 마감: Week 4 Day 3 18:00
발표 일정: Week 4 Day 4 (팀별 10분 발표 + 5분 Q&A)
```

---

## 💡 성공을 위한 팁

### 과제 수행 전략
1. **단계적 접근**: 각 단계를 순차적으로 완성
2. **비용 우선**: 각 단계에서 비용 제약 조건 준수
3. **실무 관점**: 실제 구현 가능한 현실적 설계
4. **문서화**: 설계 결정의 근거를 명확히 기록
5. **피드백 활용**: 중간 점검에서 받은 피드백 적극 반영

### 일반적인 실수 방지
1. **과도한 엔지니어링**: 요구사항에 맞는 적절한 수준 유지
2. **비용 무시**: 각 단계별 예산 제약 조건 준수
3. **보안 소홀**: 모든 단계에서 기본적인 보안 고려
4. **확장성 무시**: 다음 단계로의 확장 가능성 고려
5. **문서 부실**: 설계 결정의 근거와 트레이드오프 명시

---

## 🔗 참고 자료

### AWS 공식 문서
- [AWS 아키텍처 센터](https://aws.amazon.com/architecture/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [스타트업을 위한 AWS 가이드](https://aws.amazon.com/startups/)

### 도구 및 템플릿
- [Draw.io](https://app.diagrams.net/) - 아키텍처 다이어그램 작성
- [Lucidchart](https://www.lucidchart.com/) - 전문적인 다이어그램 도구
- [AWS 아키텍처 아이콘](https://aws.amazon.com/architecture/icons/) - 공식 AWS 아이콘

### 실제 사례 연구
- [Airbnb의 AWS 활용 사례](https://aws.amazon.com/solutions/case-studies/airbnb/)
- [Netflix의 클라우드 여정](https://aws.amazon.com/solutions/case-studies/netflix/)
- [Spotify의 데이터 아키텍처](https://aws.amazon.com/solutions/case-studies/spotify/)

---

> 🚀 **과제 성공의 핵심**: 이 과제는 단순한 기술 설계가 아닌, 비즈니스 성장과 함께 진화하는 아키텍처를 설계하는 것입니다. 각 단계에서 비즈니스 가치와 기술적 제약 조건의 균형을 맞추는 것이 중요합니다!

> 💡 **실무 연결**: 이 과제를 통해 실제 스타트업에서 겪는 기술적 도전과 의사결정 과정을 경험할 수 있습니다. 여러분의 창의적이고 실용적인 솔루션을 기대합니다!
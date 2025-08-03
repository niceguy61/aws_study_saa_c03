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
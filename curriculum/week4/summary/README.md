# 📊 AWS SAA-C03 취약 키워드 집중 학습 자료

> 실제 학생 오답 데이터를 기반으로 정리된 핵심 취약 키워드들입니다.

## 📋 파일 구성 및 활용 가이드

### 🎯 학습 우선순위별 분류

#### 1️⃣ 기본 취약 키워드 (필수 학습)
**파일**: [`basic_keywords.md`](basic_keywords.md)  
**대상**: 모든 수험생 필수  
**오답률**: 46-76%  
**특징**: SAA 시험의 기본기가 되는 핵심 개념들

| 순위 | 키워드 | 오답률 | 중요도 |
|------|--------|--------|--------|
| 1 | [고가용성](basic_keywords.md#1-고가용성-high-availability-) | 65.0% | ⭐⭐⭐⭐⭐ |
| 2 | [확장성](basic_keywords.md#2-확장성-scalability-) | 76.0% | ⭐⭐⭐⭐⭐ |
| 3 | [S3 스토리지](basic_keywords.md#3-s3-simple-storage-service-) | 56.9% | ⭐⭐⭐⭐⭐ |
| 4 | [서버리스](basic_keywords.md#4-서버리스-serverless-) | 61.7% | ⭐⭐⭐⭐ |
| 5 | [비용 효율성](basic_keywords.md#5-비용-효율성-cost-efficiency-) | 65.3% | ⭐⭐⭐⭐ |

#### 2️⃣ 중급 취약 키워드 (실무 적용)
**파일**: [`intermediate_keywords.md`](intermediate_keywords.md)  
**대상**: 기본기 완료 후 학습  
**오답률**: 17-77%  
**특징**: 최근 시험에서 새롭게 부각된 키워드들

| 순위 | 키워드 | 오답률 | 중요도 |
|------|--------|--------|--------|
| 1 | [운영 부담 최소화](intermediate_keywords.md#1-운영-부담-최소화-operational-overhead-minimization-) | 32.6% | ⭐⭐⭐⭐ |
| 2 | [IAM 역할](intermediate_keywords.md#2-iam-역할-iam-role-) | 34.3% | ⭐⭐⭐⭐⭐ |
| 3 | [SNS 메시징](intermediate_keywords.md#3-sns-simple-notification-service-) | 32.3% | ⭐⭐⭐ |
| 4 | [ALB 라우팅](intermediate_keywords.md#4-application-load-balancer-alb-) | 17.3% | ⭐⭐⭐⭐ |
| 5 | [VPC Endpoint](intermediate_keywords.md#9-인터페이스-vpc-엔드포인트-interface-vpc-endpoint-) | 77.8% | ⭐⭐⭐ |

#### 3️⃣ 고급 취약 키워드 (심화 학습)
**파일**: [`advanced_keywords.md`](advanced_keywords.md)  
**대상**: 고득점 목표 수험생  
**오답률**: 63-75%  
**특징**: 실무 경험이 필요한 고급 개념들

| 순위 | 키워드 | 오답률 | 중요도 |
|------|--------|--------|--------|
| 1 | [EMR Runtime Role](advanced_keywords.md#1-emr-runtime-role-) | 75.0% | ⭐⭐⭐ |
| 2 | [IMDSv2 보안](advanced_keywords.md#2-imdsv2-) | 75.0% | ⭐⭐⭐⭐ |
| 3 | [권한 분리](advanced_keywords.md#3-권한-분리-) | 75.0% | ⭐⭐⭐⭐⭐ |
| 4 | [보안 구성](advanced_keywords.md#4-보안-구성-) | 75.0% | ⭐⭐⭐⭐ |
| 5 | [하이브리드 스토리지](advanced_keywords.md#9-하이브리드-스토리지-) | 66.7% | ⭐⭐⭐ |

#### 4️⃣ 오늘의 취약 키워드 (2025-08-14)
**파일**: [`today_keywords.md`](today_keywords.md)  
**대상**: 최신 트렌드 반영  
**오답률**: 50-67%  
**특징**: 운영 자동화, 데이터 처리, 인프라 안정성 중심

| 순위 | 키워드 | 오답률 | 중요도 |
|------|--------|--------|--------|
| 1 | [배치 작업](today_keywords.md#1-배치-작업-batch-processing-) | 66.7% | ⭐⭐⭐⭐ |
| 2 | [CPU 집약적](today_keywords.md#2-cpu-집약적-cpu-intensive-) | 66.7% | ⭐⭐⭐ |
| 3 | [정기 실행](today_keywords.md#3-정기-실행-scheduled-execution-) | 66.7% | ⭐⭐⭐⭐ |
| 4 | [리소스 관리](today_keywords.md#4-리소스-관리-resource-management-) | 66.7% | ⭐⭐⭐⭐⭐ |
| 5 | [RTO 복구 목표](today_keywords.md#5-rtorecovery-time-objective-) | 60.0% | ⭐⭐⭐⭐ |
| 6 | [데이터 레이크](today_keywords.md#6-데이터-레이크-) | 57.1% | ⭐⭐⭐⭐ |
| 7 | [AWS Batch](today_keywords.md#7-aws-batch-) | 57.1% | ⭐⭐⭐ |
| 8 | [Route 53](today_keywords.md#8-route-53-) | 50.0% | ⭐⭐⭐⭐ |
| 9 | [SQL Server](today_keywords.md#9-sql-server-) | 50.0% | ⭐⭐⭐ |
| 10 | [DataSync](today_keywords.md#10-datasync-) | 50.0% | ⭐⭐⭐ |

## 🗂️ 도메인별 빠른 찾기

### 🔐 보안 아키텍처 (30%)
- **권한 관리**: [IAM 역할](20250813_afternoon.md#2-iam-역할-iam-role-) | [권한 분리](2025-08-13_final.md#3-권한-분리-) | [리소스 정책](2025-08-13_final.md#6-리소스-정책-)
- **데이터 보안**: [KMS 암호화](20250813_afternoon.md#6-aws-kms-key-management-service-) | [S3 버킷 정책](2025-08-13_final.md#7-s3-버킷-정책-)
- **네트워크 보안**: [VPC Endpoint](20250813_afternoon.md#9-인터페이스-vpc-엔드포인트-interface-vpc-endpoint-) | [IMDSv2](2025-08-13_final.md#2-imdsv2-)

### 🏗️ 복원력 아키텍처 (26%)
- **고가용성**: [고가용성 설계](20250813_git.md#1-고가용성-high-availability-) | [Auto Scaling](20250813_git.md#6-auto-scaling-)
- **확장성**: [확장성 전략](20250813_git.md#2-확장성-scalability-) | [ALB 라우팅](20250813_afternoon.md#4-application-load-balancer-alb-)
- **서버리스**: [Lambda](20250813_git.md#8-lambda-) | [서버리스 아키텍처](20250813_git.md#4-서버리스-serverless-)

### ⚡ 고성능 아키텍처 (24%)
- **스토리지**: [S3 최적화](20250813_git.md#3-s3-simple-storage-service-) | [로컬 캐싱](2025-08-13_final.md#5-로컬-캐싱-) | [하이브리드 스토리지](2025-08-13_final.md#9-하이브리드-스토리지-)
- **네트워킹**: [CloudFront](20250813_git.md#9-cloudfront-) | [VPC Endpoint](20250813_afternoon.md#9-인터페이스-vpc-엔드포인트-interface-vpc-endpoint-)
- **데이터 처리**: [EMR Runtime Role](2025-08-13_final.md#1-emr-runtime-role-)

### 💰 비용 최적화 (20%)
- **비용 전략**: [비용 효율성](20250813_git.md#5-비용-효율성-cost-efficiency-) | [비용 최적화](20250813_git.md#7-비용-최적화-cost-optimization-)
- **운영 최적화**: [운영 부담 최소화](20250813_afternoon.md#1-운영-부담-최소화-operational-overhead-minimization-) | [완전 관리형 서비스](2025-08-13_final.md#10-완전-관리형-서비스-)

## 📈 학습 전략 가이드

### 🎯 단계별 학습 로드맵

#### 1단계: 기본기 다지기 (1-2주)
1. [고가용성](20250813_git.md#1-고가용성-high-availability-) + [확장성](20250813_git.md#2-확장성-scalability-) → 아키텍처 기본 개념
2. [S3](20250813_git.md#3-s3-simple-storage-service-) + [Lambda](20250813_git.md#8-lambda-) → 핵심 서비스 이해
3. [비용 효율성](20250813_git.md#5-비용-효율성-cost-efficiency-) → 비즈니스 관점 이해

#### 2단계: 실무 적용 (1-2주)
1. [IAM 역할](20250813_afternoon.md#2-iam-역할-iam-role-) + [운영 부담 최소화](20250813_afternoon.md#1-운영-부담-최소화-operational-overhead-minimization-) → 실무 설계 원칙
2. [ALB](20250813_afternoon.md#4-application-load-balancer-alb-) + [SNS](20250813_afternoon.md#3-sns-simple-notification-service-) → 서비스 통합
3. [Config](20250813_afternoon.md#5-aws-config-) + [Organizations](20250813_afternoon.md#8-aws-organizations-) → 거버넌스

#### 3단계: 고급 심화 (1주)
1. [권한 분리](2025-08-13_final.md#3-권한-분리-) + [보안 구성](2025-08-13_final.md#4-보안-구성-) → 보안 심화
2. [하이브리드 스토리지](2025-08-13_final.md#9-하이브리드-스토리지-) + [File Gateway](2025-08-13_final.md#8-file-gateway-) → 하이브리드 아키텍처
3. [EMR Runtime Role](2025-08-13_final.md#1-emr-runtime-role-) + [IMDSv2](2025-08-13_final.md#2-imdsv2-) → 고급 보안

### 💡 효과적인 학습 팁

#### 🔄 연계 학습법
- **보안 트라이앵글**: IAM 역할 → 권한 분리 → 리소스 정책
- **스토리지 체인**: S3 → 하이브리드 스토리지 → File Gateway
- **운영 최적화**: 운영 부담 최소화 → 완전 관리형 서비스 → 운영 효율성

#### 📊 실전 적용법
1. **시나리오 기반 학습**: 각 키워드의 실제 고객 사례 중심으로 이해
2. **비교 학습**: 유사한 서비스/개념들의 차이점 명확히 구분
3. **문제 패턴 분석**: 각 키워드별 시험 출제 패턴 파악

## 🚀 시험 직전 체크리스트

### ⚡ 마지막 점검 (시험 1주 전)
- [ ] [고가용성](20250813_git.md#1-고가용성-high-availability-) Multi-AZ vs Single-AZ 차이점
- [ ] [IAM 역할](20250813_afternoon.md#2-iam-역할-iam-role-) vs IAM 사용자 구분
- [ ] [S3 스토리지 클래스](20250813_git.md#3-s3-simple-storage-service-) 비용 최적화 전략
- [ ] [Lambda 제한사항](20250813_git.md#8-lambda-) 15분, 메모리-CPU 관계
- [ ] [VPC Endpoint](20250813_afternoon.md#9-인터페이스-vpc-엔드포인트-interface-vpc-endpoint-) Interface vs Gateway 차이

### 🎯 핵심 암기 사항 (시험 당일)
- **고가용성**: Multi-AZ = 자동 장애조치, Cross-Region = 수동 장애조치
- **비용**: RI > Savings Plans > On-Demand > Spot (안정성 순)
- **보안**: 최소 권한 원칙, 방어 심층화, 암호화 (저장/전송)
- **성능**: 캐싱 > 복제 > 확장 (응답속도 개선 순)

---

> 💡 **학습 팁**: 각 파일의 "시험에 자주 나오는 케이스" 섹션을 중점적으로 학습하세요. 실제 기업 사례를 통해 개념을 이해하면 문제 해결 능력이 크게 향상됩니다!
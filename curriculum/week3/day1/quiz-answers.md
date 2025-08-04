# Week 3 Day 1 - SAA-C03 실전 문제 정답 및 해설

## 📝 정답 및 상세 해설

### 문제 1 (복수 응답형) - 정답: A, B

**TechCorp 전자상거래 플랫폼 워크로드 최적화**

**정답 해설:**
- **A) 웹 서버에는 Standard Reserved Instances를 사용한다** ✅
  - 24/7 안정적 운영으로 예측 가능한 워크로드
  - Standard RI는 최대 72% 할인 제공 (3년 전체 선불 기준)
  - 인스턴스 유형이 고정되어도 웹 서버는 변경 필요성이 낮음

- **B) 배치 처리에는 Spot Instances를 사용한다** ✅
  - 매일 새벽 2시 30분 소요로 중단 허용 가능
  - 최대 90% 할인으로 극대화된 비용 절감
  - 배치 작업은 중단되어도 재시작 가능한 특성

**오답 해설:**
- **C) 이미지 처리에는 Dedicated Hosts를 사용한다** ❌
  - 불규칙적 발생으로 On-Demand나 Lambda가 적합
  - Dedicated Hosts는 과도한 비용 발생
  
- **D) 개발/테스트에는 On-Demand Instances를 사용한다** ❌
  - 부분적으로 맞지만 Spot Instances도 고려 가능
  - 개발/테스트는 중단 허용 가능하므로 Spot이 더 경제적
  
- **E) 모든 워크로드에 Convertible Reserved Instances를 사용한다** ❌
  - 각 워크로드 특성이 다르므로 혼합 전략 필요
  - 일률적 적용은 비효율적

---

### 문제 2 (선다형) - 정답: B

**FinanceApp 금융 데이터 분석 서비스 최적화**

**정답 해설:**
- **B) c5.large를 c5.medium으로 다운사이징하고 Reserved Instances를 구매한다** ✅
  - CPU 사용률 25%는 명백한 과소 사용 (적정 사용률: 40-70%)
  - 24/7 안정적 운영으로 RI가 비용 효율적
  - c5.medium으로 다운사이징해도 최대 40% 사용률로 충분한 여유

**오답 해설:**
- **A) 모든 인스턴스를 Spot Instances로 변경한다** ❌
  - 금융 서비스는 가용성이 중요하여 중단 허용 불가
  - 실시간 API 서비스에 Spot 사용은 부적절
  
- **C) 서버리스 아키텍처(Lambda + API Gateway)로 완전 전환한다** ❌
  - 월 500만 건은 Break-even Point 초과로 EC2가 더 경제적
  - 마이그레이션 비용과 복잡성 고려 필요
  
- **D) Auto Scaling을 설정하여 사용률에 따라 인스턴스 수를 조정한다** ❌
  - 사용률이 안정적(25%)이므로 스케일링보다 적정 사이징 우선
  - 근본적인 과소 사용 문제 해결 안 됨

---

### 문제 3 (선다형) - 정답: C

**MediaStream 동영상 스트리밍 서비스 최적화**

**정답 해설:**
- **C) Spot Instances + Auto Scaling으로 구성** ✅
  - 인코딩 작업은 중단 허용 가능한 배치 처리
  - 최대 90% 할인으로 $248 → 약 $25 절약 가능
  - Auto Scaling으로 업로드량 변화에 탄력적 대응
  - 다양한 인스턴스 유형 혼합으로 중단 위험 분산

**오답 해설:**
- **A) c5.2xlarge Reserved Instances로 변경 (3년 전체 선불)** ❌
  - RI는 절약되지만 Spot만큼 효과적이지 않음 (72% vs 90%)
  - 24/7 대기 상태로 리소스 낭비 지속
  
- **B) Lambda 함수로 인코딩 처리 (1GB 메모리, 5분 실행)** ❌
  - 5분 실행으로 비용이 높음 (GB-초 기준)
  - Lambda 15분 제한으로 긴 인코딩 작업에 부적합
  
- **D) ECS Fargate Spot으로 컨테이너화하여 실행** ❌
  - Fargate Spot도 좋은 옵션이지만 EC2 Spot이 더 비용 효율적
  - 컨테이너화 오버헤드 존재

---

### 문제 4 (복수 응답형) - 정답: B, D

**GlobalTech 서버리스 아키텍처 최적화**

**정답 해설:**
- **B) 사용자 인증 API에는 API Gateway HTTP API를 사용한다** ✅
  - HTTP API는 REST API 대비 70% 저렴 ($1.00 vs $3.50 per million)
  - 월 1,000만 요청으로 고트래픽이므로 비용 절감 효과 큼
  - 기본 기능으로도 인증 API에 충분

- **D) 알림 발송에는 SQS + Lambda 조합을 사용한다** ✅
  - 비동기 처리로 Lambda 실행 시간 최적화
  - SQS 배치 처리로 Lambda 호출 횟수 감소
  - 알림 발송은 즉시성보다 안정성이 중요

**오답 해설:**
- **A) 모든 API에 Lambda 512MB 메모리를 할당한다** ❌
  - API별로 메모리 요구사항이 다름 (인증: 256MB, 데이터처리: 1GB 등)
  - 일률적 할당은 비효율적
  
- **C) 데이터 처리 API에는 Provisioned Concurrency를 설정한다** ❌
  - 추가 비용 발생으로 $500 예산 초과 위험
  - 월 100만 요청으로 Cold start 문제가 크지 않음
  
- **E) 모든 Lambda 함수에 1GB 메모리를 할당하여 성능을 최적화한다** ❌
  - 과도한 메모리 할당으로 불필요한 비용 증가
  - 메모리 프로파일링을 통한 개별 최적화 필요

---

### 문제 5 (선다형) - 정답: A

**StartupCorp IoT 데이터 수집 플랫폼 최적화**

**정답 해설:**
- **A) DynamoDB Provisioned 모드로 변경하고 Auto Scaling 설정** ✅
  - 지속적이고 예측 가능한 워크로드는 Provisioned가 비용 효율적
  - 초당 1,000건의 일정한 패턴으로 용량 계획 가능
  - Auto Scaling으로 트래픽 변화에 대응
  - 월 $800 → 약 $400-500 절약 예상

**오답 해설:**
- **B) DynamoDB On-Demand를 유지하고 TTL 설정으로 오래된 데이터 삭제** ❌
  - TTL은 스토리지 비용 절약이지만 근본적 해결책 아님
  - 읽기/쓰기 비용이 주요 비용 요소
  
- **C) Amazon Timestream으로 데이터베이스 변경** ❌
  - 시계열 데이터에 특화되어 적합하지만 마이그레이션 비용 고려
  - 기존 DynamoDB 최적화가 우선
  
- **D) ElastiCache를 추가하여 읽기 성능 향상** ❌
  - 캐시 추가는 성능 향상이지만 비용 증가
  - 24시간 데이터만 조회하므로 캐싱 효과 제한적

---

### 문제 6 (선다형) - 정답: A

**EcommerceGiant Black Friday 세일 대비 최적화**

**정답 해설:**
- **A) 베이스 10대는 Reserved Instances, 확장분은 모두 On-Demand** ✅
  - 베이스 용량은 RI로 비용 절감 (지속적 사용)
  - 확장분은 On-Demand로 가용성 보장 (중단 불허)
  - 세일 후 즉시 축소 가능한 유연성 확보

**오답 해설:**
- **B) 베이스 10대는 Reserved Instances, 확장분은 Spot + On-Demand 혼합** ❌
  - 전자상거래는 서비스 중단 절대 불가
  - Spot 인스턴스 중단 시 매출 손실 위험
  
- **C) 모든 인스턴스를 On-Demand로 운영** ❌
  - 베이스 10대도 On-Demand는 비효율적
  - 지속적 사용 부분에 RI 적용으로 비용 절감 가능
  
- **D) 베이스 10대는 Spot Instances, 확장분은 On-Demand** ❌
  - 베이스 용량에 Spot 사용은 가용성 위험
  - 평상시에도 서비스 중단 가능성 존재

---

### 문제 7 (복수 응답형) - 정답: A, C

**HealthTech 의료 데이터 분석 플랫폼 (HIPAA 준수)**

**정답 해설:**
- **A) Dedicated Hosts를 사용하여 BYOL 적용** ✅
  - BYOL(Bring Your Own License)은 Dedicated Hosts에서만 지원
  - Windows Server, SQL Server 라이선스 비용 절약
  - 물리적 격리로 HIPAA 규정 준수

- **C) 하드웨어 정보 확인을 위해 Dedicated Hosts 선택** ✅
  - 소켓, 코어, 호스트 ID 등 하드웨어 가시성 제공
  - 라이선스 감사 시 필요한 정보 확인 가능
  - Dedicated Instances는 하드웨어 정보 제공 안 함

**오답 해설:**
- **B) Dedicated Instances로 물리적 격리 구현** ❌
  - 물리적 격리는 제공하지만 BYOL 미지원
  - 하드웨어 가시성 제공 안 함
  
- **D) 비용 절약을 위해 Spot Instances 사용** ❌
  - 의료 데이터는 중단 허용 불가
  - HIPAA 규정상 가용성 보장 필요
  
- **E) Reserved Instances로 장기 할인 적용** ❌
  - Dedicated Hosts에도 RI 적용 가능하지만 BYOL이 우선 고려사항
  - 문제에서 요구하는 핵심 요구사항 해결 안 됨

---

### 문제 8 (선다형) - 정답: B

**DataAnalytics 빅데이터 분석 회사 최적화**

**정답 해설:**
- **B) Spot Instances로 전환하고 다양한 인스턴스 유형 혼합** ✅
  - 중단 허용 가능한 배치 작업으로 Spot이 최적
  - 체크포인트 기반 재시작으로 중단 대응 가능
  - 다양한 인스턴스 유형 혼합으로 중단 위험 분산
  - $230 → 약 $23 (90% 절약) 가능

**오답 해설:**
- **A) 9시간만 On-Demand 인스턴스 운영** ❌
  - 이미 9시간만 운영 중이므로 추가 절약 효과 제한적
  - 근본적인 비용 최적화 방안 아님
  
- **C) Reserved Instances 구매 (1년 부분 선불)** ❌
  - RI는 24/7 운영에 적합
  - 9시간만 사용하는 워크로드에는 비효율적
  - 사용률 기준으로 RI 효과 제한적
  
- **D) Dedicated Hosts로 변경하여 성능 최적화** ❌
  - 성능 향상보다는 비용 증가 요소
  - 문제에서 요구하는 비용 절약과 반대

---

## 📊 문제별 핵심 학습 포인트

### 1. 워크로드 특성 분석
- **지속적 vs 간헐적**: RI vs On-Demand/Spot 선택
- **중단 허용성**: Spot 사용 가능 여부 판단
- **예측 가능성**: Provisioned vs On-Demand 모델 선택

### 2. 비용 최적화 전략
- **혼합 전략**: 단일 솔루션보다 워크로드별 최적 조합
- **단계적 접근**: 안전한 최적화부터 점진적 개선
- **Break-even Point**: Lambda vs EC2 경계점 이해

### 3. 규정 준수 고려사항
- **물리적 격리**: Dedicated Hosts/Instances 구분
- **라이선스 활용**: BYOL 지원 여부
- **가용성 요구사항**: 중단 허용 불가 서비스 식별

### 4. 서비스별 특화 최적화
- **API Gateway**: HTTP vs REST API 비용 차이
- **DynamoDB**: On-Demand vs Provisioned 선택 기준
- **Lambda**: 메모리 할당과 실행 시간 최적화

---

## 🎯 시험 대비 핵심 암기사항

### EC2 구매 옵션 할인율
- **Standard RI**: 최대 72% (3년 전체 선불)
- **Convertible RI**: 최대 54% (3년 전체 선불)
- **Spot Instances**: 최대 90% (중단 허용)

### 서버리스 비용 모델
- **Lambda 무료 티어**: 월 100만 요청, 40만 GB-초
- **API Gateway HTTP**: REST 대비 70% 저렴
- **DynamoDB**: 예측 가능한 워크로드는 Provisioned 유리

### 특수 요구사항
- **BYOL**: Dedicated Hosts에서만 지원
- **하드웨어 가시성**: Dedicated Hosts 전용
- **물리적 격리**: Dedicated Hosts/Instances 모두 지원

---

**💡 학습 팁**: 각 문제의 비즈니스 컨텍스트를 이해하고, 단순 암기보다는 상황별 최적 솔루션을 논리적으로 도출하는 연습이 중요합니다.
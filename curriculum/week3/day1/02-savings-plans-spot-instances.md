# Day 1-2: Savings Plans & Spot Instance 심화

## 🎯 학습 목표
- AWS Savings Plans의 유형별 특징과 적용 범위 완전 이해
- Spot Instance의 고급 기능 및 최적화 전략 습득
- 실제 비즈니스 시나리오에서의 비용 최적화 방안 도출

## 📚 AWS Savings Plans 완전 정복

### 1. Savings Plans 개요
> **비유**: 통신사 요금제 - 사용량 약정으로 할인 혜택

#### 핵심 특징
- **시간당 약정**: 1년 또는 3년간 시간당 최소 사용량 약정
- **자동 적용**: 가장 할인율이 높은 사용량부터 자동 적용
- **유연성**: 인스턴스 패밀리, 크기, AZ, 리전, OS, 테넌시 변경 가능
- **할인율**: 온디맨드 대비 최대 72% 할인

### 2. Compute Savings Plans
> **가장 유연한 옵션** - 모든 컴퓨팅 서비스에 적용

#### 적용 서비스
- **EC2**: 모든 인스턴스 패밀리, 리전, AZ, OS
- **Fargate**: ECS 및 EKS Fargate 작업
- **Lambda**: 함수 실행 시간

#### 특징
- **최대 할인율**: 66% (3년 전체 선불)
- **완전한 유연성**: 워크로드 변경에 자동 적응
- **리전 간 적용**: 글로벌 워크로드에 최적

#### 시험 포인트 ⭐
```
Q: EC2, Fargate, Lambda를 모두 사용하는 환경에서 비용 최적화 방안은?
A: Compute Savings Plans - 모든 컴퓨팅 서비스에 적용 가능

Q: 리전을 자주 변경하는 워크로드의 비용 최적화는?
A: Compute Savings Plans - 리전 간 유연성 제공
```

### 3. EC2 Instance Savings Plans
> **EC2 전용 최적화** - 더 높은 할인율 제공

#### 적용 범위
- **EC2 인스턴스만**: Fargate, Lambda 제외
- **인스턴스 패밀리 고정**: 예) M5 패밀리 내에서만 유연
- **리전 고정**: 특정 리전 내에서만 적용

#### 특징
- **최대 할인율**: 72% (3년 전체 선불)
- **제한된 유연성**: 패밀리 및 리전 고정
- **높은 할인**: Compute Savings Plans보다 높은 할인율

#### 시험 포인트 ⭐
```
Q: M5 인스턴스 패밀리만 사용하며 최대 할인을 원하는 경우?
A: EC2 Instance Savings Plans - 더 높은 할인율 제공

Q: Savings Plans의 최대 할인율은?
A: EC2 Instance Savings Plans 3년 전체 선불 시 72%
```

### 4. Savings Plans vs Reserved Instances 비교

```mermaid
graph TB
    subgraph "Savings Plans"
        A1[시간당 약정] --> B1[자동 적용]
        B1 --> C1[EC2 + Fargate + Lambda]
        C1 --> D1[최대 72% 할인]
    end
    
    subgraph "Reserved Instances"
        A2[특정 인스턴스 예약] --> B2[수동 관리]
        B2 --> C2[EC2만]
        C2 --> D2[최대 72% 할인]
    end
    
    E[유연성 우선] --> A1
    F[비용 최적화 우선] --> A2
    
    style A1 fill:#e8f5e8
    style A2 fill:#fff3e0
```

| 구분 | Savings Plans | Reserved Instances |
|------|---------------|-------------------|
| **유연성** | 높음 (자동 적용) | 낮음 (수동 관리) |
| **적용 방식** | 시간당 약정 | 특정 인스턴스 예약 |
| **서비스 범위** | EC2, Fargate, Lambda | EC2만 |
| **관리 복잡도** | 낮음 | 높음 |
| **최대 할인율** | 72% | 72% |

### 5. 결제 옵션 및 할인율

#### Compute Savings Plans
```
1년 약정:
- 전체 선불: 20% 할인
- 부분 선불: 13% 할인  
- 선불 없음: 7% 할인

3년 약정:
- 전체 선불: 66% 할인
- 부분 선불: 43% 할인
- 선불 없음: 34% 할인
```

#### EC2 Instance Savings Plans
```
1년 약정:
- 전체 선불: 31% 할인
- 부분 선불: 20% 할인
- 선불 없음: 12% 할인

3년 약정:
- 전체 선불: 72% 할인
- 부분 선불: 49% 할인
- 선불 없음: 38% 할인
```

## 🚀 Spot Instance 고급 활용

### 1. Spot Fleet (스팟 플릿)
> **비유**: 택시 앱 - 여러 택시 중 가장 저렴하고 빠른 것 자동 선택

#### 핵심 기능
- **다중 인스턴스 유형**: 여러 인스턴스 유형 조합
- **다중 AZ**: 가용 영역 분산으로 중단 위험 감소
- **자동 교체**: 중단된 인스턴스 자동 교체
- **비용 최적화**: 가장 저렴한 조합 자동 선택

#### 할당 전략
1. **lowestPrice**: 가장 저렴한 인스턴스 우선
2. **diversified**: 모든 풀에 균등 분산
3. **capacityOptimized**: 중단 가능성이 낮은 풀 우선
4. **InstancePoolsToUseCount**: 지정된 수의 풀에 분산

#### 시험 포인트 ⭐
```
Q: 스팟 인스턴스 중단을 최소화하면서 비용을 절약하려면?
A: Spot Fleet with capacityOptimized 전략

Q: 여러 AZ에 스팟 인스턴스를 분산 배치하려면?
A: Spot Fleet with diversified 전략
```

### 2. Spot Instance 중단 처리

#### 중단 알림 처리
```bash
# 메타데이터에서 중단 알림 확인
curl http://169.254.169.254/latest/meta-data/spot/instance-action

# 응답 예시 (중단 예정 시)
{
  "action": "terminate",
  "time": "2023-12-01T12:00:00Z"
}
```

#### 애플리케이션 레벨 처리
```python
import requests
import time
import signal
import sys

def check_spot_interruption():
    try:
        response = requests.get(
            'http://169.254.169.254/latest/meta-data/spot/instance-action',
            timeout=2
        )
        if response.status_code == 200:
            print("스팟 인스턴스 중단 신호 감지!")
            graceful_shutdown()
    except:
        pass  # 중단 신호 없음

def graceful_shutdown():
    print("작업 저장 중...")
    # 현재 작업 상태 저장
    save_current_state()
    # 안전하게 종료
    sys.exit(0)

# 주기적으로 중단 신호 확인
while True:
    check_spot_interruption()
    time.sleep(5)
```

### 3. Spot Instance 하이버네이션
> **비유**: 컴퓨터 절전 모드 - 메모리 상태를 디스크에 저장

#### 하이버네이션 조건
- **지원 인스턴스**: M3, M4, M5, C3, C4, C5, R3, R4, R5
- **루트 볼륨**: EBS 암호화 필수
- **메모리 크기**: 150GB 이하
- **운영체제**: Amazon Linux 2, Ubuntu, Windows

#### 하이버네이션 설정
```bash
# 인스턴스 생성 시 하이버네이션 활성화
aws ec2 run-instances \
    --image-id ami-12345678 \
    --instance-type m5.large \
    --hibernation-options Configured=true \
    --block-device-mappings '[{
        "DeviceName": "/dev/xvda",
        "Ebs": {
            "VolumeSize": 20,
            "Encrypted": true
        }
    }]'
```

## 📊 강사 시연: Spot Fleet 및 Savings Plans 활용

### 시연 1: Uber의 Spot Fleet 활용 사례
**상황**: 대용량 데이터 처리 작업의 비용 최적화

#### Spot Fleet 구성 전략
```
기존 방식:
- 단일 인스턴스 유형 (c5.4xlarge)
- 중단률: 15-20%
- 월 비용: $15,000

Spot Fleet 적용 후:
- 다중 인스턴스 유형: c5.4xlarge, m5.4xlarge, r5.4xlarge
- 다중 AZ 분산: us-east-1a, 1b, 1c
- capacityOptimized 전략 사용
- 중단률: 3-5%로 감소
- 월 비용: $4,500 (70% 절약)

핵심 성공 요인:
- 여러 인스턴스 유형 조합
- 지리적 분산 배치
- 자동 재시작 로직 구현
```

### 시연 2: Savings Plans 권장사항 분석
**강사 시연 내용**: Cost Explorer를 통한 비용 분석

#### 단계별 분석 과정
```
1. 현재 사용량 분석:
   - 지난 3개월 사용 패턴 확인
   - 서비스별 비용 분포 (EC2, Fargate, Lambda)
   - 안정적 사용량 vs 가변 사용량 구분

2. 권장사항 비교:
   - Compute Savings Plans: $800/월 (33% 절약)
   - EC2 Instance Savings Plans: $720/월 (40% 절약)
   - 유연성 vs 비용 절약 트레이드오프

3. 최적 전략 수립:
   - 베이스라인: EC2 Instance Savings Plans
   - 가변 부분: Compute Savings Plans
   - 피크: On-Demand + Spot 조합
```

### 시연 3: 실시간 비용 모니터링 설정
**강사 시연**: CloudWatch를 통한 비용 알림 설정

#### 주요 모니터링 지표
```
1. Spot Instance 중단 알림:
   - 중단 빈도 모니터링
   - 임계값: 시간당 5회 이상
   - 액션: SNS 알림 + 자동 인스턴스 추가

2. Savings Plans 활용률:
   - 목표: 90% 이상 활용률 유지
   - 알림: 80% 미만 시 알림
   - 액션: 추가 약정 구매 검토

3. 예산 초과 알림:
   - 월 예산 대비 80%, 100% 단계별 알림
   - 예상 비용 초과 시 사전 알림
```

## 📊 비용 최적화 전략

### 1. 혼합 구매 전략
```
권장 비율:
- Reserved Instances/Savings Plans: 60-70% (베이스라인)
- On-Demand: 20-30% (예측 불가능한 부분)
- Spot Instances: 10-20% (중단 허용 가능한 워크로드)
```

### 2. 단계별 최적화 접근법

#### Phase 1: 현황 분석 (1개월)
- **사용량 패턴 분석**: CloudWatch 메트릭 수집
- **비용 분석**: Cost Explorer로 서비스별 비용 확인
- **워크로드 분류**: 중요도 및 중단 허용성 평가

#### Phase 2: 초기 최적화 (2-3개월)
- **Spot Instance 도입**: 개발/테스트 환경부터 시작
- **Right Sizing**: 과도하게 프로비저닝된 인스턴스 조정
- **스케줄링**: 비업무 시간 인스턴스 자동 중지

#### Phase 3: 고급 최적화 (6개월 이후)
- **Savings Plans 구매**: 안정적인 사용량 기반
- **Spot Fleet 활용**: 프로덕션 워크로드 일부 적용
- **자동화**: Lambda를 활용한 비용 최적화 자동화

### 3. 모니터링 및 알림 설정

#### CloudWatch 알림 설정
```bash
# 스팟 인스턴스 중단 알림
aws cloudwatch put-metric-alarm \
    --alarm-name "SpotInstanceTermination" \
    --alarm-description "Spot instance termination alert" \
    --metric-name "SpotInstanceTerminating" \
    --namespace "AWS/EC2" \
    --statistic "Sum" \
    --period 300 \
    --threshold 1 \
    --comparison-operator "GreaterThanOrEqualToThreshold" \
    --alarm-actions "arn:aws:sns:us-east-1:123456789012:spot-alerts"
```

#### 비용 예산 알림
```bash
# 월 예산 초과 알림
aws budgets create-budget \
    --account-id 123456789012 \
    --budget '{
        "BudgetName": "EC2-Monthly-Budget",
        "BudgetLimit": {
            "Amount": "1000",
            "Unit": "USD"
        },
        "TimeUnit": "MONTHLY",
        "BudgetType": "COST"
    }' \
    --notifications-with-subscribers '[{
        "Notification": {
            "NotificationType": "ACTUAL",
            "ComparisonOperator": "GREATER_THAN",
            "Threshold": 80
        },
        "Subscribers": [{
            "SubscriptionType": "EMAIL",
            "Address": "admin@company.com"
        }]
    }]'
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **서비스 혼합 환경**: EC2 + Fargate + Lambda 비용 최적화
2. **글로벌 워크로드**: 리전 간 유연성이 필요한 경우
3. **배치 처리**: 중단 허용 가능한 대용량 작업
4. **개발/테스트**: 비정기적 사용 패턴

### 핵심 암기 사항
- **Compute Savings Plans**: 최대 66% 할인, 모든 컴퓨팅 서비스
- **EC2 Instance Savings Plans**: 최대 72% 할인, EC2만
- **Spot Fleet**: 다중 인스턴스 유형, 자동 교체
- **하이버네이션**: EBS 암호화 필수, 150GB 메모리 제한

### 함정 문제 주의사항
- **Savings Plans vs RI**: Savings Plans가 더 유연함
- **Spot Instance 적용**: 데이터베이스나 상태 저장 서비스에는 부적합
- **하이버네이션 조건**: 모든 인스턴스 유형이 지원되지 않음

## 💡 실무 팁

### Savings Plans 구매 전략
1. **점진적 구매**: 한 번에 모든 용량을 약정하지 말고 단계적 접근
2. **사용량 모니터링**: 최소 3개월 사용 데이터 기반 결정
3. **유연성 우선**: 확실하지 않으면 Compute Savings Plans 선택

### Spot Instance 활용 팁
1. **다양성 확보**: 여러 인스턴스 유형과 AZ 활용
2. **상태 저장**: 중단에 대비한 체크포인트 메커니즘 구현
3. **모니터링**: 중단 패턴 분석으로 최적 시간대 파악

---

## 📝 퀴즈

### 문제 1
EC2, Fargate, Lambda를 모두 사용하는 환경에서 최대한 유연하게 비용을 절약하고 싶습니다. 가장 적합한 옵션은?

A) EC2 Instance Savings Plans
B) Compute Savings Plans
C) Reserved Instances
D) Spot Instances

**정답: B) Compute Savings Plans**
**해설**: 모든 컴퓨팅 서비스(EC2, Fargate, Lambda)에 적용 가능하며 최대 유연성을 제공합니다.

### 문제 2
대용량 배치 처리 작업에서 스팟 인스턴스 중단을 최소화하려면?

A) lowestPrice 할당 전략 사용
B) 단일 인스턴스 유형 사용
C) capacityOptimized 할당 전략 사용
D) 단일 AZ에 집중 배치

**정답: C) capacityOptimized 할당 전략 사용**
**해설**: capacityOptimized 전략은 중단 가능성이 낮은 스팟 풀을 우선 선택합니다.

### 문제 3
스팟 인스턴스 하이버네이션을 사용하기 위한 필수 조건은?

A) 인스턴스 스토어 사용
B) EBS 루트 볼륨 암호화
C) 메모리 200GB 이하
D) 모든 인스턴스 유형 지원

**정답: B) EBS 루트 볼륨 암호화**
**해설**: 하이버네이션을 위해서는 EBS 루트 볼륨이 암호화되어야 하며, 메모리는 150GB 이하여야 합니다.

---

## 🔗 AWS 공식 문서 참고 자료

### AWS Savings Plans 공식 가이드
- [Savings Plans 개요](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)
- [Compute Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html#compute-savings-plans)
- [EC2 Instance Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html#ec2-instance-savings-plans)
- [Savings Plans 구매 가이드](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-purchasing.html)
- [Savings Plans 사용률 보고서](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-utilization.html)
- [Savings Plans vs Reserved Instances](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-applying.html#ri-vs-sp)

### Spot Instance 고급 기능
- [Spot Fleet 개요](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet.html)
- [Spot Fleet 구성](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet-requests.html)
- [Spot Fleet 할당 전략](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet-allocation-strategy.html)
- [스팟 인스턴스 하이버네이션](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html#hibernate-spot-instances)
- [스팟 인스턴스 중단 알림](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html#spot-instance-termination-notices)
- [Spot Instance Advisor](https://aws.amazon.com/ec2/spot/instance-advisor/)

### 비용 최적화 도구
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
- [AWS Cost Anomaly Detection](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-ad.html)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html)

### 요금 및 과금
- [Savings Plans 요금](https://aws.amazon.com/savingsplans/pricing/)
- [EC2 Spot 요금](https://aws.amazon.com/ec2/spot/pricing/)
- [AWS 요금 계산기](https://calculator.aws/)
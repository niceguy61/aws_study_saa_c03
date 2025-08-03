# Day 1-4: Auto Scaling 비용 최적화

## 🎯 학습 목표
- Auto Scaling의 비용 최적화 전략 완전 이해
- 예측적 스케일링을 통한 사전 비용 관리
- 스케줄 기반 스케일링으로 정기적 비용 절감
- 다양한 스케일링 정책의 비용 효율성 비교

## 📚 Auto Scaling 비용 최적화 개념

### 1. Auto Scaling과 비용의 관계
> **비유**: 택시 회사 운영 - 수요에 따라 택시 대수를 조절하여 운영비 최적화

#### 비용 최적화 원리
- **수요 기반 확장**: 실제 필요한 만큼만 리소스 사용
- **자동 축소**: 수요 감소 시 즉시 리소스 해제
- **예측적 관리**: 패턴 분석으로 사전 준비
- **정책 최적화**: 다양한 메트릭 조합으로 정밀 제어

#### 비용 절감 효과
```
일반적인 절감 효과:
- 정적 프로비저닝 대비: 30-50% 비용 절감
- 수동 관리 대비: 20-30% 운영 효율성 향상
- 예측적 스케일링 추가 시: 10-15% 추가 절감
```

### 2. 스케일링 정책별 비용 특성

```mermaid
graph TB
    A[스케일링 정책 비교] --> B[Target Tracking]
    A --> C[Step Scaling]
    A --> D[Simple Scaling]
    
    B --> B1[비용 효율성: ★★★★☆]
    B --> B2[안정적 비용 예측]
    B --> B3[자동 스케일 아웃/인]
    
    C --> C1[비용 효율성: ★★★★★]
    C --> C2[정밀한 비용 제어]
    C --> C3[단계별 확장]
    
    D --> D1[비용 효율성: ★★★☆☆]
    D --> D2[반응 속도 느림]
    D --> D3[비효율적 리소스 사용]
    
    style C fill:#c8e6c9
    style B fill:#e3f2fd
    style D fill:#ffcdd2
```

#### Target Tracking Scaling (목표 추적 스케일링)
```
특징:
- 목표 메트릭 값 유지
- 자동 스케일 아웃/인
- 가장 일반적인 방식

비용 효율성: ★★★★☆
- 안정적인 비용 예측 가능
- 급격한 변화에 대응 속도 제한
```

#### Step Scaling (단계별 스케일링)
```
특징:
- 임계값 기반 단계별 확장
- 세밀한 제어 가능
- 복잡한 정책 설정

비용 효율성: ★★★★★
- 정밀한 비용 제어
- 과도한 확장 방지
```

#### Simple Scaling (단순 스케일링)
```
특징:
- 단일 임계값 기반
- 쿨다운 기간 필수
- 가장 단순한 방식

비용 효율성: ★★★☆☆
- 반응 속도 느림
- 비효율적 리소스 사용 가능
```

## 🔮 예측적 스케일링 (Predictive Scaling)

### 1. 예측적 스케일링 개요
> **비유**: 날씨 예보 - 과거 데이터로 미래 수요 예측

#### 핵심 기능
- **ML 기반 예측**: 과거 패턴 분석으로 미래 수요 예측
- **사전 확장**: 수요 증가 전 미리 인스턴스 준비
- **비용 최적화**: 불필요한 대기 시간 제거
- **성능 보장**: 트래픽 급증에도 안정적 서비스

### 2. 예측적 스케일링 설정

#### 1단계: 예측적 스케일링 정책 생성
```json
{
    "PolicyName": "PredictiveScalingPolicy",
    "PolicyType": "PredictiveScaling",
    "PredictiveScalingConfiguration": {
        "MetricSpecifications": [
            {
                "TargetValue": 70.0,
                "PredefinedMetricSpecification": {
                    "PredefinedMetricType": "ASGAverageCPUUtilization"
                }
            }
        ],
        "Mode": "ForecastAndScale",
        "SchedulingBufferTime": 300,
        "MaxCapacityBreachBehavior": "HonorMaxCapacity",
        "MaxCapacityBuffer": 10
    }
}
```

#### 2단계: CLI를 통한 정책 적용
```bash
# 예측적 스케일링 정책 생성
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name my-asg \
    --policy-name PredictiveScalingPolicy \
    --policy-type PredictiveScaling \
    --predictive-scaling-configuration file://predictive-scaling-config.json

# 정책 상태 확인
aws autoscaling describe-policies \
    --auto-scaling-group-name my-asg \
    --policy-names PredictiveScalingPolicy
```

### 3. 예측적 스케일링 모드

#### ForecastOnly (예측만)
```
특징:
- 예측 결과만 제공
- 실제 스케일링 수행 안 함
- 예측 정확도 검증용

사용 시기:
- 초기 도입 단계
- 예측 모델 검증
- 기존 정책과 비교 분석
```

#### ForecastAndScale (예측 및 스케일링)
```
특징:
- 예측 기반 자동 스케일링
- 실제 용량 조정 수행
- 완전 자동화 모드

사용 시기:
- 예측 정확도 검증 완료
- 프로덕션 환경 적용
- 완전 자동화 운영
```

### 4. 예측적 스케일링 비용 분석

#### 비용 절감 시나리오
```python
# 예측적 스케일링 비용 분석 예시
def analyze_predictive_scaling_savings():
    # 기존 반응형 스케일링
    reactive_costs = {
        'over_provisioning': 1200,  # 과도한 프로비저닝 비용
        'under_provisioning_penalty': 800,  # 성능 저하로 인한 비즈니스 손실
        'manual_intervention': 400  # 수동 개입 비용
    }
    
    # 예측적 스케일링
    predictive_costs = {
        'optimal_provisioning': 1000,  # 최적화된 프로비저닝
        'prediction_overhead': 50,  # 예측 서비스 비용
        'buffer_cost': 100  # 안전 버퍼 비용
    }
    
    reactive_total = sum(reactive_costs.values())
    predictive_total = sum(predictive_costs.values())
    
    savings = reactive_total - predictive_total
    savings_percentage = (savings / reactive_total) * 100
    
    print(f"반응형 스케일링 총 비용: ${reactive_total}")
    print(f"예측적 스케일링 총 비용: ${predictive_total}")
    print(f"월간 절약액: ${savings} ({savings_percentage:.1f}%)")
    
    return savings, savings_percentage

# 실행
savings, percentage = analyze_predictive_scaling_savings()
```

## 📅 스케줄 기반 스케일링

### 1. 스케줄 기반 스케일링 개요
> **비유**: 버스 운행 시간표 - 정해진 시간에 정해진 대수 운행

#### 적용 시나리오
- **업무 시간 패턴**: 9-18시 트래픽 집중
- **주말/휴일**: 트래픽 감소
- **계절성 패턴**: 특정 시기 트래픽 증가
- **배치 작업**: 정해진 시간 대용량 처리

### 2. 스케줄 액션 설정

#### 업무 시간 기반 스케줄링
```bash
# 업무 시간 시작 (오전 8시)
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name my-web-asg \
    --scheduled-action-name "scale-up-business-hours" \
    --recurrence "0 8 * * MON-FRI" \
    --min-size 3 \
    --max-size 10 \
    --desired-capacity 5

# 업무 시간 종료 (오후 7시)
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name my-web-asg \
    --scheduled-action-name "scale-down-after-hours" \
    --recurrence "0 19 * * MON-FRI" \
    --min-size 1 \
    --max-size 3 \
    --desired-capacity 2

# 주말 최소 운영
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name my-web-asg \
    --scheduled-action-name "weekend-minimal" \
    --recurrence "0 0 * * SAT" \
    --min-size 1 \
    --max-size 2 \
    --desired-capacity 1
```

#### 계절성 패턴 대응
```bash
# 블랙프라이데이 대비 (11월 마지막 금요일)
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name ecommerce-asg \
    --scheduled-action-name "black-friday-prep" \
    --start-time "2023-11-24T06:00:00Z" \
    --end-time "2023-11-25T06:00:00Z" \
    --min-size 10 \
    --max-size 50 \
    --desired-capacity 20

# 연말 트래픽 증가 대비
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name ecommerce-asg \
    --scheduled-action-name "year-end-traffic" \
    --start-time "2023-12-15T00:00:00Z" \
    --end-time "2024-01-05T00:00:00Z" \
    --min-size 5 \
    --max-size 30 \
    --desired-capacity 10
```

### 3. 스케줄 기반 비용 절감 계산

#### 비용 절감 시뮬레이션
```python
def calculate_scheduled_scaling_savings():
    # 시간별 트래픽 패턴 (상대적 비율)
    hourly_traffic = {
        0: 0.1, 1: 0.05, 2: 0.05, 3: 0.05, 4: 0.05, 5: 0.1,
        6: 0.2, 7: 0.4, 8: 0.7, 9: 1.0, 10: 1.0, 11: 1.0,
        12: 0.8, 13: 1.0, 14: 1.0, 15: 1.0, 16: 0.9, 17: 0.7,
        18: 0.5, 19: 0.3, 20: 0.2, 21: 0.2, 22: 0.15, 23: 0.1
    }
    
    # 인스턴스 시간당 비용
    instance_cost_per_hour = 0.096  # m5.large
    
    # 정적 프로비저닝 (피크 기준)
    static_instances = 10
    static_daily_cost = static_instances * instance_cost_per_hour * 24
    
    # 스케줄 기반 동적 프로비저닝
    dynamic_daily_cost = 0
    for hour, traffic_ratio in hourly_traffic.items():
        required_instances = max(1, int(static_instances * traffic_ratio))
        dynamic_daily_cost += required_instances * instance_cost_per_hour
    
    daily_savings = static_daily_cost - dynamic_daily_cost
    monthly_savings = daily_savings * 30
    savings_percentage = (daily_savings / static_daily_cost) * 100
    
    print(f"정적 프로비저닝 일일 비용: ${static_daily_cost:.2f}")
    print(f"동적 프로비저닝 일일 비용: ${dynamic_daily_cost:.2f}")
    print(f"일일 절약액: ${daily_savings:.2f}")
    print(f"월간 절약액: ${monthly_savings:.2f}")
    print(f"절약률: {savings_percentage:.1f}%")
    
    return monthly_savings, savings_percentage

# 실행
monthly_savings, percentage = calculate_scheduled_scaling_savings()
```

## 🏗️ 실습: 통합 스케일링 전략 구현

### 실습 1: 다중 정책 조합 설정

#### 1단계: Target Tracking + Scheduled Scaling 조합
```bash
# 1. Target Tracking 정책 생성 (기본 정책)
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name my-asg \
    --policy-name cpu-target-tracking \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration '{
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ASGAverageCPUUtilization"
        },
        "TargetValue": 70.0,
        "ScaleOutCooldown": 300,
        "ScaleInCooldown": 300
    }'

# 2. 업무 시간 스케줄 액션
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name my-asg \
    --scheduled-action-name business-hours-start \
    --recurrence "0 8 * * MON-FRI" \
    --min-size 3 \
    --max-size 15 \
    --desired-capacity 5

# 3. 야간 시간 스케줄 액션
aws autoscaling put-scheduled-update-group-action \
    --auto-scaling-group-name my-asg \
    --scheduled-action-name after-hours \
    --recurrence "0 20 * * MON-FRI" \
    --min-size 1 \
    --max-size 5 \
    --desired-capacity 2
```

#### 2단계: 예측적 스케일링 추가
```json
{
    "PolicyName": "comprehensive-predictive-policy",
    "PolicyType": "PredictiveScaling",
    "PredictiveScalingConfiguration": {
        "MetricSpecifications": [
            {
                "TargetValue": 70.0,
                "PredefinedMetricSpecification": {
                    "PredefinedMetricType": "ASGAverageCPUUtilization"
                }
            }
        ],
        "Mode": "ForecastAndScale",
        "SchedulingBufferTime": 300,
        "MaxCapacityBreachBehavior": "HonorMaxCapacity",
        "MaxCapacityBuffer": 20
    }
}
```

### 실습 2: 비용 모니터링 대시보드 구성

#### CloudWatch 대시보드 생성
```json
{
    "widgets": [
        {
            "type": "metric",
            "properties": {
                "metrics": [
                    ["AWS/AutoScaling", "GroupDesiredCapacity", "AutoScalingGroupName", "my-asg"],
                    [".", "GroupInServiceInstances", ".", "."],
                    [".", "GroupTotalInstances", ".", "."]
                ],
                "period": 300,
                "stat": "Average",
                "region": "us-east-1",
                "title": "Auto Scaling Group Capacity"
            }
        },
        {
            "type": "metric",
            "properties": {
                "metrics": [
                    ["AWS/EC2", "CPUUtilization", "AutoScalingGroupName", "my-asg"]
                ],
                "period": 300,
                "stat": "Average",
                "region": "us-east-1",
                "title": "Average CPU Utilization"
            }
        }
    ]
}
```

#### 비용 추적 Lambda 함수
```python
import boto3
import json
from datetime import datetime, timedelta

def lambda_handler(event, context):
    autoscaling = boto3.client('autoscaling')
    cloudwatch = boto3.client('cloudwatch')
    
    # Auto Scaling Group 정보 조회
    asg_response = autoscaling.describe_auto_scaling_groups(
        AutoScalingGroupNames=['my-asg']
    )
    
    if not asg_response['AutoScalingGroups']:
        return {'statusCode': 404, 'body': 'ASG not found'}
    
    asg = asg_response['AutoScalingGroups'][0]
    current_capacity = asg['DesiredCapacity']
    
    # 지난 24시간 평균 용량 계산
    end_time = datetime.utcnow()
    start_time = end_time - timedelta(hours=24)
    
    capacity_metrics = cloudwatch.get_metric_statistics(
        Namespace='AWS/AutoScaling',
        MetricName='GroupDesiredCapacity',
        Dimensions=[
            {
                'Name': 'AutoScalingGroupName',
                'Value': 'my-asg'
            }
        ],
        StartTime=start_time,
        EndTime=end_time,
        Period=3600,  # 1시간 간격
        Statistics=['Average']
    )
    
    if capacity_metrics['Datapoints']:
        avg_capacity = sum(dp['Average'] for dp in capacity_metrics['Datapoints']) / len(capacity_metrics['Datapoints'])
        
        # 비용 계산 (m5.large 기준)
        hourly_cost = 0.096
        daily_cost = avg_capacity * hourly_cost * 24
        monthly_cost = daily_cost * 30
        
        # 정적 프로비저닝과 비교 (최대 용량 기준)
        max_capacity = asg['MaxSize']
        static_monthly_cost = max_capacity * hourly_cost * 24 * 30
        savings = static_monthly_cost - monthly_cost
        savings_percentage = (savings / static_monthly_cost) * 100
        
        # CloudWatch 커스텀 메트릭으로 전송
        cloudwatch.put_metric_data(
            Namespace='Custom/AutoScaling',
            MetricData=[
                {
                    'MetricName': 'MonthlyCost',
                    'Value': monthly_cost,
                    'Unit': 'None'
                },
                {
                    'MetricName': 'MonthlySavings',
                    'Value': savings,
                    'Unit': 'None'
                },
                {
                    'MetricName': 'SavingsPercentage',
                    'Value': savings_percentage,
                    'Unit': 'Percent'
                }
            ]
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'current_capacity': current_capacity,
                'avg_capacity_24h': round(avg_capacity, 2),
                'monthly_cost': round(monthly_cost, 2),
                'monthly_savings': round(savings, 2),
                'savings_percentage': round(savings_percentage, 1)
            })
        }
    
    return {'statusCode': 200, 'body': 'No data available'}
```

## 📊 고급 비용 최적화 전략

### 1. 혼합 인스턴스 유형 활용

#### Mixed Instance Policy 설정
```json
{
    "LaunchTemplate": {
        "LaunchTemplateSpecification": {
            "LaunchTemplateName": "my-launch-template",
            "Version": "$Latest"
        },
        "Overrides": [
            {
                "InstanceType": "m5.large",
                "WeightedCapacity": "1"
            },
            {
                "InstanceType": "m5a.large",
                "WeightedCapacity": "1"
            },
            {
                "InstanceType": "m4.large",
                "WeightedCapacity": "1"
            }
        ]
    },
    "InstancesDistribution": {
        "OnDemandAllocationStrategy": "prioritized",
        "OnDemandBaseCapacity": 2,
        "OnDemandPercentageAboveBaseCapacity": 30,
        "SpotAllocationStrategy": "capacity-optimized",
        "SpotInstancePools": 3,
        "SpotMaxPrice": "0.05"
    }
}
```

### 2. Warm Pool 활용

#### Warm Pool 설정으로 시작 시간 단축
```bash
# Warm Pool 생성
aws autoscaling put-warm-pool \
    --auto-scaling-group-name my-asg \
    --max-group-prepared-capacity 5 \
    --min-size 2 \
    --pool-state Stopped \
    --instance-reuse-policy ReuseOnScaleIn=true
```

#### Warm Pool 비용 효과
```
일반 스케일링:
- 인스턴스 시작 시간: 2-3분
- 애플리케이션 준비 시간: 3-5분
- 총 준비 시간: 5-8분

Warm Pool 사용:
- 인스턴스 시작 시간: 30초
- 애플리케이션 준비 시간: 1분
- 총 준비 시간: 1.5분
- 응답성 향상: 70-80%
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **정기적 패턴**: 업무 시간 기반 스케일링
2. **예측 가능한 이벤트**: 블랙프라이데이, 연말 등
3. **비용 최적화**: 다양한 스케일링 정책 조합
4. **성능 vs 비용**: 적절한 균형점 찾기

### 핵심 암기 사항
- **예측적 스케일링**: ML 기반, 사전 확장
- **스케줄 기반**: 정기적 패턴, cron 표현식
- **Target Tracking**: 목표값 유지, 가장 일반적
- **Mixed Instance**: 온디맨드 + 스팟 조합

### 함정 문제 주의사항
- **쿨다운 시간**: Simple Scaling에만 적용
- **예측적 스케일링**: 최소 14일 데이터 필요
- **스케줄 액션**: UTC 시간 기준
- **Warm Pool**: 모든 인스턴스 유형이 지원되지 않음

## 💡 실무 팁

### 스케일링 정책 최적화
1. **단계적 도입**: Target Tracking → Scheduled → Predictive 순서
2. **충분한 테스트**: 프로덕션 적용 전 충분한 검증
3. **모니터링 강화**: 스케일링 이벤트 및 비용 추적
4. **정기적 리뷰**: 월 단위 정책 효과성 검토

### 비용 모니터링 체계
1. **실시간 알림**: 예상 비용 초과 시 즉시 알림
2. **트렌드 분석**: 주간, 월간 비용 패턴 분석
3. **ROI 측정**: 스케일링으로 인한 비즈니스 효과 측정
4. **지속적 개선**: 데이터 기반 정책 개선

---

## 📝 퀴즈

### 문제 1
업무 시간(9-18시)에만 트래픽이 집중되는 웹 애플리케이션의 비용을 최적화하려면?

A) Target Tracking Scaling만 사용
B) Predictive Scaling만 사용
C) Scheduled Scaling + Target Tracking 조합
D) Simple Scaling 사용

**정답: C) Scheduled Scaling + Target Tracking 조합**
**해설**: 정기적 패턴은 Scheduled Scaling으로, 예상치 못한 변화는 Target Tracking으로 대응하는 것이 최적입니다.

### 문제 2
예측적 스케일링을 사용하기 위한 최소 요구사항은?

A) 7일간의 메트릭 데이터
B) 14일간의 메트릭 데이터
C) 30일간의 메트릭 데이터
D) CloudWatch Agent 설치

**정답: B) 14일간의 메트릭 데이터**
**해설**: 예측적 스케일링은 ML 모델 학습을 위해 최소 14일간의 메트릭 데이터가 필요합니다.

### 문제 3
Warm Pool의 주요 장점은?

A) 비용 절감
B) 인스턴스 시작 시간 단축
C) 보안 강화
D) 네트워크 성능 향상

**정답: B) 인스턴스 시작 시간 단축**
**해설**: Warm Pool은 미리 준비된 인스턴스를 사용하여 스케일 아웃 시 시작 시간을 크게 단축시킵니다.

---

## 🔗 AWS 공식 문서 참고 자료

### Auto Scaling 공식 가이드
- [Auto Scaling 개요](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Auto Scaling 시작하기](https://docs.aws.amazon.com/autoscaling/ec2/userguide/GettingStartedTutorial.html)
- [Auto Scaling 정책 유형](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)

### 예측적 스케일링 (Predictive Scaling)
- [예측적 스케일링 개요](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html)
- [예측적 스케일링 설정](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling-policy.html)
- [예측적 스케일링 모니터링](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-cloudwatch-monitoring.html)

### 스케줄 기반 스케일링
- [스케줄 액션 개요](https://docs.aws.amazon.com/autoscaling/ec2/userguide/schedule_time.html)
- [스케줄 액션 생성](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html)
- [Cron 표현식](https://docs.aws.amazon.com/autoscaling/ec2/userguide/schedule_time.html#schedule-cron-expressions)

### 고급 스케일링 기능
- [Warm Pool 개요](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [Warm Pool 설정](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools-tutorial.html)
- [혼합 인스턴스 유형](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-purchase-options.html)
- [인스턴스 새로 고침](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html)

### 모니터링 및 비용 최적화
- [Auto Scaling CloudWatch 메트릭](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-cloudwatch-monitoring.html)
- [Auto Scaling 비용 최적화](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-benefits.html)
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
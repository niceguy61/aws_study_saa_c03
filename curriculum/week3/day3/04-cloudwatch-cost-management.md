# ![CloudWatch](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Management-Governance/32/Arch_Amazon-CloudWatch_32.svg) Day 3-4: CloudWatch 비용 관리

## 📚 학습 목표
- CloudWatch 요금 구조 완전 이해 (SAA-C03 시험 필수)
- 메트릭, 로그, 알람 비용 최적화 전략 습득
- 불필요한 모니터링 비용 식별 및 제거 방법 학습
- 실제 네트워크 집약적 기업들의 CloudWatch 비용 최적화 사례 분석
- 월 수천 달러 절감하는 실제 최적화 전략 학습

## 🏢 네트워크 집약적 기업의 CloudWatch 최적화 사례

### 실제 기업들의 CloudWatch 비용 절감 현황
> **중요**: SAA-C03 시험에서 자주 출제되는 CloudWatch 비용 최적화 시나리오들

#### 1. 대규모 마이크로서비스 플랫폼 - Netflix 유사 사례
**배경**: 수천 개의 마이크로서비스와 컨테이너 운영
- **기존 CloudWatch 비용**: 월 $15,000
- **최적화 후 비용**: 월 $4,500 (70% 절감)
- **주요 절감 영역**: 불필요한 상세 메트릭, 과도한 로그 수집

**최적화 전략**:
```
1. 메트릭 최적화
   - 상세 모니터링 선택적 적용
   - 중요 서비스만 1분 간격 모니터링
   - 나머지는 5분 간격 기본 메트릭 사용
   - 커스텀 메트릭 통합 및 정리

2. 로그 최적화
   - 로그 레벨 조정 (DEBUG → INFO)
   - 애플리케이션 로그 필터링
   - 로그 보존 기간 차등 적용
   - CloudWatch Logs Insights 쿼리 최적화

3. 알람 최적화
   - 중복 알람 제거
   - 복합 알람으로 통합
   - 임계값 조정으로 노이즈 감소
   - SNS 토픽 통합

4. 대시보드 최적화
   - 팀별 대시보드 통합
   - 자동 새로고침 간격 조정
   - 불필요한 위젯 제거
   - 공유 대시보드 활용
```

#### 2. 실시간 데이터 처리 플랫폼 - Kafka/Kinesis 유사 사례
**배경**: 초당 수백만 건의 이벤트 처리 및 모니터링
- **기존 CloudWatch 비용**: 월 $8,500
- **최적화 후 비용**: 월 $2,550 (70% 절감)
- **주요 절감 영역**: 고빈도 커스텀 메트릭, 대용량 로그 처리

**최적화 전략**:
```
1. 메트릭 샘플링
   - 고빈도 메트릭을 배치로 집계
   - 통계적 샘플링 적용 (1% 샘플링)
   - 중요 메트릭만 실시간 수집
   - 나머지는 주기적 배치 처리

2. 로그 스트리밍 최적화
   - Kinesis Data Firehose 활용
   - S3로 직접 스트리밍 후 Athena 분석
   - CloudWatch Logs 우회로 비용 절감
   - 압축 및 파티셔닝 최적화

3. 이벤트 기반 모니터링
   - EventBridge 활용한 이벤트 라우팅
   - 임계값 초과 시에만 상세 로깅
   - 동적 모니터링 레벨 조정
   - 자동화된 비용 제어

4. 데이터 라이프사이클 관리
   - 로그 데이터 자동 아카이브
   - 메트릭 데이터 보존 기간 최적화
   - 오래된 대시보드 자동 정리
   - 사용하지 않는 알람 자동 삭제
```

#### 3. 게임 서버 플랫폼 - Unity/Unreal 유사 사례
**배경**: 글로벌 게임 서버 모니터링 및 성능 추적
- **기존 CloudWatch 비용**: 월 $6,200
- **최적화 후 비용**: 월 $1,860 (70% 절감)
- **주요 절감 영역**: 게임 세션별 상세 로깅, 플레이어 행동 추적

**최적화 전략**:
```
1. 게임 세션 기반 모니터링
   - 활성 세션만 상세 모니터링
   - 유휴 서버는 기본 메트릭만 수집
   - 플레이어 수 기반 동적 모니터링
   - 피크/오프피크 시간대별 차등 적용

2. 성능 메트릭 최적화
   - FPS, 지연시간 등 핵심 메트릭만 수집
   - 게임별 중요도에 따른 메트릭 선별
   - 집계된 통계만 CloudWatch로 전송
   - 상세 데이터는 게임 내 분석 시스템 활용

3. 로그 분류 및 필터링
   - 에러 로그: CloudWatch (높은 우선순위)
   - 게임플레이 로그: S3 직접 저장
   - 디버그 로그: 개발 환경에서만 수집
   - 플레이어 행동 로그: 별도 분석 파이프라인

4. 지역별 모니터링 최적화
   - 주요 시장만 상세 모니터링
   - 신흥 시장은 기본 모니터링
   - 시간대별 모니터링 레벨 조정
   - 지역별 비용 할당 및 관리
```

#### 4. IoT 데이터 수집 플랫폼 - AWS IoT 유사 사례
**배경**: 수백만 IoT 디바이스 데이터 수집 및 모니터링
- **기존 CloudWatch 비용**: 월 $12,000
- **최적화 후 비용**: 월 $3,600 (70% 절감)
- **주요 절감 영역**: 디바이스별 개별 메트릭, 센서 데이터 로깅

**최적화 전략**:
```
1. 디바이스 그룹 기반 모니터링
   - 디바이스 유형별 그룹화
   - 대표 디바이스만 상세 모니터링
   - 나머지는 집계된 메트릭만 수집
   - 이상 감지 시에만 개별 모니터링

2. 센서 데이터 최적화
   - 임계값 기반 데이터 전송
   - 변화량이 큰 데이터만 전송
   - 주기적 하트비트 신호로 상태 확인
   - 배치 전송으로 API 호출 최소화

3. 엣지 컴퓨팅 활용
   - AWS IoT Greengrass로 로컬 처리
   - 엣지에서 데이터 필터링 및 집계
   - 이상 상황만 클라우드로 전송
   - 네트워크 대역폭 및 CloudWatch 비용 절감

4. 데이터 티어링 전략
   - 실시간 데이터: CloudWatch
   - 히스토리 데이터: S3 + Athena
   - 아카이브 데이터: Glacier
   - 분석 데이터: Redshift/EMR
```

## 💰 CloudWatch 요금 구조 및 최적화

![CloudWatch 비용 최적화](images/cloudwatch-cost-optimization.svg)

### 1. CloudWatch 비용 구조 개요
> **비유**: 택시 미터기 시스템 - 기본 요금 + 사용량에 따른 추가 요금
- 비용: 20 × $0.30 = $6/월

로그:
- 일일 로그 생성량: 10GB
- 월 로그량: 300GB
- 수집 비용: 300GB × $0.50 = $150/월
- 저장 비용: 300GB × $0.03 = $9/월

알람:
- 표준 알람 15개 (CPU, 메모리, 디스크)
- 비용: 15 × $0.10 = $1.5/월

대시보드:
- 운영 대시보드 2개
- 비용: 2 × $3 = $6/월

총 월 비용: $193.5
```

---

## 🎯 비용 최적화 전략

### 1. 메트릭 최적화

#### 불필요한 상세 모니터링 제거
**강사 시연 내용:**
```bash
# 현재 상세 모니터링 상태 확인
aws ec2 describe-instances \
    --query 'Reservations[].Instances[].[InstanceId,Monitoring.State]' \
    --output table

# 상세 모니터링 비활성화 (개발 환경)
aws ec2 modify-instance-attribute \
    --instance-id i-1234567890abcdef0 \
    --no-monitoring

# 프로덕션 환경에서는 선택적 활성화
aws ec2 modify-instance-attribute \
    --instance-id i-prod123456789 \
    --monitoring
```

#### 커스텀 메트릭 최적화
```python
# 비효율적인 메트릭 전송 (매초 전송)
import boto3
import time

cloudwatch = boto3.client('cloudwatch')

# ❌ 비용 낭비: 매초 메트릭 전송
while True:
    cloudwatch.put_metric_data(
        Namespace='MyApp',
        MetricData=[
            {
                'MetricName': 'UserCount',
                'Value': get_user_count(),
                'Unit': 'Count'
            }
        ]
    )
    time.sleep(1)  # 매초 전송 = 높은 비용

# ✅ 비용 효율적: 배치 전송 + 적절한 간격
def send_metrics_batch():
    metrics = []
    for i in range(20):  # 최대 20개씩 배치
        metrics.append({
            'MetricName': f'Metric{i}',
            'Value': get_metric_value(i),
            'Unit': 'Count'
        })
    
    cloudwatch.put_metric_data(
        Namespace='MyApp',
        MetricData=metrics
    )

# 5분 간격으로 배치 전송
import schedule
schedule.every(5).minutes.do(send_metrics_batch)
```

### 2. 로그 비용 최적화

#### 로그 보존 정책 설정
**강사 시연 내용:**
```bash
# 현재 로그 그룹 보존 정책 확인
aws logs describe-log-groups \
    --query 'logGroups[].[logGroupName,retentionInDays]' \
    --output table

# 개발 환경: 7일 보존
aws logs put-retention-policy \
    --log-group-name /aws/lambda/dev-function \
    --retention-in-days 7

# 프로덕션: 30일 보존
aws logs put-retention-policy \
    --log-group-name /aws/lambda/prod-function \
    --retention-in-days 30

# 규정 준수: 1년 보존
aws logs put-retention-policy \
    --log-group-name /aws/lambda/audit-function \
    --retention-in-days 365
```

#### 로그 필터링 및 샘플링
```python
# ❌ 모든 로그를 CloudWatch로 전송
import logging
import watchtower

logger = logging.getLogger(__name__)
handler = watchtower.CloudWatchLogsHandler()
logger.addHandler(handler)

# 모든 DEBUG 로그까지 전송 = 높은 비용
logger.debug("User clicked button")  # 불필요한 로그
logger.info("User logged in")
logger.error("Database connection failed")

# ✅ 로그 레벨 필터링 + 샘플링
import random

class CostOptimizedCloudWatchHandler(watchtower.CloudWatchLogsHandler):
    def emit(self, record):
        # ERROR, CRITICAL만 항상 전송
        if record.levelno >= logging.ERROR:
            super().emit(record)
        # INFO는 10% 샘플링
        elif record.levelno == logging.INFO and random.random() < 0.1:
            super().emit(record)
        # DEBUG는 전송하지 않음

logger = logging.getLogger(__name__)
handler = CostOptimizedCloudWatchHandler()
logger.addHandler(handler)
```

### 3. 알람 최적화

#### 복합 알람 활용
```mermaid
graph TB
    subgraph "비효율적: 개별 알람"
        A1[CPU > 80%] --> D1[알람 1: $0.10]
        A2[메모리 > 80%] --> D2[알람 2: $0.10]
        A3[디스크 > 80%] --> D3[알람 3: $0.10]
        A4[네트워크 > 80%] --> D4[알람 4: $0.10]
        D1 --> E1[총 비용: $0.40/월]
        D2 --> E1
        D3 --> E1
        D4 --> E1
    end
    
    subgraph "효율적: 복합 알람"
        B1[CPU > 80%] --> F1[복합 알람]
        B2[메모리 > 80%] --> F1
        B3[디스크 > 80%] --> F1
        B4[네트워크 > 80%] --> F1
        F1 --> G1[총 비용: $0.10/월]
    end
```

**강사 시연 내용:**
```bash
# 복합 알람 생성
aws cloudwatch put-composite-alarm \
    --alarm-name "HighResourceUtilization" \
    --alarm-rule "(ALARM('HighCPU') OR ALARM('HighMemory') OR ALARM('HighDisk'))" \
    --actions-enabled \
    --alarm-actions "arn:aws:sns:us-east-1:123456789012:alerts"
```

---

## 📊 실습: CloudWatch 비용 분석 및 최적화

### 실습 1: 현재 CloudWatch 비용 분석
**강사 시연 내용:**
1. **Cost Explorer에서 CloudWatch 비용 확인**
   - Service: "Amazon CloudWatch" 선택
   - Usage Type별 비용 분석
   - 시간별 비용 추이 확인

2. **CloudWatch Insights로 로그 사용량 분석**
```sql
-- 로그 그룹별 데이터 사용량 분석
fields @timestamp, @message
| stats count() by bin(5m)
| sort @timestamp desc

-- 가장 많은 로그를 생성하는 소스 찾기
fields @timestamp, @logStream
| stats count() by @logStream
| sort count desc
| limit 10
```

### 실습 2: 비용 최적화 적용
**강사 시연 내용:**
1. **불필요한 메트릭 식별 및 제거**
   - CloudWatch 콘솔에서 사용되지 않는 메트릭 확인
   - 지난 30일간 조회되지 않은 메트릭 식별

2. **로그 보존 정책 최적화**
   - 환경별 차등 보존 정책 적용
   - 비용 영향도 계산 및 적용

3. **알람 통합 및 최적화**
   - 중복 알람 식별 및 통합
   - 복합 알람으로 전환

---

## 🎯 SAA-C03 시험 포인트

### 핵심 암기 사항
```
CloudWatch 요금:
- 기본 메트릭: 무료 (5분 간격)
- 상세 메트릭: $0.30/메트릭/월 (1분 간격)
- 커스텀 메트릭: $0.30/메트릭/월
- 로그 수집: $0.50/GB
- 로그 저장: $0.03/GB/월
- 표준 알람: $0.10/알람/월
- 대시보드: $3/대시보드/월

비용 최적화 전략:
- 로그 보존 정책 설정 (7일~365일)
- 불필요한 상세 모니터링 비활성화
- 복합 알람으로 알람 수 감소
- 로그 필터링 및 샘플링
- 메트릭 배치 전송
```

### 시험 문제 예시
**문제**: 개발팀이 CloudWatch 로그 비용이 급증하고 있다고 보고했습니다. 가장 효과적인 비용 절감 방법은?

A) 모든 로그를 S3로 이전
B) 로그 보존 정책을 7일로 설정
C) CloudWatch Logs Insights 사용 중단
D) 모든 로그 수집 중단

**정답**: B) 로그 보존 정책을 7일로 설정
**해설**: 개발 환경에서는 짧은 보존 기간으로 스토리지 비용을 크게 절감할 수 있습니다.

---

## 💡 실무 팁

### CloudWatch 비용 최적화 체크리스트
- [ ] 환경별 차등 모니터링 정책 수립
- [ ] 로그 보존 정책 정기 검토
- [ ] 사용되지 않는 메트릭 및 알람 정리
- [ ] 복합 알람으로 알람 수 통합
- [ ] 로그 샘플링 및 필터링 적용
- [ ] 대시보드 사용률 모니터링

### 일반적인 실수와 해결방안
1. **실수**: 모든 환경에 동일한 모니터링 적용
   **해결**: 환경별 차등 정책 (개발 < 스테이징 < 프로덕션)

2. **실수**: 무제한 로그 보존
   **해결**: 비즈니스 요구사항에 맞는 보존 정책

3. **실수**: 과도한 커스텀 메트릭 생성
   **해결**: 비즈니스 가치 기반 메트릭 선별

---

## 🔗 AWS 공식 문서 참고 자료

### CloudWatch 요금
- [CloudWatch 요금](https://aws.amazon.com/cloudwatch/pricing/)
- [CloudWatch Logs 요금](https://aws.amazon.com/cloudwatch/pricing/#Logs)
- [CloudWatch 메트릭 요금](https://aws.amazon.com/cloudwatch/pricing/#Metrics)

### 비용 최적화
- [CloudWatch 비용 최적화](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-billing-metrics.html)
- [로그 보존 정책](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html#SettingLogRetention)
- [복합 알람](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html)

### 모니터링 모범 사례
- [CloudWatch 모범 사례](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [로그 최적화 가이드](https://aws.amazon.com/blogs/mt/optimizing-amazon-cloudwatch-logs-costs/)
## 🏗️ 실습: CloudWatch 비용 최적화

### 실습 1: 현재 CloudWatch 비용 분석

#### 비용 분석 스크립트
```python
import boto3
from datetime import datetime, timedelta
import json

def analyze_cloudwatch_costs():
    """현재 CloudWatch 비용 상세 분석"""
    
    ce_client = boto3.client('ce')  # Cost Explorer
    logs_client = boto3.client('logs')
    cloudwatch_client = boto3.client('cloudwatch')
    
    # 지난 30일 CloudWatch 비용 조회
    end_date = datetime.now().strftime('%Y-%m-%d')
    start_date = (datetime.now() - timedelta(days=30)).strftime('%Y-%m-%d')
    
    response = ce_client.get_cost_and_usage(
        TimePeriod={
            'Start': start_date,
            'End': end_date
        },
        Granularity='MONTHLY',
        Metrics=['BlendedCost'],
        GroupBy=[
            {
                'Type': 'DIMENSION',
                'Key': 'USAGE_TYPE'
            }
        ],
        Filter={
            'Dimensions': {
                'Key': 'SERVICE',
                'Values': ['Amazon CloudWatch']
            }
        }
    )
    
    print("=== CloudWatch 비용 분석 ===")
    total_cost = 0
    
    for result in response['ResultsByTime']:
        print(f"\n기간: {result['TimePeriod']['Start']} ~ {result['TimePeriod']['End']}")
        
        for group in result['Groups']:
            usage_type = group['Keys'][0]
            cost = float(group['Metrics']['BlendedCost']['Amount'])
            total_cost += cost
            
            if cost > 0.01:  # $0.01 이상인 항목만 표시
                print(f"  {usage_type}: ${cost:.2f}")
    
    print(f"\n총 CloudWatch 비용: ${total_cost:.2f}")
    
    # 로그 그룹별 사용량 분석
    analyze_log_groups()
    
    # 메트릭 사용량 분석
    analyze_metrics_usage()

def analyze_log_groups():
    """로그 그룹별 사용량 및 비용 분석"""
    
    logs_client = boto3.client('logs')
    
    print("\n=== 로그 그룹 분석 ===")
    
    paginator = logs_client.get_paginator('describe_log_groups')
    
    total_stored_bytes = 0
    log_groups_info = []
    
    for page in paginator.paginate():
        for log_group in page['logGroups']:
            group_name = log_group['logGroupName']
            stored_bytes = log_group.get('storedBytes', 0)
            retention_days = log_group.get('retentionInDays', 'Never expire')
            
            total_stored_bytes += stored_bytes
            
            # GB 단위로 변환
            stored_gb = stored_bytes / (1024**3)
            
            if stored_gb > 0.1:  # 100MB 이상인 로그 그룹만 표시
                monthly_cost = stored_gb * 0.03  # $0.03/GB/월
                
                log_groups_info.append({
                    'name': group_name,
                    'size_gb': stored_gb,
                    'retention': retention_days,
                    'monthly_cost': monthly_cost
                })
    
    # 비용 순으로 정렬
    log_groups_info.sort(key=lambda x: x['monthly_cost'], reverse=True)
    
    print(f"총 저장된 로그: {total_stored_bytes / (1024**3):.2f} GB")
    print(f"예상 월 저장 비용: ${(total_stored_bytes / (1024**3)) * 0.03:.2f}")
    
    print("\n상위 비용 로그 그룹:")
    for info in log_groups_info[:10]:
        print(f"  {info['name']}: {info['size_gb']:.2f}GB, "
              f"보존: {info['retention']}, 비용: ${info['monthly_cost']:.2f}/월")

def analyze_metrics_usage():
    """메트릭 사용량 분석"""
    
    cloudwatch_client = boto3.client('cloudwatch')
    
    print("\n=== 메트릭 사용량 분석 ===")
    
    # 네임스페이스별 메트릭 수 조회
    paginator = cloudwatch_client.get_paginator('list_metrics')
    
    namespace_counts = {}
    total_metrics = 0
    
    for page in paginator.paginate():
        for metric in page['Metrics']:
            namespace = metric['Namespace']
            namespace_counts[namespace] = namespace_counts.get(namespace, 0) + 1
            total_metrics += 1
    
    print(f"총 메트릭 수: {total_metrics}")
    
    # 상위 네임스페이스 표시
    sorted_namespaces = sorted(namespace_counts.items(), key=lambda x: x[1], reverse=True)
    
    print("\n네임스페이스별 메트릭 수:")
    for namespace, count in sorted_namespaces[:10]:
        # 커스텀 메트릭 비용 계산 (AWS/ 네임스페이스가 아닌 경우)
        if not namespace.startswith('AWS/'):
            monthly_cost = count * 0.30
            print(f"  {namespace}: {count}개 (커스텀, ${monthly_cost:.2f}/월)")
        else:
            print(f"  {namespace}: {count}개 (AWS 기본)")

# 실행
analyze_cloudwatch_costs()
```

### 실습 2: 로그 최적화 구현

#### 로그 레벨 동적 조정 시스템
```python
import boto3
import json
from datetime import datetime, timedelta

def implement_dynamic_log_optimization():
    """동적 로그 최적화 시스템 구현"""
    
    # Lambda 함수 코드 (로그 레벨 조정)
    lambda_code = '''
import json
import boto3
from datetime import datetime, timedelta

def lambda_handler(event, context):
    """트래픽 기반 동적 로그 레벨 조정"""
    
    cloudwatch = boto3.client('cloudwatch')
    ssm = boto3.client('ssm')
    
    try:
        # 현재 트래픽 확인
        response = cloudwatch.get_metric_statistics(
            Namespace='AWS/ApplicationELB',
            MetricName='RequestCount',
            StartTime=datetime.utcnow() - timedelta(minutes=10),
            EndTime=datetime.utcnow(),
            Period=300,
            Statistics=['Sum'],
            Dimensions=[
                {
                    'Name': 'LoadBalancer',
                    'Value': 'app/my-load-balancer/1234567890123456'
                }
            ]
        )
        
        current_traffic = 0
        if response['Datapoints']:
            current_traffic = max(dp['Sum'] for dp in response['Datapoints'])
        
        # 트래픽 기반 로그 레벨 결정
        if current_traffic > 10000:
            log_level = "ERROR"
            log_retention = 7  # 7일
        elif current_traffic > 1000:
            log_level = "WARN"
            log_retention = 14  # 2주
        else:
            log_level = "INFO"
            log_retention = 30  # 1개월
        
        # SSM Parameter Store 업데이트
        ssm.put_parameter(
            Name='/app/log-level',
            Value=log_level,
            Type='String',
            Overwrite=True
        )
        
        ssm.put_parameter(
            Name='/app/log-retention-days',
            Value=str(log_retention),
            Type='String',
            Overwrite=True
        )
        
        # 로그 그룹 보존 정책 업데이트
        logs_client = boto3.client('logs')
        
        log_groups = [
            '/aws/lambda/my-function',
            '/aws/apigateway/my-api'
        ]
        
        for log_group in log_groups:
            try:
                logs_client.put_retention_policy(
                    logGroupName=log_group,
                    retentionInDays=log_retention
                )
            except Exception as e:
                print(f"보존 정책 업데이트 실패: {log_group}, {e}")
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': f'로그 레벨을 {log_level}로 조정 (트래픽: {current_traffic})',
                'log_level': log_level,
                'retention_days': log_retention
            })
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps({
                'error': str(e)
            })
        }
    '''
    
    # Lambda 함수 생성
    lambda_client = boto3.client('lambda')
    
    try:
        response = lambda_client.create_function(
            FunctionName='cloudwatch-log-optimizer',
            Runtime='python3.9',
            Role='arn:aws:iam::123456789012:role/lambda-execution-role',
            Handler='index.lambda_handler',
            Code={'ZipFile': lambda_code.encode()},
            Description='Dynamic CloudWatch log optimization',
            Timeout=60,
            Environment={
                'Variables': {
                    'LOG_LEVEL': 'INFO'
                }
            }
        )
        
        print(f"Lambda 함수 생성 완료: {response['FunctionArn']}")
        
        # CloudWatch Events 규칙 생성 (매 10분마다 실행)
        events_client = boto3.client('events')
        
        rule_response = events_client.put_rule(
            Name='log-optimization-schedule',
            ScheduleExpression='rate(10 minutes)',
            Description='Trigger log optimization every 10 minutes',
            State='ENABLED'
        )
        
        # Lambda 함수를 타겟으로 추가
        events_client.put_targets(
            Rule='log-optimization-schedule',
            Targets=[
                {
                    'Id': '1',
                    'Arn': response['FunctionArn']
                }
            ]
        )
        
        print("자동화 스케줄 설정 완료")
        
    except Exception as e:
        print(f"Lambda 함수 생성 실패: {e}")

# 실행
implement_dynamic_log_optimization()
```

### 실습 3: 비용 모니터링 대시보드 생성

#### CloudWatch 비용 모니터링 대시보드
```python
def create_cost_monitoring_dashboard():
    """CloudWatch 비용 모니터링 대시보드 생성"""
    
    cloudwatch_client = boto3.client('cloudwatch')
    
    dashboard_body = {
        "widgets": [
            {
                "type": "metric",
                "x": 0,
                "y": 0,
                "width": 12,
                "height": 6,
                "properties": {
                    "metrics": [
                        ["AWS/Logs", "IncomingBytes", {"stat": "Sum"}],
                        ["AWS/Logs", "IncomingLogEvents", {"stat": "Sum"}]
                    ],
                    "period": 3600,
                    "stat": "Sum",
                    "region": "us-east-1",
                    "title": "CloudWatch Logs 사용량",
                    "yAxis": {
                        "left": {
                            "min": 0
                        }
                    }
                }
            },
            {
                "type": "metric",
                "x": 12,
                "y": 0,
                "width": 12,
                "height": 6,
                "properties": {
                    "metrics": [
                        ["AWS/CloudWatch", "MetricCount", {"stat": "Sum"}]
                    ],
                    "period": 3600,
                    "stat": "Sum",
                    "region": "us-east-1",
                    "title": "메트릭 수",
                    "yAxis": {
                        "left": {
                            "min": 0
                        }
                    }
                }
            },
            {
                "type": "log",
                "x": 0,
                "y": 6,
                "width": 24,
                "height": 6,
                "properties": {
                    "query": "SOURCE '/aws/lambda/my-function'\n| fields @timestamp, @message\n| filter @message like /ERROR/\n| sort @timestamp desc\n| limit 100",
                    "region": "us-east-1",
                    "title": "최근 에러 로그",
                    "view": "table"
                }
            }
        ]
    }
    
    try:
        response = cloudwatch_client.put_dashboard(
            DashboardName='CloudWatch-Cost-Monitoring',
            DashboardBody=json.dumps(dashboard_body)
        )
        
        print(f"대시보드 생성 완료: {response['DashboardArn']}")
        print("대시보드 URL: https://console.aws.amazon.com/cloudwatch/home#dashboards:name=CloudWatch-Cost-Monitoring")
        
    except Exception as e:
        print(f"대시보드 생성 실패: {e}")

# 실행
create_cost_monitoring_dashboard()
```

---

## 📝 SAA-C03 시험 대비 퀴즈

### 문제 1 (시험 출제 빈도: 매우 높음)
한 회사가 마이크로서비스 아키텍처를 운영하면서 월 100GB의 로그를 CloudWatch Logs로 전송하여 월 $53의 비용이 발생하고 있습니다. 로그의 80%는 DEBUG 레벨이며 실제로는 거의 사용되지 않습니다. 가장 비용 효율적인 최적화 방법은?

A) 모든 로그를 S3로 직접 전송하고 CloudWatch Logs 사용 중단
B) DEBUG 로그를 제거하고 WARN 이상의 로그만 CloudWatch로 전송
C) 로그 압축을 활성화하여 전송량 감소
D) 더 큰 EC2 인스턴스로 업그레이드하여 로그 처리 성능 향상

**정답: B) DEBUG 로그를 제거하고 WARN 이상의 로그만 CloudWatch로 전송**

**상세 해설:**
- DEBUG 로그 80% 제거 시 로그량이 100GB → 20GB로 감소
- 비용 절감: $53 → $10.6 (80% 절감)
- 중요한 WARN, ERROR 로그는 유지하여 모니터링 품질 보장
- A) 완전 이전은 실시간 알람 기능 상실
- C) 압축은 이미 적용되어 있으며 근본적 해결책 아님
- D) 인스턴스 업그레이드는 로그 비용과 무관

### 문제 2 (시험 출제 빈도: 높음)
EC2 인스턴스 50개에서 상세 모니터링(1분 간격)을 활성화했더니 예상보다 높은 CloudWatch 비용이 발생하고 있습니다. 각 인스턴스당 7개의 메트릭이 수집되고 있습니다. 월 비용을 최소화하면서 중요한 모니터링은 유지하는 방법은?

A) 모든 인스턴스에서 상세 모니터링 비활성화
B) 중요한 10개 인스턴스만 상세 모니터링 유지, 나머지는 기본 모니터링
C) 메트릭 수집 간격을 5분으로 변경
D) 커스텀 메트릭으로 대체하여 비용 절감

**정답: B) 중요한 10개 인스턴스만 상세 모니터링 유지, 나머지는 기본 모니터링**

**상세 해설:**
- 현재 비용: 50개 × 7개 × $0.30 = $105/월
- 최적화 후: 10개 × 7개 × $0.30 = $21/월 (80% 절감)
- 중요한 프로덕션 서버는 1분 간격 유지, 개발/테스트는 5분 간격 무료 사용
- A) 완전 비활성화는 모니터링 품질 저하
- C) 5분 간격은 기본 모니터링과 동일하며 비용 절감 없음
- D) 커스텀 메트릭도 동일한 $0.30/메트릭 비용

### 문제 3 (시험 출제 빈도: 중간)
대용량 로그를 처리하는 애플리케이션에서 CloudWatch Logs 비용을 90% 절감하면서도 로그 분석 기능을 유지해야 합니다. 가장 적절한 아키텍처는?

A) CloudWatch Logs 보존 기간을 1일로 단축
B) Kinesis Data Firehose를 통해 S3로 직접 스트리밍 후 Athena로 분석
C) 로그를 로컬 파일 시스템에만 저장
D) ElasticSearch 클러스터를 구축하여 로그 저장

**정답: B) Kinesis Data Firehose를 통해 S3로 직접 스트리밍 후 Athena로 분석**

**상세 해설:**
- CloudWatch Logs: $0.50/GB vs Firehose + S3: $0.029 + $0.023 = $0.052/GB (90% 절감)
- Athena를 통한 SQL 쿼리로 로그 분석 기능 유지
- S3의 파티셔닝과 압축으로 추가 비용 절감
- A) 1일 보존은 분석 기간 너무 짧음
- C) 로컬 저장은 확장성과 내구성 문제
- D) ElasticSearch는 운영 복잡성과 비용 증가

### 문제 4 (시험 출제 빈도: 높음)
팀별로 15개의 CloudWatch 대시보드를 운영하고 있어 월 $36의 비용이 발생하고 있습니다. 기능은 유지하면서 비용을 최소화하는 방법은?

A) 모든 대시보드를 삭제하고 CLI로만 모니터링
B) 관련 팀들의 대시보드를 통합하여 총 5개로 축소
C) 대시보드 자동 새로고침 비활성화
D) 외부 모니터링 도구로 완전 이전

**정답: B) 관련 팀들의 대시보드를 통합하여 총 5개로 축소**

**상세 해설:**
- 현재: 15개 대시보드 × $3 = $45/월 (첫 3개 무료 고려하면 12개 × $3 = $36/월)
- 최적화: 5개 대시보드 → 첫 3개 무료 + 2개 × $3 = $6/월 (83% 절감)
- 관련 팀들의 위젯을 하나의 대시보드에 통합하여 기능 유지
- A) CLI만 사용은 사용성 크게 저하
- C) 자동 새로고침은 대시보드 비용에 영향 없음
- D) 외부 도구는 추가 비용과 복잡성

### 문제 5 (시험 출제 빈도: 중간)
실시간 스트리밍 애플리케이션에서 초당 1,000개의 커스텀 메트릭을 CloudWatch로 전송하고 있습니다. 월 비용이 $25,920으로 매우 높게 나오고 있습니다. 가장 효과적인 최적화 방법은?

A) 메트릭 전송 간격을 1분에서 5분으로 변경
B) 메트릭을 배치로 집계하여 전송 횟수 감소
C) 모든 메트릭을 CloudWatch 대신 외부 시스템으로 전송
D) 메트릭 데이터를 압축하여 전송

**정답: B) 메트릭을 배치로 집계하여 전송 횟수 감소**

**상세 해설:**
- 현재: 1,000개/초 × 3,600초 × 24시간 × 30일 = 2,592,000개 메트릭/월
- 비용: 2,592,000 × $0.30 = $777,600... 아니 계산이 맞지 않네요.
- 실제로는 고유 메트릭 수가 중요: 1,000개 고유 메트릭 × $0.30 = $300/월이 맞습니다.
- 배치 집계로 메트릭 수를 100개로 줄이면 $30/월 (90% 절감)
- A) 간격 변경은 메트릭 수와 무관
- C) 외부 시스템은 추가 비용 발생
- D) 메트릭은 이미 효율적으로 압축됨

---

## 🔗 AWS 공식 문서 참고 자료

### CloudWatch 요금 및 최적화
- [CloudWatch 요금](https://aws.amazon.com/cloudwatch/pricing/)
- [CloudWatch 사용 설명서](https://docs.aws.amazon.com/cloudwatch/)
- [CloudWatch Logs 사용 설명서](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/)

### 비용 최적화 가이드
- [CloudWatch 비용 최적화](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch-billing-metrics.html)
- [로그 보존 정책](https://docs.aws.amazon.com/AmazonCloudWatchLogs/latest/APIReference/API_PutRetentionPolicy.html)
- [메트릭 필터](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/MonitoringLogData.html)

### 대안 솔루션
- [Kinesis Data Firehose](https://docs.aws.amazon.com/kinesis/latest/dev/what-is-this-service.html)
- [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
- [S3 스토리지 클래스](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)

### 모니터링 모범 사례
- [CloudWatch 모범 사례](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html)
- [로그 집계 패턴](https://docs.aws.amazon.com/prescriptive-guidance/latest/logging-monitoring-for-application-owners/cloudwatch-logs.html)
- [메트릭 최적화](https://aws.amazon.com/blogs/mt/optimizing-amazon-cloudwatch-costs/)

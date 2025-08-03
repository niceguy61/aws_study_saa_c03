# ![CloudWatch](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Management-Governance/32/Arch_Amazon-CloudWatch_32.svg) Day 3-4: CloudWatch 비용 관리

## 📚 학습 목표
- CloudWatch 요금 구조 완전 이해
- 메트릭, 로그, 알람 비용 최적화 전략 습득
- 불필요한 모니터링 비용 식별 및 제거 방법 학습
- **SAA-C03 시험 관련**: 비용 최적화 아키텍처 설계 (20%) 핵심 개념

---

## 💰 CloudWatch 요금 구조 (택시 미터기 시스템)

### 기본 요금 체계
```mermaid
graph TB
    A[CloudWatch 비용] --> B[메트릭 비용]
    A --> C[로그 비용]
    A --> D[알람 비용]
    A --> E[대시보드 비용]
    
    B --> B1[기본 메트릭: 무료]
    B --> B2[상세 메트릭: $0.30/메트릭/월]
    B --> B3[커스텀 메트릭: $0.30/메트릭/월]
    
    C --> C1[수집: $0.50/GB]
    C --> C2[저장: $0.03/GB/월]
    C --> C3[아카이브: $0.0036/GB/월]
    
    D --> D1[표준 알람: $0.10/알람/월]
    D --> D2[고해상도 알람: $0.30/알람/월]
    
    E --> E1[대시보드: $3/대시보드/월]
```

### 실제 비용 계산 예시
```
시나리오: 중간 규모 웹 애플리케이션 (EC2 10대)

기본 메트릭 (무료):
- CPU, 메모리, 네트워크, 디스크 기본 메트릭
- 5분 간격 수집
- 비용: $0

상세 메트릭 (유료):
- 1분 간격 수집으로 변경
- 10개 인스턴스 × 7개 메트릭 = 70개 메트릭
- 비용: 70 × $0.30 = $21/월

커스텀 메트릭:
- 애플리케이션별 비즈니스 메트릭 20개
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
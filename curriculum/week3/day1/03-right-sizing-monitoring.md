# Day 1-3: Right Sizing & 모니터링

## 🎯 학습 목표
- AWS 리소스의 적정 크기 조정(Right Sizing) 방법론 습득
- CloudWatch 메트릭을 활용한 성능 모니터링 및 최적화
- AWS Compute Optimizer를 통한 자동화된 권장 사항 활용
- 비용 효율성과 성능의 균형점 찾기

## 📚 Right Sizing 개념과 중요성

### 1. Right Sizing이란?
> **비유**: 옷 사이즈 맞추기 - 너무 크면 낭비, 너무 작으면 불편

#### 정의
- **적정 크기 조정**: 워크로드 요구사항에 맞는 최적의 인스턴스 유형 및 크기 선택
- **지속적 프로세스**: 워크로드 변화에 따른 지속적인 최적화
- **비용 효율성**: 과도한 프로비저닝으로 인한 비용 낭비 제거

#### Right Sizing의 중요성
- **비용 절감**: 평균 20-30% 비용 절약 가능
- **성능 최적화**: 적절한 리소스로 최적 성능 확보
- **운영 효율성**: 관리해야 할 인스턴스 수 최적화

### 2. 과도한 프로비저닝의 문제점

#### 일반적인 과도 프로비저닝 사례
```
실제 사용률 vs 프로비저닝:
- CPU 사용률: 평균 15% (권장: 70-80%)
- 메모리 사용률: 평균 25% (권장: 80-85%)
- 네트워크: 평균 5% (권장: 60-70%)
```

#### 비용 영향 분석
```
예시: t3.xlarge → t3.medium 다운사이징
- 기존 비용: $121.44/월
- 최적화 후: $30.36/월
- 절약액: $91.08/월 (75% 절약)
```

## 🔍 CloudWatch 메트릭 기반 분석

### 1. 핵심 모니터링 메트릭

#### CPU 사용률 (CPUUtilization)
```bash
# CloudWatch에서 CPU 사용률 조회
aws cloudwatch get-metric-statistics \
    --namespace AWS/EC2 \
    --metric-name CPUUtilization \
    --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
    --start-time 2023-11-01T00:00:00Z \
    --end-time 2023-11-30T23:59:59Z \
    --period 3600 \
    --statistics Average,Maximum
```

#### 메모리 사용률 (CloudWatch Agent 필요)
```json
{
    "metrics": {
        "namespace": "CWAgent",
        "metrics_collected": {
            "mem": {
                "measurement": [
                    "mem_used_percent"
                ],
                "metrics_collection_interval": 60
            }
        }
    }
}
```

#### 네트워크 사용률
- **NetworkIn**: 인바운드 네트워크 트래픽
- **NetworkOut**: 아웃바운드 네트워크 트래픽
- **NetworkPacketsIn/Out**: 패킷 수 기반 측정

### 2. Right Sizing 기준

```mermaid
graph TB
    A[CPU 사용률 분석] --> B{평균 CPU 사용률}
    B -->|< 20%| C[다운사이징 고려]
    B -->|40-70%| D[적정 크기]
    B -->|> 80%| E[업사이징 고려]
    
    C --> C1[비용 절감]
    D --> D1[현상 유지]
    E --> E1[성능 개선]
    
    style C fill:#c8e6c9
    style D fill:#e3f2fd
    style E fill:#ffcdd2
```

#### CPU 기반 판단
```
과소 사용 (다운사이징 고려):
- 평균 CPU < 20%
- 최대 CPU < 40%
- 지속 기간: 2주 이상

적정 사용:
- 평균 CPU: 40-70%
- 최대 CPU: 70-90%

과다 사용 (업사이징 고려):
- 평균 CPU > 80%
- 최대 CPU > 95%
- 지속 기간: 1주 이상
```

#### 메모리 기반 판단
```
과소 사용:
- 평균 메모리 < 30%
- 스왑 사용량 = 0

적정 사용:
- 평균 메모리: 60-80%
- 스왑 사용량 < 5%

과다 사용:
- 평균 메모리 > 90%
- 스왑 사용량 > 10%
```

### 3. CloudWatch 대시보드 구성

#### Right Sizing 대시보드 생성
```json
{
    "widgets": [
        {
            "type": "metric",
            "properties": {
                "metrics": [
                    ["AWS/EC2", "CPUUtilization", "InstanceId", "i-1234567890abcdef0"],
                    ["CWAgent", "mem_used_percent", "InstanceId", "i-1234567890abcdef0"]
                ],
                "period": 300,
                "stat": "Average",
                "region": "us-east-1",
                "title": "CPU and Memory Utilization"
            }
        },
        {
            "type": "metric",
            "properties": {
                "metrics": [
                    ["AWS/EC2", "NetworkIn", "InstanceId", "i-1234567890abcdef0"],
                    [".", "NetworkOut", ".", "."]
                ],
                "period": 300,
                "stat": "Average",
                "region": "us-east-1",
                "title": "Network Utilization"
            }
        }
    ]
}
```

## 🤖 AWS Compute Optimizer 활용

### 1. Compute Optimizer 개요
> **비유**: AI 개인 트레이너 - 데이터 기반 최적화 권장사항 제공

#### 핵심 기능
- **ML 기반 분석**: 머신러닝으로 사용 패턴 분석
- **자동 권장사항**: 최적 인스턴스 유형 및 크기 추천
- **비용 영향 분석**: 변경 시 예상 비용 절감액 제시
- **성능 위험 평가**: 다운사이징 시 성능 영향 분석

### 2. Compute Optimizer 활성화

#### 1단계: 서비스 활성화
```bash
# Compute Optimizer 활성화
aws compute-optimizer put-enrollment-status \
    --status Active

# 활성화 상태 확인
aws compute-optimizer get-enrollment-status
```

#### 2단계: CloudWatch Agent 설치 (메모리 메트릭용)
```bash
# Amazon Linux 2에서 CloudWatch Agent 설치
wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm
sudo rpm -U ./amazon-cloudwatch-agent.rpm

# 설정 파일 생성
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard

# 에이전트 시작
sudo systemctl start amazon-cloudwatch-agent
sudo systemctl enable amazon-cloudwatch-agent
```

### 3. 권장사항 분석

#### EC2 인스턴스 권장사항 조회
```bash
# 모든 EC2 인스턴스 권장사항 조회
aws compute-optimizer get-ec2-instance-recommendations

# 특정 인스턴스 권장사항 조회
aws compute-optimizer get-ec2-instance-recommendations \
    --instance-arns arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0
```

#### 권장사항 해석
```json
{
    "instanceRecommendations": [
        {
            "instanceArn": "arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0",
            "currentInstanceType": "m5.large",
            "finding": "Underprovisioned",
            "recommendationOptions": [
                {
                    "instanceType": "m5.medium",
                    "projectedUtilizationMetrics": [
                        {
                            "name": "CPU",
                            "statistic": "MAXIMUM",
                            "value": 45.2
                        }
                    ],
                    "estimatedMonthlySavings": {
                        "currency": "USD",
                        "value": 30.5
                    },
                    "performanceRisk": "Low"
                }
            ]
        }
    ]
}
```

## 📊 강사 시연: Right Sizing 분석 및 최적화

### 시연 1: Dropbox의 Right Sizing 성공 사례
**상황**: 2019년 대규모 비용 최적화 프로젝트

#### 최적화 과정
```
초기 상태:
- 전체 EC2 인스턴스: 15,000개
- 평균 CPU 사용률: 18%
- 월 AWS 비용: $2.5M

분석 결과:
- 과도 프로비저닝 인스턴스: 8,500개 (57%)
- 적정 사이징: 5,200개 (35%)
- 부족 프로비저닝: 1,300개 (8%)

최적화 전략:
1단계: 안전한 다운사이징 (CPU < 10%)
- 대상: 3,200개 인스턴스
- 절약: $450K/월

2단계: 적극적 최적화 (CPU < 20%)
- 대상: 5,300개 인스턴스
- 절약: $680K/월

최종 결과:
- 월 비용: $2.5M → $1.37M (45% 절약)
- 성능 영향: 없음
- ROI: 6개월 내 투자 회수
```

### 시연 2: AWS Compute Optimizer 활용
**강사 시연 내용**: 실제 콘솔에서 Compute Optimizer 권장사항 확인

#### 분석 결과 해석
```
권장사항 예시:
현재 인스턴스: m5.large
- 평균 CPU: 15%
- 최대 CPU: 35%
- 평균 메모리: 45%

추천 인스턴스: m5.medium
- 예상 CPU: 30%
- 예상 메모리: 90%
- 성능 위험: Low
- 월 절약액: $30.5

의사결정 기준:
✓ 성능 위험 Low
✓ 예상 CPU < 80%
✓ 예상 메모리 < 95%
→ 다운사이징 승인
```

### 시연 3: CloudWatch 대시보드 구성
**강사 시연**: Right Sizing 모니터링 대시보드 생성

#### 대시보드 구성 요소
```
1. 인스턴스 사용률 위젯:
   - CPU 사용률 (평균, 최대)
   - 메모리 사용률
   - 네트워크 I/O

2. Right Sizing 기회 위젯:
   - 과소 사용 인스턴스 수
   - 예상 절약 비용
   - 최적화 우선순위

3. 비용 영향 위젯:
   - 월별 비용 추이
   - Right Sizing 절약 효과
   - ROI 계산

4. 알림 설정:
   - CPU < 10%: 즉시 다운사이징 고려
   - CPU > 90%: 업사이징 고려
   - 비용 절약 기회 발견 시 알림
```

### 시연 4: 자동화된 Right Sizing 시스템
**강사 설명**: Lambda + CloudWatch + SNS를 활용한 자동 분석

#### 자동화 워크플로우
```
1. 주간 스케줄링:
   - 매주 일요일 오전 9시
   - 모든 인스턴스 사용률 분석
   - 지난 7일간 데이터 기반

2. 분석 기준:
   - 과소 사용: 평균 CPU < 20%
   - 과다 사용: 평균 CPU > 80%
   - 예상 절약액 계산

3. 알림 발송:
   - 운영팀에게 이메일 알림
   - Slack 채널 메시지
   - 대시보드 업데이트

4. 액션 아이템:
   - 인스턴스 ID 및 유형
   - 현재 사용률
   - 추천 인스턴스 유형
   - 예상 절약액
   - 성능 위험 등급
```

## 📊 성능 vs 비용 균형점 찾기

### 1. 성능 임계값 설정

#### 애플리케이션 유형별 기준
```
웹 서버:
- CPU: 평균 50-70%, 최대 85%
- 메모리: 평균 60-75%, 최대 90%
- 응답시간: < 200ms

데이터베이스:
- CPU: 평균 40-60%, 최대 80%
- 메모리: 평균 70-85%, 최대 95%
- IOPS: 프로비저닝된 용량의 80% 이하

배치 처리:
- CPU: 평균 80-95%, 최대 100% (허용)
- 메모리: 평균 85-95%, 최대 100% (허용)
- 처리 시간: SLA 내 완료
```

### 2. 단계적 Right Sizing 접근법

#### Phase 1: 안전한 다운사이징 (1-2주)
- **대상**: CPU < 10%, 메모리 < 30%인 인스턴스
- **방법**: 한 단계씩 다운사이징
- **모니터링**: 성능 지표 24시간 모니터링

#### Phase 2: 적극적 최적화 (2-4주)
- **대상**: CPU < 20%, 메모리 < 50%인 인스턴스
- **방법**: 2단계 다운사이징 고려
- **백업 계획**: 즉시 롤백 가능한 계획 수립

#### Phase 3: 고급 최적화 (1-3개월)
- **대상**: 모든 인스턴스
- **방법**: 인스턴스 패밀리 변경 고려
- **자동화**: Auto Scaling과 연계한 동적 최적화

### 3. 롤백 계획 수립

#### 자동 롤백 스크립트
```bash
#!/bin/bash
# Right Sizing 롤백 스크립트

INSTANCE_ID=$1
ORIGINAL_TYPE=$2
CURRENT_TYPE=$3

echo "Rolling back instance $INSTANCE_ID from $CURRENT_TYPE to $ORIGINAL_TYPE"

# 인스턴스 중지
aws ec2 stop-instances --instance-ids $INSTANCE_ID

# 인스턴스 상태 확인
aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID

# 인스턴스 유형 변경
aws ec2 modify-instance-attribute \
    --instance-id $INSTANCE_ID \
    --instance-type Value=$ORIGINAL_TYPE

# 인스턴스 시작
aws ec2 start-instances --instance-ids $INSTANCE_ID

# 인스턴스 상태 확인
aws ec2 wait instance-running --instance-ids $INSTANCE_ID

echo "Rollback completed successfully"
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **과도한 프로비저닝**: CPU 사용률이 낮은 인스턴스 최적화
2. **성능 문제**: 높은 CPU/메모리 사용률로 인한 업사이징
3. **비용 최적화**: CloudWatch 메트릭 기반 Right Sizing
4. **자동화**: Compute Optimizer 활용한 권장사항

### 핵심 암기 사항
- **적정 CPU 사용률**: 평균 40-70%, 최대 70-90%
- **적정 메모리 사용률**: 평균 60-80%, 스왑 < 5%
- **Compute Optimizer**: ML 기반 권장사항, 14일 데이터 필요
- **CloudWatch Agent**: 메모리 메트릭 수집 필수

### 함정 문제 주의사항
- **즉시 다운사이징**: 성능 영향 고려 없이 즉시 변경하면 안 됨
- **단일 메트릭 의존**: CPU만으로 판단하면 안 되고 메모리, 네트워크도 고려
- **피크 시간 무시**: 평균값만 보고 피크 시간 성능 무시하면 안 됨

## 💡 실무 팁

### Right Sizing 모범 사례
1. **점진적 접근**: 한 번에 여러 단계 다운사이징 금지
2. **충분한 데이터**: 최소 2주, 권장 1개월 데이터 기반 결정
3. **비즈니스 시간 고려**: 피크 시간대 성능 영향 분석
4. **자동화 구축**: 정기적인 분석 및 알림 시스템 구축

### 모니터링 대시보드 구성
1. **실시간 메트릭**: CPU, 메모리, 네트워크 사용률
2. **트렌드 분석**: 주간, 월간 사용 패턴
3. **비용 영향**: Right Sizing으로 인한 비용 절감 추적
4. **성능 지표**: 응답시간, 처리량 등 비즈니스 메트릭

---

## 📝 퀴즈

### 문제 1
EC2 인스턴스의 평균 CPU 사용률이 15%이고 최대 CPU 사용률이 35%입니다. 가장 적절한 조치는?

A) 즉시 2단계 다운사이징
B) 1단계 다운사이징 후 모니터링
C) 현재 상태 유지
D) 업사이징 고려

**정답: B) 1단계 다운사이징 후 모니터링**
**해설**: 평균 CPU < 20%, 최대 CPU < 40%로 다운사이징 대상이지만, 안전을 위해 1단계씩 진행해야 합니다.

### 문제 2
AWS Compute Optimizer를 사용하기 위한 최소 요구사항은?

A) 7일간의 CloudWatch 메트릭
B) 14일간의 CloudWatch 메트릭
C) 30일간의 CloudWatch 메트릭
D) CloudWatch Agent 설치

**정답: B) 14일간의 CloudWatch 메트릭**
**해설**: Compute Optimizer는 최소 14일간의 메트릭 데이터가 필요합니다.

### 문제 3
메모리 사용률 모니터링을 위해 필요한 것은?

A) 기본 CloudWatch 메트릭
B) CloudWatch Agent 설치
C) AWS Systems Manager
D) AWS Config

**정답: B) CloudWatch Agent 설치**
**해설**: 메모리 사용률은 기본 CloudWatch 메트릭에 포함되지 않으므로 CloudWatch Agent 설치가 필요합니다.

---

## 🔗 AWS 공식 문서 참고 자료

### AWS Compute Optimizer 공식 가이드
- [Compute Optimizer 개요](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [Compute Optimizer 시작하기](https://docs.aws.amazon.com/compute-optimizer/latest/ug/getting-started.html)
- [EC2 인스턴스 권장사항](https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ec2-recommendations.html)
- [Compute Optimizer 메트릭 요구사항](https://docs.aws.amazon.com/compute-optimizer/latest/ug/metrics.html)
- [Compute Optimizer 요금](https://aws.amazon.com/compute-optimizer/pricing/)

### CloudWatch 모니터링
- [CloudWatch Agent 개요](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [CloudWatch Agent 설치 가이드](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-on-EC2-Instance.html)
- [CloudWatch Agent 구성](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/create-cloudwatch-agent-configuration-file.html)
- [CloudWatch 메트릭](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)
- [CloudWatch 대시보드](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)

### Right Sizing 모범 사례
- [EC2 Right Sizing 개요](https://aws.amazon.com/aws-cost-management/aws-cost-optimization/right-sizing/)
- [Right Sizing 모범 사례](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/rightsizing.html)
- [EC2 인스턴스 유형 선택 가이드](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html)
- [EC2 인스턴스 크기 조정](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-resize.html)

### 비용 최적화 도구
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html)
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
- [Cost Optimization Hub](https://docs.aws.amazon.com/cost-optimization-hub/latest/userguide/what-is-cost-optimization-hub.html)

### 성능 모니터링
- [EC2 인스턴스 모니터링](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring_ec2.html)
- [CloudWatch 알림](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [성능 문제 해결](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)
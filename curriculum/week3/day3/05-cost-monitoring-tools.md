# ![Cost Management](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Cloud-Financial-Management/32/Arch_AWS-Cost-Explorer_32.svg) Day 3-5: 비용 모니터링 도구

## 📚 학습 목표
- AWS 비용 관리 도구 전체 생태계 이해
- Cost Explorer, Budgets, Billing Alerts 실전 활용법 습득
- 태그 기반 비용 할당 및 추적 방법 학습
- **SAA-C03 시험 관련**: 비용 최적화 아키텍처 설계 (20%) 핵심 도구

---

## 🏦 AWS 비용 관리 도구 생태계 (은행 시스템 비유)

```mermaid
graph TB
    A[AWS 비용 관리] --> B[실시간 모니터링]
    A --> C[예산 관리]
    A --> D[비용 분석]
    A --> E[최적화 권장]
    
    B --> B1[CloudWatch Billing Metrics]
    B --> B2[Cost Anomaly Detection]
    
    C --> C1[AWS Budgets]
    C --> C2[Budget Actions]
    
    D --> D1[Cost Explorer]
    D --> D2[Cost and Usage Report]
    D --> D3[Resource Groups]
    
    E --> E1[Trusted Advisor]
    E --> E2[Compute Optimizer]
    E --> E3[Cost Optimization Hub]
```

### 도구별 역할 및 특징
```
🏦 Cost Explorer = 은행 거래 내역서
- 과거 비용 분석 및 트렌드 파악
- 서비스별, 리전별, 태그별 비용 분석
- 예측 기능으로 미래 비용 추정

💰 AWS Budgets = 가계부 예산 관리
- 비용 및 사용량 예산 설정
- 임계값 도달 시 자동 알림
- 예산 초과 시 자동 액션 실행

📊 CloudWatch Billing = 실시간 잔고 확인
- 실시간 비용 메트릭 모니터링
- 알람 설정으로 즉시 알림
- 대시보드로 시각적 모니터링

🔍 Cost Anomaly Detection = 이상 거래 탐지
- AI 기반 비정상 비용 패턴 감지
- 자동 알림 및 근본 원인 분석
- 예상치 못한 비용 급증 조기 발견
```

---

## 💹 Cost Explorer: 비용 분석의 핵심

### 기본 기능 및 활용법
**강사 시연 내용:**

#### 1. 서비스별 비용 분석
```
Cost Explorer 접속 경로:
AWS 콘솔 → Billing → Cost Explorer → Launch Cost Explorer

기본 분석 뷰:
- 시간 범위: 지난 12개월
- 그룹화: Service
- 차트 유형: 막대 그래프

주요 확인 포인트:
✅ 가장 비용이 많이 드는 서비스 TOP 5
✅ 월별 비용 증감 추이
✅ 예상치 못한 서비스 비용 급증
```

#### 2. 리전별 비용 분석
**강사 시연 내용:**
```
분석 설정:
- Group by: Region
- Filter: 특정 서비스 선택 (예: EC2)
- 시간 범위: 지난 6개월

분석 결과 해석:
- 사용자와 가까운 리전의 비용 효율성
- 불필요한 리전의 리소스 식별
- 데이터 전송 비용 최적화 기회 발견
```

#### 3. 태그 기반 비용 분석
```mermaid
graph TB
    subgraph "태그 전략"
        A[Environment] --> A1[Production]
        A --> A2[Development]
        A --> A3[Testing]
        
        B[Project] --> B1[WebApp]
        B --> B2[MobileApp]
        B --> B3[DataPipeline]
        
        C[Owner] --> C1[TeamA]
        C --> C2[TeamB]
        C --> C3[TeamC]
    end
    
    subgraph "비용 할당"
        A1 --> D1[70% 비용]
        A2 --> D2[20% 비용]
        A3 --> D3[10% 비용]
    end
```

**강사 시연 내용:**
```
태그 기반 분석 설정:
1. Cost Allocation Tags 활성화
   - Billing → Cost Allocation Tags
   - 사용할 태그 키 활성화 (Environment, Project, Owner)

2. Cost Explorer에서 태그별 분석
   - Group by: Tag → Environment
   - 환경별 비용 비교 분석
   - 개발 환경 비용 최적화 기회 식별

3. 프로젝트별 비용 추적
   - Group by: Tag → Project
   - 프로젝트 ROI 계산
   - 비용 센터별 차지백 계산
```

### 고급 분석 기능

#### 1. 예측 기능 (Forecasting)
**강사 시연 내용:**
```
예측 설정:
- 시간 범위: 지난 3개월 (학습 데이터)
- 예측 기간: 다음 3개월
- 신뢰도: 80% (기본값)

예측 결과 활용:
✅ 월별 예상 비용 확인
✅ 예산 계획 수립
✅ 비용 급증 조기 경고
✅ 리소스 확장 계획 수립
```

#### 2. 사용량 기반 분석
```python
# Cost Explorer API를 통한 자동화된 비용 분석
import boto3
from datetime import datetime, timedelta

def analyze_monthly_costs():
    ce_client = boto3.client('ce')
    
    # 지난 12개월 비용 데이터 조회
    end_date = datetime.now().strftime('%Y-%m-%d')
    start_date = (datetime.now() - timedelta(days=365)).strftime('%Y-%m-%d')
    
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
                'Key': 'SERVICE'
            }
        ]
    )
    
    # 서비스별 비용 분석
    for result in response['ResultsByTime']:
        month = result['TimePeriod']['Start']
        print(f"\n=== {month} ===")
        
        for group in result['Groups']:
            service = group['Keys'][0]
            cost = float(group['Metrics']['BlendedCost']['Amount'])
            if cost > 10:  # $10 이상인 서비스만 출력
                print(f"{service}: ${cost:.2f}")

# 비용 이상 징후 감지
def detect_cost_anomalies():
    ce_client = boto3.client('ce')
    
    response = ce_client.get_anomalies(
        DateInterval={
            'StartDate': (datetime.now() - timedelta(days=30)).strftime('%Y-%m-%d'),
            'EndDate': datetime.now().strftime('%Y-%m-%d')
        }
    )
    
    for anomaly in response['Anomalies']:
        impact = anomaly['Impact']
        service = anomaly['RootCauses'][0]['Service'] if anomaly['RootCauses'] else 'Unknown'
        
        print(f"이상 징후 감지:")
        print(f"- 서비스: {service}")
        print(f"- 예상 비용: ${impact['TotalImpact']}")
        print(f"- 신뢰도: {anomaly['Score']:.2f}")
```

---

## 💰 AWS Budgets: 스마트한 예산 관리

### 예산 유형별 활용 전략

#### 1. 비용 예산 (Cost Budget)
**강사 시연 내용:**
```
예산 생성 과정:
1. AWS Budgets 콘솔 접속
2. "Create budget" → "Cost budget" 선택
3. 예산 설정:
   - 예산 이름: "Monthly-Production-Budget"
   - 예산 금액: $1,000/월
   - 시간 단위: Monthly
   - 필터: Tag → Environment = Production

4. 알림 설정:
   - 80% 도달 시: 이메일 알림
   - 100% 도달 시: 이메일 + SMS 알림
   - 120% 예상 시: 관리자 알림

5. 액션 설정 (선택사항):
   - 예산 초과 시 특정 EC2 인스턴스 중지
   - 예산 초과 시 IAM 정책 적용
```

#### 2. 사용량 예산 (Usage Budget)
```mermaid
graph TB
    A[사용량 예산] --> B[EC2 인스턴스 시간]
    A --> C[S3 스토리지 용량]
    A --> D[데이터 전송량]
    A --> E[Lambda 실행 횟수]
    
    B --> B1[월 1,000시간 제한]
    C --> C1[월 100GB 제한]
    D --> D1[월 50GB 제한]
    E --> E1[월 100만회 제한]
    
    B1 --> F[80% 도달 시 알림]
    C1 --> F
    D1 --> F
    E1 --> F
```

**강사 시연 내용:**
```
사용량 예산 설정 예시:
1. EC2 인스턴스 시간 예산
   - 예산 유형: Usage budget
   - 서비스: Amazon EC2-Instance
   - 사용량 유형: Hrs
   - 예산량: 1,000 시간/월

2. S3 스토리지 예산
   - 서비스: Amazon Simple Storage Service
   - 사용량 유형: GB-Month
   - 예산량: 500 GB/월

3. 알림 및 액션:
   - 90% 도달 시: 개발팀 알림
   - 100% 도달 시: 신규 리소스 생성 차단
```

#### 3. 예약 인스턴스 예산 (RI Budget)
**강사 시연 내용:**
```
RI 활용률 모니터링:
1. 예산 유형: Reservation budget
2. 서비스: Amazon EC2-Instance
3. 메트릭: RI Utilization
4. 목표: 80% 이상 활용률 유지

알림 설정:
- 활용률 70% 미만 시: 알림
- 활용률 60% 미만 시: 긴급 알림
- 권장 액션: 인스턴스 크기 조정 또는 추가 구매
```

### Budget Actions: 자동화된 비용 제어

#### 자동 액션 설정
**강사 시연 내용:**
```bash
# AWS CLI를 통한 Budget Action 생성
aws budgets put-budget-action \
    --account-id 123456789012 \
    --budget-name "Development-Budget" \
    --action-type "APPLY_IAM_POLICY" \
    --action-threshold ActionThresholdValue=100,ActionThresholdType=PERCENTAGE \
    --definition '{
        "IamActionDefinition": {
            "PolicyArn": "arn:aws:iam::123456789012:policy/DenyEC2Launch",
            "Roles": ["DeveloperRole"],
            "Groups": ["Developers"]
        }
    }' \
    --execution-role-arn "arn:aws:iam::123456789012:role/BudgetActionRole" \
    --approval-model AUTOMATIC \
    --subscribers '[{
        "SubscriptionType": "EMAIL",
        "Address": "admin@company.com"
    }]'
```

---

## 📊 CloudWatch Billing Metrics: 실시간 모니터링

### 빌링 메트릭 활성화 및 설정
**강사 시연 내용:**

#### 1. 빌링 메트릭 활성화
```
설정 경로:
1. AWS 콘솔 → Billing → Preferences
2. "Receive Billing Alerts" 체크박스 활성화
3. CloudWatch에서 빌링 메트릭 확인 가능

주요 메트릭:
- EstimatedCharges: 현재까지 예상 비용
- 서비스별 세분화된 비용 메트릭
- 리전별 비용 메트릭
```

#### 2. 비용 알람 설정
```mermaid
graph TB
    A[빌링 알람 설정] --> B[임계값 설정]
    A --> C[알림 대상 설정]
    A --> D[액션 설정]
    
    B --> B1[$100 - 경고]
    B --> B2[$500 - 주의]
    B --> B3[$1000 - 위험]
    
    C --> C1[개발팀 이메일]
    C --> C2[관리자 SMS]
    C --> C3[Slack 채널]
    
    D --> D1[이메일 발송]
    D --> D2[Lambda 함수 실행]
    D --> D3[Auto Scaling 중지]
```

**강사 시연 내용:**
```bash
# CloudWatch 알람 생성 (AWS CLI)
aws cloudwatch put-metric-alarm \
    --alarm-name "BillingAlarm-500USD" \
    --alarm-description "Alert when billing exceeds $500" \
    --metric-name EstimatedCharges \
    --namespace AWS/Billing \
    --statistic Maximum \
    --period 86400 \
    --threshold 500 \
    --comparison-operator GreaterThanThreshold \
    --dimensions Name=Currency,Value=USD \
    --evaluation-periods 1 \
    --alarm-actions arn:aws:sns:us-east-1:123456789012:billing-alerts

# 서비스별 알람 생성
aws cloudwatch put-metric-alarm \
    --alarm-name "EC2-BillingAlarm-200USD" \
    --alarm-description "Alert when EC2 billing exceeds $200" \
    --metric-name EstimatedCharges \
    --namespace AWS/Billing \
    --statistic Maximum \
    --period 86400 \
    --threshold 200 \
    --comparison-operator GreaterThanThreshold \
    --dimensions Name=Currency,Value=USD Name=ServiceName,Value=AmazonEC2 \
    --evaluation-periods 1 \
    --alarm-actions arn:aws:sns:us-east-1:123456789012:ec2-billing-alerts
```

---

## 🏷️ 태그 기반 비용 할당 전략

### 효과적인 태그 전략 수립

#### 1. 태그 분류 체계
```
필수 태그 (Mandatory Tags):
├── Environment: [Production, Staging, Development, Testing]
├── Project: [WebApp, MobileApp, DataPipeline, Analytics]
├── Owner: [TeamA, TeamB, TeamC, Shared]
├── CostCenter: [Engineering, Marketing, Sales, Operations]
└── Application: [Frontend, Backend, Database, Cache]

선택 태그 (Optional Tags):
├── Schedule: [24x7, BusinessHours, Weekend, OnDemand]
├── Backup: [Daily, Weekly, Monthly, None]
├── Compliance: [PCI, HIPAA, SOX, None]
└── AutoShutdown: [Yes, No]
```

#### 2. 태그 정책 자동화
**강사 시연 내용:**
```python
# Lambda 함수를 통한 자동 태깅
import boto3
import json

def lambda_handler(event, context):
    ec2 = boto3.client('ec2')
    
    # 새로 생성된 EC2 인스턴스 감지
    if event['source'] == 'aws.ec2' and event['detail']['state'] == 'running':
        instance_id = event['detail']['instance-id']
        
        # 기본 태그 자동 적용
        default_tags = [
            {'Key': 'Environment', 'Value': 'Development'},
            {'Key': 'AutoCreated', 'Value': 'True'},
            {'Key': 'CreatedBy', 'Value': event['detail']['userIdentity']['userName']},
            {'Key': 'CreatedDate', 'Value': event['time'][:10]}
        ]
        
        ec2.create_tags(
            Resources=[instance_id],
            Tags=default_tags
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps(f'Tags applied to {instance_id}')
        }

# 태그 규정 준수 검사
def check_tag_compliance():
    ec2 = boto3.client('ec2')
    
    required_tags = ['Environment', 'Project', 'Owner']
    non_compliant_instances = []
    
    response = ec2.describe_instances()
    
    for reservation in response['Reservations']:
        for instance in reservation['Instances']:
            instance_id = instance['InstanceId']
            instance_tags = {tag['Key']: tag['Value'] for tag in instance.get('Tags', [])}
            
            missing_tags = [tag for tag in required_tags if tag not in instance_tags]
            
            if missing_tags:
                non_compliant_instances.append({
                    'InstanceId': instance_id,
                    'MissingTags': missing_tags
                })
    
    return non_compliant_instances
```

### 3. 차지백 및 쇼백 구현
```mermaid
graph TB
    A[비용 할당] --> B[차지백 Chargeback]
    A --> C[쇼백 Showback]
    
    B --> B1[실제 비용 청구]
    B --> B2[부서별 예산 차감]
    B --> B3[프로젝트별 비용 배분]
    
    C --> C1[비용 가시성 제공]
    C --> C2[사용량 리포트]
    C --> C3[최적화 권장사항]
    
    B1 --> D[재무팀 연동]
    C1 --> E[개발팀 대시보드]
```

**강사 시연 내용:**
```python
# 태그 기반 비용 리포트 생성
import boto3
import pandas as pd
from datetime import datetime, timedelta

def generate_cost_report_by_tags():
    ce_client = boto3.client('ce')
    
    # 지난 달 비용 데이터 조회
    end_date = datetime.now().replace(day=1).strftime('%Y-%m-%d')
    start_date = (datetime.now().replace(day=1) - timedelta(days=32)).replace(day=1).strftime('%Y-%m-%d')
    
    # 프로젝트별 비용 조회
    response = ce_client.get_cost_and_usage(
        TimePeriod={'Start': start_date, 'End': end_date},
        Granularity='MONTHLY',
        Metrics=['BlendedCost'],
        GroupBy=[
            {'Type': 'TAG', 'Key': 'Project'},
            {'Type': 'TAG', 'Key': 'Environment'}
        ]
    )
    
    # 결과를 DataFrame으로 변환
    cost_data = []
    for result in response['ResultsByTime']:
        for group in result['Groups']:
            project = group['Keys'][0] if group['Keys'][0] else 'Untagged'
            environment = group['Keys'][1] if len(group['Keys']) > 1 and group['Keys'][1] else 'Unknown'
            cost = float(group['Metrics']['BlendedCost']['Amount'])
            
            cost_data.append({
                'Project': project,
                'Environment': environment,
                'Cost': cost,
                'Month': result['TimePeriod']['Start']
            })
    
    df = pd.DataFrame(cost_data)
    
    # 프로젝트별 비용 요약
    project_summary = df.groupby('Project')['Cost'].sum().sort_values(ascending=False)
    
    print("=== 프로젝트별 비용 요약 ===")
    for project, cost in project_summary.items():
        print(f"{project}: ${cost:.2f}")
    
    # 환경별 비용 분석
    env_summary = df.groupby('Environment')['Cost'].sum()
    
    print("\n=== 환경별 비용 요약 ===")
    for env, cost in env_summary.items():
        print(f"{env}: ${cost:.2f}")
    
    return df
```

---

## 🎯 SAA-C03 시험 포인트

### 핵심 암기 사항
```
비용 관리 도구:
- Cost Explorer: 과거 비용 분석, 예측, 그룹화
- AWS Budgets: 예산 설정, 알림, 자동 액션
- CloudWatch Billing: 실시간 모니터링, 알람
- Cost Anomaly Detection: AI 기반 이상 징후 감지

태그 전략:
- Cost Allocation Tags: 비용 추적을 위한 태그
- 필수 태그: Environment, Project, Owner, CostCenter
- 태그 정책: 자동화된 태그 적용 및 규정 준수

예산 유형:
- Cost Budget: 비용 기반 예산
- Usage Budget: 사용량 기반 예산
- RI Budget: 예약 인스턴스 활용률 예산
- Savings Plans Budget: Savings Plans 활용률 예산
```

### 시험 문제 예시
**문제**: 회사에서 프로젝트별로 AWS 비용을 추적하고 싶어합니다. 가장 효과적인 방법은?

A) 프로젝트별로 별도 AWS 계정 생성
B) Cost Allocation Tags를 사용하여 리소스 태깅
C) 프로젝트별로 별도 VPC 생성
D) 프로젝트별로 별도 리전 사용

**정답**: B) Cost Allocation Tags를 사용하여 리소스 태깅
**해설**: 태그 기반 비용 할당이 가장 유연하고 효과적인 방법입니다.

---

## 💡 실무 팁

### 비용 모니터링 모범 사례
1. **계층적 알림 체계**
   - 80%: 팀 리더 알림
   - 100%: 관리자 알림
   - 120%: 임원진 알림

2. **자동화된 대응**
   - 개발 환경: 자동 리소스 중지
   - 프로덕션: 알림만 발송
   - 테스트 환경: 일정 시간 후 자동 삭제

3. **정기적인 비용 리뷰**
   - 주간: 이상 징후 확인
   - 월간: 예산 대비 실적 분석
   - 분기: 비용 최적화 기회 검토

### 일반적인 실수와 해결방안
1. **실수**: 태그 없이 리소스 생성
   **해결**: 태그 정책 및 자동화 구현

2. **실수**: 예산 설정 후 방치
   **해결**: 정기적인 예산 검토 및 조정

3. **실수**: 알림만 설정하고 액션 없음
   **해결**: Budget Actions로 자동 대응 체계 구축

---

## 🔗 AWS 공식 문서 참고 자료

### 비용 관리 도구
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
- [CloudWatch Billing Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html)
- [Cost Anomaly Detection](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-ad.html)

### 태그 및 비용 할당
- [Cost Allocation Tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
- [태그 정책](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html)
- [리소스 그룹](https://docs.aws.amazon.com/ARG/latest/userguide/welcome.html)

### 자동화 및 모범 사례
- [Budget Actions](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-controls.html)
- [비용 최적화 모범 사례](https://aws.amazon.com/architecture/well-architected/)
- [FinOps on AWS](https://aws.amazon.com/aws-cost-management/finops/)
# 백업 및 아카이브 전략

## 🎯 학습 목표
- AWS 백업 서비스별 비용 구조 및 최적화 전략 완전 이해
- 데이터 보존 정책에 따른 비용 효율적인 아카이브 전략 수립
- 크로스 리전 백업 및 재해 복구 비용 분석
- 규정 준수 요구사항을 만족하는 비용 최적화된 백업 설계

## 📚 AWS 백업 서비스 비용 분석

### 1. AWS Backup 서비스 개요
> **비유**: 보험 상품 - 보장 범위와 보험료의 균형점 찾기

#### AWS Backup 지원 서비스
```
지원 서비스 및 비용:
- EBS 스냅샷: $0.05/GB/월
- RDS 백업: $0.095/GB/월 (자동 백업 무료 범위 초과분)
- DynamoDB 백업: $0.10/GB/월
- EFS 백업: $0.05/GB/월
- FSx 백업: $0.05/GB/월
- EC2 AMI: $0.05/GB/월 (EBS 스냅샷 기준)
- Aurora 백업: $0.021/GB/월
- DocumentDB 백업: $0.10/GB/월
- Neptune 백업: $0.10/GB/월
```

#### AWS Backup 추가 기능 비용
```
고급 기능:
- 백업 복원: 무료 (스토리지 비용만)
- 크로스 리전 복사: 대상 리전 스토리지 비용 + 데이터 전송 비용
- 백업 암호화: 추가 비용 없음 (KMS 키 사용 시 KMS 비용)
- 백업 모니터링: CloudWatch 메트릭 기본 제공
- 백업 규정 준수: AWS Config 규칙 사용 시 Config 비용
```

### 2. 서비스별 백업 전략 및 비용

#### EBS 스냅샷 최적화
```python
def calculate_ebs_snapshot_cost(volume_size_gb, retention_days, snapshot_frequency):
    """
    EBS 스냅샷 비용 계산 및 최적화
    """
    # 증분 백업 가정 (일일 변경률)
    daily_change_rates = {
        'database': 0.1,      # 10% 일일 변경
        'application': 0.05,  # 5% 일일 변경
        'static_content': 0.01, # 1% 일일 변경
        'logs': 0.2          # 20% 일일 변경 (로그 파일)
    }
    
    cost_per_gb_month = 0.05
    
    results = {}
    
    for workload_type, change_rate in daily_change_rates.items():
        # 첫 번째 스냅샷은 전체 크기
        first_snapshot_size = volume_size_gb
        
        # 이후 스냅샷은 증분
        if snapshot_frequency == 'daily':
            snapshots_per_month = 30
            incremental_size = volume_size_gb * change_rate
        elif snapshot_frequency == 'weekly':
            snapshots_per_month = 4
            incremental_size = volume_size_gb * change_rate * 7
        elif snapshot_frequency == 'monthly':
            snapshots_per_month = 1
            incremental_size = volume_size_gb * change_rate * 30
        
        # 보존 기간 동안 누적 크기 계산
        months_retained = retention_days / 30
        
        if months_retained <= 1:
            # 1개월 이하: 첫 스냅샷 + 증분 스냅샷들
            total_size = first_snapshot_size + (incremental_size * (snapshots_per_month - 1))
        else:
            # 여러 달: 월별 누적
            total_size = first_snapshot_size
            for month in range(1, int(months_retained) + 1):
                total_size += incremental_size * snapshots_per_month
        
        monthly_cost = total_size * cost_per_gb_month
        
        results[workload_type] = {
            'total_size_gb': total_size,
            'monthly_cost': monthly_cost,
            'cost_per_gb': cost_per_gb_month
        }
    
    return results

# 다양한 시나리오 분석
scenarios = [
    (100, 30, 'daily'),    # 100GB, 30일 보존, 일일 백업
    (500, 90, 'weekly'),   # 500GB, 90일 보존, 주간 백업
    (1000, 365, 'daily'),  # 1TB, 1년 보존, 일일 백업
]

for volume_size, retention, frequency in scenarios:
    print(f"=== {volume_size}GB 볼륨, {retention}일 보존, {frequency} 백업 ===")
    results = calculate_ebs_snapshot_cost(volume_size, retention, frequency)
    
    for workload, data in results.items():
        print(f"{workload}: {data['total_size_gb']:.1f}GB, ${data['monthly_cost']:.2f}/월")
    print()
```

#### RDS 백업 최적화
```python
def optimize_rds_backup_strategy(db_size_gb, backup_retention_days, point_in_time_recovery=True):
    """
    RDS 백업 전략 최적화
    """
    # 자동 백업 무료 범위 (프로비저닝된 스토리지와 동일)
    free_backup_storage = db_size_gb
    
    # 백업 스토리지 사용량 추정
    if point_in_time_recovery:
        # PITR 활성화 시 트랜잭션 로그 포함
        estimated_backup_size = db_size_gb * (1 + (backup_retention_days * 0.1))  # 일일 10% 변경 가정
    else:
        # 스냅샷만
        estimated_backup_size = db_size_gb * 1.2  # 20% 오버헤드
    
    # 과금 대상 백업 스토리지
    billable_backup_storage = max(0, estimated_backup_size - free_backup_storage)
    
    # 백업 비용 계산
    backup_cost_per_gb = 0.095  # RDS 백업 스토리지 비용
    monthly_backup_cost = billable_backup_storage * backup_cost_per_gb
    
    # 크로스 리전 백업 비용 (선택사항)
    cross_region_storage_cost = estimated_backup_size * 0.095  # 대상 리전 비용
    data_transfer_cost = db_size_gb * 0.02  # 초기 전송 비용 (1회)
    
    print(f"=== RDS 백업 비용 분석 ({db_size_gb}GB DB, {backup_retention_days}일 보존) ===")
    print(f"예상 백업 크기: {estimated_backup_size:.1f}GB")
    print(f"무료 백업 스토리지: {free_backup_storage}GB")
    print(f"과금 대상 백업: {billable_backup_storage:.1f}GB")
    print(f"월 백업 비용: ${monthly_backup_cost:.2f}")
    
    if billable_backup_storage > 0:
        print(f"\n비용 절감 방안:")
        print(f"- 백업 보존 기간 단축 ({backup_retention_days//2}일): ${billable_backup_storage*0.5*backup_cost_per_gb:.2f}/월")
        print(f"- PITR 비활성화: ${db_size_gb*0.2*backup_cost_per_gb:.2f}/월")
    
    print(f"\n크로스 리전 백업 추가 비용:")
    print(f"- 스토리지: ${cross_region_storage_cost:.2f}/월")
    print(f"- 초기 데이터 전송: ${data_transfer_cost:.2f} (1회)")
    
    return {
        'monthly_backup_cost': monthly_backup_cost,
        'cross_region_cost': cross_region_storage_cost,
        'data_transfer_cost': data_transfer_cost
    }

# RDS 백업 시나리오 분석
rds_scenarios = [
    (100, 7, True),    # 소규모, 기본 보존, PITR
    (500, 30, True),   # 중규모, 확장 보존, PITR
    (2000, 35, False), # 대규모, 최대 보존, 스냅샷만
]

for db_size, retention, pitr in rds_scenarios:
    optimize_rds_backup_strategy(db_size, retention, pitr)
    print()
```

## 🏗️ 실습: 통합 백업 전략 설계

### 실습 1: AWS Backup을 활용한 중앙 집중식 백업

#### 백업 계획 생성 및 비용 분석
```json
{
    "BackupPlan": {
        "BackupPlanName": "ComprehensiveBackupPlan",
        "Rules": [
            {
                "RuleName": "DailyBackups",
                "TargetBackupVault": "default",
                "ScheduleExpression": "cron(0 5 ? * * *)",
                "StartWindowMinutes": 480,
                "CompletionWindowMinutes": 10080,
                "Lifecycle": {
                    "MoveToColdStorageAfterDays": 30,
                    "DeleteAfterDays": 365
                },
                "RecoveryPointTags": {
                    "BackupType": "Daily",
                    "Environment": "Production"
                },
                "CopyActions": [
                    {
                        "DestinationBackupVaultArn": "arn:aws:backup:us-west-2:123456789012:backup-vault:disaster-recovery-vault",
                        "Lifecycle": {
                            "DeleteAfterDays": 90
                        }
                    }
                ]
            },
            {
                "RuleName": "WeeklyBackups",
                "TargetBackupVault": "default",
                "ScheduleExpression": "cron(0 3 ? * SUN *)",
                "StartWindowMinutes": 480,
                "CompletionWindowMinutes": 10080,
                "Lifecycle": {
                    "MoveToColdStorageAfterDays": 7,
                    "DeleteAfterDays": 2555
                }
            },
            {
                "RuleName": "MonthlyBackups",
                "TargetBackupVault": "long-term-vault",
                "ScheduleExpression": "cron(0 2 1 * ? *)",
                "StartWindowMinutes": 480,
                "CompletionWindowMinutes": 10080,
                "Lifecycle": {
                    "MoveToColdStorageAfterDays": 1,
                    "DeleteAfterDays": 3650
                }
            }
        ]
    }
}
```

#### 백업 비용 계산 스크립트
```python
def calculate_aws_backup_cost(resources, backup_plan):
    """
    AWS Backup 통합 비용 계산
    """
    # 백업 스토리지 비용 (서비스별)
    storage_costs = {
        'EBS': 0.05,
        'RDS': 0.095,
        'DynamoDB': 0.10,
        'EFS': 0.05,
        'Aurora': 0.021
    }
    
    # 콜드 스토리지 비용 (Glacier 기반)
    cold_storage_cost = 0.004  # $/GB/월
    
    total_monthly_cost = 0
    cost_breakdown = {}
    
    for resource_type, resource_data in resources.items():
        size_gb = resource_data['size_gb']
        count = resource_data['count']
        
        # 일일 백업 비용
        daily_backup_size = size_gb * count
        daily_storage_cost = daily_backup_size * storage_costs[resource_type]
        
        # 수명 주기에 따른 비용 계산
        # 30일간 웜 스토리지, 이후 콜드 스토리지
        warm_storage_months = min(1, 30/30)  # 30일
        cold_storage_months = max(0, (365-30)/30)  # 나머지 기간
        
        monthly_warm_cost = daily_storage_cost * warm_storage_months
        monthly_cold_cost = daily_backup_size * cold_storage_cost * cold_storage_months
        
        resource_total_cost = monthly_warm_cost + monthly_cold_cost
        
        # 크로스 리전 복사 비용 (90일 보존)
        cross_region_storage = daily_backup_size * storage_costs[resource_type] * (90/30)
        data_transfer_cost = daily_backup_size * 0.02  # 월 1회 전송 가정
        
        cost_breakdown[resource_type] = {
            'warm_storage': monthly_warm_cost,
            'cold_storage': monthly_cold_cost,
            'cross_region_storage': cross_region_storage,
            'data_transfer': data_transfer_cost,
            'total': resource_total_cost + cross_region_storage + data_transfer_cost
        }
        
        total_monthly_cost += cost_breakdown[resource_type]['total']
    
    return total_monthly_cost, cost_breakdown

# 백업 대상 리소스 정의
backup_resources = {
    'EBS': {'size_gb': 500, 'count': 10},      # 10개 EBS 볼륨, 각 500GB
    'RDS': {'size_gb': 200, 'count': 3},       # 3개 RDS 인스턴스, 각 200GB
    'DynamoDB': {'size_gb': 50, 'count': 5},   # 5개 DynamoDB 테이블, 각 50GB
    'EFS': {'size_gb': 1000, 'count': 2},      # 2개 EFS, 각 1TB
    'Aurora': {'size_gb': 800, 'count': 1}     # 1개 Aurora 클러스터, 800GB
}

total_cost, breakdown = calculate_aws_backup_cost(backup_resources, None)

print("=== AWS Backup 통합 비용 분석 ===")
for resource_type, costs in breakdown.items():
    print(f"{resource_type}:")
    print(f"  웜 스토리지: ${costs['warm_storage']:.2f}")
    print(f"  콜드 스토리지: ${costs['cold_storage']:.2f}")
    print(f"  크로스 리전: ${costs['cross_region_storage']:.2f}")
    print(f"  데이터 전송: ${costs['data_transfer']:.2f}")
    print(f"  소계: ${costs['total']:.2f}")
    print()

print(f"총 월간 백업 비용: ${total_cost:.2f}")
```

### 실습 2: 규정 준수 백업 전략

#### 금융 서비스 백업 요구사항 구현
```python
def design_compliance_backup_strategy(industry_type):
    """
    산업별 규정 준수 백업 전략 설계
    """
    compliance_requirements = {
        'financial': {
            'retention_years': 7,
            'backup_frequency': 'daily',
            'cross_region_required': True,
            'encryption_required': True,
            'audit_trail_required': True,
            'immutable_backups': True
        },
        'healthcare': {
            'retention_years': 6,
            'backup_frequency': 'daily',
            'cross_region_required': True,
            'encryption_required': True,
            'audit_trail_required': True,
            'immutable_backups': True
        },
        'government': {
            'retention_years': 10,
            'backup_frequency': 'daily',
            'cross_region_required': True,
            'encryption_required': True,
            'audit_trail_required': True,
            'immutable_backups': True
        },
        'general': {
            'retention_years': 3,
            'backup_frequency': 'weekly',
            'cross_region_required': False,
            'encryption_required': False,
            'audit_trail_required': False,
            'immutable_backups': False
        }
    }
    
    requirements = compliance_requirements.get(industry_type, compliance_requirements['general'])
    
    # 백업 전략 구성
    backup_strategy = {
        'backup_plan': {
            'daily_backups': {
                'schedule': 'cron(0 2 * * ? *)',
                'retention_days': requirements['retention_years'] * 365,
                'lifecycle': {
                    'move_to_cold_after_days': 90,
                    'delete_after_days': requirements['retention_years'] * 365
                }
            },
            'weekly_backups': {
                'schedule': 'cron(0 1 ? * SUN *)',
                'retention_days': requirements['retention_years'] * 365,
                'lifecycle': {
                    'move_to_cold_after_days': 30,
                    'delete_after_days': requirements['retention_years'] * 365
                }
            },
            'monthly_backups': {
                'schedule': 'cron(0 0 1 * ? *)',
                'retention_days': requirements['retention_years'] * 365,
                'lifecycle': {
                    'move_to_cold_after_days': 7,
                    'delete_after_days': requirements['retention_years'] * 365
                }
            }
        },
        'security_controls': {
            'encryption': {
                'enabled': requirements['encryption_required'],
                'kms_key': 'customer_managed' if requirements['encryption_required'] else 'aws_managed'
            },
            'access_control': {
                'backup_vault_policy': 'restrictive',
                'cross_account_access': False,
                'mfa_required': requirements['encryption_required']
            },
            'immutability': {
                'enabled': requirements['immutable_backups'],
                'min_retention_days': 90 if requirements['immutable_backups'] else 0
            }
        },
        'monitoring': {
            'cloudtrail_logging': requirements['audit_trail_required'],
            'cloudwatch_alarms': True,
            'sns_notifications': True,
            'backup_reports': 'weekly'
        }
    }
    
    # 비용 추정
    base_data_size = 1000  # 1TB 기준
    
    # 스토리지 비용
    warm_storage_cost = base_data_size * 0.05 * 3  # 3개월 웜 스토리지
    cold_storage_cost = base_data_size * 0.004 * (requirements['retention_years'] * 12 - 3)  # 나머지 콜드 스토리지
    
    # 크로스 리전 비용
    cross_region_cost = 0
    if requirements['cross_region_required']:
        cross_region_cost = (warm_storage_cost + cold_storage_cost) * 0.5  # 50% 크로스 리전 복사
    
    # 암호화 비용 (KMS)
    encryption_cost = 0
    if requirements['encryption_required']:
        encryption_cost = 1 + (base_data_size / 1000 * 0.03)  # KMS 키 + API 호출
    
    # 모니터링 비용
    monitoring_cost = 10  # CloudWatch + SNS 기본 비용
    
    total_monthly_cost = warm_storage_cost + cold_storage_cost + cross_region_cost + encryption_cost + monitoring_cost
    
    print(f"=== {industry_type.upper()} 규정 준수 백업 전략 ===")
    print(f"보존 기간: {requirements['retention_years']}년")
    print(f"백업 빈도: {requirements['backup_frequency']}")
    print(f"크로스 리전: {'필수' if requirements['cross_region_required'] else '선택'}")
    print(f"암호화: {'필수' if requirements['encryption_required'] else '선택'}")
    print(f"불변 백업: {'활성화' if requirements['immutable_backups'] else '비활성화'}")
    print()
    print("월간 비용 분석 (1TB 기준):")
    print(f"  웜 스토리지: ${warm_storage_cost:.2f}")
    print(f"  콜드 스토리지: ${cold_storage_cost:.2f}")
    print(f"  크로스 리전: ${cross_region_cost:.2f}")
    print(f"  암호화: ${encryption_cost:.2f}")
    print(f"  모니터링: ${monitoring_cost:.2f}")
    print(f"  총 비용: ${total_monthly_cost:.2f}")
    
    return backup_strategy, total_monthly_cost

# 산업별 백업 전략 비교
industries = ['financial', 'healthcare', 'government', 'general']
for industry in industries:
    strategy, cost = design_compliance_backup_strategy(industry)
    print("="*60)
```

### 실습 3: 재해 복구 비용 최적화

#### RTO/RPO 기반 DR 전략 비용 분석
```python
def analyze_dr_strategy_costs(rto_hours, rpo_hours, data_size_tb):
    """
    RTO/RPO 요구사항에 따른 DR 전략 비용 분석
    """
    strategies = {}
    
    # 전략 1: 백업 및 복원 (가장 저렴, 가장 느림)
    if rto_hours >= 24 and rpo_hours >= 24:
        backup_cost = data_size_tb * 1000 * 0.05  # S3 Standard
        archive_cost = data_size_tb * 1000 * 0.004  # Glacier (장기 보존)
        restore_cost = data_size_tb * 1000 * 0.01  # 복원 시 비용
        
        strategies['backup_restore'] = {
            'monthly_cost': backup_cost + archive_cost,
            'restore_cost': restore_cost,
            'rto_hours': 24,
            'rpo_hours': 24,
            'description': '백업 및 복원 전략'
        }
    
    # 전략 2: 파일럿 라이트 (중간 비용, 중간 속도)
    if rto_hours >= 4 and rpo_hours >= 1:
        # 최소 인프라 + 데이터 복제
        pilot_infrastructure = 200  # 최소 EC2 + RDS
        data_replication = data_size_tb * 1000 * 0.023  # S3 Standard-IA
        cross_region_transfer = data_size_tb * 1000 * 0.02  # 초기 전송
        
        strategies['pilot_light'] = {
            'monthly_cost': pilot_infrastructure + data_replication,
            'setup_cost': cross_region_transfer,
            'rto_hours': 4,
            'rpo_hours': 1,
            'description': '파일럿 라이트 전략'
        }
    
    # 전략 3: 웜 스탠바이 (높은 비용, 빠른 복구)
    if rto_hours >= 1 and rpo_hours >= 0.25:
        # 축소된 인프라 상시 운영
        warm_infrastructure = 800  # 축소된 EC2 + RDS
        data_sync = data_size_tb * 1000 * 0.023  # 실시간 동기화
        
        strategies['warm_standby'] = {
            'monthly_cost': warm_infrastructure + data_sync,
            'rto_hours': 1,
            'rpo_hours': 0.25,
            'description': '웜 스탠바이 전략'
        }
    
    # 전략 4: 멀티 사이트 (최고 비용, 최고 성능)
    if rto_hours < 1 and rpo_hours < 0.25:
        # 완전한 이중화 인프라
        full_infrastructure = 2000  # 프로덕션과 동일한 인프라
        real_time_sync = data_size_tb * 1000 * 0.023  # 실시간 동기화
        load_balancer = 50  # 글로벌 로드 밸런서
        
        strategies['multi_site'] = {
            'monthly_cost': full_infrastructure + real_time_sync + load_balancer,
            'rto_hours': 0.1,
            'rpo_hours': 0.05,
            'description': '멀티 사이트 전략'
        }
    
    # 하이브리드 전략 (Aurora Global Database)
    if data_size_tb <= 64:  # Aurora 제한
        aurora_global = data_size_tb * 1000 * 0.10  # Aurora 스토리지
        global_write_forwarding = 100  # 글로벌 쓰기 전달
        
        strategies['aurora_global'] = {
            'monthly_cost': aurora_global + global_write_forwarding,
            'rto_hours': 0.17,  # 10분
            'rpo_hours': 0.017,  # 1분
            'description': 'Aurora Global Database'
        }
    
    print(f"=== DR 전략 비용 분석 (RTO: {rto_hours}시간, RPO: {rpo_hours}시간, 데이터: {data_size_tb}TB) ===")
    
    # 요구사항을 만족하는 전략만 표시
    suitable_strategies = {k: v for k, v in strategies.items() 
                          if v['rto_hours'] <= rto_hours and v['rpo_hours'] <= rpo_hours}
    
    if not suitable_strategies:
        print("요구사항을 만족하는 전략이 없습니다.")
        return None
    
    # 비용 순으로 정렬
    sorted_strategies = sorted(suitable_strategies.items(), key=lambda x: x[1]['monthly_cost'])
    
    for strategy_name, details in sorted_strategies:
        print(f"{details['description']}:")
        print(f"  월간 비용: ${details['monthly_cost']:.2f}")
        if 'setup_cost' in details:
            print(f"  초기 비용: ${details['setup_cost']:.2f}")
        if 'restore_cost' in details:
            print(f"  복원 비용: ${details['restore_cost']:.2f}")
        print(f"  RTO: {details['rto_hours']}시간, RPO: {details['rpo_hours']}시간")
        print()
    
    # 권장 전략
    recommended = sorted_strategies[0]
    print(f"권장 전략: {recommended[1]['description']} (${recommended[1]['monthly_cost']:.2f}/월)")
    
    return suitable_strategies

# 다양한 RTO/RPO 요구사항 시나리오
dr_scenarios = [
    (24, 24, 5),    # 관대한 요구사항, 5TB
    (4, 1, 10),     # 중간 요구사항, 10TB
    (1, 0.25, 2),   # 엄격한 요구사항, 2TB
    (0.1, 0.05, 1), # 매우 엄격한 요구사항, 1TB
]

for rto, rpo, data_size in dr_scenarios:
    analyze_dr_strategy_costs(rto, rpo, data_size)
    print("="*60)
```

## 📊 백업 비용 최적화 모범 사례

### 1. 데이터 분류 기반 백업 전략

#### 데이터 중요도별 백업 정책
```
Critical Data (Tier 1):
- RTO: < 1시간, RPO: < 15분
- 백업 빈도: 연속 복제
- 보존 기간: 7년
- 크로스 리전: 필수
- 비용: 높음, 비즈니스 연속성 우선

Important Data (Tier 2):
- RTO: < 4시간, RPO: < 1시간
- 백업 빈도: 일일
- 보존 기간: 3년
- 크로스 리전: 권장
- 비용: 중간, 균형 고려

Standard Data (Tier 3):
- RTO: < 24시간, RPO: < 24시간
- 백업 빈도: 주간
- 보존 기간: 1년
- 크로스 리전: 선택
- 비용: 낮음, 비용 효율성 우선
```

### 2. 자동화된 백업 수명 주기 관리

#### Lambda를 활용한 백업 정리 자동화
```python
import boto3
import json
from datetime import datetime, timedelta

def lambda_handler(event, context):
    """
    백업 수명 주기 관리 Lambda 함수
    """
    backup_client = boto3.client('backup')
    
    # 백업 볼트별 정리 정책
    cleanup_policies = {
        'daily-backups': {'retention_days': 30, 'move_to_cold_days': 7},
        'weekly-backups': {'retention_days': 90, 'move_to_cold_days': 30},
        'monthly-backups': {'retention_days': 365, 'move_to_cold_days': 90},
        'yearly-backups': {'retention_days': 2555, 'move_to_cold_days': 365}
    }
    
    total_deleted = 0
    total_moved = 0
    
    for vault_name, policy in cleanup_policies.items():
        try:
            # 백업 복구 포인트 조회
            recovery_points = backup_client.list_recovery_points_by_backup_vault(
                BackupVaultName=vault_name
            )
            
            cutoff_date = datetime.now() - timedelta(days=policy['retention_days'])
            cold_cutoff_date = datetime.now() - timedelta(days=policy['move_to_cold_days'])
            
            for rp in recovery_points['RecoveryPoints']:
                creation_date = rp['CreationDate'].replace(tzinfo=None)
                recovery_point_arn = rp['RecoveryPointArn']
                
                # 보존 기간 초과 시 삭제
                if creation_date < cutoff_date:
                    try:
                        backup_client.delete_recovery_point(
                            BackupVaultName=vault_name,
                            RecoveryPointArn=recovery_point_arn
                        )
                        total_deleted += 1
                        print(f"삭제됨: {recovery_point_arn}")
                    except Exception as e:
                        print(f"삭제 실패: {e}")
                
                # 콜드 스토리지 이동 기간 도달 시 이동
                elif creation_date < cold_cutoff_date and rp['StorageClass'] != 'COLD':
                    try:
                        backup_client.put_backup_vault_lifecycle_configuration(
                            BackupVaultName=vault_name,
                            LifecycleConfiguration={
                                'MoveToColdStorageAfterDays': policy['move_to_cold_days'],
                                'DeleteAfterDays': policy['retention_days']
                            }
                        )
                        total_moved += 1
                        print(f"콜드 스토리지 이동: {recovery_point_arn}")
                    except Exception as e:
                        print(f"이동 실패: {e}")
        
        except Exception as e:
            print(f"볼트 {vault_name} 처리 실패: {e}")
    
    # CloudWatch 메트릭 전송
    cloudwatch = boto3.client('cloudwatch')
    cloudwatch.put_metric_data(
        Namespace='Backup/Lifecycle',
        MetricData=[
            {
                'MetricName': 'DeletedRecoveryPoints',
                'Value': total_deleted,
                'Unit': 'Count'
            },
            {
                'MetricName': 'MovedToColdStorage',
                'Value': total_moved,
                'Unit': 'Count'
            }
        ]
    )
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'deleted_recovery_points': total_deleted,
            'moved_to_cold_storage': total_moved,
            'message': f'{total_deleted}개 삭제, {total_moved}개 콜드 스토리지 이동'
        })
    }
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **비용 최적화**: "장기 백업 보존을 위한 가장 비용 효율적인 방법"
2. **규정 준수**: "7년 보존이 필요한 금융 데이터 백업 전략"
3. **재해 복구**: "RTO 4시간, RPO 1시간 요구사항을 만족하는 DR 전략"
4. **크로스 리전**: "다른 리전으로 백업 복사 시 비용 고려사항"

### 핵심 암기 사항 (시험 출제 빈도 높음)
```
백업 스토리지 비용:
- EBS 스냅샷: $0.05/GB/월
- RDS 백업: $0.095/GB/월 (무료 범위 초과분)
- S3 Glacier: $0.004/GB/월
- S3 Deep Archive: $0.00099/GB/월

백업 수명 주기:
- 웜 스토리지: 즉시 액세스, 높은 비용
- 콜드 스토리지: 3-5시간 복원, 낮은 비용
- 아카이브: 12시간 복원, 최저 비용

RTO/RPO 전략:
- 백업/복원: RTO 24시간+, 최저 비용
- 파일럿 라이트: RTO 4시간, 중간 비용
- 웜 스탠바이: RTO 1시간, 높은 비용
- 멀티 사이트: RTO 분 단위, 최고 비용
```

### 함정 문제 주의사항 (AWS 문서 기반)
- **RDS 무료 백업**: 프로비저닝된 스토리지와 동일한 크기까지만 무료
- **스냅샷 증분**: 첫 번째는 전체, 이후는 증분 백업
- **크로스 리전 복사**: 대상 리전 스토리지 비용 + 데이터 전송 비용
- **백업 암호화**: 소스가 암호화되면 백업도 자동 암호화

## 💡 실무 팁 (AWS 모범 사례 기반)

### 백업 비용 최적화
1. **데이터 분류**: 중요도에 따른 차등 백업 정책
2. **수명 주기 관리**: 자동화된 콜드 스토리지 이동
3. **중복 제거**: 동일한 데이터의 중복 백업 방지
4. **압축**: 백업 전 데이터 압축으로 스토리지 절약

### 모니터링 및 거버넌스
1. **비용 추적**: 태그 기반 백업 비용 할당
2. **규정 준수**: 자동화된 규정 준수 검사
3. **성능 모니터링**: 백업/복원 성능 추적
4. **정기 테스트**: 백업 복원 테스트 자동화

---

## 📝 퀴즈

### 문제 1
7년간 보존해야 하는 규정 준수 데이터의 가장 비용 효율적인 백업 전략은?

A) S3 Standard에 모든 백업 보관
B) 30일 후 S3 Glacier로 이동
C) 90일 후 S3 Deep Archive로 이동
D) 즉시 S3 Deep Archive에 저장

**정답: C) 90일 후 S3 Deep Archive로 이동**
**해설**: 장기 보존 데이터는 초기 90일간은 접근 가능성을 고려하여 Standard/IA에 보관하고, 이후 Deep Archive로 이동하는 것이 비용 효율적입니다.

### 문제 2
RDS 인스턴스의 백업 스토리지 비용이 발생하는 경우는?

A) 자동 백업 활성화 시
B) 수동 스냅샷 생성 시
C) 백업 보존 기간 연장 시
D) 프로비저닝된 스토리지 크기 초과 시

**정답: D) 프로비저닝된 스토리지 크기 초과 시**
**해설**: RDS는 프로비저닝된 스토리지 크기와 동일한 백업 스토리지까지는 무료이며, 초과분에 대해서만 비용이 발생합니다.

### 문제 3
RTO 1시간, RPO 15분 요구사항을 만족하는 가장 적합한 DR 전략은?

A) 백업 및 복원
B) 파일럿 라이트
C) 웜 스탠바이
D) 멀티 사이트

**정답: C) 웜 스탠바이**
**해설**: RTO 1시간, RPO 15분 요구사항은 웜 스탠바이 전략이 가장 적합하며, 비용과 성능의 균형점을 제공합니다.

---

## 🔗 AWS 공식 문서 참고 자료

### AWS Backup 공식 가이드
- [AWS Backup 개요](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [AWS Backup 요금](https://aws.amazon.com/backup/pricing/)
- [백업 계획 생성](https://docs.aws.amazon.com/aws-backup/latest/devguide/creating-a-backup-plan.html)
- [백업 볼트](https://docs.aws.amazon.com/aws-backup/latest/devguide/vaults.html)
- [크로스 리전 백업](https://docs.aws.amazon.com/aws-backup/latest/devguide/cross-region-backup.html)

### 서비스별 백업 가이드
- [EBS 스냅샷](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)
- [RDS 백업](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html)
- [DynamoDB 백업](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BackupRestore.html)
- [EFS 백업](https://docs.aws.amazon.com/efs/latest/ug/efs-backup-solutions.html)
- [Aurora 백업](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Managing.Backups.html)

### 재해 복구 전략
- [재해 복구 백서](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-workloads-on-aws.html)
- [Aurora Global Database](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-global-database.html)
- [S3 Cross-Region Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)

### 규정 준수 및 보안
- [백업 암호화](https://docs.aws.amazon.com/aws-backup/latest/devguide/encryption.html)
- [백업 액세스 제어](https://docs.aws.amazon.com/aws-backup/latest/devguide/security-considerations.html)
- [AWS Config 백업 규칙](https://docs.aws.amazon.com/config/latest/developerguide/backup-recovery-point-encrypted.html)

### 비용 최적화 도구
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html)
- [S3 Storage Lens](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens.html)
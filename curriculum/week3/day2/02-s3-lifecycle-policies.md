# Day 2-2: S3 수명 주기 정책

## 🎯 학습 목표
- S3 수명 주기 정책의 동작 원리와 규칙 설정 완전 이해
- 자동화된 데이터 아카이빙을 통한 비용 절감 전략 수립
- 멀티파트 업로드 정리 및 불완전한 업로드 관리 방법 습득
- 실제 비즈니스 시나리오에 맞는 수명 주기 정책 설계

## 📚 S3 수명 주기 정책 개념

### 1. 수명 주기 정책이란?
> **비유**: 자동 정리 시스템 - 시간이 지나면 자동으로 물건을 정리하고 보관하는 시스템

#### 핵심 기능

```mermaid
graph LR
    A[Standard] -->|30일| B[Standard-IA]
    B -->|90일| C[Glacier IR]
    C -->|180일| D[Glacier Flexible]
    D -->|365일| E[Deep Archive]
    E -->|7년| F[삭제]
    
    A -.->|30일 미만 삭제 시| G[전체 기간 요금 부과]
    B -.->|90일 미만 삭제 시| G
    
    style A fill:#e8f5e8
    style B fill:#fff3e0
    style C fill:#e3f2fd
    style D fill:#f3e5f5
    style E fill:#fce4ec
    style G fill:#ffcdd2
```

- **자동 전환**: 시간 경과에 따른 스토리지 클래스 자동 변경
- **자동 삭제**: 지정된 기간 후 객체 자동 삭제
- **비용 최적화**: 수동 관리 없이 자동으로 비용 절감
- **규정 준수**: 데이터 보존 정책 자동 적용

#### 수명 주기 액션 유형
```
전환 액션 (Transition Actions):
- Standard → Standard-IA (30일 후)
- Standard-IA → Glacier IR (90일 후)
- Glacier IR → Glacier Flexible (180일 후)
- Glacier Flexible → Deep Archive (365일 후)

만료 액션 (Expiration Actions):
- 현재 버전 삭제
- 이전 버전 삭제
- 불완전한 멀티파트 업로드 삭제
```

### 2. 수명 주기 규칙 구성 요소

#### 규칙 범위 (Scope)
```
전체 버킷: 모든 객체에 적용
접두사 기반: 특정 접두사를 가진 객체만
태그 기반: 특정 태그를 가진 객체만
조합 필터: 접두사 + 태그 조합
```

#### 시간 기준
```
생성일 기준: 객체 생성 후 N일
날짜 기준: 특정 날짜 이후
```

### 3. 전환 규칙과 제약사항

#### 최소 저장 기간 제약
```
Standard → Standard-IA: 30일 후 가능
Standard-IA → Glacier IR: 30일 후 가능 (총 60일)
Glacier IR → Glacier Flexible: 90일 후 가능 (총 150일)
Glacier Flexible → Deep Archive: 90일 후 가능 (총 240일)
```

#### 최소 객체 크기 제약
```
Standard-IA: 128KB 미만 객체는 128KB로 과금
One Zone-IA: 128KB 미만 객체는 128KB로 과금
Glacier 클래스: 최소 크기 제약 없음
```

## 🏗️ 실습: 수명 주기 정책 설계 및 구현

### 실습 1: 기본 수명 주기 정책 생성

#### 웹사이트 로그 아카이빙 정책
```json
{
    "Rules": [
        {
            "ID": "WebsiteLogArchiving",
            "Status": "Enabled",
            "Filter": {
                "Prefix": "logs/"
            },
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER_IR"
                },
                {
                    "Days": 365,
                    "StorageClass": "GLACIER"
                },
                {
                    "Days": 2555,
                    "StorageClass": "DEEP_ARCHIVE"
                }
            ],
            "Expiration": {
                "Days": 3650
            }
        }
    ]
}
```

#### CLI를 통한 정책 적용
```bash
# 수명 주기 정책 파일 생성
cat > lifecycle-policy.json << 'EOF'
{
    "Rules": [
        {
            "ID": "LogArchiving",
            "Status": "Enabled",
            "Filter": {
                "Prefix": "logs/"
            },
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER_IR"
                }
            ],
            "Expiration": {
                "Days": 2555
            }
        }
    ]
}
EOF

# 정책 적용
aws s3api put-bucket-lifecycle-configuration \
    --bucket my-website-bucket \
    --lifecycle-configuration file://lifecycle-policy.json

# 정책 확인
aws s3api get-bucket-lifecycle-configuration \
    --bucket my-website-bucket
```

### 실습 2: 고급 수명 주기 정책

#### 버전 관리 환경에서의 정책
```json
{
    "Rules": [
        {
            "ID": "VersionedObjectManagement",
            "Status": "Enabled",
            "Filter": {
                "Prefix": "documents/"
            },
            "Transitions": [
                {
                    "Days": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "Days": 90,
                    "StorageClass": "GLACIER_IR"
                }
            ],
            "NoncurrentVersionTransitions": [
                {
                    "NoncurrentDays": 30,
                    "StorageClass": "STANDARD_IA"
                },
                {
                    "NoncurrentDays": 90,
                    "StorageClass": "GLACIER"
                }
            ],
            "NoncurrentVersionExpiration": {
                "NoncurrentDays": 365
            },
            "AbortIncompleteMultipartUpload": {
                "DaysAfterInitiation": 7
            }
        }
    ]
}
```

#### 태그 기반 정책
```json
{
    "Rules": [
        {
            "ID": "TagBasedArchiving",
            "Status": "Enabled",
            "Filter": {
                "And": {
                    "Prefix": "data/",
                    "Tags": [
                        {
                            "Key": "Archive",
                            "Value": "true"
                        },
                        {
                            "Key": "Department",
                            "Value": "Finance"
                        }
                    ]
                }
            },
            "Transitions": [
                {
                    "Days": 1,
                    "StorageClass": "GLACIER"
                }
            ]
        }
    ]
}
```

### 실습 3: 비용 효과 시뮬레이션

#### 수명 주기 정책 비용 계산기
```python
class LifecycleCostCalculator:
    def __init__(self):
        self.storage_costs = {
            'STANDARD': 0.023,
            'STANDARD_IA': 0.0125,
            'GLACIER_IR': 0.004,
            'GLACIER': 0.0036,
            'DEEP_ARCHIVE': 0.00099
        }
        
        self.transition_costs = {
            'STANDARD_IA': 0.01,      # per 1,000 objects
            'GLACIER_IR': 0.02,       # per 1,000 objects
            'GLACIER': 0.03,          # per 1,000 objects
            'DEEP_ARCHIVE': 0.05      # per 1,000 objects
        }
    
    def calculate_lifecycle_cost(self, data_size_gb, object_count, lifecycle_rules):
        """
        수명 주기 정책 적용 시 비용 계산
        """
        total_cost = 0
        monthly_costs = []
        
        current_class = 'STANDARD'
        remaining_data = data_size_gb
        
        # 각 단계별 비용 계산
        for month in range(1, 121):  # 10년간 시뮬레이션
            monthly_cost = 0
            
            # 수명 주기 규칙 적용
            for rule in lifecycle_rules:
                if month >= rule['days'] / 30:
                    if current_class != rule['storage_class']:
                        # 전환 비용
                        transition_cost = (object_count / 1000) * self.transition_costs.get(rule['storage_class'], 0)
                        monthly_cost += transition_cost
                        current_class = rule['storage_class']
                        break
            
            # 저장 비용
            storage_cost = remaining_data * self.storage_costs[current_class]
            monthly_cost += storage_cost
            
            monthly_costs.append({
                'month': month,
                'storage_class': current_class,
                'cost': monthly_cost
            })
            
            total_cost += monthly_cost
        
        return {
            'total_cost': total_cost,
            'monthly_breakdown': monthly_costs,
            'average_monthly_cost': total_cost / 120
        }
    
    def compare_with_without_lifecycle(self, data_size_gb, object_count, lifecycle_rules):
        """
        수명 주기 정책 적용 전후 비용 비교
        """
        # 수명 주기 정책 없이 (Standard만 사용)
        without_lifecycle = data_size_gb * self.storage_costs['STANDARD'] * 120  # 10년
        
        # 수명 주기 정책 적용
        with_lifecycle = self.calculate_lifecycle_cost(data_size_gb, object_count, lifecycle_rules)
        
        savings = without_lifecycle - with_lifecycle['total_cost']
        savings_percentage = (savings / without_lifecycle) * 100
        
        print("=== 수명 주기 정책 비용 효과 ===")
        print(f"데이터 크기: {data_size_gb}GB")
        print(f"객체 수: {object_count:,}개")
        print(f"기간: 10년")
        print()
        print(f"정책 없이 (Standard): ${without_lifecycle:,.2f}")
        print(f"정책 적용 후: ${with_lifecycle['total_cost']:,.2f}")
        print(f"절약액: ${savings:,.2f}")
        print(f"절약률: {savings_percentage:.1f}%")
        
        return {
            'without_lifecycle': without_lifecycle,
            'with_lifecycle': with_lifecycle['total_cost'],
            'savings': savings,
            'savings_percentage': savings_percentage
        }

# 사용 예시
calculator = LifecycleCostCalculator()

# 로그 데이터 시나리오
lifecycle_rules = [
    {'days': 30, 'storage_class': 'STANDARD_IA'},
    {'days': 90, 'storage_class': 'GLACIER_IR'},
    {'days': 365, 'storage_class': 'GLACIER'},
    {'days': 2555, 'storage_class': 'DEEP_ARCHIVE'}
]

result = calculator.compare_with_without_lifecycle(1000, 100000, lifecycle_rules)
```

### 실습 4: 멀티파트 업로드 정리

#### 불완전한 멀티파트 업로드 모니터링
```python
import boto3
from datetime import datetime, timedelta

def cleanup_incomplete_multipart_uploads(bucket_name, days_old=7):
    """
    불완전한 멀티파트 업로드 정리
    """
    s3 = boto3.client('s3')
    
    # 진행 중인 멀티파트 업로드 조회
    response = s3.list_multipart_uploads(Bucket=bucket_name)
    
    if 'Uploads' not in response:
        print("진행 중인 멀티파트 업로드가 없습니다.")
        return
    
    cutoff_date = datetime.now() - timedelta(days=days_old)
    cleaned_count = 0
    total_size = 0
    
    for upload in response['Uploads']:
        initiated_date = upload['Initiated'].replace(tzinfo=None)
        
        if initiated_date < cutoff_date:
            upload_id = upload['UploadId']
            key = upload['Key']
            
            try:
                # 업로드된 파트 조회
                parts_response = s3.list_parts(
                    Bucket=bucket_name,
                    Key=key,
                    UploadId=upload_id
                )
                
                # 파트 크기 계산
                if 'Parts' in parts_response:
                    part_size = sum(part['Size'] for part in parts_response['Parts'])
                    total_size += part_size
                
                # 멀티파트 업로드 중단
                s3.abort_multipart_upload(
                    Bucket=bucket_name,
                    Key=key,
                    UploadId=upload_id
                )
                
                print(f"정리됨: {key} (시작일: {initiated_date})")
                cleaned_count += 1
                
            except Exception as e:
                print(f"정리 실패 {key}: {e}")
    
    print(f"\n정리 완료: {cleaned_count}개 업로드")
    print(f"절약된 저장 공간: {total_size / (1024**3):.2f}GB")
    
    return cleaned_count, total_size

# 사용 예시
cleaned, saved_bytes = cleanup_incomplete_multipart_uploads('my-bucket', 7)
```

#### 자동화된 정리 Lambda 함수
```python
import json
import boto3
from datetime import datetime, timedelta

def lambda_handler(event, context):
    """
    주간 실행되는 멀티파트 업로드 정리 Lambda
    """
    s3 = boto3.client('s3')
    
    # 환경 변수에서 설정 읽기
    bucket_name = event.get('bucket_name')
    days_old = event.get('days_old', 7)
    
    if not bucket_name:
        return {
            'statusCode': 400,
            'body': json.dumps('bucket_name이 필요합니다.')
        }
    
    try:
        # 불완전한 업로드 정리
        response = s3.list_multipart_uploads(Bucket=bucket_name)
        
        if 'Uploads' not in response:
            return {
                'statusCode': 200,
                'body': json.dumps('정리할 업로드가 없습니다.')
            }
        
        cutoff_date = datetime.now() - timedelta(days=days_old)
        cleaned_count = 0
        
        for upload in response['Uploads']:
            initiated_date = upload['Initiated'].replace(tzinfo=None)
            
            if initiated_date < cutoff_date:
                s3.abort_multipart_upload(
                    Bucket=bucket_name,
                    Key=upload['Key'],
                    UploadId=upload['UploadId']
                )
                cleaned_count += 1
        
        # CloudWatch 메트릭 전송
        cloudwatch = boto3.client('cloudwatch')
        cloudwatch.put_metric_data(
            Namespace='S3/MultipartCleanup',
            MetricData=[
                {
                    'MetricName': 'CleanedUploads',
                    'Value': cleaned_count,
                    'Unit': 'Count',
                    'Dimensions': [
                        {
                            'Name': 'BucketName',
                            'Value': bucket_name
                        }
                    ]
                }
            ]
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps(f'{cleaned_count}개 업로드를 정리했습니다.')
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }
```

## 📊 실제 사례 기반 수명 주기 전략

### 1. 로그 관리 시스템
```
요구사항:
- 웹 서버 로그 (일 100GB 생성)
- 최근 30일: 빈번한 분석
- 30-90일: 가끔 분석
- 90일-1년: 규정 준수용 보관
- 1년 이상: 장기 아카이브

수명 주기 정책:
Day 0-30: Standard
Day 30-90: Standard-IA
Day 90-365: Glacier IR
Day 365+: Deep Archive

비용 효과:
- 기존 (Standard 전체): $690/월
- 최적화 후: $180/월
- 절약률: 74%
```

### 2. 백업 시스템
```
요구사항:
- 데이터베이스 백업 (일 50GB)
- 최근 7일: 즉시 복구 가능
- 7-30일: 빠른 복구 필요
- 30일-1년: 재해 복구용
- 1년 이상: 규정 준수

수명 주기 정책:
Day 0-7: Standard
Day 7-30: Standard-IA
Day 30-365: Glacier IR
Day 365+: Deep Archive

비용 효과:
- 기존: $345/월
- 최적화 후: $95/월
- 절약률: 72%
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **최소 저장 기간**: "30일 미만 저장 후 IA로 전환"
2. **전환 순서**: "Standard에서 Deep Archive로 직접 전환"
3. **버전 관리**: "이전 버전의 수명 주기 관리"
4. **멀티파트 정리**: "불완전한 업로드로 인한 비용 증가"

### 핵심 암기 사항
```
전환 최소 기간:
- Standard → Standard-IA: 30일
- Standard-IA → Glacier IR: 30일 (총 60일)
- Glacier IR → Glacier: 90일 (총 150일)
- Glacier → Deep Archive: 90일 (총 240일)

전환 비용 (1,000개 객체당):
- Standard-IA: $0.01
- Glacier IR: $0.02
- Glacier: $0.03
- Deep Archive: $0.05

제약사항:
- IA 클래스: 128KB 미만도 128KB로 과금
- 조기 삭제: 최소 저장 기간 요금 부과
- 직접 전환 불가: 일부 클래스 간 직접 전환 제한
```

### 함정 문제 주의사항
- **직접 전환**: Standard에서 Glacier로 바로 전환 불가 (IA 거쳐야 함)
- **최소 기간**: 30일 미만 저장 후 IA 전환 시 30일분 요금 부과
- **작은 객체**: 128KB 미만 객체도 128KB로 과금 (IA 클래스)
- **버전 관리**: 현재 버전과 이전 버전 정책 별도 설정

## 💡 실무 팁

### 수명 주기 정책 설계 원칙
1. **액세스 패턴 분석**: 최소 3개월 데이터 기반 설계
2. **점진적 적용**: 중요하지 않은 데이터부터 시작
3. **비용 시뮬레이션**: 적용 전 반드시 비용 계산
4. **모니터링**: 정책 적용 후 효과 추적

### 자동화 및 모니터링
1. **CloudWatch 메트릭**: 전환 이벤트 추적
2. **비용 알림**: 예상과 다른 비용 패턴 감지
3. **정기 리뷰**: 분기별 정책 효과성 검토
4. **문서화**: 정책 변경 이력 관리

---

## 📝 퀴즈

### 문제 1
Standard에서 Glacier Deep Archive로 직접 전환하는 수명 주기 정책을 설정했습니다. 어떤 문제가 발생할까요?

A) 정상 작동함
B) 비용이 더 많이 발생함
C) Standard-IA를 거쳐야 함
D) 전환이 실행되지 않음

**정답: C) Standard-IA를 거쳐야 함**
**해설**: AWS S3는 특정 전환 경로를 따라야 하며, Standard에서 Deep Archive로 직접 전환할 수 없습니다.

### 문제 2
Standard-IA로 전환 후 25일 만에 객체를 삭제하면 어떻게 과금될까요?

A) 25일분만 과금
B) 30일분 과금
C) 삭제 불가
D) 추가 요금 없음

**정답: B) 30일분 과금**
**해설**: Standard-IA는 30일 최소 저장 기간이 있어 조기 삭제 시에도 30일분 요금이 부과됩니다.

### 문제 3
불완전한 멀티파트 업로드를 자동으로 정리하는 수명 주기 액션은?

A) Transition
B) Expiration
C) AbortIncompleteMultipartUpload
D) NoncurrentVersionExpiration

**정답: C) AbortIncompleteMultipartUpload**
**해설**: 이 액션은 지정된 일수 후 불완전한 멀티파트 업로드를 자동으로 중단하고 정리합니다.

---

## 🔗 AWS 공식 문서 참고 자료

### S3 수명 주기 관리 공식 가이드
- [S3 수명 주기 관리 개요](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [수명 주기 구성 요소](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
- [수명 주기 규칙 생성](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-to-set-lifecycle-configuration-intro.html)
- [수명 주기 전환 제약사항](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)

### 수명 주기 구성 예제
- [기본 수명 주기 구성](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html)
- [버전 관리 환경에서의 수명 주기](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html#lifecycle-config-conceptual-ex6)
- [태그 기반 수명 주기](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html#lifecycle-config-conceptual-ex4)
- [접두사 기반 수명 주기](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html#lifecycle-config-conceptual-ex1)

### 멀티파트 업로드 관리
- [멀티파트 업로드 개요](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [불완전한 멀티파트 업로드 정리](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)
- [멀티파트 업로드 모니터링](https://docs.aws.amazon.com/AmazonS3/latest/userguide/list-mpu.html)
- [멀티파트 업로드 중단](https://docs.aws.amazon.com/AmazonS3/latest/userguide/abort-mpu.html)

### S3 비용 최적화
- [S3 비용 최적화 모범 사례](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-costs.html)
- [S3 요금 모델](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-s3-charges-you.html)
- [S3 Storage Lens](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens.html)
- [S3 비용 모니터링](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudwatch-monitoring.html)

### 자동화 및 모니터링
- [S3 이벤트 알림](https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html)
- [CloudWatch 메트릭](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudwatch-monitoring.html)
- [AWS Config를 통한 S3 모니터링](https://docs.aws.amazon.com/config/latest/developerguide/s3-bucket-lifecycle-configuration-enabled.html)
- [Lambda를 통한 자동화](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)

### 비용 관리 도구
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html)
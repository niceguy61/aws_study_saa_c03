# Day 2-1: S3 스토리지 클래스 최적화

## 🎯 학습 목표
- S3 스토리지 클래스별 특징과 비용 구조 완전 이해
- 액세스 패턴에 따른 최적 스토리지 클래스 선택 능력 습득
- S3 Intelligent Tiering의 동작 원리와 비용 효과 분석
- 실제 시나리오에서의 스토리지 비용 최적화 전략 수립

## 📚 S3 스토리지 클래스 완전 정복

### 1. S3 스토리지 클래스 개요
> **비유**: 옷장 정리 - 자주 입는 옷은 앞쪽에, 계절옷은 뒤쪽에, 추억의 옷은 다락방에

#### 스토리지 클래스 분류 기준

```mermaid
graph TB
    A[스토리지 클래스 선택] --> B[액세스 빈도]
    A --> C[검색 시간]
    A --> D[내구성]
    A --> E[비용]
    
    B --> B1[빈번: Standard]
    B --> B2[가끔: Standard-IA]
    B --> B3[드물게: Glacier]
    
    C --> C1[즉시: Standard/IA]
    C --> C2[분 단위: Glacier IR]
    C --> C3[시간 단위: Glacier/Deep Archive]
    
    style B1 fill:#e8f5e8
    style B2 fill:#fff3e0
    style B3 fill:#e3f2fd
```

- **액세스 빈도**: 얼마나 자주 접근하는가?
- **검색 시간**: 얼마나 빨리 데이터를 가져와야 하는가?
- **내구성**: 데이터 손실 위험을 얼마나 허용할 수 있는가?
- **비용**: 저장 비용과 검색 비용의 균형점은?

### 2. 자주 액세스하는 데이터용 클래스

#### S3 Standard
```
특징:
- 가장 높은 성능과 가용성
- 밀리초 단위 첫 바이트 지연 시간
- 99.999999999% (11 9's) 내구성
- 99.99% 가용성 SLA

비용 구조 (us-east-1 기준):
- 저장: $0.023/GB/월
- 요청: PUT/COPY/POST/LIST $0.0005/1,000개
- 요청: GET/SELECT $0.0004/1,000개
- 데이터 전송: 아웃바운드 $0.09/GB (첫 1GB 무료)

적합한 사용 사례:
- 웹사이트 콘텐츠
- 모바일 앱 데이터
- 게임 애플리케이션
- 빅데이터 분석
```

#### S3 Reduced Redundancy Storage (RRS) - 더 이상 권장하지 않음
```
특징:
- 99.99% 내구성 (Standard보다 낮음)
- 비용 절감을 위해 중복성 감소
- 현재 새로운 사용 권장하지 않음

이유:
- Standard-IA가 더 저렴하면서 높은 내구성 제공
- AWS에서 공식적으로 사용 중단 권장
```

### 3. 가끔 액세스하는 데이터용 클래스

#### S3 Standard-Infrequent Access (Standard-IA)
```
특징:
- Standard와 동일한 성능
- 99.999999999% 내구성
- 99.9% 가용성 SLA
- 최소 저장 기간: 30일
- 최소 객체 크기: 128KB

비용 구조:
- 저장: $0.0125/GB/월 (Standard의 54%)
- 요청: PUT/COPY/POST/LIST $0.001/1,000개
- 요청: GET/SELECT $0.001/1,000개
- 검색: $0.01/GB
- 최소 저장 요금: 30일분 적용

적합한 사용 사례:
- 백업 데이터
- 재해 복구 파일
- 장기 저장되지만 가끔 접근하는 데이터
```

#### S3 One Zone-Infrequent Access (One Zone-IA)
```
특징:
- 단일 가용 영역에만 저장
- 99.999999999% 내구성 (단일 AZ 내)
- 99.5% 가용성 SLA
- Standard-IA보다 20% 저렴

비용 구조:
- 저장: $0.01/GB/월 (Standard의 43%)
- 요청 및 검색 비용은 Standard-IA와 동일
- AZ 파괴 시 데이터 손실 위험

적합한 사용 사례:
- 재생성 가능한 데이터
- 온프레미스 데이터의 보조 백업
- 크로스 리전 복제의 대상
```

### 4. 아카이브용 스토리지 클래스

#### S3 Glacier Instant Retrieval
```
특징:
- 밀리초 검색 (Standard와 동일)
- 분기별 1회 정도 액세스하는 데이터용
- 최소 저장 기간: 90일
- 99.999999999% 내구성

비용 구조:
- 저장: $0.004/GB/월 (Standard의 17%)
- 요청: PUT/COPY/POST/LIST $0.02/1,000개
- 요청: GET/SELECT $0.001/1,000개
- 검색: $0.03/GB

적합한 사용 사례:
- 의료 이미지
- 뉴스 미디어 자산
- 사용자 생성 콘텐츠 아카이브
```

#### S3 Glacier Flexible Retrieval (구 S3 Glacier)
```
특징:
- 1분~12시간 검색 시간
- 연 1-2회 액세스하는 데이터용
- 최소 저장 기간: 90일

비용 구조:
- 저장: $0.0036/GB/월 (Standard의 16%)
- 요청: PUT/COPY/POST/LIST $0.03/1,000개
- 검색 옵션별 비용:
  * Expedited (1-5분): $0.03/GB + $0.01/요청
  * Standard (3-5시간): $0.01/GB + $0.05/1,000요청
  * Bulk (5-12시간): $0.0025/GB + $0.025/1,000요청

적합한 사용 사례:
- 백업 및 아카이브
- 재해 복구
- 규정 준수 아카이브
```

#### S3 Glacier Deep Archive
```
특징:
- 12시간 이상 검색 시간
- 연 1회 미만 액세스
- 최소 저장 기간: 180일
- 가장 저렴한 스토리지

비용 구조:
- 저장: $0.00099/GB/월 (Standard의 4%)
- 요청: PUT/COPY/POST/LIST $0.05/1,000개
- 검색 옵션:
  * Standard (12시간): $0.02/GB + $0.10/1,000요청
  * Bulk (48시간): $0.0025/GB + $0.025/1,000요청

적합한 사용 사례:
- 장기 보존 아카이브
- 디지털 미디어 보존
- 금융 및 의료 기록
- 규제 아카이브
```

## 🤖 S3 Intelligent Tiering 심화

### 1. Intelligent Tiering 동작 원리
> **비유**: 스마트 옷장 - AI가 착용 패턴을 분석해서 자동으로 옷을 재배치

#### 자동 티어링 프로세스
```
모니터링 기간: 30일
분석 주기: 매일
이동 기준: 연속 30일 미접근 시 다음 티어로 이동

티어 구조:
1. Frequent Access (0-30일)
2. Infrequent Access (30-90일)  
3. Archive Instant Access (90-270일)
4. Archive Access (270일-2년)
5. Deep Archive Access (2년+)
```

#### 비용 구조
```
모니터링 및 자동화 요금:
- 객체당 $0.0025/월 (1,000개 이상 객체)
- 128KB 미만 객체는 모니터링 대상 제외

저장 비용:
- Frequent Access: Standard와 동일
- Infrequent Access: Standard-IA와 동일
- Archive 티어들: 해당 Glacier 클래스와 동일

검색 비용:
- Frequent/Infrequent: 무료
- Archive 티어: 해당 Glacier 검색 비용
```

### 2. Intelligent Tiering 비용 효과 분석

#### 시나리오 분석 도구
```python
def analyze_intelligent_tiering_savings(data_size_gb, access_pattern):
    """
    Intelligent Tiering 비용 효과 분석
    
    Args:
        data_size_gb: 데이터 크기 (GB)
        access_pattern: 액세스 패턴 딕셔너리
    """
    
    # 월별 비용 계산
    monthly_costs = {}
    
    # Standard 스토리지 비용
    standard_cost = data_size_gb * 0.023
    monthly_costs['Standard'] = standard_cost
    
    # Intelligent Tiering 비용
    monitoring_cost = (data_size_gb * 1024 / 1000) * 0.0025  # 1000개당 $0.0025
    
    # 액세스 패턴에 따른 티어 분포 계산
    frequent_ratio = access_pattern.get('frequent', 0.3)
    infrequent_ratio = access_pattern.get('infrequent', 0.4)
    archive_instant_ratio = access_pattern.get('archive_instant', 0.2)
    archive_ratio = access_pattern.get('archive', 0.1)
    
    storage_cost = (
        data_size_gb * frequent_ratio * 0.023 +      # Frequent
        data_size_gb * infrequent_ratio * 0.0125 +   # Infrequent
        data_size_gb * archive_instant_ratio * 0.004 + # Archive Instant
        data_size_gb * archive_ratio * 0.0036       # Archive
    )
    
    intelligent_tiering_cost = monitoring_cost + storage_cost
    monthly_costs['Intelligent_Tiering'] = intelligent_tiering_cost
    
    # 절약액 계산
    savings = standard_cost - intelligent_tiering_cost
    savings_percentage = (savings / standard_cost) * 100
    
    return {
        'costs': monthly_costs,
        'savings': savings,
        'savings_percentage': savings_percentage
    }

# 사용 예시
access_pattern = {
    'frequent': 0.2,      # 20% 자주 액세스
    'infrequent': 0.3,    # 30% 가끔 액세스
    'archive_instant': 0.3, # 30% 분기별 액세스
    'archive': 0.2        # 20% 연간 액세스
}

result = analyze_intelligent_tiering_savings(1000, access_pattern)
print(f"월간 절약액: ${result['savings']:.2f}")
print(f"절약률: {result['savings_percentage']:.1f}%")
```

## 🏗️ 실습: 스토리지 클래스 최적화 전략

### 실습 1: 액세스 패턴 분석

#### CloudTrail을 활용한 S3 액세스 패턴 분석
```python
import boto3
import json
from datetime import datetime, timedelta
from collections import defaultdict

def analyze_s3_access_patterns(bucket_name, days=90):
    """
    S3 버킷의 액세스 패턴 분석
    """
    cloudtrail = boto3.client('cloudtrail')
    s3 = boto3.client('s3')
    
    # CloudTrail에서 S3 이벤트 조회
    end_time = datetime.utcnow()
    start_time = end_time - timedelta(days=days)
    
    # S3 액세스 이벤트 수집
    events = cloudtrail.lookup_events(
        LookupAttributes=[
            {
                'AttributeKey': 'ResourceName',
                'AttributeValue': bucket_name
            }
        ],
        StartTime=start_time,
        EndTime=end_time
    )
    
    # 객체별 액세스 패턴 분석
    object_access = defaultdict(list)
    
    for event in events['Events']:
        if event['EventName'] in ['GetObject', 'HeadObject']:
            # CloudTrail 이벤트에서 객체 키 추출
            try:
                resources = event.get('Resources', [])
                for resource in resources:
                    if resource['ResourceType'] == 'AWS::S3::Object':
                        object_key = resource['ResourceName'].split('/')[-1]
                        object_access[object_key].append(event['EventTime'])
            except:
                continue
    
    # 액세스 패턴 분류
    access_patterns = {
        'frequent': [],      # 주 1회 이상
        'infrequent': [],    # 월 1회 이상, 주 1회 미만
        'archive': [],       # 분기 1회 이상, 월 1회 미만
        'deep_archive': []   # 분기 1회 미만
    }
    
    for obj_key, access_times in object_access.items():
        access_count = len(access_times)
        days_span = (max(access_times) - min(access_times)).days if len(access_times) > 1 else days
        
        if days_span == 0:
            access_frequency = access_count
        else:
            access_frequency = access_count / (days_span / 7)  # 주당 액세스 횟수
        
        if access_frequency >= 1:
            access_patterns['frequent'].append(obj_key)
        elif access_frequency >= 0.25:  # 월 1회 이상
            access_patterns['infrequent'].append(obj_key)
        elif access_frequency >= 0.083:  # 분기 1회 이상
            access_patterns['archive'].append(obj_key)
        else:
            access_patterns['deep_archive'].append(obj_key)
    
    # 결과 출력
    total_objects = sum(len(objects) for objects in access_patterns.values())
    
    print(f"=== {bucket_name} 액세스 패턴 분석 ===")
    for pattern, objects in access_patterns.items():
        percentage = (len(objects) / total_objects * 100) if total_objects > 0 else 0
        print(f"{pattern}: {len(objects)}개 ({percentage:.1f}%)")
    
    return access_patterns

# 사용 예시
patterns = analyze_s3_access_patterns('my-data-bucket')
```

#### 스토리지 클래스 권장사항 생성
```python
def recommend_storage_classes(access_patterns, object_sizes):
    """
    액세스 패턴에 따른 스토리지 클래스 권장사항
    """
    recommendations = {}
    
    storage_class_mapping = {
        'frequent': 'STANDARD',
        'infrequent': 'STANDARD_IA',
        'archive': 'GLACIER_IR',  # Glacier Instant Retrieval
        'deep_archive': 'DEEP_ARCHIVE'
    }
    
    for pattern, objects in access_patterns.items():
        recommended_class = storage_class_mapping[pattern]
        
        for obj in objects:
            obj_size = object_sizes.get(obj, 0)
            
            # 크기 기반 조정
            if recommended_class in ['STANDARD_IA', 'GLACIER_IR'] and obj_size < 128 * 1024:  # 128KB
                recommended_class = 'STANDARD'  # 작은 파일은 Standard 유지
            
            recommendations[obj] = {
                'current_class': 'STANDARD',  # 가정
                'recommended_class': recommended_class,
                'reason': f'Access pattern: {pattern}, Size: {obj_size/1024/1024:.2f}MB'
            }
    
    return recommendations

# 객체 크기 정보 수집
def get_object_sizes(bucket_name):
    s3 = boto3.client('s3')
    object_sizes = {}
    
    paginator = s3.get_paginator('list_objects_v2')
    
    for page in paginator.paginate(Bucket=bucket_name):
        if 'Contents' in page:
            for obj in page['Contents']:
                object_sizes[obj['Key']] = obj['Size']
    
    return object_sizes

# 전체 분석 실행
object_sizes = get_object_sizes('my-data-bucket')
recommendations = recommend_storage_classes(patterns, object_sizes)
```

### 실습 2: 비용 시뮬레이션

#### 스토리지 클래스별 비용 비교 도구
```python
class S3CostCalculator:
    def __init__(self):
        # us-east-1 기준 요금 (2023년)
        self.storage_costs = {
            'STANDARD': 0.023,
            'STANDARD_IA': 0.0125,
            'ONEZONE_IA': 0.01,
            'GLACIER_IR': 0.004,
            'GLACIER': 0.0036,
            'DEEP_ARCHIVE': 0.00099
        }
        
        self.request_costs = {
            'STANDARD': {'PUT': 0.0005, 'GET': 0.0004},
            'STANDARD_IA': {'PUT': 0.001, 'GET': 0.001},
            'ONEZONE_IA': {'PUT': 0.001, 'GET': 0.001},
            'GLACIER_IR': {'PUT': 0.02, 'GET': 0.001},
            'GLACIER': {'PUT': 0.03, 'GET': 0.0004},
            'DEEP_ARCHIVE': {'PUT': 0.05, 'GET': 0.0004}
        }
        
        self.retrieval_costs = {
            'STANDARD_IA': 0.01,
            'ONEZONE_IA': 0.01,
            'GLACIER_IR': 0.03,
            'GLACIER': {'expedited': 0.03, 'standard': 0.01, 'bulk': 0.0025},
            'DEEP_ARCHIVE': {'standard': 0.02, 'bulk': 0.0025}
        }
    
    def calculate_monthly_cost(self, storage_class, data_size_gb, monthly_requests, retrieval_gb=0):
        """
        월간 스토리지 비용 계산
        """
        # 저장 비용
        storage_cost = data_size_gb * self.storage_costs[storage_class]
        
        # 요청 비용 (PUT과 GET을 50:50으로 가정)
        put_requests = monthly_requests * 0.5
        get_requests = monthly_requests * 0.5
        
        request_cost = (
            (put_requests / 1000) * self.request_costs[storage_class]['PUT'] +
            (get_requests / 1000) * self.request_costs[storage_class]['GET']
        )
        
        # 검색 비용
        retrieval_cost = 0
        if storage_class in self.retrieval_costs and retrieval_gb > 0:
            if isinstance(self.retrieval_costs[storage_class], dict):
                # Glacier의 경우 standard 검색 비용 사용
                retrieval_cost = retrieval_gb * self.retrieval_costs[storage_class]['standard']
            else:
                retrieval_cost = retrieval_gb * self.retrieval_costs[storage_class]
        
        total_cost = storage_cost + request_cost + retrieval_cost
        
        return {
            'storage_cost': storage_cost,
            'request_cost': request_cost,
            'retrieval_cost': retrieval_cost,
            'total_cost': total_cost
        }
    
    def compare_storage_classes(self, data_size_gb, monthly_requests, retrieval_gb=0):
        """
        모든 스토리지 클래스 비용 비교
        """
        results = {}
        
        for storage_class in self.storage_costs.keys():
            cost_breakdown = self.calculate_monthly_cost(
                storage_class, data_size_gb, monthly_requests, retrieval_gb
            )
            results[storage_class] = cost_breakdown
        
        # 가장 저렴한 옵션 찾기
        cheapest = min(results.items(), key=lambda x: x[1]['total_cost'])
        
        print("=== S3 스토리지 클래스 비용 비교 ===")
        print(f"데이터 크기: {data_size_gb}GB")
        print(f"월간 요청: {monthly_requests:,}회")
        print(f"월간 검색: {retrieval_gb}GB")
        print()
        
        for storage_class, costs in sorted(results.items(), key=lambda x: x[1]['total_cost']):
            print(f"{storage_class}:")
            print(f"  저장: ${costs['storage_cost']:.2f}")
            print(f"  요청: ${costs['request_cost']:.2f}")
            print(f"  검색: ${costs['retrieval_cost']:.2f}")
            print(f"  총합: ${costs['total_cost']:.2f}")
            print()
        
        print(f"최적 선택: {cheapest[0]} (${cheapest[1]['total_cost']:.2f})")
        
        return results

# 사용 예시
calculator = S3CostCalculator()

# 시나리오 1: 백업 데이터 (1TB, 월 100회 요청, 10GB 검색)
print("시나리오 1: 백업 데이터")
results1 = calculator.compare_storage_classes(1000, 100, 10)

print("\n" + "="*50 + "\n")

# 시나리오 2: 웹사이트 자산 (100GB, 월 10만회 요청, 50GB 검색)
print("시나리오 2: 웹사이트 자산")
results2 = calculator.compare_storage_classes(100, 100000, 50)
```

## 📊 실제 사례 기반 최적화 전략

### 1. 미디어 회사 사례
```
현황:
- 총 데이터: 500TB
- 신규 콘텐츠: 월 10TB 업로드
- 액세스 패턴: 신규 30일(빈번) → 1년(가끔) → 장기보관

최적화 전략:
1. 신규 콘텐츠: Standard (30일)
2. 1년 미만: Standard-IA
3. 1년 이상: Glacier Flexible Retrieval
4. 5년 이상: Glacier Deep Archive

비용 효과:
- 기존 Standard 전체: $11,500/월
- 최적화 후: $3,200/월
- 절약액: $8,300/월 (72% 절약)
```

### 2. 금융 회사 사례
```
현황:
- 규제 데이터: 7년 보관 의무
- 총 데이터: 200TB
- 액세스: 첫 1년 가끔, 이후 거의 없음

최적화 전략:
1. 첫 1년: Standard-IA
2. 1-3년: Glacier Instant Retrieval
3. 3년 이상: Glacier Deep Archive

비용 효과:
- 기존 Standard 전체: $4,600/월
- 최적화 후: $800/월
- 절약액: $3,800/월 (83% 절약)
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **액세스 패턴별 최적 클래스**: "분기별 1회 액세스하는 데이터"
2. **비용 최적화**: "가장 비용 효율적인 스토리지 전략"
3. **검색 시간 요구사항**: "즉시 검색이 필요한 아카이브"
4. **최소 저장 기간**: "30일 미만 저장 후 삭제하는 데이터"

### 핵심 암기 사항
```
스토리지 클래스별 특징:
- Standard: 밀리초 검색, 가장 비쌈
- Standard-IA: 밀리초 검색, 30일 최소 저장
- One Zone-IA: 단일 AZ, Standard-IA보다 20% 저렴
- Glacier IR: 밀리초 검색, 90일 최소 저장
- Glacier Flexible: 1분-12시간 검색, 90일 최소 저장
- Deep Archive: 12시간 검색, 180일 최소 저장

Intelligent Tiering:
- 객체당 $0.0025/월 모니터링 비용
- 128KB 이상 객체만 모니터링
- 30일 주기로 자동 티어 이동
```

### 함정 문제 주의사항
- **최소 저장 기간**: 조기 삭제 시 전체 기간 요금 부과
- **최소 객체 크기**: IA 클래스는 128KB 미만도 128KB로 과금
- **검색 비용**: 아카이브 클래스는 별도 검색 비용 발생
- **One Zone-IA**: AZ 장애 시 데이터 손실 위험

## 💡 실무 팁

### 스토리지 클래스 선택 가이드
1. **액세스 빈도 분석**: CloudTrail 로그 활용
2. **비용 시뮬레이션**: 실제 사용 패턴으로 계산
3. **단계적 적용**: 중요하지 않은 데이터부터 시작
4. **정기적 리뷰**: 분기별 액세스 패턴 재분석

### 자동화 전략
1. **수명 주기 정책**: 자동 티어 이동 설정
2. **Intelligent Tiering**: 예측 불가능한 패턴에 활용
3. **모니터링**: CloudWatch 메트릭으로 비용 추적
4. **알림**: 비정상적 비용 증가 시 즉시 알림

---

## 📝 퀴즈

### 문제 1
분기별로 1회 정도 액세스하며 즉시 검색이 필요한 데이터에 가장 적합한 스토리지 클래스는?

A) Standard-IA
B) Glacier Instant Retrieval
C) Glacier Flexible Retrieval
D) Deep Archive

**정답: B) Glacier Instant Retrieval**
**해설**: 분기별 액세스 패턴이면서 즉시 검색이 필요한 경우 Glacier IR이 최적입니다.

### 문제 2
S3 Intelligent Tiering의 모니터링 비용은?

A) 객체당 $0.001/월
B) 객체당 $0.0025/월
C) GB당 $0.0025/월
D) 무료

**정답: B) 객체당 $0.0025/월**
**해설**: 1,000개 이상의 객체에 대해 객체당 $0.0025/월의 모니터링 비용이 발생합니다.

### 문제 3
Standard-IA의 최소 저장 기간은?

A) 7일
B) 30일
C) 90일
D) 180일

**정답: B) 30일**
**해설**: Standard-IA는 30일 최소 저장 기간이 있으며, 조기 삭제 시에도 30일분 요금이 부과됩니다.

---

## 🔗 AWS 공식 문서 참고 자료

### Amazon S3 스토리지 클래스 공식 가이드
- [S3 스토리지 클래스 개요](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [S3 Standard](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html#sc-standard)
- [S3 Standard-IA](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html#sc-standard-ia)
- [S3 One Zone-IA](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html#sc-onezone-ia)
- [S3 Glacier Instant Retrieval](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html#sc-glacier-instant-retrieval)
- [S3 Glacier Flexible Retrieval](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html#sc-glacier)
- [S3 Glacier Deep Archive](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html#sc-glacier-deep-archive)

### S3 Intelligent Tiering 공식 가이드
- [Intelligent Tiering 개요](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering.html)
- [Intelligent Tiering 설정](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-managing.html)
- [Intelligent Tiering 모니터링](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-cloudwatch-metrics.html)
- [Intelligent Tiering 비용](https://aws.amazon.com/s3/storage-classes/intelligent-tiering/)

### S3 비용 최적화
- [S3 비용 최적화 모범 사례](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-costs.html)
- [S3 요금 모델](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-s3-charges-you.html)
- [S3 요금 계산기](https://aws.amazon.com/s3/pricing/)
- [S3 비용 모니터링](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudwatch-monitoring.html)

### S3 액세스 패턴 분석
- [CloudTrail을 통한 S3 액세스 로깅](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging.html)
- [S3 액세스 로깅](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html)
- [S3 Storage Lens](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens.html)
- [S3 사용률 보고서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/configure-inventory.html)

### 비용 관리 도구
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html)
- [Cost Optimization Hub](https://docs.aws.amazon.com/cost-optimization-hub/latest/userguide/what-is-cost-optimization-hub.html)
# Day 1-5: 서버리스 비용 모델

## 🎯 학습 목표
- 서버리스 아키텍처의 비용 구조 완전 이해
- Lambda vs EC2 비용 비교 및 Break-even Point 계산
- 서버리스 서비스별 비용 최적화 전략 습득
- 실제 워크로드에서의 서버리스 비용 효율성 분석

## 📚 서버리스 비용 모델 개념

### 1. 서버리스 비용의 특징
> **비유**: 택시 vs 자가용 - 사용한 만큼만 지불 vs 고정 비용

#### 서버리스 비용 원칙
- **Pay-per-Use**: 실제 사용량에 따른 과금
- **No Idle Cost**: 유휴 시간 비용 없음
- **자동 확장**: 수요에 따른 자동 리소스 조정
- **관리 비용 제로**: 서버 관리 불필요

#### 전통적 서버 vs 서버리스 비용 비교

```mermaid
graph TB
    subgraph "전통적 서버 (EC2)"
        A1[고정 비용] --> B1[24/7 운영]
        A1 --> C1[관리 비용]
        A1 --> D1[과도 프로비저닝]
        E1[평균 사용률: 15-20%]
    end
    
    subgraph "서버리스 (Lambda)"
        A2[변동 비용] --> B2[실행 시간만]
        A2 --> C2[관리 비용 제로]
        A2 --> D2[자동 확장]
        E2[사용률: 100%]
    end
    
    F[비용 효율성] --> G{사용 패턴}
    G -->|지속적 사용| A1
    G -->|간헐적 사용| A2
    
    style A1 fill:#ffcdd2
    style A2 fill:#c8e6c9
```

```
전통적 서버 (EC2):
- 고정 비용: 24/7 인스턴스 운영
- 관리 비용: 패치, 모니터링, 백업
- 과도 프로비저닝: 피크 대비 리소스 준비
- 최소 사용률: 평균 15-20%

서버리스 (Lambda):
- 변동 비용: 실행 시간만 과금
- 관리 비용: 제로 (AWS 관리)
- 자동 확장: 필요한 만큼만 실행
- 사용률: 100% (실행 중일 때만)
```

### 2. AWS Lambda 비용 구조

#### 요청 기반 과금
```
요청 수 과금:
- 첫 100만 요청: 무료
- 이후 100만 요청당: $0.20
- 월 1억 요청 시: $19.80
```

#### 실행 시간 기반 과금 (GB-초)
```
메모리 할당별 비용 (ms당):
- 128MB: $0.0000000021
- 512MB: $0.0000000083  
- 1024MB: $0.0000000167
- 3008MB: $0.0000000500

계산 공식:
비용 = (메모리 GB × 실행 시간 초) × GB-초당 요금
```

#### 실제 비용 계산 예시
```python
def calculate_lambda_cost(memory_mb, execution_time_ms, monthly_invocations):
    # 메모리를 GB로 변환
    memory_gb = memory_mb / 1024
    
    # 실행 시간을 초로 변환
    execution_time_s = execution_time_ms / 1000
    
    # GB-초 계산
    gb_seconds = memory_gb * execution_time_s * monthly_invocations
    
    # 요청 비용 (첫 100만 요청 무료)
    if monthly_invocations <= 1000000:
        request_cost = 0
    else:
        request_cost = (monthly_invocations - 1000000) * 0.0000002
    
    # 실행 시간 비용 (첫 40만 GB-초 무료)
    if gb_seconds <= 400000:
        compute_cost = 0
    else:
        compute_cost = (gb_seconds - 400000) * 0.0000166667
    
    total_cost = request_cost + compute_cost
    
    return {
        'request_cost': request_cost,
        'compute_cost': compute_cost,
        'total_cost': total_cost,
        'gb_seconds': gb_seconds
    }

# 예시: 512MB, 200ms 실행, 월 500만 요청
result = calculate_lambda_cost(512, 200, 5000000)
print(f"월 총 비용: ${result['total_cost']:.2f}")
```

## 🔄 Lambda vs EC2 비용 비교

### 1. Break-even Point 분석

#### 시나리오 1: 웹 API 서버
```python
def compare_lambda_vs_ec2_api():
    # Lambda 비용 (512MB, 100ms 평균 실행)
    lambda_memory_mb = 512
    lambda_execution_ms = 100
    monthly_requests = 1000000
    
    lambda_cost = calculate_lambda_cost(lambda_memory_mb, lambda_execution_ms, monthly_requests)
    
    # EC2 비용 (t3.small, 24/7 운영)
    ec2_hourly_cost = 0.0208  # t3.small 시간당 비용
    ec2_monthly_cost = ec2_hourly_cost * 24 * 30
    
    # 로드밸런서 비용 추가
    alb_monthly_cost = 16.20  # ALB 기본 비용
    
    ec2_total_cost = ec2_monthly_cost + alb_monthly_cost
    
    print("=== 웹 API 서버 비용 비교 ===")
    print(f"Lambda 비용: ${lambda_cost['total_cost']:.2f}")
    print(f"EC2 + ALB 비용: ${ec2_total_cost:.2f}")
    
    if lambda_cost['total_cost'] < ec2_total_cost:
        savings = ec2_total_cost - lambda_cost['total_cost']
        print(f"Lambda가 ${savings:.2f} 저렴 ({savings/ec2_total_cost*100:.1f}% 절약)")
    else:
        additional_cost = lambda_cost['total_cost'] - ec2_total_cost
        print(f"EC2가 ${additional_cost:.2f} 저렴")
    
    return lambda_cost['total_cost'], ec2_total_cost

# 실행
lambda_cost, ec2_cost = compare_lambda_vs_ec2_api()
```

#### 시나리오 2: 배치 처리 작업
```python
def compare_batch_processing():
    # Lambda 배치 처리 (1GB 메모리, 5분 실행, 일 1회)
    lambda_memory_mb = 1024
    lambda_execution_ms = 300000  # 5분
    monthly_invocations = 30  # 일 1회
    
    lambda_cost = calculate_lambda_cost(lambda_memory_mb, lambda_execution_ms, monthly_invocations)
    
    # EC2 배치 처리 (c5.large, 일 5분 사용하지만 24/7 대기)
    ec2_hourly_cost = 0.085  # c5.large
    ec2_monthly_cost = ec2_hourly_cost * 24 * 30
    
    print("=== 배치 처리 비용 비교 ===")
    print(f"Lambda 비용: ${lambda_cost['total_cost']:.2f}")
    print(f"EC2 비용: ${ec2_monthly_cost:.2f}")
    
    savings = ec2_monthly_cost - lambda_cost['total_cost']
    print(f"Lambda가 ${savings:.2f} 저렴 ({savings/ec2_monthly_cost*100:.1f}% 절약)")
    
    return lambda_cost['total_cost'], ec2_monthly_cost

# 실행
lambda_batch_cost, ec2_batch_cost = compare_batch_processing()
```

### 2. 사용 패턴별 Break-even Point

#### 지속적 사용 vs 간헐적 사용
```python
def find_breakeven_point():
    # t3.small EC2 월 비용
    ec2_monthly_cost = 0.0208 * 24 * 30  # $14.98
    
    # Lambda 설정 (512MB, 100ms)
    memory_gb = 0.5
    execution_time_s = 0.1
    gb_second_cost = 0.0000166667
    request_cost = 0.0000002
    
    # Break-even Point 계산
    # EC2 비용 = Lambda 비용
    # 14.98 = (요청수 × 0.0000002) + (요청수 × 0.5 × 0.1 × 0.0000166667)
    
    monthly_requests_breakeven = ec2_monthly_cost / (request_cost + (memory_gb * execution_time_s * gb_second_cost))
    
    print(f"Break-even Point: {monthly_requests_breakeven:,.0f} 요청/월")
    print(f"일평균: {monthly_requests_breakeven/30:,.0f} 요청/일")
    print(f"시간평균: {monthly_requests_breakeven/30/24:,.0f} 요청/시간")
    
    return monthly_requests_breakeven

breakeven = find_breakeven_point()
```

## 🏗️ 서버리스 서비스별 비용 최적화

### 1. AWS Lambda 최적화

#### 메모리 할당 최적화
```python
def optimize_lambda_memory():
    # 다양한 메모리 설정에서의 비용 비교
    memory_options = [128, 256, 512, 1024, 1536, 3008]
    execution_times = [1000, 800, 400, 200, 150, 100]  # 메모리 증가 시 실행 시간 감소
    monthly_invocations = 1000000
    
    results = []
    
    for i, memory in enumerate(memory_options):
        cost = calculate_lambda_cost(memory, execution_times[i], monthly_invocations)
        results.append({
            'memory': memory,
            'execution_time': execution_times[i],
            'cost': cost['total_cost']
        })
    
    # 최적 메모리 설정 찾기
    optimal = min(results, key=lambda x: x['cost'])
    
    print("=== Lambda 메모리 최적화 ===")
    for result in results:
        print(f"{result['memory']}MB: ${result['cost']:.2f} ({result['execution_time']}ms)")
    
    print(f"\n최적 설정: {optimal['memory']}MB (${optimal['cost']:.2f})")
    
    return optimal

optimal_config = optimize_lambda_memory()
```

#### Provisioned Concurrency 비용 분석
```python
def analyze_provisioned_concurrency():
    # 일반 Lambda vs Provisioned Concurrency 비용 비교
    
    # 설정
    memory_gb = 0.5
    avg_execution_time_s = 0.1
    monthly_invocations = 5000000
    
    # Cold start로 인한 추가 실행 시간 (10% 요청이 cold start)
    cold_start_penalty_s = 2.0
    cold_start_percentage = 0.1
    
    # 일반 Lambda 비용
    normal_gb_seconds = memory_gb * (avg_execution_time_s + (cold_start_penalty_s * cold_start_percentage)) * monthly_invocations
    normal_cost = (normal_gb_seconds * 0.0000166667) + (monthly_invocations * 0.0000002)
    
    # Provisioned Concurrency 비용
    provisioned_instances = 10
    provisioned_cost_per_hour = provisioned_instances * memory_gb * 0.0000097222  # GB-시간당 비용
    provisioned_monthly_cost = provisioned_cost_per_hour * 24 * 30
    
    # Provisioned에서는 cold start 없음
    provisioned_gb_seconds = memory_gb * avg_execution_time_s * monthly_invocations
    provisioned_execution_cost = (provisioned_gb_seconds * 0.0000166667) + (monthly_invocations * 0.0000002)
    
    total_provisioned_cost = provisioned_monthly_cost + provisioned_execution_cost
    
    print("=== Provisioned Concurrency 비용 분석 ===")
    print(f"일반 Lambda: ${normal_cost:.2f}")
    print(f"Provisioned Concurrency: ${total_provisioned_cost:.2f}")
    
    if total_provisioned_cost < normal_cost:
        savings = normal_cost - total_provisioned_cost
        print(f"Provisioned가 ${savings:.2f} 저렴")
    else:
        additional_cost = total_provisioned_cost - normal_cost
        print(f"일반 Lambda가 ${additional_cost:.2f} 저렴")
    
    return normal_cost, total_provisioned_cost

normal_cost, provisioned_cost = analyze_provisioned_concurrency()
```

### 2. API Gateway 비용 최적화

#### REST API vs HTTP API 비용 비교
```python
def compare_api_gateway_types():
    monthly_requests = 10000000  # 1천만 요청
    
    # REST API 비용
    rest_api_cost_per_million = 3.50
    rest_api_cost = (monthly_requests / 1000000) * rest_api_cost_per_million
    
    # HTTP API 비용 (더 저렴)
    http_api_cost_per_million = 1.00
    http_api_cost = (monthly_requests / 1000000) * http_api_cost_per_million
    
    # 캐싱 비용 (REST API만 지원)
    caching_cost = 0.02 * 24 * 30  # 0.5GB 캐시
    
    print("=== API Gateway 비용 비교 ===")
    print(f"REST API: ${rest_api_cost:.2f}")
    print(f"HTTP API: ${http_api_cost:.2f}")
    print(f"REST API + 캐싱: ${rest_api_cost + caching_cost:.2f}")
    
    savings = rest_api_cost - http_api_cost
    print(f"HTTP API 절약액: ${savings:.2f} ({savings/rest_api_cost*100:.1f}%)")
    
    return rest_api_cost, http_api_cost

rest_cost, http_cost = compare_api_gateway_types()
```

### 3. DynamoDB 비용 최적화

#### On-Demand vs Provisioned 비용 비교
```python
def compare_dynamodb_pricing():
    # 사용 패턴
    monthly_read_requests = 50000000  # 5천만 읽기
    monthly_write_requests = 10000000  # 1천만 쓰기
    
    # On-Demand 비용
    read_cost_per_million = 0.25
    write_cost_per_million = 1.25
    
    ondemand_cost = (monthly_read_requests / 1000000 * read_cost_per_million) + \
                   (monthly_write_requests / 1000000 * write_cost_per_million)
    
    # Provisioned 비용 (평균 사용량 기준)
    avg_read_capacity = monthly_read_requests / (30 * 24 * 3600)  # RCU
    avg_write_capacity = monthly_write_requests / (30 * 24 * 3600)  # WCU
    
    provisioned_cost = (avg_read_capacity * 0.00013 * 24 * 30) + \
                      (avg_write_capacity * 0.00065 * 24 * 30)
    
    print("=== DynamoDB 비용 비교 ===")
    print(f"On-Demand: ${ondemand_cost:.2f}")
    print(f"Provisioned: ${provisioned_cost:.2f}")
    
    if provisioned_cost < ondemand_cost:
        savings = ondemand_cost - provisioned_cost
        print(f"Provisioned가 ${savings:.2f} 저렴 ({savings/ondemand_cost*100:.1f}% 절약)")
    else:
        additional_cost = provisioned_cost - ondemand_cost
        print(f"On-Demand가 ${additional_cost:.2f} 저렴")
    
    return ondemand_cost, provisioned_cost

dynamodb_ondemand, dynamodb_provisioned = compare_dynamodb_pricing()
```

## 🏗️ 실습: 서버리스 비용 분석 도구

### 실습 1: 서버리스 비용 계산기 구현

#### 통합 비용 계산기
```python
class ServerlessCostCalculator:
    def __init__(self):
        self.lambda_request_cost = 0.0000002
        self.lambda_gb_second_cost = 0.0000166667
        self.api_gateway_rest_cost = 3.50  # per million
        self.api_gateway_http_cost = 1.00   # per million
        self.dynamodb_read_cost = 0.25      # per million
        self.dynamodb_write_cost = 1.25     # per million
    
    def calculate_lambda_cost(self, memory_mb, execution_time_ms, monthly_invocations):
        memory_gb = memory_mb / 1024
        execution_time_s = execution_time_ms / 1000
        
        gb_seconds = memory_gb * execution_time_s * monthly_invocations
        
        # 무료 티어 적용
        free_requests = 1000000
        free_gb_seconds = 400000
        
        billable_requests = max(0, monthly_invocations - free_requests)
        billable_gb_seconds = max(0, gb_seconds - free_gb_seconds)
        
        request_cost = billable_requests * self.lambda_request_cost
        compute_cost = billable_gb_seconds * self.lambda_gb_second_cost
        
        return request_cost + compute_cost
    
    def calculate_api_gateway_cost(self, monthly_requests, api_type='REST'):
        cost_per_million = self.api_gateway_rest_cost if api_type == 'REST' else self.api_gateway_http_cost
        return (monthly_requests / 1000000) * cost_per_million
    
    def calculate_dynamodb_cost(self, monthly_reads, monthly_writes, pricing_model='OnDemand'):
        if pricing_model == 'OnDemand':
            read_cost = (monthly_reads / 1000000) * self.dynamodb_read_cost
            write_cost = (monthly_writes / 1000000) * self.dynamodb_write_cost
            return read_cost + write_cost
        else:
            # Provisioned 계산 로직
            pass
    
    def calculate_total_serverless_cost(self, config):
        total_cost = 0
        
        # Lambda 비용
        if 'lambda' in config:
            lambda_config = config['lambda']
            lambda_cost = self.calculate_lambda_cost(
                lambda_config['memory_mb'],
                lambda_config['execution_time_ms'],
                lambda_config['monthly_invocations']
            )
            total_cost += lambda_cost
            print(f"Lambda 비용: ${lambda_cost:.2f}")
        
        # API Gateway 비용
        if 'api_gateway' in config:
            api_config = config['api_gateway']
            api_cost = self.calculate_api_gateway_cost(
                api_config['monthly_requests'],
                api_config['type']
            )
            total_cost += api_cost
            print(f"API Gateway 비용: ${api_cost:.2f}")
        
        # DynamoDB 비용
        if 'dynamodb' in config:
            db_config = config['dynamodb']
            db_cost = self.calculate_dynamodb_cost(
                db_config['monthly_reads'],
                db_config['monthly_writes'],
                db_config['pricing_model']
            )
            total_cost += db_cost
            print(f"DynamoDB 비용: ${db_cost:.2f}")
        
        print(f"총 서버리스 비용: ${total_cost:.2f}")
        return total_cost

# 사용 예시
calculator = ServerlessCostCalculator()

# 웹 애플리케이션 시나리오
web_app_config = {
    'lambda': {
        'memory_mb': 512,
        'execution_time_ms': 150,
        'monthly_invocations': 2000000
    },
    'api_gateway': {
        'monthly_requests': 2000000,
        'type': 'HTTP'
    },
    'dynamodb': {
        'monthly_reads': 5000000,
        'monthly_writes': 1000000,
        'pricing_model': 'OnDemand'
    }
}

total_cost = calculator.calculate_total_serverless_cost(web_app_config)
```

### 실습 2: 실시간 비용 모니터링

#### CloudWatch 커스텀 메트릭으로 비용 추적
```python
import boto3
import json
from datetime import datetime, timedelta

def track_serverless_costs():
    cloudwatch = boto3.client('cloudwatch')
    logs = boto3.client('logs')
    
    # Lambda 실행 통계 수집
    log_group_name = '/aws/lambda/my-function'
    
    # 지난 24시간 로그 분석
    end_time = datetime.utcnow()
    start_time = end_time - timedelta(hours=24)
    
    # CloudWatch Insights 쿼리로 Lambda 실행 통계 수집
    query = """
    fields @timestamp, @duration, @billedDuration, @memorySize
    | filter @type = "REPORT"
    | stats count() as invocations, 
            avg(@billedDuration) as avg_duration,
            sum(@billedDuration) as total_duration
    """
    
    query_response = logs.start_query(
        logGroupName=log_group_name,
        startTime=int(start_time.timestamp()),
        endTime=int(end_time.timestamp()),
        queryString=query
    )
    
    # 쿼리 결과 대기 및 수집
    import time
    time.sleep(10)  # 쿼리 완료 대기
    
    results = logs.get_query_results(queryId=query_response['queryId'])
    
    if results['results']:
        stats = results['results'][0]
        invocations = int(stats[0]['value'])
        total_duration_ms = float(stats[2]['value'])
        
        # 비용 계산
        memory_gb = 0.512  # 512MB
        total_gb_seconds = (memory_gb * total_duration_ms / 1000)
        
        request_cost = invocations * 0.0000002
        compute_cost = total_gb_seconds * 0.0000166667
        total_cost = request_cost + compute_cost
        
        # CloudWatch 커스텀 메트릭으로 전송
        cloudwatch.put_metric_data(
            Namespace='Custom/Serverless',
            MetricData=[
                {
                    'MetricName': 'DailyCost',
                    'Value': total_cost,
                    'Unit': 'None',
                    'Dimensions': [
                        {
                            'Name': 'Service',
                            'Value': 'Lambda'
                        }
                    ]
                },
                {
                    'MetricName': 'DailyInvocations',
                    'Value': invocations,
                    'Unit': 'Count'
                }
            ]
        )
        
        print(f"24시간 Lambda 비용: ${total_cost:.4f}")
        print(f"실행 횟수: {invocations:,}")
        
        return total_cost, invocations
    
    return 0, 0

# 실행
daily_cost, daily_invocations = track_serverless_costs()
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **비용 비교**: Lambda vs EC2 Break-even Point
2. **메모리 최적화**: Lambda 메모리 할당과 비용 관계
3. **API Gateway 선택**: REST API vs HTTP API
4. **DynamoDB 모델**: On-Demand vs Provisioned

### 핵심 암기 사항
- **Lambda 무료 티어**: 월 100만 요청, 40만 GB-초
- **API Gateway HTTP API**: REST API 대비 70% 저렴
- **DynamoDB On-Demand**: 예측 불가능한 워크로드에 적합
- **Provisioned Concurrency**: Cold start 제거, 추가 비용 발생

### 함정 문제 주의사항
- **Lambda 메모리**: 메모리 증가 시 CPU도 비례 증가
- **API Gateway 캐싱**: REST API에서만 지원
- **DynamoDB 읽기**: Eventually consistent가 기본 (저렴)
- **서버리스 != 무료**: 사용량에 따라 EC2보다 비쌀 수 있음

## 💡 실무 팁

### 서버리스 비용 최적화 전략
1. **메모리 프로파일링**: AWS X-Ray로 최적 메모리 찾기
2. **함수 분할**: 큰 함수를 작은 함수로 분할하여 비용 절감
3. **캐싱 활용**: API Gateway 캐싱으로 Lambda 호출 감소
4. **배치 처리**: 여러 요청을 배치로 처리하여 효율성 향상

### 모니터링 및 알림
1. **비용 예산**: AWS Budgets로 서버리스 비용 추적
2. **사용량 알림**: CloudWatch 알림으로 비정상 사용량 감지
3. **정기 리뷰**: 월 단위 비용 분석 및 최적화
4. **태그 전략**: 서비스별, 환경별 태그로 비용 분류

---

## 📝 퀴즈

### 문제 1
월 100만 요청, 평균 실행시간 200ms, 512MB 메모리를 사용하는 Lambda 함수의 월 비용은? (무료 티어 고려)

A) $0
B) $1.67
C) $3.34
D) $5.01

**정답: A) $0**
**해설**: 월 100만 요청은 무료 티어 범위 내이고, GB-초도 무료 티어(40만 GB-초) 내에 포함됩니다.

### 문제 2
지속적으로 높은 트래픽을 처리하는 API에서 Lambda vs EC2 선택 기준은?

A) 항상 Lambda가 저렴
B) 항상 EC2가 저렴  
C) Break-even Point 계산 필요
D) 트래픽 양과 무관

**정답: C) Break-even Point 계산 필요**
**해설**: 사용 패턴과 트래픽 양에 따라 Lambda와 EC2의 비용 효율성이 달라지므로 Break-even Point 분석이 필요합니다.

### 문제 3
API Gateway에서 비용을 최적화하려면?

A) REST API 사용
B) HTTP API 사용
C) 캐싱 활성화
D) B와 C 모두

**정답: D) B와 C 모두**
**해설**: HTTP API는 REST API보다 저렴하고, 캐싱을 통해 백엔드 호출을 줄여 추가 비용 절감이 가능합니다.

---

## 🔗 AWS 공식 문서 참고 자료

### AWS Lambda 공식 가이드
- [Lambda 개요](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Lambda 요금 모델](https://docs.aws.amazon.com/lambda/latest/dg/lambda-pricing.html)
- [Lambda 요금 계산기](https://aws.amazon.com/lambda/pricing/)
- [Lambda 무료 티어](https://aws.amazon.com/lambda/pricing/#AWS_Lambda_free_tier)
- [Lambda 성능 최적화](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)

### API Gateway 공식 가이드
- [API Gateway 개요](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [REST API vs HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [API Gateway 요금](https://aws.amazon.com/api-gateway/pricing/)
- [API Gateway 캐싱](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html)
- [API Gateway 비용 최적화](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-pricing.html)

### DynamoDB 공식 가이드
- [DynamoDB 개요](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB 요금 모델](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html)
- [On-Demand vs Provisioned](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html#HowItWorks.OnDemand)
- [DynamoDB 요금](https://aws.amazon.com/dynamodb/pricing/)
- [DynamoDB 무료 티어](https://aws.amazon.com/dynamodb/pricing/#Free_tier)

### 서버리스 비용 최적화
- [서버리스 애플리케이션 비용 최적화](https://aws.amazon.com/blogs/compute/optimizing-your-aws-lambda-costs/)
- [Lambda 비용 최적화 모범 사례](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html#function-configuration)
- [서버리스 아키텍처 비용 모델](https://aws.amazon.com/serverless/pricing/)
- [AWS X-Ray 비용 분석](https://docs.aws.amazon.com/xray/latest/devguide/xray-pricing.html)

### 비용 모니터링 도구
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
- [CloudWatch 비용 모니터링](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-Billing-Metrics.html)
- [AWS Cost and Usage Report](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)
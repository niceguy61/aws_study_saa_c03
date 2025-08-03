# RDS 비용 최적화

## 🎯 학습 목표
- RDS 인스턴스 클래스별 성능 대비 비용 효율성 완전 이해
- 읽기 복제본 vs 캐싱 전략의 비용 효과 분석
- RDS 예약 인스턴스 및 Savings Plans 활용 전략 습득
- Aurora vs RDS 비용 비교 및 선택 기준 수립

## 📚 RDS 비용 구조 분석

### 1. RDS 인스턴스 클래스 개요
> **비유**: 호텔 객실 등급 - 스탠다드, 디럭스, 스위트룸 각각의 성능과 가격

#### 범용 인스턴스 (General Purpose)
```
db.t4g 시리즈 (ARM 기반, 버스터블):
- db.t4g.micro: 2 vCPU, 1GB RAM, $0.016/시간
- db.t4g.small: 2 vCPU, 2GB RAM, $0.032/시간
- db.t4g.medium: 2 vCPU, 4GB RAM, $0.064/시간
- 특징: CPU 크레딧 시스템, 가변 워크로드

db.t3 시리즈 (Intel 기반, 버스터블):
- db.t3.micro: 2 vCPU, 1GB RAM, $0.017/시간
- db.t3.small: 2 vCPU, 2GB RAM, $0.034/시간
- db.t3.medium: 2 vCPU, 4GB RAM, $0.068/시간
- 특징: 무제한 모드 지원

db.m6i 시리즈 (Intel 기반, 균형):
- db.m6i.large: 2 vCPU, 8GB RAM, $0.192/시간
- db.m6i.xlarge: 4 vCPU, 16GB RAM, $0.384/시간
- db.m6i.2xlarge: 8 vCPU, 32GB RAM, $0.768/시간
- 특징: 일관된 성능, 프로덕션 워크로드
```

#### 메모리 최적화 인스턴스 (Memory Optimized)
```
db.r6i 시리즈 (Intel 기반):
- db.r6i.large: 2 vCPU, 16GB RAM, $0.252/시간
- db.r6i.xlarge: 4 vCPU, 32GB RAM, $0.504/시간
- db.r6i.2xlarge: 8 vCPU, 64GB RAM, $1.008/시간
- 특징: 높은 메모리 대 vCPU 비율

db.x2iedn 시리즈 (고메모리):
- db.x2iedn.large: 2 vCPU, 64GB RAM, $0.668/시간
- db.x2iedn.xlarge: 4 vCPU, 128GB RAM, $1.336/시간
- 특징: 인메모리 데이터베이스 최적화
```

### 2. RDS vs Aurora 비용 비교

#### 비용 구조 차이점
```python
def compare_rds_vs_aurora_cost(workload_type, data_size_gb, read_replicas=0):
    """
    RDS vs Aurora 비용 비교
    """
    # RDS MySQL 비용 (db.r6i.large 기준)
    rds_instance_cost = 0.252 * 24 * 30  # 월 비용
    rds_storage_cost = data_size_gb * 0.115  # gp2 스토리지
    rds_backup_cost = data_size_gb * 0.095  # 백업 스토리지
    rds_replica_cost = read_replicas * rds_instance_cost
    rds_total = rds_instance_cost + rds_storage_cost + rds_backup_cost + rds_replica_cost
    
    # Aurora MySQL 비용
    aurora_instance_cost = 0.29 * 24 * 30  # db.r6i.large 기준
    aurora_storage_cost = data_size_gb * 0.10  # Aurora 스토리지
    aurora_io_cost = estimate_aurora_io_cost(workload_type, data_size_gb)
    aurora_replica_cost = read_replicas * aurora_instance_cost
    aurora_total = aurora_instance_cost + aurora_storage_cost + aurora_io_cost + aurora_replica_cost
    
    print(f"=== {workload_type} 워크로드 비용 비교 ({data_size_gb}GB) ===")
    print(f"RDS MySQL:")
    print(f"  인스턴스: ${rds_instance_cost:.2f}")
    print(f"  스토리지: ${rds_storage_cost:.2f}")
    print(f"  백업: ${rds_backup_cost:.2f}")
    print(f"  읽기 복제본 ({read_replicas}개): ${rds_replica_cost:.2f}")
    print(f"  총합: ${rds_total:.2f}")
    
    print(f"Aurora MySQL:")
    print(f"  인스턴스: ${aurora_instance_cost:.2f}")
    print(f"  스토리지: ${aurora_storage_cost:.2f}")
    print(f"  I/O: ${aurora_io_cost:.2f}")
    print(f"  읽기 복제본 ({read_replicas}개): ${aurora_replica_cost:.2f}")
    print(f"  총합: ${aurora_total:.2f}")
    
    if aurora_total < rds_total:
        savings = rds_total - aurora_total
        print(f"Aurora가 ${savings:.2f} 저렴 ({savings/rds_total*100:.1f}% 절약)")
    else:
        additional_cost = aurora_total - rds_total
        print(f"RDS가 ${additional_cost:.2f} 저렴")
    
    return {'rds': rds_total, 'aurora': aurora_total}

def estimate_aurora_io_cost(workload_type, data_size_gb):
    """
    Aurora I/O 비용 추정
    """
    io_patterns = {
        'read_heavy': data_size_gb * 0.02,    # 읽기 중심
        'write_heavy': data_size_gb * 0.08,   # 쓰기 중심
        'balanced': data_size_gb * 0.04,      # 균형
        'olap': data_size_gb * 0.01          # 분석 워크로드
    }
    
    return io_patterns.get(workload_type, data_size_gb * 0.04)

# 다양한 시나리오 비교
scenarios = [
    ('read_heavy', 100, 2),
    ('write_heavy', 500, 1),
    ('balanced', 1000, 3),
    ('olap', 2000, 0)
]

for workload, size, replicas in scenarios:
    compare_rds_vs_aurora_cost(workload, size, replicas)
    print()
```

## 🏗️ 실습: RDS 비용 최적화 전략

### 실습 1: RDS 인스턴스 사용률 분석

#### RDS 성능 메트릭 분석 스크립트
```python
import boto3
from datetime import datetime, timedelta

def analyze_rds_utilization():
    """
    RDS 인스턴스 사용률 및 비용 분석
    """
    rds = boto3.client('rds')
    cloudwatch = boto3.client('cloudwatch')
    
    # 모든 RDS 인스턴스 조회
    instances = rds.describe_db_instances()
    
    analysis_results = []
    
    for instance in instances['DBInstances']:
        db_instance_id = instance['DBInstanceIdentifier']
        instance_class = instance['DBInstanceClass']
        engine = instance['Engine']
        allocated_storage = instance['AllocatedStorage']
        
        # 지난 30일간 메트릭 조회
        end_time = datetime.utcnow()
        start_time = end_time - timedelta(days=30)
        
        try:
            # CPU 사용률
            cpu_metrics = cloudwatch.get_metric_statistics(
                Namespace='AWS/RDS',
                MetricName='CPUUtilization',
                Dimensions=[{'Name': 'DBInstanceIdentifier', 'Value': db_instance_id}],
                StartTime=start_time,
                EndTime=end_time,
                Period=3600,
                Statistics=['Average', 'Maximum']
            )
            
            # 메모리 사용률
            memory_metrics = cloudwatch.get_metric_statistics(
                Namespace='AWS/RDS',
                MetricName='FreeableMemory',
                Dimensions=[{'Name': 'DBInstanceIdentifier', 'Value': db_instance_id}],
                StartTime=start_time,
                EndTime=end_time,
                Period=3600,
                Statistics=['Average']
            )
            
            # 연결 수
            connection_metrics = cloudwatch.get_metric_statistics(
                Namespace='AWS/RDS',
                MetricName='DatabaseConnections',
                Dimensions=[{'Name': 'DBInstanceIdentifier', 'Value': db_instance_id}],
                StartTime=start_time,
                EndTime=end_time,
                Period=3600,
                Statistics=['Average', 'Maximum']
            )
            
            # 평균값 계산
            avg_cpu = sum(dp['Average'] for dp in cpu_metrics['Datapoints']) / len(cpu_metrics['Datapoints']) if cpu_metrics['Datapoints'] else 0
            max_cpu = max(dp['Maximum'] for dp in cpu_metrics['Datapoints']) if cpu_metrics['Datapoints'] else 0
            
            # 메모리 사용률 계산 (인스턴스 클래스별 총 메모리 기준)
            total_memory = get_instance_memory(instance_class)
            avg_free_memory = sum(dp['Average'] for dp in memory_metrics['Datapoints']) / len(memory_metrics['Datapoints']) if memory_metrics['Datapoints'] else 0
            avg_memory_usage = ((total_memory - avg_free_memory) / total_memory) * 100 if total_memory > 0 else 0
            
            avg_connections = sum(dp['Average'] for dp in connection_metrics['Datapoints']) / len(connection_metrics['Datapoints']) if connection_metrics['Datapoints'] else 0
            max_connections = max(dp['Maximum'] for dp in connection_metrics['Datapoints']) if connection_metrics['Datapoints'] else 0
            
            # 현재 비용 계산
            current_cost = calculate_rds_cost(instance_class, allocated_storage, engine)
            
            # 최적화 권장사항
            recommendation = recommend_rds_optimization(
                instance_class, avg_cpu, max_cpu, avg_memory_usage, 
                avg_connections, current_cost
            )
            
            analysis_results.append({
                'instance_id': db_instance_id,
                'instance_class': instance_class,
                'engine': engine,
                'avg_cpu': avg_cpu,
                'max_cpu': max_cpu,
                'avg_memory_usage': avg_memory_usage,
                'avg_connections': avg_connections,
                'current_cost': current_cost,
                'recommendation': recommendation
            })
            
        except Exception as e:
            print(f"인스턴스 {db_instance_id} 분석 실패: {e}")
    
    return analysis_results

def get_instance_memory(instance_class):
    """
    인스턴스 클래스별 메모리 크기 반환 (바이트)
    """
    memory_map = {
        'db.t4g.micro': 1 * 1024**3,
        'db.t4g.small': 2 * 1024**3,
        'db.t4g.medium': 4 * 1024**3,
        'db.t3.micro': 1 * 1024**3,
        'db.t3.small': 2 * 1024**3,
        'db.t3.medium': 4 * 1024**3,
        'db.m6i.large': 8 * 1024**3,
        'db.m6i.xlarge': 16 * 1024**3,
        'db.r6i.large': 16 * 1024**3,
        'db.r6i.xlarge': 32 * 1024**3,
    }
    
    return memory_map.get(instance_class, 8 * 1024**3)

def calculate_rds_cost(instance_class, storage_gb, engine):
    """
    RDS 인스턴스 월 비용 계산
    """
    # 인스턴스 시간당 비용 (예시)
    instance_costs = {
        'db.t4g.micro': 0.016,
        'db.t4g.small': 0.032,
        'db.t4g.medium': 0.064,
        'db.t3.micro': 0.017,
        'db.t3.small': 0.034,
        'db.t3.medium': 0.068,
        'db.m6i.large': 0.192,
        'db.m6i.xlarge': 0.384,
        'db.r6i.large': 0.252,
        'db.r6i.xlarge': 0.504,
    }
    
    instance_cost = instance_costs.get(instance_class, 0.192) * 24 * 30
    storage_cost = storage_gb * 0.115  # gp2 스토리지
    backup_cost = storage_gb * 0.095   # 백업 스토리지
    
    return instance_cost + storage_cost + backup_cost

def recommend_rds_optimization(instance_class, avg_cpu, max_cpu, avg_memory, avg_connections, current_cost):
    """
    RDS 최적화 권장사항 생성
    """
    recommendations = []
    
    # CPU 기반 권장사항
    if avg_cpu < 20 and max_cpu < 40:
        recommendations.append({
            'type': 'downsize',
            'reason': f'평균 CPU {avg_cpu:.1f}%, 최대 CPU {max_cpu:.1f}%로 다운사이징 고려',
            'action': '더 작은 인스턴스 클래스로 변경'
        })
    elif avg_cpu > 80 or max_cpu > 95:
        recommendations.append({
            'type': 'upsize',
            'reason': f'평균 CPU {avg_cpu:.1f}%, 최대 CPU {max_cpu:.1f}%로 업사이징 필요',
            'action': '더 큰 인스턴스 클래스로 변경'
        })
    
    # 메모리 기반 권장사항
    if avg_memory > 90:
        recommendations.append({
            'type': 'memory_upgrade',
            'reason': f'평균 메모리 사용률 {avg_memory:.1f}%로 메모리 부족',
            'action': '메모리 최적화 인스턴스로 변경'
        })
    
    # 연결 수 기반 권장사항
    if avg_connections < 10:
        recommendations.append({
            'type': 'connection_pooling',
            'reason': f'평균 연결 수 {avg_connections:.1f}개로 연결 풀링 고려',
            'action': 'RDS Proxy 또는 애플리케이션 레벨 연결 풀링'
        })
    
    # 예약 인스턴스 권장사항
    if not recommendations or all(r['type'] != 'downsize' for r in recommendations):
        recommendations.append({
            'type': 'reserved_instance',
            'reason': '안정적인 사용 패턴으로 예약 인스턴스 고려',
            'action': f'1년 예약 인스턴스로 약 30% 비용 절감 가능'
        })
    
    return recommendations

# 분석 실행
results = analyze_rds_utilization()
for result in results:
    print(f"인스턴스 {result['instance_id']}:")
    for rec in result['recommendation']:
        print(f"  - {rec['reason']}: {rec['action']}")
    print()
```

### 실습 2: 읽기 복제본 vs 캐싱 비용 비교

#### 읽기 성능 최적화 비용 분석
```python
def compare_read_optimization_strategies(read_qps, write_qps, data_size_gb):
    """
    읽기 복제본 vs 캐싱 전략 비용 비교
    """
    print(f"=== 읽기 최적화 전략 비교 ===")
    print(f"읽기 QPS: {read_qps}, 쓰기 QPS: {write_qps}, 데이터 크기: {data_size_gb}GB")
    
    # 기본 RDS 비용 (db.r6i.large)
    primary_cost = 0.252 * 24 * 30  # 월 비용
    storage_cost = data_size_gb * 0.115
    base_cost = primary_cost + storage_cost
    
    # 전략 1: 읽기 복제본
    read_replicas_needed = max(1, read_qps // 1000)  # 1000 QPS당 1개 복제본
    replica_cost = read_replicas_needed * primary_cost
    replica_total_cost = base_cost + replica_cost
    
    # 전략 2: ElastiCache Redis
    # 캐시 히트율 80% 가정
    cache_hit_ratio = 0.8
    effective_read_qps = read_qps * (1 - cache_hit_ratio)
    
    # Redis 클러스터 비용 (cache.r6g.large)
    redis_node_cost = 0.188 * 24 * 30  # 월 비용
    redis_nodes_needed = max(1, (read_qps * cache_hit_ratio) // 2000)  # 2000 QPS당 1개 노드
    redis_total_cost = base_cost + (redis_nodes_needed * redis_node_cost)
    
    # 전략 3: 하이브리드 (읽기 복제본 + 캐시)
    hybrid_replicas = max(1, effective_read_qps // 1000)
    hybrid_redis_nodes = max(1, redis_nodes_needed // 2)  # 캐시 노드 절반
    hybrid_cost = base_cost + (hybrid_replicas * primary_cost) + (hybrid_redis_nodes * redis_node_cost)
    
    print(f"\n전략 1: 읽기 복제본 ({read_replicas_needed}개)")
    print(f"  기본 비용: ${base_cost:.2f}")
    print(f"  복제본 비용: ${replica_cost:.2f}")
    print(f"  총 비용: ${replica_total_cost:.2f}")
    
    print(f"\n전략 2: ElastiCache Redis ({redis_nodes_needed}개 노드)")
    print(f"  기본 비용: ${base_cost:.2f}")
    print(f"  Redis 비용: ${redis_nodes_needed * redis_node_cost:.2f}")
    print(f"  총 비용: ${redis_total_cost:.2f}")
    print(f"  캐시 히트율: {cache_hit_ratio*100}%")
    
    print(f"\n전략 3: 하이브리드")
    print(f"  기본 비용: ${base_cost:.2f}")
    print(f"  복제본 비용 ({hybrid_replicas}개): ${hybrid_replicas * primary_cost:.2f}")
    print(f"  Redis 비용 ({hybrid_redis_nodes}개): ${hybrid_redis_nodes * redis_node_cost:.2f}")
    print(f"  총 비용: ${hybrid_cost:.2f}")
    
    # 최적 전략 추천
    costs = {
        'read_replicas': replica_total_cost,
        'redis_cache': redis_total_cost,
        'hybrid': hybrid_cost
    }
    
    optimal_strategy = min(costs, key=costs.get)
    optimal_cost = costs[optimal_strategy]
    
    print(f"\n권장 전략: {optimal_strategy} (${optimal_cost:.2f})")
    
    return costs

# 다양한 시나리오 테스트
scenarios = [
    (500, 100, 100),    # 읽기 중심, 소규모
    (2000, 200, 500),   # 읽기 중심, 중규모
    (5000, 1000, 1000), # 읽기 중심, 대규모
    (1000, 1000, 200),  # 균형, 중규모
]

for read_qps, write_qps, data_size in scenarios:
    compare_read_optimization_strategies(read_qps, write_qps, data_size)
    print("="*50)
```

### 실습 3: RDS 예약 인스턴스 ROI 계산

#### 예약 인스턴스 투자 수익률 분석
```python
def calculate_reserved_instance_roi(instance_class, term_years, payment_option):
    """
    RDS 예약 인스턴스 ROI 계산
    """
    # 온디맨드 시간당 비용 (예시)
    on_demand_rates = {
        'db.t4g.micro': 0.016,
        'db.t4g.small': 0.032,
        'db.t4g.medium': 0.064,
        'db.m6i.large': 0.192,
        'db.m6i.xlarge': 0.384,
        'db.r6i.large': 0.252,
        'db.r6i.xlarge': 0.504,
    }
    
    # 예약 인스턴스 할인율 (예시)
    ri_discounts = {
        1: {'no_upfront': 0.20, 'partial_upfront': 0.30, 'all_upfront': 0.35},
        3: {'no_upfront': 0.35, 'partial_upfront': 0.45, 'all_upfront': 0.50}
    }
    
    on_demand_hourly = on_demand_rates.get(instance_class, 0.192)
    discount_rate = ri_discounts[term_years][payment_option]
    
    # 비용 계산
    total_hours = term_years * 365 * 24
    on_demand_total = on_demand_hourly * total_hours
    
    if payment_option == 'all_upfront':
        ri_upfront = on_demand_total * (1 - discount_rate)
        ri_hourly = 0
        ri_total = ri_upfront
    elif payment_option == 'partial_upfront':
        ri_upfront = on_demand_total * 0.5 * (1 - discount_rate)
        ri_hourly = (on_demand_total * 0.5 * (1 - discount_rate)) / total_hours
        ri_total = ri_upfront + (ri_hourly * total_hours)
    else:  # no_upfront
        ri_upfront = 0
        ri_hourly = on_demand_hourly * (1 - discount_rate)
        ri_total = ri_hourly * total_hours
    
    savings = on_demand_total - ri_total
    roi_percentage = (savings / ri_total) * 100 if ri_total > 0 else 0
    
    print(f"=== {instance_class} {term_years}년 {payment_option} RI 분석 ===")
    print(f"온디맨드 총 비용: ${on_demand_total:,.2f}")
    print(f"예약 인스턴스:")
    print(f"  선불 비용: ${ri_upfront:,.2f}")
    print(f"  시간당 비용: ${ri_hourly:.4f}")
    print(f"  총 비용: ${ri_total:,.2f}")
    print(f"절약액: ${savings:,.2f} ({discount_rate*100:.0f}% 할인)")
    print(f"ROI: {roi_percentage:.1f}%")
    
    # 손익분기점 계산
    if ri_upfront > 0:
        monthly_savings = savings / (term_years * 12)
        breakeven_months = ri_upfront / monthly_savings if monthly_savings > 0 else float('inf')
        print(f"손익분기점: {breakeven_months:.1f}개월")
    
    return {
        'on_demand_total': on_demand_total,
        'ri_total': ri_total,
        'savings': savings,
        'roi_percentage': roi_percentage
    }

# 다양한 시나리오 분석
instances = ['db.t4g.medium', 'db.m6i.large', 'db.r6i.large']
terms = [1, 3]
payments = ['no_upfront', 'partial_upfront', 'all_upfront']

for instance in instances:
    for term in terms:
        for payment in payments:
            calculate_reserved_instance_roi(instance, term, payment)
            print()
```

## 📊 RDS 비용 최적화 모범 사례

### 1. 인스턴스 클래스 선택 가이드

#### 워크로드별 최적 인스턴스
```
개발/테스트 환경:
- db.t4g.micro/small: 버스터블 성능, 저비용
- 간헐적 사용 패턴에 적합
- CPU 크레딧 모니터링 필요

소규모 프로덕션:
- db.t4g.medium/large: 적당한 성능, 합리적 비용
- 예측 가능한 워크로드
- 무제한 모드 고려

중규모 프로덕션:
- db.m6i.large/xlarge: 균형잡힌 성능
- 일관된 성능 요구사항
- 범용 워크로드

대규모/고성능:
- db.r6i.xlarge 이상: 메모리 집약적
- 인메모리 캐싱 활용
- 고성능 데이터베이스
```

### 2. 스토리지 최적화 전략

#### 스토리지 유형별 특징
```python
def optimize_rds_storage(workload_type, data_size_gb, iops_requirement):
    """
    RDS 스토리지 최적화 권장사항
    """
    storage_options = {
        'gp2': {
            'cost_per_gb': 0.115,
            'base_iops': min(max(data_size_gb * 3, 100), 16000),
            'max_iops': 16000,
            'suitable_for': ['일반적인 워크로드', '예측 가능한 성능']
        },
        'gp3': {
            'cost_per_gb': 0.092,
            'base_iops': 3000,
            'max_iops': 16000,
            'additional_iops_cost': 0.005,
            'suitable_for': ['성능 독립 조정', '비용 최적화']
        },
        'io1': {
            'cost_per_gb': 0.138,
            'iops_cost': 0.072,
            'max_iops': 64000,
            'suitable_for': ['고성능 OLTP', '일관된 IOPS']
        }
    }
    
    recommendations = []
    
    for storage_type, specs in storage_options.items():
        if storage_type == 'gp3':
            base_cost = data_size_gb * specs['cost_per_gb']
            if iops_requirement > 3000:
                additional_iops = min(iops_requirement - 3000, 13000)
                iops_cost = additional_iops * specs['additional_iops_cost']
                total_cost = base_cost + iops_cost
            else:
                total_cost = base_cost
        elif storage_type == 'io1':
            total_cost = (data_size_gb * specs['cost_per_gb']) + (iops_requirement * specs['iops_cost'])
        else:  # gp2
            total_cost = data_size_gb * specs['cost_per_gb']
        
        if storage_type == 'gp2' and iops_requirement > specs['base_iops']:
            continue  # gp2로는 요구사항 충족 불가
        
        recommendations.append({
            'type': storage_type,
            'monthly_cost': total_cost,
            'suitable_for': specs['suitable_for']
        })
    
    # 비용 순으로 정렬
    recommendations.sort(key=lambda x: x['monthly_cost'])
    
    print(f"=== {workload_type} 스토리지 최적화 ({data_size_gb}GB, {iops_requirement} IOPS) ===")
    for rec in recommendations:
        print(f"{rec['type']}: ${rec['monthly_cost']:.2f}/월 - {', '.join(rec['suitable_for'])}")
    
    return recommendations

# 다양한 시나리오 테스트
optimize_rds_storage('OLTP', 500, 5000)
optimize_rds_storage('Analytics', 2000, 1000)
optimize_rds_storage('High-Performance', 1000, 20000)
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **비용 최적화**: "RDS 비용을 줄이는 가장 효과적인 방법"
2. **성능 vs 비용**: "읽기 성능 향상을 위한 비용 효율적 방법"
3. **Aurora vs RDS**: "언제 Aurora를 선택해야 하는가"
4. **예약 인스턴스**: "장기 사용 시 비용 절감 방법"

### 핵심 암기 사항 (시험 출제 빈도 높음)
```
RDS 비용 구성 요소:
- 인스턴스 비용: 시간당 과금
- 스토리지 비용: GB당 월 과금
- 백업 스토리지: 프로비저닝된 스토리지와 동일한 크기까지 무료
- 데이터 전송: 아웃바운드 데이터 전송 시 과금

예약 인스턴스 할인율:
- 1년: 최대 35% 할인
- 3년: 최대 50% 할인
- 전체 선불 > 부분 선불 > 선불 없음

Aurora vs RDS:
- Aurora: 스토리지 자동 확장, 고가용성, I/O 기반 과금
- RDS: 고정 스토리지, 수동 백업, 예측 가능한 비용
```

### 함정 문제 주의사항 (AWS 문서 기반)
- **Multi-AZ**: 가용성 향상이지 성능 향상 아님, 비용 2배
- **읽기 복제본**: 비동기 복제, 읽기 전용, 별도 인스턴스 비용
- **백업 보존**: 7일 이상 설정 시 추가 스토리지 비용
- **스냅샷**: 수동 스냅샷은 인스턴스 삭제 후에도 유지, 별도 비용

## 💡 실무 팁 (AWS 모범 사례 기반)

### RDS 비용 모니터링
1. **태깅 전략**: 환경별, 프로젝트별 비용 추적
2. **Performance Insights**: 무료 7일 보존, 장기 보존 시 추가 비용
3. **CloudWatch 메트릭**: 기본 메트릭 무료, 상세 모니터링 추가 비용
4. **비용 알림**: 예상 비용 초과 시 자동 알림 설정

### 성능 최적화
1. **연결 풀링**: RDS Proxy 또는 애플리케이션 레벨
2. **쿼리 최적화**: Performance Insights로 느린 쿼리 식별
3. **인덱스 최적화**: 불필요한 인덱스 제거로 스토리지 절약
4. **파라미터 그룹**: 워크로드에 맞는 파라미터 튜닝

---

## 📝 퀴즈

### 문제 1
읽기 중심 워크로드에서 비용 효율적으로 읽기 성능을 향상시키는 방법은?

A) 인스턴스 클래스 업그레이드
B) 읽기 복제본 추가
C) Multi-AZ 활성화
D) 스토리지 IOPS 증가

**정답: B) 읽기 복제본 추가**
**해설**: 읽기 복제본은 읽기 트래픽을 분산시켜 성능을 향상시키는 가장 비용 효율적인 방법입니다.

### 문제 2
RDS 예약 인스턴스의 최대 할인율은?

A) 35%
B) 50%
C) 65%
D) 72%

**정답: B) 50%**
**해설**: RDS 예약 인스턴스는 3년 전체 선불 시 최대 50% 할인을 제공합니다.

### 문제 3
Aurora가 RDS보다 비용 효율적인 경우는?

A) 소규모 단일 인스턴스
B) 읽기 복제본이 많이 필요한 경우
C) 백업이 중요하지 않은 경우
D) 개발/테스트 환경

**정답: B) 읽기 복제본이 많이 필요한 경우**
**해설**: Aurora는 최대 15개의 읽기 복제본을 지원하며, 읽기 복제본이 많을수록 비용 효율성이 높아집니다.

---

## 🔗 AWS 공식 문서 참고 자료

### RDS 비용 및 요금
- [RDS 요금](https://aws.amazon.com/rds/pricing/)
- [RDS 예약 인스턴스](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithReservedDBInstances.html)
- [RDS 비용 최적화](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html#CHAP_BestPractices.Performance)

### RDS 인스턴스 및 스토리지
- [DB 인스턴스 클래스](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.DBInstanceClass.html)
- [RDS 스토리지 유형](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Storage.html)
- [RDS 성능 모니터링](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MonitoringOverview.html)

### 읽기 복제본 및 Multi-AZ
- [읽기 복제본](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- [Multi-AZ 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)

### Aurora 비교
- [Aurora 개요](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Aurora vs RDS](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.html)
- [Aurora 요금](https://aws.amazon.com/rds/aurora/pricing/)

### 모니터링 및 최적화
- [Performance Insights](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.html)
- [CloudWatch 메트릭](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MonitoringOverview.html#monitoring-cloudwatch)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html)
# EBS 비용 최적화

## 🎯 학습 목표
- EBS 볼륨 유형별 성능 대비 비용 효율성 완전 이해
- gp2에서 gp3로의 마이그레이션을 통한 비용 절감 전략 습득
- EBS 스냅샷 수명 주기 관리 및 비용 최적화 방법 학습
- 실제 워크로드에 맞는 EBS 볼륨 최적화 전략 수립

## 📚 EBS 볼륨 유형별 비용 분석

### 1. EBS 볼륨 유형 개요
> **비유**: 자동차 선택 - 경차, 중형차, 스포츠카 각각의 용도와 비용

#### 범용 SSD (General Purpose SSD)
```
gp3 (최신):
- 기본 성능: 3,000 IOPS, 125 MiB/s
- 최대 성능: 16,000 IOPS, 1,000 MiB/s
- 비용: $0.08/GB/월 + 추가 IOPS/처리량 별도
- 독립적 성능 조정 가능

gp2 (이전 세대):
- 성능: 3 IOPS/GB (최소 100, 최대 16,000)
- 버스트: 3,000 IOPS (33.33GB 이하 볼륨)
- 비용: $0.10/GB/월
- 성능과 용량 연동
```

#### 프로비저닝된 IOPS SSD (Provisioned IOPS SSD)
```
io2 Block Express:
- 최대 IOPS: 256,000
- 최대 처리량: 4,000 MiB/s
- 비용: $0.125/GB/월 + $0.065/IOPS/월
- 99.999% 내구성

io2:
- 최대 IOPS: 64,000
- 최대 처리량: 1,000 MiB/s
- 비용: $0.125/GB/월 + $0.065/IOPS/월
- 99.999% 내구성

io1 (이전 세대):
- 최대 IOPS: 64,000
- 비용: $0.125/GB/월 + $0.065/IOPS/월
- 99.9% 내구성
```

#### 처리량 최적화 HDD (Throughput Optimized HDD)
```
st1:
- 기본 처리량: 40 MiB/s/TB
- 최대 처리량: 500 MiB/s
- 비용: $0.045/GB/월
- 순차 워크로드 최적화
```

#### 콜드 HDD (Cold HDD)
```
sc1:
- 기본 처리량: 12 MiB/s/TB
- 최대 처리량: 250 MiB/s
- 비용: $0.015/GB/월
- 가장 저렴한 옵션
```

### 2. gp2 vs gp3 상세 비교

#### 성능 모델 차이점
```python
def compare_gp2_vs_gp3_performance(volume_size_gb):
    """
    gp2 vs gp3 성능 및 비용 비교
    """
    # gp2 성능 계산
    gp2_baseline_iops = min(max(volume_size_gb * 3, 100), 16000)
    gp2_burst_iops = 3000 if volume_size_gb <= 33.33 else gp2_baseline_iops
    gp2_throughput = min(volume_size_gb * 3 * 0.25, 250)  # MiB/s
    gp2_cost = volume_size_gb * 0.10  # 월 비용
    
    # gp3 기본 성능
    gp3_baseline_iops = 3000
    gp3_baseline_throughput = 125  # MiB/s
    gp3_base_cost = volume_size_gb * 0.08  # 월 비용
    
    print(f"=== {volume_size_gb}GB 볼륨 비교 ===")
    print(f"gp2:")
    print(f"  IOPS: {gp2_baseline_iops} (버스트: {gp2_burst_iops})")
    print(f"  처리량: {gp2_throughput:.1f} MiB/s")
    print(f"  월 비용: ${gp2_cost:.2f}")
    
    print(f"gp3:")
    print(f"  IOPS: {gp3_baseline_iops}")
    print(f"  처리량: {gp3_baseline_throughput} MiB/s")
    print(f"  월 비용: ${gp3_base_cost:.2f}")
    
    savings = gp2_cost - gp3_base_cost
    print(f"절약액: ${savings:.2f} ({savings/gp2_cost*100:.1f}%)")
    
    return {
        'gp2': {'iops': gp2_baseline_iops, 'throughput': gp2_throughput, 'cost': gp2_cost},
        'gp3': {'iops': gp3_baseline_iops, 'throughput': gp3_baseline_throughput, 'cost': gp3_base_cost},
        'savings': savings
    }

# 다양한 볼륨 크기 비교
for size in [100, 500, 1000, 2000]:
    compare_gp2_vs_gp3_performance(size)
    print()
```

#### gp3 추가 성능 비용 계산
```python
def calculate_gp3_additional_cost(volume_size_gb, target_iops, target_throughput):
    """
    gp3 추가 성능 비용 계산
    """
    base_cost = volume_size_gb * 0.08
    
    # 추가 IOPS 비용 (3,000 초과분)
    additional_iops = max(0, target_iops - 3000)
    iops_cost = additional_iops * 0.005  # $0.005/IOPS/월
    
    # 추가 처리량 비용 (125 MiB/s 초과분)
    additional_throughput = max(0, target_throughput - 125)
    throughput_cost = additional_throughput * 0.04  # $0.04/MiB/s/월
    
    total_cost = base_cost + iops_cost + throughput_cost
    
    print(f"=== gp3 {volume_size_gb}GB 상세 비용 ===")
    print(f"기본 비용: ${base_cost:.2f}")
    print(f"추가 IOPS ({additional_iops}): ${iops_cost:.2f}")
    print(f"추가 처리량 ({additional_throughput} MiB/s): ${throughput_cost:.2f}")
    print(f"총 비용: ${total_cost:.2f}")
    
    return total_cost

# 고성능 gp3 비용 예시
calculate_gp3_additional_cost(1000, 10000, 500)
```

## 🏗️ 실습: EBS 볼륨 최적화 전략

### 실습 1: 현재 EBS 사용량 분석

#### EBS 볼륨 사용률 분석 스크립트
```python
import boto3
from datetime import datetime, timedelta

def analyze_ebs_utilization():
    """
    EBS 볼륨 사용률 및 비용 분석
    """
    ec2 = boto3.client('ec2')
    cloudwatch = boto3.client('cloudwatch')
    
    # 모든 EBS 볼륨 조회
    volumes = ec2.describe_volumes()
    
    analysis_results = []
    
    for volume in volumes['Volumes']:
        volume_id = volume['VolumeId']
        volume_type = volume['VolumeType']
        size = volume['Size']
        iops = volume.get('Iops', 0)
        
        # 지난 30일간 IOPS 사용률 조회
        end_time = datetime.utcnow()
        start_time = end_time - timedelta(days=30)
        
        try:
            # 읽기 IOPS
            read_ops = cloudwatch.get_metric_statistics(
                Namespace='AWS/EBS',
                MetricName='VolumeReadOps',
                Dimensions=[{'Name': 'VolumeId', 'Value': volume_id}],
                StartTime=start_time,
                EndTime=end_time,
                Period=3600,
                Statistics=['Average']
            )
            
            # 쓰기 IOPS
            write_ops = cloudwatch.get_metric_statistics(
                Namespace='AWS/EBS',
                MetricName='VolumeWriteOps',
                Dimensions=[{'Name': 'VolumeId', 'Value': volume_id}],
                StartTime=start_time,
                EndTime=end_time,
                Period=3600,
                Statistics=['Average']
            )
            
            # 평균 IOPS 계산
            avg_read_iops = sum(dp['Average'] for dp in read_ops['Datapoints']) / len(read_ops['Datapoints']) if read_ops['Datapoints'] else 0
            avg_write_iops = sum(dp['Average'] for dp in write_ops['Datapoints']) / len(write_ops['Datapoints']) if write_ops['Datapoints'] else 0
            total_avg_iops = (avg_read_iops + avg_write_iops) / 60  # 분당 → 초당
            
            # 현재 비용 계산
            current_cost = calculate_volume_cost(volume_type, size, iops)
            
            # gp3 최적화 권장사항
            gp3_recommendation = recommend_gp3_optimization(volume_type, size, total_avg_iops, current_cost)
            
            analysis_results.append({
                'volume_id': volume_id,
                'current_type': volume_type,
                'size': size,
                'avg_iops': total_avg_iops,
                'current_cost': current_cost,
                'recommendation': gp3_recommendation
            })
            
        except Exception as e:
            print(f"볼륨 {volume_id} 분석 실패: {e}")
    
    return analysis_results

def calculate_volume_cost(volume_type, size, iops):
    """
    볼륨 유형별 월 비용 계산
    """
    cost_per_gb = {
        'gp2': 0.10,
        'gp3': 0.08,
        'io1': 0.125,
        'io2': 0.125,
        'st1': 0.045,
        'sc1': 0.015
    }
    
    base_cost = size * cost_per_gb.get(volume_type, 0.10)
    
    # PIOPS 볼륨의 경우 IOPS 비용 추가
    if volume_type in ['io1', 'io2']:
        base_cost += iops * 0.065
    
    return base_cost

def recommend_gp3_optimization(current_type, size, avg_iops, current_cost):
    """
    gp3 최적화 권장사항 생성
    """
    if current_type == 'gp3':
        return {'recommended': False, 'reason': '이미 gp3 사용 중'}
    
    # gp3 기본 성능으로 충분한지 확인
    gp3_base_cost = size * 0.08
    
    if avg_iops <= 3000:
        # 기본 gp3로 충분
        savings = current_cost - gp3_base_cost
        return {
            'recommended': True,
            'target_type': 'gp3',
            'target_iops': 3000,
            'estimated_cost': gp3_base_cost,
            'savings': savings,
            'reason': f'기본 gp3로 충분, 월 ${savings:.2f} 절약'
        }
    else:
        # 추가 IOPS 필요
        required_iops = min(int(avg_iops * 1.2), 16000)  # 20% 여유분
        additional_iops = max(0, required_iops - 3000)
        gp3_total_cost = gp3_base_cost + (additional_iops * 0.005)
        
        if gp3_total_cost < current_cost:
            savings = current_cost - gp3_total_cost
            return {
                'recommended': True,
                'target_type': 'gp3',
                'target_iops': required_iops,
                'estimated_cost': gp3_total_cost,
                'savings': savings,
                'reason': f'gp3 {required_iops} IOPS로 월 ${savings:.2f} 절약'
            }
        else:
            return {
                'recommended': False,
                'reason': f'현재 {current_type}가 더 비용 효율적'
            }

# 분석 실행
results = analyze_ebs_utilization()
for result in results:
    print(f"볼륨 {result['volume_id']}: {result['recommendation']['reason']}")
```

### 실습 2: gp2에서 gp3 마이그레이션

#### 무중단 마이그레이션 스크립트
```bash
#!/bin/bash
# gp2 to gp3 마이그레이션 스크립트

VOLUME_ID=$1
TARGET_IOPS=${2:-3000}
TARGET_THROUGHPUT=${3:-125}

if [ -z "$VOLUME_ID" ]; then
    echo "사용법: $0 <volume-id> [target-iops] [target-throughput]"
    exit 1
fi

echo "볼륨 $VOLUME_ID를 gp3로 마이그레이션 시작..."

# 현재 볼륨 정보 확인
echo "현재 볼륨 정보:"
aws ec2 describe-volumes --volume-ids $VOLUME_ID \
    --query 'Volumes[0].[VolumeType,Size,Iops,State]' \
    --output table

# gp3로 볼륨 유형 변경
echo "볼륨 유형을 gp3로 변경 중..."
MODIFY_RESULT=$(aws ec2 modify-volume \
    --volume-id $VOLUME_ID \
    --volume-type gp3 \
    --iops $TARGET_IOPS \
    --throughput $TARGET_THROUGHPUT \
    --output json)

if [ $? -eq 0 ]; then
    echo "마이그레이션 요청 성공"
    
    # 마이그레이션 진행 상황 모니터링
    echo "마이그레이션 진행 상황 모니터링..."
    while true; do
        STATUS=$(aws ec2 describe-volumes-modifications \
            --volume-ids $VOLUME_ID \
            --query 'VolumesModifications[0].ModificationState' \
            --output text)
        
        echo "현재 상태: $STATUS"
        
        if [ "$STATUS" = "completed" ]; then
            echo "마이그레이션 완료!"
            break
        elif [ "$STATUS" = "failed" ]; then
            echo "마이그레이션 실패"
            exit 1
        fi
        
        sleep 30
    done
    
    # 최종 볼륨 정보 확인
    echo "마이그레이션 후 볼륨 정보:"
    aws ec2 describe-volumes --volume-ids $VOLUME_ID \
        --query 'Volumes[0].[VolumeType,Size,Iops,Throughput,State]' \
        --output table
        
else
    echo "마이그레이션 요청 실패"
    exit 1
fi
```

### 실습 3: EBS 스냅샷 수명 주기 관리

#### 자동화된 스냅샷 정리 Lambda 함수
```python
import boto3
import json
from datetime import datetime, timedelta

def lambda_handler(event, context):
    """
    EBS 스냅샷 수명 주기 관리 Lambda 함수
    """
    ec2 = boto3.client('ec2')
    
    # 환경 변수에서 설정 읽기
    retention_days = int(event.get('retention_days', 30))
    tag_key = event.get('tag_key', 'AutoSnapshot')
    tag_value = event.get('tag_value', 'true')
    
    cutoff_date = datetime.now() - timedelta(days=retention_days)
    
    try:
        # 자동 생성된 스냅샷 조회
        snapshots = ec2.describe_snapshots(
            OwnerIds=['self'],
            Filters=[
                {
                    'Name': f'tag:{tag_key}',
                    'Values': [tag_value]
                }
            ]
        )
        
        deleted_count = 0
        total_size = 0
        
        for snapshot in snapshots['Snapshots']:
            snapshot_id = snapshot['SnapshotId']
            start_time = snapshot['StartTime'].replace(tzinfo=None)
            volume_size = snapshot['VolumeSize']
            
            if start_time < cutoff_date:
                try:
                    # 스냅샷 삭제
                    ec2.delete_snapshot(SnapshotId=snapshot_id)
                    
                    print(f"삭제됨: {snapshot_id} (생성일: {start_time}, 크기: {volume_size}GB)")
                    deleted_count += 1
                    total_size += volume_size
                    
                except Exception as e:
                    print(f"스냅샷 {snapshot_id} 삭제 실패: {e}")
        
        # 비용 절약 계산 (스냅샷 비용: $0.05/GB/월)
        monthly_savings = total_size * 0.05
        
        # CloudWatch 메트릭 전송
        cloudwatch = boto3.client('cloudwatch')
        cloudwatch.put_metric_data(
            Namespace='EBS/SnapshotCleanup',
            MetricData=[
                {
                    'MetricName': 'DeletedSnapshots',
                    'Value': deleted_count,
                    'Unit': 'Count'
                },
                {
                    'MetricName': 'DeletedSize',
                    'Value': total_size,
                    'Unit': 'Count'
                },
                {
                    'MetricName': 'MonthlySavings',
                    'Value': monthly_savings,
                    'Unit': 'None'
                }
            ]
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'deleted_snapshots': deleted_count,
                'total_size_gb': total_size,
                'monthly_savings': monthly_savings,
                'message': f'{deleted_count}개 스냅샷 삭제, 월 ${monthly_savings:.2f} 절약'
            })
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }
```

## 📊 EBS 비용 최적화 전략

### 1. 볼륨 유형 선택 가이드

#### 워크로드별 최적 볼륨 유형
```
웹 서버/애플리케이션:
- 일반적: gp3 (3,000 IOPS)
- 고성능: gp3 (6,000-10,000 IOPS)
- 비용: $0.08/GB + 추가 IOPS 비용

데이터베이스:
- 소규모: gp3 (3,000-6,000 IOPS)
- 중규모: gp3 (10,000+ IOPS) 또는 io2
- 대규모: io2 Block Express
- 비용: 성능 요구사항에 따라 결정

빅데이터/분석:
- 순차 읽기: st1 ($0.045/GB)
- 아카이브: sc1 ($0.015/GB)
- 처리량 중심 워크로드

백업/아카이브:
- sc1 ($0.015/GB)
- 가장 저렴한 옵션
- 가끔 액세스하는 데이터
```

### 2. 비용 최적화 체크리스트

#### 월간 EBS 비용 리뷰
```python
def monthly_ebs_cost_review():
    """
    월간 EBS 비용 리뷰 체크리스트
    """
    checklist = {
        'volume_optimization': [
            'gp2 → gp3 마이그레이션 검토',
            '과도한 IOPS 프로비저닝 확인',
            '사용하지 않는 볼륨 정리',
            '적절한 볼륨 크기 조정'
        ],
        'snapshot_management': [
            '오래된 스냅샷 정리',
            '중복 스냅샷 제거',
            '자동 스냅샷 정책 최적화',
            '크로스 리전 복제 필요성 검토'
        ],
        'performance_monitoring': [
            'IOPS 사용률 분석',
            '처리량 사용률 분석',
            '큐 깊이 모니터링',
            '지연 시간 추적'
        ],
        'cost_tracking': [
            '볼륨별 비용 태깅',
            '프로젝트별 비용 할당',
            '예산 대비 사용량 확인',
            '비용 이상 징후 모니터링'
        ]
    }
    
    for category, items in checklist.items():
        print(f"\n=== {category.upper()} ===")
        for item in items:
            print(f"□ {item}")
    
    return checklist

monthly_ebs_cost_review()
```

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **볼륨 유형 선택**: "고성능 데이터베이스에 적합한 EBS 유형"
2. **비용 최적화**: "gp2를 gp3로 마이그레이션 시 이점"
3. **성능 요구사항**: "16,000 IOPS가 필요한 경우"
4. **스냅샷 관리**: "스냅샷 비용을 줄이는 방법"

### 핵심 암기 사항 (시험 출제 빈도 높음)
```
EBS 볼륨 유형별 특징:
- gp3: 독립적 IOPS/처리량 조정, gp2보다 20% 저렴
- gp2: 3 IOPS/GB, 버스트 크레딧 시스템
- io2: 99.999% 내구성, 최대 64,000 IOPS
- st1: 처리량 최적화, 순차 워크로드
- sc1: 가장 저렴, 콜드 데이터

비용 구조:
- gp3: $0.08/GB + $0.005/IOPS + $0.04/MiB/s
- 스냅샷: $0.05/GB/월
- 크로스 리전 복제: 데이터 전송 비용 추가
```

### 함정 문제 주의사항 (AWS 문서 기반)
- **gp2 성능**: 볼륨 크기와 IOPS 연동, 독립 조정 불가
- **io2 vs io1**: io2가 더 높은 내구성 (99.999% vs 99.9%)
- **스냅샷 비용**: 증분 백업이지만 첫 스냅샷은 전체 크기
- **마이그레이션**: 볼륨 유형 변경 시 다운타임 없음

## 💡 실무 팁 (AWS 모범 사례 기반)

### EBS 성능 최적화
1. **EBS 최적화 인스턴스**: 전용 네트워크 대역폭 확보
2. **배치 그룹**: 동일 배치 그룹 내 인스턴스 간 낮은 지연시간
3. **사전 워밍**: 새 볼륨은 사전 워밍으로 성능 확보
4. **모니터링**: CloudWatch 메트릭으로 지속적 성능 추적

### 비용 관리 자동화
1. **태깅 전략**: 비용 할당을 위한 일관된 태깅
2. **예산 알림**: 예상 비용 초과 시 자동 알림
3. **정기 리뷰**: 월간 자동화된 비용 분석 리포트
4. **라이프사이클**: 스냅샷 자동 정리 정책

---

## 📝 퀴즈

### 문제 1
1TB gp2 볼륨을 gp3로 마이그레이션할 때 예상되는 월간 비용 절감액은?

A) $10
B) $20
C) $30
D) $40

**정답: B) $20**
**해설**: gp2 1TB = $102.40/월, gp3 1TB = $81.92/월, 절약액 = $20.48/월

### 문제 2
고성능 데이터베이스에서 일관된 16,000 IOPS가 필요한 경우 가장 적합한 EBS 유형은?

A) gp3
B) gp2
C) io2
D) st1

**정답: C) io2**
**해설**: 일관된 고성능 IOPS가 필요한 경우 Provisioned IOPS SSD인 io2가 최적입니다.

### 문제 3
EBS 스냅샷의 비용 구조는?

A) 전체 볼륨 크기 기준
B) 증분 백업 크기 기준
C) 고정 요금
D) 사용 시간 기준

**정답: B) 증분 백업 크기 기준**
**해설**: EBS 스냅샷은 증분 백업으로 변경된 블록만 저장하여 비용을 절감합니다.

---

## 🔗 AWS 공식 문서 참고 자료

### EBS 볼륨 유형 공식 가이드
- [EBS 볼륨 유형 개요](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-types.html)
- [gp3 볼륨](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/general-purpose.html#gp3-ebs-volume-type)
- [gp2 볼륨](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/general-purpose.html#EBSVolumeTypes_gp2)
- [Provisioned IOPS SSD](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/provisioned-iops.html)
- [처리량 최적화 HDD](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/hdd-vols.html)

### EBS 성능 최적화
- [EBS 성능 최적화](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html)
- [EBS 볼륨 성능](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-performance.html)
- [EBS 모니터링](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-volume-status.html)
- [CloudWatch 메트릭](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using_cloudwatch_ebs.html)

### EBS 볼륨 관리
- [볼륨 수정](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-modify-volume.html)
- [볼륨 마이그레이션](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-migration.html)
- [스냅샷 생성](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-snapshot.html)
- [스냅샷 수명 주기](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/snapshot-lifecycle.html)

### 비용 최적화 도구
- [EBS 요금](https://aws.amazon.com/ebs/pricing/)
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html)
- [Cost Optimization Hub](https://docs.aws.amazon.com/cost-optimization-hub/latest/userguide/what-is-cost-optimization-hub.html)
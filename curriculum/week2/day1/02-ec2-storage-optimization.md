# Day 2-1-2: EC2 스토리지 최적화

## 📚 학습 목표
- EBS 볼륨 유형별 특성과 성능 차이 완전 이해
- 인스턴스 스토어 vs EBS의 장단점 및 사용 시나리오 파악
- EBS 최적화 인스턴스 구성 및 성능 튜닝 방법 습득
- 스토리지 성능 측정 및 모니터링 기법 학습
- **SAA-C03 시험 관련**: 고성능 스토리지 솔루션 설계 핵심 개념

---

## 🎓 학술적 배경: 스토리지 시스템 이론 (15분)

### 스토리지 기술의 진화

#### 스토리지 미디어의 발전사
```
1950s: 자기 테이프 (Magnetic Tape)
- 순차 접근만 가능
- 대용량 저장 가능
  ↓
1960s: 하드 디스크 드라이브 (HDD)
- 랜덤 접근 가능
- 기계적 구동 부품
  ↓
1980s: 솔리드 스테이트 드라이브 (SSD)
- 플래시 메모리 기반
- 기계적 부품 없음
  ↓
2000s: NVMe (Non-Volatile Memory Express)
- PCIe 인터페이스 활용
- 병렬 처리 최적화
  ↓
현재: 3D NAND, QLC, 스토리지 클래스 메모리
- 고밀도, 고성능
- 메모리와 스토리지 경계 모호화
```

#### 스토리지 성능 지표 이해
1. **IOPS (Input/Output Operations Per Second)**
   - 초당 입출력 작업 수
   - 작은 파일 처리 성능 지표
   - 데이터베이스, 운영체제 부팅에 중요

2. **처리량 (Throughput)**
   - 초당 전송되는 데이터 양 (MB/s, GB/s)
   - 큰 파일 처리 성능 지표
   - 비디오 편집, 빅데이터 분석에 중요

3. **지연시간 (Latency)**
   - 요청부터 응답까지의 시간
   - 실시간 처리에 중요
   - 마이크로초(μs) 단위로 측정

#### 클라우드 스토리지의 혁신
- **네트워크 연결 스토리지**: 물리적 제약 극복
- **탄력적 확장**: 필요에 따른 동적 크기 조정
- **내구성 보장**: 다중 복제를 통한 데이터 보호
- **성능 격리**: 멀티테넌트 환경에서 성능 보장

---

## 💾 EBS vs 인스턴스 스토어 = SSD vs HDD (30분)

![EBS vs Instance Store](../images/ebs-vs-instance-store.svg)

### 스토리지 유형 비교

#### EBS (Elastic Block Store) = 외장 하드디스크
```
특징:
🔗 연결: 네트워크를 통해 연결
💾 지속성: 인스턴스 종료 후에도 데이터 유지
📈 확장성: 크기 및 성능 동적 조정 가능
🔄 백업: 스냅샷을 통한 백업 및 복원
🌐 가용성: 다른 인스턴스로 연결 가능

비유:
- 외장 하드디스크나 USB 드라이브
- 컴퓨터를 바꿔도 데이터 유지
- 필요에 따라 용량 확장 가능
```

#### 인스턴스 스토어 = 내장 하드디스크
```
특징:
🖥️ 연결: 물리적으로 인스턴스에 직접 연결
⚡ 성능: 매우 높은 I/O 성능
💸 비용: 인스턴스 비용에 포함 (추가 비용 없음)
⚠️ 휘발성: 인스턴스 종료 시 데이터 손실
🔒 고정: 크기 변경 불가

비유:
- 컴퓨터 내장 하드디스크
- 컴퓨터 고장 시 데이터 손실 위험
- 매우 빠른 접근 속도
```

### EBS 볼륨 유형 상세 분석

#### 1. gp3 (General Purpose SSD v3) - 최신 권장
```
성능 특성:
📊 기본 IOPS: 3,000 IOPS
📈 최대 IOPS: 16,000 IOPS (독립 조정 가능)
🚀 기본 처리량: 125 MB/s
📈 최대 처리량: 1,000 MB/s (독립 조정 가능)
💾 용량 범위: 1 GiB ~ 16 TiB

장점:
✅ 성능과 비용 독립 조정
✅ gp2 대비 20% 저렴
✅ 예측 가능한 성능
✅ 버스트 크레딧 불필요

적합한 용도:
- 부팅 볼륨
- 가상 데스크톱
- 중소규모 데이터베이스
- 개발/테스트 환경
- 대부분의 워크로드 (기본 선택)
```

#### 2. gp2 (General Purpose SSD v2) - 이전 세대
```
성능 특성:
📊 기본 IOPS: 100 IOPS/GiB (최소 100 IOPS)
📈 최대 IOPS: 16,000 IOPS
🚀 처리량: 250 MB/s (볼륨 크기에 따라)
💾 용량 범위: 1 GiB ~ 16 TiB

버스트 성능:
- 3,000 IOPS까지 버스트 가능
- I/O 크레딧 시스템 (5.4백만 크레딧)
- 크레딧 소진 시 기본 성능으로 제한

단점:
❌ 성능과 용량이 연결됨
❌ 버스트 크레딧 관리 필요
❌ 예측하기 어려운 성능

마이그레이션 권장:
gp2 → gp3로 업그레이드 시 비용 절감 + 성능 향상
```

#### 3. io2 Block Express - 최고 성능
```
성능 특성:
📊 최대 IOPS: 256,000 IOPS
🚀 최대 처리량: 4,000 MB/s
💾 용량 범위: 4 GiB ~ 64 TiB
🎯 IOPS/GiB 비율: 1,000:1

고급 기능:
- Multi-Attach 지원 (여러 인스턴스 동시 연결)
- 99.999% 내구성
- EBS 최적화 인스턴스 필수

적합한 용도:
- 미션 크리티컬 애플리케이션
- 대규모 데이터베이스 (Oracle, SAP HANA)
- 고성능 파일 시스템
- 클러스터 파일 시스템
```

#### 4. io1 - 이전 세대 고성능
```
성능 특성:
📊 최대 IOPS: 64,000 IOPS
🚀 최대 처리량: 1,000 MB/s
💾 용량 범위: 4 GiB ~ 16 TiB
🎯 IOPS/GiB 비율: 50:1

마이그레이션 권장:
io1 → io2로 업그레이드 시 동일 비용으로 더 높은 성능
```

#### 5. st1 (Throughput Optimized HDD)
```
성능 특성:
🚀 기본 처리량: 40 MB/s/TiB
📈 최대 처리량: 500 MB/s
💾 용량 범위: 125 GiB ~ 16 TiB
💰 비용: 매우 저렴

버스트 성능:
- 250 MB/s/TiB까지 버스트
- 처리량 크레딧 시스템

적합한 용도:
- 빅데이터 워크로드
- 데이터 웨어하우스
- 로그 처리
- 순차 읽기/쓰기 중심
```

#### 6. sc1 (Cold HDD)
```
성능 특성:
🚀 기본 처리량: 12 MB/s/TiB
📈 최대 처리량: 250 MB/s
💾 용량 범위: 125 GiB ~ 16 TiB
💰 비용: 가장 저렴

적합한 용도:
- 아카이브 데이터
- 백업 스토리지
- 접근 빈도가 낮은 데이터
- 비용이 가장 중요한 경우
```

---

## ⚡ EBS 최적화 및 성능 튜닝 (45분)

### EBS 최적화 인스턴스

#### EBS 최적화란?
```
개념:
- 인스턴스와 EBS 간 전용 네트워크 대역폭 제공
- 네트워크 트래픽과 스토리지 트래픽 분리
- 일관된 스토리지 성능 보장

기본 활성화 인스턴스:
- M5, M5a, M5ad, M5d, M5dn, M5n
- C5, C5a, C5ad, C5d, C5n
- R5, R5a, R5ad, R5d, R5dn, R5n
- 최신 세대 인스턴스는 대부분 기본 활성화

수동 활성화 필요:
- 이전 세대 인스턴스 (M4, C4, R4 등)
- 추가 비용 발생 가능
```

#### 인스턴스별 EBS 성능 한계
```
인스턴스 크기별 EBS 대역폭:
- t3.micro: 최대 2,085 Mbps
- m5.large: 최대 4,750 Mbps  
- m5.xlarge: 최대 4,750 Mbps
- m5.2xlarge: 최대 4,750 Mbps
- m5.4xlarge: 최대 4,750 Mbps
- m5.8xlarge: 최대 6,800 Mbps
- m5.12xlarge: 최대 9,500 Mbps
- m5.16xlarge: 최대 13,600 Mbps
- m5.24xlarge: 최대 19,000 Mbps

주의사항:
⚠️ 볼륨 성능이 높아도 인스턴스 한계를 넘을 수 없음
⚠️ 여러 볼륨 연결 시 총 대역폭을 공유
```

### 성능 최적화 전략

#### 1. 볼륨 크기 최적화
```
gp3 볼륨 최적화:
- 기본: 3,000 IOPS, 125 MB/s
- 필요에 따라 IOPS와 처리량 독립 조정
- 비용 효율적인 성능 튜닝

예시:
# 기본 gp3 볼륨 (100GB)
aws ec2 create-volume \
    --size 100 \
    --volume-type gp3 \
    --availability-zone us-west-2a

# 고성능 gp3 볼륨 (100GB, 10,000 IOPS, 500 MB/s)
aws ec2 create-volume \
    --size 100 \
    --volume-type gp3 \
    --iops 10000 \
    --throughput 500 \
    --availability-zone us-west-2a
```

#### 2. 다중 볼륨 스트라이핑
```
RAID 0 구성으로 성능 향상:
- 여러 EBS 볼륨을 논리적으로 결합
- 총 IOPS와 처리량 합산
- 단일 볼륨 한계 극복

Linux에서 RAID 0 구성:
# 소프트웨어 RAID 설치
sudo yum install -y mdadm

# RAID 0 배열 생성 (4개 볼륨)
sudo mdadm --create /dev/md0 --level=0 --raid-devices=4 \
    /dev/xvdf /dev/xvdg /dev/xvdh /dev/xvdi

# 파일시스템 생성
sudo mkfs.ext4 /dev/md0

# 마운트
sudo mkdir /mnt/raid0
sudo mount /dev/md0 /mnt/raid0

성능 계산:
4개 gp3 볼륨 (각 3,000 IOPS) = 총 12,000 IOPS
4개 gp3 볼륨 (각 125 MB/s) = 총 500 MB/s
```

#### 3. 파일시스템 최적화
```
XFS 파일시스템 (권장):
- 대용량 파일 처리 최적화
- 병렬 I/O 지원
- 메타데이터 성능 우수

# XFS로 포맷
sudo mkfs.xfs /dev/xvdf

# 성능 최적화 마운트 옵션
sudo mount -o noatime,nodiratime,nobarrier /dev/xvdf /mnt/data

EXT4 파일시스템:
- 안정성 우수
- 광범위한 지원
- 중소규모 워크로드 적합

# EXT4로 포맷 (성능 최적화)
sudo mkfs.ext4 -E stride=32,stripe-width=128 /dev/xvdf
```

### 실습: 스토리지 성능 측정

#### FIO를 이용한 성능 테스트
```bash
# FIO 설치
sudo yum install -y fio

# 랜덤 읽기 IOPS 테스트
fio --name=random-read --ioengine=libaio --iodepth=32 \
    --rw=randread --bs=4k --direct=1 --size=1G \
    --numjobs=4 --runtime=60 --group_reporting \
    --filename=/mnt/data/testfile

# 순차 쓰기 처리량 테스트
fio --name=sequential-write --ioengine=libaio --iodepth=32 \
    --rw=write --bs=1M --direct=1 --size=1G \
    --numjobs=1 --runtime=60 --group_reporting \
    --filename=/mnt/data/testfile

# 혼합 워크로드 테스트
fio --name=mixed-workload --ioengine=libaio --iodepth=16 \
    --rw=randrw --rwmixread=70 --bs=4k --direct=1 \
    --size=1G --numjobs=2 --runtime=60 --group_reporting \
    --filename=/mnt/data/testfile
```

#### CloudWatch 메트릭 모니터링
```bash
# EBS 볼륨 메트릭 확인
aws cloudwatch get-metric-statistics \
    --namespace AWS/EBS \
    --metric-name VolumeReadOps \
    --dimensions Name=VolumeId,Value=vol-1234567890abcdef0 \
    --start-time 2024-01-01T00:00:00Z \
    --end-time 2024-01-01T01:00:00Z \
    --period 300 \
    --statistics Sum

주요 메트릭:
- VolumeReadOps/VolumeWriteOps: IOPS
- VolumeReadBytes/VolumeWriteBytes: 처리량
- VolumeTotalReadTime/VolumeTotalWriteTime: 지연시간
- VolumeQueueLength: 대기 중인 I/O 요청 수
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### EBS 볼륨 유형 선택 (필수 암기)
```
워크로드별 최적 EBS 볼륨:
🖥️ 부팅 볼륨: gp3 (기본 선택)
🗄️ 일반 데이터베이스: gp3 (중소규모), io2 (대규모)
📊 고성능 데이터베이스: io2 Block Express
📈 빅데이터/로그: st1 (처리량 중심)
📦 아카이브/백업: sc1 (비용 중심)

성능 요구사항별:
- 16,000 IOPS 이하: gp3
- 16,000 IOPS 초과: io2
- 500 MB/s 이하: gp3
- 500 MB/s 초과: st1 또는 io2
```

#### 인스턴스 스토어 vs EBS (시험 빈출)
```
인스턴스 스토어 사용 시나리오:
✅ 임시 데이터 처리 (캐시, 버퍼)
✅ 최고 I/O 성능 필요
✅ 복제된 데이터 (NoSQL 클러스터)
✅ 비용 최적화 (추가 비용 없음)

EBS 사용 시나리오:
✅ 영구 데이터 저장
✅ 백업 및 스냅샷 필요
✅ 암호화 필요
✅ 다른 인스턴스로 이동 가능성
✅ 크기 조정 필요
```

#### EBS 최적화 및 성능 (시험 출제)
```
EBS 최적화 인스턴스:
- 전용 EBS 대역폭 제공
- 네트워크 트래픽과 분리
- 최신 세대는 기본 활성화
- 이전 세대는 수동 활성화 필요

성능 제한 요소:
1. 볼륨 유형별 성능 한계
2. 인스턴스 크기별 EBS 대역폭 한계
3. 네트워크 성능 한계
4. 애플리케이션 I/O 패턴

성능 최적화 방법:
- 적절한 볼륨 유형 선택
- 다중 볼륨 스트라이핑 (RAID 0)
- 파일시스템 최적화
- I/O 큐 깊이 조정
```

### 🔍 시험 문제 유형 예시

**문제 1**: 대규모 Oracle 데이터베이스를 AWS로 마이그레이션하려고 합니다. 64,000 IOPS와 높은 내구성이 필요합니다. 가장 적절한 EBS 볼륨 유형은?

A) gp3
B) io1  
C) io2
D) st1

**정답**: C) io2
**해설**: 64,000 IOPS 이상의 고성능과 99.999% 내구성이 필요한 미션 크리티컬 데이터베이스에는 io2가 최적

**문제 2**: 빅데이터 분석을 위해 대용량 파일을 순차적으로 읽는 워크로드입니다. 높은 처리량이 필요하지만 IOPS는 중요하지 않습니다. 가장 비용 효율적인 스토리지는?

A) gp3
B) io2
C) st1
D) sc1

**정답**: C) st1
**해설**: 순차 읽기/쓰기 중심의 빅데이터 워크로드에는 처리량 최적화된 st1이 비용 효율적

**문제 3**: NoSQL 데이터베이스 클러스터에서 최고의 I/O 성능이 필요하고, 데이터는 다른 노드에 복제되어 있습니다. 가장 적절한 스토리지 옵션은?

A) EBS gp3
B) EBS io2
C) 인스턴스 스토어
D) EFS

**정답**: C) 인스턴스 스토어
**해설**: 데이터가 복제되어 있고 최고 성능이 필요한 경우 인스턴스 스토어가 최적

### 📊 시험 대비 체크리스트
- [ ] EBS 볼륨 유형별 성능 특성 및 적합한 워크로드 암기
- [ ] 인스턴스 스토어 vs EBS 사용 시나리오 구분
- [ ] EBS 최적화 인스턴스 개념 및 성능 한계 이해
- [ ] gp2 vs gp3 차이점 및 마이그레이션 이점
- [ ] io1 vs io2 성능 비교 및 업그레이드 권장사항
- [ ] 스토리지 성능 측정 방법 및 CloudWatch 메트릭
- [ ] RAID 구성을 통한 성능 향상 방법

---

## 📝 핵심 정리

### EBS 볼륨 선택 가이드
1. **기본 선택**: gp3 (대부분의 워크로드)
2. **고성능 필요**: io2 (16,000 IOPS 초과)
3. **처리량 중심**: st1 (빅데이터, 로그 처리)
4. **비용 중심**: sc1 (아카이브, 백업)

### 성능 최적화 전략
- **단일 볼륨**: 적절한 유형 선택 + 크기 조정
- **다중 볼륨**: RAID 0 스트라이핑
- **인스턴스**: EBS 최적화 활성화
- **파일시스템**: XFS + 최적화 마운트 옵션

### 인스턴스 스토어 활용
- **임시 데이터**: 캐시, 버퍼, 임시 파일
- **고성능**: 최고 I/O 성능 필요 시
- **복제 데이터**: 다른 곳에 백업 존재 시

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. gp3와 gp2의 가장 큰 차이점은 무엇인가요?
2. 64,000 IOPS 이상이 필요한 경우 어떤 EBS 볼륨을 선택해야 하나요?
3. 인스턴스 스토어를 사용하기 적합한 시나리오는?

### 오늘의 학습 목표 달성도
- [ ] EBS 볼륨 유형별 특성과 성능 차이 이해
- [ ] 인스턴스 스토어 vs EBS 장단점 파악
- [ ] EBS 최적화 및 성능 튜닝 방법 습득
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🎓 학술 자료
- [IEEE Storage Systems Papers](https://ieeexplore.ieee.org/)
- [ACM Transactions on Storage](https://dl.acm.org/)
- [USENIX FAST Conference](https://www.usenix.org/conferences)

### 🏢 AWS 공식 문서
- [Amazon EBS 볼륨 유형](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-types.html)
- [EBS 최적화 인스턴스](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html)
- [EBS 성능](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-performance.html)
- [인스턴스 스토어](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)

### 📝 SAA-C03 시험 자료
- [AWS 스토리지 서비스 개요](https://aws.amazon.com/products/storage/)
- [EBS 성능 최적화 백서](https://docs.aws.amazon.com/whitepapers/latest/ebs-performance/)

---

## 🏠 과제 (선택사항)

### 성능 비교 실습
1. **EBS 볼륨 유형별 성능 측정**: gp3 vs io2 vs st1
2. **인스턴스 스토어 vs EBS 성능 비교**: 동일 워크로드 테스트
3. **RAID 0 구성 효과 측정**: 단일 볼륨 vs 다중 볼륨 스트라이핑

### 비용 분석 과제
- 동일한 성능 요구사항을 만족하는 다양한 스토리지 구성의 비용 비교
- gp2에서 gp3로 마이그레이션 시 비용 절감 효과 계산
- 1년간 운영 시 스토리지 총 소유 비용(TCO) 분석

---

> 💡 **오늘의 핵심**: EBS 스토리지 선택은 성능 요구사항과 비용의 균형점을 찾는 것입니다. gp3를 기본으로 시작하여 필요에 따라 성능을 조정하고, 최고 성능이 필요한 경우에만 io2나 인스턴스 스토어를 고려하세요!

> 🎯 **SAA 시험 TIP**: EBS 볼륨 유형별 성능 한계와 적합한 워크로드를 명확히 구분하여 암기하세요. 특히 "언제 인스턴스 스토어를 사용하는가"와 "gp3 vs io2 선택 기준"은 시험에서 자주 출제되는 핵심 개념입니다!
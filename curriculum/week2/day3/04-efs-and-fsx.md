# Day 2-3-4: EFS 및 FSx

## 📚 학습 목표
- 공유 파일 시스템의 개념과 사용 사례 이해
- Amazon EFS의 성능 모드 및 처리량 모드 비교 분석
- FSx for Lustre의 특징 및 구성 방법 습득
- 다양한 워크로드에 적합한 파일 시스템 선택 기준 파악
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## 🗄️ 공유 파일 시스템 (공용 사물함) (25분)

![Shared File Systems](../images/shared-file-systems.svg)

### 공유 파일 시스템 개념 이해

#### 공용 사물함 비유
```
개인 사물함 (EBS):
🔑 접근: 한 사람만 사용 가능
📦 내용물: 개인 소지품
🔄 공유: 불가능 (한 번에 하나의 EC2만 연결)
🏢 위치: 특정 교실/층에 고정

공용 사물함 (EFS/FSx):
🔑 접근: 여러 사람이 동시에 사용
📦 내용물: 공유 자료, 팀 프로젝트
🔄 공유: 가능 (여러 EC2 동시 연결)
🏢 위치: 건물 어디서나 접근 가능
```

#### 블록 vs 파일 vs 객체 스토리지
```
블록 스토리지 (EBS):
📊 구조: 고정 크기 블록의 배열
🔄 접근: 운영체제 수준, 로우 디바이스
✅ 장점: 낮은 지연 시간, 고성능
❌ 단점: 단일 인스턴스 연결, 확장성 제한
🎯 사용 사례: 데이터베이스, 부팅 볼륨

파일 스토리지 (EFS/FSx):
📊 구조: 계층적 디렉토리 구조
🔄 접근: 파일 경로 (예: /data/file.txt)
✅ 장점: 여러 인스턴스 동시 접근, 친숙한 인터페이스
❌ 단점: 블록보다 약간 높은 지연 시간
🎯 사용 사례: 콘텐츠 관리, 웹 서빙, 개발 환경

객체 스토리지 (S3):
📊 구조: 플랫 네임스페이스의 객체 모음
🔄 접근: HTTP/S API, 키 기반
✅ 장점: 무제한 확장성, 내구성, 메타데이터
❌ 단점: 높은 지연 시간, 파일 시스템 마운트 불가
🎯 사용 사례: 정적 콘텐츠, 백업, 아카이브
```

### AWS 공유 파일 시스템 서비스

#### Amazon EFS
```
Amazon EFS 개요:
- 완전 관리형 NFS 파일 시스템
- POSIX 호환 (Linux 파일 권한)
- 자동 확장/축소 (페타바이트 규모)
- 다중 AZ 가용성
- Linux 인스턴스 지원

주요 특징:
- 탄력적 확장: 사용한 만큼만 비용 지불
- 다중 접근: 수천 개의 동시 연결
- 공유 액세스: 여러 EC2, ECS, Lambda
- 내구성: 99.999999999% (11 9's)
- 가용성: 99.99% (표준 스토리지)
```

#### Amazon FSx 제품군
```
FSx for Windows File Server:
- SMB 프로토콜 기반 파일 시스템
- Windows 서버 기반 (AD 통합)
- Windows 인스턴스 및 워크로드 최적화
- 파일/폴더 수준 권한 (ACL)
- 중복 제거, 섀도우 복사본 지원

FSx for Lustre:
- 고성능 병렬 파일 시스템
- HPC, ML, 빅데이터 워크로드용
- 수백 GB/s 처리량, 수백만 IOPS
- S3와 통합 (데이터 리포지토리)
- 스크래치 또는 영구 배포 옵션

FSx for NetApp ONTAP:
- NetApp ONTAP 파일 시스템
- NFS, SMB, iSCSI 프로토콜 지원
- 스냅샷, 복제, 압축 기능
- 하이브리드 클라우드 워크로드

FSx for OpenZFS:
- ZFS 기반 파일 시스템
- NFS 프로토콜 지원
- 스냅샷, 압축, 중복 제거
- 낮은 지연 시간, 높은 IOPS
```

---

## 🚀 Amazon EFS 성능 모드 (30분)

### EFS 성능 모드 비교

#### 범용 vs 최대 I/O
```
범용 성능 모드 (General Purpose):
📊 특성: 낮은 지연 시간 우선
🔢 지연 시간: 1-2ms
🔄 IOPS: 최대 35,000 IOPS
🎯 적합한 워크로드:
  - 웹 서버
  - CMS (콘텐츠 관리 시스템)
  - 개발 환경
  - 일반 파일 공유

최대 I/O 성능 모드 (Max I/O):
📊 특성: 높은 처리량/IOPS 우선
🔢 지연 시간: 범용보다 높음
🔄 IOPS: 35,000 IOPS 이상
🎯 적합한 워크로드:
  - 빅데이터 분석
  - 미디어 처리
  - 대규모 병렬 처리
  - 과학적 계산
```

#### 성능 모드 선택 기준
```
범용 모드 선택 기준:
- 지연 시간에 민감한 애플리케이션
- 35,000 IOPS 이하 요구
- 대부분의 일반 워크로드
- 기본 권장 모드

최대 I/O 모드 선택 기준:
- 수만 개의 EC2 인스턴스 연결
- 매우 높은 집계 처리량 필요
- 지연 시간보다 처리량 중요
- 대규모 병렬 워크로드

주의사항:
- 생성 시 설정, 나중에 변경 불가
- 최대 I/O는 추가 비용 없음
- 불확실할 경우 범용 모드로 시작
```

### EFS 처리량 모드

#### 버스팅 vs 프로비저닝
```
버스팅 처리량 모드:
📊 특성: 파일 시스템 크기에 비례한 기본 처리량
🔢 기본 처리량: 50MB/s/TB
🔄 버스트 처리량: 최대 100MB/s/TB (크레딧 기반)
💰 비용: 표준 EFS 요금만 지불
🎯 적합한 워크로드:
  - 변동성 있는 워크로드
  - 간헐적 접근 패턴
  - 일반 파일 공유

프로비저닝된 처리량 모드:
📊 특성: 파일 시스템 크기와 무관하게 지정된 처리량
🔢 처리량: 1MB/s부터 지정 가능
🔄 크레딧: 제한 없음 (항상 지정된 처리량 사용 가능)
💰 비용: 표준 EFS 요금 + 프로비저닝된 처리량 요금
🎯 적합한 워크로드:
  - 예측 가능한 성능 요구
  - 작은 파일 시스템에 높은 처리량 필요
  - 처리량 크레딧 소진 걱정 없애기
```

#### 탄력적 처리량
```
탄력적 처리량 모드:
📊 특성: 워크로드에 따라 자동으로 확장/축소
🔢 처리량: 필요에 따라 자동 조정
🔄 제한: 읽기 최대 3GB/s, 쓰기 최대 1GB/s
💰 비용: 사용한 처리량에 대해서만 지불
🎯 적합한 워크로드:
  - 예측 불가능한 워크로드
  - 처리량 요구사항이 자주 변하는 경우
  - 비용 최적화 중요

주요 이점:
- 용량 계획 불필요
- 처리량 부족 걱정 없음
- 비용 효율적 (사용한 만큼만 지불)
- 관리 오버헤드 감소
```

### EFS 스토리지 클래스

#### 표준 vs 인프리퀀트 액세스
```
EFS 표준 (Standard):
📊 특성: 자주 접근하는 데이터
🔢 가용성: 99.99% (다중 AZ)
💰 비용: 높음 (GB당 비용)
🎯 적합한 데이터:
  - 활성 워크로드
  - 자주 접근하는 파일
  - 성능에 민감한 애플리케이션

EFS 인프리퀀트 액세스 (IA):
📊 특성: 자주 접근하지 않는 데이터
🔢 가용성: 99.99% (다중 AZ)
💰 비용: 낮은 스토리지 비용 + 접근 시 요금
🎯 적합한 데이터:
  - 백업
  - 오래된 로그
  - 참조용 데이터
  - 아카이브

수명 주기 관리:
- 마지막 접근 기준 자동 전환
- 7, 14, 30, 60, 90일 정책 설정 가능
- 파일 수준 세분화
```

---

## 🛠️ EFS 성능 모드 비교 실습 (35분)

### EFS 파일 시스템 생성 및 구성

#### 콘솔에서 EFS 생성
```
1. AWS 콘솔 → EFS → "파일 시스템 생성" 클릭
2. 생성 방법 선택:
   - 사용자 지정 설정
3. 파일 시스템 설정:
   - 이름: performance-test-efs
   - 가용성 및 내구성: 리전 (다중 AZ)
   - 성능 모드: 범용
   - 처리량 모드: 버스팅
   - 암호화: 활성화
4. 네트워크 액세스:
   - VPC: 기본 VPC
   - 마운트 대상: 모든 가용 영역
   - 보안 그룹: 기본 또는 새로 생성 (NFS 포트 2049 허용)
5. 파일 시스템 정책: 기본값
6. "생성" 클릭
```

#### AWS CLI로 EFS 생성
```bash
# 파일 시스템 생성
aws efs create-file-system \
  --performance-mode generalPurpose \
  --throughput-mode bursting \
  --encrypted \
  --tags Key=Name,Value=performance-test-efs

# 마운트 대상 생성 (각 서브넷에 대해)
aws efs create-mount-target \
  --file-system-id fs-12345678 \
  --subnet-id subnet-abcdef12 \
  --security-groups sg-12345678
```

### EC2 인스턴스에 EFS 마운트

#### Linux 인스턴스 준비
```bash
# EFS 마운트 헬퍼 설치
sudo yum install -y amazon-efs-utils

# 마운트 포인트 생성
sudo mkdir -p /mnt/efs

# EFS 마운트 (암호화 전송 사용)
sudo mount -t efs -o tls fs-12345678:/ /mnt/efs

# 자동 마운트 설정 (/etc/fstab에 추가)
echo "fs-12345678:/ /mnt/efs efs _netdev,tls,iam 0 0" | sudo tee -a /etc/fstab
```

#### 여러 EC2 인스턴스에서 동시 접근
```bash
# 인스턴스 1에서 파일 생성
echo "This is a test file from Instance 1" | sudo tee /mnt/efs/test-file.txt
sudo chmod 666 /mnt/efs/test-file.txt

# 인스턴스 2에서 파일 읽기
cat /mnt/efs/test-file.txt

# 인스턴스 2에서 파일 수정
echo "This is an update from Instance 2" | sudo tee -a /mnt/efs/test-file.txt

# 인스턴스 1에서 변경 확인
cat /mnt/efs/test-file.txt
```

### 성능 테스트 및 비교

#### 범용 모드 성능 테스트
```bash
# 파일 시스템 정보 확인
df -h /mnt/efs

# 순차 쓰기 성능 테스트
dd if=/dev/zero of=/mnt/efs/test-file bs=1M count=1024 oflag=direct

# 순차 읽기 성능 테스트
dd if=/mnt/efs/test-file of=/dev/null bs=1M count=1024 iflag=direct

# 랜덤 I/O 성능 테스트 (fio 사용)
sudo yum install -y fio
fio --name=random-rw --directory=/mnt/efs --size=1G \
  --rw=randrw --bs=4k --direct=1 --numjobs=4 \
  --group_reporting --runtime=60
```

#### 처리량 모드 변경 및 테스트
```
1. AWS 콘솔 → EFS → 파일 시스템 선택
2. "편집" 클릭
3. 처리량 모드 변경:
   - 프로비저닝된 처리량: 100MB/s
4. "저장" 클릭
5. 동일한 성능 테스트 실행 및 결과 비교
```

#### 결과 분석 및 비교
```
테스트 결과 예시:

범용 모드 + 버스팅 처리량:
- 순차 쓰기: 50MB/s
- 순차 읽기: 70MB/s
- 랜덤 I/O: 3,000 IOPS
- 지연 시간: 1-2ms

범용 모드 + 프로비저닝된 처리량 (100MB/s):
- 순차 쓰기: 90MB/s
- 순차 읽기: 100MB/s
- 랜덤 I/O: 3,000 IOPS
- 지연 시간: 1-2ms

결론:
- 프로비저닝된 처리량은 순차 I/O 성능 향상
- 랜덤 I/O 성능은 성능 모드에 더 의존
- 지연 시간은 처리량 모드보다 성능 모드에 영향
```

---

## 🔬 FSx for Lustre 구성 (30분)

### FSx for Lustre 개요

#### 고성능 병렬 파일 시스템
```
Lustre 파일 시스템 특징:
- 오픈 소스 병렬 파일 시스템
- HPC(고성능 컴퓨팅) 워크로드용
- 수백 GB/s 처리량, 수백만 IOPS
- 수천 개의 클라이언트 동시 접근
- POSIX 호환 인터페이스

FSx for Lustre 이점:
- 완전 관리형 서비스
- S3와 원활한 통합
- 자동 복제 및 고가용성
- 탄력적 성능 확장
- 사용한 만큼만 비용 지불
```

#### 배포 옵션
```
스크래치 파일 시스템:
📊 특성: 임시 스토리지 및 처리
🔢 내구성: 단일 AZ, 복제 없음
⏱️ 가용성: 99.9%
🔄 성능: 200MB/s/TiB 기본
💰 비용: 저렴함
🎯 적합한 워크로드:
  - 단기 데이터 처리
  - 임시 결과 저장
  - 비용 최적화 중요

영구 파일 시스템:
📊 특성: 장기 데이터 저장 및 처리
🔢 내구성: 동일 AZ 내 복제
⏱️ 가용성: 99.99%
🔄 성능: 50, 100, 200MB/s/TiB 선택
💰 비용: 스크래치보다 높음
🎯 적합한 워크로드:
  - 장기 데이터 저장
  - 중요 워크로드
  - 데이터 내구성 중요
```

### FSx for Lustre 구성 실습

#### 파일 시스템 생성
```
1. AWS 콘솔 → FSx → "파일 시스템 생성" 클릭
2. 파일 시스템 유형: FSx for Lustre
3. 파일 시스템 세부 정보:
   - 배포 유형: 스크래치 또는 영구
   - 스토리지 용량: 1.2TiB (최소)
   - 처리량 용량: 기본값 (스크래치: 200MB/s/TiB)
4. 네트워크 및 보안:
   - VPC: 기본 VPC
   - 서브넷: 선택
   - 보안 그룹: 기본 또는 새로 생성 (Lustre 포트 988 허용)
5. 데이터 리포지토리 통합 (선택사항):
   - S3 버킷 연결: s3://your-bucket/prefix
   - 가져오기/내보내기 설정
6. "다음" → "파일 시스템 생성" 클릭
```

#### EC2 인스턴스에 마운트
```bash
# Lustre 클라이언트 설치 (Amazon Linux 2)
sudo amazon-linux-extras install -y lustre2.10

# RHEL/CentOS 7
sudo yum install -y lustre-client

# 마운트 포인트 생성
sudo mkdir -p /mnt/fsx

# 파일 시스템 마운트
sudo mount -t lustre \
  fs-12345678.fsx.us-east-1.amazonaws.com@tcp:/fsx \
  /mnt/fsx

# 자동 마운트 설정 (/etc/fstab에 추가)
echo "fs-12345678.fsx.us-east-1.amazonaws.com@tcp:/fsx /mnt/fsx lustre defaults,_netdev 0 0" | sudo tee -a /etc/fstab
```

#### S3 통합 테스트
```bash
# S3에서 가져온 데이터 확인
ls -la /mnt/fsx/s3/

# 새 파일 생성
echo "This is a test file for S3 export" > /mnt/fsx/s3/test-export.txt

# S3로 데이터 내보내기 (자동 또는 수동)
# 자동: 파일 시스템 생성 시 설정한 내보내기 정책에 따라 자동 내보내기
# 수동: AWS CLI로 내보내기 작업 시작
aws fsx create-data-repository-task \
  --file-system-id fs-12345678 \
  --type EXPORT_TO_REPOSITORY \
  --paths /s3/test-export.txt \
  --report Enabled=true
```

### 성능 테스트 및 모니터링

#### 성능 테스트
```bash
# 순차 쓰기 성능 테스트
dd if=/dev/zero of=/mnt/fsx/test-file bs=1M count=10240 oflag=direct

# 순차 읽기 성능 테스트
dd if=/mnt/fsx/test-file of=/dev/null bs=1M count=10240 iflag=direct

# 병렬 I/O 테스트 (IOR 벤치마크)
sudo yum install -y mpich-devel
git clone https://github.com/hpc/ior.git
cd ior
./bootstrap
./configure
make
mpirun -np 4 ./src/ior -a POSIX -b 1g -t 4m -i 5 -o /mnt/fsx/testfile
```

#### CloudWatch 지표 모니터링
```
주요 FSx for Lustre 지표:
- FreeDataStorageCapacity: 사용 가능한 스토리지 용량
- DataReadBytes: 읽은 데이터 양
- DataWriteBytes: 쓴 데이터 양
- MetadataReadOperations: 메타데이터 읽기 작업 수
- MetadataWriteOperations: 메타데이터 쓰기 작업 수

CloudWatch 대시보드 생성:
1. CloudWatch → 대시보드 → 생성
2. FSx 지표 추가
3. 처리량 및 IOPS 그래프 구성
4. 경보 설정 (예: 스토리지 용량 부족 시)
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### 파일 시스템 선택 기준 (필수 암기)
```
파일 시스템 선택 기준:
🔄 EFS: Linux 워크로드, NFS, 다중 AZ 가용성
🔄 FSx for Windows: Windows 워크로드, SMB, AD 통합
🔄 FSx for Lustre: HPC, 고성능, S3 통합
🔄 FSx for NetApp ONTAP: 하이브리드 클라우드, 멀티 프로토콜
🔄 FSx for OpenZFS: 고성능 NFS, 낮은 지연 시간

워크로드별 권장 파일 시스템:
- 웹 서버 콘텐츠: EFS (표준)
- Windows 파일 공유: FSx for Windows
- HPC/ML 워크로드: FSx for Lustre
- 하이브리드 클라우드: FSx for NetApp ONTAP
- 저비용 백업: EFS (IA)
```

#### EFS 성능 최적화 (시험 빈출)
```
성능 모드 선택:
✅ 범용 모드: 낮은 지연 시간, 35,000 IOPS 이하
✅ 최대 I/O 모드: 높은 처리량, 35,000 IOPS 초과

처리량 모드 선택:
✅ 버스팅: 변동성 워크로드, 파일 시스템 크기에 비례
✅ 프로비저닝: 예측 가능한 성능, 크기와 무관한 처리량
✅ 탄력적: 자동 확장/축소, 사용한 만큼 비용

스토리지 클래스 활용:
✅ 표준: 활성 데이터, 성능 중요
✅ IA: 비활성 데이터, 비용 절감
```

#### FSx for Lustre 구성 (시험 출제)
```
배포 유형 선택:
- 스크래치: 임시 처리, 단일 AZ, 비용 효율적
- 영구: 장기 저장, 복제, 내구성 높음

성능 구성:
- 처리량: 50, 100, 200MB/s/TiB
- 스토리지 용량: 1.2TiB 단위로 증가
- 네트워크: 10Gbps 이상 권장

S3 통합:
- 데이터 리포지토리 연결
- 자동/수동 가져오기 및 내보내기
- 하이브리드 워크플로우 지원
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 Linux 기반 웹 애플리케이션을 여러 가용 영역에 걸쳐 실행하고 있습니다. 모든 인스턴스가 동일한 콘텐츠에 접근해야 하며, 파일 시스템은 자동으로 확장되어야 합니다. 가장 적합한 스토리지 솔루션은?

A) Amazon EBS 다중 연결  
B) Amazon EFS  
C) Amazon S3 with FUSE  
D) FSx for Lustre  

**정답**: B) Amazon EFS  
**해설**: EFS는 여러 가용 영역에 걸쳐 여러 EC2 인스턴스에 동시에 마운트할 수 있는 완전 관리형 NFS 파일 시스템임. 자동 확장 기능이 있어 용량 관리가 필요 없고, Linux 기반 웹 애플리케이션에 적합함

**문제 2**: 회사에서 대규모 과학적 시뮬레이션을 실행하는 HPC 클러스터를 운영하고 있습니다. 워크로드는 높은 처리량과 낮은 지연 시간이 필요하며, 결과 데이터를 S3에 저장해야 합니다. 가장 적합한 파일 시스템은?

A) Amazon EFS 최대 I/O 모드  
B) FSx for Windows File Server  
C) FSx for Lustre  
D) Amazon EBS 볼륨  

**정답**: C) FSx for Lustre  
**해설**: FSx for Lustre는 HPC 워크로드를 위해 설계된 고성능 파일 시스템으로, 수백 GB/s의 처리량과 수백만 IOPS를 제공함. S3와의 통합 기능이 있어 데이터를 쉽게 가져오고 내보낼 수 있음

### 📊 시험 대비 체크리스트
- [ ] 다양한 AWS 파일 시스템 서비스의 특징 및 차이점 이해
- [ ] EFS 성능 모드 및 처리량 모드의 특성 및 선택 기준
- [ ] EFS 스토리지 클래스 및 수명 주기 관리 방법
- [ ] FSx for Lustre의 배포 유형 및 성능 특성
- [ ] 워크로드 특성에 따른 최적 파일 시스템 선택 기준
- [ ] 파일 시스템 마운트 및 접근 방법
- [ ] 다중 AZ 가용성 및 내구성 특성

---

## 📝 핵심 정리

### 파일 시스템 선택 원칙
1. **워크로드 OS 고려**: Linux → EFS, Windows → FSx for Windows
2. **성능 요구사항 분석**: 일반 → EFS, 고성능 → FSx for Lustre
3. **가용성 요구사항**: 다중 AZ → EFS/FSx 영구, 단일 AZ → FSx 스크래치
4. **접근 패턴 파악**: 공유 접근 필요성, 동시 접근 수
5. **비용 최적화**: 접근 빈도에 따른 스토리지 클래스 선택

### EFS 성능 최적화 전략
- **범용 모드**: 대부분의 워크로드에 적합, 낮은 지연 시간
- **최대 I/O 모드**: 대규모 병렬 워크로드, 높은 IOPS
- **버스팅 처리량**: 변동성 워크로드, 비용 효율적
- **프로비저닝된 처리량**: 예측 가능한 성능, 작은 파일 시스템
- **탄력적 처리량**: 자동 확장/축소, 사용한 만큼 비용

### FSx for Lustre 활용 전략
- **스크래치 배포**: 임시 처리, 비용 최적화
- **영구 배포**: 장기 데이터, 내구성 중요
- **S3 통합**: 데이터 레이크 처리 파이프라인
- **성능 조정**: 처리량 수준 선택 (50-200MB/s/TiB)
- **클라이언트 최적화**: 병렬 I/O, 적절한 마운트 옵션

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. 여러 EC2 인스턴스에서 동시에 접근할 수 있는 AWS 파일 시스템은?
2. EFS의 두 가지 성능 모드는 무엇인가요?
3. FSx for Lustre와 S3를 통합하는 주요 이점은?

### 오늘의 학습 목표 달성도
- [ ] 공유 파일 시스템의 개념과 사용 사례 이해
- [ ] Amazon EFS의 성능 모드 및 처리량 모드 비교 분석
- [ ] FSx for Lustre의 특징 및 구성 방법 습득
- [ ] 다양한 워크로드에 적합한 파일 시스템 선택 기준 파악
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [Amazon EFS 사용 설명서](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [Amazon EFS 성능](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
- [FSx for Lustre 사용 설명서](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html)
- [AWS 스토리지 서비스 비교](https://aws.amazon.com/products/storage/)

### 📝 SAA-C03 시험 자료
- [AWS 스토리지 서비스 백서](https://d1.awsstatic.com/whitepapers/AWS%20Storage%20Services%20Whitepaper-v9.pdf)
- [EFS 성능 최적화 가이드](https://aws.amazon.com/blogs/storage/optimizing-amazon-efs-performance/)

---

## 🏠 과제 (선택사항)

### 파일 시스템 성능 비교 실습
1. **EFS 성능 모드 비교**:
   - 범용 모드와 최대 I/O 모드 파일 시스템 생성
   - 동일한 워크로드로 성능 테스트
   - 지연 시간 및 처리량 비교

2. **FSx for Lustre S3 통합**:
   - S3 버킷과 연결된 FSx for Lustre 구성
   - 데이터 가져오기 및 내보내기 테스트
   - 처리 파이프라인 구축

---

> 💡 **오늘의 핵심**: 공유 파일 시스템은 공용 사물함과 같습니다. 여러 사용자(EC2 인스턴스)가 동시에 접근하여 파일을 공유할 수 있습니다. EFS는 다양한 성능 모드와 처리량 모드를 제공하여 워크로드에 맞게 최적화할 수 있으며, FSx for Lustre는 고성능 컴퓨팅 워크로드를 위한 병렬 파일 시스템으로 S3와의 원활한 통합을 제공합니다!

> 🎯 **SAA 시험 TIP**: 다양한 AWS 파일 시스템 서비스의 특징과 적합한 사용 사례를 명확히 이해하세요. 특히 "어떤 워크로드에 어떤 파일 시스템이 적합한지"와 "EFS의 성능 모드 및 처리량 모드 선택 기준"은 시험에서 자주 출제되는 핵심 개념입니다!
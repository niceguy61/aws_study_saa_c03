# Day 2-3-5: 하이브리드 스토리지

## 📚 학습 목표
- AWS Storage Gateway의 유형별 특성 및 사용 사례 이해
- File Gateway 구성 및 활용 방법 습득
- 온프레미스-클라우드 하이브리드 스토리지 아키텍처 설계 능력 개발
- 하이브리드 스토리지 솔루션 구현 시 고려사항 파악
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## 🌉 Storage Gateway 유형별 특성 (30분)

![Storage Gateway Types](../images/storage-gateway-types.svg)

### Storage Gateway 개요

#### 하이브리드 스토리지 솔루션
```
AWS Storage Gateway 정의:
- 온프레미스 환경과 AWS 클라우드 스토리지 연결
- 로컬 캐싱으로 지연 시간 최소화
- 데이터 전송 최적화 및 압축
- 가상 머신 또는 하드웨어 어플라이언스로 배포
- 기존 애플리케이션과 워크플로우 유지

주요 이점:
- 클라우드 스토리지 비용 절감
- 온프레미스 스토리지 확장 제한 해소
- 백업 및 재해 복구 간소화
- 하이브리드 워크플로우 지원
- 기존 애플리케이션 변경 최소화
```

#### 게이트웨이 유형 비교
```
S3 File Gateway:
📊 인터페이스: NFS/SMB 파일 공유
🔄 데이터 저장: Amazon S3
🎯 사용 사례:
  - 파일 공유 및 협업
  - S3로 파일 마이그레이션
  - 백업 및 아카이브
  - 클라우드 기반 처리 파이프라인

FSx File Gateway:
📊 인터페이스: SMB 파일 공유
🔄 데이터 저장: Amazon FSx for Windows File Server
🎯 사용 사례:
  - Windows 파일 서버 확장
  - 지사 파일 공유
  - 액티브 디렉터리 통합
  - 기존 Windows 애플리케이션

Volume Gateway (캐시 모드):
📊 인터페이스: iSCSI 볼륨
🔄 데이터 저장: Amazon S3 (기본 데이터) + 로컬 캐시
🎯 사용 사례:
  - 클라우드 백업
  - 재해 복구
  - 스토리지 확장
  - 데이터 마이그레이션

Volume Gateway (저장 모드):
📊 인터페이스: iSCSI 볼륨
🔄 데이터 저장: 로컬 스토리지 (기본 데이터) + S3 백업
🎯 사용 사례:
  - 로컬 성능 우선
  - 백업 및 재해 복구
  - 기존 애플리케이션 유지

Tape Gateway:
📊 인터페이스: iSCSI VTL (가상 테이프 라이브러리)
🔄 데이터 저장: S3 (활성 테이프) + S3 Glacier (아카이브 테이프)
🎯 사용 사례:
  - 테이프 백업 대체
  - 장기 데이터 보존
  - 규정 준수 요구사항
  - 기존 백업 소프트웨어 유지
```

### 게이트웨이 아키텍처 및 작동 원리

#### S3 File Gateway 아키텍처
```
구성 요소:
1. 온프레미스 게이트웨이 VM/어플라이언스
   - NFS/SMB 파일 공유 제공
   - 로컬 캐시 관리
   - 데이터 압축 및 전송 최적화

2. AWS 클라우드 구성 요소
   - S3 버킷 (데이터 저장)
   - IAM 역할 (권한 관리)
   - CloudWatch (모니터링)

데이터 흐름:
1. 읽기 작업
   - 로컬 캐시에 있는 데이터 → 직접 제공
   - 캐시에 없는 데이터 → S3에서 가져와 캐시 후 제공

2. 쓰기 작업
   - 데이터를 로컬 캐시에 저장
   - 비동기적으로 S3에 업로드
   - 메타데이터 동기화
```

#### Volume Gateway 아키텍처
```
캐시 모드:
1. 온프레미스 구성 요소
   - iSCSI 대상 제공
   - 자주 접근하는 데이터 로컬 캐싱
   - 변경 사항 비동기적 업로드

2. AWS 클라우드 구성 요소
   - S3에 EBS 스냅샷으로 저장
   - 필요시 EBS 볼륨으로 복원 가능

저장 모드:
1. 온프레미스 구성 요소
   - iSCSI 대상 제공
   - 모든 데이터 로컬 저장
   - 스냅샷 일정에 따라 S3에 백업

2. AWS 클라우드 구성 요소
   - S3에 EBS 스냅샷으로 저장
   - 재해 복구 시 EBS 볼륨으로 복원
```

---

## 🗂️ File Gateway 구성 실습 (40분)

### 사전 준비 및 게이트웨이 배포

#### 온프레미스 환경 준비
```
하이퍼바이저 요구사항:
- VMware ESXi
- Microsoft Hyper-V
- KVM
- EC2 인스턴스 (테스트/데모용)

VM 사양 (최소 요구사항):
- 4 vCPU
- 8GB RAM
- 80GB 디스크 (게이트웨이 설치용)
- 추가 디스크 (캐시용, 최소 150GB 권장)

네트워크 요구사항:
- 포트 443 (HTTPS) 아웃바운드
- 포트 80 (HTTP) 아웃바운드 (활성화 전용)
- NFS(2049) 또는 SMB(139, 445) 인바운드
```

#### 게이트웨이 VM 배포
```
1. AWS 콘솔 → Storage Gateway
2. "게이트웨이 생성" 클릭
3. 게이트웨이 유형 선택: S3 File Gateway
4. 플랫폼 옵션 선택: VMware ESXi, Microsoft Hyper-V, KVM, EC2 등
5. 이미지 다운로드 또는 EC2 시작
6. VM 설정:
   - 4 vCPU, 8GB RAM 할당
   - 네트워크 설정 (DHCP 또는 고정 IP)
   - 캐시 디스크 추가 (150GB+)

7. 게이트웨이 활성화:
   - VM 콘솔에서 IP 주소 확인
   - AWS 콘솔에 IP 주소 입력
   - 게이트웨이 이름 지정: "demo-file-gateway"
   - 시간대 설정
   - CloudWatch 로그 그룹 설정 (선택사항)
```

#### 게이트웨이 구성
```
1. 로컬 디스크 구성:
   - 캐시 스토리지 할당 (150GB+)
   - "캐시로 구성" 클릭

2. 게이트웨이 엔드포인트 설정:
   - 퍼블릭 액세스 또는 VPC 엔드포인트
   - 리전 선택

3. S3 버킷 설정:
   - 기존 버킷 선택 또는 새 버킷 생성
   - 버킷 이름: "demo-file-gateway-bucket"
   - 버킷 리전: 게이트웨이와 동일 리전 권장

4. IAM 역할 설정:
   - 새 역할 생성 또는 기존 역할 사용
   - 필요 권한: S3 버킷 접근, CloudWatch 로그 작성
```

### 파일 공유 생성 및 접근

#### NFS 파일 공유 생성
```
1. AWS 콘솔 → Storage Gateway → 파일 공유
2. "파일 공유 생성" 클릭
3. 게이트웨이: "demo-file-gateway" 선택
4. 파일 공유 프로토콜: NFS
5. S3 버킷: "demo-file-gateway-bucket"
6. S3 접두사: "nfs-share/" (선택사항)
7. 객체 메타데이터:
   - 파일 권한 저장
   - 소유권 저장
   - 타임스탬프 저장
8. 스토리지 클래스:
   - 기본: S3 Standard
   - 수명 주기 정책 설정 (선택사항)
9. 액세스 설정:
   - 허용된 클라이언트: 192.168.1.0/24
   - 스쿼시: No Root Squash
   - 읽기/쓰기 또는 읽기 전용
10. "생성" 클릭
```

#### SMB 파일 공유 생성
```
1. AWS 콘솔 → Storage Gateway → 파일 공유
2. "파일 공유 생성" 클릭
3. 게이트웨이: "demo-file-gateway" 선택
4. 파일 공유 프로토콜: SMB
5. S3 버킷: "demo-file-gateway-bucket"
6. S3 접두사: "smb-share/" (선택사항)
7. 인증 방법:
   - Active Directory: 도메인 설정
   - 또는 게스트 액세스
8. 액세스 설정:
   - 유효한 사용자 및 그룹
   - 읽기/쓰기 또는 읽기 전용
9. "생성" 클릭
```

#### 클라이언트에서 파일 공유 마운트
```
Linux에서 NFS 마운트:
# 마운트 포인트 생성
sudo mkdir -p /mnt/nfs-gateway

# NFS 공유 마운트
sudo mount -t nfs \
  gateway-ip:/nfs-share \
  /mnt/nfs-gateway

# 자동 마운트 설정 (/etc/fstab에 추가)
gateway-ip:/nfs-share /mnt/nfs-gateway nfs defaults 0 0

Windows에서 SMB 마운트:
1. 파일 탐색기 → "네트워크 드라이브 연결"
2. 드라이브 문자 선택: Z:
3. 폴더 경로: \\gateway-ip\smb-share
4. "완료" 클릭
```

### 성능 최적화 및 모니터링

#### 캐시 성능 최적화
```
캐시 크기 최적화:
- 작업 세트의 최소 20% 크기 권장
- 자주 접근하는 데이터 기준
- 150GB 이상 권장 (최소 요구사항)

캐시 워밍업:
- 자주 사용하는 파일 미리 접근
- 스크립트로 주요 파일 주기적 접근
- 콜드 스타트 성능 저하 방지

네트워크 최적화:
- 게이트웨이와 AWS 간 충분한 대역폭
- 지연 시간 모니터링
- 업로드 버퍼 크기 조정
```

#### CloudWatch 모니터링
```
주요 모니터링 지표:
- CacheHitPercent: 캐시 효율성
- CachePercentUsed: 캐시 사용률
- CloudBytesUploaded: S3로 업로드된 데이터
- CloudBytesDownloaded: S3에서 다운로드된 데이터
- TotalCacheSize: 총 캐시 크기

경보 설정:
1. CloudWatch → 경보 → "경보 생성"
2. 지표 선택: Storage Gateway → 게이트웨이 지표
3. 조건 설정:
   - CachePercentUsed > 80%
   - CacheHitPercent < 50%
4. 알림 설정: SNS 주제
5. "경보 생성" 클릭
```

---

## 🏢 온프레미스 연동 시나리오 (25분)

### 일반적인 하이브리드 스토리지 사용 사례

#### 클라우드 백업 및 아카이브
```
시나리오:
- 온프레미스 데이터 백업을 클라우드로 이전
- 테이프 백업 인프라 대체
- 장기 보관 데이터 아카이브

아키텍처:
1. 온프레미스 구성:
   - 기존 백업 소프트웨어 유지
   - Tape Gateway 또는 Volume Gateway 배포
   - 로컬 캐시로 빠른 복구 지원

2. AWS 구성:
   - S3 Standard/S3-IA: 최근 백업
   - S3 Glacier: 장기 보관
   - S3 Glacier Deep Archive: 아카이브

이점:
- 기존 백업 워크플로우 유지
- 테이프 인프라 비용 절감
- 확장성 향상
- 내구성 개선 (11 9's)
```

#### 하이브리드 파일 공유 및 협업
```
시나리오:
- 여러 지사 간 파일 공유
- 클라우드 기반 협업
- 중앙 집중식 파일 저장소

아키텍처:
1. 각 지사:
   - File Gateway 배포
   - 로컬 NFS/SMB 공유 제공
   - 로컬 캐시로 성능 최적화

2. AWS 구성:
   - 중앙 S3 버킷
   - IAM 정책으로 접근 제어
   - S3 버전 관리로 변경 추적

이점:
- 지사 간 데이터 일관성
- 로컬 액세스 성능
- 중앙 집중식 관리
- 비용 효율적인 스토리지
```

#### 클라우드 버스팅 및 데이터 처리
```
시나리오:
- 온프레미스에서 데이터 생성
- AWS에서 데이터 처리 (분석, ML 등)
- 결과를 온프레미스로 반환

아키텍처:
1. 온프레미스:
   - File Gateway로 데이터 업로드
   - 처리 결과 로컬 액세스

2. AWS 처리 파이프라인:
   - S3에서 데이터 읽기
   - EC2, EMR, SageMaker 등으로 처리
   - 결과를 S3에 저장

이점:
- 컴퓨팅 리소스 확장성
- 데이터 전송 최적화
- 기존 워크플로우 통합
- 비용 효율적인 처리
```

### 하이브리드 스토리지 설계 고려사항

#### 네트워크 및 대역폭
```
대역폭 요구사항:
- 초기 데이터 시드: 대용량 데이터 전송
- 일일 변경량: 증분 업데이트 크기
- 복구 시나리오: 필요한 복구 시간

최적화 전략:
1. AWS Direct Connect 고려
   - 안정적인 대역폭
   - 지연 시간 감소
   - 예측 가능한 성능

2. 데이터 압축 및 중복 제거
   - 기본 제공 최적화 활용
   - 전송 데이터 양 감소

3. 대역폭 조절
   - 피크 시간 회피
   - 업로드 일정 최적화
```

#### 보안 및 규정 준수
```
데이터 보안:
1. 전송 중 암호화
   - TLS/SSL 연결
   - VPN 또는 Direct Connect

2. 저장 데이터 암호화
   - S3 서버 측 암호화
   - KMS 키 관리

3. 액세스 제어
   - IAM 정책
   - 버킷 정책
   - NFS/SMB 권한

규정 준수:
- 데이터 상주 요구사항 확인
- 감사 로깅 활성화
- 규정 준수 인증 검토 (HIPAA, PCI DSS 등)
```

#### 비용 최적화
```
스토리지 계층화:
- 자주 접근하는 데이터: S3 Standard
- 가끔 접근하는 데이터: S3-IA
- 아카이브 데이터: Glacier/Deep Archive

캐시 최적화:
- 적절한 캐시 크기 설정
- 자주 접근하는 데이터 식별
- 캐시 히트율 모니터링

데이터 수명 주기 관리:
- S3 수명 주기 정책 구성
- 오래된 데이터 자동 계층화
- 불필요한 데이터 삭제
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### Storage Gateway 유형 선택 (필수 암기)
```
게이트웨이 유형 선택 기준:
🔄 S3 File Gateway: NFS/SMB 파일 공유, S3 저장
🔄 FSx File Gateway: SMB 파일 공유, FSx 저장
🔄 Volume Gateway (캐시): iSCSI 볼륨, 데이터 주로 S3에 저장
🔄 Volume Gateway (저장): iSCSI 볼륨, 데이터 주로 로컬 저장
🔄 Tape Gateway: iSCSI VTL, 기존 백업 소프트웨어 유지

워크로드별 권장 게이트웨이:
- 파일 공유/협업: S3 File Gateway
- Windows 파일 서버: FSx File Gateway
- 클라우드 백업: Volume Gateway (캐시 모드)
- 로컬 성능 우선: Volume Gateway (저장 모드)
- 테이프 백업 대체: Tape Gateway
```

#### 하이브리드 스토리지 아키텍처 (시험 빈출)
```
하이브리드 아키텍처 패턴:
✅ 클라우드 백업: 온프레미스 → AWS (재해 복구)
✅ 클라우드 계층화: 자주 사용 데이터는 로컬, 나머지는 AWS
✅ 클라우드 버스팅: 온프레미스 데이터를 AWS에서 처리
✅ 다중 사이트 협업: 여러 위치에서 동일 데이터 접근

네트워크 고려사항:
✅ 대역폭 요구사항 계산
✅ 지연 시간 영향 평가
✅ Direct Connect vs 인터넷 VPN
✅ 데이터 전송 비용 고려
```

#### 성능 최적화 (시험 출제)
```
캐시 최적화:
- 작업 세트의 20% 이상 크기로 캐시 구성
- 자주 접근하는 데이터 식별
- 캐시 워밍업 전략 수립

네트워크 최적화:
- 충분한 대역폭 확보
- 지연 시간 최소화
- 데이터 압축 및 중복 제거 활용

모니터링 및 경보:
- 캐시 히트율 모니터링
- 업로드/다운로드 지연 추적
- 용량 계획 및 조정
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 온프레미스 파일 서버의 스토리지 용량 부족 문제를 해결하려고 합니다. 기존 애플리케이션은 SMB 프로토콜을 사용하며, 자주 접근하는 파일에 대한 빠른 액세스가 필요합니다. 가장 적합한 AWS 스토리지 솔루션은?

A) Amazon S3 + S3 File Gateway  
B) Amazon EFS + EC2 File Server  
C) Amazon FSx for Windows + FSx File Gateway  
D) Amazon S3 Glacier + Storage Gateway  

**정답**: A) Amazon S3 + S3 File Gateway  
**해설**: S3 File Gateway는 SMB 프로토콜을 지원하고, 자주 접근하는 파일을 로컬에 캐싱하여 빠른 액세스를 제공함. 기존 애플리케이션 변경 없이 온프레미스 파일 서버의 스토리지를 클라우드로 확장할 수 있음

**문제 2**: 회사에서 기존 테이프 백업 인프라를 AWS 클라우드로 마이그레이션하려고 합니다. 현재 Veritas Backup Exec을 사용 중이며, 이를 계속 사용하면서 테이프 관리 비용을 줄이고자 합니다. 가장 적합한 솔루션은?

A) S3 File Gateway + S3 Glacier  
B) Volume Gateway (캐시 모드) + EBS 스냅샷  
C) Tape Gateway + S3 Glacier  
D) AWS Backup + S3  

**정답**: C) Tape Gateway + S3 Glacier  
**해설**: Tape Gateway는 기존 백업 소프트웨어(Veritas Backup Exec 포함)와 호환되는 iSCSI 가상 테이프 라이브러리(VTL)를 제공함. 가상 테이프는 S3와 S3 Glacier에 저장되어 테이프 관리 비용을 줄이면서 기존 백업 워크플로우를 유지할 수 있음

### 📊 시험 대비 체크리스트
- [ ] Storage Gateway 유형별 특징 및 사용 사례 이해
- [ ] 각 게이트웨이 유형의 인터페이스 프로토콜 암기
- [ ] 하이브리드 스토리지 아키텍처 패턴 파악
- [ ] 캐시 및 성능 최적화 전략 이해
- [ ] 네트워크 요구사항 및 대역폭 고려사항
- [ ] 보안 및 암호화 옵션 파악
- [ ] 비용 최적화 전략 및 스토리지 계층화

---

## 📝 핵심 정리

### Storage Gateway 선택 원칙
1. **인터페이스 요구사항**: NFS/SMB → File Gateway, iSCSI → Volume/Tape Gateway
2. **데이터 위치**: 주로 클라우드 → 캐시 모드, 주로 온프레미스 → 저장 모드
3. **성능 요구사항**: 지연 시간 민감도, 처리량 요구사항
4. **기존 시스템 통합**: 백업 소프트웨어, 파일 서버, 애플리케이션
5. **비용 고려**: 스토리지 비용, 데이터 전송 비용, 하드웨어 비용

### 하이브리드 스토리지 설계 전략
- **데이터 계층화**: 자주 접근하는 데이터는 로컬, 나머지는 클라우드
- **캐시 최적화**: 작업 세트 기반 캐시 크기 설정
- **네트워크 계획**: 대역폭 요구사항 및 지연 시간 고려
- **보안 강화**: 전송 및 저장 데이터 암호화
- **비용 최적화**: 적절한 스토리지 클래스 선택 및 수명 주기 관리

### 성능 최적화 핵심 전략
- **캐시 크기 최적화**: 작업 세트의 20% 이상
- **네트워크 최적화**: Direct Connect 고려, 대역폭 확보
- **워크로드 분산**: 피크 시간 회피, 일정 최적화
- **모니터링 및 조정**: 성능 지표 추적, 필요 시 리소스 조정
- **데이터 압축**: 전송 데이터 양 최소화

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. NFS/SMB 파일 공유를 제공하고 데이터를 S3에 저장하는 Storage Gateway 유형은?
2. 기존 테이프 백업 인프라를 클라우드로 마이그레이션하기 위한 최적의 게이트웨이는?
3. Storage Gateway의 캐시 크기는 작업 세트의 최소 몇 퍼센트가 되어야 하나요?

### 오늘의 학습 목표 달성도
- [ ] AWS Storage Gateway의 유형별 특성 및 사용 사례 이해
- [ ] File Gateway 구성 및 활용 방법 습득
- [ ] 온프레미스-클라우드 하이브리드 스토리지 아키텍처 설계 능력 개발
- [ ] 하이브리드 스토리지 솔루션 구현 시 고려사항 파악
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [AWS Storage Gateway 사용 설명서](https://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html)
- [S3 File Gateway 설명서](https://docs.aws.amazon.com/storagegateway/latest/userguide/StorageGatewayConcepts.html#file-gateway-concepts)
- [Volume Gateway 설명서](https://docs.aws.amazon.com/storagegateway/latest/userguide/StorageGatewayConcepts.html#volume-gateway-concepts)
- [Tape Gateway 설명서](https://docs.aws.amazon.com/storagegateway/latest/userguide/StorageGatewayConcepts.html#tape-gateway-concepts)

### 📝 SAA-C03 시험 자료
- [AWS 하이브리드 스토리지 백서](https://d1.awsstatic.com/whitepapers/Storage/AWS%20Storage%20Services%20Whitepaper-v9.pdf)
- [Storage Gateway 모범 사례](https://aws.amazon.com/blogs/storage/best-practices-for-deploying-aws-storage-gateway/)

---

## 🏠 과제 (선택사항)

### 하이브리드 스토리지 실습
1. **File Gateway 구성**:
   - S3 File Gateway 배포
   - NFS/SMB 파일 공유 설정
   - 성능 테스트 및 최적화

2. **하이브리드 백업 솔루션 설계**:
   - 온프레미스 데이터 백업 아키텍처 설계
   - 적절한 Storage Gateway 유형 선택
   - 비용 및 성능 분석

---

> 💡 **오늘의 핵심**: AWS Storage Gateway는 온프레미스 환경과 AWS 클라우드 스토리지를 연결하는 하이브리드 솔루션입니다. 다양한 유형(File, Volume, Tape)을 제공하여 기존 애플리케이션과 워크플로우를 유지하면서 클라우드의 확장성, 내구성, 비용 효율성을 활용할 수 있습니다. 로컬 캐싱으로 성능을 최적화하고, 데이터 계층화로 비용을 절감할 수 있습니다!

> 🎯 **SAA 시험 TIP**: Storage Gateway 유형별 특징과 적합한 사용 사례를 명확히 이해하세요. 특히 "어떤 인터페이스(NFS/SMB/iSCSI)가 필요한지"와 "데이터가 주로 어디에 저장되는지(클라우드/온프레미스)"에 따른 게이트웨이 선택은 시험에서 자주 출제되는 핵심 개념입니다!
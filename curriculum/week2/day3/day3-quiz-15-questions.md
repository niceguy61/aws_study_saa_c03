# Week 2 Day 3 Quiz: 스토리지 성능 최적화 (15문항)

## 📋 퀴즈 개요
- **주제**: S3 성능 최적화, S3 고급 기능, EBS 성능 튜닝, EFS/FSx, 하이브리드 스토리지
- **문항 수**: 15문항
- **시간**: 20분
- **난이도**: SAA-C03 시험 수준
- **유형**: 선다형 (4지선다)

---

## 문제

### 1. S3 성능 최적화
회사에서 전 세계 사용자가 대용량 미디어 파일(평균 500MB)을 S3 버킷에 업로드하고 있습니다. 현재 업로드 속도가 느려 사용자 불만이 증가하고 있습니다. 가장 효과적인 성능 개선 방법은?

A) S3 버킷을 여러 리전에 복제하여 사용자별로 가까운 리전 사용

B) S3 Transfer Acceleration과 멀티파트 업로드를 함께 사용

C) CloudFront를 통해 업로드 경로 최적화

D) S3 Standard-IA 스토리지 클래스 사용으로 성능 향상

### 2. S3 스토리지 클래스 선택
온라인 교육 플랫폼에서 다음과 같은 데이터를 S3에 저장하려고 합니다:
- 현재 학기 강의 영상: 매일 접근
- 이전 학기 강의 영상: 월 1-2회 접근
- 3년 이상 된 강의 영상: 연 1-2회 접근, 즉시 재생 필요
- 졸업생 과제물: 거의 접근하지 않음, 7년 보관 후 삭제

각 데이터에 가장 적합한 스토리지 클래스 조합은?

A) Standard → Standard-IA → Glacier Flexible → Deep Archive

B) Standard → Intelligent-Tiering → Glacier Instant → Glacier Flexible

C) Standard → Standard-IA → Glacier Instant → Deep Archive

D) Intelligent-Tiering → Standard-IA → Glacier Flexible → Deep Archive

### 3. S3 멀티파트 업로드
개발팀에서 5GB 크기의 데이터베이스 백업 파일을 S3에 업로드하는 스크립트를 작성하고 있습니다. 네트워크 연결이 불안정한 환경에서 안정적인 업로드를 위한 최적의 멀티파트 업로드 구성은?

A) 파트 크기 5MB, 동시 업로드 스레드 20개

B) 파트 크기 50MB, 동시 업로드 스레드 5개

C) 파트 크기 100MB, 동시 업로드 스레드 10개

D) 파트 크기 500MB, 동시 업로드 스레드 2개

### 4. S3 수명 주기 정책
회사에서 로그 파일에 대한 다음 요구사항을 만족하는 수명 주기 정책을 구성해야 합니다:
- 생성 후 30일: 자주 분석하므로 빠른 접근 필요
- 30-90일: 가끔 참조하므로 비용 절감 필요
- 90일-1년: 규정 준수를 위해 보관, 즉시 접근 불필요
- 1년 후: 삭제

올바른 수명 주기 정책 구성은?

A) Standard (30일) → Standard-IA (90일) → Glacier Flexible (1년) → 삭제

B) Standard (30일) → Standard-IA (90일) → Glacier Instant (1년) → 삭제

C) Standard (30일) → Intelligent-Tiering (90일) → Deep Archive (1년) → 삭제

D) Standard (30일) → One Zone-IA (90일) → Glacier Flexible (1년) → 삭제

### 5. Cross-Region Replication
글로벌 전자상거래 회사에서 미국(us-east-1)의 S3 버킷을 아시아(ap-northeast-2)로 복제하려고 합니다. 다음 중 Cross-Region Replication 구성을 위한 필수 요구사항이 아닌 것은?

A) 소스 및 대상 버킷 모두에서 버전 관리 활성화

B) 복제를 위한 IAM 역할 생성 및 권한 부여

C) 소스와 대상 버킷이 동일한 스토리지 클래스 사용

D) 복제 규칙에서 복제할 객체의 접두사 또는 태그 지정

### 6. EBS 볼륨 유형 선택
다음 워크로드에 가장 적합한 EBS 볼륨 유형 조합은?
- 고성능 OLTP 데이터베이스: 일관된 20,000 IOPS 필요
- 빅데이터 분석: 500MB/s 순차 읽기 성능 필요
- 웹 서버 부팅 볼륨: 일반적인 성능, 비용 효율성 중요
- 로그 저장소: 대용량, 순차 쓰기 중심, 저비용

A) io2 → gp3 → gp3 → st1

B) io2 → st1 → gp2 → sc1

C) gp3 → st1 → gp3 → st1

D) io1 → gp3 → gp2 → sc1

### 7. EBS gp3 성능 조정
현재 gp2 볼륨(1TB)을 사용하는 데이터베이스 서버가 있습니다. 이 볼륨은 3,000 IOPS와 125MB/s 성능을 제공하고 있습니다. 데이터베이스 성능 향상을 위해 8,000 IOPS가 필요한 상황입니다. 가장 비용 효율적인 해결책은?

A) gp2 볼륨 크기를 3TB로 증가

B) gp3 볼륨으로 변경하고 8,000 IOPS 프로비저닝

C) io2 볼륨으로 변경하고 8,000 IOPS 프로비저닝

D) 여러 개의 gp2 볼륨을 RAID 0으로 구성

### 8. EBS 스냅샷 최적화
미션 크리티컬한 데이터베이스의 EBS 볼륨에서 매일 스냅샷을 생성하고 있습니다. 재해 복구 시 빠른 복원이 필요하며, 복원된 볼륨의 초기 성능 저하를 최소화해야 합니다. 가장 적합한 구성은?

A) 스냅샷 생성 시 EBS 최적화 인스턴스 사용

B) 빠른 스냅샷 복원(FSR)을 필요한 AZ에서 활성화

C) 스냅샷을 여러 리전에 복사하여 분산 저장

D) 더 큰 EBS 볼륨 크기로 스냅샷 생성

### 9. EFS 성능 모드 선택
다음 워크로드에 가장 적합한 EFS 구성은?
- 1,000개의 EC2 인스턴스에서 동시 접근
- 초당 50,000개의 파일 읽기 작업 필요
- 지연 시간보다 처리량이 더 중요
- 파일 시스템 크기: 10TB

A) 범용 성능 모드 + 버스팅 처리량 모드

B) 범용 성능 모드 + 프로비저닝된 처리량 모드

C) 최대 I/O 성능 모드 + 버스팅 처리량 모드

D) 최대 I/O 성능 모드 + 탄력적 처리량 모드

### 10. FSx for Lustre 구성
머신러닝 연구팀에서 대용량 데이터셋(100TB)을 S3에서 가져와 분석한 후 결과를 다시 S3에 저장하는 워크플로우를 구성하려고 합니다. 비용 효율성이 중요하며, 분석 작업은 일주일 정도 소요됩니다. 가장 적합한 FSx for Lustre 구성은?

A) 영구 파일 시스템 + 200MB/s/TiB 처리량

B) 스크래치 파일 시스템 + S3 데이터 리포지토리 통합

C) 영구 파일 시스템 + S3 데이터 리포지토리 통합

D) 스크래치 파일 시스템 + 수동 데이터 전송

### 11. Storage Gateway 유형 선택
다음 시나리오에 가장 적합한 Storage Gateway 유형은?

시나리오 A: Windows 파일 서버의 용량 확장, SMB 프로토콜 유지 필요
시나리오 B: 기존 Veeam 백업 소프트웨어를 사용한 클라우드 백업
시나리오 C: 온프레미스 NFS 공유를 클라우드로 확장

A) FSx File Gateway → Tape Gateway → S3 File Gateway

B) S3 File Gateway → Volume Gateway → FSx File Gateway

C) FSx File Gateway → Volume Gateway → S3 File Gateway

D) Volume Gateway → Tape Gateway → FSx File Gateway

### 12. 하이브리드 스토리지 성능 최적화
본사와 5개 지사에서 공통 파일 저장소에 접근해야 하는 상황입니다. 각 지사에서 로컬 성능이 중요하며, 중앙 집중식 관리가 필요합니다. 다음 중 가장 적합한 아키텍처는?

A) 각 지사에 EFS 마운트, 본사에 중앙 EFS 파일 시스템

B) 각 지사에 S3 File Gateway, 중앙 S3 버킷

C) 본사에만 파일 서버, 지사는 VPN으로 접근

D) 각 지사에 독립적인 파일 서버, 수동 동기화

### 13. S3 Select 활용
빅데이터 분석팀에서 S3에 저장된 대용량 CSV 파일(각 10GB)에서 특정 조건의 데이터만 추출하여 분석하고 있습니다. 현재 전체 파일을 다운로드한 후 필터링하고 있어 시간과 비용이 많이 소요됩니다. 가장 효율적인 개선 방법은?

A) 파일을 더 작은 크기로 분할하여 저장

B) S3 Select를 사용하여 서버 측에서 필터링

C) ElastiCache를 사용하여 자주 사용하는 데이터 캐싱

D) Athena를 사용하여 쿼리 기반 분석

### 14. 스토리지 비용 최적화
스타트업에서 다음과 같은 데이터를 S3에 저장하고 있습니다:
- 사용자 업로드 이미지: 처음 30일간 자주 접근, 이후 접근 패턴 예측 불가
- 애플리케이션 로그: 생성 후 7일간 분석, 이후 90일간 보관, 그 후 삭제
- 백업 데이터: 월 1회 정도 접근, 즉시 복원 필요

비용을 최소화하면서 요구사항을 만족하는 스토리지 전략은?

A) 모든 데이터를 Intelligent-Tiering으로 저장

B) 이미지: Intelligent-Tiering, 로그: Standard→IA→삭제, 백업: Standard-IA

C) 이미지: Standard→Standard-IA, 로그: Standard→Glacier→삭제, 백업: Glacier Instant

D) 이미지: Intelligent-Tiering, 로그: Standard→Standard-IA→삭제, 백업: Standard-IA

### 15. 통합 시나리오
글로벌 제조업체에서 다음 요구사항을 만족하는 스토리지 아키텍처를 설계해야 합니다:
- 본사(한국): 설계 파일 원본 저장, 높은 성능 필요
- 해외 공장 3곳: 설계 파일 공유, 로컬 성능 중요
- 백업: 모든 데이터를 클라우드에 안전하게 보관
- 규정: 특정 데이터는 한국 내 보관 필요

가장 적합한 아키텍처는?

A) 본사: EFS, 해외: EFS 마운트, 백업: EFS 백업

B) 본사: FSx for Lustre, 해외: S3 File Gateway, 백업: S3 + Glacier

C) 본사: S3 File Gateway, 해외: S3 File Gateway, 백업: Cross-Region Replication

D) 본사: 온프레미스 NAS + S3 File Gateway, 해외: S3 File Gateway, 백업: S3 + 수명주기 정책
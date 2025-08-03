# 📚 Day 5-2: 전체 도메인 통합 복습 (2부)

## 📚 학습 목표
- 고성능 아키텍처 설계 및 비용 최적화 도메인 통합 정리
- 4개 도메인 간 상호 연관성 및 트레이드오프 완전 이해
- 실제 시험 문제 유형별 통합적 접근 전략 습득

---

## ⚡ 도메인 3: 고성능 아키텍처 설계 (24%)

### 3.1 고성능 확장 가능한 스토리지 솔루션
```mermaid
graph TB
    A[스토리지 성능 요구사항] --> B[블록 스토리지]
    A --> C[파일 스토리지]
    A --> D[객체 스토리지]
    
    B --> B1[EBS gp3: 범용 SSD]
    B --> B2[EBS io2: 고성능 SSD]
    B --> B3[Instance Store: 임시 고성능]
    
    C --> C1[EFS: 확장 가능한 파일 시스템]
    C --> C2[FSx: 고성능 파일 시스템]
    
    D --> D1[S3 Standard: 자주 액세스]
    D --> D2[S3 Transfer Acceleration]
    D --> D3[CloudFront: 글로벌 캐싱]
```

**핵심 서비스 매핑:**
```
EBS 볼륨 유형별 성능:
✅ gp3: 3,000-16,000 IOPS, 125-1,000 MB/s
✅ io2: 최대 64,000 IOPS, 1,000 MB/s
✅ st1: 처리량 최적화 HDD (500 MB/s)
✅ sc1: 콜드 HDD (250 MB/s)

파일 시스템 성능:
✅ EFS: 확장 가능, 다중 AZ 액세스
✅ FSx for Lustre: HPC 워크로드 (수백 GB/s)
✅ FSx for Windows: Windows 환경 최적화
```

### 3.2 고성능 탄력적인 컴퓨팅 솔루션
**인스턴스 유형별 최적화:**
```
컴퓨팅 최적화 (C 패밀리):
✅ C6i: 최신 Intel 프로세서, 최대 3.5GHz
✅ C5n: 100Gbps 네트워킹 지원
✅ 적용: HPC, 과학 모델링, 게임 서버

메모리 최적화 (R 패밀리):
✅ R6i: 최대 1,024GB 메모리
✅ X1e: 최대 3,904GB 메모리
✅ 적용: 인메모리 DB, 빅데이터 분석

가속 컴퓨팅 (P, G 패밀리):
✅ P4: NVIDIA A100 GPU (AI/ML)
✅ G4: NVIDIA T4 GPU (그래픽 워크로드)
✅ 적용: 머신러닝, 비디오 처리
```

### 3.3 고성능 데이터베이스 솔루션
```mermaid
graph LR
    A[데이터베이스 성능 요구사항] --> B{워크로드 유형}
    
    B --> C[OLTP]
    B --> D[OLAP]
    B --> E[NoSQL]
    
    C --> C1[RDS: Multi-AZ, 읽기 복제본]
    C --> C2[Aurora: 5배 MySQL 성능]
    
    D --> D1[Redshift: 페타바이트 분석]
    D --> D2[EMR: 빅데이터 처리]
    
    E --> E1[DynamoDB: 밀리초 지연시간]
    E --> E2[ElastiCache: 마이크로초 지연시간]
```

### 3.4 고성능 네트워크 아키텍처
**네트워크 최적화 전략:**
```
Enhanced Networking:
✅ SR-IOV: 하드웨어 가상화 우회
✅ DPDK: 커널 우회 패킷 처리
✅ 지원 인스턴스: C5, M5, R5 등 최신 세대

배치 그룹 활용:
✅ Cluster: 10Gbps 네트워크, 낮은 지연시간
✅ Partition: 하드웨어 장애 격리
✅ Spread: 최대 가용성 (AZ당 7개 제한)

글로벌 네트워크 가속:
✅ CloudFront: 엣지 로케이션 캐싱
✅ Global Accelerator: Anycast IP 라우팅
✅ Direct Connect: 전용 네트워크 연결
```

---

## 💰 도메인 4: 비용 최적화 아키텍처 설계 (20%)

### 4.1 비용에 최적화된 스토리지 솔루션
**S3 스토리지 클래스 최적화:**
```mermaid
graph TB
    A[데이터 액세스 패턴] --> B{액세스 빈도}
    
    B --> C[자주 액세스]
    B --> D[가끔 액세스]
    B --> E[거의 액세스 안함]
    
    C --> C1[S3 Standard: $0.023/GB]
    D --> D1[S3 IA: $0.0125/GB]
    D --> D2[S3 One Zone-IA: $0.01/GB]
    E --> E1[S3 Glacier: $0.004/GB]
    E --> E2[S3 Deep Archive: $0.00099/GB]
```

### 4.2 비용에 최적화된 컴퓨팅 솔루션
**구매 옵션별 비용 비교:**
```
On-Demand vs Reserved vs Spot:

예시: m5.large (1년 사용)
- On-Demand: $0.096/시간 × 8,760시간 = $841
- Reserved (1년): $0.057/시간 × 8,760시간 = $499 (41% 절약)
- Spot Instance: $0.029/시간 × 8,760시간 = $254 (70% 절약)

Savings Plans:
✅ Compute Savings Plans: 최대 66% 할인
✅ EC2 Instance Savings Plans: 최대 72% 할인
✅ 1년 vs 3년: 3년이 더 높은 할인율
```

### 4.3 비용에 최적화된 데이터베이스 솔루션
**데이터베이스 비용 최적화:**
```
RDS 최적화:
✅ Reserved Instances: 최대 69% 할인
✅ Aurora Serverless: 사용량 기반 과금
✅ 읽기 복제본: 읽기 부하 분산으로 성능 향상

DynamoDB 최적화:
✅ On-Demand vs Provisioned 모드 선택
✅ DynamoDB Accelerator (DAX): 캐싱으로 비용 절감
✅ 글로벌 테이블: 리전별 복제 비용 고려
```

### 4.4 비용에 최적화된 네트워크 아키텍처
**데이터 전송 비용 최적화:**
```
비용 절감 전략:
✅ VPC Endpoints: AWS 서비스 접근 시 데이터 전송 비용 제거
✅ CloudFront: 오리진 서버 부하 감소 및 대역폭 비용 절감
✅ 같은 AZ 배치: AZ 간 데이터 전송 비용 ($0.01/GB) 제거
✅ Direct Connect: 대용량 데이터 전송 시 비용 효율적
```

---

## 🔄 4개 도메인 통합 시나리오

### 실제 시험 문제 유형: 전자상거래 플랫폼
```
시나리오: 글로벌 전자상거래 회사에서 다음 요구사항을 만족하는 
아키텍처를 설계해야 합니다.

요구사항:
- 전 세계 사용자 대상 (성능)
- 99.99% 가용성 (복원력)
- PCI DSS 준수 (보안)
- 월 AWS 비용 $50,000 이하 (비용)

통합 솔루션:
1. 보안: WAF + Shield + VPC + 암호화
2. 복원력: Multi-AZ + Auto Scaling + 백업
3. 성능: CloudFront + ElastiCache + 최적화된 인스턴스
4. 비용: Reserved Instances + Spot + S3 Intelligent Tiering
```

### 도메인 간 트레이드오프 매트릭스
```mermaid
graph TB
    A[보안 강화] --> A1[성능 영향: 암호화 오버헤드]
    A --> A2[비용 증가: 보안 서비스 추가]
    
    B[고가용성] --> B1[성능 영향: 지연시간 증가]
    B --> B2[비용 증가: Multi-AZ 구성]
    
    C[성능 최적화] --> C1[보안 위험: 캐싱 데이터 노출]
    C --> C2[비용 증가: 고성능 인스턴스]
    
    D[비용 절감] --> D1[성능 저하: 저사양 인스턴스]
    D --> D2[가용성 위험: 단일 AZ 배치]
```

---

## 🎯 통합 문제 해결 전략

### 1. 요구사항 우선순위 매트릭스
```
우선순위 결정 기준:
1. 비즈니스 크리티컬 (생명, 안전, 법적 요구사항)
2. 고객 경험 (성능, 가용성)
3. 운영 효율성 (자동화, 모니터링)
4. 비용 효율성 (TCO 최적화)

예시 - 금융 서비스:
1순위: 보안 (규정 준수)
2순위: 복원력 (서비스 중단 방지)
3순위: 성능 (고객 경험)
4순위: 비용 (수익성)
```

### 2. 아키텍처 의사결정 프레임워크
```mermaid
graph TB
    A[비즈니스 요구사항] --> B[기술적 제약사항]
    B --> C[아키텍처 옵션 도출]
    C --> D[4개 도메인 평가]
    D --> E[트레이드오프 분석]
    E --> F[최적 솔루션 선택]
    F --> G[구현 계획]
    G --> H[지속적 최적화]
```

---

## 📝 통합 실습 문제

### 문제 1: 미디어 스트리밍 서비스
**시나리오**: 넷플릭스와 같은 글로벌 스트리밍 서비스 설계

**요구사항**:
- 전 세계 1억 사용자
- 4K 동영상 스트리밍
- 99.9% 가용성
- 개인화 추천 시스템
- 월 예산 $10M

**해결 접근법**:
1. **성능**: CloudFront + S3 + MediaConvert
2. **복원력**: Multi-Region + Auto Scaling
3. **보안**: DRM + WAF + 암호화
4. **비용**: Reserved Instances + S3 Intelligent Tiering

### 문제 2: IoT 데이터 플랫폼
**시나리오**: 스마트 시티 IoT 데이터 수집 및 분석 플랫폼

**요구사항**:
- 초당 100만 메시지 처리
- 실시간 분석 및 알림
- 데이터 보존 5년
- 99.99% 가용성
- 비용 효율적 운영

**해결 접근법**:
1. **성능**: Kinesis + Lambda + DynamoDB
2. **복원력**: Multi-AZ + 자동 백업
3. **보안**: IoT Device Management + 암호화
4. **비용**: Serverless + S3 Lifecycle

---

## 🎯 시험 최종 준비 전략

### 핵심 암기 사항 체크리스트
```
보안 (30%):
□ IAM 정책 구조 및 최소 권한 원칙
□ VPC 보안 그룹 vs NACL 차이점
□ 암호화 옵션: KMS, CloudHSM, SSL/TLS
□ 보안 서비스: WAF, Shield, GuardDuty

복원력 (26%):
□ Multi-AZ vs 읽기 복제본 차이점
□ Auto Scaling 정책 유형
□ DR 전략: RTO/RPO 기준
□ 백업 서비스: AWS Backup, 스냅샷

성능 (24%):
□ 인스턴스 유형별 특성 및 적용 사례
□ 스토리지 성능: IOPS, 처리량
□ 캐싱 전략: ElastiCache, CloudFront
□ 네트워크 최적화: Enhanced Networking

비용 (20%):
□ 구매 옵션: On-Demand, Reserved, Spot
□ S3 스토리지 클래스별 비용
□ 데이터 전송 비용 구조
□ 비용 모니터링 도구
```

### 시험 당일 전략
```
시간 관리:
- 1차 풀이: 90분 (쉬운 문제 우선)
- 2차 검토: 30분 (어려운 문제 재검토)
- 최종 확인: 10분

문제 접근법:
1. 요구사항 키워드 식별
2. 제외 옵션 먼저 제거
3. 남은 옵션 중 최적해 선택
4. 확신이 없으면 일단 답 선택 후 마킹

주의사항:
- 문제를 끝까지 읽기
- "가장 적절한", "최소 비용" 등 키워드 주의
- AWS 모범 사례 기준으로 판단
```

---

## 💡 실무 연결 및 지속 학습

### 자격증 취득 후 학습 방향
1. **실무 경험**: 실제 프로젝트에 학습 내용 적용
2. **고급 자격증**: Solutions Architect Professional
3. **전문 분야**: Security, DevOps, Data Analytics
4. **최신 기술**: 서버리스, 컨테이너, AI/ML

### AWS 생태계 지속 학습
- AWS re:Invent 세션 시청
- AWS 블로그 및 백서 정기 구독
- 커뮤니티 참여 (AWS User Group)
- 실습 환경 구축 및 실험

---

## 🔗 최종 참고 자료

### 시험 직전 체크리스트
- [ ] 4개 도메인 핵심 개념 암기 완료
- [ ] 주요 AWS 서비스 특성 및 사용 사례 숙지
- [ ] 실제 문제 풀이 경험 충분히 축적
- [ ] 시간 관리 전략 수립 완료
- [ ] 시험 환경 및 절차 숙지

### 추천 마지막 복습 자료
- [AWS SAA-C03 샘플 문제](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Sample-Questions.pdf)
- [AWS 서비스 개요](https://aws.amazon.com/products/)
- [Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

---

> 🎯 **2부 핵심**: 성능과 비용은 상충 관계에 있지만, 적절한 균형점을 찾는 것이 솔루션 아키텍트의 핵심 역량입니다!

> 🚀 **최종 메시지**: 4개 도메인을 독립적으로 보지 말고, 실제 비즈니스 시나리오에서 통합적으로 적용하는 사고력을 기르세요!
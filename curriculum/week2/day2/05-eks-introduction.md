# ![EKS](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Containers/32/Arch_Amazon-Elastic-Kubernetes-Service_32.svg) Day 2-2-5: EKS 소개

## 📚 학습 목표
- Kubernetes 기본 개념 이해 (SAA 시험 범위)
- Amazon EKS의 핵심 특징 및 AWS 통합 이해
- ECS vs EKS 비교 및 선택 기준 습득
- **SAA-C03 시험 관련**: 복원력 아키텍처 설계 도메인 (26%) 핵심 개념

---

## 🚢 Kubernetes 기본 개념 - "구글의 15년 노하우가 오픈소스로" (30분)

![Kubernetes Architecture](../images/kubernetes-architecture.svg)

### Kubernetes 소개 - "Borg에서 Kubernetes까지의 여정"

#### Kubernetes란? - SAA 시험 관점에서
```
정의:
- 컨테이너화된 애플리케이션의 배포, 확장, 관리를 자동화하는 오픈소스 플랫폼
- Google에서 개발 및 오픈소스화 (2014년)
- 컨테이너 오케스트레이션의 사실상 표준

SAA 시험에서 중요한 특징:
✅ 선언적 구성: "원하는 상태"만 정의하면 시스템이 자동 조정
✅ 자동 복구: 장애 감지 및 자동 복구 (고가용성)
✅ 수평적 확장: 트래픽에 따른 자동 확장 (확장성)
✅ 서비스 디스커버리: 동적 서비스 검색 및 로드 밸런싱
✅ 무중단 배포: 롤링 업데이트 및 롤백
✅ 멀티 클라우드 지원: 클라우드 중립적 (이식성)
```

#### Kubernetes 핵심 구성 요소 (SAA 필수)
```
컨트롤 플레인 (Control Plane):
- API Server: 모든 요청의 진입점
- etcd: 클러스터 상태 저장소
- Scheduler: Pod 배치 결정
- Controller Manager: 상태 관리

워커 노드 (Worker Node):
- kubelet: Pod 실행 관리
- kube-proxy: 네트워크 관리
- Container Runtime: 컨테이너 실행

기본 객체:
- Pod: 최소 배포 단위 (1개 이상 컨테이너)
- Service: Pod 집합에 대한 접근점
- Deployment: Pod 관리 및 업데이트
- Namespace: 리소스 격리
```

### 📊 컨테이너 오케스트레이션 비교 (SAA 관점)
```
Kubernetes:
✅ 강력한 기능, 대규모 확장성
✅ 멀티 클라우드 지원
✅ 풍부한 생태계
❌ 복잡한 설정, 높은 학습 곡선

Docker Swarm:
✅ 간단한 설정
❌ 제한된 기능, 확장성 부족

Amazon ECS:
✅ AWS 통합, 간단한 관리
❌ AWS 종속적, 제한된 기능
```

> 📖 **더 자세한 Kubernetes 학습**: [Kubernetes 심화 가이드](./eks-advanced-guide.md)를 참고하세요.

---

## 🌐 Amazon EKS 개요 (20분)

### EKS란? - AWS의 관리형 Kubernetes 서비스

#### EKS 핵심 특징 (SAA 시험 관점)
```
EKS = Elastic Kubernetes Service
- AWS에서 제공하는 완전 관리형 Kubernetes 서비스
- 컨트롤 플레인을 AWS가 관리 (고가용성, 자동 업데이트)
- 표준 Kubernetes API 제공 (멀티 클라우드 호환)

SAA 시험에서 중요한 특징:
✅ 관리형 컨트롤 플레인: AWS가 마스터 노드 관리
✅ 다중 AZ 배포: 고가용성 보장
✅ AWS 서비스 통합: IAM, VPC, ELB, CloudWatch
✅ 자동 업데이트: 보안 패치 및 버전 업그레이드
✅ 표준 Kubernetes: 벤더 락인 없음
```

#### EKS 아키텍처 (간단 버전)
```
EKS 구성:
1. 컨트롤 플레인 (AWS 관리)
   - 다중 AZ에 분산 배치
   - API Server, etcd, Scheduler 포함
   - 고가용성 및 자동 복구

2. 워커 노드 (고객 관리)
   - EC2 인스턴스 또는 Fargate
   - 실제 애플리케이션 Pod 실행
   - Auto Scaling 지원

3. 네트워킹
   - VPC CNI: 각 Pod에 VPC IP 할당
   - 보안 그룹을 Pod에 직접 적용 가능
   - AWS Load Balancer 통합
```

#### EKS 배포 옵션 (SAA 필수)
```
EC2 노드 그룹:
✅ 완전한 제어권
✅ 다양한 인스턴스 유형
✅ 비용 최적화 (예약 인스턴스, 스팟)
❌ 노드 관리 책임

Fargate:
✅ 서버리스 (노드 관리 불필요)
✅ Pod 수준 격리
✅ 간편한 운영
❌ 제한된 커스터마이징
❌ 상대적으로 높은 비용
```

> 📖 **EKS 심화 학습**: [EKS 상세 가이드](./eks-advanced-guide.md)에서 클러스터 생성, 네트워킹, 보안 등을 자세히 다룹니다.

---

## 🛠️ EKS 기본 개념 실습 (15분)

### EKS 클러스터 구성 요소 확인

#### AWS 콘솔에서 EKS 둘러보기
```
1. AWS 콘솔 → EKS 서비스 접속
2. 기존 클러스터 확인 (있는 경우)
3. 클러스터 생성 화면 둘러보기:
   - 클러스터 구성 옵션
   - 네트워킹 설정
   - 로깅 옵션
   - 노드 그룹 vs Fargate 선택

주요 확인 사항:
✅ 컨트롤 플레인은 AWS가 관리
✅ 다중 AZ 배포 옵션
✅ VPC 및 서브넷 선택
✅ IAM 역할 연결 필요
✅ 노드 그룹 구성 옵션
```

#### EKS 비용 구조 이해
```
EKS 비용 구성:
1. 컨트롤 플레인: $0.10/시간 ($73/월)
2. 워커 노드:
   - EC2: 인스턴스 비용
   - Fargate: vCPU/메모리 사용량 기준
3. 추가 비용:
   - EBS 볼륨 (노드 스토리지)
   - 로드 밸런서
   - 데이터 전송

비용 최적화 팁:
✅ 스팟 인스턴스 활용
✅ 적절한 인스턴스 크기 선택
✅ 불필요한 노드 그룹 정리
✅ Fargate vs EC2 비용 비교
```

> 📖 **EKS 실습 가이드**: [EKS 클러스터 생성 및 관리](./eks-advanced-guide.md#실습)에서 단계별 실습을 진행할 수 있습니다.

---

## 🔄 ECS vs EKS: 언제 무엇을 선택할까? (30분)

### 📊 상세 비교 분석 - SAA 시험 핵심

#### 1. 관리 복잡성 비교
```
ECS (간단함):
✅ AWS 콘솔에서 직관적 설정
✅ 작업 정의만 작성하면 됨
✅ AWS 서비스와 자동 통합
✅ 학습 곡선 낮음 (1-2주)
❌ 제한된 고급 기능

EKS (복잡함):
✅ 강력한 오케스트레이션 기능
✅ 풍부한 생태계 (Helm, Istio 등)
✅ 세밀한 제어 가능
❌ 높은 학습 곡선 (2-3개월)
❌ Kubernetes 전문 지식 필요
```

#### 2. 비용 구조 상세 비교
```
💰 ECS 비용 구조:
- 서비스 비용: $0 (무료)
- EC2 시작 유형: EC2 인스턴스 비용만
- Fargate: vCPU $0.04048/시간, 메모리 $0.004445/GB/시간
- 예시: t3.medium 2대 = 월 $60

💰 EKS 비용 구조:
- 클러스터 비용: $0.10/시간 = 월 $73
- 노드 비용: EC2 또는 Fargate 동일
- 추가 비용: EBS, ALB, 데이터 전송
- 예시: t3.medium 2대 + 클러스터 = 월 $133

💡 비용 분기점:
- 소규모 (1-5 서비스): ECS가 저렴
- 대규모 (20+ 서비스): EKS가 효율적
```

#### 3. 확장성 및 성능 비교
```
📈 ECS 확장성:
- 서비스당 최대 1,000개 작업
- 클러스터당 최대 5,000개 인스턴스
- Auto Scaling 지원 (기본적)
- 적합: 중소규모 애플리케이션

📈 EKS 확장성:
- 클러스터당 최대 5,000개 노드
- 노드당 최대 110개 Pod
- 고급 스케줄링 및 리소스 관리
- 적합: 대규모 마이크로서비스
```

#### 4. 이식성 및 벤더 락인
```
🔒 ECS (AWS 종속):
- AWS 전용 API 및 도구
- 다른 클라우드로 이전 어려움
- AWS 서비스와 긴밀한 통합
- 장점: 깊은 AWS 통합
- 단점: 벤더 락인 위험

🌐 EKS (클라우드 중립):
- 표준 Kubernetes API
- 다른 클라우드로 이전 용이
- 멀티 클라우드 전략 지원
- 장점: 이식성, 표준 준수
- 단점: AWS 특화 기능 제한적
```

### 🎯 선택 기준 매트릭스 (SAA 시험 필수)

#### ECS 선택 시나리오
```
✅ ECS를 선택해야 하는 경우:

1. 비용 최적화가 최우선
   - 예: 스타트업, 소규모 프로젝트
   - 클러스터 관리 비용 $73/월 절약

2. AWS 중심 아키텍처
   - 예: RDS, S3, Lambda와 긴밀한 통합 필요
   - AWS 서비스 간 네이티브 통합 활용

3. 간단한 컨테이너 워크로드
   - 예: 웹 애플리케이션, REST API
   - 복잡한 오케스트레이션 불필요

4. 빠른 시작이 중요
   - 예: MVP, 프로토타입
   - 학습 곡선 최소화

5. AWS 전문 팀
   - 예: AWS 인증 보유 팀
   - Kubernetes 경험 부족
```

#### EKS 선택 시나리오
```
✅ EKS를 선택해야 하는 경우:

1. 멀티 클라우드/하이브리드 전략
   - 예: AWS + Azure + GCP 사용
   - 벤더 락인 회피 필요

2. 복잡한 마이크로서비스 아키텍처
   - 예: 50+ 마이크로서비스
   - 서비스 메시, 복잡한 네트워킹 필요

3. 기존 Kubernetes 투자
   - 예: 온프레미스 Kubernetes 운영 중
   - 기존 YAML, Helm 차트 재사용

4. 고급 배포 전략 필요
   - 예: Canary, Blue/Green, A/B 테스팅
   - GitOps 워크플로우

5. 규제 준수 요구사항
   - 예: 금융, 의료 분야
   - 세밀한 보안 제어 필요

6. 오픈소스 생태계 활용
   - 예: Prometheus, Grafana, Istio
   - CNCF 도구 체인 사용
```

### 🔄 마이그레이션 전략

#### ECS → EKS 마이그레이션
```
단계별 접근:
1. 컨테이너 이미지 재사용 (변경 없음)
2. ECS 작업 정의 → Kubernetes Deployment 변환
3. ECS 서비스 → Kubernetes Service 변환
4. ALB → Kubernetes Ingress 변환
5. IAM 역할 → Kubernetes ServiceAccount 변환

예상 기간: 3-6개월 (서비스 규모에 따라)
비용 증가: 초기 20-30% (학습 곡선 포함)
```

#### EKS → ECS 마이그레이션
```
고려사항:
✅ 가능: 기본적인 컨테이너 워크로드
❌ 어려움: 복잡한 Kubernetes 기능 사용 시
- StatefulSet, DaemonSet
- 커스텀 리소스 (CRD)
- 서비스 메시 (Istio)
- 고급 네트워킹 정책

권장: 신규 서비스만 ECS로 개발
```

### 📋 의사결정 체크리스트

#### 프로젝트 평가 질문
```
1. 예산 제약이 있는가?
   - Yes → ECS 고려
   - No → 다음 질문

2. 멀티 클라우드 전략인가?
   - Yes → EKS 선택
   - No → 다음 질문

3. 마이크로서비스 개수는?
   - 10개 미만 → ECS 고려
   - 20개 이상 → EKS 고려

4. 팀의 Kubernetes 경험은?
   - 없음 → ECS 고려
   - 있음 → EKS 고려

5. 고급 배포 전략이 필요한가?
   - Yes → EKS 선택
   - No → ECS 고려
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념 (필수 암기)

#### ECS vs EKS 선택 기준
```
🚢 ECS 선택 시나리오:
- AWS 중심 아키텍처
- 간단한 컨테이너 워크로드
- 비용 최적화 우선
- 빠른 시작 필요
- AWS 전문 팀

🚢 EKS 선택 시나리오:
- 멀티 클라우드/하이브리드 전략
- 복잡한 마이크로서비스 아키텍처
- 기존 Kubernetes 경험
- 고급 배포 전략 필요
- 오픈소스 생태계 활용
```

#### EKS 핵심 특징 (시험 출제)
```
✅ 관리형 컨트롤 플레인: AWS가 마스터 노드 관리
✅ 다중 AZ 고가용성: 자동 장애 조치
✅ VPC CNI: Pod에 VPC IP 직접 할당
✅ IAM 통합: AWS IAM으로 인증
✅ 표준 Kubernetes API: 벤더 락인 없음
✅ 자동 업데이트: 보안 패치 자동 적용
```

### 🔍 시험 문제 유형 예시

**문제**: 회사에서 온프레미스 Kubernetes 클러스터를 AWS로 마이그레이션하려고 합니다. 기존 Kubernetes 매니페스트와 Helm 차트를 최대한 재사용하면서 AWS 서비스와 통합하려고 합니다. 가장 적합한 솔루션은?

A) Amazon ECS with Fargate  
B) Amazon EKS with EC2 노드  
C) AWS Batch  
D) Amazon EC2 with Docker Swarm  

**정답**: B) Amazon EKS with EC2 노드  
**해설**: 기존 Kubernetes 자산을 재사용하려면 표준 Kubernetes API를 제공하는 EKS가 적합. ECS는 AWS 전용 API를 사용하므로 기존 매니페스트를 재사용할 수 없음

### 📊 SAA 시험 대비 체크리스트
- [ ] ECS vs EKS 선택 기준 숙지
- [ ] EKS 관리형 컨트롤 플레인 개념
- [ ] EKS 네트워킹 (VPC CNI) 이해
- [ ] EKS 보안 (IAM + RBAC) 개념
- [ ] EKS 비용 구조 ($73/월 + 노드 비용)
- [ ] Kubernetes 기본 객체 (Pod, Service, Deployment)

---

## 📝 핵심 정리

### SAA 관점에서의 핵심 개념
1. **EKS = 관리형 Kubernetes**: AWS가 컨트롤 플레인 관리
2. **표준 호환성**: 표준 Kubernetes API 제공
3. **AWS 통합**: IAM, VPC, ELB 등과 네이티브 통합
4. **선택 기준**: 멀티 클라우드 vs AWS 중심, 복잡성 vs 단순성

### 실무 적용 포인트
- **마이그레이션**: 온프레미스 Kubernetes → EKS
- **하이브리드**: 온프레미스 + AWS EKS 연동
- **멀티 클라우드**: AWS EKS + GKE + AKS 통합 관리

---

## 📖 추가 학습 자료

### 🏢 AWS 공식 문서 (SAA 범위)
- [Amazon EKS 개요](https://aws.amazon.com/eks/)
- [EKS vs ECS 비교](https://aws.amazon.com/blogs/containers/amazon-ecs-vs-amazon-eks-making-sense-of-aws-container-services/)

### 📚 심화 학습
> 📖 **더 자세한 학습**: [EKS 심화 가이드](./eks-advanced-guide.md)에서 클러스터 생성, 네트워킹, 보안, 모니터링 등을 상세히 다룹니다.

---

## 🏠 과제 (선택사항)

### EKS 개념 정리
1. **비교 분석**: ECS vs EKS 장단점 정리
2. **시나리오 분석**: 주어진 요구사항에 따른 서비스 선택
3. **비용 계산**: ECS vs EKS 비용 비교 (동일한 워크로드 기준)

---

> 💡 **SAA 핵심**: EKS는 표준 Kubernetes를 AWS에서 관리형으로 제공하는 서비스입니다. 멀티 클라우드 전략이나 기존 Kubernetes 경험이 있을 때 선택하며, 단순한 컨테이너 워크로드라면 ECS가 더 적합합니다.

> 🎯 **시험 TIP**: "멀티 클라우드", "기존 Kubernetes", "표준 API"가 나오면 EKS를, "AWS 통합", "간단한 설정", "비용 최적화"가 나오면 ECS를 선택하세요!
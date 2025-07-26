# Day 2-2-5: EKS 소개

## 📚 학습 목표
- Kubernetes의 기본 개념과 아키텍처 이해
- Amazon EKS(Elastic Kubernetes Service)의 핵심 기능 및 이점 파악
- EKS 클러스터 생성 및 기본 구성 방법 습득
- ECS와 EKS의 차이점 및 적합한 사용 사례 분석
- **SAA-C03 시험 관련**: 복원력 아키텍처 설계 도메인 (26%) 핵심 개념

---

## 🚢 Kubernetes 기본 개념 - "구글의 15년 노하우가 오픈소스로" (30분)

![Kubernetes Architecture](../images/kubernetes-architecture.svg)

### Kubernetes 소개 - "Borg에서 Kubernetes까지의 여정"

#### Kubernetes란? - 구글의 내부 시스템이 세상을 바꾸다
```
역사적 배경:
2003년 - Google Borg 시스템 개발
- 구글 내부에서 수십억 개 컨테이너 관리
- Gmail, YouTube, Search 등 모든 서비스 운영
- 15년간 축적된 대규모 시스템 운영 노하우

2014년 - Kubernetes 오픈소스 공개
"우리가 15년간 배운 것을 세상과 공유하고 싶었습니다. 
모든 회사가 구글처럼 인프라를 운영할 수 있도록 말이죠."
- 조 베다(Joe Beda), Kubernetes 공동 창시자

정의:
- 컨테이너화된 애플리케이션의 배포, 확장, 관리를 자동화하는 오픈소스 플랫폼
- Google에서 개발 및 오픈소스화 (2014년)
- Cloud Native Computing Foundation(CNCF)의 대표 프로젝트
- 컨테이너 오케스트레이션의 사실상 표준

학술적 근거:
- 분산 시스템 이론: "Distributed Systems: Principles and Paradigms" (Tanenbaum, 2016)
- 컨테이너 오케스트레이션 논문: "Large-scale cluster management at Google with Borg" (2015)
- 마이크로서비스 아키텍처: "Building Microservices" (Sam Newman, 2015)

주요 특징:
- 선언적 구성 (Declarative Configuration): "원하는 상태"만 정의
- 자동 복구 (Self-healing): 장애 감지 및 자동 복구
- 수평적 확장 (Horizontal Scaling): 트래픽에 따른 자동 확장
- 서비스 디스커버리 및 로드 밸런싱: 동적 서비스 검색
- 자동화된 롤아웃 및 롤백: 무중단 배포
- 시크릿 및 구성 관리: 보안 정보 안전 관리
- 스토리지 오케스트레이션: 다양한 스토리지 시스템 통합

구글의 영향력:
- 2015년: Docker와 함께 컨테이너 생태계 주도
- 2016년: CNCF 설립, 중립적 거버넌스 구축
- 2017년: 모든 주요 클라우드 제공업체가 관리형 Kubernetes 서비스 출시
- 2018년: Fortune 500 기업의 70%가 Kubernetes 도입 검토
- 2023년: 전 세계 컨테이너 오케스트레이션 시장의 88% 점유
```

#### Kubernetes vs Docker Swarm vs ECS
```
Kubernetes:
✅ 강력한 기능 세트
✅ 대규모 확장성
✅ 풍부한 생태계
✅ 높은 유연성
❌ 상대적으로 복잡함
❌ 학습 곡선이 가파름

Docker Swarm:
✅ 간단한 설정
✅ Docker와 통합
✅ 낮은 학습 곡선
❌ 제한된 기능
❌ 대규모 확장성 부족

Amazon ECS:
✅ AWS 서비스와 통합
✅ 상대적으로 간단함
✅ 관리 오버헤드 낮음
❌ AWS에 종속적
❌ 제한된 커스터마이징
```

### Kubernetes 아키텍처

#### 핵심 구성 요소
```
컨트롤 플레인 구성 요소:
1. kube-apiserver
   - API 요청 처리
   - 인증 및 권한 부여
   - RESTful API 제공

2. etcd
   - 분산 키-값 저장소
   - 클러스터 상태 저장
   - 고가용성 구성

3. kube-scheduler
   - 새로운 Pod 배치 결정
   - 노드 리소스 고려
   - 제약 조건 및 요구사항 평가

4. kube-controller-manager
   - 컨트롤러 프로세스 실행
   - 상태 모니터링 및 조정
   - 노드, 레플리케이션, 엔드포인트 관리

5. cloud-controller-manager
   - 클라우드 제공업체 API 연동
   - 클라우드 특화 기능 관리
   - AWS, GCP, Azure 등과 통합

노드 구성 요소:
1. kubelet
   - 각 노드에서 실행
   - Pod 실행 관리
   - 컨테이너 상태 보고

2. kube-proxy
   - 네트워크 규칙 관리
   - 서비스 추상화 구현
   - 클러스터 내 통신 지원

3. 컨테이너 런타임
   - Docker, containerd, CRI-O 등
   - 컨테이너 실행 환경
```

#### Kubernetes 객체 모델
```
기본 객체:
1. Pod
   - 최소 배포 단위
   - 하나 이상의 컨테이너 그룹
   - 공유 네트워크 및 스토리지

2. Service
   - Pod 집합에 대한 단일 접근점
   - 내부/외부 트래픽 라우팅
   - 로드 밸런싱 제공

3. Volume
   - 데이터 영속성 제공
   - Pod 내 컨테이너 간 데이터 공유
   - 다양한 스토리지 백엔드 지원

4. Namespace
   - 클러스터 내 가상 클러스터
   - 리소스 격리 및 구분
   - 멀티 테넌시 지원

컨트롤러:
1. Deployment
   - Pod 및 ReplicaSet 관리
   - 롤링 업데이트 및 롤백
   - 선언적 업데이트

2. StatefulSet
   - 상태 유지 애플리케이션 관리
   - 안정적인 네트워크 ID
   - 순차적 배포 및 확장

3. DaemonSet
   - 모든 노드에 Pod 실행
   - 노드 모니터링, 로깅 등에 활용
   - 클러스터 인프라 서비스 제공

4. Job/CronJob
   - 일회성/반복 작업 실행
   - 완료 보장
   - 스케줄링 기능
```

---

## 🚀 실제 기업 사례: Kubernetes가 바꾼 비즈니스 (25분)
### Airbnb의 Kubernetes 대전환 - "10,000개 서비스를 관리하는 방법"
#### 2016년: 급성장의 고통 - "성공이 만든 위기"
```
비즈니스 상황:
- 전 세계 191개국 서비스 운영
- 일일 예약 건수 200만 건 돌파
- 개발자 1,000명, 엔지니어링 팀 100개
- 연간 매출 26억 달러 달성

기술적 위기:
- 2,000개 마이크로서비스 운영 (2014년 200개에서 10배 증가)
- 배포 시간: 평균 4시간 (복잡한 의존성)
- 장애 복구 시간: 평균 2시간 (수동 프로세스)
- 인프라 비용: 월 1억 달러 (비효율적 리소스 사용)
- 개발자 생산성 저하: 새 서비스 배포까지 평균 2주

위기의 순간 - 2017년 슈퍼볼 주말:
- 예상 트래픽: 평소의 3배
- 실제 트래픽: 평소의 8배 (예측 실패)
- 시스템 과부하로 전 세계 서비스 3시간 중단
- 예약 취소 급증, 고객 신뢰도 급락
- 언론 헤드라인: "Airbnb, 가장 중요한 순간에 무너지다"

CTO 마이크 커티스의 긴급 선언:
"우리는 더 이상 이런 식으로 확장할 수 없다. 
개발자들이 인프라 걱정 없이 혁신에 집중할 수 있는 
플랫폼을 만들어야 한다."
```

#### 2017년: Kubernetes 도입 결정 - "구글의 15년 노하우를 빌리자"
```
도입 배경:
- 기존 Mesos 기반 인프라의 한계
- 복잡한 서비스 간 의존성 관리 필요
- 글로벌 확장을 위한 표준화된 플랫폼 요구
- 개발자 경험(DX) 개선 필요

Kubernetes 선택 이유:
- 구글의 Borg 시스템 기반 (15년 운영 노하우)
- 강력한 오케스트레이션 기능
- 활발한 오픈소스 커뮤니티
- 클라우드 중립적 접근 (멀티클라우드 전략)

도입 과정의 도전:
- 2,000개 서비스의 점진적 마이그레이션
- 기존 개발자들의 학습 곡선
- 레거시 시스템과의 호환성
- 성능 및 안정성 검증

Airbnb 플랫폼 엔지니어의 회고:
"Kubernetes는 단순한 기술 도입이 아니었습니다. 
우리의 개발 문화와 조직 구조까지 바꾼 
디지털 트랜스포메이션이었죠."
- Airbnb 인프라 팀 리드, 2019년
```

#### 혁신적 결과: "개발자 천국" 구현 (2018-2020년)
```
기술적 성과:
- 배포 시간: 4시간 → 15분 (94% 단축)
- 장애 복구 시간: 2시간 → 5분 (95% 단축)
- 리소스 사용률: 30% → 70% (140% 향상)
- 새 서비스 배포: 2주 → 1일 (93% 단축)

비즈니스 임팩트:
- 인프라 비용: 월 1억 달러 → 6,000만 달러 (40% 절감)
- 개발자 생산성: 300% 향상 (설문 조사 결과)
- 서비스 안정성: 99.9% → 99.99% (10배 향상)
- 글로벌 확장 속도: 50% 빨라짐

혁신적 기능 구현:
1. 자동 스케일링: 트래픽에 따른 실시간 확장/축소
2. 카나리 배포: 점진적 배포로 위험 최소화
3. 서비스 메시: 마이크로서비스 간 안전한 통신
4. 옵저버빌리티: 실시간 모니터링 및 알림

개발자 경험 혁신:
- 원클릭 배포: 복잡한 인프라 설정 자동화
- 셀프 서비스 플랫폼: 개발자가 직접 리소스 관리
- 통합 개발 환경: 로컬-스테이징-프로덕션 일관성

2020년 코로나19 대응:
- 트래픽 급변동 (여행 제한 → 장기 숙박 급증)
- Kubernetes 자동 스케일링으로 무중단 대응
- 경쟁사 대비 50% 빠른 시장 적응

Airbnb CEO 브라이언 체스키의 평가:
"Kubernetes 도입은 Airbnb 역사상 가장 중요한 
기술적 결정 중 하나였습니다. 이를 통해 우리는 
진정한 글로벌 플랫폼이 될 수 있었죠."
- 2020년 IPO 로드쇼 발표
```

---

## 🌐 Amazon EKS 개요 (25분)

### EKS 아키텍처 및 특징

#### EKS 아키텍처
```
EKS 구성 요소:
1. 컨트롤 플레인
   - AWS 관리형 (다중 AZ)
   - kube-apiserver, etcd, 컨트롤러 포함
   - 고가용성 보장
   - 자동 버전 업그레이드

2. 데이터 플레인
   - 고객 관리 노드
   - EC2 인스턴스 또는 Fargate
   - 자체 관리 또는 관리형 노드 그룹
   - 다양한 인스턴스 유형 지원

3. 네트워킹
   - Amazon VPC CNI 플러그인
   - Pod 네트워킹 (ENI 활용)
   - 보안 그룹 통합
   - VPC 내 통신

4. 인증 및 권한 부여
   - AWS IAM 통합
   - RBAC(Role-Based Access Control)
   - OIDC 제공자 지원
```

#### EKS 주요 특징
```
관리형 서비스 이점:
✅ 컨트롤 플레인 관리 불필요
✅ 자동 버전 업그레이드
✅ 고가용성 보장
✅ 보안 패치 자동 적용

AWS 통합:
✅ IAM 인증
✅ VPC 네트워킹
✅ ELB 통합
✅ CloudWatch 모니터링
✅ ECR 이미지 저장소

배포 옵션:
✅ EC2 노드 그룹
✅ Fargate (서버리스)
✅ 자체 관리 노드
✅ 스팟 인스턴스 지원
```

### EKS 배포 옵션

#### EC2 vs Fargate
```
EC2 노드:
- 특징: 고객이 EC2 인스턴스 관리
- 장점: 완전한 제어, 다양한 인스턴스 유형, 비용 최적화
- 단점: 노드 관리 책임, 용량 계획 필요
- 적합한 경우: 대규모 워크로드, 특수 인스턴스 필요, 비용 최적화 중요

Fargate:
- 특징: 서버리스 컨테이너 실행
- 장점: 노드 관리 불필요, 간편한 운영, Pod 수준 격리
- 단점: 제한된 커스터마이징, 상대적으로 높은 비용
- 적합한 경우: 관리 오버헤드 최소화, 변동성 워크로드, 빠른 시작
```

#### 관리형 노드 그룹 vs 자체 관리 노드
```
관리형 노드 그룹:
- 특징: AWS가 노드 수명주기 관리
- 장점: 자동 확장, 자동 업데이트, 간편한 관리
- 단점: 제한된 커스터마이징
- 적합한 경우: 대부분의 표준 워크로드

자체 관리 노드:
- 특징: 고객이 노드 완전 제어
- 장점: 최대 유연성, 커스텀 AMI, 특수 구성
- 단점: 관리 복잡성 증가
- 적합한 경우: 특수 요구사항, 커스텀 커널, 특수 드라이버
```

---

## 🛠️ EKS 클러스터 생성 실습 (45분)

### 사전 준비

#### 필요한 도구 설치
```bash
# AWS CLI 설치 (이미 설치되어 있다면 생략)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# kubectl 설치
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# eksctl 설치
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# 버전 확인
aws --version
kubectl version --client
eksctl version
```

#### IAM 권한 설정
```
필요한 IAM 권한:
- AmazonEKSClusterPolicy
- AmazonEKSServicePolicy
- AmazonEKSVPCResourceController
- AmazonEKSWorkerNodePolicy
- AmazonEKS_CNI_Policy
- AmazonEC2ContainerRegistryReadOnly

IAM 역할 생성:
1. EKS 클러스터 역할
2. EKS 노드 그룹 역할
```

### EKS 클러스터 생성

#### eksctl로 클러스터 생성
```bash
# 기본 클러스터 생성
eksctl create cluster \
  --name saa-demo-cluster \
  --version 1.24 \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3 \
  --managed

# 클러스터 생성 상태 확인
eksctl get cluster --name saa-demo-cluster --region us-east-1

# kubectl 구성
aws eks update-kubeconfig --name saa-demo-cluster --region us-east-1

# 노드 확인
kubectl get nodes
```

#### AWS 콘솔로 클러스터 생성
```
1. AWS 콘솔 → EKS → 클러스터
2. "클러스터 생성" 클릭
3. 클러스터 구성:
   - 이름: saa-demo-cluster
   - Kubernetes 버전: 1.24
   - 클러스터 서비스 역할: 새 역할 생성 또는 기존 역할 선택
4. 네트워킹:
   - VPC: 기본 VPC 또는 새 VPC
   - 서브넷: 여러 AZ 선택
   - 보안 그룹: 기본 또는 새로 생성
   - 클러스터 엔드포인트 액세스: 퍼블릭
5. 로깅:
   - 컨트롤 플레인 로깅 활성화 (API 서버, 감사, 인증자 등)
6. "다음" 클릭
7. 추가 기능 구성 (선택사항)
8. "생성" 클릭
```

### 노드 그룹 추가 및 관리

#### 관리형 노드 그룹 생성
```
1. AWS 콘솔 → EKS → 클러스터 → saa-demo-cluster
2. "컴퓨팅" 탭 → "노드 그룹 추가" 클릭
3. 노드 그룹 구성:
   - 이름: standard-workers
   - 노드 IAM 역할: 새 역할 생성 또는 기존 역할 선택
   - AMI 유형: Amazon Linux 2
   - 인스턴스 유형: t3.medium
   - 디스크 크기: 20GB
4. 노드 그룹 크기:
   - 최소 크기: 1
   - 최대 크기: 3
   - 원하는 크기: 2
5. 네트워킹:
   - 서브넷: 여러 AZ 선택
6. "생성" 클릭
```

#### Fargate 프로필 생성
```
1. AWS 콘솔 → EKS → 클러스터 → saa-demo-cluster
2. "컴퓨팅" 탭 → "Fargate 프로필 추가" 클릭
3. Fargate 프로필 구성:
   - 이름: serverless-apps
   - Pod 실행 역할: 새 역할 생성 또는 기존 역할 선택
4. Pod 선택기:
   - 네임스페이스: serverless
   - 레이블: (선택사항) environment=prod
5. 서브넷: 프라이빗 서브넷 선택
6. "생성" 클릭
```

### 기본 애플리케이션 배포

#### 샘플 애플리케이션 배포
```bash
# 네임스페이스 생성
kubectl create namespace demo

# 샘플 애플리케이션 배포
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
EOF

# 서비스 생성
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: demo
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
EOF

# 배포 확인
kubectl get pods -n demo
kubectl get services -n demo
```

#### 로드 밸런서 접근
```bash
# 서비스 상태 확인
kubectl get service nginx-service -n demo

# 로드 밸런서 DNS 이름 확인
LOADBALANCER_DNS=$(kubectl get service nginx-service -n demo -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo $LOADBALANCER_DNS

# 브라우저에서 접속
# http://$LOADBALANCER_DNS
```

---

## 🔄 ECS vs EKS: 언제 무엇을 선택할까? (20분)

### 서비스 비교 분석

#### 기능 및 복잡성 비교
```
ECS:
✅ 간단한 설정 및 사용
✅ AWS 서비스와 긴밀한 통합
✅ 낮은 학습 곡선
✅ 제한된 커스터마이징
✅ AWS 생태계 중심

EKS:
✅ 강력한 오케스트레이션 기능
✅ 높은 이식성 및 표준 준수
✅ 풍부한 생태계 및 도구
✅ 상대적으로 복잡한 설정
✅ 클라우드 중립적 접근
```

#### 비용 구조 비교
```
ECS 비용:
- EC2 시작 유형: EC2 인스턴스 비용만 지불
- Fargate: 사용한 vCPU 및 메모리에 대해 지불
- 추가 ECS 서비스 비용 없음

EKS 비용:
- 클러스터 비용: $0.10/시간 ($73/월)
- 노드 비용: EC2 인스턴스 또는 Fargate 비용
- 추가 비용: EBS 볼륨, 로드 밸런서, 데이터 전송
```

### 사용 사례별 권장 서비스

#### ECS 적합한 사례
```
ECS 권장 시나리오:
1. AWS 중심 아키텍처
   - 이유: AWS 서비스와 긴밀한 통합
   - 예: AWS 서비스 활용 마이크로서비스

2. 간단한 컨테이너 워크로드
   - 이유: 낮은 복잡성, 쉬운 설정
   - 예: 웹 애플리케이션, 간단한 API

3. AWS 전문 팀
   - 이유: AWS 특화 지식 활용
   - 예: AWS 서비스 경험이 많은 팀

4. 비용 민감 프로젝트
   - 이유: 클러스터 관리 비용 없음
   - 예: 스타트업, 비용 최적화 중요 프로젝트
```

#### EKS 적합한 사례
```
EKS 권장 시나리오:
1. 멀티 클라우드/하이브리드 전략
   - 이유: 표준 Kubernetes API
   - 예: AWS, Azure, GCP 간 워크로드 이동

2. 복잡한 마이크로서비스 아키텍처
   - 이유: 강력한 오케스트레이션 기능
   - 예: 수십/수백 개 마이크로서비스

3. Kubernetes 전문 팀
   - 이유: 기존 Kubernetes 지식 활용
   - 예: Kubernetes 경험이 많은 DevOps 팀

4. 고급 배포 전략 필요
   - 이유: Canary, Blue/Green, A/B 테스팅
   - 예: 복잡한 배포 요구사항이 있는 애플리케이션
```

#### 마이그레이션 고려사항
```
ECS에서 EKS로 마이그레이션:
- 컨테이너 이미지는 재사용 가능
- 작업 정의 → Kubernetes 매니페스트 변환 필요
- 서비스 디스커버리 메커니즘 변경
- IAM 역할 및 권한 재구성
- 모니터링 및 로깅 접근 방식 변경

EKS에서 ECS로 마이그레이션:
- 컨테이너 이미지는 재사용 가능
- Kubernetes 매니페스트 → 작업 정의 변환 필요
- 일부 고급 기능 손실 가능성
- AWS 특화 서비스로 대체 필요
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### ECS vs EKS 선택 기준 (필수 암기)
```
선택 기준:
🚢 ECS 선택 이유:
- AWS 서비스와 긴밀한 통합 필요
- 간단한 컨테이너 워크로드
- 낮은 운영 오버헤드 선호
- 비용 최적화 중요

🚢 EKS 선택 이유:
- 멀티 클라우드/하이브리드 전략
- 기존 Kubernetes 투자/경험
- 복잡한 오케스트레이션 요구사항
- 풍부한 생태계 활용 필요
```

#### EKS 네트워킹 (시험 빈출)
```
EKS 네트워킹 특징:
✅ Amazon VPC CNI 플러그인 사용
✅ 각 Pod에 VPC IP 주소 할당
✅ 보안 그룹을 Pod에 직접 적용 가능
✅ AWS 네트워크 서비스와 통합 (NLB, ALB)
✅ 클러스터 내/외부 통신 지원
```

#### EKS 보안 (시험 출제)
```
EKS 보안 메커니즘:
- IAM 인증: AWS IAM으로 Kubernetes API 접근 제어
- RBAC: Kubernetes 내부 권한 관리
- 네트워크 정책: Pod 간 통신 제어
- 보안 그룹: Pod 수준 네트워크 격리
- 암호화: etcd 데이터 암호화
- 비밀 관리: Kubernetes Secrets 또는 AWS Secrets Manager
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 컨테이너화된 마이크로서비스 아키텍처를 AWS로 마이그레이션하려고 합니다. 회사는 멀티 클라우드 전략을 채택하고 있으며 개발 팀은 이미 Kubernetes에 익숙합니다. 가장 적합한 AWS 서비스는?

A) Amazon ECS  
B) Amazon EKS  
C) AWS Fargate  
D) Amazon EC2 + Docker  

**정답**: B) Amazon EKS  
**해설**: 멀티 클라우드 전략과 기존 Kubernetes 경험을 고려할 때 EKS가 가장 적합함. EKS는 표준 Kubernetes API를 제공하여 다른 클라우드 제공업체와의 이식성을 보장하고, 팀의 기존 Kubernetes 지식을 활용할 수 있음

**문제 2**: EKS 클러스터에서 실행 중인 애플리케이션이 AWS RDS 데이터베이스에 안전하게 접근해야 합니다. 가장 안전한 접근 방법은?

A) 데이터베이스 사용자 이름과 비밀번호를 환경 변수로 설정  
B) IAM 역할을 EKS Pod에 연결하고 IAM 인증 사용  
C) 데이터베이스 자격 증명을 컨테이너 이미지에 하드코딩  
D) 퍼블릭 엔드포인트를 통해 RDS에 접근  

**정답**: B) IAM 역할을 EKS Pod에 연결하고 IAM 인증 사용  
**해설**: EKS Pod에 IAM 역할을 연결하면 자격 증명을 관리할 필요 없이 안전하게 RDS에 접근할 수 있음. AWS IAM과 Kubernetes 서비스 계정을 통합하여 최소 권한 원칙을 적용할 수 있음

### 📊 시험 대비 체크리스트
- [ ] Kubernetes 기본 개념 및 아키텍처 이해
- [ ] EKS 컨트롤 플레인 및 데이터 플레인 구성 요소 파악
- [ ] ECS와 EKS의 주요 차이점 및 선택 기준
- [ ] EKS 네트워킹 모델 및 VPC CNI 플러그인 이해
- [ ] EKS 보안 메커니즘 (IAM, RBAC, 네트워크 정책)
- [ ] EKS 배포 옵션 (EC2 vs Fargate)
- [ ] EKS 비용 구조 및 최적화 전략

---

## 📝 핵심 정리

### Kubernetes 핵심 개념
1. **선언적 구성**: 원하는 상태 정의, 시스템이 실제 상태 조정
2. **자동 복구**: 장애 감지 및 자동 복구 메커니즘
3. **확장성**: 수평적/수직적 확장 지원
4. **서비스 디스커버리**: 동적 환경에서 서비스 검색
5. **롤링 업데이트**: 무중단 배포 및 롤백

### EKS 활용 시나리오
- **멀티 클라우드 전략**: 클라우드 간 이식성
- **복잡한 마이크로서비스**: 고급 오케스트레이션
- **하이브리드 클라우드**: 온프레미스-클라우드 통합
- **CI/CD 파이프라인**: GitOps 워크플로우

### ECS vs EKS 선택 가이드
- **ECS 선택**: AWS 중심, 간단한 워크로드, 낮은 운영 부담
- **EKS 선택**: 멀티 클라우드, 복잡한 워크로드, Kubernetes 경험

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. Kubernetes의 최소 배포 단위는?
2. EKS 클러스터의 컨트롤 플레인은 누가 관리하나요?
3. EKS와 ECS 중 멀티 클라우드 전략에 더 적합한 것은?

### 오늘의 학습 목표 달성도
- [ ] Kubernetes의 기본 개념과 아키텍처 이해
- [ ] Amazon EKS의 핵심 기능 및 이점 파악
- [ ] EKS 클러스터 생성 및 기본 구성 방법 습득
- [ ] ECS와 EKS의 차이점 및 적합한 사용 사례 분석
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [Amazon EKS 사용자 가이드](https://docs.aws.amazon.com/eks/)
- [EKS 워크숍](https://www.eksworkshop.com/)
- [EKS 모범 사례](https://aws.github.io/aws-eks-best-practices/)
- [EKS vs ECS 비교](https://aws.amazon.com/blogs/containers/amazon-ecs-vs-amazon-eks-making-sense-of-aws-container-services/)

### 📝 SAA-C03 시험 자료
- [AWS 컨테이너 서비스 개요](https://aws.amazon.com/containers/)
- [Kubernetes 문서](https://kubernetes.io/docs/home/)
- [CNCF 클라우드 네이티브 트레일 맵](https://landscape.cncf.io/)

---

## 🏠 과제 (선택사항)

### EKS 탐색 실습
1. **EKS 클러스터 배포**:
   - eksctl로 클러스터 생성
   - 관리형 노드 그룹 구성
   - 기본 모니터링 설정

2. **샘플 애플리케이션 배포**:
   - 간단한 마이크로서비스 아키텍처 배포
   - 서비스 및 인그레스 구성
   - 스케일링 테스트

---

> 💡 **오늘의 핵심**: Kubernetes는 컨테이너 오케스트레이션의 사실상 표준이며, Amazon EKS는 AWS에서 완전 관리형 Kubernetes 서비스를 제공합니다. ECS는 AWS에 특화된 간단한 컨테이너 서비스인 반면, EKS는 멀티 클라우드 전략과 복잡한 마이크로서비스 아키텍처에 더 적합합니다!

> 🎯 **SAA 시험 TIP**: ECS와 EKS의 선택 기준을 명확히 이해하세요. 특히 "어떤 상황에서 어떤 서비스가 더 적합한지"는 시험에서 자주 출제되는 핵심 개념입니다. 멀티 클라우드 전략, 기존 Kubernetes 경험, 운영 복잡성, 비용 구조를 고려한 선택이 중요합니다!
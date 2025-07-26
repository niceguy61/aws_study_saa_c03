# EKS 심화 가이드

> 이 문서는 [Day 2-2-5: EKS 소개](./05-eks-introduction.md)의 심화 학습 자료입니다.
> SAA 시험 범위를 넘어서는 실무 중심의 상세한 내용을 다룹니다.

## 📚 목차
1. [Kubernetes 아키텍처 심화](#kubernetes-아키텍처-심화)
2. [EKS 클러스터 생성 및 관리](#eks-클러스터-생성-및-관리)
3. [EKS 네트워킹 심화](#eks-네트워킹-심화)
4. [EKS 보안 심화](#eks-보안-심화)
5. [EKS 모니터링 및 로깅](#eks-모니터링-및-로깅)
6. [실무 사례 및 베스트 프랙티스](#실무-사례-및-베스트-프랙티스)

---

## Kubernetes 아키텍처 심화

### 컨트롤 플레인 구성 요소 상세

#### kube-apiserver
```
역할:
- 모든 REST API 요청의 진입점
- 인증, 인가, 승인 제어
- etcd와의 유일한 통신 인터페이스
- 수평적 확장 가능

주요 기능:
- RESTful API 제공
- 웹훅 기반 승인 제어
- 감사 로깅
- OpenAPI 스키마 제공

성능 튜닝:
- --max-requests-inflight: 동시 요청 수 제한
- --max-mutating-requests-inflight: 변경 요청 수 제한
- --request-timeout: 요청 타임아웃 설정
```

#### etcd
```
특징:
- 분산 키-값 저장소
- Raft 합의 알고리즘 사용
- 강한 일관성 보장
- 클러스터 상태의 단일 진실 공급원

데이터 구조:
- /registry/pods/namespace/pod-name
- /registry/services/namespace/service-name
- /registry/deployments/namespace/deployment-name

백업 및 복구:
- etcdctl snapshot save
- etcdctl snapshot restore
- 정기적 백업 자동화 필요
```

#### kube-scheduler
```
스케줄링 과정:
1. 필터링 (Filtering)
   - 노드 리소스 확인
   - 노드 셀렉터 매칭
   - 어피니티/안티어피니티 규칙

2. 스코어링 (Scoring)
   - 리소스 사용률 기반 점수
   - 스프레드 우선순위
   - 이미지 로컬리티

3. 바인딩 (Binding)
   - 최고 점수 노드 선택
   - Pod 바인딩 생성

커스텀 스케줄러:
- 특수한 워크로드를 위한 맞춤형 스케줄링
- 다중 스케줄러 동시 실행 가능
```

### Kubernetes 객체 모델 심화

#### Pod 생명주기
```
Pod 단계:
1. Pending: 스케줄링 대기
2. Running: 실행 중
3. Succeeded: 성공적 완료
4. Failed: 실패로 종료
5. Unknown: 상태 불명

컨테이너 상태:
- Waiting: 시작 대기
- Running: 실행 중
- Terminated: 종료됨

재시작 정책:
- Always: 항상 재시작 (기본값)
- OnFailure: 실패 시에만 재시작
- Never: 재시작 안 함
```

#### Service 유형 상세
```
ClusterIP (기본값):
- 클러스터 내부에서만 접근 가능
- 내부 로드 밸런싱 제공
- DNS 이름으로 접근

NodePort:
- 각 노드의 특정 포트로 노출
- 포트 범위: 30000-32767
- 외부에서 <NodeIP>:<NodePort>로 접근

LoadBalancer:
- 클라우드 제공업체의 로드 밸런서 생성
- 외부 IP 자동 할당
- AWS에서는 ELB/ALB/NLB 생성

ExternalName:
- 외부 서비스를 클러스터 내부 이름으로 매핑
- CNAME 레코드 생성
- 프록시 없이 DNS 수준에서 처리
```

---

## EKS 클러스터 생성 및 관리

### 사전 준비

#### 필요한 도구 설치
```bash
# AWS CLI 설치 (최신 버전)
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

# Helm 설치 (패키지 관리자)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 버전 확인
aws --version
kubectl version --client
eksctl version
helm version
```

#### IAM 권한 설정 상세
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "eks:*",
                "ec2:*",
                "iam:*",
                "cloudformation:*",
                "autoscaling:*"
            ],
            "Resource": "*"
        }
    ]
}
```

### EKS 클러스터 생성

#### eksctl을 이용한 고급 클러스터 생성
```yaml
# cluster-config.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production-cluster
  region: ap-northeast-2
  version: "1.24"

# VPC 설정
vpc:
  cidr: "10.0.0.0/16"
  nat:
    gateway: Single # 비용 절약을 위해 단일 NAT 게이트웨이
  clusterEndpoints:
    publicAccess: true
    privateAccess: true

# 관리형 노드 그룹
managedNodeGroups:
  - name: general-purpose
    instanceType: t3.medium
    minSize: 2
    maxSize: 10
    desiredCapacity: 3
    volumeSize: 20
    volumeType: gp3
    amiFamily: AmazonLinux2
    labels:
      role: general
    tags:
      Environment: production
      Team: platform
    iam:
      withAddonPolicies:
        imageBuilder: true
        autoScaler: true
        externalDNS: true
        certManager: true
        appMesh: true
        ebs: true
        fsx: true
        efs: true

  - name: spot-instances
    instanceTypes: ["t3.medium", "t3.large", "t3a.medium", "t3a.large"]
    spot: true
    minSize: 0
    maxSize: 20
    desiredCapacity: 2
    labels:
      role: spot
      lifecycle: spot
    taints:
      - key: spot
        value: "true"
        effect: NoSchedule

# Fargate 프로필
fargateProfiles:
  - name: serverless-apps
    selectors:
      - namespace: serverless
        labels:
          compute: fargate
      - namespace: batch-jobs

# 애드온
addons:
  - name: vpc-cni
    version: latest
  - name: coredns
    version: latest
  - name: kube-proxy
    version: latest
  - name: aws-ebs-csi-driver
    version: latest

# CloudWatch 로깅
cloudWatch:
  clusterLogging:
    enableTypes: ["*"]
```

```bash
# 클러스터 생성
eksctl create cluster -f cluster-config.yaml

# 생성 진행 상황 확인
eksctl get cluster --region ap-northeast-2

# kubectl 컨텍스트 설정
aws eks update-kubeconfig --region ap-northeast-2 --name production-cluster
```

#### AWS 콘솔을 통한 상세 설정
```
1. 클러스터 생성:
   - 이름: production-cluster
   - Kubernetes 버전: 1.24
   - 서비스 역할: EKSClusterServiceRole
   - 태그: Environment=production, Team=platform

2. 네트워킹:
   - VPC: 새 VPC 생성 또는 기존 VPC 선택
   - 서브넷: 최소 2개 AZ의 퍼블릭/프라이빗 서브넷
   - 보안 그룹: 기본 보안 그룹 또는 커스텀 생성
   - 엔드포인트 액세스: 퍼블릭 및 프라이빗

3. 로깅:
   - API 서버: 활성화
   - 감사: 활성화
   - 인증자: 활성화
   - 컨트롤러 관리자: 활성화
   - 스케줄러: 활성화

4. 애드온:
   - Amazon VPC CNI: 최신 버전
   - CoreDNS: 최신 버전
   - kube-proxy: 최신 버전
   - Amazon EBS CSI 드라이버: 최신 버전
```

### 노드 그룹 관리

#### 관리형 노드 그룹 고급 설정
```yaml
# managed-nodegroup.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production-cluster
  region: ap-northeast-2

managedNodeGroups:
  - name: compute-optimized
    instanceTypes: ["c5.large", "c5.xlarge", "c5.2xlarge"]
    minSize: 1
    maxSize: 20
    desiredCapacity: 3
    
    # 고급 설정
    volumeSize: 50
    volumeType: gp3
    volumeEncrypted: true
    
    # 네트워킹
    subnets: ["subnet-12345", "subnet-67890"]
    
    # 보안
    ssh:
      allow: true
      publicKeyName: my-key-pair
    
    # 라벨 및 테인트
    labels:
      workload-type: compute-intensive
      environment: production
    
    taints:
      - key: compute-intensive
        value: "true"
        effect: NoSchedule
    
    # 업데이트 설정
    updateConfig:
      maxUnavailable: 1
    
    # 런치 템플릿 (고급 사용자용)
    launchTemplate:
      id: lt-12345abcde
      version: "1"
```

#### 자체 관리 노드 그룹
```yaml
# self-managed-nodegroup.yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production-cluster
  region: ap-northeast-2

nodeGroups:
  - name: custom-nodes
    instanceType: m5.large
    minSize: 1
    maxSize: 10
    desiredCapacity: 3
    
    # 커스텀 AMI
    ami: ami-12345abcde
    
    # 사용자 데이터
    preBootstrapCommands:
      - "echo 'Custom setup commands'"
    
    # 커스텀 kubelet 설정
    kubeletExtraConfig:
      kubeReserved:
        cpu: "100m"
        memory: "100Mi"
        ephemeral-storage: "1Gi"
      systemReserved:
        cpu: "100m"
        memory: "100Mi"
        ephemeral-storage: "1Gi"
    
    # 보안 그룹
    securityGroups:
      attachIDs: ["sg-12345", "sg-67890"]
    
    # IAM 정책
    iam:
      attachPolicyARNs:
        - arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy
        - arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy
        - arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
        - arn:aws:iam::123456789012:policy/CustomNodePolicy
```

---

## EKS 네트워킹 심화

### Amazon VPC CNI 플러그인

#### CNI 작동 원리
```
Pod IP 할당 과정:
1. kubelet이 새 Pod 생성 요청
2. CNI 플러그인이 ENI에서 보조 IP 할당
3. Pod에 VPC IP 주소 직접 할당
4. 라우팅 테이블 업데이트
5. Pod가 VPC 네트워크에서 직접 통신

장점:
✅ Pod가 VPC의 일급 시민
✅ 보안 그룹을 Pod에 직접 적용
✅ VPC Flow Logs로 Pod 트래픽 추적
✅ AWS 네트워크 서비스와 네이티브 통합

제한사항:
❌ 인스턴스 유형별 ENI/IP 제한
❌ IP 주소 고갈 가능성
❌ 큰 클러스터에서 복잡성 증가
```

#### CNI 설정 최적화
```yaml
# aws-node DaemonSet 설정
apiVersion: v1
kind: ConfigMap
metadata:
  name: amazon-vpc-cni
  namespace: kube-system
data:
  enable-pod-eni: "true"
  enable-prefix-delegation: "true"  # IP 주소 효율성 향상
  warm-prefix-target: "1"
  warm-ip-target: "3"
  minimum-ip-target: "10"
  max-eni: "3"
```

### 서비스 메시 (Istio)

#### Istio 설치 및 설정
```bash
# Istio 설치
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Istio 설치
istioctl install --set values.defaultRevision=default

# 네임스페이스에 사이드카 주입 활성화
kubectl label namespace default istio-injection=enabled

# 샘플 애플리케이션 배포
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml

# 게이트웨이 설정
kubectl apply -f samples/bookinfo/networking/bookinfo-gateway.yaml
```

#### 트래픽 관리
```yaml
# 카나리 배포 설정
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    route:
    - destination:
        host: reviews
        subset: v2
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90
    - destination:
        host: reviews
        subset: v2
      weight: 10
```

---

## EKS 보안 심화

### IAM과 Kubernetes RBAC 통합

#### IAM 역할을 서비스 계정에 연결 (IRSA)
```bash
# OIDC 제공자 생성
eksctl utils associate-iam-oidc-provider --cluster production-cluster --approve

# 서비스 계정용 IAM 역할 생성
eksctl create iamserviceaccount \
  --name aws-load-balancer-controller \
  --namespace kube-system \
  --cluster production-cluster \
  --attach-policy-arn arn:aws:iam::aws:policy/ElasticLoadBalancingFullAccess \
  --approve
```

#### Pod 보안 정책
```yaml
# Pod Security Policy
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
    - 'downwardAPI'
    - 'persistentVolumeClaim'
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'
```

### 네트워크 정책

#### Calico 네트워크 정책
```yaml
# 네임스페이스 간 트래픽 제한
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  egress:
  - to: []
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
```

---

## EKS 모니터링 및 로깅

### CloudWatch Container Insights

#### Container Insights 설정
```bash
# CloudWatch 에이전트 설치
curl https://raw.githubusercontent.com/aws-samples/amazon-cloudwatch-container-insights/latest/k8s-deployment-manifest-templates/deployment-mode/daemonset/container-insights-monitoring/quickstart/cwagent-fluentd-quickstart.yaml | sed "s/{{cluster_name}}/production-cluster/;s/{{region_name}}/ap-northeast-2/" | kubectl apply -f -

# Prometheus 메트릭 수집 설정
kubectl apply -f https://raw.githubusercontent.com/aws-samples/amazon-cloudwatch-container-insights/latest/k8s-deployment-manifest-templates/deployment-mode/service/cwagent-prometheus/prometheus-eks.yaml
```

### Prometheus와 Grafana

#### Prometheus 설치 (Helm)
```bash
# Prometheus 네임스페이스 생성
kubectl create namespace monitoring

# Prometheus Helm 차트 설치
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false
```

#### 커스텀 메트릭 수집
```yaml
# ServiceMonitor 설정
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: app-metrics
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: my-application
  endpoints:
  - port: metrics
    interval: 30s
    path: /metrics
```

---

## 실무 사례 및 베스트 프랙티스

### 대규모 클러스터 운영

#### 클러스터 오토스케일러 설정
```yaml
# Cluster Autoscaler 배포
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-autoscaler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cluster-autoscaler
  template:
    metadata:
      labels:
        app: cluster-autoscaler
    spec:
      serviceAccountName: cluster-autoscaler
      containers:
      - image: k8s.gcr.io/autoscaling/cluster-autoscaler:v1.21.0
        name: cluster-autoscaler
        resources:
          limits:
            cpu: 100m
            memory: 300Mi
          requests:
            cpu: 100m
            memory: 300Mi
        command:
        - ./cluster-autoscaler
        - --v=4
        - --stderrthreshold=info
        - --cloud-provider=aws
        - --skip-nodes-with-local-storage=false
        - --expander=least-waste
        - --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/production-cluster
        - --balance-similar-node-groups
        - --skip-nodes-with-system-pods=false
```

#### 수직 Pod 오토스케일러 (VPA)
```yaml
# VPA 설정
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: my-application
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: app
      maxAllowed:
        cpu: 1
        memory: 500Mi
      minAllowed:
        cpu: 100m
        memory: 50Mi
```

### 비용 최적화 전략

#### 스팟 인스턴스 활용
```yaml
# 스팟 인스턴스 노드 그룹
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: production-cluster
  region: ap-northeast-2

managedNodeGroups:
  - name: spot-workers
    instanceTypes: ["m5.large", "m5.xlarge", "m4.large", "m4.xlarge"]
    spot: true
    minSize: 0
    maxSize: 100
    desiredCapacity: 10
    labels:
      lifecycle: Ec2Spot
      intent: apps
    taints:
      - key: spotInstance
        value: "true"
        effect: NoSchedule
```

#### 리소스 할당량 관리
```yaml
# 네임스페이스별 리소스 할당량
apiVersion: v1
kind: ResourceQuota
metadata:
  name: compute-quota
  namespace: development
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    persistentvolumeclaims: "10"
    pods: "10"
    services: "5"
```

### 재해 복구 및 백업

#### etcd 백업 자동화
```bash
#!/bin/bash
# etcd-backup.sh

CLUSTER_NAME="production-cluster"
BACKUP_BUCKET="my-etcd-backups"
DATE=$(date +%Y%m%d-%H%M%S)

# etcd 스냅샷 생성
kubectl exec -n kube-system etcd-master -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /tmp/etcd-snapshot-${DATE}.db

# S3에 업로드
aws s3 cp /tmp/etcd-snapshot-${DATE}.db s3://${BACKUP_BUCKET}/${CLUSTER_NAME}/

# 로컬 파일 정리
rm /tmp/etcd-snapshot-${DATE}.db

# 30일 이상 된 백업 삭제
aws s3 ls s3://${BACKUP_BUCKET}/${CLUSTER_NAME}/ | \
  awk '$1 < "'$(date -d '30 days ago' '+%Y-%m-%d')'" {print $4}' | \
  xargs -I {} aws s3 rm s3://${BACKUP_BUCKET}/${CLUSTER_NAME}/{}
```

### 성능 튜닝

#### 노드 성능 최적화
```yaml
# 노드 튜닝을 위한 DaemonSet
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-tuning
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: node-tuning
  template:
    metadata:
      labels:
        name: node-tuning
    spec:
      hostPID: true
      hostNetwork: true
      containers:
      - name: node-tuning
        image: alpine:latest
        command:
        - /bin/sh
        - -c
        - |
          # 커널 파라미터 튜닝
          echo 'net.core.somaxconn = 65535' >> /host/etc/sysctl.conf
          echo 'net.ipv4.tcp_max_syn_backlog = 65535' >> /host/etc/sysctl.conf
          echo 'net.core.netdev_max_backlog = 5000' >> /host/etc/sysctl.conf
          
          # 파일 디스크립터 제한 증가
          echo '* soft nofile 65535' >> /host/etc/security/limits.conf
          echo '* hard nofile 65535' >> /host/etc/security/limits.conf
          
          # 변경사항 적용
          nsenter -t 1 -m -u -n -i sysctl -p
          
          # 무한 대기
          while true; do sleep 3600; done
        securityContext:
          privileged: true
        volumeMounts:
        - name: host-sys
          mountPath: /host/sys
        - name: host-etc
          mountPath: /host/etc
      volumes:
      - name: host-sys
        hostPath:
          path: /sys
      - name: host-etc
        hostPath:
          path: /etc
```

---

## 참고 자료

### 공식 문서
- [Amazon EKS 사용자 가이드](https://docs.aws.amazon.com/eks/)
- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [eksctl 문서](https://eksctl.io/)

### 커뮤니티 리소스
- [EKS 워크숍](https://www.eksworkshop.com/)
- [AWS 컨테이너 블로그](https://aws.amazon.com/blogs/containers/)
- [CNCF 프로젝트](https://landscape.cncf.io/)

### 도구 및 유틸리티
- [kubectl 치트시트](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Helm 차트 허브](https://artifacthub.io/)
- [Kubernetes 네트워크 정책 에디터](https://editor.cilium.io/)

---

> 💡 **실무 팁**: EKS는 강력하지만 복잡한 서비스입니다. 작은 규모로 시작해서 점진적으로 기능을 추가하는 것이 좋습니다. 특히 네트워킹과 보안 설정은 신중하게 계획하고 테스트해야 합니다.

> 🎯 **학습 로드맵**: 
> 1. 기본 클러스터 생성 및 관리
> 2. 네트워킹 및 보안 이해
> 3. 모니터링 및 로깅 설정
> 4. 고급 기능 (서비스 메시, GitOps 등)
> 5. 운영 자동화 및 최적화
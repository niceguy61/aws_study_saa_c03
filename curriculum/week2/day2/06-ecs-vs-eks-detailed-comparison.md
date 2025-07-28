# Day 2-2-6: ECS vs EKS 상세 비교

## 📚 학습 목표
- ECS와 EKS의 상세한 기능 비교 및 분석
- 실제 사용 사례를 통한 선택 기준 이해
- 마이그레이션 전략 및 하이브리드 접근법 학습
- 비용, 성능, 관리 복잡성 측면에서의 종합적 비교
- **SAA-C03 시험 관련**: 복원력 아키텍처 설계 (26%) 및 비용 최적화 (20%) 도메인 핵심 개념

---

## 📊 종합 비교 매트릭스 (30분)

### 기능별 상세 비교

#### 컨테이너 오케스트레이션 기능
```
ECS:
✅ 작업 정의 기반 배포
✅ 서비스 자동 복구
✅ 롤링 업데이트 지원
✅ 로드 밸런서 통합
❌ 복잡한 배포 전략 제한적
❌ 커스텀 스케줄링 제한적

EKS:
✅ Deployment, StatefulSet, DaemonSet 지원
✅ 고급 배포 전략 (Canary, Blue/Green)
✅ 커스텀 리소스 정의 (CRD)
✅ 강력한 스케줄링 옵션
✅ Helm 패키지 관리
❌ 설정 복잡성 높음
```

#### 네트워킹 비교
```
ECS 네트워킹:
- awsvpc, bridge, host 모드 지원
- 작업 수준 보안 그룹 (awsvpc 모드)
- ALB/NLB 직접 통합
- 서비스 디스커버리 (Cloud Map)

EKS 네트워킹:
- VPC CNI (Pod에 VPC IP 직접 할당)
- Kubernetes Service 추상화
- Ingress Controller 지원
- 서비스 메시 (Istio, App Mesh) 지원
- 네트워크 정책 지원
```

#### 스토리지 옵션
```
ECS 스토리지:
- EBS 볼륨 마운트
- EFS 파일 시스템
- 바인드 마운트 (EC2 시작 유형)
- Docker 볼륨

EKS 스토리지:
- Persistent Volume (PV) / Persistent Volume Claim (PVC)
- EBS CSI 드라이버
- EFS CSI 드라이버
- FSx CSI 드라이버
- 동적 볼륨 프로비저닝
```

---

## 🏢 실제 사용 사례 분석 (25분)

### 사례 1: 스타트업 웹 애플리케이션

#### 요구사항
```
비즈니스 요구사항:
- 빠른 출시 (Time to Market)
- 제한된 예산
- 소규모 개발팀 (3-5명)
- 간단한 3-tier 아키텍처

기술적 요구사항:
- 웹 프론트엔드 + API 백엔드
- PostgreSQL 데이터베이스
- Redis 캐시
- 기본적인 CI/CD
```

#### ECS 솔루션
```
아키텍처:
- ALB → ECS 서비스 (웹 + API)
- RDS PostgreSQL
- ElastiCache Redis

장점:
✅ 빠른 설정 (1-2일)
✅ 낮은 학습 곡선
✅ AWS 서비스 자동 통합
✅ 비용 효율적 ($200-500/월)

단점:
❌ 향후 확장성 제한
❌ 고급 배포 전략 부족
```

#### EKS 솔루션
```
아키텍처:
- ALB Ingress → Kubernetes Services
- Helm 차트 기반 배포
- 외부 RDS/ElastiCache 또는 클러스터 내 배포

장점:
✅ 확장성 우수
✅ 표준 기술 스택
✅ 풍부한 생태계

단점:
❌ 높은 초기 설정 비용 (1-2주)
❌ 클러스터 관리 비용 (+$73/월)
❌ 높은 학습 곡선
```

**권장 선택: ECS** (빠른 출시와 비용 효율성 우선)

### 사례 2: 대기업 마이크로서비스 플랫폼

#### 요구사항
```
비즈니스 요구사항:
- 50+ 마이크로서비스
- 다중 팀 개발 (20+ 개발자)
- 글로벌 서비스 (다중 리전)
- 높은 가용성 (99.99%)

기술적 요구사항:
- 서비스 메시
- 고급 배포 전략
- 세밀한 모니터링
- 규정 준수 (SOC2, PCI-DSS)
```

#### ECS 솔루션
```
아키텍처:
- 다중 클러스터 (서비스별)
- AWS App Mesh 서비스 메시
- CodePipeline CI/CD

장점:
✅ AWS 서비스 깊은 통합
✅ 관리 오버헤드 낮음
✅ 비용 예측 가능

단점:
❌ 복잡한 서비스 간 통신 관리
❌ 제한된 배포 전략
❌ 멀티 클라우드 전략 어려움
```

#### EKS 솔루션
```
아키텍처:
- 단일 대규모 클러스터 또는 환경별 클러스터
- Istio 서비스 메시
- GitOps (ArgoCD/Flux)
- Prometheus/Grafana 모니터링

장점:
✅ 강력한 오케스트레이션
✅ 표준 기반 솔루션
✅ 풍부한 도구 생태계
✅ 멀티 클라우드 지원

단점:
❌ 높은 운영 복잡성
❌ 전문 인력 필요
❌ 초기 구축 비용 높음
```

**권장 선택: EKS** (복잡성과 확장성 요구사항 충족)

### 사례 3: 데이터 처리 파이프라인

#### 요구사항
```
비즈니스 요구사항:
- 배치 데이터 처리
- 스케줄 기반 실행
- 비용 최적화 중요
- 장애 복구 자동화

기술적 요구사항:
- ETL 작업
- 대용량 데이터 처리
- 스팟 인스턴스 활용
- 작업 큐 관리
```

#### ECS 솔루션
```
아키텍처:
- ECS 작업 (배치 처리용)
- EventBridge 스케줄링
- SQS 작업 큐
- 스팟 인스턴스 활용

장점:
✅ 간단한 배치 작업 관리
✅ AWS 서비스 통합
✅ 비용 효율적

단점:
❌ 복잡한 워크플로우 제한
❌ 작업 간 의존성 관리 어려움
```

#### EKS 솔루션
```
아키텍처:
- Kubernetes Jobs/CronJobs
- Argo Workflows
- KEDA 오토스케일링
- 스팟 인스턴스 노드 그룹

장점:
✅ 복잡한 워크플로우 지원
✅ 작업 간 의존성 관리
✅ 강력한 스케줄링

단점:
❌ 설정 복잡성
❌ 오버헤드 높음
```

**권장 선택: 작업 복잡성에 따라 결정**
- 단순 배치: ECS
- 복잡한 워크플로우: EKS

---

## 🔄 마이그레이션 전략 (20분)

### ECS → EKS 마이그레이션

#### 단계별 마이그레이션 계획
```
Phase 1: 준비 단계 (2-4주)
1. EKS 클러스터 구축
2. 개발팀 Kubernetes 교육
3. CI/CD 파이프라인 준비
4. 모니터링 시스템 구축

Phase 2: 파일럿 마이그레이션 (2-3주)
1. 비중요 서비스 선택
2. ECS 작업 정의 → Kubernetes 매니페스트 변환
3. 테스트 및 검증
4. 롤백 계획 수립

Phase 3: 점진적 마이그레이션 (8-12주)
1. 서비스별 순차 마이그레이션
2. 트래픽 점진적 전환
3. 성능 및 안정성 모니터링
4. 이슈 해결 및 최적화

Phase 4: 완료 및 정리 (2-3주)
1. ECS 리소스 정리
2. 문서화 및 운영 가이드 작성
3. 팀 교육 완료
4. 사후 검토 (Post-mortem)
```

#### 마이그레이션 도구 및 자동화
```bash
# ECS 작업 정의를 Kubernetes 매니페스트로 변환
# 커스텀 스크립트 예시

#!/bin/bash
# ecs-to-k8s-converter.sh

ECS_TASK_DEF=$1
OUTPUT_DIR=$2

# ECS 작업 정의 가져오기
aws ecs describe-task-definition --task-definition $ECS_TASK_DEF > task-def.json

# Kubernetes Deployment 생성
cat > $OUTPUT_DIR/deployment.yaml << EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: $(jq -r '.taskDefinition.family' task-def.json)
spec:
  replicas: 3
  selector:
    matchLabels:
      app: $(jq -r '.taskDefinition.family' task-def.json)
  template:
    metadata:
      labels:
        app: $(jq -r '.taskDefinition.family' task-def.json)
    spec:
      containers:
      - name: $(jq -r '.taskDefinition.containerDefinitions[0].name' task-def.json)
        image: $(jq -r '.taskDefinition.containerDefinitions[0].image' task-def.json)
        ports:
        - containerPort: $(jq -r '.taskDefinition.containerDefinitions[0].portMappings[0].containerPort' task-def.json)
        resources:
          requests:
            memory: "$(jq -r '.taskDefinition.memory' task-def.json)Mi"
            cpu: "$(jq -r '.taskDefinition.cpu' task-def.json)m"
EOF

# Kubernetes Service 생성
cat > $OUTPUT_DIR/service.yaml << EOF
apiVersion: v1
kind: Service
metadata:
  name: $(jq -r '.taskDefinition.family' task-def.json)-service
spec:
  selector:
    app: $(jq -r '.taskDefinition.family' task-def.json)
  ports:
  - port: 80
    targetPort: $(jq -r '.taskDefinition.containerDefinitions[0].portMappings[0].containerPort' task-def.json)
  type: ClusterIP
EOF

echo "Kubernetes 매니페스트가 $OUTPUT_DIR에 생성되었습니다."
```

### 하이브리드 접근법

#### ECS + EKS 동시 운영
```
시나리오:
- 기존 안정적인 서비스: ECS 유지
- 신규 복잡한 서비스: EKS 사용
- 점진적 마이그레이션 진행

네트워킹 통합:
- 동일한 VPC 사용
- 서비스 디스커버리 통합 (AWS Cloud Map)
- ALB를 통한 트래픽 라우팅

모니터링 통합:
- CloudWatch 통합 대시보드
- X-Ray 분산 추적
- 통합 로깅 (CloudWatch Logs)
```

---

## 💰 비용 분석 및 최적화 (15분)

### 상세 비용 비교

#### 소규모 워크로드 (5개 서비스)
```
ECS 비용 (월간):
- 클러스터 관리: $0
- EC2 인스턴스 (t3.medium × 2): $60
- ALB: $22
- 총 비용: $82/월

EKS 비용 (월간):
- 클러스터 관리: $73
- EC2 인스턴스 (t3.medium × 2): $60
- ALB: $22
- 총 비용: $155/월

비용 차이: EKS가 89% 더 비쌈
```

#### 대규모 워크로드 (50개 서비스)
```
ECS 비용 (월간):
- 클러스터 관리: $0
- EC2 인스턴스 (m5.large × 20): $2,400
- ALB × 5: $110
- 총 비용: $2,510/월

EKS 비용 (월간):
- 클러스터 관리: $73
- EC2 인스턴스 (m5.large × 15): $1,800 (더 효율적인 패킹)
- ALB × 2: $44 (Ingress Controller 활용)
- 총 비용: $1,917/월

비용 차이: EKS가 24% 더 저렴
```

### 비용 최적화 전략

#### ECS 비용 최적화
```
1. 인스턴스 최적화:
   - 예약 인스턴스 활용 (최대 72% 할인)
   - 스팟 인스턴스 활용 (최대 90% 할인)
   - 적절한 인스턴스 크기 선택

2. 리소스 활용률 개선:
   - 작업 배치 최적화
   - 리소스 예약 설정
   - 불필요한 서비스 정리

3. 네트워킹 비용 절감:
   - VPC 엔드포인트 활용
   - 데이터 전송 최소화
   - CloudFront 캐싱 활용
```

#### EKS 비용 최적화
```
1. 클러스터 효율성:
   - 노드 그룹 최적화
   - 수직/수평 오토스케일링
   - 리소스 할당량 관리

2. 스팟 인스턴스 전략:
   - 다양한 인스턴스 유형 조합
   - 스팟 인스턴스 중단 처리
   - 중요도별 워크로드 분리

3. 고급 최적화:
   - Cluster Autoscaler 튜닝
   - Vertical Pod Autoscaler 활용
   - 리소스 요청/제한 최적화
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### 선택 기준 매트릭스 (필수 암기)
```
ECS 선택 시나리오:
✅ AWS 중심 아키텍처
✅ 간단한 컨테이너 워크로드
✅ 비용 최적화 우선
✅ 빠른 구축 필요
✅ 소규모 팀/프로젝트

EKS 선택 시나리오:
✅ 멀티 클라우드 전략
✅ 복잡한 마이크로서비스
✅ 기존 Kubernetes 경험
✅ 고급 배포 전략 필요
✅ 표준 기술 스택 선호
```

#### 비용 고려사항 (시험 출제)
```
비용 분기점:
- 소규모 (< 10 서비스): ECS 유리
- 대규모 (> 20 서비스): EKS 유리
- 클러스터 관리 비용: $73/월 (EKS)
- 운영 복잡성 vs 기능성 트레이드오프
```

### 🔍 시험 문제 유형 예시

**문제**: 회사에서 현재 10개의 마이크로서비스를 ECS에서 운영 중입니다. 향후 50개 이상으로 확장할 계획이며, 복잡한 배포 전략과 서비스 메시가 필요합니다. 가장 적절한 장기 전략은?

A) ECS에서 계속 운영하며 AWS App Mesh 도입  
B) 즉시 EKS로 마이그레이션  
C) 점진적으로 EKS로 마이그레이션하며 하이브리드 운영  
D) 각 서비스별로 별도 ECS 클러스터 구성  

**정답**: C) 점진적으로 EKS로 마이그레이션하며 하이브리드 운영  
**해설**: 대규모 확장과 복잡한 요구사항을 고려할 때 EKS가 적합하지만, 즉시 마이그레이션은 위험부담이 큼. 점진적 마이그레이션을 통해 안정성을 확보하면서 목표 아키텍처로 전환하는 것이 최적

---

## 📝 핵심 정리

### 의사결정 프레임워크
1. **비즈니스 요구사항 분석**: 예산, 일정, 팀 역량
2. **기술적 요구사항 평가**: 복잡성, 확장성, 표준 준수
3. **장기 전략 고려**: 멀티 클라우드, 기술 투자 방향
4. **위험 평가**: 마이그레이션 비용, 학습 곡선, 운영 복잡성

### 실무 권장사항
- **신규 프로젝트**: 요구사항에 따라 적절한 선택
- **기존 ECS**: 복잡성이 증가하면 EKS 고려
- **기존 온프레미스 Kubernetes**: EKS로 마이그레이션
- **하이브리드 접근**: 점진적 전환으로 위험 최소화

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. 소규모 스타트업에서 빠른 출시가 중요한 경우 어떤 서비스를 선택해야 하는가?
2. 50개 이상의 마이크로서비스를 운영할 때 비용 효율적인 선택은?
3. ECS에서 EKS로 마이그레이션할 때 가장 중요한 고려사항은?

### 오늘의 학습 목표 달성도
- [ ] ECS와 EKS의 상세한 기능 비교 및 분석
- [ ] 실제 사용 사례를 통한 선택 기준 이해
- [ ] 마이그레이션 전략 및 하이브리드 접근법 학습
- [ ] 비용, 성능, 관리 복잡성 측면에서의 종합적 비교
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [ECS vs EKS 비교 가이드](https://aws.amazon.com/blogs/containers/amazon-ecs-vs-amazon-eks-making-sense-of-aws-container-services/)
- [컨테이너 서비스 선택 가이드](https://aws.amazon.com/containers/services/)
- [AWS 컨테이너 마이그레이션 가이드](https://docs.aws.amazon.com/prescriptive-guidance/latest/containers-migration/)

### 📝 SAA-C03 시험 자료
- [AWS 컨테이너 서비스 백서](https://d1.awsstatic.com/whitepapers/aws-container-services.pdf)
- [클라우드 네이티브 아키텍처 가이드](https://aws.amazon.com/architecture/cloud-native/)

---

## 🏠 과제 (선택사항)

### 의사결정 매트릭스 작성
1. **요구사항 분석**: 가상의 프로젝트 시나리오 3개 작성
2. **비교 분석**: 각 시나리오에 대한 ECS vs EKS 비교표 작성
3. **비용 계산**: AWS 요금 계산기를 활용한 비용 비교
4. **마이그레이션 계획**: ECS → EKS 마이그레이션 로드맵 작성

---

> 💡 **오늘의 핵심**: ECS와 EKS는 각각 고유한 장점이 있습니다. 비즈니스 요구사항, 팀 역량, 기술적 복잡성을 종합적으로 고려하여 선택하고, 필요시 점진적 마이그레이션을 통해 목표 아키텍처로 전환하세요!

> 🎯 **SAA 시험 TIP**: 컨테이너 서비스 선택 문제에서는 "규모", "복잡성", "비용", "팀 역량"을 핵심 키워드로 파악하세요. 소규모/단순한 요구사항은 ECS, 대규모/복잡한 요구사항은 EKS가 일반적인 정답입니다!
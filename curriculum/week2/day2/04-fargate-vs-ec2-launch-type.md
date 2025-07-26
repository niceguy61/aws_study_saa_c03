# ![Fargate](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Containers/32/Arch_AWS-Fargate_32.svg) Day 2-2-4: Fargate vs EC2 Launch Type

## 📚 학습 목표
- 관리형 vs 자체 관리 컨테이너 실행 환경의 차이점 이해
- Fargate와 EC2 시작 유형의 장단점 및 적합한 사용 사례 파악
- Fargate 서비스 배포 및 구성 방법 습득
- 두 시작 유형 간의 비용 및 성능 비교 분석
- **SAA-C03 시험 관련**: 비용에 최적화된 아키텍처 설계 도메인 (20%) 핵심 개념

---

## 🏨 관리형 vs 자체 관리 (호텔 vs 펜션) (25분)

![Fargate vs EC2](../images/fargate-vs-ec2.svg)

### 호텔 vs 펜션 비유

#### 비유로 이해하는 차이점
```
호텔 (Fargate):
🏨 특징: 모든 서비스 제공, 관리 불필요
🛏️ 공간: 필요한 객실만 예약
💰 비용: 사용한 객실에 대해서만 지불
🔧 관리: 청소, 유지보수 모두 호텔 책임
🔄 유연성: 객실 업그레이드/다운그레이드 쉬움
⚙️ 제어: 제한된 커스터마이징

펜션/별장 (EC2):
🏠 특징: 건물 전체 임대, 직접 관리
🛏️ 공간: 전체 건물 사용 (사용하지 않는 공간도 포함)
💰 비용: 사용량과 무관하게 전체 비용 지불
🔧 관리: 청소, 유지보수 직접 담당
🔄 유연성: 공간 변경에 제약 있음
⚙️ 제어: 완전한 커스터마이징 가능
```

### Fargate vs EC2 시작 유형 비교

#### 인프라 관리 관점
```
Fargate:
✅ 서버 관리 불필요
✅ 패치 및 업데이트 자동
✅ 용량 계획 불필요
✅ 클러스터 최적화 자동
❌ 호스트 수준 접근 불가
❌ 커널 수준 설정 불가

EC2:
✅ 호스트 수준 완전 제어
✅ 커널 파라미터 조정 가능
✅ 특수 인스턴스 유형 선택 가능
✅ 인스턴스 최적화 가능
❌ 서버 관리 책임
❌ 패치 및 업데이트 직접 수행
❌ 용량 계획 필요
```

#### 리소스 할당 및 격리
```
Fargate:
- CPU/메모리 단위로 정확히 할당
- 작업 수준 리소스 격리
- vCPU 및 메모리 GB 단위 지정
- 최소 0.25 vCPU, 0.5GB 메모리
- 최대 16 vCPU, 120GB 메모리

EC2:
- 인스턴스 유형에 따른 리소스
- 인스턴스 내 컨테이너 간 리소스 경합
- 인스턴스 크기 선택 (t3.micro ~ c5.24xlarge)
- 인스턴스 내 여러 작업 배치 가능
- GPU, 고성능 컴퓨팅 인스턴스 사용 가능
```

---

## 🚀 Fargate 서비스 배포 실습 (40분)

### Fargate 작업 정의 생성

#### Fargate 작업 정의 구성
```
1. AWS 콘솔 → ECS → 작업 정의
2. "새 작업 정의 생성" 클릭
3. 시작 유형 호환성: Fargate
4. 작업 정의 구성:
   - 작업 정의 이름: fargate-demo-app
   - 작업 역할: ecsTaskExecutionRole
   - 네트워크 모드: awsvpc (Fargate 필수)
   - 작업 크기: 0.5 vCPU, 1GB 메모리
5. 컨테이너 정의:
   - 컨테이너 이름: app
   - 이미지: [ECR_REPO_URI]:latest
   - 포트 매핑: 80:80
   - 환경 변수: ENVIRONMENT=production
   - 로그 구성: awslogs 드라이버
6. "생성" 클릭
```

#### Fargate 작업 정의 JSON
```json
{
  "family": "fargate-demo-app",
  "networkMode": "awsvpc",
  "executionRoleArn": "arn:aws:iam::[AWS_ACCOUNT_ID]:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "[ECR_REPO_URI]:latest",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 80,
          "hostPort": 80,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "ENVIRONMENT",
          "value": "production"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/fargate-demo-app",
          "awslogs-region": "[REGION]",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ],
  "requiresCompatibilities": [
    "FARGATE"
  ],
  "cpu": "512",
  "memory": "1024"
}
```

### Fargate 서비스 배포

#### 서비스 생성 및 배포
```
1. AWS 콘솔 → ECS → 클러스터 → [클러스터 선택]
2. "서비스" 탭 → "생성" 클릭
3. 서비스 구성:
   - 시작 유형: FARGATE
   - 작업 정의: fargate-demo-app
   - 서비스 이름: fargate-demo-service
   - 서비스 유형: REPLICA
   - 작업 수: 2
   - 최소 정상 비율: 100%
   - 최대 비율: 200%
4. 배포 구성:
   - 배포 유형: 롤링 업데이트
   - 배포 회로 차단기: 활성화
5. 네트워킹:
   - VPC: [VPC 선택]
   - 서브넷: 여러 가용 영역 선택
   - 보안 그룹: 80 포트 인바운드 허용
   - 퍼블릭 IP 할당: ENABLED
6. 로드 밸런싱:
   - 로드 밸런서 유형: Application Load Balancer
   - 로드 밸런서 이름: fargate-demo-alb
   - 대상 그룹: fargate-demo-tg
   - 상태 확인 경로: /health
7. Auto Scaling:
   - 서비스 Auto Scaling: 활성화
   - 최소 작업 수: 2
   - 최대 작업 수: 10
   - 조정 정책: 대상 추적
   - 정책 이름: cpu-tracking
   - 지표: ECSServiceAverageCPUUtilization
   - 대상 값: 70%
8. "생성" 클릭
```

#### AWS CLI로 Fargate 서비스 배포
```bash
# 서비스 생성
aws ecs create-service \
  --cluster [CLUSTER_NAME] \
  --service-name fargate-demo-service \
  --task-definition fargate-demo-app \
  --desired-count 2 \
  --launch-type FARGATE \
  --platform-version LATEST \
  --network-configuration "awsvpcConfiguration={subnets=[SUBNET_ID_1,SUBNET_ID_2],securityGroups=[SECURITY_GROUP_ID],assignPublicIp=ENABLED}" \
  --load-balancers "targetGroupArn=[TARGET_GROUP_ARN],containerName=app,containerPort=80" \
  --health-check-grace-period-seconds 60 \
  --scheduling-strategy REPLICA \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},maximumPercent=200,minimumHealthyPercent=100"
```

### Fargate 서비스 모니터링 및 스케일링

#### CloudWatch 지표 설정
```
1. AWS 콘솔 → CloudWatch → 대시보드
2. "대시보드 생성" 클릭
3. 대시보드 이름: fargate-monitoring
4. 위젯 추가:
   - 지표 그래프: ECS 서비스 지표
     - CPUUtilization
     - MemoryUtilization
     - RunningTaskCount
   - 로그: /ecs/fargate-demo-app
   - 경보: CPU 사용률 70% 초과
5. "저장" 클릭
```

#### 부하 테스트 및 Auto Scaling 확인
```bash
# 부하 테스트 도구 설치
sudo apt-get install -y apache2-utils

# 부하 테스트 실행
ab -n 10000 -c 100 http://[ALB_DNS_NAME]/

# CloudWatch에서 CPU 사용률 및 작업 수 변화 관찰
# 작업 수가 증가하는지 확인
```

---

## 🔍 EC2 시작 유형 구성 및 비교 (30분)

### EC2 시작 유형 클러스터 구성

#### EC2 용량 공급자 설정
```
1. AWS 콘솔 → ECS → 클러스터
2. "클러스터 생성" 클릭
3. 클러스터 구성:
   - 클러스터 이름: ec2-demo-cluster
   - 인프라: Amazon EC2 인스턴스
4. EC2 인스턴스 구성:
   - 프로비저닝 모델: 온디맨드
   - EC2 인스턴스 유형: t3.medium
   - 인스턴스 수: 2
   - EC2 AMI ID: Amazon ECS 최적화 AMI
   - 루트 EBS 볼륨 크기: 30GB
   - 키 페어: [선택 사항]
5. 네트워킹:
   - VPC: [VPC 선택]
   - 서브넷: 여러 가용 영역 선택
6. "생성" 클릭
```

#### Auto Scaling 그룹 구성
```
1. AWS 콘솔 → EC2 → Auto Scaling 그룹
2. "Auto Scaling 그룹 생성" 클릭
3. 시작 템플릿 생성:
   - AMI: Amazon ECS 최적화 AMI
   - 인스턴스 유형: t3.medium
   - 사용자 데이터:
     #!/bin/bash
     echo "ECS_CLUSTER=ec2-demo-cluster" >> /etc/ecs/ecs.config
4. Auto Scaling 그룹 구성:
   - 그룹 크기: 최소 2, 최대 10
   - 조정 정책: 대상 추적
   - 지표: 평균 CPU 사용률
   - 대상 값: 70%
5. "생성" 클릭
```

### EC2 vs Fargate 성능 비교

#### 성능 테스트 시나리오
```
테스트 시나리오:
1. 동일한 애플리케이션 배포
   - Fargate: 1 vCPU, 2GB 메모리
   - EC2: t3.medium (2 vCPU, 4GB 메모리)

2. 부하 테스트 실행
   - 점진적 부하 증가
   - 동시 사용자 수 증가
   - 지속 시간: 10분

3. 측정 지표
   - 응답 시간 (P95, P99)
   - 처리량 (RPS)
   - CPU 사용률
   - 메모리 사용률
   - 오류율
```

#### 테스트 결과 분석
```
응답 시간 비교:
- Fargate: P95 = 120ms, P99 = 180ms
- EC2: P95 = 100ms, P99 = 150ms
- 결과: EC2가 약 15-20% 빠름

처리량 비교:
- Fargate: 800 RPS
- EC2: 950 RPS
- 결과: EC2가 약 15-20% 높은 처리량

CPU 사용률:
- Fargate: 최대 85%
- EC2: 최대 70%
- 결과: EC2가 더 여유로운 CPU 사용률

확장성:
- Fargate: 자동 확장 시간 약 60초
- EC2: 새 인스턴스 준비 시간 약 3-5분
- 결과: Fargate가 더 빠른 확장
```

---

## 💰 비용 및 성능 비교 (25분)

### 비용 분석 및 비교

#### 시나리오별 비용 계산
```
시나리오 1: 일정한 워크로드 (24/7 실행)
- 애플리케이션: 웹 서비스
- 리소스: 4 vCPU, 8GB 메모리
- 기간: 30일

Fargate 비용:
- vCPU: $0.04048/시간 × 4 vCPU × 24시간 × 30일 = $116.58
- 메모리: $0.004445/GB-시간 × 8GB × 24시간 × 30일 = $25.60
- 총 비용: $142.18/월

EC2 비용 (t3.xlarge, 온디맨드):
- 인스턴스: $0.1664/시간 × 24시간 × 30일 = $119.81
- 총 비용: $119.81/월

EC2 비용 (t3.xlarge, 1년 RI, 선결제 없음):
- 인스턴스: $0.1065/시간 × 24시간 × 30일 = $76.68
- 총 비용: $76.68/월

결과: EC2 예약 인스턴스가 가장 저렴 (Fargate 대비 46% 절감)
```

```
시나리오 2: 변동성 높은 워크로드
- 애플리케이션: 배치 처리
- 리소스: 4 vCPU, 8GB 메모리
- 사용 패턴: 하루 8시간, 주 5일
- 기간: 30일

Fargate 비용:
- 사용 시간: 8시간 × 5일 × 4주 = 160시간/월
- vCPU: $0.04048/시간 × 4 vCPU × 160시간 = $25.91
- 메모리: $0.004445/GB-시간 × 8GB × 160시간 = $5.69
- 총 비용: $31.60/월

EC2 비용 (t3.xlarge, 온디맨드):
- 인스턴스: $0.1664/시간 × 24시간 × 30일 = $119.81
- 총 비용: $119.81/월 (사용하지 않는 시간에도 비용 발생)

결과: Fargate가 가장 저렴 (EC2 대비 74% 절감)
```

#### 비용 최적화 전략
```
Fargate 비용 최적화:
1. 컴퓨팅 절감 플랜 활용
   - 1년 또는 3년 약정
   - 최대 50% 할인

2. Fargate Spot 활용
   - 내결함성 있는 작업에 적합
   - 최대 70% 할인
   - 중단 가능성 있음

3. 리소스 크기 최적화
   - 필요한 만큼만 CPU/메모리 할당
   - CloudWatch 지표 기반 조정

EC2 비용 최적화:
1. 예약 인스턴스 구매
   - 1년 또는 3년 약정
   - 최대 72% 할인

2. Spot 인스턴스 활용
   - 내결함성 있는 워크로드에 적합
   - 최대 90% 할인
   - 중단 가능성 있음

3. 클러스터 Auto Scaling
   - 수요에 따른 인스턴스 수 조정
   - 최소/최대 용량 설정
```

### 워크로드별 최적 선택 가이드

#### 워크로드 특성별 권장 사항
```
Fargate 권장 워크로드:
1. 변동성 높은 트래픽
   - 이유: 사용한 만큼만 비용 지불
   - 예: 이벤트 기반 처리, 배치 작업

2. 관리 오버헤드 최소화 필요
   - 이유: 서버 관리 불필요
   - 예: 소규모 팀, DevOps 리소스 제한

3. 빠른 배포 및 확장 필요
   - 이유: 즉시 확장 가능
   - 예: 마이크로서비스, API 백엔드

4. 중소규모 워크로드
   - 이유: 비용 효율적인 리소스 할당
   - 예: 웹 애플리케이션, 백엔드 API

EC2 권장 워크로드:
1. 일정하고 예측 가능한 워크로드
   - 이유: 예약 인스턴스로 비용 절감
   - 예: 24/7 실행 서비스

2. 리소스 집약적 애플리케이션
   - 이유: 특수 인스턴스 유형 선택 가능
   - 예: 데이터 처리, ML 훈련

3. 커스텀 커널/OS 설정 필요
   - 이유: 호스트 수준 접근 가능
   - 예: 특수 네트워킹, 커널 튜닝

4. 대규모 컨테이너 배포
   - 이유: 비용 효율적인 대규모 배포
   - 예: 수백/수천 개 컨테이너
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### Fargate vs EC2 선택 기준 (필수 암기)
```
비용 관점:
💰 일정한 워크로드: EC2 + 예약 인스턴스
💰 변동성 높은 워크로드: Fargate
💰 대규모 배포: EC2
💰 소규모 배포: Fargate

관리 관점:
🔧 인프라 관리 최소화: Fargate
🔧 완전한 제어 필요: EC2
🔧 특수 인스턴스 유형 필요: EC2
🔧 빠른 배포 중요: Fargate
```

#### 네트워킹 고려사항 (시험 빈출)
```
Fargate 네트워킹:
✅ awsvpc 모드만 지원
✅ 각 작업에 ENI 할당
✅ 보안 그룹 직접 적용 가능
✅ VPC 엔드포인트 사용 가능

EC2 네트워킹:
✅ 모든 네트워크 모드 지원 (awsvpc, bridge, host)
✅ 호스트 네트워크 직접 사용 가능
✅ 더 높은 네트워크 성능 가능
✅ 인스턴스 수준 보안 그룹
```

#### 스케일링 전략 (시험 출제)
```
Fargate 스케일링:
- 작업 수준 스케일링
- 빠른 스케일 아웃 (초 단위)
- 세밀한 리소스 할당
- 자동 용량 관리

EC2 스케일링:
- 인스턴스 수준 스케일링
- 인스턴스 시작 지연 (분 단위)
- 클러스터 용량 관리 필요
- 클러스터 Auto Scaling 구성 필요
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 컨테이너화된 마이크로서비스 아키텍처를 AWS로 마이그레이션하려고 합니다. 워크로드는 업무 시간에만 활성화되며 밤과 주말에는 거의 트래픽이 없습니다. 비용 효율적인 솔루션은?

A) ECS EC2 시작 유형 + 온디맨드 인스턴스  
B) ECS EC2 시작 유형 + 예약 인스턴스  
C) ECS Fargate  
D) 직접 EC2에 Docker 설치  

**정답**: C) ECS Fargate  
**해설**: 변동성이 높은 워크로드(업무 시간에만 활성화)의 경우 Fargate가 가장 비용 효율적임. 사용한 시간에 대해서만 비용을 지불하므로 밤과 주말에 트래픽이 없을 때 비용이 발생하지 않음

**문제 2**: 대규모 컨테이너 워크로드를 24/7 실행해야 하며, 특정 GPU 인스턴스 유형이 필요합니다. 가장 적합한 ECS 구성은?

A) Fargate 시작 유형  
B) EC2 시작 유형 + 온디맨드 인스턴스  
C) EC2 시작 유형 + 예약 인스턴스  
D) EC2 시작 유형 + Spot 인스턴스  

**정답**: C) EC2 시작 유형 + 예약 인스턴스  
**해설**: 대규모 24/7 워크로드의 경우 예약 인스턴스를 사용한 EC2 시작 유형이 가장 비용 효율적임. 특히 GPU 인스턴스가 필요한 경우 Fargate는 지원하지 않으며, 예약 인스턴스를 통해 최대 72%까지 비용 절감 가능

### 📊 시험 대비 체크리스트
- [ ] Fargate와 EC2 시작 유형의 주요 차이점 이해
- [ ] 워크로드 특성에 따른 최적 선택 기준 파악
- [ ] 비용 계산 및 최적화 방법 숙지
- [ ] 네트워킹 및 보안 차이점 이해
- [ ] 관리 오버헤드 vs 제어 수준 트레이드오프 분석
- [ ] 스케일링 전략 및 제한사항 파악
- [ ] 하이브리드 접근법 (Fargate + EC2) 활용 시나리오 이해

---

## 📝 핵심 정리

### Fargate vs EC2 선택 가이드
1. **Fargate 선택 시나리오**: 관리 오버헤드 최소화, 변동성 높은 워크로드, 빠른 배포 필요
2. **EC2 선택 시나리오**: 비용 최적화 중요, 특수 인스턴스 필요, 완전한 제어 필요, 대규모 배포
3. **하이브리드 접근법**: 기본 부하는 EC2 예약 인스턴스, 피크 부하는 Fargate
4. **마이그레이션 경로**: EC2 → Fargate (관리 간소화) 또는 Fargate → EC2 (비용 최적화)

### 공동 책임 모델 관점에서의 차이
- **Fargate**: AWS가 더 많은 책임을 부담 (호스트 인프라, OS 패치, 클러스터 관리)
- **EC2**: 고객이 더 많은 책임을 부담 (인스턴스 관리, OS 패치, 용량 계획)
- **보안 책임**: 두 경우 모두 컨테이너 내부 보안, 데이터, 애플리케이션은 고객 책임

### 보안 그룹 및 IAM 역할 적용
- **Fargate**: 작업 수준에서 보안 그룹 직접 적용, 작업 실행 역할과 작업 역할 분리
- **EC2**: 인스턴스 수준에서 보안 그룹 적용, 인스턴스 프로파일을 통한 IAM 역할 적용
- **VPC 엔드포인트**: 두 경우 모두 활용 가능하나, Fargate는 awsvpc 네트워크 모드만 지원하므로 구성 방식 차이

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. Fargate와 EC2 시작 유형 중 변동성 높은 워크로드에 더 비용 효율적인 것은?
2. 특수 GPU 인스턴스가 필요한 경우 어떤 시작 유형을 선택해야 하는가?
3. 공동 책임 모델 관점에서 OS 패치 책임이 고객에게 있는 시작 유형은?

### 오늘의 학습 목표 달성도
- [ ] 관리형 vs 자체 관리 컨테이너 실행 환경의 차이점 이해
- [ ] Fargate와 EC2 시작 유형의 장단점 및 적합한 사용 사례 파악
- [ ] Fargate 서비스 배포 및 구성 방법 습득
- [ ] 두 시작 유형 간의 비용 및 성능 비교 분석
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [Amazon ECS 시작 유형](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_types.html)
- [AWS Fargate 사용 설명서](https://docs.aws.amazon.com/AmazonECS/latest/userguide/fargate-capacity-providers.html)
- [Amazon ECS 작업 정의](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html)
- [Amazon ECS 보안 모범 사례](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/security.html)

### 📝 SAA-C03 시험 자료
- [AWS 컨테이너 서비스 백서](https://d1.awsstatic.com/whitepapers/aws-container-services.pdf)
- [AWS 비용 최적화 백서](https://d1.awsstatic.com/whitepapers/cost-optimization-leveraging-ec2-spot-instances.pdf)

---

## 🏠 과제 (선택사항)

### Fargate vs EC2 비교 실습
1. **동일 애플리케이션 두 가지 방식으로 배포**:
   - Fargate로 배포
   - EC2 시작 유형으로 배포
   - 성능 및 비용 비교

2. **비용 시뮬레이션**:
   - 다양한 워크로드 시나리오 가정
   - AWS 요금 계산기 활용
   - 최적의 배포 전략 도출

---

> 💡 **오늘의 핵심**: Fargate와 EC2 시작 유형은 호텔과 펜션의 차이와 같습니다. Fargate는 호텔처럼 모든 관리를 AWS가 담당하고 필요한 만큼만 비용을 지불하는 반면, EC2는 펜션처럼 직접 관리해야 하지만 더 많은 제어와 비용 최적화 가능성을 제공합니다. 워크로드 특성과 관리 선호도에 따라 적절한 선택을 하세요!

> 🎯 **SAA 시험 TIP**: Fargate와 EC2 시작 유형 관련 문제는 주로 비용 최적화와 관리 오버헤드 측면에서 출제됩니다. 특히 "특정 워크로드 특성에 가장 적합한 시작 유형"을 묻는 문제에 주의하세요. 변동성, 특수 인스턴스 요구사항, 관리 선호도가 주요 결정 요소입니다!  
C) EC2 시작 유형 + 예약 인스턴스  
D) EC2 시작 유형 + Spot 인스턴스  

**정답**: C) EC2 시작 유형 + 예약 인스턴스  
**해설**: 24/7 실행되는 워크로드는 예약 인스턴스를 통해 비용을 크게 절감할 수 있음. 또한 Fargate는 GPU 인스턴스를 지원하지 않으므로 특정 GPU 요구사항을 충족하려면 EC2 시작 유형이 필요함

### 📊 시험 대비 체크리스트
- [ ] Fargate와 EC2 시작 유형의 주요 차이점 이해
- [ ] 워크로드 특성에 따른 최적 선택 기준 파악
- [ ] 각 시작 유형의 비용 구조 및 최적화 전략
- [ ] 네트워킹 모드 및 제한사항 이해
- [ ] 스케일링 메커니즘 및 성능 특성 비교
- [ ] 관리 오버헤드 차이점 이해
- [ ] 특수 요구사항(GPU, 커스텀 커널 등) 지원 여부

---

## 📝 핵심 정리

### 시작 유형 선택 핵심 원칙
1. **워크로드 패턴 분석**: 일정 vs 변동성
2. **관리 역량 평가**: 인프라 관리 가능 여부
3. **특수 요구사항 확인**: GPU, 커스텀 설정 등
4. **비용 모델 비교**: 장기 vs 단기 비용
5. **확장성 요구사항**: 확장 속도 및 규모

### 비용 최적화 핵심 전략
- **Fargate**: 변동성 워크로드, Compute Savings Plan, Fargate Spot
- **EC2**: 일정한 워크로드, 예약 인스턴스, Spot 인스턴스, 클러스터 Auto Scaling

### 성능 최적화 핵심 전략
- **Fargate**: 적절한 CPU/메모리 할당, 작업 수 최적화
- **EC2**: 인스턴스 유형 선택, 클러스터 배치 전략, 컨테이너 배치 최적화

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. 변동성이 높은 워크로드에 더 비용 효율적인 시작 유형은?
2. GPU 워크로드에 적합한 시작 유형은?
3. Fargate에서 지원하는 네트워크 모드는?

### 오늘의 학습 목표 달성도
- [ ] 관리형 vs 자체 관리 컨테이너 실행 환경의 차이점 이해
- [ ] Fargate와 EC2 시작 유형의 장단점 및 적합한 사용 사례 파악
- [ ] Fargate 서비스 배포 및 구성 방법 습득
- [ ] 두 시작 유형 간의 비용 및 성능 비교 분석
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [Amazon ECS 시작 유형](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_types.html)
- [AWS Fargate 사용자 가이드](https://docs.aws.amazon.com/AmazonECS/latest/userguide/fargate-capacity-providers.html)
- [ECS 비용 최적화](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/cost-optimization.html)
- [ECS 작업 정의 파라미터](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html)

### 📝 SAA-C03 시험 자료
- [AWS 컨테이너 서비스 비교](https://aws.amazon.com/containers/services/)
- [AWS Fargate 요금](https://aws.amazon.com/fargate/pricing/)
- [ECS 모범 사례](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/ecs-bp.html)

---

## 🏠 과제 (선택사항)

### 비용 및 성능 분석
1. **비용 시뮬레이션**:
   - 다양한 워크로드 패턴에 대한 비용 계산
   - EC2 vs Fargate 비용 비교 스프레드시트 작성
   - 다양한 할인 옵션 적용 시 비용 변화 분석

2. **성능 테스트**:
   - 동일한 애플리케이션을 EC2와 Fargate에 배포
   - 부하 테스트 실행 및 성능 지표 수집
   - 비용 대비 성능 분석 보고서 작성

---

> 💡 **오늘의 핵심**: Fargate와 EC2 시작 유형은 호텔과 펜션의 차이와 같습니다. Fargate는 관리 부담 없이 필요한 만큼만 사용하고 비용을 지불하는 호텔과 같고, EC2는 더 많은 관리 책임이 있지만 완전한 제어와 잠재적으로 더 낮은 비용을 제공하는 펜션과 같습니다!

> 🎯 **SAA 시험 TIP**: 워크로드 특성에 따른 Fargate와 EC2 시작 유형 선택 기준을 명확히 이해하세요. 특히 "비용 효율성"과 "관리 오버헤드" 관점에서 어떤 시작 유형이 적합한지는 시험에서 자주 출제되는 핵심 개념입니다!
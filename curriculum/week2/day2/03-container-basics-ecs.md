# Day 2-2-3: 컨테이너 기초 (ECS)

## 📚 학습 목표
- 컨테이너 기술의 기본 개념과 이점 이해
- Docker 이미지 생성 및 ECR 업로드 방법 습득
- Amazon ECS 아키텍처 및 핵심 구성 요소 학습
- ECS 클러스터 및 서비스 구성 실습
- **SAA-C03 시험 관련**: 복원력 아키텍처 설계 도메인 (26%) 핵심 개념

---

## 📦 컨테이너 개념 (배송 컨테이너) (25분)

![Container Concept](../images/container-concept.svg)

### 컨테이너 기술 이해하기

#### 배송 컨테이너 비유
```
전통적인 배송 (가상 머신):
📦 특징: 각 화물마다 전용 트럭 필요
🚚 크기: 큼 (전체 트럭)
⏱️ 시간: 준비 및 이동 시간 김
💰 비용: 높음 (트럭 전체 유지)
🔄 호환성: 트럭마다 다른 규격

표준 컨테이너 배송 (컨테이너):
📦 특징: 표준화된 컨테이너에 화물 적재
🚚 크기: 작음 (필요한 공간만)
⏱️ 시간: 빠른 적재 및 이동
💰 비용: 낮음 (공간 효율적)
🔄 호환성: 모든 운송 수단과 호환
```

#### 컨테이너 vs 가상 머신
```
가상 머신 (VM):
🏢 구조: 하이퍼바이저 + 게스트 OS + 앱
📊 크기: GB 단위 (전체 OS 포함)
⏱️ 시작 시간: 분 단위
💾 격리: 하드웨어 수준 가상화
🔄 이식성: 하이퍼바이저 종속적

컨테이너:
🏢 구조: 컨테이너 런타임 + 앱 + 종속성
📊 크기: MB 단위 (OS 커널 공유)
⏱️ 시작 시간: 초 단위
💾 격리: OS 수준 격리 (네임스페이스, cgroups)
🔄 이식성: 어디서나 동일하게 실행
```

### Docker 기본 개념

#### Docker 아키텍처
```
핵심 구성 요소:
1. Docker 엔진
   - 데몬 프로세스 (dockerd)
   - REST API
   - CLI 클라이언트

2. Docker 이미지
   - 애플리케이션 실행에 필요한 모든 것
   - 레이어 구조 (효율적인 저장)
   - 불변성 (Immutable)

3. Docker 컨테이너
   - 이미지의 실행 인스턴스
   - 격리된 프로세스
   - 생명주기 관리

4. Docker 레지스트리
   - 이미지 저장소
   - Docker Hub (공개)
   - 프라이빗 레지스트리 (ECR)
```

#### Dockerfile 기초
```
Dockerfile 구조:
FROM: 기본 이미지 지정
WORKDIR: 작업 디렉토리 설정
COPY/ADD: 파일 복사
RUN: 빌드 시 명령어 실행
ENV: 환경 변수 설정
EXPOSE: 포트 노출
CMD/ENTRYPOINT: 컨테이너 실행 명령어

예시:
FROM node:14-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

---

## 🐳 Docker 이미지 생성 및 ECR 업로드 실습 (40분)

### 간단한 웹 애플리케이션 컨테이너화

#### 샘플 Node.js 애플리케이션
```javascript
// app.js
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.send(`
    <h1>안녕하세요, AWS SAA 학습자님!</h1>
    <p>컨테이너화된 애플리케이션에 오신 것을 환영합니다.</p>
    <p>현재 시간: ${new Date().toLocaleString()}</p>
    <p>호스트명: ${process.env.HOSTNAME || 'unknown'}</p>
  `);
});

app.get('/health', (req, res) => {
  res.status(200).send('OK');
});

app.listen(port, () => {
  console.log(`애플리케이션이 포트 ${port}에서 실행 중입니다.`);
});
```

#### package.json 파일
```json
{
  "name": "saa-demo-app",
  "version": "1.0.0",
  "description": "SAA 학습용 데모 애플리케이션",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.17.1"
  }
}
```

#### Dockerfile 작성
```dockerfile
# 기본 이미지 선택
FROM node:14-alpine

# 작업 디렉토리 설정
WORKDIR /usr/src/app

# 종속성 파일 복사 및 설치
COPY package*.json ./
RUN npm install

# 애플리케이션 코드 복사
COPY . .

# 포트 노출
EXPOSE 3000

# 애플리케이션 실행
CMD ["node", "app.js"]
```

### Docker 이미지 빌드 및 테스트

#### 이미지 빌드
```bash
# 이미지 빌드
docker build -t saa-demo-app:latest .

# 이미지 확인
docker images

# 컨테이너 실행
docker run -p 3000:3000 saa-demo-app:latest

# 브라우저에서 확인
# http://localhost:3000
```

#### 이미지 태그 지정
```bash
# AWS 계정 ID 확인
aws sts get-caller-identity --query Account --output text

# 이미지 태그 지정
docker tag saa-demo-app:latest [AWS_ACCOUNT_ID].dkr.ecr.[REGION].amazonaws.com/saa-demo-app:latest
```

### ECR 리포지토리 생성 및 이미지 푸시

#### ECR 리포지토리 생성
```bash
# ECR 리포지토리 생성
aws ecr create-repository --repository-name saa-demo-app

# 리포지토리 정보 확인
aws ecr describe-repositories --repository-names saa-demo-app
```

#### ECR 인증 및 이미지 푸시
```bash
# ECR 로그인
aws ecr get-login-password --region [REGION] | docker login --username AWS --password-stdin [AWS_ACCOUNT_ID].dkr.ecr.[REGION].amazonaws.com

# 이미지 푸시
docker push [AWS_ACCOUNT_ID].dkr.ecr.[REGION].amazonaws.com/saa-demo-app:latest

# 이미지 확인
aws ecr list-images --repository-name saa-demo-app
```

---

## 🚢 Amazon ECS 아키텍처 (30분)

### ECS 핵심 구성 요소

#### ECS 아키텍처 개요
```
ECS 주요 구성 요소:
1. 클러스터 (Cluster)
   - 컨테이너를 실행하는 논리적 그룹
   - EC2 또는 Fargate 인프라 포함

2. 작업 정의 (Task Definition)
   - 컨테이너 실행 방법 정의
   - Docker 이미지, CPU/메모리, 포트 매핑 등
   - "컨테이너 실행 설계도"

3. 작업 (Task)
   - 작업 정의의 인스턴스
   - 하나 이상의 컨테이너 그룹
   - 일회성 또는 배치 작업에 적합

4. 서비스 (Service)
   - 지정된 수의 작업 유지
   - 로드 밸런서 통합
   - 자동 복구 기능
   - 장기 실행 애플리케이션에 적합
```

#### 시작 유형 (Launch Type)
```
EC2 시작 유형:
- 사용자가 EC2 인스턴스 관리
- 인스턴스 유형, 크기 선택 가능
- 더 세밀한 제어 가능
- 비용 최적화 가능 (예약 인스턴스)
- 인프라 관리 책임

Fargate 시작 유형:
- 서버리스 컨테이너 실행
- 인프라 관리 불필요
- CPU/메모리 단위로 리소스 지정
- 사용한 만큼만 비용 지불
- 운영 오버헤드 감소
```

### ECS 네트워킹 및 스토리지

#### 네트워킹 모드
```
네트워킹 모드 옵션:
1. awsvpc
   - 각 작업에 ENI 할당
   - 보안 그룹 직접 적용 가능
   - Fargate 필수 모드
   - VPC 내 서비스처럼 동작

2. bridge
   - Docker 기본 네트워크 모드
   - 호스트-컨테이너 포트 매핑
   - EC2 시작 유형에서만 사용 가능

3. host
   - 컨테이너가 호스트 네트워크 직접 사용
   - 포트 충돌 가능성
   - 최고 성능

4. none
   - 네트워크 인터페이스 없음
   - 외부 연결 불가
```

#### 데이터 볼륨 옵션
```
스토리지 옵션:
1. 바인드 마운트
   - 호스트 EC2의 파일/디렉토리
   - 컨테이너 간 데이터 공유
   - EC2 시작 유형에서만 사용 가능

2. Docker 볼륨
   - Docker에서 관리하는 볼륨
   - 컨테이너 수명주기와 독립적
   - EC2 시작 유형에서만 사용 가능

3. EFS 볼륨
   - 영구 스토리지
   - 여러 작업 간 공유
   - EC2 및 Fargate 모두 지원
   - 가용성 높음

4. FSx for Windows
   - Windows 컨테이너용
   - SMB 프로토콜 지원
```

---

## 🛠️ ECS 클러스터 및 서비스 구성 실습 (45분)

### ECS 클러스터 생성

#### 클러스터 생성 (콘솔)
```
1. AWS 콘솔 → ECS → 클러스터
2. "클러스터 생성" 클릭
3. 클러스터 구성:
   - 클러스터 이름: saa-demo-cluster
   - 인프라: AWS Fargate (서버리스)
   - 모니터링: CloudWatch Container Insights 활성화
4. "생성" 클릭
```

#### 클러스터 생성 (AWS CLI)
```bash
# 클러스터 생성
aws ecs create-cluster --cluster-name saa-demo-cluster

# 클러스터 확인
aws ecs describe-clusters --clusters saa-demo-cluster
```

### 작업 정의 생성

#### 작업 정의 생성 (콘솔)
```
1. AWS 콘솔 → ECS → 작업 정의
2. "새 작업 정의 생성" 클릭
3. 시작 유형 호환성: Fargate
4. 작업 정의 구성:
   - 작업 정의 이름: saa-demo-app
   - 작업 역할: ecsTaskExecutionRole
   - 네트워크 모드: awsvpc
   - 작업 크기: 0.5 vCPU, 1GB 메모리
5. 컨테이너 정의:
   - 컨테이너 이름: app
   - 이미지: [AWS_ACCOUNT_ID].dkr.ecr.[REGION].amazonaws.com/saa-demo-app:latest
   - 포트 매핑: 3000
   - 환경 변수: PORT=3000
   - 로그 구성: awslogs 드라이버
6. "생성" 클릭
```

#### 작업 정의 생성 (JSON)
```json
{
  "family": "saa-demo-app",
  "networkMode": "awsvpc",
  "executionRoleArn": "arn:aws:iam::[AWS_ACCOUNT_ID]:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "[AWS_ACCOUNT_ID].dkr.ecr.[REGION].amazonaws.com/saa-demo-app:latest",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 3000,
          "hostPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "PORT",
          "value": "3000"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/saa-demo-app",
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

### ECS 서비스 생성

#### 서비스 생성 (콘솔)
```
1. AWS 콘솔 → ECS → 클러스터 → saa-demo-cluster
2. "서비스" 탭 → "생성" 클릭
3. 서비스 구성:
   - 시작 유형: Fargate
   - 작업 정의: saa-demo-app
   - 서비스 이름: saa-demo-service
   - 작업 수: 2
   - 배포 유형: 롤링 업데이트
4. 네트워킹:
   - VPC: 기본 VPC
   - 서브넷: 여러 가용 영역 선택
   - 보안 그룹: 새 보안 그룹 생성 (3000 포트 허용)
   - 퍼블릭 IP 할당: 활성화
5. 로드 밸런싱:
   - 로드 밸런서 유형: Application Load Balancer
   - 로드 밸런서 이름: saa-demo-alb (새로 생성)
   - 컨테이너-포트 매핑: app:3000
   - 대상 그룹 이름: saa-demo-tg
   - 경로 패턴: /
   - 상태 확인 경로: /health
6. Auto Scaling: 사용 안 함
7. "생성" 클릭
```

#### 서비스 생성 (AWS CLI)
```bash
# 보안 그룹 생성
aws ec2 create-security-group \
  --group-name ecs-demo-sg \
  --description "Security group for ECS demo" \
  --vpc-id [VPC_ID]

# 인바운드 규칙 추가
aws ec2 authorize-security-group-ingress \
  --group-id [SECURITY_GROUP_ID] \
  --protocol tcp \
  --port 3000 \
  --cidr 0.0.0.0/0

# 서비스 생성
aws ecs create-service \
  --cluster saa-demo-cluster \
  --service-name saa-demo-service \
  --task-definition saa-demo-app \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[SUBNET_ID_1,SUBNET_ID_2],securityGroups=[SECURITY_GROUP_ID],assignPublicIp=ENABLED}"
```

### 서비스 테스트 및 모니터링

#### 서비스 접근 및 테스트
```
1. AWS 콘솔 → ECS → 클러스터 → saa-demo-cluster
2. "서비스" 탭 → saa-demo-service 선택
3. "작업" 탭에서 실행 중인 작업 확인
4. 작업 선택 → "퍼블릭 IP" 확인
5. 브라우저에서 접속: http://[PUBLIC_IP]:3000
```

#### CloudWatch 로그 확인
```
1. AWS 콘솔 → CloudWatch → 로그 그룹
2. "/ecs/saa-demo-app" 로그 그룹 선택
3. 로그 스트림 선택하여 컨테이너 로그 확인
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### ECS 시작 유형 선택 (필수 암기)
```
EC2 vs Fargate 선택 기준:
🚢 EC2 시작 유형 적합한 경우:
- 비용 최적화가 중요할 때
- 특정 인스턴스 유형이 필요할 때
- 대규모 워크로드 (100+ 컨테이너)
- GPU 등 특수 하드웨어 필요 시
- 인프라 직접 제어 필요 시

🚀 Fargate 시작 유형 적합한 경우:
- 관리 오버헤드 최소화 필요 시
- 예측 불가능한 워크로드
- 소규모~중간 규모 애플리케이션
- 인프라 관리 불필요
- 빠른 배포와 확장 필요 시
```

#### ECS 네트워킹 모드 (시험 빈출)
```
네트워킹 모드 선택:
✅ awsvpc 모드:
- 각 작업에 고유 ENI 할당
- 보안 그룹 직접 적용 가능
- Fargate 필수 모드
- VPC 내 서비스처럼 동작

✅ bridge 모드:
- Docker 기본 네트워크 모드
- 호스트-컨테이너 포트 매핑
- EC2 시작 유형에서만 사용 가능

✅ host 모드:
- 컨테이너가 호스트 네트워크 직접 사용
- 포트 충돌 가능성
- 최고 성능
```

#### ECS 서비스 vs 작업 (시험 출제)
```
서비스 사용 시나리오:
- 장기 실행 애플리케이션 (웹 서버, API)
- 고가용성 필요 시
- 로드 밸런서 통합 필요 시
- 자동 복구 기능 필요 시

작업 사용 시나리오:
- 일회성 작업 (배치 처리)
- 스케줄된 작업
- 데이터 처리 파이프라인
- 마이그레이션 작업
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 컨테이너화된 마이크로서비스 아키텍처를 AWS로 마이그레이션하려고 합니다. 인프라 관리 부담을 최소화하면서 비용 효율적인 솔루션이 필요합니다. 가장 적합한 접근 방식은?

A) EC2 인스턴스에 Docker 직접 설치  
B) ECS EC2 시작 유형 사용  
C) ECS Fargate 시작 유형 사용  
D) EKS 클러스터 구축  

**정답**: C) ECS Fargate 시작 유형 사용  
**해설**: Fargate는 서버리스 컨테이너 실행 환경으로, 인프라 관리 부담이 없으며 사용한 만큼만 비용을 지불함. 마이크로서비스 아키텍처에 적합하며 관리 오버헤드를 최소화하려는 요구사항에 부합함

**문제 2**: ECS 클러스터에서 실행 중인 컨테이너화된 애플리케이션이 RDS 데이터베이스에 안전하게 접근해야 합니다. 가장 안전한 네트워킹 구성은?

A) 작업 정의에서 bridge 네트워크 모드 사용  
B) 작업 정의에서 host 네트워크 모드 사용  
C) 작업 정의에서 awsvpc 네트워크 모드와 보안 그룹 사용  
D) 퍼블릭 IP를 통해 RDS에 접근  

**정답**: C) 작업 정의에서 awsvpc 네트워크 모드와 보안 그룹 사용  
**해설**: awsvpc 네트워크 모드는 각 작업에 ENI를 할당하고 보안 그룹을 직접 적용할 수 있어, RDS에 대한 접근을 세밀하게 제어할 수 있음. 이는 가장 안전한 네트워킹 구성임

### 📊 시험 대비 체크리스트
- [ ] 컨테이너와 가상 머신의 차이점 이해
- [ ] ECS 핵심 구성 요소 (클러스터, 작업 정의, 작업, 서비스) 파악
- [ ] EC2 vs Fargate 시작 유형 비교 및 사용 시나리오
- [ ] 네트워킹 모드별 특징 및 사용 사례
- [ ] ECS 서비스와 작업의 차이점 및 사용 시나리오
- [ ] ECS와 로드 밸런서 통합 방법
- [ ] 컨테이너 로깅 및 모니터링 옵션

---

## 📝 핵심 정리

### 컨테이너 기술의 장점
1. **리소스 효율성**: OS 커널 공유로 가벼움
2. **일관된 환경**: 개발-테스트-운영 환경 동일
3. **빠른 배포**: 초 단위 시작 시간
4. **격리성**: 애플리케이션 간 충돌 방지
5. **확장성**: 빠른 스케일 아웃/인

### ECS 활용 시나리오
- **마이크로서비스**: 작은 서비스 단위로 분리
- **배치 처리**: 일회성 또는 예약된 작업
- **CI/CD 파이프라인**: 빌드, 테스트, 배포 자동화
- **웹 애플리케이션**: 고가용성 웹 서비스

### ECS 설계 원칙
- **작은 컨테이너**: 단일 책임 원칙
- **상태 비저장**: 외부 스토리지에 상태 저장
- **로깅 중앙화**: CloudWatch Logs 활용
- **보안 강화**: IAM 역할, 보안 그룹 활용
- **자동 복구**: 서비스 자동 복구 기능 활용

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. 컨테이너와 가상 머신의 주요 차이점은?
2. ECS 서비스와 작업의 차이점은?
3. Fargate와 EC2 시작 유형 중 인프라 관리가 필요 없는 것은?

### 오늘의 학습 목표 달성도
- [ ] 컨테이너 기술의 기본 개념과 이점 이해
- [ ] Docker 이미지 생성 및 ECR 업로드 방법 습득
- [ ] Amazon ECS 아키텍처 및 핵심 구성 요소 학습
- [ ] ECS 클러스터 및 서비스 구성 실습
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [Amazon ECS 개발자 가이드](https://docs.aws.amazon.com/ecs/)
- [Amazon ECR 사용자 가이드](https://docs.aws.amazon.com/ecr/)
- [Fargate 사용자 가이드](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [ECS 모범 사례](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/ecs-bp.html)

### 📝 SAA-C03 시험 자료
- [AWS 컨테이너 서비스 개요](https://aws.amazon.com/containers/)
- [ECS vs EKS vs Fargate 비교](https://aws.amazon.com/containers/services/)

---

## 🏠 과제 (선택사항)

### 컨테이너 배포 실습
1. **다중 컨테이너 애플리케이션 배포**:
   - 프론트엔드 + 백엔드 + 데이터베이스 구성
   - 작업 정의에 여러 컨테이너 정의
   - 컨테이너 간 통신 구성

2. **CI/CD 파이프라인 구축**:
   - CodeCommit/GitHub 저장소 설정
   - CodeBuild로 Docker 이미지 빌드
   - CodePipeline으로 ECS 배포 자동화

---

> 💡 **오늘의 핵심**: 컨테이너는 표준화된 배송 컨테이너처럼 애플리케이션과 종속성을 패키징하여 어디서나 일관되게 실행할 수 있게 해줍니다. ECS는 이러한 컨테이너를 AWS 클라우드에서 쉽게 실행하고 관리할 수 있는 완전관리형 서비스입니다!

> 🎯 **SAA 시험 TIP**: ECS의 시작 유형(EC2 vs Fargate)과 네트워킹 모드의 차이점을 명확히 이해하세요. 특히 "어떤 상황에서 어떤 시작 유형이 적합한지"는 시험에서 자주 출제되는 핵심 개념입니다!
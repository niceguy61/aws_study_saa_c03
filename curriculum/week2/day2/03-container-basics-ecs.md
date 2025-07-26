# ![ECS](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Containers/32/Arch_Amazon-Elastic-Container-Service_32.svg) Day 2-2-3: 컨테이너 기초 (ECS)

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

![Docker vs VM Architecture](../images/docker-vs-vm-architecture.svg)

```
가상 머신 (VM):
🏢 구조: 하이퍼바이저 + 게스트 OS + 앱
�  크기: GB 단위 (전체 OS 포함)
⏱️ 시작 시간: 분 단위
💾 격리: 하드웨어 수준 가상화
🔄 이식성: 하이퍼바이저 종속적

컨테이너:
🏢 구조: 컨테이너 런타임 + 앱 + 종속성
�  크기: MB 단위 (OS 커널 공유)
⏱️ 시작 시간: 초 단위
💾 격리: OS 수준 격리 (네임스페이스, cgroups)
🔄 이식성: 어디서나 동일하게 실행
```

### Docker 기본 개념 - "컨테이너의 근간 기술"

#### Docker의 탄생 배경 - "개발자의 영원한 고민 해결"
```
전통적인 개발 환경 문제:
😫 "내 컴퓨터에서는 잘 되는데..." 증후군
- 개발 환경: Windows 10, Node.js 14
- 테스트 환경: Ubuntu 18.04, Node.js 12
- 운영 환경: CentOS 7, Node.js 16
- 결과: 각 환경마다 다른 오류 발생

Docker의 해결책:
✅ "한 번 만들면 어디서나 동일하게 실행"
- 개발자 로컬: Docker 컨테이너
- 테스트 서버: 동일한 Docker 컨테이너
- 운영 서버: 동일한 Docker 컨테이너
- 결과: 모든 환경에서 동일한 동작 보장

![Docker Workflow](../images/docker-workflow.svg)
```

#### Docker 아키텍처 - "레고 블록 시스템"

![Docker Architecture](../images/docker-architecture.svg)

```
Docker 생태계 구성 요소:

1. Docker 엔진 (Docker Engine) = 레고 조립 기계
   📦 Docker 데몬 (dockerd): 백그라운드에서 실행되는 핵심 서비스
   🔌 REST API: 다른 프로그램이 Docker와 통신하는 인터페이스
   💻 Docker CLI: 사용자가 명령어로 Docker를 조작하는 도구
   
   실제 동작:
   - 사용자: "docker run nginx" 명령어 입력
   - Docker CLI: REST API를 통해 데몬에게 요청 전달
   - Docker 데몬: nginx 컨테이너 생성 및 실행

2. Docker 이미지 (Image) = 레고 설계도
   📋 특징: 애플리케이션 실행에 필요한 모든 것을 포함
   - 운영체제 기본 파일들
   - 애플리케이션 코드
   - 라이브러리 및 종속성
   - 환경 변수 설정
   - 실행 명령어
   
   🧱 레이어 구조 (Layer Architecture):

![Docker Image Layers](../images/docker-image-layers.svg)

   ```
   Layer 4: 애플리케이션 코드 (app.js)
   Layer 3: npm install (node_modules)
   Layer 2: package.json 복사
   Layer 1: Node.js 런타임
   Layer 0: Ubuntu 기본 OS
   ```
   
   💡 레이어의 장점:
   - 효율적 저장: 동일한 레이어는 재사용
   - 빠른 빌드: 변경된 레이어만 다시 생성
   - 네트워크 효율성: 변경된 레이어만 전송

3. Docker 컨테이너 (Container) = 조립된 레고 작품
   🏃‍♂️ 특징: 이미지의 실행 인스턴스
   - 격리된 프로세스 공간
   - 독립적인 파일 시스템
   - 자체 네트워크 인터페이스
   - 생명주기 관리 (시작, 중지, 재시작, 삭제)
   
   실제 예시:
   - nginx 이미지 → nginx 컨테이너 (웹 서버 실행)
   - mysql 이미지 → mysql 컨테이너 (데이터베이스 실행)
   - 하나의 이미지로 여러 컨테이너 생성 가능

4. Docker 레지스트리 (Registry) = 레고 설계도 도서관
   🏪 Docker Hub: 공개 이미지 저장소
   - 공식 이미지: nginx, mysql, node, python 등
   - 커뮤니티 이미지: 개발자들이 공유한 이미지
   - 무료 사용 가능 (제한 있음)
   
   🏢 프라이빗 레지스트리: 기업용 이미지 저장소
   - AWS ECR (Elastic Container Registry)
   - 보안이 중요한 기업 애플리케이션
   - 접근 권한 제어 가능
```

#### Docker 핵심 개념 - "가상화 vs 컨테이너화"
```
가상 머신 (Virtual Machine) 방식:
🏢 구조:
   애플리케이션 A | 애플리케이션 B
   게스트 OS A    | 게스트 OS B
   하이퍼바이저 (VMware, VirtualBox)
   호스트 OS (Windows, Linux)
   물리적 하드웨어

📊 특징:
   - 크기: 수 GB (전체 OS 포함)
   - 시작 시간: 수십 초 ~ 수 분
   - 리소스 사용: 높음 (각각 독립적인 OS)
   - 격리 수준: 매우 높음 (하드웨어 수준)

컨테이너 (Container) 방식:
🏢 구조:
   애플리케이션 A | 애플리케이션 B
   컨테이너 런타임 (Docker Engine)
   호스트 OS (Linux)
   물리적 하드웨어

📊 특징:
   - 크기: 수십 MB ~ 수백 MB (앱 + 종속성만)
   - 시작 시간: 수 초 이내
   - 리소스 사용: 낮음 (OS 커널 공유)
   - 격리 수준: 높음 (프로세스 수준)

실제 비교 예시:
가상 머신으로 웹 서버 실행:
- Ubuntu VM: 2GB
- 시작 시간: 30초
- 메모리 사용: 512MB (OS) + 256MB (앱) = 768MB

컨테이너로 웹 서버 실행:
- nginx 컨테이너: 50MB
- 시작 시간: 2초
- 메모리 사용: 10MB (앱만)
```

#### Dockerfile 완전 정복 - "컨테이너 레시피"
```
Dockerfile = 요리 레시피

기본 구조와 명령어:

1. FROM - 기본 재료 선택
   FROM node:14-alpine
   의미: Node.js 14가 설치된 Alpine Linux를 기본으로 사용
   
   선택 기준:
   - node:14-alpine: 가벼운 Linux (5MB)
   - node:14: 일반 Debian 기반 (300MB)
   - node:14-slim: 중간 크기 (50MB)

2. WORKDIR - 작업 공간 설정
   WORKDIR /usr/src/app
   의미: 컨테이너 내부의 /usr/src/app 디렉토리에서 작업
   
   효과:
   - 이후 모든 명령어가 이 디렉토리에서 실행
   - 디렉토리가 없으면 자동 생성
   - cd /usr/src/app과 동일한 효과

3. COPY vs ADD - 파일 복사
   COPY package*.json ./
   의미: 호스트의 package.json, package-lock.json을 현재 디렉토리로 복사
   
   COPY vs ADD 차이점:
   - COPY: 단순 파일 복사 (권장)
   - ADD: 압축 파일 자동 해제, URL 다운로드 지원

4. RUN - 빌드 시 명령어 실행
   RUN npm install
   의미: 이미지 빌드 중에 npm install 실행
   
   최적화 팁:
   # 비효율적 (레이어 많음)
   RUN apt-get update
   RUN apt-get install -y curl
   RUN apt-get install -y vim
   
   # 효율적 (레이어 적음)
   RUN apt-get update && \
       apt-get install -y curl vim && \
       apt-get clean

5. ENV - 환경 변수 설정
   ENV NODE_ENV=production
   ENV PORT=3000
   의미: 컨테이너 실행 시 환경 변수 설정

6. EXPOSE - 포트 노출 선언
   EXPOSE 3000
   의미: 컨테이너가 3000번 포트를 사용한다고 선언
   주의: 실제 포트 매핑은 docker run -p 옵션으로 설정

7. CMD vs ENTRYPOINT - 실행 명령어
   CMD ["node", "app.js"]
   의미: 컨테이너 시작 시 실행할 기본 명령어
   
   CMD vs ENTRYPOINT 차이:
   - CMD: docker run 시 명령어로 덮어쓰기 가능
   - ENTRYPOINT: 항상 실행되는 고정 명령어

완전한 Dockerfile 예시:
```dockerfile
# 1. 기본 이미지 선택 (Node.js 14 + Alpine Linux)
FROM node:14-alpine

# 2. 메타데이터 추가
LABEL maintainer="saa-student@example.com"
LABEL description="SAA 학습용 Node.js 애플리케이션"

# 3. 작업 디렉토리 설정
WORKDIR /usr/src/app

# 4. 종속성 파일 먼저 복사 (Docker 캐시 최적화)
COPY package*.json ./

# 5. 종속성 설치
RUN npm ci --only=production && \
    npm cache clean --force

# 6. 애플리케이션 코드 복사
COPY . .

# 7. 애플리케이션 사용자 생성 (보안)
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001

# 8. 파일 소유권 변경
RUN chown -R nextjs:nodejs /usr/src/app
USER nextjs

# 9. 환경 변수 설정
ENV NODE_ENV=production
ENV PORT=3000

# 10. 포트 노출
EXPOSE 3000

# 11. 헬스체크 추가
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1

# 12. 실행 명령어
CMD ["node", "app.js"]
```

Docker 빌드 최적화 팁:
1. .dockerignore 파일 사용
   ```
   node_modules
   npm-debug.log
   .git
   .gitignore
   README.md
   .env
   coverage
   .nyc_output
   ```

2. 멀티 스테이지 빌드 (고급)
   ```dockerfile
   # 빌드 스테이지
   FROM node:14-alpine AS builder
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci
   COPY . .
   RUN npm run build
   
   # 실행 스테이지
   FROM node:14-alpine AS runner
   WORKDIR /app
   COPY --from=builder /app/dist ./dist
   COPY --from=builder /app/node_modules ./node_modules
   CMD ["node", "dist/app.js"]
   ```
```

---

## 🐳 Docker 실습: 처음부터 끝까지 (50분)

### Docker 설치 및 환경 설정 (10분)

#### Docker 설치 확인
```bash
# Docker 버전 확인
docker --version
# 출력 예시: Docker version 20.10.17, build 100c701

# Docker 정보 확인
docker info

# Docker 실행 테스트
docker run hello-world
```

#### Docker 기본 명령어 익히기
```bash
# 이미지 관련 명령어
docker images                    # 로컬 이미지 목록 확인
docker pull nginx               # 이미지 다운로드
docker rmi nginx               # 이미지 삭제

# 컨테이너 관련 명령어
docker ps                      # 실행 중인 컨테이너 확인
docker ps -a                   # 모든 컨테이너 확인 (중지된 것 포함)
docker run nginx              # 컨테이너 실행
docker stop [컨테이너ID]       # 컨테이너 중지
docker rm [컨테이너ID]         # 컨테이너 삭제

# 유용한 옵션들
docker run -d nginx           # 백그라운드 실행 (detached)
docker run -p 8080:80 nginx   # 포트 매핑 (호스트:컨테이너)
docker run --name my-nginx nginx  # 컨테이너 이름 지정
docker exec -it [컨테이너ID] /bin/bash  # 실행 중인 컨테이너에 접속
```

### 단계별 애플리케이션 컨테이너화 실습 (40분)

#### 1단계: 프로젝트 디렉토리 생성
```bash
# 프로젝트 디렉토리 생성
mkdir saa-docker-demo
cd saa-docker-demo

# 파일 구조 확인
ls -la
```

#### 2단계: Node.js 애플리케이션 작성
```javascript
// app.js - 더 풍부한 기능의 데모 애플리케이션
const express = require('express');
const os = require('os');
const app = express();
const port = process.env.PORT || 3000;

// 시작 시간 기록
const startTime = new Date();

// 요청 카운터
let requestCount = 0;

// 미들웨어: 모든 요청 로깅
app.use((req, res, next) => {
  requestCount++;
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.url} - 요청 #${requestCount}`);
  next();
});

// 메인 페이지
app.get('/', (req, res) => {
  const uptime = Math.floor((new Date() - startTime) / 1000);
  res.send(`
    <!DOCTYPE html>
    <html>
    <head>
        <title>SAA Docker Demo</title>
        <style>
            body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
            .container { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
            .info { background: #e3f2fd; padding: 15px; border-radius: 5px; margin: 10px 0; }
            .success { color: #4caf50; }
            .docker-info { background: #f3e5f5; padding: 15px; border-radius: 5px; margin: 10px 0; }
        </style>
    </head>
    <body>
        <div class="container">
            <h1 class="success">🐳 Docker 컨테이너 실행 성공!</h1>
            <p>안녕하세요, AWS SAA 학습자님! 컨테이너화된 애플리케이션에 오신 것을 환영합니다.</p>
            
            <div class="info">
                <h3>📊 애플리케이션 정보</h3>
                <ul>
                    <li><strong>현재 시간:</strong> ${new Date().toLocaleString('ko-KR')}</li>
                    <li><strong>서버 시작 시간:</strong> ${startTime.toLocaleString('ko-KR')}</li>
                    <li><strong>실행 시간:</strong> ${uptime}초</li>
                    <li><strong>총 요청 수:</strong> ${requestCount}</li>
                </ul>
            </div>
            
            <div class="docker-info">
                <h3>🐳 컨테이너 정보</h3>
                <ul>
                    <li><strong>호스트명:</strong> ${os.hostname()}</li>
                    <li><strong>플랫폼:</strong> ${os.platform()}</li>
                    <li><strong>아키텍처:</strong> ${os.arch()}</li>
                    <li><strong>Node.js 버전:</strong> ${process.version}</li>
                    <li><strong>메모리 사용량:</strong> ${Math.round(process.memoryUsage().rss / 1024 / 1024)}MB</li>
                </ul>
            </div>
            
            <div class="info">
                <h3>🔗 API 엔드포인트</h3>
                <ul>
                    <li><a href="/health">GET /health</a> - 헬스체크</li>
                    <li><a href="/info">GET /info</a> - 시스템 정보</li>
                    <li><a href="/env">GET /env</a> - 환경 변수</li>
                </ul>
            </div>
        </div>
    </body>
    </html>
  `);
});

// 헬스체크 엔드포인트
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: Math.floor((new Date() - startTime) / 1000),
    requests: requestCount
  });
});

// 시스템 정보 엔드포인트
app.get('/info', (req, res) => {
  res.json({
    hostname: os.hostname(),
    platform: os.platform(),
    architecture: os.arch(),
    nodeVersion: process.version,
    memory: {
      total: Math.round(os.totalmem() / 1024 / 1024),
      free: Math.round(os.freemem() / 1024 / 1024),
      used: Math.round(process.memoryUsage().rss / 1024 / 1024)
    },
    cpu: os.cpus().length,
    loadAverage: os.loadavg()
  });
});

// 환경 변수 엔드포인트
app.get('/env', (req, res) => {
  // 민감한 정보 제외하고 환경 변수 표시
  const safeEnv = {};
  Object.keys(process.env).forEach(key => {
    if (!key.toLowerCase().includes('password') && 
        !key.toLowerCase().includes('secret') &&
        !key.toLowerCase().includes('key')) {
      safeEnv[key] = process.env[key];
    }
  });
  res.json(safeEnv);
});

// 에러 처리
app.use((err, req, res, next) => {
  console.error('에러 발생:', err);
  res.status(500).json({ error: '서버 내부 오류' });
});

// 서버 시작
app.listen(port, '0.0.0.0', () => {
  console.log(`🚀 SAA Docker Demo 애플리케이션이 포트 ${port}에서 실행 중입니다.`);
  console.log(`📅 시작 시간: ${startTime.toLocaleString('ko-KR')}`);
  console.log(`🐳 컨테이너 호스트명: ${os.hostname()}`);
});

// 종료 시그널 처리 (Graceful Shutdown)
process.on('SIGTERM', () => {
  console.log('SIGTERM 신호를 받았습니다. 서버를 종료합니다...');
  process.exit(0);
});

process.on('SIGINT', () => {
  console.log('SIGINT 신호를 받았습니다. 서버를 종료합니다...');
  process.exit(0);
});
```

#### 3단계: package.json 작성
```json
{
  "name": "saa-docker-demo",
  "version": "1.0.0",
  "description": "AWS SAA 학습용 Docker 데모 애플리케이션",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "echo \"테스트 스크립트가 여기에 들어갑니다\" && exit 0"
  },
  "keywords": ["aws", "saa", "docker", "container", "demo"],
  "author": "SAA Student",
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^2.0.20"
  },
  "engines": {
    "node": ">=14.0.0"
  }
}
```

#### 4단계: .dockerignore 파일 작성
```bash
# .dockerignore - Docker 빌드 시 제외할 파일들
node_modules
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# 로그 파일
*.log

# 런타임 데이터
pids
*.pid
*.seed
*.pid.lock

# 커버리지 디렉토리
coverage
.nyc_output

# 의존성 디렉토리
jspm_packages/

# 환경 변수 파일
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Git 관련
.git
.gitignore

# 문서 파일
README.md
CHANGELOG.md

# IDE 설정
.vscode/
.idea/
*.swp
*.swo

# OS 생성 파일
.DS_Store
Thumbs.db
```

#### 5단계: 최적화된 Dockerfile 작성
```dockerfile
# 멀티 스테이지 빌드를 사용한 최적화된 Dockerfile

# 1단계: 빌드 스테이지
FROM node:18-alpine AS builder

# 메타데이터 추가
LABEL stage=builder
LABEL description="SAA Docker Demo - Build Stage"

# 작업 디렉토리 설정
WORKDIR /app

# 종속성 파일 복사 (Docker 레이어 캐싱 최적화)
COPY package*.json ./

# 종속성 설치 (개발 의존성 포함)
RUN npm ci --include=dev

# 소스 코드 복사
COPY . .

# 빌드 프로세스 (실제 프로젝트에서는 번들링, 컴파일 등)
RUN npm run test

# 2단계: 실행 스테이지
FROM node:18-alpine AS runner

# 메타데이터 추가
LABEL maintainer="saa-student@example.com"
LABEL description="AWS SAA 학습용 Docker 데모 애플리케이션"
LABEL version="1.0.0"

# 보안을 위한 사용자 생성
RUN addgroup -g 1001 -S nodejs && \
    adduser -S appuser -u 1001 -G nodejs

# 작업 디렉토리 설정
WORKDIR /app

# 빌드 스테이지에서 필요한 파일만 복사
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/app.js ./

# 파일 소유권 변경
RUN chown -R appuser:nodejs /app

# 비특권 사용자로 전환
USER appuser

# 환경 변수 설정
ENV NODE_ENV=production
ENV PORT=3000

# 포트 노출
EXPOSE 3000

# 헬스체크 추가
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

# 애플리케이션 실행
CMD ["node", "app.js"]
```

#### 6단계: Docker 이미지 빌드 및 테스트
```bash
# 현재 디렉토리 파일 확인
ls -la
# 출력: app.js, package.json, Dockerfile, .dockerignore

# Docker 이미지 빌드
docker build -t saa-docker-demo:v1.0 .

# 빌드 과정 상세 확인
docker build -t saa-docker-demo:v1.0 --progress=plain .

# 빌드된 이미지 확인
docker images | grep saa-docker-demo

# 이미지 상세 정보 확인
docker inspect saa-docker-demo:v1.0

# 이미지 레이어 확인
docker history saa-docker-demo:v1.0
```

#### 7단계: 컨테이너 실행 및 테스트
```bash
# 컨테이너 실행 (포트 매핑)
docker run -d -p 3000:3000 --name saa-demo saa-docker-demo:v1.0

# 실행 중인 컨테이너 확인
docker ps

# 컨테이너 로그 확인
docker logs saa-demo

# 실시간 로그 확인
docker logs -f saa-demo

# 애플리케이션 테스트
curl http://localhost:3000
curl http://localhost:3000/health
curl http://localhost:3000/info

# 브라우저에서 확인
# http://localhost:3000

# 컨테이너 내부 접속
docker exec -it saa-demo /bin/sh

# 컨테이너 내부에서 프로세스 확인
ps aux

# 컨테이너 내부에서 네트워크 확인
netstat -tlnp

# 컨테이너 종료 및 삭제
docker stop saa-demo
docker rm saa-demo
```

#### 8단계: Docker 이미지 최적화 확인
```bash
# 이미지 크기 비교
docker images

# 이미지 레이어 분석
docker history saa-docker-demo:v1.0

# 컨테이너 리소스 사용량 확인
docker stats saa-demo

# 컨테이너 내부 파일 시스템 확인
docker exec saa-demo du -sh /*
```

### Amazon ECR (Elastic Container Registry) 완전 정복

#### ECR이란? - "Docker Hub의 AWS 버전"
```
ECR의 특징:
🏢 완전 관리형: AWS가 인프라 관리
🔒 보안 강화: IAM 통합, 이미지 스캔
🌍 고가용성: 여러 AZ에 복제
💰 비용 효율: 사용한 만큼만 지불
🔄 Docker 호환: 표준 Docker 명령어 사용

ECR vs Docker Hub:
Docker Hub (공개):
- 무료 계정: 제한적 사용
- 공개 이미지: 누구나 접근 가능
- 속도 제한: pull 횟수 제한
- 보안: 기본적인 보안 기능

Amazon ECR (프라이빗):
- AWS 계정 기반: 완전한 접근 제어
- 프라이빗 이미지: 권한 있는 사용자만 접근
- 무제한: 속도 제한 없음
- 고급 보안: 이미지 취약점 스캔, 암호화
```

#### ECR 리포지토리 생성 및 관리
```bash
# 1. AWS CLI 설정 확인
aws configure list
aws sts get-caller-identity

# 2. ECR 리포지토리 생성 (기본 설정)
aws ecr create-repository \
    --repository-name saa-docker-demo \
    --region ap-northeast-2

# 3. ECR 리포지토리 생성 (고급 설정)
aws ecr create-repository \
    --repository-name saa-docker-demo \
    --image-scanning-configuration scanOnPush=true \
    --encryption-configuration encryptionType=AES256 \
    --region ap-northeast-2

# 4. 생성된 리포지토리 확인
aws ecr describe-repositories \
    --repository-names saa-docker-demo \
    --region ap-northeast-2

# 5. 모든 ECR 리포지토리 목록 확인
aws ecr describe-repositories --region ap-northeast-2

# 6. 리포지토리 URI 추출 (스크립트에서 사용)
REPO_URI=$(aws ecr describe-repositories \
    --repository-names saa-docker-demo \
    --region ap-northeast-2 \
    --query 'repositories[0].repositoryUri' \
    --output text)
echo "Repository URI: $REPO_URI"
```

#### ECR 인증 및 로그인
```bash
# 1. ECR 로그인 토큰 생성 및 Docker 로그인
aws ecr get-login-password --region ap-northeast-2 | \
docker login --username AWS --password-stdin \
[AWS_ACCOUNT_ID].dkr.ecr.ap-northeast-2.amazonaws.com

# 2. 로그인 성공 확인
# 출력: Login Succeeded

# 3. 로그인 정보 확인 (선택사항)
cat ~/.docker/config.json

# 4. 환경 변수로 계정 ID 설정 (편의성)
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export AWS_REGION=ap-northeast-2
echo "AWS Account ID: $AWS_ACCOUNT_ID"
echo "AWS Region: $AWS_REGION"
```

#### Docker 이미지 태그 지정 및 푸시
```bash
# 1. 현재 로컬 이미지 확인
docker images | grep saa-docker-demo

# 2. ECR용 이미지 태그 생성
docker tag saa-docker-demo:v1.0 \
$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/saa-docker-demo:v1.0

# 3. latest 태그도 생성
docker tag saa-docker-demo:v1.0 \
$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/saa-docker-demo:latest

# 4. 태그가 생성된 이미지 확인
docker images | grep saa-docker-demo

# 5. ECR에 이미지 푸시 (v1.0)
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/saa-docker-demo:v1.0

# 6. ECR에 이미지 푸시 (latest)
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/saa-docker-demo:latest

# 7. 푸시 진행 상황 확인
# 출력 예시:
# The push refers to repository [123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/saa-docker-demo]
# 5f70bf18a086: Pushed
# d1b1b3f1d3f1: Pushed
# ...
# v1.0: digest: sha256:abc123... size: 1234
```

#### ECR 이미지 관리 및 확인
```bash
# 1. ECR 리포지토리의 이미지 목록 확인
aws ecr list-images \
    --repository-name saa-docker-demo \
    --region ap-northeast-2

# 2. 이미지 상세 정보 확인
aws ecr describe-images \
    --repository-name saa-docker-demo \
    --region ap-northeast-2

# 3. 특정 태그 이미지 정보 확인
aws ecr describe-images \
    --repository-name saa-docker-demo \
    --image-ids imageTag=v1.0 \
    --region ap-northeast-2

# 4. 이미지 크기 및 푸시 시간 확인
aws ecr describe-images \
    --repository-name saa-docker-demo \
    --region ap-northeast-2 \
    --query 'imageDetails[*].[imageTags[0],imageSizeInBytes,imagePushedAt]' \
    --output table

# 5. 이미지 취약점 스캔 결과 확인 (스캔 활성화된 경우)
aws ecr describe-image-scan-findings \
    --repository-name saa-docker-demo \
    --image-id imageTag=v1.0 \
    --region ap-northeast-2
```

#### ECR에서 이미지 다운로드 및 실행 테스트
```bash
# 1. 로컬 이미지 삭제 (테스트를 위해)
docker rmi saa-docker-demo:v1.0
docker rmi $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/saa-docker-demo:v1.0

# 2. ECR에서 이미지 다운로드
docker pull $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/saa-docker-demo:v1.0

# 3. 다운로드된 이미지 확인
docker images | grep saa-docker-demo

# 4. ECR 이미지로 컨테이너 실행
docker run -d -p 3000:3000 --name saa-demo-from-ecr \
$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/saa-docker-demo:v1.0

# 5. 컨테이너 실행 확인
docker ps | grep saa-demo-from-ecr

# 6. 애플리케이션 테스트
curl http://localhost:3000/health

# 7. 컨테이너 정리
docker stop saa-demo-from-ecr
docker rm saa-demo-from-ecr
```

#### ECR 고급 기능 활용
```bash
# 1. 이미지 수명 주기 정책 설정 (오래된 이미지 자동 삭제)
cat > lifecycle-policy.json << EOF
{
    "rules": [
        {
            "rulePriority": 1,
            "description": "Keep last 10 images",
            "selection": {
                "tagStatus": "tagged",
                "countType": "imageCountMoreThan",
                "countNumber": 10
            },
            "action": {
                "type": "expire"
            }
        },
        {
            "rulePriority": 2,
            "description": "Delete untagged images older than 1 day",
            "selection": {
                "tagStatus": "untagged",
                "countType": "sinceImagePushed",
                "countUnit": "days",
                "countNumber": 1
            },
            "action": {
                "type": "expire"
            }
        }
    ]
}
EOF

# 2. 수명 주기 정책 적용
aws ecr put-lifecycle-policy \
    --repository-name saa-docker-demo \
    --lifecycle-policy-text file://lifecycle-policy.json \
    --region ap-northeast-2

# 3. 리포지토리 정책 설정 (다른 계정 접근 허용)
cat > repository-policy.json << EOF
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowPull",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::ANOTHER-ACCOUNT-ID:root"
            },
            "Action": [
                "ecr:GetDownloadUrlForLayer",
                "ecr:BatchGetImage",
                "ecr:BatchCheckLayerAvailability"
            ]
        }
    ]
}
EOF

# 4. 리포지토리 정책 적용
aws ecr set-repository-policy \
    --repository-name saa-docker-demo \
    --policy-text file://repository-policy.json \
    --region ap-northeast-2

# 5. 이미지 스캔 수동 실행
aws ecr start-image-scan \
    --repository-name saa-docker-demo \
    --image-id imageTag=v1.0 \
    --region ap-northeast-2
```

#### ECR 비용 최적화 팁
```bash
# 1. 리포지토리 크기 확인
aws ecr describe-repositories \
    --repository-names saa-docker-demo \
    --region ap-northeast-2 \
    --query 'repositories[0].repositorySizeInBytes'

# 2. 사용하지 않는 이미지 정리
# 태그가 없는 이미지 목록 확인
aws ecr list-images \
    --repository-name saa-docker-demo \
    --filter tagStatus=UNTAGGED \
    --region ap-northeast-2

# 3. 태그가 없는 이미지 일괄 삭제
aws ecr batch-delete-image \
    --repository-name saa-docker-demo \
    --image-ids "$(aws ecr list-images \
        --repository-name saa-docker-demo \
        --filter tagStatus=UNTAGGED \
        --query 'imageIds[*]' \
        --output json)" \
    --region ap-northeast-2

# 4. 특정 태그 이미지 삭제
aws ecr batch-delete-image \
    --repository-name saa-docker-demo \
    --image-ids imageTag=old-version \
    --region ap-northeast-2
```

#### 실습 정리 스크립트
```bash
#!/bin/bash
# cleanup-ecr-demo.sh - ECR 실습 정리 스크립트

echo "🧹 ECR 실습 환경 정리를 시작합니다..."

# 1. 실행 중인 컨테이너 정리
echo "1. 컨테이너 정리 중..."
docker stop $(docker ps -q --filter "name=saa-demo") 2>/dev/null || true
docker rm $(docker ps -aq --filter "name=saa-demo") 2>/dev/null || true

# 2. 로컬 이미지 정리
echo "2. 로컬 이미지 정리 중..."
docker rmi $(docker images -q "saa-docker-demo") 2>/dev/null || true
docker rmi $(docker images -q "*saa-docker-demo*") 2>/dev/null || true

# 3. ECR 리포지토리 삭제 (선택사항)
read -p "ECR 리포지토리를 삭제하시겠습니까? (y/N): " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    echo "3. ECR 리포지토리 삭제 중..."
    aws ecr delete-repository \
        --repository-name saa-docker-demo \
        --force \
        --region ap-northeast-2 2>/dev/null || true
fi

# 4. 임시 파일 정리
echo "4. 임시 파일 정리 중..."
rm -f lifecycle-policy.json repository-policy.json

echo "✅ 정리 완료!"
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
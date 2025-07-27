# Day 2-1-5: 부하 테스트 실습

## 📚 학습 목표
- 성능 테스트 방법론 및 주요 개념 이해
- Apache Bench를 활용한 부하 테스트 구현 방법 습득
- Auto Scaling 동작 확인 및 성능 분석 방법 학습
- 실제 워크로드에 맞는 부하 테스트 시나리오 설계 능력 개발
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## 📚 성능 테스트 방법론 (25분)

![Load Testing Methodology](../images/load-testing-methodology.svg)

### 부하 테스트의 기본 개념

#### 성능 테스트 유형
```
부하 테스트 (Load Testing):
📊 목적: 예상 부하에서의 시스템 성능 측정
🔄 방식: 일반적인 사용 패턴 시뮬레이션
🎯 결과: 응답 시간, 처리량, 리소스 사용률
📈 예시: 평균 사용자 수로 일상적 작업 수행

스트레스 테스트 (Stress Testing):
📊 목적: 시스템 한계 및 장애 지점 파악
🔄 방식: 극단적 부하 조건 생성
🎯 결과: 최대 용량, 장애 모드, 복구 능력
📈 예시: 최대 예상 사용자의 2-3배 부하

스파이크 테스트 (Spike Testing):
📊 목적: 갑작스러운 부하 증가 대응력 측정
🔄 방식: 짧은 시간 내 급격한 부하 증가
🎯 결과: 확장성, 안정성, 복구 시간
📈 예시: 플래시 세일, 이벤트 시작 시뮬레이션

내구성 테스트 (Endurance Testing):
📊 목적: 장시간 부하에서의 시스템 안정성 확인
🔄 방식: 일정 부하를 장시간 유지
🎯 결과: 메모리 누수, 성능 저하, 리소스 고갈
📈 예시: 24시간 이상 지속적 부하 유지
```

#### 주요 성능 지표
```
응답 시간 (Response Time):
- 정의: 요청 전송부터 응답 수신까지 시간
- 측정: 평균, 중앙값, 백분위수(P95, P99)
- 중요성: 사용자 경험 직접 영향
- 목표 설정: 웹 페이지 < 2초, API < 200ms

처리량 (Throughput):
- 정의: 단위 시간당 처리 요청 수
- 측정: RPS(초당 요청), TPS(초당 트랜잭션)
- 중요성: 시스템 용량 및 확장성 지표
- 목표 설정: 예상 피크 트래픽의 1.5-2배

오류율 (Error Rate):
- 정의: 총 요청 중 실패한 요청 비율
- 측정: 백분율 (%), 오류 유형별 분류
- 중요성: 시스템 안정성 및 신뢰성 지표
- 목표 설정: 일반적으로 < 0.1%

리소스 사용률 (Resource Utilization):
- 정의: CPU, 메모리, 디스크, 네트워크 사용량
- 측정: 평균 및 최대 사용률 (%)
- 중요성: 병목 지점 식별, 용량 계획
- 목표 설정: 피크 시 70-80% 이하
```

### 테스트 계획 및 설계

#### 테스트 시나리오 설계
```
사용자 여정 분석:
1. 핵심 사용자 경로 식별
   - 로그인 → 검색 → 상세 보기 → 장바구니 → 결제
   - 각 단계별 비중 및 중요도 평가

2. 사용자 행동 패턴 모델링
   - 페이지 체류 시간 (Think Time)
   - 세션 길이 및 단계 간 전환 확률
   - 반복 행동 및 패턴

3. 데이터 변동성 고려
   - 다양한 입력 데이터 준비
   - 캐시 히트/미스 시나리오
   - 데이터 크기 변화 (작은/큰 페이로드)
```

#### 부하 모델 정의
```
단계적 부하 증가:
- 시작: 최소 사용자 수 (예: 10명)
- 증가: 점진적 사용자 증가 (예: 매 2분마다 10명씩)
- 최대: 목표 최대 부하 (예: 500명)
- 지속: 각 단계별 안정화 시간 (예: 5분)

일정 부하 유지:
- 사용자 수: 예상 평균 부하 (예: 200명)
- 지속 시간: 충분한 데이터 수집 (예: 30분)
- 목적: 안정적 상태에서의 성능 측정

스파이크 부하:
- 기본 부하: 일반적 사용자 수 (예: 100명)
- 스파이크: 갑작스런 증가 (예: 500명, 2분간)
- 회복: 스파이크 후 정상화 관찰
- 목적: Auto Scaling 반응 및 복구 테스트
```

#### 테스트 환경 구성
```
테스트 환경 요구사항:
1. 격리된 환경
   - 프로덕션과 유사한 구성
   - 다른 시스템 영향 최소화
   - 테스트 전용 VPC 또는 계정

2. 모니터링 설정
   - CloudWatch 대시보드 구성
   - 사용자 정의 지표 설정
   - 로그 수집 및 분석 준비

3. 데이터 준비
   - 테스트용 데이터셋 구성
   - 프로덕션과 유사한 데이터 볼륨
   - 민감 정보 제거 또는 마스킹
```

---

## 🛠️ Apache Bench를 활용한 부하 테스트 (40분)

### Apache Bench 소개 및 설정

#### Apache Bench 기본 개념
```
Apache Bench (ab) 소개:
- 정의: HTTP 서버 성능 측정 명령줄 도구
- 특징: 경량, 간단한 사용법, 다양한 지표 제공
- 용도: 웹 서버, API 엔드포인트 부하 테스트
- 한계: 단일 URL 테스트, 복잡한 시나리오 제한적

주요 기능:
- 동시 연결 수 지정
- 총 요청 수 설정
- 타임아웃 구성
- 기본 인증 지원
- 헤더 및 쿠키 설정
- 결과 상세 보고서
```

#### 테스트 웹 서버 구성 (Amazon Linux 2023)

**1단계: 간단한 웹 서버 설치 및 구성**
```bash
#!/bin/bash
# setup-webserver.sh - Amazon Linux 2023용 웹 서버 설정 스크립트

# 시스템 업데이트
sudo dnf update -y

# Apache 웹 서버 설치
sudo dnf install -y httpd

# 웹 서버 시작 및 부팅 시 자동 시작 설정
sudo systemctl start httpd
sudo systemctl enable httpd

# 방화벽 설정 (80 포트 허용)
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload

# 간단한 테스트 페이지 생성
sudo tee /var/www/html/index.html > /dev/null <<EOF
<!DOCTYPE html>
<html>
<head>
    <title>Load Test Server</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; }
        .container { max-width: 800px; margin: 0 auto; }
        .info { background: #f0f0f0; padding: 20px; border-radius: 5px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 Load Test Server</h1>
        <div class="info">
            <p><strong>Server Time:</strong> $(date)</p>
            <p><strong>Hostname:</strong> $(hostname)</p>
            <p><strong>Instance ID:</strong> $(curl -s http://169.254.169.254/latest/meta-data/instance-id)</p>
            <p><strong>Availability Zone:</strong> $(curl -s http://169.254.169.254/latest/meta-data/placement/availability-zone)</p>
        </div>
        <h2>Test Endpoints</h2>
        <ul>
            <li><a href="/">/</a> - Main page</li>
            <li><a href="/health">/health</a> - Health check</li>
            <li><a href="/load">/load</a> - CPU load simulation</li>
            <li><a href="/memory">/memory</a> - Memory usage simulation</li>
        </ul>
    </div>
</body>
</html>
EOF

# 헬스 체크 엔드포인트
sudo tee /var/www/html/health.html > /dev/null <<EOF
{"status": "healthy", "timestamp": "$(date -Iseconds)", "server": "$(hostname)"}
EOF

# CPU 부하 시뮬레이션 페이지
sudo tee /var/www/html/load.html > /dev/null <<EOF
<!DOCTYPE html>
<html>
<head><title>CPU Load Test</title></head>
<body>
    <h1>CPU Load Simulation</h1>
    <p>This page simulates CPU load for testing purposes.</p>
    <script>
        // CPU 집약적 작업 시뮬레이션
        function cpuIntensiveTask() {
            const start = Date.now();
            let result = 0;
            for (let i = 0; i < 1000000; i++) {
                result += Math.sqrt(i) * Math.random();
            }
            return result;
        }
        
        const loadResult = cpuIntensiveTask();
        document.write('<p>Load test completed. Result: ' + loadResult.toFixed(2) + '</p>');
        document.write('<p>Processing time: ' + (Date.now() - performance.now()).toFixed(2) + 'ms</p>');
    </script>
</body>
</html>
EOF

# 메모리 사용 시뮬레이션 페이지
sudo tee /var/www/html/memory.html > /dev/null <<EOF
<!DOCTYPE html>
<html>
<head><title>Memory Usage Test</title></head>
<body>
    <h1>Memory Usage Simulation</h1>
    <p>This page simulates memory usage for testing purposes.</p>
    <script>
        // 메모리 사용 시뮬레이션
        const memoryArray = [];
        for (let i = 0; i < 100000; i++) {
            memoryArray.push(new Array(100).fill(Math.random()));
        }
        document.write('<p>Memory test completed. Array length: ' + memoryArray.length + '</p>');
        document.write('<p>Estimated memory usage: ~' + (memoryArray.length * 100 * 8 / 1024 / 1024).toFixed(2) + ' MB</p>');
    </script>
</body>
</html>
EOF

# 서버 상태 확인
sudo systemctl status httpd

echo "✅ 웹 서버 설정 완료!"
echo "🌐 브라우저에서 http://$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4) 접속 가능"
echo "🔧 부하 테스트 준비 완료"
```

**2단계: 스크립트 실행**
```bash
# 스크립트 파일 생성
vim setup-webserver.sh

# 실행 권한 부여
chmod +x setup-webserver.sh

# 스크립트 실행
./setup-webserver.sh
```

#### Apache Bench 설치 및 구성
```
Amazon Linux 2023에 설치:
```bash
# Apache Bench 설치
sudo dnf install -y httpd-tools

# 버전 확인
ab -V
```

테스트 인스턴스 요구사항:
- 충분한 CPU 및 메모리 (최소 t3.medium)
- 테스트 대상과 다른 가용 영역 (선택사항)
- 충분한 네트워크 대역폭
- 적절한 보안 그룹 설정 (아웃바운드 트래픽 허용)
```

#### 기본 명령어 및 옵션
```
기본 구문:
```bash
ab -n [요청 수] -c [동시 연결 수] [URL]
```

주요 옵션:
- `-n`: 총 요청 수
- `-c`: 동시 연결 수
- `-t`: 테스트 실행 시간 (초)
- `-p`: POST 데이터 파일
- `-T`: 콘텐츠 타입 (POST/PUT)
- `-H`: 추가 헤더 설정
- `-C`: 쿠키 설정
- `-k`: HTTP KeepAlive 활성화
- `-v`: 상세 출력 레벨

예제 명령:
```bash
# 기본 GET 요청 테스트
ab -n 1000 -c 10 http://example.com/

# POST 요청 테스트
ab -n 1000 -c 10 -p data.json -T 'application/json' http://api.example.com/users

# 헤더 및 쿠키 설정
ab -n 1000 -c 10 -H 'Authorization: Bearer token' -C 'session=123' http://example.com/dashboard
```
```

### 실습: 웹 애플리케이션 부하 테스트

#### 테스트 시나리오 구성
```
시나리오 1: 기본 성능 측정
- 목적: 기준 성능 수치 확립
- 구성: 낮은 동시 사용자 수 (10명)
- 지속 시간: 짧은 테스트 (1분)
- 명령어:
```bash
ab -n 1000 -c 10 http://[ALB-DNS-NAME]/
```

시나리오 2: 점진적 부하 증가
- 목적: 부하 증가에 따른 성능 변화 관찰
- 구성: 단계별 동시 사용자 증가 (10→50→100)
- 지속 시간: 각 단계 5분
- 명령어:
```bash
# 10명 동시 사용자
ab -n 6000 -c 10 http://[ALB-DNS-NAME]/

# 50명 동시 사용자
ab -n 30000 -c 50 http://[ALB-DNS-NAME]/

# 100명 동시 사용자
ab -n 60000 -c 100 http://[ALB-DNS-NAME]/
```

시나리오 3: 스파이크 테스트
- 목적: Auto Scaling 반응 테스트
- 구성: 갑작스런 고부하 (200명 동시 사용자)
- 지속 시간: 10분
- 명령어:
```bash
ab -n 120000 -c 200 -t 600 http://[ALB-DNS-NAME]/
```
```

#### 결과 분석 및 해석
```
주요 결과 지표:
1. 처리량 (Throughput)
   - Requests per second: 초당 처리 요청 수
   - Transfer rate: 초당 전송 데이터 양

2. 응답 시간 (Response Time)
   - Time per request: 요청당 평균 처리 시간
   - Percentage of requests served within time: 백분위 응답 시간
   - 중요 지표: 평균, 중앙값, P95, P99

3. 연결 상태
   - Failed requests: 실패한 요청 수
   - Complete requests: 완료된 요청 수
   - Connection Times: 연결 단계별 시간

결과 해석 예시:
```
Server Software:        nginx/1.18.0
Server Hostname:        alb-123456789.us-east-1.elb.amazonaws.com
Server Port:            80

Document Path:          /
Document Length:        12345 bytes

Concurrency Level:      100
Time taken for tests:   60.123 seconds
Complete requests:      60000
Failed requests:        12
Write errors:           0
Total transferred:      753123456 bytes
HTML transferred:       741234567 bytes
Requests per second:    998.12 [#/sec] (mean)
Time per request:       100.189 [ms] (mean)
Time per request:       1.002 [ms] (mean, across all concurrent requests)
Transfer rate:          12234.56 [Kbytes/sec] received

Connection Times (ms)
              min  mean[+/-sd] median   max
Connect:        2   15  12.3     12     210
Processing:    10   85  25.6     78     450
Waiting:        8   70  20.1     65     380
Total:         12  100  30.2     90     520

Percentage of the requests served within a certain time (ms)
  50%     90
  66%    110
  75%    120
  80%    130
  90%    150
  95%    180
  98%    220
  99%    250
 100%    520 (longest request)
```

분석 포인트:
- 초당 약 1,000 요청 처리 (목표 달성?)
- 평균 응답 시간 100ms (목표 이내?)
- P95 응답 시간 180ms (SLA 충족?)
- 최대 응답 시간 520ms (허용 범위?)
- 실패율 0.02% (12/60000) (허용 범위?)
```

### 다양한 부하 테스트 도구 소개

#### 고급 부하 테스트 도구
```
JMeter:
- 특징: GUI 기반, 복잡한 시나리오, 분산 테스트
- 장점: 다양한 프로토콜 지원, 상세 보고서
- 단점: 설정 복잡, 리소스 소모 큼
- 적합: 복잡한 사용자 여정, 다단계 시나리오

Locust:
- 특징: Python 기반, 코드로 시나리오 정의
- 장점: 확장성 좋음, 실시간 웹 UI
- 단점: 코딩 지식 필요
- 적합: 개발자 친화적 환경, 맞춤형 시나리오

Gatling:
- 특징: Scala 기반, 고성능, DSL 제공
- 장점: 적은 리소스로 높은 부하 생성
- 단점: 학습 곡선 존재
- 적합: 고성능 테스트, CI/CD 통합

AWS 서비스:
- Distributed Load Testing: AWS 솔루션
- DevOps Guru: 성능 이상 감지
- CloudWatch Synthetics: 사용자 여정 모니터링
```

#### 클라우드 환경에서의 부하 테스트 고려사항
```
분산 테스트 구성:
- 여러 리전에서 테스트 실행
- 실제 사용자 지리적 분포 반영
- 충분한 테스트 인스턴스 프로비저닝

비용 관리:
- 테스트 기간 최적화
- 스팟 인스턴스 활용
- 불필요한 리소스 정리
- 비용 알림 설정

제한사항 고려:
- AWS 서비스 할당량 확인
- 사전 부하 테스트 승인 요청
- 점진적 부하 증가로 문제 최소화
- 프로덕션 영향 방지 대책
```

---

## 🔄 Auto Scaling 동작 확인 (25분)

### 테스트 환경 모니터링

#### CloudWatch 대시보드 구성
```
핵심 지표 대시보드:
1. EC2 인스턴스 지표
   - CPUUtilization
   - NetworkIn/NetworkOut
   - StatusCheckFailed
   - DiskReadOps/DiskWriteOps

2. Auto Scaling 그룹 지표
   - GroupMinSize/GroupMaxSize
   - GroupDesiredCapacity
   - GroupInServiceInstances
   - GroupPendingInstances
   - GroupTerminatingInstances

3. 로드 밸런서 지표
   - RequestCount
   - TargetResponseTime
   - HTTPCode_Target_2XX_Count
   - HTTPCode_Target_5XX_Count
   - HealthyHostCount/UnHealthyHostCount

4. 사용자 정의 지표 (선택사항)
   - 애플리케이션 특화 지표
   - 비즈니스 지표 (트랜잭션/초 등)
```

#### 실시간 모니터링 설정
```
CloudWatch 경보 구성:
- CPU 사용률 > 80% (5분 연속)
- 5XX 오류 > 1% (1분 연속)
- 응답 시간 > 2초 (5분 연속)
- 비정상 호스트 > 0 (1분 연속)

로그 모니터링:
- CloudWatch Logs Insights 쿼리 준비
- 오류 패턴 검색 필터
- 로그 그룹 통합 대시보드

알림 설정:
- SNS 주제 생성
- 이메일/SMS 알림 구성
- Slack/Teams 통합 (선택사항)
```

### Auto Scaling 동작 분석

#### 스케일링 활동 추적
```
스케일링 활동 확인 방법:
1. AWS 콘솔
   - EC2 → Auto Scaling 그룹 → 활동 탭
   - 활동 내역, 상태, 세부 정보 확인

2. AWS CLI
```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name my-asg
```

3. CloudTrail 이벤트
   - 이벤트 유형: `RunInstances`, `TerminateInstances`
   - 소스: `autoscaling.amazonaws.com`

주요 확인 사항:
- 스케일링 트리거 원인
- 활동 성공/실패 여부
- 용량 변경 내역
- 타임스탬프 및 소요 시간
```

#### 성능 지표 상관관계 분석
```
지표 상관관계 분석:
1. 부하 증가와 CPU 사용률
   - 부하 증가 → CPU 사용률 증가 → 스케일 아웃
   - 지연 시간: 부하 감지부터 스케일링까지

2. 인스턴스 수와 응답 시간
   - 인스턴스 증가 → 부하 분산 → 응답 시간 감소
   - 효과 측정: 스케일링 전후 P95 응답 시간

3. 스케일링 활동과 오류율
   - 스케일링 중 일시적 오류 증가?
   - 용량 부족으로 인한 오류 감소 효과

4. 워밍업 시간과 성능
   - 새 인스턴스 추가 후 성능 안정화 시간
   - 워밍업 설정의 적절성 평가
```

#### 최적화 포인트 식별
```
스케일링 정책 최적화:
1. 반응 속도
   - 부하 증가 감지부터 용량 확보까지 시간
   - 목표: 성능 저하 최소화 (일반적으로 < 5분)
   - 개선: 메트릭 기간 단축, 임계값 조정

2. 안정성
   - 불필요한 스케일링 활동 빈도
   - 목표: 플래핑(빈번한 확장/축소) 방지
   - 개선: 쿨다운 기간 조정, 단계적 정책

3. 비용 효율성
   - 리소스 활용률 (평균 CPU 사용률)
   - 목표: 70-80% 활용률 유지
   - 개선: 목표 활용률 조정, 인스턴스 유형 변경

4. 예측 정확도 (예측적 스케일링)
   - 예측 용량 vs 실제 필요 용량
   - 목표: 예측 오차 최소화
   - 개선: 더 많은 기록 데이터 확보, 패턴 분석
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### 성능 테스트 유형 (필수 암기)
```
부하 테스트 vs 스트레스 테스트:
✅ 부하 테스트: 예상 부하에서의 성능 측정
✅ 스트레스 테스트: 시스템 한계 및 장애 지점 파악

스파이크 테스트 vs 내구성 테스트:
✅ 스파이크 테스트: 갑작스런 부하 증가 대응력
✅ 내구성 테스트: 장시간 부하에서의 안정성
```

#### 성능 지표 및 모니터링 (시험 빈출)
```
핵심 성능 지표:
✅ 응답 시간: 평균, P95, P99
✅ 처리량: RPS, TPS
✅ 오류율: 성공/실패 비율
✅ 리소스 사용률: CPU, 메모리, 디스크, 네트워크

CloudWatch 모니터링:
✅ 기본 지표 vs 상세 모니터링
✅ 사용자 정의 지표
✅ 복합 경보
✅ 대시보드 및 통합
```

#### Auto Scaling 최적화 (시험 출제)
```
스케일링 트리거:
✅ 리액티브: 메트릭 기반 동적 스케일링
✅ 프로액티브: 예측적 스케일링, 일정 기반

성능 최적화 매개변수:
✅ 워밍업 시간
✅ 쿨다운 기간
✅ 최소/최대/원하는 용량
✅ 단계 조정 vs 대상 추적
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 새로운 전자상거래 웹사이트를 출시할 예정이며, 출시 첫날 높은 트래픽이 예상됩니다. 시스템이 예상 부하를 처리할 수 있는지 확인하기 위한 가장 적절한 테스트 유형은?

A) 단위 테스트  
B) 통합 테스트  
C) 부하 테스트  
D) 회귀 테스트  

**정답**: C) 부하 테스트  
**해설**: 부하 테스트는 예상되는 사용자 부하에서 시스템의 성능을 측정하는 데 가장 적합합니다. 이를 통해 응답 시간, 처리량, 오류율 등을 측정하여 시스템이 예상 트래픽을 처리할 수 있는지 확인할 수 있습니다. 단위 테스트와 통합 테스트는 기능적 정확성을 검증하는 데 중점을 두며, 회귀 테스트는 변경 사항이 기존 기능에 영향을 미치지 않는지 확인하는 데 사용됩니다.

**문제 2**: Auto Scaling 그룹이 구성된 웹 애플리케이션에서 부하 테스트 중 CPU 사용률이 증가했지만 새 인스턴스가 예상보다 늦게 추가되었습니다. 이 지연을 최소화하기 위한 가장 효과적인 방법은?

A) 대상 추적 정책의 목표 CPU 사용률을 낮춤  
B) 단계 조정 정책으로 변경  
C) 쿨다운 기간을 줄임  
D) 인스턴스 워밍업 시간을 줄임  

**정답**: A) 대상 추적 정책의 목표 CPU 사용률을 낮춤  
**해설**: 대상 추적 정책의 목표 CPU 사용률을 낮추면 시스템이 더 일찍 스케일링을 시작하여 부하 증가에 더 빠르게 대응할 수 있습니다. 예를 들어, 목표를 70%에서 50%로 낮추면 CPU 사용률이 50%에 도달할 때 이미 스케일링이 시작됩니다. 쿨다운 기간은 스케일링 활동 후 추가 스케일링을 제한하는 것이므로 초기 스케일링 지연에는 영향이 없습니다. 인스턴스 워밍업 시간은 새 인스턴스가 서비스를 시작한 후 메트릭에 기여하기 시작하는 시점에 영향을 미치지만, 스케일링 결정 자체의 지연에는 직접적인 영향이 없습니다.

### 📊 시험 대비 체크리스트
- [ ] 다양한 성능 테스트 유형과 적합한 사용 사례 이해
- [ ] 주요 성능 지표 및 목표 설정 방법 파악
- [ ] CloudWatch를 활용한 모니터링 및 경보 구성 방법 이해
- [ ] Auto Scaling 동작 원리 및 최적화 매개변수 숙지
- [ ] 부하 테스트 결과 분석 및 해석 방법 이해
- [ ] 다양한 부하 테스트 도구의 장단점 및 적합한 사용 사례 파악
- [ ] 클라우드 환경에서의 부하 테스트 고려사항 이해

---

## 📝 핵심 정리

### 성능 테스트 방법론 요약
1. **목적 명확화**: 용량 검증, 병목 식별, 확장성 테스트 등 명확한 목표 설정
2. **시나리오 설계**: 실제 사용자 행동 패턴 기반 현실적 시나리오 구성
3. **점진적 접근**: 기본 성능 측정부터 시작하여 단계적으로 부하 증가
4. **종합적 모니터링**: 애플리케이션, 인프라, 네트워크 등 전체 스택 모니터링

### 부하 테스트 도구 선택 가이드
- **간단한 API/웹 테스트**: Apache Bench, wrk, siege
- **복잡한 사용자 시나리오**: JMeter, Locust, Gatling
- **대규모 분산 테스트**: AWS Distributed Load Testing, k6 cloud
- **지속적 통합**: Gatling, k6, Artillery (CI/CD 파이프라인 통합)

### Auto Scaling 최적화 전략
- **선제적 대응**: 예측적 스케일링으로 알려진 패턴에 미리 대비
- **반응 속도 개선**: 적절한 메트릭 및 임계값으로 빠른 스케일링 보장
- **안정성 확보**: 쿨다운 및 워밍업 시간 최적화로 불필요한 스케일링 방지
- **비용 효율성**: 목표 활용률 및 인스턴스 유형 최적화로 비용 절감

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. 시스템의 최대 용량과 장애 지점을 파악하기 위한 테스트 유형은?
2. Apache Bench에서 동시 연결 수를 지정하는 옵션은?
3. Auto Scaling 그룹의 스케일링 활동을 확인할 수 있는 AWS 콘솔 메뉴는?

### 오늘의 학습 목표 달성도
- [ ] 성능 테스트 방법론 및 주요 개념 이해
- [ ] Apache Bench를 활용한 부하 테스트 구현 방법 습득
- [ ] Auto Scaling 동작 확인 및 성능 분석 방법 학습
- [ ] 실제 워크로드에 맞는 부하 테스트 시나리오 설계 능력 개발
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [AWS 성능 효율성 기둥](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/welcome.html)
- [Amazon CloudWatch 사용 설명서](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Auto Scaling 모니터링](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-monitoring-features.html)
- [AWS Distributed Load Testing 솔루션](https://aws.amazon.com/solutions/implementations/distributed-load-testing/)

### 📝 SAA-C03 시험 자료
- [AWS 성능 효율성 모범 사례](https://d1.awsstatic.com/whitepapers/architecture/AWS-Performance-Efficiency-Pillar.pdf)
- [AWS 운영 우수성 모범 사례](https://d1.awsstatic.com/whitepapers/architecture/AWS-Operational-Excellence-Pillar.pdf)

---

## 🏠 과제 (선택사항)

### 부하 테스트 및 Auto Scaling 분석
1. **종합 부하 테스트 시나리오 구현**:
   - 다양한 부하 패턴 테스트 (점진적, 일정, 스파이크)
   - 결과 데이터 수집 및 분석
   - 성능 병목 식별 및 해결 방안 제시

2. **Auto Scaling 최적화**:
   - 테스트 결과 기반 스케일링 정책 조정
   - 다양한 매개변수 설정 테스트
   - 최적의 비용-성능 균형점 도출

---

> 💡 **오늘의 핵심**: 부하 테스트는 시스템의 성능과 확장성을 검증하는 필수 과정입니다. Apache Bench와 같은 도구로 다양한 부하 시나리오를 시뮬레이션하고, CloudWatch로 시스템 동작을 모니터링하며, Auto Scaling 설정을 최적화하여 비용 효율적이면서도 안정적인 아키텍처를 구축하세요!

> 🎯 **SAA 시험 TIP**: 성능 테스트와 Auto Scaling 관련 문제에서는 "특정 상황에 가장 적합한 테스트 유형" 또는 "성능 문제 해결을 위한 최적의 접근법"을 묻는 질문이 자주 출제됩니다. 다양한 테스트 유형의 목적과 특성, 그리고 CloudWatch 지표와 Auto Scaling 매개변수의 관계를 명확히 이해하고 있어야 합니다!
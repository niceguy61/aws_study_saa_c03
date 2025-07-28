# 🔧 Day 2-5-3: Week2 통합 실습

## 📚 학습 목표
- Week2에서 학습한 모든 기술을 통합하여 실제 아키텍처 구축
- EC2, Auto Scaling, ALB, CloudFront를 연동한 3-tier 아키텍처 구현
- 부하 테스트를 통한 성능 검증 및 최적화
- 실무에서 사용할 수 있는 완전한 웹 애플리케이션 인프라 구축
- **SAA-C03 시험 관련**: 복원력 + 고성능 아키텍처 통합 설계

---

## 🏗️ 프로젝트 개요: "대학교 온라인 수강신청 시스템" (15분)

### 프로젝트 시나리오
```
배경:
🏫 ABC 대학교 (학생 수: 20,000명)
📅 수강신청 기간: 2월, 8월 (연 2회)
👥 동시 접속자: 평소 100명 → 수강신청 시 10,000명
⏰ 피크 시간: 수강신청 시작 후 첫 1시간

요구사항:
✅ 고가용성: 99.9% 이상
✅ 확장성: 트래픽 급증 시 자동 대응
✅ 성능: 응답 시간 2초 이내
✅ 보안: HTTPS 필수
✅ 글로벌: 해외 교환학생도 사용
✅ 비용 효율성: 평소에는 최소 비용
```

### 아키텍처 설계
```
3-Tier 아키텍처:

1. Presentation Tier (프론트엔드):
   📱 웹 브라우저 → CloudFront → S3 (정적 웹사이트)
   
2. Application Tier (백엔드):
   🌐 CloudFront → ALB → Auto Scaling Group (EC2)
   
3. Data Tier (데이터베이스):
   💾 RDS (MySQL) - Multi-AZ 구성

추가 구성 요소:
🔍 Route 53: DNS 관리
📊 CloudWatch: 모니터링 및 알람
🔐 Certificate Manager: SSL 인증서
```

---

## 🛠️ 1단계: 기본 인프라 구축 (30분)

### VPC 및 네트워크 설정

#### VPC 생성
```
VPC 구성:
- VPC 이름: university-vpc
- CIDR: 10.0.0.0/16
- 가용 영역: 2개 (ap-northeast-2a, ap-northeast-2c)

서브넷 구성:
퍼블릭 서브넷:
- public-subnet-1: 10.0.1.0/24 (ap-northeast-2a)
- public-subnet-2: 10.0.2.0/24 (ap-northeast-2c)

프라이빗 서브넷:
- private-subnet-1: 10.0.11.0/24 (ap-northeast-2a)  
- private-subnet-2: 10.0.12.0/24 (ap-northeast-2c)

인터넷 게이트웨이:
- 이름: university-igw
- VPC에 연결

라우팅 테이블:
- 퍼블릭: 0.0.0.0/0 → IGW
- 프라이빗: 기본 로컬 라우팅만
```

### 보안 그룹 생성
```
웹 서버 보안 그룹 (web-sg):
인바운드 규칙:
- HTTP (80): 0.0.0.0/0
- HTTPS (443): 0.0.0.0/0  
- SSH (22): 내 IP만

아웃바운드 규칙:
- 모든 트래픽: 0.0.0.0/0

ALB 보안 그룹 (alb-sg):
인바운드 규칙:
- HTTP (80): 0.0.0.0/0
- HTTPS (443): 0.0.0.0/0

아웃바운드 규칙:
- HTTP (80): web-sg
- HTTPS (443): web-sg
```

### RDS 데이터베이스 구성
```
RDS 설정:
- 엔진: MySQL 8.0
- 인스턴스 클래스: db.t3.micro (프리티어)
- 스토리지: 20GB gp2
- Multi-AZ: 활성화 (고가용성)
- 서브넷 그룹: private-subnet-1, private-subnet-2
- 보안 그룹: MySQL (3306) - web-sg에서만 접근

데이터베이스 정보:
- DB 이름: university
- 사용자명: admin
- 비밀번호: [안전한 비밀번호 설정]
```

---

## 🖥️ 2단계: 웹 애플리케이션 서버 구성 (35분)

### EC2 인스턴스 템플릿 생성

#### 시작 템플릿 설정
```
시작 템플릿 구성:
- 이름: university-web-template
- AMI: Amazon Linux 2
- 인스턴스 유형: t3.micro
- 키 페어: [기존 키 페어 선택]
- 보안 그룹: web-sg
- IAM 역할: EC2-CloudWatch-Role (CloudWatch 접근용)

사용자 데이터 스크립트:
```bash
#!/bin/bash
yum update -y
yum install -y httpd php php-mysql

# Apache 시작 및 자동 시작 설정
systemctl start httpd
systemctl enable httpd

# 웹 애플리케이션 파일 생성
cat > /var/www/html/index.php << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>ABC 대학교 수강신청 시스템</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
        .container { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        .header { color: #2c3e50; text-align: center; }
        .info { background: #e8f4fd; padding: 15px; border-radius: 5px; margin: 20px 0; }
        .server-info { background: #f0f8ff; padding: 15px; border-radius: 5px; margin: 10px 0; }
        .button { background: #3498db; color: white; padding: 10px 20px; border: none; border-radius: 5px; cursor: pointer; }
    </style>
</head>
<body>
    <div class="container">
        <h1 class="header">🎓 ABC 대학교 수강신청 시스템</h1>
        
        <div class="info">
            <h3>📚 시스템 상태</h3>
            <p><strong>현재 시간:</strong> <?php echo date('Y-m-d H:i:s'); ?></p>
            <p><strong>서버 상태:</strong> <span style="color: green;">정상 운영</span></p>
            <p><strong>수강신청 기간:</strong> 2024년 2월 1일 ~ 2월 7일</p>
        </div>
        
        <div class="server-info">
            <h3>🖥️ 서버 정보</h3>
            <p><strong>서버 ID:</strong> <?php echo gethostname(); ?></p>
            <p><strong>서버 IP:</strong> <?php echo $_SERVER['SERVER_ADDR']; ?></p>
            <p><strong>클라이언트 IP:</strong> <?php echo $_SERVER['REMOTE_ADDR']; ?></p>
            <p><strong>처리 시간:</strong> <?php echo date('Y-m-d H:i:s'); ?></p>
        </div>
        
        <div style="text-align: center; margin-top: 30px;">
            <button class="button" onclick="location.reload()">🔄 새로고침</button>
            <button class="button" onclick="window.open('/health.php')">💊 헬스체크</button>
        </div>
        
        <div style="margin-top: 20px; text-align: center; color: #7f8c8d;">
            <p>Week2 통합 실습 - EC2 + Auto Scaling + ALB + CloudFront</p>
        </div>
    </div>
</body>
</html>
EOF

# 헬스체크 페이지 생성
cat > /var/www/html/health.php << 'EOF'
<?php
header('Content-Type: application/json');

$health = array(
    'status' => 'healthy',
    'timestamp' => date('c'),
    'server_id' => gethostname(),
    'uptime' => shell_exec('uptime'),
    'memory' => array(
        'total' => round(memory_get_limit() / 1024 / 1024) . 'MB',
        'used' => round(memory_get_usage() / 1024 / 1024) . 'MB'
    )
);

echo json_encode($health, JSON_PRETTY_PRINT);
?>
EOF

# 권한 설정
chown -R apache:apache /var/www/html
chmod -R 755 /var/www/html
```

### Auto Scaling Group 구성
```
Auto Scaling Group 설정:
- 이름: university-asg
- 시작 템플릿: university-web-template
- VPC: university-vpc
- 서브넷: private-subnet-1, private-subnet-2
- 로드 밸런서: 나중에 연결

용량 설정:
- 최소: 2 (기본 가용성)
- 원하는: 2 (평상시)
- 최대: 10 (수강신청 시 확장)

스케일링 정책:
- 정책 이름: scale-up-policy
- 지표: CPU 사용률
- 대상 값: 70%
- 스케일 아웃: CPU > 70% 시 인스턴스 추가
- 스케일 인: CPU < 50% 시 인스턴스 제거
```

---

## ⚖️ 3단계: 로드 밸런서 구성 (25분)

### Application Load Balancer 생성

#### ALB 기본 설정
```
ALB 구성:
- 이름: university-alb
- 스키마: Internet-facing
- IP 주소 유형: IPv4
- VPC: university-vpc
- 서브넷: public-subnet-1, public-subnet-2
- 보안 그룹: alb-sg

리스너 설정:
리스너 1 (HTTP → HTTPS 리디렉션):
- 프로토콜: HTTP
- 포트: 80
- 작업: HTTPS로 리디렉션 (301)

리스너 2 (HTTPS):
- 프로토콜: HTTPS  
- 포트: 443
- SSL 인증서: ACM에서 발급받은 인증서
- 작업: 대상 그룹으로 전달
```

#### 대상 그룹 생성 및 연결
```
대상 그룹 설정:
- 이름: university-targets
- 프로토콜: HTTP
- 포트: 80
- VPC: university-vpc
- 헬스체크 경로: /health.php
- 헬스체크 간격: 30초
- 정상 임계값: 2
- 비정상 임계값: 2

Auto Scaling Group 연결:
1. Auto Scaling Group 편집
2. 로드 밸런싱 섹션에서 ALB 대상 그룹 선택
3. 헬스체크 유형: ELB로 변경
4. 헬스체크 유예 기간: 300초
```

### SSL 인증서 설정 (선택사항)
```
Certificate Manager에서 인증서 발급:
1. ACM 콘솔 접속
2. "인증서 요청" 클릭
3. 도메인 이름 입력: *.university-demo.com
4. 검증 방법: DNS 검증
5. Route 53에서 CNAME 레코드 추가
6. 인증서 발급 완료 후 ALB에 연결
```

---

## 🌐 4단계: CloudFront 배포 구성 (20분)

### CloudFront 배포 생성

#### 오리진 설정
```
CloudFront 배포 구성:
- 오리진 도메인: university-alb-xxx.ap-northeast-2.elb.amazonaws.com
- 프로토콜: HTTPS only
- 오리진 경로: 비워둠

캐시 동작:
- 뷰어 프로토콜 정책: Redirect HTTP to HTTPS
- 허용된 HTTP 메서드: GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE
- 캐시 정책: CachingDisabled (동적 콘텐츠이므로)
- 오리진 요청 정책: CORS-S3Origin

배포 설정:
- 가격 클래스: Use all edge locations
- 기본 루트 객체: index.php
- 설명: University Course Registration System
```

#### 캐시 최적화 설정
```
추가 캐시 동작 (정적 파일용):
경로 패턴: *.css, *.js, *.png, *.jpg, *.gif
- 캐시 정책: CachingOptimized
- TTL: 24시간
- 압축: 활성화

동적 콘텐츠:
경로 패턴: *.php, /api/*
- 캐시 정책: CachingDisabled
- TTL: 0초 (캐시 안 함)
```

---

## 🧪 5단계: 부하 테스트 및 성능 검증 (25분)

### 부하 테스트 준비

#### Apache Bench 설치 및 설정
```bash
# Amazon Linux에서 Apache Bench 설치
sudo yum install -y httpd-tools

# 또는 Ubuntu에서
sudo apt-get install -y apache2-utils

# 기본 연결 테스트
curl -I https://d1234567890abc.cloudfront.net

# 응답 시간 측정
curl -w "@curl-format.txt" -o /dev/null -s https://d1234567890abc.cloudfront.net
```

#### curl 포맷 파일 생성
```bash
# curl-format.txt 파일 생성
cat > curl-format.txt << 'EOF'
     time_namelookup:  %{time_namelookup}\n
        time_connect:  %{time_connect}\n
     time_appconnect:  %{time_appconnect}\n
    time_pretransfer:  %{time_pretransfer}\n
       time_redirect:  %{time_redirect}\n
  time_starttransfer:  %{time_starttransfer}\n
                     ----------\n
          time_total:  %{time_total}\n
EOF
```

### 단계별 부하 테스트

#### 1단계: 기본 성능 테스트
```bash
# 단일 요청 성능 테스트
ab -n 100 -c 1 https://d1234567890abc.cloudfront.net/

# 결과 분석:
# - Time per request: 평균 응답 시간
# - Requests per second: 초당 처리 요청 수
# - Transfer rate: 데이터 전송률

# 목표:
# - 평균 응답 시간: 2초 이내
# - 성공률: 100%
```

#### 2단계: 동시 접속 테스트
```bash
# 동시 접속자 10명 시뮬레이션
ab -n 1000 -c 10 https://d1234567890abc.cloudfront.net/

# 동시 접속자 50명 시뮬레이션  
ab -n 5000 -c 50 https://d1234567890abc.cloudfront.net/

# 동시 접속자 100명 시뮬레이션
ab -n 10000 -c 100 https://d1234567890abc.cloudfront.net/

# 각 단계별 결과 기록:
# - 응답 시간 변화
# - 오류율 확인
# - Auto Scaling 동작 확인
```

#### 3단계: 스트레스 테스트
```bash
# 수강신청 시작 상황 시뮬레이션 (동시 접속자 500명)
ab -n 50000 -c 500 -t 300 https://d1234567890abc.cloudfront.net/

# 모니터링 포인트:
# 1. CloudWatch에서 EC2 CPU 사용률 확인
# 2. Auto Scaling 활동 로그 확인
# 3. ALB 대상 그룹 헬스 상태 확인
# 4. CloudFront 캐시 히트율 확인
```

### 성능 모니터링 및 분석

#### CloudWatch 대시보드 생성
```
대시보드 구성 요소:

EC2 지표:
- CPU 사용률 (평균, 최대)
- 네트워크 입/출력
- 인스턴스 수 (Auto Scaling)

ALB 지표:
- 요청 수 (RequestCount)
- 응답 시간 (TargetResponseTime)
- 오류율 (HTTPCode_Target_4XX_Count)
- 정상 대상 수 (HealthyHostCount)

CloudFront 지표:
- 요청 수 (Requests)
- 캐시 히트율 (CacheHitRate)
- 오리진 지연 시간 (OriginLatency)
- 오류율 (4xxErrorRate, 5xxErrorRate)
```

#### 성능 최적화 확인
```
최적화 효과 측정:

1. CloudFront 효과:
   - 첫 번째 요청: 느림 (캐시 미스)
   - 두 번째 요청: 빠름 (캐시 히트)
   - 글로벌 접속 시 지연 시간 감소

2. Auto Scaling 효과:
   - CPU 70% 초과 시 인스턴스 추가
   - 부하 분산으로 응답 시간 안정화
   - 부하 감소 시 자동 축소

3. ALB 효과:
   - 여러 인스턴스로 부하 분산
   - 헬스체크로 장애 인스턴스 자동 격리
   - HTTPS 리디렉션으로 보안 강화
```

---

## 📊 6단계: 결과 분석 및 최적화 (15분)

### 성능 테스트 결과 분석

#### 예상 결과
```
기본 성능 (동시 접속자 10명):
✅ 평균 응답 시간: 0.5초
✅ 초당 처리 요청: 20 RPS
✅ 성공률: 100%
✅ CPU 사용률: 30%

중간 부하 (동시 접속자 100명):
✅ 평균 응답 시간: 1.2초
✅ 초당 처리 요청: 80 RPS  
✅ 성공률: 100%
✅ CPU 사용률: 65%

높은 부하 (동시 접속자 500명):
⚠️ 평균 응답 시간: 2.5초
⚠️ 초당 처리 요청: 200 RPS
⚠️ 성공률: 98%
✅ CPU 사용률: 85% (Auto Scaling 동작)
✅ 인스턴스 수: 2개 → 6개 자동 증가
```

### 최적화 제안
```
성능 개선 방안:

1. 인스턴스 유형 업그레이드:
   - t3.micro → t3.small
   - 더 많은 CPU와 메모리로 성능 향상

2. 데이터베이스 최적화:
   - 읽기 복제본 추가
   - 연결 풀링 구현
   - 쿼리 최적화

3. 캐싱 전략 개선:
   - ElastiCache Redis 추가
   - 세션 데이터 캐싱
   - 데이터베이스 쿼리 결과 캐싱

4. CloudFront 최적화:
   - 정적 파일 분리 (S3 + CloudFront)
   - 압축 활성화
   - 적절한 TTL 설정
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 통합 아키텍처 설계 개념

#### 3-Tier 아키텍처 (필수 암기)
```
Presentation Tier:
✅ CloudFront (CDN)
✅ S3 (정적 웹사이트 호스팅)
✅ Route 53 (DNS)

Application Tier:
✅ ALB (로드 밸런서)
✅ Auto Scaling Group
✅ EC2 인스턴스

Data Tier:
✅ RDS (관계형 데이터베이스)
✅ ElastiCache (캐싱)
✅ S3 (파일 스토리지)
```

#### 고가용성 설계 원칙 (시험 출제)
```
다중 AZ 배포:
✅ ALB: 여러 AZ에 분산
✅ Auto Scaling: 여러 AZ에 인스턴스 배치
✅ RDS: Multi-AZ 구성

장애 복구:
✅ 헬스체크: 자동 장애 감지
✅ Auto Scaling: 장애 인스턴스 교체
✅ RDS: 자동 장애 조치
```

#### 확장성 설계 (시험 빈출)
```
수평적 확장:
✅ Auto Scaling: 인스턴스 수 자동 조정
✅ ALB: 트래픽 자동 분산
✅ CloudFront: 글로벌 확장

수직적 확장:
✅ 인스턴스 유형 업그레이드
✅ RDS 인스턴스 클래스 변경
✅ EBS 볼륨 크기 증가
```

---

## 📝 핵심 정리

### 통합 아키텍처의 이점
1. **고가용성**: 다중 AZ, Auto Scaling, 헬스체크
2. **확장성**: 트래픽 증가 시 자동 확장
3. **성능**: CloudFront 캐싱, ALB 분산
4. **보안**: HTTPS, 보안 그룹, 프라이빗 서브넷
5. **비용 효율성**: 필요한 만큼만 리소스 사용

### 실무 적용 포인트
- **모니터링**: CloudWatch로 지속적 관찰
- **알람**: 임계값 초과 시 자동 알림
- **백업**: RDS 자동 백업, 스냅샷
- **보안**: 정기적인 보안 그룹 검토
- **비용 관리**: 불필요한 리소스 정리

### 문제 해결 방법
- **성능 저하**: CPU, 메모리 사용률 확인
- **접속 불가**: 보안 그룹, 라우팅 테이블 확인
- **Auto Scaling 미동작**: CloudWatch 지표, 정책 확인
- **헬스체크 실패**: 대상 그룹 설정, 애플리케이션 상태 확인

---

## 📊 학습 성과 측정

### 실습 완료 체크리스트
- [ ] VPC 및 서브넷 구성 완료
- [ ] EC2 Auto Scaling Group 생성 및 동작 확인
- [ ] ALB 생성 및 대상 그룹 연결 완료
- [ ] CloudFront 배포 생성 및 캐싱 확인
- [ ] 부하 테스트 실행 및 결과 분석
- [ ] 성능 모니터링 대시보드 구성
- [ ] 전체 시스템 통합 테스트 완료

### 성능 목표 달성도
- [ ] 평균 응답 시간 2초 이내 달성
- [ ] Auto Scaling 정상 동작 확인
- [ ] CloudFront 캐시 히트율 80% 이상
- [ ] 시스템 가용성 99.9% 이상
- [ ] 부하 테스트 성공률 95% 이상

---

## 🏠 과제 및 추가 개선사항

### 추가 개선 과제
1. **데이터베이스 최적화**:
   - RDS 읽기 복제본 추가
   - ElastiCache Redis 캐싱 구현

2. **보안 강화**:
   - WAF 추가로 웹 공격 방어
   - VPC Flow Logs 활성화

3. **모니터링 고도화**:
   - X-Ray 분산 추적 구현
   - 커스텀 CloudWatch 지표 생성

4. **CI/CD 파이프라인**:
   - CodePipeline으로 자동 배포
   - Blue/Green 배포 구현

---

> 💡 **실습의 핵심**: 이번 실습을 통해 AWS의 핵심 서비스들이 어떻게 유기적으로 연결되어 확장 가능하고 안정적인 시스템을 만드는지 경험했습니다. 실제 운영 환경에서도 이와 같은 패턴을 활용할 수 있습니다!

> 🎯 **SAA 시험 연결**: 이번 실습에서 구현한 아키텍처는 SAA 시험에서 자주 출제되는 "고가용성 + 확장성 + 성능 최적화"를 모두 포함한 완전한 솔루션입니다. 각 구성 요소의 역할과 연결 방식을 명확히 이해하세요!
# Day 2-4: RDS 비용 최적화

## 🎯 학습 목표
- RDS 인스턴스 유형별 비용 대비 성능 분석 완전 이해
- 읽기 복제본과 캐싱 전략을 통한 비용 최적화 방법 습득
- RDS 예약 인스턴스와 Aurora Serverless 비용 효율성 분석
- 실제 워크로드에 맞는 RDS 아키텍처 최적화 전략 수립

## 📚 RDS 비용 구조 분석

### 1. RDS 비용 구성 요소
> **비유**: 호텔 요금 - 객실료(인스턴스) + 부대시설(스토리지, 백업) + 서비스(데이터 전송)

<svg viewBox="0 0 900 500" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="900" height="500" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="450" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">RDS 비용 구성 요소 및 최적화 포인트</text>
  
  <!-- 인스턴스 비용 -->
  <rect x="50" y="70" width="180" height="120" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="10"/>
  <text x="140" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="white">인스턴스 비용</text>
  <text x="140" y="115" text-anchor="middle" font-size="11" fill="white">• 인스턴스 유형</text>
  <text x="140" y="130" text-anchor="middle" font-size="11" fill="white">• 온디맨드 vs 예약</text>
  <text x="140" y="145" text-anchor="middle" font-size="11" fill="white">• Multi-AZ 배포</text>
  <text x="140" y="160" text-anchor="middle" font-size="11" fill="white">• 엔진 유형</text>
  <text x="140" y="175" text-anchor="middle" font-size="10" fill="#e8f4fd">최대 72% 절약 가능</text>
  
  <!-- 스토리지 비용 -->
  <rect x="260" y="70" width="180" height="120" fill="#27ae60" stroke="#229954" stroke-width="2" rx="10"/>
  <text x="350" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="white">스토리지 비용</text>
  <text x="350" y="115" text-anchor="middle" font-size="11" fill="white">• gp2 vs gp3</text>
  <text x="350" y="130" text-anchor="middle" font-size="11" fill="white">• Provisioned IOPS</text>
  <text x="350" y="145" text-anchor="middle" font-size="11" fill="white">• 스토리지 크기</text>
  <text x="350" y="160" text-anchor="middle" font-size="11" fill="white">• 자동 확장</text>
  <text x="350" y="175" text-anchor="middle" font-size="10" fill="#d5f4e6">20% 절약 가능</text>
  
  <!-- 백업 비용 -->
  <rect x="470" y="70" width="180" height="120" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="10"/>
  <text x="560" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="white">백업 비용</text>
  <text x="560" y="115" text-anchor="middle" font-size="11" fill="white">• 자동 백업</text>
  <text x="560" y="130" text-anchor="middle" font-size="11" fill="white">• 백업 보존 기간</text>
  <text x="560" y="145" text-anchor="middle" font-size="11" fill="white">• 스냅샷</text>
  <text x="560" y="160" text-anchor="middle" font-size="11" fill="white">• 크로스 리전 복제</text>
  <text x="560" y="175" text-anchor="middle" font-size="10" fill="#fef9e7">30% 절약 가능</text>
  
  <!-- 데이터 전송 비용 -->
  <rect x="680" y="70" width="180" height="120" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="10"/>
  <text x="770" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="white">데이터 전송</text>
  <text x="770" y="115" text-anchor="middle" font-size="11" fill="white">• 아웃바운드 전송</text>
  <text x="770" y="130" text-anchor="middle" font-size="11" fill="white">• 크로스 AZ 전송</text>
  <text x="770" y="145" text-anchor="middle" font-size="11" fill="white">• 읽기 복제본</text>
  <text x="770" y="160" text-anchor="middle" font-size="11" fill="white">• VPC 엔드포인트</text>
  <text x="770" y="175" text-anchor="middle" font-size="10" fill="#fadbd8">50% 절약 가능</text>
  
  <!-- 최적화 전략 섹션 -->
  <rect x="50" y="220" width="810" height="200" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="2" rx="10"/>
  <text x="455" y="245" text-anchor="middle" font-size="16" font-weight="bold" fill="#2c3e50">비용 최적화 전략</text>
  
  <!-- 단기 최적화 -->
  <rect x="70" y="260" width="240" height="140" fill="#e8f5e8" stroke="#27ae60" stroke-width="1" rx="5"/>
  <text x="190" y="280" text-anchor="middle" font-size="13" font-weight="bold" fill="#27ae60">단기 최적화 (1-3개월)</text>
  <text x="80" y="300" font-size="11" fill="#27ae60">• 인스턴스 사이징 최적화</text>
  <text x="80" y="315" font-size="11" fill="#27ae60">• gp2 → gp3 마이그레이션</text>
  <text x="80" y="330" font-size="11" fill="#27ae60">• 백업 보존 기간 조정</text>
  <text x="80" y="345" font-size="11" fill="#27ae60">• 사용하지 않는 인스턴스 정리</text>
  <text x="80" y="360" font-size="11" fill="#27ae60">• 읽기 복제본 최적화</text>
  <text x="80" y="375" font-size="11" fill="#27ae60">• 모니터링 강화</text>
  <text x="190" y="390" text-anchor="middle" font-size="10" font-weight="bold" fill="#27ae60">예상 절약: 20-30%</text>
  
  <!-- 중기 최적화 -->
  <rect x="330" y="260" width="240" height="140" fill="#fff3e0" stroke="#f39c12" stroke-width="1" rx="5"/>
  <text x="450" y="280" text-anchor="middle" font-size="13" font-weight="bold" fill="#f39c12">중기 최적화 (3-6개월)</text>
  <text x="340" y="300" font-size="11" fill="#f39c12">• 예약 인스턴스 구매</text>
  <text x="340" y="315" font-size="11" fill="#f39c12">• Aurora Serverless 도입</text>
  <text x="340" y="330" font-size="11" fill="#f39c12">• 읽기 복제본 전략 수립</text>
  <text x="340" y="345" font-size="11" fill="#f39c12">• 캐싱 레이어 구축</text>
  <text x="340" y="360" font-size="11" fill="#f39c12">• 데이터 아카이빙</text>
  <text x="340" y="375" font-size="11" fill="#f39c12">• 성능 튜닝</text>
  <text x="450" y="390" text-anchor="middle" font-size="10" font-weight="bold" fill="#f39c12">예상 절약: 40-50%</text>
  
  <!-- 장기 최적화 -->
  <rect x="590" y="260" width="240" height="140" fill="#e3f2fd" stroke="#3498db" stroke-width="1" rx="5"/>
  <text x="710" y="280" text-anchor="middle" font-size="13" font-weight="bold" fill="#3498db">장기 최적화 (6개월+)</text>
  <text x="600" y="300" font-size="11" fill="#3498db">• 아키텍처 재설계</text>
  <text x="600" y="315" font-size="11" fill="#3498db">• 마이크로서비스 분리</text>
  <text x="600" y="330" font-size="11" fill="#3498db">• NoSQL 마이그레이션</text>
  <text x="600" y="345" font-size="11" fill="#3498db">• 멀티 리전 최적화</text>
  <text x="600" y="360" font-size="11" fill="#3498db">• 자동화 구축</text>
  <text x="600" y="375" font-size="11" fill="#3498db">• 예측 분석 도입</text>
  <text x="710" y="390" text-anchor="middle" font-size="10" font-weight="bold" fill="#3498db">예상 절약: 60-70%</text>
  
  <!-- 총 절약 효과 -->
  <text x="455" y="450" text-anchor="middle" font-size="16" font-weight="bold" fill="#e74c3c">체계적 최적화로 최대 70% 비용 절감 달성 가능</text>
  <text x="455" y="470" text-anchor="middle" font-size="12" fill="#7f8c8d">단계별 접근으로 안정성 보장하면서 비용 효율성 극대화</text>
</svg>

### 2. RDS 인스턴스 유형별 비용 분석

#### 범용 인스턴스 (General Purpose)
```
db.t4g 시리즈 (ARM 기반 버스터블 - 최신):
- db.t4g.micro: $0.013/시간 (스타트업 개발/테스트) - t3 대비 24% 저렴
- db.t4g.small: $0.026/시간 (소규모 애플리케이션) - t3 대비 24% 저렴
- db.t4g.medium: $0.052/시간 (중소규모 웹사이트) - t3 대비 24% 저렴
- db.t4g.large: $0.104/시간 (중간 규모 애플리케이션) - t3 대비 24% 저렴

db.m7g 시리즈 (ARM 기반 균형 - 최신):
- db.m7g.large: $0.161/시간 (프로덕션 워크로드) - m5 대비 16% 저렴
- db.m7g.xlarge: $0.322/시간 (고성능 애플리케이션) - m5 대비 16% 저렴
- db.m7g.2xlarge: $0.644/시간 (대규모 애플리케이션) - m5 대비 16% 저렴

db.m6i 시리즈 (Intel 기반 최신):
- db.m6i.large: $0.192/시간 (Intel 호환성 필요 시)
- db.m6i.xlarge: $0.384/시간 (레거시 애플리케이션)
```

#### 메모리 최적화 인스턴스
```
db.r7g 시리즈 (ARM 기반 메모리 최적화 - 최신):
- db.r7g.large: $0.201/시간 (인메모리 캐싱) - r5 대비 16% 저렴
- db.r7g.xlarge: $0.403/시간 (대용량 데이터셋) - r5 대비 16% 저렴
- db.r7g.2xlarge: $0.806/시간 (고성능 분석) - r5 대비 16% 저렴

db.r6g 시리즈 (ARM 기반):
- db.r6g.large: $0.226/시간 (메모리 집약적 워크로드)
- db.r6g.xlarge: $0.452/시간 (대규모 캐싱)

적합한 사용 사례:
- 대용량 데이터베이스 (최대 40% 성능 향상)
- 실시간 분석 (ARM 최적화로 비용 절감)
- 인메모리 처리 (Graviton3 프로세서 활용)
```

## 🏗️ AWS 콘솔에서 RDS 비용 최적화 실습

### 실습 1: RDS 인스턴스 성능 분석

#### 1단계: Performance Insights 활성화
```
1. RDS 콘솔 → Databases → 분석할 인스턴스 선택
2. "Modify" 클릭
3. Monitoring 섹션:
   - Enable Performance Insights: ☑
   - Retention period: 7 days (무료) 또는 장기간 (유료)
   - Master key: [default] aws/rds

4. "Continue" → "Modify DB instance" 클릭
5. Apply immediately: ☑ (즉시 적용)
```

#### 2단계: CloudWatch 메트릭 분석
```
1. CloudWatch 콘솔 → Metrics → RDS
2. 주요 메트릭 확인:
   - CPUUtilization: CPU 사용률
   - DatabaseConnections: 연결 수
   - ReadIOPS/WriteIOPS: 읽기/쓰기 IOPS
   - ReadLatency/WriteLatency: 지연시간
   - FreeableMemory: 사용 가능한 메모리

3. 대시보드 생성:
   - "Create Dashboard" 클릭
   - RDS 성능 메트릭 위젯 추가
   - 시간 범위: 지난 30일
```

### 실습 2: 읽기 복제본 최적화

<svg viewBox="0 0 800 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="400" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">RDS 읽기 복제본 최적화 아키텍처</text>
  
  <!-- 마스터 DB -->
  <rect x="50" y="80" width="150" height="100" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="10"/>
  <text x="125" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">Master DB</text>
  <text x="125" y="130" text-anchor="middle" font-size="11" fill="white">쓰기 전용</text>
  <text x="125" y="145" text-anchor="middle" font-size="11" fill="white">db.m5.large</text>
  <text x="125" y="160" text-anchor="middle" font-size="11" fill="white">$0.192/시간</text>
  
  <!-- 읽기 복제본들 -->
  <!-- 복제본 1 -->
  <rect x="280" y="60" width="120" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="8"/>
  <text x="340" y="85" text-anchor="middle" font-size="12" font-weight="bold" fill="white">Read Replica 1</text>
  <text x="340" y="100" text-anchor="middle" font-size="10" fill="white">읽기 전용</text>
  <text x="340" y="115" text-anchor="middle" font-size="10" fill="white">db.t3.medium</text>
  <text x="340" y="130" text-anchor="middle" font-size="10" fill="white">$0.068/시간</text>
  
  <!-- 복제본 2 -->
  <rect x="280" y="160" width="120" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="8"/>
  <text x="340" y="185" text-anchor="middle" font-size="12" font-weight="bold" fill="white">Read Replica 2</text>
  <text x="340" y="200" text-anchor="middle" font-size="10" fill="white">분석 전용</text>
  <text x="340" y="215" text-anchor="middle" font-size="10" fill="white">db.r5.large</text>
  <text x="340" y="230" text-anchor="middle" font-size="10" fill="white">$0.240/시간</text>
  
  <!-- 복제본 3 -->
  <rect x="280" y="260" width="120" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="8"/>
  <text x="340" y="285" text-anchor="middle" font-size="12" font-weight="bold" fill="white">Read Replica 3</text>
  <text x="340" y="300" text-anchor="middle" font-size="10" fill="white">크로스 리전</text>
  <text x="340" y="315" text-anchor="middle" font-size="10" fill="white">db.t3.small</text>
  <text x="340" y="330" text-anchor="middle" font-size="10" fill="white">$0.034/시간</text>
  
  <!-- 애플리케이션들 -->
  <!-- 웹 앱 -->
  <rect x="480" y="60" width="100" height="60" fill="#27ae60" stroke="#229954" stroke-width="2" rx="8"/>
  <text x="530" y="85" text-anchor="middle" font-size="11" font-weight="bold" fill="white">Web App</text>
  <text x="530" y="105" text-anchor="middle" font-size="10" fill="white">일반 조회</text>
  
  <!-- 분석 도구 -->
  <rect x="480" y="160" width="100" height="60" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="8"/>
  <text x="530" y="185" text-anchor="middle" font-size="11" font-weight="bold" fill="white">Analytics</text>
  <text x="530" y="205" text-anchor="middle" font-size="10" fill="white">복잡한 쿼리</text>
  
  <!-- 백업/DR -->
  <rect x="480" y="260" width="100" height="60" fill="#9b59b6" stroke="#8e44ad" stroke-width="2" rx="8"/>
  <text x="530" y="285" text-anchor="middle" font-size="11" font-weight="bold" fill="white">Backup/DR</text>
  <text x="530" y="305" text-anchor="middle" font-size="10" fill="white">재해 복구</text>
  
  <!-- 연결선 -->
  <defs>
    <marker id="dbArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#34495e"/>
    </marker>
  </defs>
  
  <!-- 마스터 → 복제본 -->
  <line x1="200" y1="100" x2="280" y2="100" stroke="#e74c3c" stroke-width="2" marker-end="url(#dbArrow)"/>
  <line x1="200" y1="130" x2="280" y2="200" stroke="#e74c3c" stroke-width="2" marker-end="url(#dbArrow)"/>
  <line x1="200" y1="160" x2="280" y2="300" stroke="#e74c3c" stroke-width="2" marker-end="url(#dbArrow)"/>
  
  <!-- 복제본 → 애플리케이션 -->
  <line x1="400" y1="100" x2="480" y2="90" stroke="#3498db" stroke-width="2" marker-end="url(#dbArrow)"/>
  <line x1="400" y1="200" x2="480" y2="190" stroke="#3498db" stroke-width="2" marker-end="url(#dbArrow)"/>
  <line x1="400" y1="300" x2="480" y2="290" stroke="#3498db" stroke-width="2" marker-end="url(#dbArrow)"/>
  
  <!-- 비용 최적화 효과 -->
  <rect x="620" y="80" width="150" height="200" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="1" rx="8"/>
  <text x="695" y="105" text-anchor="middle" font-size="13" font-weight="bold" fill="#2c3e50">비용 최적화 효과</text>
  
  <text x="630" y="130" font-size="11" fill="#27ae60">✓ 마스터 부하 50% 감소</text>
  <text x="630" y="150" font-size="11" fill="#27ae60">✓ 워크로드별 인스턴스 최적화</text>
  <text x="630" y="170" font-size="11" fill="#27ae60">✓ 크로스 리전 DR 구축</text>
  <text x="630" y="190" font-size="11" fill="#27ae60">✓ 분석 워크로드 분리</text>
  
  <text x="695" y="220" text-anchor="middle" font-size="12" font-weight="bold" fill="#e74c3c">총 비용:</text>
  <text x="695" y="240" text-anchor="middle" font-size="11" fill="#e74c3c">기존: $4,608/월</text>
  <text x="695" y="255" text-anchor="middle" font-size="11" fill="#27ae60">최적화: $3,110/월</text>
  <text x="695" y="270" text-anchor="middle" font-size="11" font-weight="bold" fill="#27ae60">32% 절약</text>
</svg>

#### 읽기 복제본 생성 및 최적화
```
1. RDS 콘솔 → Databases → 마스터 인스턴스 선택
2. Actions → Create read replica
3. 읽기 복제본 설정:
   - DB instance identifier: "myapp-read-replica-1"
   - DB instance class: db.t3.medium (마스터보다 작은 인스턴스)
   - Multi-AZ deployment: No (비용 절감)
   - Storage type: gp3 (비용 효율적)

4. Network & Security:
   - VPC: 마스터와 동일
   - Subnet group: 마스터와 동일
   - Public access: No

5. Additional configuration:
   - Backup retention period: 0 (복제본은 백업 불필요)
   - Monitoring: Performance Insights 활성화

6. "Create read replica" 클릭
```

### 실습 3: Aurora Serverless 비용 분석

#### Aurora Serverless v2 설정
```
1. RDS 콘솔 → Create database
2. Engine options:
   - Engine type: Amazon Aurora
   - Edition: Aurora MySQL-Compatible
   - Version: Aurora MySQL 5.7.mysql_aurora.2.10.1

3. Templates: Production
4. Settings:
   - DB cluster identifier: "aurora-serverless-cluster"
   - Master username: admin
   - Master password: [강력한 비밀번호]

5. DB instance class:
   - Serverless v2: ☑
   - Minimum ACUs: 0.5 (최소 비용)
   - Maximum ACUs: 16 (필요에 따라 조정)

6. Storage:
   - Storage type: Aurora (자동 확장)
   - Storage encryption: ☑

7. "Create database" 클릭
```

## 📊 실제 기업 사례 기반 RDS 최적화

### 사례 1: 전자상거래 플랫폼 (Shopify 유사)
```
현황:
- 마스터 DB: db.m5.2xlarge (MySQL) - $768/시간
- 읽기 복제본 3개: 각각 db.m5.xlarge - $384/시간
- 월 RDS 비용: $8,300
- 성능 이슈: 피크 시간 CPU 90% 사용률

최적화 전략:
1. 마스터 DB: db.m5.2xlarge → db.r5.xlarge (메모리 최적화)
2. 읽기 복제본: 워크로드별 인스턴스 타입 차별화
   - 웹 조회용: db.t3.large
   - 분석용: db.r5.large  
   - DR용: db.t3.medium
3. Aurora MySQL로 마이그레이션
4. 캐싱 레이어 추가 (ElastiCache)

최적화 결과:
- 마스터 DB 비용: $768 → $480/시간 (38% 절감)
- 읽기 복제본 비용: $1,152 → $680/시간 (41% 절감)
- 캐싱으로 DB 부하 60% 감소
- 총 월 비용: $8,300 → $4,200 (49% 절감)
- 성능 향상: 응답시간 40% 개선
```

### 사례 2: SaaS 스타트업 (Slack 초기 유사)
```
현황:
- 단일 DB: db.m5.large (PostgreSQL) - $192/시간
- 월 RDS 비용: $1,400
- 사용 패턴: 업무시간 집중, 야간/주말 저사용률

최적화 전략:
1. Aurora Serverless v2로 마이그레이션
2. ACU 설정: 최소 1, 최대 8
3. 읽기 복제본 1개 추가 (분석용)
4. 백업 보존 기간: 35일 → 7일

최적화 결과:
- 기본 DB 비용: $1,400 → $850/월 (39% 절감)
- 자동 스케일링으로 성능 보장
- 관리 오버헤드 90% 감소
- 개발 생산성 향상
- 총 절약: $550/월 (연간 $6,600)
```

## 🔄 다른 AWS 서비스와의 연계 최적화

### 1. ElastiCache + RDS 연계 최적화

<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="500" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">ElastiCache + RDS 연계 비용 최적화 아키텍처</text>
  
  <!-- 애플리케이션 -->
  <rect x="50" y="80" width="120" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="10"/>
  <text x="110" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">Application</text>
  <text x="110" y="130" text-anchor="middle" font-size="11" fill="white">웹/모바일 앱</text>
  <text x="110" y="145" text-anchor="middle" font-size="11" fill="white">API 서버</text>
  
  <!-- ElastiCache -->
  <rect x="220" y="80" width="150" height="80" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="10"/>
  <text x="295" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="white">ElastiCache</text>
  <text x="295" y="125" text-anchor="middle" font-size="11" fill="white">Redis Cluster</text>
  <text x="295" y="140" text-anchor="middle" font-size="11" fill="white">cache.r6g.large</text>
  <text x="295" y="155" text-anchor="middle" font-size="11" fill="white">$0.226/시간</text>
  
  <!-- RDS 마스터 -->
  <rect x="420" y="80" width="150" height="80" fill="#27ae60" stroke="#229954" stroke-width="2" rx="10"/>
  <text x="495" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="white">RDS Master</text>
  <text x="495" y="125" text-anchor="middle" font-size="11" fill="white">MySQL 8.0</text>
  <text x="495" y="140" text-anchor="middle" font-size="11" fill="white">db.m5.large</text>
  <text x="495" y="155" text-anchor="middle" font-size="11" fill="white">$0.192/시간</text>
  
  <!-- RDS 읽기 복제본 -->
  <rect x="620" y="80" width="130" height="80" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="10"/>
  <text x="685" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="white">Read Replica</text>
  <text x="685" y="125" text-anchor="middle" font-size="11" fill="white">분석 전용</text>
  <text x="685" y="140" text-anchor="middle" font-size="11" fill="white">db.t3.medium</text>
  <text x="685" y="155" text-anchor="middle" font-size="11" fill="white">$0.068/시간</text>
  
  <!-- 데이터 흐름 -->
  <defs>
    <marker id="flowArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#34495e"/>
    </marker>
  </defs>
  
  <!-- 애플리케이션 → 캐시 -->
  <line x1="170" y1="120" x2="220" y2="120" stroke="#3498db" stroke-width="3" marker-end="url(#flowArrow)"/>
  <text x="195" y="110" text-anchor="middle" font-size="10" fill="#3498db">1. 캐시 확인</text>
  
  <!-- 캐시 → RDS (캐시 미스) -->
  <line x1="370" y1="120" x2="420" y2="120" stroke="#e74c3c" stroke-width="3" marker-end="url(#flowArrow)"/>
  <text x="395" y="110" text-anchor="middle" font-size="10" fill="#e74c3c">2. 캐시 미스</text>
  
  <!-- RDS → 읽기 복제본 -->
  <line x1="570" y1="120" x2="620" y2="120" stroke="#27ae60" stroke-width="3" marker-end="url(#flowArrow)"/>
  <text x="595" y="110" text-anchor="middle" font-size="10" fill="#27ae60">3. 복제</text>
  
  <!-- 성능 및 비용 메트릭 -->
  <rect x="50" y="200" width="700" height="250" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="2" rx="10"/>
  <text x="400" y="225" text-anchor="middle" font-size="16" font-weight="bold" fill="#2c3e50">캐싱 연계 최적화 효과</text>
  
  <!-- Before/After 비교 -->
  <rect x="80" y="250" width="300" height="180" fill="#ffebee" stroke="#f44336" stroke-width="1" rx="5"/>
  <text x="230" y="270" text-anchor="middle" font-size="14" font-weight="bold" fill="#f44336">캐싱 적용 전</text>
  <text x="90" y="295" font-size="12" fill="#f44336">• RDS 인스턴스: db.m5.2xlarge</text>
  <text x="90" y="315" font-size="12" fill="#f44336">• 월 비용: $1,152</text>
  <text x="90" y="335" font-size="12" fill="#f44336">• 평균 응답시간: 200ms</text>
  <text x="90" y="355" font-size="12" fill="#f44336">• CPU 사용률: 85%</text>
  <text x="90" y="375" font-size="12" fill="#f44336">• 읽기 IOPS: 8,000</text>
  <text x="90" y="395" font-size="12" fill="#f44336">• 확장성: 제한적</text>
  <text x="90" y="415" font-size="12" fill="#f44336">• 가용성: 단일 장애점</text>
  
  <rect x="420" y="250" width="300" height="180" fill="#e8f5e8" stroke="#4caf50" stroke-width="1" rx="5"/>
  <text x="570" y="270" text-anchor="middle" font-size="14" font-weight="bold" fill="#4caf50">캐싱 적용 후</text>
  <text x="430" y="295" font-size="12" fill="#4caf50">• RDS: db.m5.large + 캐시</text>
  <text x="430" y="315" font-size="12" fill="#4caf50">• 월 비용: $650 (44% 절감)</text>
  <text x="430" y="335" font-size="12" fill="#4caf50">• 평균 응답시간: 50ms</text>
  <text x="430" y="355" font-size="12" fill="#4caf50">• CPU 사용률: 45%</text>
  <text x="430" y="375" font-size="12" fill="#4caf50">• 읽기 IOPS: 2,000</text>
  <text x="430" y="395" font-size="12" fill="#4caf50">• 확장성: 높음</text>
  <text x="430" y="415" font-size="12" fill="#4caf50">• 가용성: 다중 계층</text>
  
  <!-- 총 효과 -->
  <text x="400" y="470" text-anchor="middle" font-size="16" font-weight="bold" fill="#27ae60">캐싱 연계로 44% 비용 절감 + 4배 성능 향상</text>
</svg>

#### ElastiCache 설정 및 연계
```
1. ElastiCache 콘솔 → Redis clusters → Create
2. 클러스터 설정:
   - Name: "myapp-redis-cluster"
   - Engine version: 7.0
   - Port: 6379
   - Node type: cache.r6g.large
   - Number of replicas: 1 (고가용성)

3. Subnet group:
   - RDS와 동일한 VPC 내 배치
   - Private subnet 사용

4. Security:
   - Security groups: RDS와 통신 가능하도록 설정
   - Encryption in transit: ☑
   - Encryption at rest: ☑

5. Backup:
   - Backup retention period: 5 days
   - Backup window: 새벽 시간대

6. "Create" 클릭
```

### 2. Lambda를 통한 RDS 비용 최적화 자동화

#### 자동 인스턴스 스케줄링 Lambda 함수
```python
import boto3
import json
from datetime import datetime

def lambda_handler(event, context):
    """
    업무시간 외 RDS 인스턴스 자동 중지/시작
    """
    rds = boto3.client('rds')
    
    # 현재 시간 확인 (UTC)
    current_hour = datetime.utcnow().hour
    current_weekday = datetime.utcnow().weekday()  # 0=월요일, 6=일요일
    
    # 업무시간 정의 (월-금 09:00-18:00 UTC)
    is_business_hours = (
        current_weekday < 5 and  # 월-금
        9 <= current_hour < 18   # 09:00-18:00
    )
    
    try:
        # 개발/테스트 환경 인스턴스 조회
        response = rds.describe_db_instances()
        
        for db_instance in response['DBInstances']:
            db_identifier = db_instance['DBInstanceIdentifier']
            db_status = db_instance['DBInstanceStatus']
            
            # 태그 확인 (Environment=Development 또는 Test)
            tags_response = rds.list_tags_for_resource(
                ResourceName=db_instance['DBInstanceArn']
            )
            
            environment = None
            for tag in tags_response['TagList']:
                if tag['Key'] == 'Environment':
                    environment = tag['Value']
                    break
            
            # 개발/테스트 환경만 스케줄링 적용
            if environment in ['Development', 'Test']:
                if is_business_hours and db_status == 'stopped':
                    # 업무시간에 중지된 인스턴스 시작
                    rds.start_db_instance(DBInstanceIdentifier=db_identifier)
                    print(f"시작: {db_identifier}")
                    
                elif not is_business_hours and db_status == 'available':
                    # 업무시간 외 실행 중인 인스턴스 중지
                    rds.stop_db_instance(DBInstanceIdentifier=db_identifier)
                    print(f"중지: {db_identifier}")
        
        # CloudWatch 메트릭 전송
        cloudwatch = boto3.client('cloudwatch')
        cloudwatch.put_metric_data(
            Namespace='RDS/CostOptimization',
            MetricData=[
                {
                    'MetricName': 'ScheduledInstances',
                    'Value': len([db for db in response['DBInstances'] 
                                if any(tag['Key'] == 'Environment' and 
                                      tag['Value'] in ['Development', 'Test'] 
                                      for tag in rds.list_tags_for_resource(
                                          ResourceName=db['DBInstanceArn']
                                      )['TagList'])]),
                    'Unit': 'Count'
                }
            ]
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps('RDS 스케줄링 완료')
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }
```

## 🎯 SAA-C03 시험 대비 실전 문제

### 문제 1 (선다형)
**DataAnalytics**는 실시간 분석 플랫폼을 운영하며 다음과 같은 RDS 구성을 사용합니다:
- **마스터 DB**: db.r7g.2xlarge (PostgreSQL) - 24/7 운영
- **읽기 복제본 2개**: 각각 db.r7g.xlarge - 분석 쿼리 전용
- **사용 패턴**: 업무시간(09-18시) 집중, 야간/주말 저사용률
- **현재 월 비용**: $2,100
- **성능 요구사항**: 복잡한 분석 쿼리 지원, 메모리 집약적

비용을 최적화하면서 성능을 보장하는 가장 적절한 전략은?

A) 모든 인스턴스를 Aurora Serverless v2로 마이그레이션
B) 마스터는 예약 인스턴스, 읽기 복제본은 스팟 인스턴스 사용
C) 읽기 복제본을 Aurora Auto Scaling으로 구성
D) 마스터는 유지, 읽기 복제본 중 1개를 더 작은 인스턴스로 교체

### 문제 2 (복수 응답형)
**EcommercePlatform**은 온라인 쇼핑몰을 운영하며 다음 요구사항이 있습니다:
- **고가용성**: 99.99% 가용성 보장
- **읽기 성능**: 상품 조회 응답시간 100ms 이하
- **쓰기 성능**: 주문 처리 지연시간 최소화
- **비용 최적화**: 현재 RDS 비용 30% 절감 목표
- **확장성**: Black Friday 등 트래픽 급증 대응

최적의 아키텍처 구성을 선택하세요. (2개 선택)

A) RDS Multi-AZ + ElastiCache Redis 클러스터
B) Aurora MySQL + Aurora Auto Scaling
C) RDS 마스터 + 크로스 리전 읽기 복제본 3개
D) Aurora Serverless v2 + CloudFront 캐싱
E) RDS + DynamoDB 하이브리드 아키텍처

### 문제 3 (선다형)
**StartupSaaS**는 SaaS 애플리케이션을 개발 중이며 다음과 같은 상황입니다:
- **개발 단계**: MVP 개발 중, 사용자 수 예측 어려움
- **데이터베이스**: PostgreSQL 필요
- **사용 패턴**: 개발 중이라 불규칙적, 야간/주말 거의 사용 안 함
- **예산 제약**: 월 $200 이하로 DB 비용 제한
- **확장성**: 사용자 증가 시 자동 확장 필요

가장 적합한 RDS 구성은?

A) db.t3.micro 온디맨드 인스턴스
B) Aurora Serverless v2 (최소 0.5 ACU, 최대 4 ACU)
C) db.t3.small 예약 인스턴스 (1년)
D) Aurora Provisioned (db.t3.medium)

**정답 및 해설은 별도 파일에서 확인하세요: [quiz-answers-day2.md](quiz-answers-day2.md)**

### 3. DynamoDB + RDS 하이브리드 아키텍처

#### 워크로드별 데이터베이스 최적화
```python
# DynamoDB + RDS 하이브리드 데이터 라우팅
import boto3
import json
from datetime import datetime

def hybrid_data_router(event, context):
    """
    데이터 특성에 따라 DynamoDB 또는 RDS로 라우팅
    """
    dynamodb = boto3.resource('dynamodb')
    rds_client = boto3.client('rds-data')
    
    data_type = event.get('data_type')
    payload = event.get('payload')
    
    try:
        if data_type in ['user_session', 'real_time_metrics', 'iot_data']:
            # NoSQL에 적합한 데이터 → DynamoDB
            table = dynamodb.Table('high-volume-data')
            
            response = table.put_item(
                Item={
                    'id': payload['id'],
                    'timestamp': int(datetime.now().timestamp()),
                    'data': payload,
                    'ttl': int(datetime.now().timestamp()) + 86400  # 24시간 TTL
                }
            )
            
            cost_per_operation = 0.00000125  # DynamoDB WCU 비용
            
        elif data_type in ['transactions', 'user_profiles', 'financial_data']:
            # ACID 트랜잭션이 필요한 데이터 → RDS
            response = rds_client.execute_statement(
                resourceArn='arn:aws:rds:us-east-1:123456789012:cluster:aurora-cluster',
                secretArn='arn:aws:secretsmanager:us-east-1:123456789012:secret:rds-secret',
                database='production',
                sql="INSERT INTO transactions (id, data, created_at) VALUES (:id, :data, :timestamp)",
                parameters=[
                    {'name': 'id', 'value': {'stringValue': payload['id']}},
                    {'name': 'data', 'value': {'stringValue': json.dumps(payload)}},
                    {'name': 'timestamp', 'value': {'stringValue': datetime.now().isoformat()}}
                ]
            )
            
            cost_per_operation = 0.000001  # Aurora Serverless ACU 비용
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': f'{data_type} 데이터 저장 완료',
                'database_used': 'DynamoDB' if 'session' in data_type else 'RDS',
                'cost_per_operation': cost_per_operation
            })
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }
```

## 💡 실무 팁

### RDS 성능 최적화
1. **Connection Pooling**: 연결 수 최적화로 리소스 효율성 향상
2. **쿼리 최적화**: Performance Insights로 느린 쿼리 식별 및 개선
3. **인덱스 전략**: 적절한 인덱스로 읽기 성능 향상
4. **파라미터 그룹**: 워크로드에 맞는 DB 파라미터 튜닝

### 비용 관리 자동화
1. **태깅 전략**: 환경별, 프로젝트별 비용 추적
2. **예산 알림**: 예상 비용 초과 시 자동 알림
3. **스케줄링**: 개발/테스트 환경 자동 중지/시작
4. **정기 리뷰**: 월간 성능 및 비용 분석

### RDS 비용 최적화 Best Practices

#### 1. 인스턴스 선택 가이드라인
```
워크로드별 최적 인스턴스:
- 웹 애플리케이션: db.t4g 시리즈 (버스터블)
- OLTP 시스템: db.m7g 시리즈 (균형잡힌 성능)
- 분석 워크로드: db.r7g 시리즈 (메모리 최적화)
- 개발/테스트: db.t3.micro/small (최소 비용)

ARM 기반 Graviton 인스턴스 우선 고려:
- 최대 40% 성능 향상
- 최대 20% 비용 절감
- 대부분의 워크로드에서 호환성 문제 없음
```

#### 2. 스토리지 최적화 전략
```
gp3 스토리지 활용:
- gp2 대비 20% 비용 절감
- 독립적인 IOPS 및 처리량 조정
- 기본 3,000 IOPS, 125 MiB/s 제공

스토리지 자동 확장:
- 초기 크기는 최소로 설정
- 자동 확장 임계값: 10%
- 최대 크기 제한으로 비용 통제
```

#### 3. 백업 및 스냅샷 최적화
```
백업 보존 기간 최적화:
- 자동 백업: 7일 (최소 권장)
- 수동 스냅샷: 비즈니스 요구사항에 따라
- 크로스 리전 복제: 중요 데이터만

스냅샷 관리:
- 정기적인 불필요 스냅샷 정리
- 태그 기반 자동 삭제 정책
- 증분 백업 활용으로 비용 절감
```

---

## 🔗 AWS 공식 문서 참고 자료

### RDS 비용 최적화 공식 가이드
- [RDS 요금 모델](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/User_DBInstanceBilling.html)
- [RDS 예약 인스턴스](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithReservedDBInstances.html)
- [Aurora Serverless](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
- [Performance Insights](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PerfInsights.html)
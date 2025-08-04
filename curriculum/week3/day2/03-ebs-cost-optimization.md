# Day 2-3: EBS 비용 최적화

## 🎯 학습 목표
- EBS 볼륨 유형별 성능 대비 비용 효율성 완전 이해
- gp2에서 gp3로의 마이그레이션을 통한 비용 절감 전략 습득
- EBS 스냅샷 수명 주기 관리 및 비용 최적화 방법 학습
- 실제 워크로드에 맞는 EBS 볼륨 최적화 전략 수립

## 📚 EBS 볼륨 유형별 비용 분석

### 1. EBS 볼륨 유형 개요
> **비유**: 자동차 선택 - 경차, 중형차, 스포츠카 각각의 용도와 비용

<svg viewBox="0 0 900 500" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="900" height="500" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="450" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">EBS 볼륨 유형별 성능 vs 비용 매트릭스</text>
  
  <!-- 성능 축 (Y축) -->
  <line x1="80" y1="80" x2="80" y2="420" stroke="#34495e" stroke-width="3"/>
  <text x="65" y="250" text-anchor="middle" font-size="14" fill="#34495e" transform="rotate(-90 65 250)">성능 (IOPS)</text>
  <text x="90" y="90" font-size="12" fill="#e74c3c">높음</text>
  <text x="90" y="410" font-size="12" fill="#27ae60">낮음</text>
  
  <!-- 비용 축 (X축) -->
  <line x1="80" y1="420" x2="820" y2="420" stroke="#34495e" stroke-width="3"/>
  <text x="450" y="450" text-anchor="middle" font-size="14" fill="#34495e">비용 ($/GB/월)</text>
  <text x="90" y="435" font-size="12" fill="#27ae60">낮음</text>
  <text x="810" y="435" font-size="12" fill="#e74c3c">높음</text>
  
  <!-- 볼륨 유형 박스들 -->
  <!-- sc1 (Cold HDD) -->
  <rect x="100" y="350" width="120" height="60" fill="#95a5a6" stroke="#7f8c8d" stroke-width="2" rx="8"/>
  <text x="160" y="370" text-anchor="middle" font-size="12" font-weight="bold" fill="white">sc1</text>
  <text x="160" y="385" text-anchor="middle" font-size="10" fill="white">$0.015/GB</text>
  <text x="160" y="400" text-anchor="middle" font-size="10" fill="white">250 MiB/s</text>
  
  <!-- st1 (Throughput Optimized) -->
  <rect x="250" y="300" width="120" height="60" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="8"/>
  <text x="310" y="320" text-anchor="middle" font-size="12" font-weight="bold" fill="white">st1</text>
  <text x="310" y="335" text-anchor="middle" font-size="10" fill="white">$0.045/GB</text>
  <text x="310" y="350" text-anchor="middle" font-size="10" fill="white">500 MiB/s</text>
  
  <!-- gp3 -->
  <rect x="400" y="200" width="120" height="60" fill="#27ae60" stroke="#229954" stroke-width="2" rx="8"/>
  <text x="460" y="220" text-anchor="middle" font-size="12" font-weight="bold" fill="white">gp3</text>
  <text x="460" y="235" text-anchor="middle" font-size="10" fill="white">$0.08/GB</text>
  <text x="460" y="250" text-anchor="middle" font-size="10" fill="white">16,000 IOPS</text>
  
  <!-- gp2 -->
  <rect x="550" y="220" width="120" height="60" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="8"/>
  <text x="610" y="240" text-anchor="middle" font-size="12" font-weight="bold" fill="white">gp2</text>
  <text x="610" y="255" text-anchor="middle" font-size="10" fill="white">$0.10/GB</text>
  <text x="610" y="270" text-anchor="middle" font-size="10" fill="white">16,000 IOPS</text>
  
  <!-- io2 -->
  <rect x="700" y="100" width="120" height="60" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="8"/>
  <text x="760" y="120" text-anchor="middle" font-size="12" font-weight="bold" fill="white">io2</text>
  <text x="760" y="135" text-anchor="middle" font-size="10" fill="white">$0.125/GB</text>
  <text x="760" y="150" text-anchor="middle" font-size="10" fill="white">64,000 IOPS</text>
  
  <!-- 최적 선택 영역 표시 -->
  <ellipse cx="460" cy="230" rx="80" ry="40" fill="none" stroke="#e74c3c" stroke-width="3" stroke-dasharray="5,5"/>
  <text x="460" y="290" text-anchor="middle" font-size="12" font-weight="bold" fill="#e74c3c">최적 가성비</text>
</svg>

#### 범용 SSD (General Purpose SSD)

**gp3 (최신 권장 - 4세대)**
```
기본 성능: 3,000 IOPS, 125 MiB/s
최대 성능: 16,000 IOPS, 1,000 MiB/s
비용: $0.08/GB/월 + 추가 IOPS/처리량 별도
독립적 성능 조정 가능
성능 향상: gp2 대비 20% 빠른 처리량
```

**gp2 (이전 세대 - 레거시)**
```
성능: 3 IOPS/GB (최소 100, 최대 16,000)
버스트: 3,000 IOPS (33.33GB 이하 볼륨)
비용: $0.10/GB/월
성능과 용량 연동
새로운 워크로드에는 권장하지 않음
```

### 2. gp2 vs gp3 상세 비교

<svg viewBox="0 0 800 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="400" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">gp2 vs gp3 성능 및 비용 비교</text>
  
  <!-- gp2 섹션 -->
  <rect x="50" y="60" width="320" height="280" fill="#e3f2fd" stroke="#2196f3" stroke-width="2" rx="10"/>
  <text x="210" y="85" text-anchor="middle" font-size="16" font-weight="bold" fill="#1976d2">gp2 (이전 세대)</text>
  
  <!-- gp2 특징 -->
  <text x="70" y="110" font-size="12" fill="#1976d2">• 성능과 용량 연동</text>
  <text x="70" y="130" font-size="12" fill="#1976d2">• 3 IOPS/GB (최소 100)</text>
  <text x="70" y="150" font-size="12" fill="#1976d2">• 버스트 크레딧 시스템</text>
  <text x="70" y="170" font-size="12" fill="#1976d2">• 비용: $0.10/GB/월</text>
  
  <!-- gp2 성능 그래프 -->
  <rect x="70" y="190" width="280" height="120" fill="#fff" stroke="#2196f3" stroke-width="1"/>
  <text x="210" y="210" text-anchor="middle" font-size="12" font-weight="bold" fill="#1976d2">볼륨 크기별 성능</text>
  
  <!-- gp2 성능 곡선 -->
  <path d="M 80 290 Q 150 250 220 220 Q 280 200 340 200" stroke="#2196f3" stroke-width="3" fill="none"/>
  <text x="80" y="305" font-size="10" fill="#1976d2">100GB</text>
  <text x="150" y="265" font-size="10" fill="#1976d2">500GB</text>
  <text x="220" y="235" font-size="10" fill="#1976d2">1TB</text>
  <text x="280" y="215" font-size="10" fill="#1976d2">5TB+</text>
  
  <!-- gp3 섹션 -->
  <rect x="430" y="60" width="320" height="280" fill="#e8f5e8" stroke="#4caf50" stroke-width="2" rx="10"/>
  <text x="590" y="85" text-anchor="middle" font-size="16" font-weight="bold" fill="#388e3c">gp3 (최신 권장)</text>
  
  <!-- gp3 특징 -->
  <text x="450" y="110" font-size="12" fill="#388e3c">• 성능과 용량 독립</text>
  <text x="450" y="130" font-size="12" fill="#388e3c">• 기본 3,000 IOPS</text>
  <text x="450" y="150" font-size="12" fill="#388e3c">• 독립적 성능 조정</text>
  <text x="450" y="170" font-size="12" fill="#388e3c">• 비용: $0.08/GB/월</text>
  
  <!-- gp3 성능 그래프 -->
  <rect x="450" y="190" width="280" height="120" fill="#fff" stroke="#4caf50" stroke-width="1"/>
  <text x="590" y="210" text-anchor="middle" font-size="12" font-weight="bold" fill="#388e3c">일관된 기본 성능</text>
  
  <!-- gp3 성능 선 -->
  <line x1="460" y1="250" x2="720" y2="250" stroke="#4caf50" stroke-width="4"/>
  <text x="590" y="270" text-anchor="middle" font-size="12" fill="#388e3c">3,000 IOPS (모든 크기)</text>
  <text x="590" y="290" text-anchor="middle" font-size="10" fill="#388e3c">추가 성능: 최대 16,000 IOPS</text>
  
  <!-- 비용 절감 표시 -->
  <text x="400" y="370" text-anchor="middle" font-size="16" font-weight="bold" fill="#e74c3c">gp3 마이그레이션으로 평균 20% 비용 절감</text>
</svg>

## 🏗️ AWS 콘솔에서 EBS 최적화 실습

### 실습 1: 현재 EBS 사용량 분석

#### 1단계: EBS 볼륨 현황 확인
```
1. EC2 콘솔 → Elastic Block Store → Volumes
2. 볼륨 목록에서 확인할 항목:
   - Volume Type (gp2, gp3, io1, io2 등)
   - Size (GB)
   - IOPS (프로비저닝된 IOPS)
   - Throughput (처리량)
   - State (in-use, available)
   - Attached Instances

3. 필터 활용:
   - Volume Type으로 필터링
   - State로 사용 중인 볼륨만 표시
```

#### 2단계: CloudWatch에서 성능 메트릭 확인
```
1. CloudWatch 콘솔 → Metrics → EBS
2. 주요 메트릭 확인:
   - VolumeReadOps: 읽기 IOPS
   - VolumeWriteOps: 쓰기 IOPS
   - VolumeTotalReadTime: 읽기 지연시간
   - VolumeTotalWriteTime: 쓰기 지연시간
   - VolumeQueueLength: 큐 깊이

3. 대시보드 생성:
   - "Create Dashboard" 클릭
   - EBS 성능 메트릭 위젯 추가
   - 시간 범위: 지난 30일
```

### 실습 2: gp2에서 gp3 마이그레이션

#### AWS 콘솔에서 볼륨 수정
```
1. EC2 콘솔 → Volumes → 마이그레이션할 볼륨 선택
2. Actions → Modify Volume 클릭
3. 볼륨 설정 변경:
   - Volume Type: gp3 선택
   - Size: 필요시 조정
   - IOPS: 3000 (기본값) 또는 필요에 따라 증가
   - Throughput: 125 MiB/s (기본값) 또는 조정

4. "Modify" 클릭
5. 확인 대화상자에서 "Yes, Modify" 클릭
```

#### 마이그레이션 진행 상황 모니터링
```
1. Volumes 목록에서 상태 확인:
   - State: modifying → in-use
   - Modification State: modifying → completed

2. CloudWatch에서 성능 확인:
   - 마이그레이션 전후 IOPS 비교
   - 지연시간 변화 모니터링
   - 처리량 개선 확인

3. 예상 소요 시간:
   - 일반적으로 몇 분 내 완료
   - 대용량 볼륨은 더 오래 소요 가능
```

<svg viewBox="0 0 800 300" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="300" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">gp2 → gp3 마이그레이션 프로세스</text>
  
  <!-- 단계별 프로세스 -->
  <!-- 1단계 -->
  <rect x="50" y="60" width="120" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="8"/>
  <text x="110" y="85" text-anchor="middle" font-size="12" font-weight="bold" fill="white">1. 현황 분석</text>
  <text x="110" y="105" text-anchor="middle" font-size="10" fill="white">볼륨 타입</text>
  <text x="110" y="120" text-anchor="middle" font-size="10" fill="white">성능 메트릭</text>
  <text x="110" y="135" text-anchor="middle" font-size="10" fill="white">비용 계산</text>
  
  <!-- 2단계 -->
  <rect x="220" y="60" width="120" height="80" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="8"/>
  <text x="280" y="85" text-anchor="middle" font-size="12" font-weight="bold" fill="white">2. 볼륨 수정</text>
  <text x="280" y="105" text-anchor="middle" font-size="10" fill="white">gp3 선택</text>
  <text x="280" y="120" text-anchor="middle" font-size="10" fill="white">IOPS 설정</text>
  <text x="280" y="135" text-anchor="middle" font-size="10" fill="white">처리량 설정</text>
  
  <!-- 3단계 -->
  <rect x="390" y="60" width="120" height="80" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="8"/>
  <text x="450" y="85" text-anchor="middle" font-size="12" font-weight="bold" fill="white">3. 진행 모니터링</text>
  <text x="450" y="105" text-anchor="middle" font-size="10" fill="white">상태 확인</text>
  <text x="450" y="120" text-anchor="middle" font-size="10" fill="white">성능 추적</text>
  <text x="450" y="135" text-anchor="middle" font-size="10" fill="white">완료 대기</text>
  
  <!-- 4단계 -->
  <rect x="560" y="60" width="120" height="80" fill="#27ae60" stroke="#229954" stroke-width="2" rx="8"/>
  <text x="620" y="85" text-anchor="middle" font-size="12" font-weight="bold" fill="white">4. 효과 검증</text>
  <text x="620" y="105" text-anchor="middle" font-size="10" fill="white">비용 절감</text>
  <text x="620" y="120" text-anchor="middle" font-size="10" fill="white">성능 개선</text>
  <text x="620" y="135" text-anchor="middle" font-size="10" fill="white">안정성 확인</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="processArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#34495e"/>
    </marker>
  </defs>
  
  <line x1="170" y1="100" x2="220" y2="100" stroke="#34495e" stroke-width="3" marker-end="url(#processArrow)"/>
  <line x1="340" y1="100" x2="390" y2="100" stroke="#34495e" stroke-width="3" marker-end="url(#processArrow)"/>
  <line x1="510" y1="100" x2="560" y2="100" stroke="#34495e" stroke-width="3" marker-end="url(#processArrow)"/>
  
  <!-- 무중단 표시 -->
  <rect x="200" y="180" width="400" height="40" fill="#d5f4e6" stroke="#27ae60" stroke-width="2" rx="20"/>
  <text x="400" y="205" text-anchor="middle" font-size="14" font-weight="bold" fill="#27ae60">✓ 무중단 마이그레이션 (다운타임 없음)</text>
  
  <!-- 비용 절감 -->
  <text x="400" y="250" text-anchor="middle" font-size="16" font-weight="bold" fill="#e74c3c">평균 20% 비용 절감 + 성능 향상</text>
</svg>

### 실습 3: EBS 스냅샷 수명 주기 관리

#### Data Lifecycle Manager (DLM) 설정
```
1. EC2 콘솔 → Elastic Block Store → Lifecycle Manager
2. "Create lifecycle policy" 클릭
3. 정책 설정:
   - Policy type: EBS snapshot policy
   - Description: "Daily backup with 30-day retention"
   - Target resource tags: Environment=Production

4. 스케줄 설정:
   - Schedule name: "DailyBackup"
   - Frequency: Daily
   - Starting at: 03:00 UTC
   - Retention type: Count
   - Retain: 30 snapshots

5. 고급 설정:
   - Copy tags from source: ☑
   - Variable tags: ☑
   - Enable fast snapshot restore: ☐ (비용 고려)

6. "Create policy" 클릭
```

## 📊 실제 기업 사례 기반 EBS 최적화

### 사례 1: 스타트업 웹 서비스 (Airbnb 초기 유사)
```
현황:
- 웹 서버 10대 (각각 100GB gp2)
- 데이터베이스 3대 (각각 500GB gp2)
- 월 EBS 비용: $130 (볼륨) + $45 (스냅샷) = $175

최적화 전략:
1. 웹 서버: gp2 → gp3 (기본 성능으로 충분)
2. 데이터베이스: gp2 → gp3 (6,000 IOPS로 증설)
3. 스냅샷: DLM으로 자동화, 30일 보관

최적화 결과:
- 웹 서버 비용: $100 → $80 (20% 절감)
- DB 비용: $150 → $140 (성능 향상하면서 7% 절감)
- 스냅샷 비용: $45 → $30 (자동화로 33% 절감)
- 총 절약: $40/월 (23% 절감)
- 연간 절약: $480
```

### 사례 2: 중견 기업 ERP 시스템
```
현황:
- ERP 서버 5대 (각각 1TB gp2)
- 파일 서버 10대 (각각 2TB st1)
- 백업 서버 3대 (각각 5TB sc1)
- 월 EBS 비용: $1,200

최적화 전략:
1. ERP 서버: gp2 → gp3 (10,000 IOPS)
2. 파일 서버: 액세스 패턴 분석 후 일부 sc1으로 다운그레이드
3. 백업 서버: 스냅샷 정책 최적화

최적화 결과:
- ERP 서버: $500 → $450 (성능 향상하면서 10% 절감)
- 파일 서버: $900 → $600 (33% 절감)
- 백업 서버: $225 → $150 (33% 절감)
- 총 절약: $425/월 (35% 절감)
- 연간 절약: $5,100
```

## 🔄 다른 AWS 서비스와의 연계 최적화

### 1. Auto Scaling + EBS 최적화

<svg viewBox="0 0 800 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="400" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">Auto Scaling과 EBS 최적화 연계</text>
  
  <!-- Auto Scaling Group -->
  <rect x="50" y="60" width="200" height="120" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="10"/>
  <text x="150" y="85" text-anchor="middle" font-size="14" font-weight="bold" fill="white">Auto Scaling Group</text>
  <text x="150" y="105" text-anchor="middle" font-size="11" fill="white">동적 인스턴스 관리</text>
  <text x="150" y="125" text-anchor="middle" font-size="11" fill="white">수요 기반 확장</text>
  <text x="150" y="145" text-anchor="middle" font-size="11" fill="white">비용 최적화</text>
  <text x="150" y="165" text-anchor="middle" font-size="11" fill="white">gp3 볼륨 템플릿</text>
  
  <!-- Launch Template -->
  <rect x="300" y="60" width="200" height="120" fill="#27ae60" stroke="#229954" stroke-width="2" rx="10"/>
  <text x="400" y="85" text-anchor="middle" font-size="14" font-weight="bold" fill="white">Launch Template</text>
  <text x="400" y="105" text-anchor="middle" font-size="11" fill="white">EBS 최적화 설정</text>
  <text x="400" y="125" text-anchor="middle" font-size="11" fill="white">gp3 기본 설정</text>
  <text x="400" y="145" text-anchor="middle" font-size="11" fill="white">적정 IOPS 구성</text>
  <text x="400" y="165" text-anchor="middle" font-size="11" fill="white">암호화 활성화</text>
  
  <!-- CloudWatch -->
  <rect x="550" y="60" width="200" height="120" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="10"/>
  <text x="650" y="85" text-anchor="middle" font-size="14" font-weight="bold" fill="white">CloudWatch</text>
  <text x="650" y="105" text-anchor="middle" font-size="11" fill="white">EBS 성능 모니터링</text>
  <text x="650" y="125" text-anchor="middle" font-size="11" fill="white">비용 추적</text>
  <text x="650" y="145" text-anchor="middle" font-size="11" fill="white">알림 설정</text>
  <text x="650" y="165" text-anchor="middle" font-size="11" fill="white">자동 최적화</text>
  
  <!-- 연결선 -->
  <defs>
    <marker id="connectArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#34495e"/>
    </marker>
  </defs>
  
  <line x1="250" y1="120" x2="300" y2="120" stroke="#34495e" stroke-width="2" marker-end="url(#connectArrow)"/>
  <line x1="500" y1="120" x2="550" y2="120" stroke="#34495e" stroke-width="2" marker-end="url(#connectArrow)"/>
  
  <!-- 최적화 효과 -->
  <rect x="100" y="220" width="600" height="120" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="1" rx="10"/>
  <text x="400" y="245" text-anchor="middle" font-size="16" font-weight="bold" fill="#2c3e50">연계 최적화 효과</text>
  
  <text x="120" y="270" font-size="12" fill="#34495e">• 새 인스턴스 자동으로 gp3 볼륨 사용</text>
  <text x="120" y="290" font-size="12" fill="#34495e">• 워크로드별 최적화된 IOPS 설정</text>
  <text x="120" y="310" font-size="12" fill="#34495e">• 실시간 성능 모니터링 및 알림</text>
  <text x="120" y="330" font-size="12" fill="#34495e">• 비용 대비 성능 자동 최적화</text>
  
  <!-- 비용 절감 -->
  <text x="400" y="370" text-anchor="middle" font-size="14" font-weight="bold" fill="#27ae60">Auto Scaling + EBS 최적화로 40% 비용 절감</text>
</svg>

#### Launch Template에서 EBS 최적화 설정
```
1. EC2 콘솔 → Launch Templates → Create launch template
2. 기본 정보:
   - Template name: "optimized-web-server"
   - Template version description: "gp3 optimized"

3. Instance configuration:
   - AMI: Amazon Linux 2023 (최신 AMI)
   - Instance type: t4g.medium (ARM 기반 최신 세대)
   - Key pair: 기존 키 페어 선택

4. Storage (EBS) 설정:
   - Volume type: gp3
   - Size: 20 GB
   - IOPS: 3000 (기본값)
   - Throughput: 125 MiB/s
   - Encrypted: Yes
   - Delete on termination: Yes

5. Advanced details:
   - EBS-optimized instance: Enable
```

### 2. Lambda를 통한 EBS 비용 최적화 자동화

#### 자동 gp2 → gp3 마이그레이션 Lambda 함수
```python
import boto3
import json

def lambda_handler(event, context):
    """
    gp2 볼륨을 자동으로 gp3로 마이그레이션하는 Lambda 함수
    """
    ec2 = boto3.client('ec2')
    
    try:
        # gp2 볼륨 조회
        response = ec2.describe_volumes(
            Filters=[
                {'Name': 'volume-type', 'Values': ['gp2']},
                {'Name': 'state', 'Values': ['in-use', 'available']}
            ]
        )
        
        migrated_count = 0
        total_savings = 0
        
        for volume in response['Volumes']:
            volume_id = volume['VolumeId']
            size = volume['Size']
            
            # 비용 절감 계산
            current_cost = size * 0.10  # gp2 비용
            new_cost = size * 0.08      # gp3 비용
            savings = current_cost - new_cost
            
            # 마이그레이션 실행
            try:
                ec2.modify_volume(
                    VolumeId=volume_id,
                    VolumeType='gp3',
                    Iops=3000,  # 기본 IOPS
                    Throughput=125  # 기본 처리량
                )
                
                migrated_count += 1
                total_savings += savings
                
                print(f"마이그레이션 완료: {volume_id} (월 ${savings:.2f} 절약)")
                
            except Exception as e:
                print(f"마이그레이션 실패 {volume_id}: {e}")
        
        # CloudWatch 메트릭 전송
        cloudwatch = boto3.client('cloudwatch')
        cloudwatch.put_metric_data(
            Namespace='EBS/Optimization',
            MetricData=[
                {
                    'MetricName': 'MigratedVolumes',
                    'Value': migrated_count,
                    'Unit': 'Count'
                },
                {
                    'MetricName': 'MonthlySavings',
                    'Value': total_savings,
                    'Unit': 'None'
                }
            ]
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'migrated_volumes': migrated_count,
                'monthly_savings': total_savings,
                'message': f'{migrated_count}개 볼륨 마이그레이션 완료'
            })
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }

### 3. AWS Trusted Advisor + EBS 최적화 연계

#### Trusted Advisor API를 통한 자동 최적화
```python
import boto3
import json
from datetime import datetime

def analyze_trusted_advisor_ebs_recommendations():
    """
    Trusted Advisor의 EBS 최적화 권장사항을 분석하여 자동 적용
    """
    support = boto3.client('support', region_name='us-east-1')  # Support API는 us-east-1만 지원
    ec2 = boto3.client('ec2')
    
    try:
        # Trusted Advisor 검사 목록 조회
        checks = support.describe_trusted_advisor_checks(language='en')
        
        ebs_checks = {
            'Amazon EBS Under-provisioned Volumes': None,
            'Amazon EBS Over-provisioned Volumes': None,
            'Amazon EBS Snapshots': None
        }
        
        # EBS 관련 검사 ID 찾기
        for check in checks['checks']:
            if check['name'] in ebs_checks:
                ebs_checks[check['name']] = check['id']
        
        optimization_results = []
        
        # 각 EBS 검사 결과 분석
        for check_name, check_id in ebs_checks.items():
            if check_id:
                result = support.describe_trusted_advisor_check_result(
                    checkId=check_id,
                    language='en'
                )
                
                if result['result']['status'] in ['warning', 'error']:
                    for resource in result['result']['flaggedResources']:
                        if check_name == 'Amazon EBS Over-provisioned Volumes':
                            # 과도하게 프로비저닝된 볼륨 최적화
                            volume_id = resource['resourceId']
                            current_type = resource['metadata'][1]
                            recommended_type = resource['metadata'][2]
                            potential_savings = float(resource['metadata'][3].replace('$', ''))
                            
                            if current_type == 'gp2' and recommended_type == 'gp3':
                                optimization_results.append({
                                    'volume_id': volume_id,
                                    'optimization_type': 'gp2_to_gp3',
                                    'current_type': current_type,
                                    'recommended_type': recommended_type,
                                    'monthly_savings': potential_savings
                                })
                        
                        elif check_name == 'Amazon EBS Snapshots':
                            # 오래된 스냅샷 정리
                            snapshot_id = resource['resourceId']
                            age_days = int(resource['metadata'][2])
                            cost = float(resource['metadata'][3].replace('$', ''))
                            
                            if age_days > 365:  # 1년 이상 오래된 스냅샷
                                optimization_results.append({
                                    'snapshot_id': snapshot_id,
                                    'optimization_type': 'old_snapshot_cleanup',
                                    'age_days': age_days,
                                    'monthly_cost': cost
                                })
        
        # 최적화 실행
        applied_optimizations = []
        total_savings = 0
        
        for optimization in optimization_results:
            try:
                if optimization['optimization_type'] == 'gp2_to_gp3':
                    # gp2 → gp3 마이그레이션
                    ec2.modify_volume(
                        VolumeId=optimization['volume_id'],
                        VolumeType='gp3',
                        Iops=3000,
                        Throughput=125
                    )
                    applied_optimizations.append(optimization)
                    total_savings += optimization['monthly_savings']
                    
                elif optimization['optimization_type'] == 'old_snapshot_cleanup':
                    # 오래된 스냅샷 삭제 (주의: 실제 환경에서는 신중하게 결정)
                    # ec2.delete_snapshot(SnapshotId=optimization['snapshot_id'])
                    print(f"오래된 스냅샷 발견: {optimization['snapshot_id']} ({optimization['age_days']}일)")
                    
            except Exception as e:
                print(f"최적화 실패 {optimization}: {e}")
        
        # CloudWatch 메트릭 전송
        cloudwatch = boto3.client('cloudwatch')
        cloudwatch.put_metric_data(
            Namespace='EBS/TrustedAdvisorOptimization',
            MetricData=[
                {
                    'MetricName': 'OptimizationsApplied',
                    'Value': len(applied_optimizations),
                    'Unit': 'Count'
                },
                {
                    'MetricName': 'MonthlySavings',
                    'Value': total_savings,
                    'Unit': 'None'
                }
            ]
        )
        
        return {
            'total_optimizations': len(optimization_results),
            'applied_optimizations': len(applied_optimizations),
            'monthly_savings': total_savings,
            'details': applied_optimizations
        }
        
    except Exception as e:
        print(f"Trusted Advisor 분석 오류: {e}")
        return None
```

### 4. AWS Cost Anomaly Detection + EBS 비용 모니터링

#### EBS 비용 이상 감지 설정
```python
import boto3
import json

def setup_ebs_cost_anomaly_detection():
    """
    EBS 비용 이상 감지 설정
    """
    ce = boto3.client('ce')
    
    try:
        # EBS 비용 모니터 생성
        cost_category_response = ce.create_cost_category_definition(
            Name='EBS-Cost-Monitoring',
            RuleVersion='CostCategoryExpression.v1',
            Rules=[
                {
                    'Value': 'EBS-Storage',
                    'Rule': {
                        'Dimensions': {
                            'Key': 'SERVICE',
                            'Values': ['Amazon Elastic Compute Cloud - Compute'],
                            'MatchOptions': ['EQUALS']
                        }
                    }
                }
            ]
        )
        
        # 이상 감지기 생성
        anomaly_detector = ce.create_anomaly_detector(
            AnomalyDetector={
                'DetectorName': 'EBS-Cost-Anomaly-Detector',
                'MonitorType': 'DIMENSIONAL',
                'DimensionKey': 'SERVICE',
                'MatchOptions': ['EQUALS'],
                'MonitorSpecification': {
                    'DimensionKey': 'SERVICE',
                    'MatchOptions': ['EQUALS'],
                    'MonitorSpecification': 'Amazon Elastic Compute Cloud - Compute'
                }
            }
        )
        
        # 알림 구독 생성
        subscription = ce.create_anomaly_subscription(
            AnomalySubscription={
                'SubscriptionName': 'EBS-Cost-Alerts',
                'MonitorArnList': [anomaly_detector['AnomalyDetectorArn']],
                'Subscribers': [
                    {
                        'Address': 'admin@company.com',
                        'Type': 'EMAIL',
                        'Status': 'CONFIRMED'
                    }
                ],
                'Threshold': 100.0,  # $100 이상 비용 증가 시 알림
                'Frequency': 'DAILY'
            }
        )
        
        return {
            'detector_arn': anomaly_detector['AnomalyDetectorArn'],
            'subscription_arn': subscription['SubscriptionArn'],
            'status': 'success'
        }
        
    except Exception as e:
        print(f"이상 감지 설정 오류: {e}")
        return None
```
```

## 🎯 SAA-C03 시험 대비 실전 문제

### 문제 1 (선다형)
**TechStartup**은 웹 애플리케이션을 운영하며 다음과 같은 EBS 구성을 사용합니다:
- **웹 서버 5대**: 각각 100GB gp2 볼륨 (평균 CPU 사용률 30%)
- **데이터베이스 2대**: 각각 500GB gp2 볼륨 (일관된 3,000 IOPS 필요)
- **현재 월 비용**: $120 (볼륨만)
- **성능 요구사항**: 현재 성능 유지 또는 개선
- **비용 목표**: 최대한 절감하면서 성능 보장

가장 비용 효율적인 최적화 전략은?

A) 모든 볼륨을 io2로 업그레이드하여 성능 향상
B) 웹 서버는 gp3 기본 설정, 데이터베이스는 gp3 3,000 IOPS로 설정
C) 모든 볼륨을 st1으로 변경하여 비용 절감
D) 웹 서버는 sc1, 데이터베이스는 gp2 유지

### 문제 2 (복수 응답형)
**MediaCorp**는 동영상 편집 워크스테이션을 AWS에서 운영하며 다음 요구사항이 있습니다:
- **고성능 스토리지**: 일관된 20,000 IOPS 필요
- **대용량 처리**: 순차 읽기/쓰기 성능 중요
- **비용 최적화**: 성능 요구사항을 만족하면서 비용 절감
- **백업 전략**: 일일 백업 필요, 30일 보관

최적의 EBS 구성을 선택하세요. (2개 선택)

A) 메인 스토리지로 io2 볼륨 사용 (20,000 IOPS 프로비저닝)
B) 메인 스토리지로 gp3 볼륨 사용 (20,000 IOPS, 1,000 MiB/s)
C) 백업용으로 st1 볼륨 사용
D) Data Lifecycle Manager로 자동 스냅샷 관리
E) 모든 볼륨에 EBS 최적화 인스턴스 사용

### 문제 3 (선다형)
**FinanceBank**는 규정 준수를 위해 거래 데이터를 안전하게 저장해야 합니다:
- **데이터베이스**: 99.999% 내구성 필요
- **성능**: 일관된 10,000 IOPS 필요
- **백업**: 매시간 스냅샷, 7년 보관
- **암호화**: 저장 데이터 암호화 필수
- **가용성**: 단일 AZ 장애 시에도 서비스 지속

가장 적절한 EBS 구성은?

A) gp3 볼륨 + 매시간 스냅샷 + KMS 암호화
B) io2 볼륨 + 매시간 스냅샷 + KMS 암호화 + Multi-Attach
C) io2 볼륨 + 매시간 스냅샷 + KMS 암호화
D) gp2 볼륨 + 매일 스냅샷 + 기본 암호화

**정답 및 해설은 별도 파일에서 확인하세요: [quiz-answers-day2.md](quiz-answers-day2.md)**

## 💡 실무 팁

### EBS 성능 최적화
1. **EBS 최적화 인스턴스**: 전용 네트워크 대역폭 확보
2. **배치 그룹**: 동일 배치 그룹 내 인스턴스 간 낮은 지연시간
3. **사전 워밍**: 새 볼륨은 사전 워밍으로 성능 확보
4. **모니터링**: CloudWatch 메트릭으로 지속적 성능 추적

### 비용 관리 자동화
1. **태깅 전략**: 비용 할당을 위한 일관된 태깅
2. **예산 알림**: 예상 비용 초과 시 자동 알림
3. **정기 리뷰**: 월간 자동화된 비용 분석 리포트
4. **라이프사이클**: 스냅샷 자동 정리 정책

---

## 🔗 AWS 공식 문서 참고 자료

### EBS 볼륨 유형 공식 가이드
- [EBS 볼륨 유형 개요](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-types.html)
- [gp3 볼륨](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/general-purpose.html#gp3-ebs-volume-type)
- [EBS 성능 최적화](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html)
- [Data Lifecycle Manager](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/snapshot-lifecycle.html)
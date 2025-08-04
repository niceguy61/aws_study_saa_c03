# Day 2-5: 백업 및 아카이브 전략

## 🎯 학습 목표
- AWS 백업 서비스별 비용 구조와 최적화 전략 완전 이해
- 3-2-1 백업 규칙을 AWS 서비스로 구현하는 방법 습득
- 데이터 아카이빙을 통한 장기 비용 절감 전략 수립
- 규정 준수와 비용 효율성을 동시에 만족하는 백업 아키텍처 설계

## 📚 AWS 백업 서비스 비용 분석

### 1. AWS 백업 서비스 개요
> **비유**: 보험 정책 - 다양한 보장 범위와 보험료 옵션

<svg viewBox="0 0 900 600" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="900" height="600" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="450" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">AWS 백업 서비스 비용 대비 효율성 매트릭스</text>
  
  <!-- 비용 축 (Y축) -->
  <line x1="80" y1="80" x2="80" y2="520" stroke="#34495e" stroke-width="3"/>
  <text x="65" y="300" text-anchor="middle" font-size="14" fill="#34495e" transform="rotate(-90 65 300)">비용 ($/GB/월)</text>
  <text x="90" y="90" font-size="12" fill="#e74c3c">높음</text>
  <text x="90" y="510" font-size="12" fill="#27ae60">낮음</text>
  
  <!-- 복구 시간 축 (X축) -->
  <line x1="80" y1="520" x2="820" y2="520" stroke="#34495e" stroke-width="3"/>
  <text x="450" y="550" text-anchor="middle" font-size="14" fill="#34495e">복구 시간 (RTO)</text>
  <text x="90" y="535" font-size="12" fill="#27ae60">빠름</text>
  <text x="810" y="535" font-size="12" fill="#e74c3c">느림</text>
  
  <!-- 백업 서비스 박스들 -->
  <!-- EBS Snapshots -->
  <rect x="120" y="200" width="140" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="10"/>
  <text x="190" y="225" text-anchor="middle" font-size="13" font-weight="bold" fill="white">EBS Snapshots</text>
  <text x="190" y="245" text-anchor="middle" font-size="10" fill="white">$0.05/GB/월</text>
  <text x="190" y="260" text-anchor="middle" font-size="10" fill="white">증분 백업</text>
  <text x="190" y="275" text-anchor="middle" font-size="10" fill="white">즉시 복구</text>
  
  <!-- RDS Snapshots -->
  <rect x="300" y="180" width="140" height="80" fill="#27ae60" stroke="#229954" stroke-width="2" rx="10"/>
  <text x="370" y="205" text-anchor="middle" font-size="13" font-weight="bold" fill="white">RDS Snapshots</text>
  <text x="370" y="225" text-anchor="middle" font-size="10" fill="white">$0.095/GB/월</text>
  <text x="370" y="240" text-anchor="middle" font-size="10" fill="white">자동/수동</text>
  <text x="370" y="255" text-anchor="middle" font-size="10" fill="white">PITR 지원</text>
  
  <!-- AWS Backup -->
  <rect x="480" y="160" width="140" height="80" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="10"/>
  <text x="550" y="185" text-anchor="middle" font-size="13" font-weight="bold" fill="white">AWS Backup</text>
  <text x="550" y="205" text-anchor="middle" font-size="10" fill="white">$0.05/GB/월</text>
  <text x="550" y="220" text-anchor="middle" font-size="10" fill="white">중앙 관리</text>
  <text x="550" y="235" text-anchor="middle" font-size="10" fill="white">다중 서비스</text>
  
  <!-- S3 Glacier -->
  <rect x="660" y="350" width="140" height="80" fill="#9b59b6" stroke="#8e44ad" stroke-width="2" rx="10"/>
  <text x="730" y="375" text-anchor="middle" font-size="13" font-weight="bold" fill="white">S3 Glacier</text>
  <text x="730" y="395" text-anchor="middle" font-size="10" fill="white">$0.004/GB/월</text>
  <text x="730" y="410" text-anchor="middle" font-size="10" fill="white">장기 아카이브</text>
  <text x="730" y="425" text-anchor="middle" font-size="10" fill="white">1분-12시간</text>
  
  <!-- Deep Archive -->
  <rect x="660" y="450" width="140" height="80" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="10"/>
  <text x="730" y="475" text-anchor="middle" font-size="13" font-weight="bold" fill="white">Deep Archive</text>
  <text x="730" y="495" text-anchor="middle" font-size="10" fill="white">$0.00099/GB/월</text>
  <text x="730" y="510" text-anchor="middle" font-size="10" fill="white">최저 비용</text>
  <text x="730" y="525" text-anchor="middle" font-size="10" fill="white">12-48시간</text>
  
  <!-- Storage Gateway -->
  <rect x="300" y="350" width="140" height="80" fill="#34495e" stroke="#2c3e50" stroke-width="2" rx="10"/>
  <text x="370" y="375" text-anchor="middle" font-size="13" font-weight="bold" fill="white">Storage Gateway</text>
  <text x="370" y="395" text-anchor="middle" font-size="10" fill="white">하이브리드</text>
  <text x="370" y="410" text-anchor="middle" font-size="10" fill="white">온프레미스 연계</text>
  <text x="370" y="425" text-anchor="middle" font-size="10" fill="white">점진적 마이그레이션</text>
  
  <!-- 3-2-1 규칙 표시 -->
  <rect x="100" y="80" width="700" height="60" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="2" rx="10"/>
  <text x="450" y="105" text-anchor="middle" font-size="16" font-weight="bold" fill="#2c3e50">3-2-1 백업 규칙 구현</text>
  <text x="450" y="125" text-anchor="middle" font-size="12" fill="#34495e">3개 복사본 + 2개 다른 미디어 + 1개 오프사이트 = 완벽한 데이터 보호</text>
</svg>

### 2. 백업 비용 구성 요소

#### 스토리지 비용
```
EBS Snapshots:
- 비용: $0.05/GB/월
- 특징: 증분 백업, 압축 저장
- 첫 스냅샷: 전체 볼륨 크기
- 이후 스냅샷: 변경된 블록만

RDS Snapshots:
- 비용: $0.095/GB/월 (MySQL/PostgreSQL)
- 특징: 자동/수동 백업
- PITR: Point-in-Time Recovery 지원
- 크로스 리전 복제 가능

S3 백업:
- Standard: $0.023/GB/월
- Standard-IA: $0.0125/GB/월
- Glacier: $0.004/GB/월
- Deep Archive: $0.00099/GB/월
```

#### 데이터 전송 비용
```
동일 리전 내: 무료
크로스 리전: $0.02/GB (첫 1GB 무료)
인터넷 아웃바운드: $0.09/GB (첫 1GB 무료)
```

## 🏗️ AWS 콘솔에서 백업 전략 구현

### 실습 1: AWS Backup 중앙 관리 설정

#### 1단계: AWS Backup 서비스 활성화
```
1. AWS Backup 콘솔 접속
2. "Get started" 클릭
3. Service opt-in 설정:
   - EC2: ☑
   - EBS: ☑
   - RDS: ☑
   - DynamoDB: ☑
   - EFS: ☑
   - FSx: ☑
   - Storage Gateway: ☑

4. "Confirm" 클릭
```

#### 2단계: 백업 계획 생성
```
1. Backup plans → Create backup plan
2. 계획 생성 방법 선택:
   - "Build a new plan" 선택
   - Plan name: "production-backup-plan"

3. 백업 규칙 설정:
   - Rule name: "daily-backup-rule"
   - Backup vault: Default
   - Backup frequency: Daily
   - Backup window: 03:00 AM - 04:00 AM
   - Lifecycle: 
     * Delete after: 30 days
     * Transition to cold storage: 7 days

4. 고급 설정:
   - Recovery point tags: Environment=Production
   - Copy to destination: 다른 리전 선택 (DR용)

5. "Create plan" 클릭
```

#### 3단계: 리소스 할당
```
1. 생성된 백업 계획 선택
2. "Assign resources" 클릭
3. 리소스 할당 설정:
   - Assignment name: "production-resources"
   - IAM role: Default role 또는 새로 생성
   - Resource selection: By tags
   - Key: Environment, Value: Production

4. "Assign resources" 클릭
```

### 실습 2: 3-2-1 백업 전략 구현

<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="500" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">3-2-1 백업 전략 AWS 구현 아키텍처</text>
  
  <!-- 원본 데이터 -->
  <rect x="50" y="80" width="120" height="80" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="10"/>
  <text x="110" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">원본 데이터</text>
  <text x="110" y="130" text-anchor="middle" font-size="11" fill="white">EC2 + EBS</text>
  <text x="110" y="145" text-anchor="middle" font-size="11" fill="white">RDS</text>
  
  <!-- 복사본 1 (로컬) -->
  <rect x="220" y="80" width="120" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="10"/>
  <text x="280" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="white">복사본 1</text>
  <text x="280" y="125" text-anchor="middle" font-size="11" fill="white">EBS Snapshots</text>
  <text x="280" y="140" text-anchor="middle" font-size="11" fill="white">RDS Snapshots</text>
  <text x="280" y="155" text-anchor="middle" font-size="11" fill="white">동일 리전</text>
  
  <!-- 복사본 2 (다른 미디어) -->
  <rect x="390" y="80" width="120" height="80" fill="#27ae60" stroke="#229954" stroke-width="2" rx="10"/>
  <text x="450" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="white">복사본 2</text>
  <text x="450" y="125" text-anchor="middle" font-size="11" fill="white">S3 Standard</text>
  <text x="450" y="140" text-anchor="middle" font-size="11" fill="white">AWS Backup</text>
  <text x="450" y="155" text-anchor="middle" font-size="11" fill="white">다른 스토리지</text>
  
  <!-- 복사본 3 (오프사이트) -->
  <rect x="560" y="80" width="120" height="80" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="10"/>
  <text x="620" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="white">복사본 3</text>
  <text x="620" y="125" text-anchor="middle" font-size="11" fill="white">크로스 리전</text>
  <text x="620" y="140" text-anchor="middle" font-size="11" fill="white">S3 Glacier</text>
  <text x="620" y="155" text-anchor="middle" font-size="11" fill="white">오프사이트</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="backupArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#34495e"/>
    </marker>
  </defs>
  
  <line x1="170" y1="120" x2="220" y2="120" stroke="#34495e" stroke-width="3" marker-end="url(#backupArrow)"/>
  <line x1="340" y1="120" x2="390" y2="120" stroke="#34495e" stroke-width="3" marker-end="url(#backupArrow)"/>
  <line x1="510" y1="120" x2="560" y2="120" stroke="#34495e" stroke-width="3" marker-end="url(#backupArrow)"/>
  
  <!-- 복구 시나리오 -->
  <rect x="50" y="200" width="680" height="250" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="2" rx="10"/>
  <text x="390" y="225" text-anchor="middle" font-size="16" font-weight="bold" fill="#2c3e50">복구 시나리오별 전략</text>
  
  <!-- 시나리오 1: 파일 손실 -->
  <rect x="70" y="250" width="200" height="80" fill="#e8f5e8" stroke="#27ae60" stroke-width="1" rx="5"/>
  <text x="170" y="270" text-anchor="middle" font-size="13" font-weight="bold" fill="#27ae60">파일 손실/손상</text>
  <text x="80" y="290" font-size="11" fill="#27ae60">• 복구 시간: 즉시</text>
  <text x="80" y="305" font-size="11" fill="#27ae60">• 사용: EBS Snapshots</text>
  <text x="80" y="320" font-size="11" fill="#27ae60">• 비용: 최소</text>
  
  <!-- 시나리오 2: 시스템 장애 -->
  <rect x="290" y="250" width="200" height="80" fill="#fff3e0" stroke="#f39c12" stroke-width="1" rx="5"/>
  <text x="390" y="270" text-anchor="middle" font-size="13" font-weight="bold" fill="#f39c12">시스템 장애</text>
  <text x="300" y="290" font-size="11" fill="#f39c12">• 복구 시간: 1-2시간</text>
  <text x="300" y="305" font-size="11" fill="#f39c12">• 사용: AWS Backup</text>
  <text x="300" y="320" font-size="11" fill="#f39c12">• 비용: 중간</text>
  
  <!-- 시나리오 3: 재해 복구 -->
  <rect x="510" y="250" width="200" height="80" fill="#ffebee" stroke="#f44336" stroke-width="1" rx="5"/>
  <text x="610" y="270" text-anchor="middle" font-size="13" font-weight="bold" fill="#f44336">재해 복구</text>
  <text x="520" y="290" font-size="11" fill="#f44336">• 복구 시간: 4-12시간</text>
  <text x="520" y="305" font-size="11" fill="#f44336">• 사용: 크로스 리전</text>
  <text x="520" y="320" font-size="11" fill="#f44336">• 비용: 높음</text>
  
  <!-- 규정 준수 아카이브 -->
  <rect x="70" y="350" width="640" height="80" fill="#f3e5f5" stroke="#9c27b0" stroke-width="1" rx="5"/>
  <text x="390" y="375" text-anchor="middle" font-size="14" font-weight="bold" fill="#9c27b0">규정 준수 아카이브 (7년 보관)</text>
  <text x="80" y="395" font-size="12" fill="#9c27b0">• 1년차: S3 Standard-IA ($0.0125/GB/월)</text>
  <text x="80" y="410" font-size="12" fill="#9c27b0">• 2-3년차: S3 Glacier Flexible Retrieval ($0.0036/GB/월)</text>
  <text x="80" y="425" font-size="12" fill="#9c27b0">• 4-7년차: S3 Glacier Deep Archive ($0.00099/GB/월)</text>
  
  <!-- 총 비용 효과 -->
  <text x="390" y="470" text-anchor="middle" font-size="14" font-weight="bold" fill="#27ae60">3-2-1 전략으로 데이터 보호 + 70% 아카이브 비용 절감</text>
</svg>

#### 3-2-1 백업 전략 구현
```
1. 원본 데이터 (Production):
   - EC2 인스턴스 + EBS 볼륨
   - RDS 데이터베이스
   - 태그: Environment=Production

2. 복사본 1 (로컬 백업):
   - EBS 스냅샷: 일일 자동 생성
   - RDS 스냅샷: 자동 백업 + 수동 스냅샷
   - 보존 기간: 30일

3. 복사본 2 (다른 미디어):
   - AWS Backup으로 S3에 저장
   - 다른 스토리지 클래스 사용
   - 보존 기간: 90일

4. 복사본 3 (오프사이트):
   - 크로스 리전 복제
   - S3 Glacier로 장기 보관
   - 보존 기간: 7년 (규정 준수)
```

### 실습 3: 비용 최적화된 아카이브 전략

#### Data Lifecycle Manager (DLM) 고급 설정
```
1. EC2 콘솔 → Lifecycle Manager → Create lifecycle policy
2. 정책 유형: EBS snapshot policy
3. 리소스 유형: Volume
4. 대상 태그: Environment=Production

5. 스케줄 설정:
   - Schedule name: "tiered-backup-schedule"
   - Frequency: Daily
   - Starting at: 02:00 UTC
   - Retention type: Age
   - Retain: 365 days

6. 고급 설정:
   - Cross-region copy: ☑
   - Target region: us-west-2
   - Copy tags: ☑
   - Encryption: ☑
   
7. 아카이브 설정:
   - Archive snapshots: ☑
   - Archive after: 90 days
   - Archive rule: 
     * Retain for: 7 years
     * Archive tier: Standard archive

8. "Create policy" 클릭
```

## 📊 실제 기업 사례 기반 백업 최적화

### 사례 1: 금융 서비스 회사 (JP Morgan 유사)
```
현황:
- 데이터 규모: 500TB (거래 데이터, 고객 정보)
- 규정 준수: 7년 보관 의무
- RTO 요구사항: 4시간 이내
- RPO 요구사항: 1시간 이내
- 현재 백업 비용: $15,000/월

최적화 전략:
1. 티어드 백업 전략:
   - 일일 백업: EBS/RDS 스냅샷 (30일)
   - 주간 백업: AWS Backup → S3 Standard-IA (1년)
   - 월간 백업: S3 Glacier Flexible (3년)
   - 연간 백업: S3 Deep Archive (7년)

2. 크로스 리전 복제:
   - 주 리전: us-east-1
   - DR 리전: us-west-2
   - 중요 데이터만 실시간 복제

3. 자동화:
   - Lambda 기반 백업 검증
   - CloudWatch 알림
   - 복구 테스트 자동화

최적화 결과:
- 일일 백업: $3,000/월 (EBS/RDS 스냅샷)
- 장기 아카이브: $1,200/월 (Glacier/Deep Archive)
- 크로스 리전: $800/월 (중요 데이터만)
- 총 비용: $5,000/월 (67% 절감)
- 규정 준수: 완벽 충족
- RTO/RPO: 요구사항 만족
```

### 사례 2: 미디어 제작 회사 (Netflix 유사)
```
현황:
- 데이터 규모: 2PB (동영상 콘텐츠, 편집 파일)
- 액세스 패턴: 신규 콘텐츠 빈번, 구 콘텐츠 드물게
- 백업 요구사항: 콘텐츠 영구 보존
- 현재 백업 비용: $50,000/월

최적화 전략:
1. 콘텐츠 분류:
   - 활성 콘텐츠: S3 Standard (6개월)
   - 인기 콘텐츠: S3 Standard-IA (2년)
   - 아카이브 콘텐츠: S3 Glacier (영구)

2. Intelligent Tiering:
   - 예측 불가능한 액세스 패턴
   - 자동 비용 최적화
   - 모니터링 비용 고려

3. 멀티파트 업로드 최적화:
   - 대용량 파일 효율적 업로드
   - 실패한 업로드 자동 정리
   - 네트워크 대역폭 최적화

최적화 결과:
- 활성 콘텐츠: $12,000/월 (S3 Standard)
- 인기 콘텐츠: $8,000/월 (S3 Standard-IA)
- 아카이브: $3,000/월 (S3 Glacier)
- Intelligent Tiering: $2,000/월 (예측 불가 콘텐츠)
- 총 비용: $25,000/월 (50% 절감)
- 콘텐츠 접근성: 향상
- 관리 복잡성: 감소
```

## 🔄 다른 AWS 서비스와의 연계 최적화

### 1. CloudFormation을 통한 백업 인프라 자동화

<svg viewBox="0 0 800 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="400" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">CloudFormation 기반 백업 인프라 자동화</text>
  
  <!-- CloudFormation -->
  <rect x="50" y="80" width="150" height="80" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="10"/>
  <text x="125" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">CloudFormation</text>
  <text x="125" y="130" text-anchor="middle" font-size="11" fill="white">IaC 템플릿</text>
  <text x="125" y="145" text-anchor="middle" font-size="11" fill="white">자동 배포</text>
  
  <!-- AWS Backup -->
  <rect x="250" y="60" width="120" height="60" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="8"/>
  <text x="310" y="85" text-anchor="middle" font-size="12" font-weight="bold" fill="white">AWS Backup</text>
  <text x="310" y="105" text-anchor="middle" font-size="10" fill="white">백업 계획</text>
  
  <!-- DLM -->
  <rect x="250" y="140" width="120" height="60" fill="#27ae60" stroke="#229954" stroke-width="2" rx="8"/>
  <text x="310" y="165" text-anchor="middle" font-size="12" font-weight="bold" fill="white">DLM</text>
  <text x="310" y="185" text-anchor="middle" font-size="10" fill="white">스냅샷 관리</text>
  
  <!-- S3 Lifecycle -->
  <rect x="250" y="220" width="120" height="60" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="8"/>
  <text x="310" y="245" text-anchor="middle" font-size="12" font-weight="bold" fill="white">S3 Lifecycle</text>
  <text x="310" y="265" text-anchor="middle" font-size="10" fill="white">아카이브 정책</text>
  
  <!-- IAM Roles -->
  <rect x="250" y="300" width="120" height="60" fill="#9b59b6" stroke="#8e44ad" stroke-width="2" rx="8"/>
  <text x="310" y="325" text-anchor="middle" font-size="12" font-weight="bold" fill="white">IAM Roles</text>
  <text x="310" y="345" text-anchor="middle" font-size="10" fill="white">권한 관리</text>
  
  <!-- 모니터링 -->
  <rect x="420" y="80" width="150" height="80" fill="#34495e" stroke="#2c3e50" stroke-width="2" rx="10"/>
  <text x="495" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">모니터링</text>
  <text x="495" y="130" text-anchor="middle" font-size="11" fill="white">CloudWatch</text>
  <text x="495" y="145" text-anchor="middle" font-size="11" fill="white">SNS 알림</text>
  
  <!-- 자동화 결과 -->
  <rect x="620" y="80" width="150" height="280" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="1" rx="10"/>
  <text x="695" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="#2c3e50">자동화 효과</text>
  
  <text x="630" y="130" font-size="11" fill="#27ae60">✓ 일관된 백업 정책</text>
  <text x="630" y="150" font-size="11" fill="#27ae60">✓ 인적 오류 제거</text>
  <text x="630" y="170" font-size="11" fill="#27ae60">✓ 규정 준수 보장</text>
  <text x="630" y="190" font-size="11" fill="#27ae60">✓ 비용 투명성</text>
  <text x="630" y="210" font-size="11" fill="#27ae60">✓ 신속한 배포</text>
  <text x="630" y="230" font-size="11" fill="#27ae60">✓ 버전 관리</text>
  <text x="630" y="250" font-size="11" fill="#27ae60">✓ 롤백 가능</text>
  
  <text x="695" y="280" text-anchor="middle" font-size="12" font-weight="bold" fill="#e74c3c">관리 비용</text>
  <text x="695" y="300" text-anchor="middle" font-size="11" fill="#e74c3c">90% 절감</text>
  
  <text x="695" y="330" text-anchor="middle" font-size="12" font-weight="bold" fill="#3498db">배포 시간</text>
  <text x="695" y="350" text-anchor="middle" font-size="11" fill="#3498db">95% 단축</text>
  
  <!-- 연결선 -->
  <defs>
    <marker id="autoArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#34495e"/>
    </marker>
  </defs>
  
  <line x1="200" y1="120" x2="250" y2="90" stroke="#34495e" stroke-width="2" marker-end="url(#autoArrow)"/>
  <line x1="200" y1="120" x2="250" y2="170" stroke="#34495e" stroke-width="2" marker-end="url(#autoArrow)"/>
  <line x1="200" y1="120" x2="250" y2="250" stroke="#34495e" stroke-width="2" marker-end="url(#autoArrow)"/>
  <line x1="200" y1="120" x2="250" y2="330" stroke="#34495e" stroke-width="2" marker-end="url(#autoArrow)"/>
  <line x1="370" y1="180" x2="420" y2="120" stroke="#34495e" stroke-width="2" marker-end="url(#autoArrow)"/>
</svg>

#### CloudFormation 템플릿 예시
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Automated Backup Infrastructure'

Parameters:
  Environment:
    Type: String
    Default: Production
    AllowedValues: [Development, Staging, Production]
  
  BackupRetentionDays:
    Type: Number
    Default: 30
    Description: 'Backup retention period in days'

Resources:
  # AWS Backup Plan
  BackupPlan:
    Type: AWS::Backup::BackupPlan
    Properties:
      BackupPlan:
        BackupPlanName: !Sub '${Environment}-backup-plan'
        BackupPlanRule:
          - RuleName: 'DailyBackupRule'
            TargetBackupVault: 'default'
            ScheduleExpression: 'cron(0 2 ? * * *)'
            StartWindowMinutes: 60
            CompletionWindowMinutes: 120
            Lifecycle:
              DeleteAfterDays: !Ref BackupRetentionDays
              MoveToColdStorageAfterDays: 7
            CopyActions:
              - DestinationBackupVaultArn: !Sub 
                  - 'arn:aws:backup:${Region}:${Account}:backup-vault:${VaultName}'
                  - Region: us-west-2
                    Account: !Ref 'AWS::AccountId'
                    VaultName: 'dr-backup-vault'
                Lifecycle:
                  DeleteAfterDays: 365

  # Backup Selection
  BackupSelection:
    Type: AWS::Backup::BackupSelection
    Properties:
      BackupPlanId: !Ref BackupPlan
      BackupSelection:
        SelectionName: !Sub '${Environment}-resources'
        IamRoleArn: !GetAtt BackupRole.Arn
        Conditions:
          StringEquals:
            'aws:ResourceTag/Environment': !Ref Environment

  # IAM Role for Backup
  BackupRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: backup.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForBackup
        - arn:aws:iam::aws:policy/service-role/AWSBackupServiceRolePolicyForRestores

  # CloudWatch Alarm for Backup Failures
  BackupFailureAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: !Sub '${Environment}-backup-failures'
      AlarmDescription: 'Alert when backup jobs fail'
      MetricName: 'NumberOfBackupJobsFailed'
      Namespace: 'AWS/Backup'
      Statistic: Sum
      Period: 86400
      EvaluationPeriods: 1
      Threshold: 1
      ComparisonOperator: GreaterThanOrEqualToThreshold
      AlarmActions:
        - !Ref BackupNotificationTopic

  # SNS Topic for Notifications
  BackupNotificationTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: !Sub '${Environment}-backup-notifications'
      DisplayName: 'Backup Status Notifications'

Outputs:
  BackupPlanId:
    Description: 'Backup Plan ID'
    Value: !Ref BackupPlan
    Export:
      Name: !Sub '${AWS::StackName}-BackupPlanId'
```

### 2. Lambda를 통한 백업 비용 최적화 자동화

#### 백업 비용 분석 및 최적화 Lambda 함수
```python
import boto3
import json
from datetime import datetime, timedelta

def lambda_handler(event, context):
    """
    백업 비용 분석 및 최적화 권장사항 생성
    """
    backup_client = boto3.client('backup')
    s3_client = boto3.client('s3')
    cloudwatch = boto3.client('cloudwatch')
    
    try:
        # 백업 작업 분석
        backup_jobs = backup_client.list_backup_jobs(
            ByCreationDateAfter=datetime.now() - timedelta(days=30),
            ByCreationDateBefore=datetime.now()
        )
        
        total_backup_size = 0
        backup_costs = {}
        
        for job in backup_jobs['BackupJobs']:
            if job['State'] == 'COMPLETED':
                backup_size = job.get('BackupSizeInBytes', 0) / (1024**3)  # GB
                resource_type = job['ResourceType']
                
                total_backup_size += backup_size
                
                if resource_type not in backup_costs:
                    backup_costs[resource_type] = {'size': 0, 'cost': 0}
                
                backup_costs[resource_type]['size'] += backup_size
                
                # 리소스 유형별 비용 계산
                if resource_type == 'EBS':
                    backup_costs[resource_type]['cost'] += backup_size * 0.05
                elif resource_type == 'RDS':
                    backup_costs[resource_type]['cost'] += backup_size * 0.095
                else:
                    backup_costs[resource_type]['cost'] += backup_size * 0.05
        
        # S3 스토리지 분석
        s3_costs = analyze_s3_storage_costs(s3_client)
        
        # 최적화 권장사항 생성
        recommendations = generate_optimization_recommendations(
            backup_costs, s3_costs, total_backup_size
        )
        
        # CloudWatch 메트릭 전송
        send_metrics_to_cloudwatch(cloudwatch, backup_costs, total_backup_size)
        
        # 결과 반환
        return {
            'statusCode': 200,
            'body': json.dumps({
                'total_backup_size_gb': total_backup_size,
                'monthly_backup_costs': backup_costs,
                's3_storage_costs': s3_costs,
                'optimization_recommendations': recommendations,
                'potential_savings': calculate_potential_savings(recommendations)
            }, default=str)
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }

def analyze_s3_storage_costs(s3_client):
    """S3 스토리지 비용 분석"""
    s3_costs = {}
    
    try:
        buckets = s3_client.list_buckets()
        
        for bucket in buckets['Buckets']:
            bucket_name = bucket['Name']
            
            # 버킷 메트릭 조회 (CloudWatch 통해)
            cloudwatch = boto3.client('cloudwatch')
            
            # 스토리지 클래스별 사용량 조회
            storage_metrics = cloudwatch.get_metric_statistics(
                Namespace='AWS/S3',
                MetricName='BucketSizeBytes',
                Dimensions=[
                    {'Name': 'BucketName', 'Value': bucket_name},
                    {'Name': 'StorageType', 'Value': 'StandardStorage'}
                ],
                StartTime=datetime.now() - timedelta(days=1),
                EndTime=datetime.now(),
                Period=86400,
                Statistics=['Average']
            )
            
            if storage_metrics['Datapoints']:
                size_bytes = storage_metrics['Datapoints'][0]['Average']
                size_gb = size_bytes / (1024**3)
                
                s3_costs[bucket_name] = {
                    'size_gb': size_gb,
                    'monthly_cost': size_gb * 0.023  # Standard 요금
                }
    
    except Exception as e:
        print(f"S3 분석 오류: {e}")
    
    return s3_costs

def generate_optimization_recommendations(backup_costs, s3_costs, total_size):
    """최적화 권장사항 생성"""
    recommendations = []
    
    # 백업 보존 기간 최적화
    if total_size > 1000:  # 1TB 이상
        recommendations.append({
            'type': 'retention_optimization',
            'description': '백업 보존 기간을 30일에서 14일로 단축',
            'potential_savings': total_size * 0.05 * 0.5,  # 50% 절약
            'priority': 'high'
        })
    
    # S3 스토리지 클래스 최적화
    for bucket, data in s3_costs.items():
        if data['size_gb'] > 100:  # 100GB 이상
            recommendations.append({
                'type': 'storage_class_optimization',
                'description': f'{bucket}: Standard → Standard-IA 전환',
                'potential_savings': data['size_gb'] * (0.023 - 0.0125),
                'priority': 'medium'
            })
    
    # 크로스 리전 백업 최적화
    if len(backup_costs) > 2:
        recommendations.append({
            'type': 'cross_region_optimization',
            'description': '중요 데이터만 크로스 리전 백업',
            'potential_savings': total_size * 0.02 * 0.7,  # 70% 데이터 제외
            'priority': 'medium'
        })
    
    return recommendations

def calculate_potential_savings(recommendations):
    """잠재적 절약액 계산"""
    total_savings = sum(rec.get('potential_savings', 0) for rec in recommendations)
    return {
        'monthly_savings': total_savings,
        'annual_savings': total_savings * 12
    }

def send_metrics_to_cloudwatch(cloudwatch, backup_costs, total_size):
    """CloudWatch 메트릭 전송"""
    try:
        cloudwatch.put_metric_data(
            Namespace='Backup/CostOptimization',
            MetricData=[
                {
                    'MetricName': 'TotalBackupSize',
                    'Value': total_size,
                    'Unit': 'Count'
                },
                {
                    'MetricName': 'MonthlyBackupCost',
                    'Value': sum(cost['cost'] for cost in backup_costs.values()),
                    'Unit': 'None'
                }
            ]
        )
    except Exception as e:
        print(f"메트릭 전송 오류: {e}")
```

## 🎯 SAA-C03 시험 대비 실전 문제

### 문제 1 (선다형)
**HealthcareCorp**는 의료 데이터를 관리하며 다음 요구사항이 있습니다:
- **규정 준수**: HIPAA 준수, 30년 보관 의무
- **데이터 규모**: 월 10TB 증가
- **액세스 패턴**: 첫 2년은 가끔 액세스, 이후는 거의 접근 안 함
- **복구 요구사항**: 감사 시 48시간 내 복구 가능
- **비용 목표**: 장기 보관 비용 최소화

가장 비용 효율적인 백업 및 아카이브 전략은?

A) 모든 데이터를 S3 Standard에 저장하고 Glacier로 수명 주기 전환
B) 2년간 S3 Standard-IA, 이후 Glacier Deep Archive로 전환
C) AWS Backup으로 EBS 스냅샷 생성 후 크로스 리전 복제
D) 2년간 S3 Glacier Instant Retrieval, 이후 Deep Archive로 전환

### 문제 2 (복수 응답형)
**MediaProduction**은 영상 제작 회사로 다음과 같은 백업 전략을 구현하려 합니다:
- **원본 데이터**: 4K 영상 파일 (월 50TB)
- **3-2-1 백업 규칙**: 완벽한 데이터 보호 필요
- **비용 제약**: 백업 비용을 현재의 50% 수준으로 절감
- **복구 시간**: 프로젝트 파일은 즉시, 아카이브는 12시간 내

3-2-1 백업 전략 구현을 위한 최적 구성을 선택하세요. (2개 선택)

A) 복사본 1: EBS 스냅샷 (로컬 백업)
B) 복사본 2: S3 Standard-IA (다른 미디어)
C) 복사본 3: 크로스 리전 S3 Glacier (오프사이트)
D) 모든 복사본을 동일한 스토리지 클래스로 구성
E) AWS Storage Gateway를 통한 하이브리드 백업

### 문제 3 (선다형)
**StartupTech**는 개발 중인 SaaS 애플리케이션의 백업 전략을 수립하려 합니다:
- **현재 데이터**: 500GB (RDS + EBS)
- **성장률**: 월 20% 데이터 증가 예상
- **예산**: 월 백업 비용 $100 이하
- **복구 요구사항**: RTO 2시간, RPO 1시간
- **규정 준수**: 1년 보관 의무

가장 적합한 백업 솔루션은?

A) AWS Backup으로 모든 리소스 통합 관리
B) 개별 서비스별 네이티브 백업 기능 사용
C) 써드파티 백업 솔루션 도입
D) 수동 백업으로 비용 절감

**정답 및 해설은 별도 파일에서 확인하세요: [quiz-answers-day2.md](quiz-answers-day2.md)**

### 3. AWS DataSync + 온프레미스 백업 최적화

#### 하이브리드 백업 전략 구현
```python
import boto3
import json
from datetime import datetime, timedelta

def optimize_datasync_backup():
    """
    DataSync를 통한 온프레미스 데이터 백업 최적화
    """
    datasync = boto3.client('datasync')
    s3 = boto3.client('s3')
    
    try:
        # 실행 중인 DataSync 작업 조회
        tasks = datasync.list_tasks()
        
        optimization_results = []
        
        for task in tasks['Tasks']:
            task_arn = task['TaskArn']
            
            # 작업 실행 기록 조회
            executions = datasync.list_task_executions(
                TaskArn=task_arn,
                MaxResults=10
            )
            
            if executions['TaskExecutions']:
                latest_execution = executions['TaskExecutions'][0]
                
                # 전송 데이터량 분석
                bytes_transferred = latest_execution.get('BytesTransferred', 0)
                duration = latest_execution.get('Result', {}).get('TotalDuration', 0)
                
                if bytes_transferred > 0:
                    # 데이터 특성에 따른 스토리지 클래스 최적화
                    destination_arn = task['DestinationLocationArn']
                    
                    if 's3' in destination_arn:
                        # S3 대상인 경우 스토리지 클래스 최적화
                        bucket_name = extract_bucket_name(destination_arn)
                        
                        optimization = analyze_backup_data_pattern(
                            bucket_name, bytes_transferred
                        )
                        
                        if optimization:
                            optimization_results.append({
                                'task_arn': task_arn,
                                'bytes_transferred': bytes_transferred,
                                'current_cost': calculate_current_backup_cost(bytes_transferred),
                                'optimized_cost': optimization['optimized_cost'],
                                'savings': optimization['monthly_savings'],
                                'recommended_strategy': optimization['strategy']
                            })
        
        return {
            'total_tasks': len(tasks['Tasks']),
            'optimization_opportunities': len(optimization_results),
            'total_monthly_savings': sum(opt['savings'] for opt in optimization_results),
            'recommendations': optimization_results
        }
        
    except Exception as e:
        print(f"DataSync 최적화 오류: {e}")
        return None

def analyze_backup_data_pattern(bucket_name, data_size_bytes):
    """
    백업 데이터 패턴 분석 및 최적화 전략 수립
    """
    s3 = boto3.client('s3')
    
    try:
        # 버킷의 객체 액세스 패턴 분석
        objects = s3.list_objects_v2(Bucket=bucket_name, MaxKeys=100)
        
        if 'Contents' not in objects:
            return None
        
        # 최근 액세스 패턴 분석
        recent_access_count = 0
        total_objects = len(objects['Contents'])
        
        for obj in objects['Contents']:
            last_modified = obj['LastModified']
            days_old = (datetime.now(last_modified.tzinfo) - last_modified).days
            
            if days_old < 30:  # 최근 30일 내 수정된 객체
                recent_access_count += 1
        
        access_ratio = recent_access_count / total_objects if total_objects > 0 else 0
        data_size_gb = data_size_bytes / (1024**3)
        
        # 액세스 패턴에 따른 최적화 전략
        if access_ratio > 0.5:  # 50% 이상이 최근 데이터
            # 활성 백업 데이터
            strategy = {
                'primary_class': 'STANDARD_IA',
                'lifecycle_transitions': [
                    {'days': 90, 'class': 'GLACIER_IR'},
                    {'days': 365, 'class': 'GLACIER'},
                    {'days': 2555, 'class': 'DEEP_ARCHIVE'}
                ]
            }
        elif access_ratio > 0.1:  # 10-50%가 최근 데이터
            # 혼합 백업 데이터
            strategy = {
                'primary_class': 'GLACIER_IR',
                'lifecycle_transitions': [
                    {'days': 180, 'class': 'GLACIER'},
                    {'days': 1095, 'class': 'DEEP_ARCHIVE'}
                ]
            }
        else:  # 10% 미만이 최근 데이터
            # 아카이브 백업 데이터
            strategy = {
                'primary_class': 'GLACIER',
                'lifecycle_transitions': [
                    {'days': 365, 'class': 'DEEP_ARCHIVE'}
                ]
            }
        
        # 비용 계산
        current_cost = data_size_gb * 0.023  # Standard 비용
        optimized_cost = calculate_optimized_cost(data_size_gb, strategy)
        
        return {
            'strategy': strategy,
            'current_cost': current_cost,
            'optimized_cost': optimized_cost,
            'monthly_savings': current_cost - optimized_cost,
            'access_ratio': access_ratio
        }
        
    except Exception as e:
        print(f"데이터 패턴 분석 오류: {e}")
        return None
```

## 💡 실무 팁

### 백업 전략 설계 원칙
1. **RTO/RPO 정의**: 비즈니스 요구사항에 맞는 복구 목표 설정
2. **비용 vs 위험**: 백업 비용과 데이터 손실 위험의 균형점 찾기
3. **자동화 우선**: 인적 오류 방지를 위한 자동화 구현
4. **정기 테스트**: 백업 복구 테스트로 실효성 검증

### 비용 최적화 체크리스트
1. **보존 기간 최적화**: 비즈니스 요구사항에 맞는 최소 보존 기간
2. **스토리지 클래스 활용**: 액세스 패턴에 따른 적절한 클래스 선택
3. **중복 제거**: 불필요한 백업 정리 및 중복 데이터 제거
4. **모니터링**: 백업 비용 추적 및 이상 징후 감지

### 백업 아카이브 Best Practices

#### 1. 데이터 분류 및 보존 정책
```
데이터 중요도별 분류:
- Critical (Tier 1): 즉시 복구 필요, 다중 백업
- Important (Tier 2): 4시간 내 복구, 표준 백업
- Standard (Tier 3): 24시간 내 복구, 경제적 백업
- Archive (Tier 4): 장기 보관, 최저 비용

보존 기간 정책:
- 운영 데이터: 30일 (Standard-IA)
- 규정 준수: 7년 (Glacier → Deep Archive)
- 히스토리 데이터: 영구 (Deep Archive)
```

#### 2. 3-2-1 백업 규칙 구현
```
3개 복사본:
- 원본 데이터 (운영 환경)
- 로컬 백업 (동일 리전)
- 원격 백업 (다른 리전)

2개 다른 미디어:
- 블록 스토리지 (EBS 스냅샷)
- 객체 스토리지 (S3)

1개 오프사이트:
- 크로스 리전 복제
- 물리적으로 분리된 위치
```

#### 3. 자동화 및 모니터링
```
백업 자동화:
- AWS Backup 중앙 관리
- Lambda 기반 커스텀 로직
- CloudFormation 인프라 코드

모니터링 및 알림:
- 백업 성공/실패 알림
- 비용 임계값 초과 알림
- 복구 테스트 결과 리포트
- 규정 준수 상태 대시보드
```

---

## 🔗 AWS 공식 문서 참고 자료

### AWS 백업 서비스 공식 가이드
- [AWS Backup 개요](https://docs.aws.amazon.com/aws-backup/latest/devguide/whatisbackup.html)
- [EBS 스냅샷](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)
- [RDS 백업](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [Data Lifecycle Manager](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/snapshot-lifecycle.html)
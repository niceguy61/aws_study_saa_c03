# Day 2-2: S3 수명 주기 정책

## 🎯 학습 목표
- S3 수명 주기 정책의 동작 원리와 규칙 설정 완전 이해
- 자동화된 데이터 아카이빙을 통한 비용 절감 전략 수립
- 멀티파트 업로드 정리 및 불완전한 업로드 관리 방법 습득
- 실제 비즈니스 시나리오에 맞는 수명 주기 정책 설계

## 📚 S3 수명 주기 정책 개념

### 1. 수명 주기 정책이란?
> **비유**: 자동 정리 시스템 - 시간이 지나면 자동으로 물건을 정리하고 보관하는 시스템

<svg viewBox="0 0 900 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="900" height="400" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="450" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">S3 수명 주기 정책 자동 전환 흐름</text>
  
  <!-- 타임라인 -->
  <line x1="50" y1="100" x2="850" y2="100" stroke="#34495e" stroke-width="3"/>
  
  <!-- 시간 마커 -->
  <circle cx="50" cy="100" r="5" fill="#e74c3c"/>
  <circle cx="200" cy="100" r="5" fill="#f39c12"/>
  <circle cx="350" cy="100" r="5" fill="#3498db"/>
  <circle cx="500" cy="100" r="5" fill="#9b59b6"/>
  <circle cx="650" cy="100" r="5" fill="#e91e63"/>
  <circle cx="800" cy="100" r="5" fill="#95a5a6"/>
  
  <!-- 시간 레이블 -->
  <text x="50" y="85" text-anchor="middle" font-size="12" fill="#2c3e50">0일</text>
  <text x="200" y="85" text-anchor="middle" font-size="12" fill="#2c3e50">30일</text>
  <text x="350" y="85" text-anchor="middle" font-size="12" fill="#2c3e50">90일</text>
  <text x="500" y="85" text-anchor="middle" font-size="12" fill="#2c3e50">180일</text>
  <text x="650" y="85" text-anchor="middle" font-size="12" fill="#2c3e50">365일</text>
  <text x="800" y="85" text-anchor="middle" font-size="12" fill="#2c3e50">7년</text>
  
  <!-- 스토리지 클래스 박스 -->
  <!-- Standard -->
  <rect x="50" y="130" width="140" height="80" fill="#e8f5e8" stroke="#27ae60" stroke-width="2" rx="8"/>
  <text x="120" y="155" text-anchor="middle" font-size="14" font-weight="bold" fill="#27ae60">Standard</text>
  <text x="120" y="175" text-anchor="middle" font-size="11" fill="#27ae60">$0.023/GB</text>
  <text x="120" y="190" text-anchor="middle" font-size="10" fill="#27ae60">빈번한 액세스</text>
  <text x="120" y="205" text-anchor="middle" font-size="10" fill="#27ae60">밀리초 검색</text>
  
  <!-- Standard-IA -->
  <rect x="200" y="230" width="140" height="80" fill="#fff3e0" stroke="#f39c12" stroke-width="2" rx="8"/>
  <text x="270" y="255" text-anchor="middle" font-size="14" font-weight="bold" fill="#f39c12">Standard-IA</text>
  <text x="270" y="275" text-anchor="middle" font-size="11" fill="#f39c12">$0.0125/GB</text>
  <text x="270" y="290" text-anchor="middle" font-size="10" fill="#f39c12">가끔 액세스</text>
  <text x="270" y="305" text-anchor="middle" font-size="10" fill="#f39c12">30일 최소 저장</text>
  
  <!-- Glacier IR -->
  <rect x="350" y="130" width="140" height="80" fill="#e3f2fd" stroke="#3498db" stroke-width="2" rx="8"/>
  <text x="420" y="155" text-anchor="middle" font-size="14" font-weight="bold" fill="#3498db">Glacier IR</text>
  <text x="420" y="175" text-anchor="middle" font-size="11" fill="#3498db">$0.004/GB</text>
  <text x="420" y="190" text-anchor="middle" font-size="10" fill="#3498db">분기별 액세스</text>
  <text x="420" y="205" text-anchor="middle" font-size="10" fill="#3498db">90일 최소 저장</text>
  
  <!-- Glacier Flexible -->
  <rect x="500" y="230" width="140" height="80" fill="#f3e5f5" stroke="#9b59b6" stroke-width="2" rx="8"/>
  <text x="570" y="255" text-anchor="middle" font-size="14" font-weight="bold" fill="#9b59b6">Glacier</text>
  <text x="570" y="275" text-anchor="middle" font-size="11" fill="#9b59b6">$0.0036/GB</text>
  <text x="570" y="290" text-anchor="middle" font-size="10" fill="#9b59b6">연 1-2회 액세스</text>
  <text x="570" y="305" text-anchor="middle" font-size="10" fill="#9b59b6">1분-12시간 검색</text>
  
  <!-- Deep Archive -->
  <rect x="650" y="130" width="140" height="80" fill="#fce4ec" stroke="#e91e63" stroke-width="2" rx="8"/>
  <text x="720" y="155" text-anchor="middle" font-size="14" font-weight="bold" fill="#e91e63">Deep Archive</text>
  <text x="720" y="175" text-anchor="middle" font-size="11" fill="#e91e63">$0.00099/GB</text>
  <text x="720" y="190" text-anchor="middle" font-size="10" fill="#e91e63">장기 아카이브</text>
  <text x="720" y="205" text-anchor="middle" font-size="10" fill="#e91e63">12-48시간 검색</text>
  
  <!-- 삭제 -->
  <rect x="800" y="230" width="80" height="60" fill="#ecf0f1" stroke="#95a5a6" stroke-width="2" rx="8"/>
  <text x="840" y="255" text-anchor="middle" font-size="14" font-weight="bold" fill="#95a5a6">삭제</text>
  <text x="840" y="275" text-anchor="middle" font-size="10" fill="#95a5a6">자동 만료</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="arrow" markerWidth="12" markerHeight="8" refX="10" refY="4" orient="auto">
      <polygon points="0 0, 12 4, 0 8" fill="#e74c3c"/>
    </marker>
  </defs>
  
  <path d="M 190 170 Q 195 200 200 255" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <path d="M 340 270 Q 345 200 350 170" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <path d="M 490 170 Q 495 200 500 255" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <path d="M 640 270 Q 645 200 650 170" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <path d="M 790 170 Q 795 200 800 255" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  
  <!-- 비용 절감 표시 -->
  <text x="450" y="360" text-anchor="middle" font-size="16" font-weight="bold" fill="#27ae60">자동 전환으로 최대 96% 비용 절감 달성</text>
  <text x="450" y="380" text-anchor="middle" font-size="12" fill="#7f8c8d">($0.023/GB → $0.00099/GB)</text>
</svg>

#### 핵심 기능
- **자동 전환**: 시간 경과에 따른 스토리지 클래스 자동 변경
- **자동 삭제**: 지정된 기간 후 객체 자동 삭제
- **비용 최적화**: 수동 관리 없이 자동으로 비용 절감
- **규정 준수**: 데이터 보존 정책 자동 적용

## 🏗️ AWS 콘솔에서 수명 주기 정책 설정

### 실습 1: 기본 수명 주기 정책 생성

#### 1단계: 수명 주기 규칙 생성
```
1. S3 콘솔 → 버킷 선택
2. "Management" 탭 클릭
3. "Create lifecycle rule" 클릭
4. 규칙 기본 정보 입력:
   - Rule name: "log-archiving-policy"
   - Choose rule scope: "Limit the scope with filters"
   - Prefix: "logs/"
   - Tags (선택사항): Environment=Production
```

#### 2단계: 전환 액션 설정
```
5. Lifecycle rule actions 선택:
   ☑ Transition current versions of objects between storage classes
   ☑ Transition noncurrent versions of objects between storage classes
   ☑ Expire current versions of objects
   ☑ Delete expired object delete markers or incomplete multipart uploads

6. Transition current versions 설정:
   - Days after object creation: 30
   - Storage class transition: Standard-IA
   
   - Days after object creation: 90  
   - Storage class transition: Glacier Instant Retrieval
   
   - Days after object creation: 365
   - Storage class transition: Glacier Flexible Retrieval
   
   - Days after object creation: 2555 (7년)
   - Storage class transition: Glacier Deep Archive
```

#### 3단계: 만료 설정
```
7. Expire current versions 설정:
   - Days after object creation: 3650 (10년)
   
8. Delete incomplete multipart uploads:
   - Days after initiation: 7

9. "Create rule" 클릭
```

### 실습 2: 버전 관리 환경에서의 수명 주기 정책

<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="500" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">버전 관리 환경에서의 수명 주기 정책</text>
  
  <!-- 현재 버전 섹션 -->
  <rect x="50" y="60" width="700" height="180" fill="#e8f5e8" stroke="#27ae60" stroke-width="2" rx="10"/>
  <text x="70" y="85" font-size="16" font-weight="bold" fill="#27ae60">현재 버전 (Current Versions)</text>
  
  <!-- 현재 버전 타임라인 -->
  <line x1="80" y1="120" x2="720" y2="120" stroke="#27ae60" stroke-width="2"/>
  
  <!-- 현재 버전 단계들 -->
  <circle cx="120" cy="120" r="8" fill="#27ae60"/>
  <text x="120" y="110" text-anchor="middle" font-size="10" fill="#27ae60">0일</text>
  <text x="120" y="140" text-anchor="middle" font-size="11" fill="#27ae60">Standard</text>
  
  <circle cx="250" cy="120" r="8" fill="#f39c12"/>
  <text x="250" y="110" text-anchor="middle" font-size="10" fill="#f39c12">30일</text>
  <text x="250" y="140" text-anchor="middle" font-size="11" fill="#f39c12">Standard-IA</text>
  
  <circle cx="380" cy="120" r="8" fill="#3498db"/>
  <text x="380" y="110" text-anchor="middle" font-size="10" fill="#3498db">90일</text>
  <text x="380" y="140" text-anchor="middle" font-size="11" fill="#3498db">Glacier IR</text>
  
  <circle cx="510" cy="120" r="8" fill="#9b59b6"/>
  <text x="510" y="110" text-anchor="middle" font-size="10" fill="#9b59b6">365일</text>
  <text x="510" y="140" text-anchor="middle" font-size="11" fill="#9b59b6">Glacier</text>
  
  <circle cx="640" cy="120" r="8" fill="#e74c3c"/>
  <text x="640" y="110" text-anchor="middle" font-size="10" fill="#e74c3c">3650일</text>
  <text x="640" y="140" text-anchor="middle" font-size="11" fill="#e74c3c">삭제</text>
  
  <!-- 이전 버전 섹션 -->
  <rect x="50" y="260" width="700" height="180" fill="#fff3e0" stroke="#f39c12" stroke-width="2" rx="10"/>
  <text x="70" y="285" font-size="16" font-weight="bold" fill="#f39c12">이전 버전 (Noncurrent Versions)</text>
  
  <!-- 이전 버전 타임라인 -->
  <line x1="80" y1="320" x2="720" y2="320" stroke="#f39c12" stroke-width="2"/>
  
  <!-- 이전 버전 단계들 -->
  <circle cx="150" cy="320" r="8" fill="#f39c12"/>
  <text x="150" y="310" text-anchor="middle" font-size="10" fill="#f39c12">30일</text>
  <text x="150" y="340" text-anchor="middle" font-size="11" fill="#f39c12">Standard-IA</text>
  
  <circle cx="300" cy="320" r="8" fill="#3498db"/>
  <text x="300" y="310" text-anchor="middle" font-size="10" fill="#3498db">90일</text>
  <text x="300" y="340" text-anchor="middle" font-size="11" fill="#3498db">Glacier</text>
  
  <circle cx="450" cy="320" r="8" fill="#e74c3c"/>
  <text x="450" y="310" text-anchor="middle" font-size="10" fill="#e74c3c">365일</text>
  <text x="450" y="340" text-anchor="middle" font-size="11" fill="#e74c3c">삭제</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="greenArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#27ae60"/>
    </marker>
    <marker id="orangeArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#f39c12"/>
    </marker>
  </defs>
  
  <!-- 현재 버전 화살표 -->
  <line x1="128" y1="120" x2="242" y2="120" stroke="#27ae60" stroke-width="2" marker-end="url(#greenArrow)"/>
  <line x1="258" y1="120" x2="372" y2="120" stroke="#27ae60" stroke-width="2" marker-end="url(#greenArrow)"/>
  <line x1="388" y1="120" x2="502" y2="120" stroke="#27ae60" stroke-width="2" marker-end="url(#greenArrow)"/>
  <line x1="518" y1="120" x2="632" y2="120" stroke="#27ae60" stroke-width="2" marker-end="url(#greenArrow)"/>
  
  <!-- 이전 버전 화살표 -->
  <line x1="158" y1="320" x2="292" y2="320" stroke="#f39c12" stroke-width="2" marker-end="url(#orangeArrow)"/>
  <line x1="308" y1="320" x2="442" y2="320" stroke="#f39c12" stroke-width="2" marker-end="url(#orangeArrow)"/>
  
  <!-- 비용 절감 효과 -->
  <text x="400" y="470" text-anchor="middle" font-size="14" font-weight="bold" fill="#e74c3c">이전 버전 관리로 추가 30-50% 비용 절감</text>
</svg>

#### 버전 관리 수명 주기 정책 설정
```
1. S3 콘솔에서 버전 관리가 활성화된 버킷 선택
2. "Management" → "Create lifecycle rule"
3. 규칙 설정:
   - Rule name: "versioned-document-policy"
   - Scope: "Apply to all objects in the bucket"

4. Current versions 전환:
   - 30일 → Standard-IA
   - 90일 → Glacier IR
   - 365일 → Glacier Flexible

5. Noncurrent versions 전환:
   - 30일 → Standard-IA  
   - 90일 → Glacier Flexible
   - 365일 → 삭제

6. 추가 설정:
   - Delete expired object delete markers: ☑
   - Delete incomplete multipart uploads after 7 days: ☑
```

### 실습 3: 태그 기반 수명 주기 정책

#### 고급 필터링 설정
```
1. 새 수명 주기 규칙 생성
2. Rule scope: "Limit the scope with filters"
3. Filter type: "Object tags"
4. 태그 조건 설정:
   - Key: "DataType", Value: "Archive"
   - Key: "Department", Value: "Finance"
   
5. 전환 정책:
   - 1일 → Glacier Flexible Retrieval (즉시 아카이브)
   - 2555일 → Deep Archive
   - 3650일 → 삭제
```

## 📊 실제 기업 사례 기반 수명 주기 전략

### 사례 1: 로그 관리 시스템 (Airbnb 유사)
```
요구사항:
- 웹 서버 로그 (일 100GB 생성)
- 최근 30일: 빈번한 분석 (Standard)
- 30-90일: 가끔 분석 (Standard-IA)  
- 90일-1년: 규정 준수용 보관 (Glacier IR)
- 1년 이상: 장기 아카이브 (Deep Archive)
- 3년 후: 자동 삭제

수명 주기 정책:
Day 0-30: Standard ($0.023/GB)
Day 30-90: Standard-IA ($0.0125/GB)
Day 90-365: Glacier IR ($0.004/GB)
Day 365+: Deep Archive ($0.00099/GB)
Day 1095: 삭제

비용 효과:
- 기존 (Standard 전체): $690/월
- 최적화 후: $180/월
- 절약률: 74%
- 연간 절약: $6,120
```

### 사례 2: 백업 시스템 (Dropbox 유사)
```
요구사항:
- 데이터베이스 백업 (일 50GB)
- 최근 7일: 즉시 복구 가능 (Standard)
- 7-30일: 빠른 복구 필요 (Standard-IA)
- 30일-1년: 재해 복구용 (Glacier IR)
- 1년 이상: 규정 준수 (Deep Archive)
- 5년 후: 자동 삭제

수명 주기 정책:
Day 0-7: Standard
Day 7-30: Standard-IA  
Day 30-365: Glacier IR
Day 365+: Deep Archive
Day 1825: 삭제

비용 효과:
- 기존: $345/월
- 최적화 후: $95/월
- 절약률: 72%
- 연간 절약: $3,000
```

## 🔄 다른 AWS 서비스와의 연계 최적화

### 1. CloudWatch Events + Lambda 자동화

<svg viewBox="0 0 800 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="400" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">S3 수명 주기 자동화 아키텍처</text>
  
  <!-- S3 버킷 -->
  <rect x="50" y="80" width="120" height="80" fill="#27ae60" stroke="#229954" stroke-width="2" rx="10"/>
  <text x="110" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">S3 Bucket</text>
  <text x="110" y="130" text-anchor="middle" font-size="11" fill="white">객체 업로드</text>
  <text x="110" y="145" text-anchor="middle" font-size="11" fill="white">수명주기 정책</text>
  
  <!-- CloudWatch Events -->
  <rect x="220" y="80" width="120" height="80" fill="#3498db" stroke="#2980b9" stroke-width="2" rx="10"/>
  <text x="280" y="105" text-anchor="middle" font-size="14" font-weight="bold" fill="white">CloudWatch</text>
  <text x="280" y="120" text-anchor="middle" font-size="14" font-weight="bold" fill="white">Events</text>
  <text x="280" y="140" text-anchor="middle" font-size="11" fill="white">이벤트 감지</text>
  <text x="280" y="155" text-anchor="middle" font-size="11" fill="white">스케줄 실행</text>
  
  <!-- Lambda 함수 -->
  <rect x="390" y="80" width="120" height="80" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="10"/>
  <text x="450" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">Lambda</text>
  <text x="450" y="130" text-anchor="middle" font-size="11" fill="white">정책 최적화</text>
  <text x="450" y="145" text-anchor="middle" font-size="11" fill="white">비용 분석</text>
  
  <!-- SNS 알림 -->
  <rect x="560" y="80" width="120" height="80" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="10"/>
  <text x="620" y="110" text-anchor="middle" font-size="14" font-weight="bold" fill="white">SNS</text>
  <text x="620" y="130" text-anchor="middle" font-size="11" fill="white">알림 발송</text>
  <text x="620" y="145" text-anchor="middle" font-size="11" fill="white">리포트 전송</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="blueArrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#3498db"/>
    </marker>
  </defs>
  
  <line x1="170" y1="120" x2="220" y2="120" stroke="#3498db" stroke-width="3" marker-end="url(#blueArrow)"/>
  <line x1="340" y1="120" x2="390" y2="120" stroke="#3498db" stroke-width="3" marker-end="url(#blueArrow)"/>
  <line x1="510" y1="120" x2="560" y2="120" stroke="#3498db" stroke-width="3" marker-end="url(#blueArrow)"/>
  
  <!-- 자동화 기능 설명 -->
  <rect x="50" y="200" width="680" height="150" fill="#ecf0f1" stroke="#bdc3c7" stroke-width="1" rx="10"/>
  <text x="70" y="225" font-size="16" font-weight="bold" fill="#2c3e50">자동화 기능</text>
  
  <text x="70" y="250" font-size="12" fill="#34495e">1. 객체 업로드 시 자동 태깅 및 분류</text>
  <text x="70" y="270" font-size="12" fill="#34495e">2. 액세스 패턴 분석 및 최적 수명주기 정책 추천</text>
  <text x="70" y="290" font-size="12" fill="#34495e">3. 비용 절감 효과 실시간 모니터링</text>
  <text x="70" y="310" font-size="12" fill="#34495e">4. 정책 위반 또는 비정상 비용 증가 시 즉시 알림</text>
  <text x="70" y="330" font-size="12" fill="#34495e">5. 월간 비용 최적화 리포트 자동 생성 및 전송</text>
  
  <!-- 비용 절감 효과 -->
  <text x="400" y="380" text-anchor="middle" font-size="14" font-weight="bold" fill="#27ae60">자동화로 관리 비용 90% 절감 + 스토리지 비용 70% 절감</text>
</svg>

#### CloudWatch Events 기반 자동화 설정
```
1. CloudWatch 콘솔 → Events → Rules
2. "Create rule" 클릭
3. Event Source 설정:
   - Event Pattern
   - Service Name: Simple Storage Service (S3)
   - Event Type: Object Level Operations
   - Specific operation(s): Object Put

4. Targets 설정:
   - Lambda function: lifecycle-optimizer
   - Configure input: Matched event

5. Lambda 함수에서 처리:
   - 객체 크기 및 유형 분석
   - 최적 수명주기 정책 적용
   - 비용 절감 효과 계산
   - SNS로 결과 알림
```

### 2. AWS Config를 통한 규정 준수 모니터링

#### Config 규칙 설정
```
1. AWS Config 콘솔 접속
2. "Rules" → "Add rule"
3. AWS 관리형 규칙 선택:
   - s3-bucket-lifecycle-configuration-enabled
   - s3-bucket-versioning-enabled

4. 규칙 파라미터 설정:
   - 최소 수명주기 정책 요구사항
   - 필수 전환 단계 정의

5. 규정 위반 시 자동 수정:
   - Auto Remediation 활성화
   - Lambda 함수로 자동 정책 적용
```

## 🎯 SAA-C03 시험 대비 실전 문제

### 문제 1 (선다형)
**DataCorp**는 로그 분석 시스템을 운영하며 다음과 같은 요구사항이 있습니다:
- **로그 데이터**: 일 500GB 생성, 압축 불가
- **액세스 패턴**: 첫 30일 빈번한 분석, 30-90일 가끔 분석, 90일 이후 거의 접근 안 함
- **규정 준수**: 2년간 보관 의무, 이후 자동 삭제
- **검색 요구사항**: 90일 이후 데이터는 12시간 내 검색 가능하면 충분
- **현재 비용**: 모든 데이터를 Standard에 저장하여 월 $8,000

가장 비용 효율적인 수명 주기 정책은?

A) 30일 후 Standard-IA, 90일 후 Glacier Instant Retrieval, 730일 후 삭제
B) 30일 후 Standard-IA, 90일 후 Glacier Flexible Retrieval, 730일 후 삭제  
C) 즉시 Intelligent Tiering 적용, 730일 후 삭제
D) 30일 후 One Zone-IA, 90일 후 Deep Archive, 730일 후 삭제

### 문제 2 (복수 응답형)
**MediaStream**은 동영상 콘텐츠 플랫폼을 운영하며 S3 버전 관리를 사용합니다. 다음 요구사항을 만족하는 수명 주기 정책을 선택하세요. (2개 선택)

- **현재 버전**: 인기 콘텐츠로 자주 액세스됨
- **이전 버전**: 편집 히스토리 보관용, 가끔 액세스
- **스토리지 최적화**: 이전 버전의 비용을 최대한 절감하고 싶음
- **멀티파트 업로드**: 실패한 업로드가 많아 정리 필요

A) 현재 버전은 30일 후 Standard-IA로 전환
B) 이전 버전은 즉시 Standard-IA로 전환
C) 이전 버전은 90일 후 Glacier Flexible Retrieval로 전환
D) 불완전한 멀티파트 업로드는 7일 후 자동 삭제
E) 모든 버전에 Intelligent Tiering 적용

### 문제 3 (선다형)
**FinanceBank**는 거래 기록을 S3에 저장하며 다음과 같은 상황입니다:
- **데이터 특성**: 일 100GB 거래 기록, 법적 보관 의무 7년
- **액세스 패턴**: 첫 1년은 월 2-3회, 이후는 감사 시에만 (연 1회 미만)
- **검색 요구사항**: 감사 시 48시간 내 검색 가능하면 충분
- **태그 정책**: Department=Finance, DataType=Transaction 태그 적용
- **비용 목표**: 현재 Standard 사용 중, 최대한 비용 절감 원함

태그 기반 수명 주기 정책으로 가장 적절한 전략은?

A) 1년 후 Standard-IA, 3년 후 Glacier Flexible Retrieval
B) 1년 후 Glacier Instant Retrieval, 3년 후 Deep Archive
C) 6개월 후 Standard-IA, 1년 후 Deep Archive
D) 즉시 Intelligent Tiering 적용

**정답 및 해설은 별도 파일에서 확인하세요: [quiz-answers-day2.md](quiz-answers-day2.md)**

## 💡 실무 팁

### 수명 주기 정책 설계 원칙
1. **액세스 패턴 분석**: 최소 3개월 데이터 기반 설계
2. **점진적 적용**: 중요하지 않은 데이터부터 시작
3. **비용 시뮬레이션**: 적용 전 반드시 비용 계산
4. **모니터링**: 정책 적용 후 효과 추적

### 자동화 및 모니터링
1. **CloudWatch 메트릭**: 전환 이벤트 추적
2. **비용 알림**: 예상과 다른 비용 패턴 감지
3. **정기 리뷰**: 분기별 정책 효과성 검토
4. **문서화**: 정책 변경 이력 관리

---

## 🔗 AWS 공식 문서 참고 자료

### S3 수명 주기 관리 공식 가이드
- [S3 수명 주기 관리 개요](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [수명 주기 구성 요소](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
- [수명 주기 규칙 생성](https://docs.aws.amazon.com/AmazonS3/latest/userguide/how-to-set-lifecycle-configuration-intro.html)
- [멀티파트 업로드 관리](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)
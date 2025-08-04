# Day 2-1: S3 스토리지 클래스 최적화

## 🎯 학습 목표
- S3 스토리지 클래스별 특징과 비용 구조 완전 이해
- 액세스 패턴에 따른 최적 스토리지 클래스 선택 능력 습득
- S3 Intelligent Tiering의 동작 원리와 비용 효과 분석
- 실제 시나리오에서의 스토리지 비용 최적화 전략 수립

## 📚 S3 스토리지 클래스 완전 정복

### 1. S3 스토리지 클래스 개요
> **비유**: 옷장 정리 - 자주 입는 옷은 앞쪽에, 계절옷은 뒤쪽에, 추억의 옷은 다락방에

<svg viewBox="0 0 800 600" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="600" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#2c3e50">S3 스토리지 클래스 선택 기준</text>
  
  <!-- 액세스 빈도 축 -->
  <line x1="100" y1="100" x2="700" y2="100" stroke="#34495e" stroke-width="2"/>
  <text x="400" y="85" text-anchor="middle" font-size="14" fill="#34495e">액세스 빈도</text>
  <text x="120" y="120" font-size="12" fill="#27ae60">빈번</text>
  <text x="680" y="120" font-size="12" fill="#e74c3c">드물게</text>
  
  <!-- 비용 축 -->
  <line x1="100" y1="100" x2="100" y2="500" stroke="#34495e" stroke-width="2"/>
  <text x="85" y="300" text-anchor="middle" font-size="14" fill="#34495e" transform="rotate(-90 85 300)">저장 비용</text>
  <text x="120" y="115" font-size="12" fill="#e74c3c">높음</text>
  <text x="120" y="495" font-size="12" fill="#27ae60">낮음</text>
  
  <!-- 스토리지 클래스 박스들 -->
  <!-- Standard -->
  <rect x="120" y="120" width="120" height="80" fill="#e8f5e8" stroke="#27ae60" stroke-width="2" rx="5"/>
  <text x="180" y="145" text-anchor="middle" font-size="12" font-weight="bold">Standard</text>
  <text x="180" y="160" text-anchor="middle" font-size="10">$0.023/GB</text>
  <text x="180" y="175" text-anchor="middle" font-size="10">밀리초 검색</text>
  <text x="180" y="190" text-anchor="middle" font-size="10">99.99% 가용성</text>
  
  <!-- Standard-IA -->
  <rect x="280" y="200" width="120" height="80" fill="#fff3e0" stroke="#f39c12" stroke-width="2" rx="5"/>
  <text x="340" y="225" text-anchor="middle" font-size="12" font-weight="bold">Standard-IA</text>
  <text x="340" y="240" text-anchor="middle" font-size="10">$0.0125/GB</text>
  <text x="340" y="255" text-anchor="middle" font-size="10">밀리초 검색</text>
  <text x="340" y="270" text-anchor="middle" font-size="10">30일 최소 저장</text>
  
  <!-- Glacier IR -->
  <rect x="440" y="280" width="120" height="80" fill="#e3f2fd" stroke="#3498db" stroke-width="2" rx="5"/>
  <text x="500" y="305" text-anchor="middle" font-size="12" font-weight="bold">Glacier IR</text>
  <text x="500" y="320" text-anchor="middle" font-size="10">$0.004/GB</text>
  <text x="500" y="335" text-anchor="middle" font-size="10">밀리초 검색</text>
  <text x="500" y="350" text-anchor="middle" font-size="10">90일 최소 저장</text>
  
  <!-- Glacier Flexible -->
  <rect x="580" y="360" width="120" height="80" fill="#f3e5f5" stroke="#9b59b6" stroke-width="2" rx="5"/>
  <text x="640" y="385" text-anchor="middle" font-size="12" font-weight="bold">Glacier</text>
  <text x="640" y="400" text-anchor="middle" font-size="10">$0.0036/GB</text>
  <text x="640" y="415" text-anchor="middle" font-size="10">1분-12시간</text>
  <text x="640" y="430" text-anchor="middle" font-size="10">90일 최소 저장</text>
  
  <!-- Deep Archive -->
  <rect x="580" y="460" width="120" height="80" fill="#fce4ec" stroke="#e91e63" stroke-width="2" rx="5"/>
  <text x="640" y="485" text-anchor="middle" font-size="12" font-weight="bold">Deep Archive</text>
  <text x="640" y="500" text-anchor="middle" font-size="10">$0.00099/GB</text>
  <text x="640" y="515" text-anchor="middle" font-size="10">12-48시간</text>
  <text x="640" y="530" text-anchor="middle" font-size="10">180일 최소 저장</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#34495e"/>
    </marker>
  </defs>
  
  <!-- 액세스 빈도 화살표 -->
  <line x1="240" y1="160" x2="280" y2="240" stroke="#34495e" stroke-width="1" marker-end="url(#arrowhead)"/>
  <line x1="400" y1="240" x2="440" y2="320" stroke="#34495e" stroke-width="1" marker-end="url(#arrowhead)"/>
  <line x1="560" y1="320" x2="580" y2="400" stroke="#34495e" stroke-width="1" marker-end="url(#arrowhead)"/>
  <line x1="640" y1="440" x2="640" y2="460" stroke="#34495e" stroke-width="1" marker-end="url(#arrowhead)"/>
</svg>

#### 스토리지 클래스 분류 기준
- **액세스 빈도**: 얼마나 자주 접근하는가?
- **검색 시간**: 얼마나 빨리 데이터를 가져와야 하는가?
- **내구성**: 데이터 손실 위험을 얼마나 허용할 수 있는가?
- **비용**: 저장 비용과 검색 비용의 균형점은?

### 2. 자주 액세스하는 데이터용 클래스

#### S3 Standard
```
특징:
- 가장 높은 성능과 가용성
- 밀리초 단위 첫 바이트 지연 시간
- 99.999999999% (11 9's) 내구성
- 99.99% 가용성 SLA

비용 구조 (us-east-1 기준):
- 저장: $0.023/GB/월
- 요청: PUT/COPY/POST/LIST $0.0005/1,000개
- 요청: GET/SELECT $0.0004/1,000개
- 데이터 전송: 아웃바운드 $0.09/GB (첫 1GB 무료)

적합한 사용 사례:
- 웹사이트 콘텐츠
- 모바일 앱 데이터
- 게임 애플리케이션
- 빅데이터 분석
```

### 3. 가끔 액세스하는 데이터용 클래스

#### S3 Standard-Infrequent Access (Standard-IA)
```
특징:
- Standard와 동일한 성능
- 99.999999999% 내구성
- 99.9% 가용성 SLA
- 최소 저장 기간: 30일
- 최소 객체 크기: 128KB

비용 구조:
- 저장: $0.0125/GB/월 (Standard의 54%)
- 요청: PUT/COPY/POST/LIST $0.001/1,000개
- 요청: GET/SELECT $0.001/1,000개
- 검색: $0.01/GB
- 최소 저장 요금: 30일분 적용

적합한 사용 사례:
- 백업 데이터
- 재해 복구 파일
- 장기 저장되지만 가끔 접근하는 데이터
```

#### S3 One Zone-Infrequent Access (One Zone-IA)
```
특징:
- 단일 가용 영역에만 저장
- 99.999999999% 내구성 (단일 AZ 내)
- 99.5% 가용성 SLA
- Standard-IA보다 20% 저렴

비용 구조:
- 저장: $0.01/GB/월 (Standard의 43%)
- 요청 및 검색 비용은 Standard-IA와 동일
- AZ 파괴 시 데이터 손실 위험

적합한 사용 사례:
- 재생성 가능한 데이터
- 온프레미스 데이터의 보조 백업
- 크로스 리전 복제의 대상
```

## 🏗️ AWS 콘솔에서 스토리지 클래스 최적화 실습

### 실습 1: S3 콘솔에서 스토리지 클래스 분석

#### 1단계: S3 Storage Lens 활용
```
1. AWS 콘솔 → S3 → Storage Lens
2. "Create dashboard" 클릭
3. 대시보드 설정:
   - Name: "cost-optimization-dashboard"
   - Scope: Account level
   - Metrics: Cost optimization metrics 선택
4. "Create dashboard" 클릭

분석 가능한 메트릭:
- 스토리지 클래스별 사용량
- 액세스 패턴 분석
- 비용 최적화 기회 식별
```

#### 2단계: 객체별 액세스 패턴 확인
```
1. S3 콘솔 → 버킷 선택
2. "Metrics" 탭 클릭
3. "Request metrics" 확인:
   - GetRequests: 읽기 요청 수
   - PutRequests: 쓰기 요청 수
   - DeleteRequests: 삭제 요청 수
4. CloudWatch에서 상세 메트릭 확인
```

### 실습 2: Intelligent Tiering 설정

#### AWS 콘솔에서 Intelligent Tiering 활성화
```
1. S3 콘솔 → 버킷 선택
2. "Management" 탭 클릭
3. "Create lifecycle rule" 클릭
4. 규칙 설정:
   - Rule name: "intelligent-tiering-rule"
   - Choose rule scope: "Apply to all objects"
   - Lifecycle rule actions: "Transition current versions"
5. Transition 설정:
   - Days after object creation: 0
   - Storage class: "Intelligent-Tiering"
6. "Create rule" 클릭
```

<svg viewBox="0 0 800 500" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="500" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">S3 Intelligent Tiering 동작 원리</text>
  
  <!-- 타임라인 -->
  <line x1="100" y1="100" x2="700" y2="100" stroke="#34495e" stroke-width="2"/>
  
  <!-- 시간 표시 -->
  <text x="100" y="85" text-anchor="middle" font-size="12" fill="#34495e">0일</text>
  <text x="250" y="85" text-anchor="middle" font-size="12" fill="#34495e">30일</text>
  <text x="400" y="85" text-anchor="middle" font-size="12" fill="#34495e">90일</text>
  <text x="550" y="85" text-anchor="middle" font-size="12" fill="#34495e">270일</text>
  <text x="700" y="85" text-anchor="middle" font-size="12" fill="#34495e">2년+</text>
  
  <!-- 티어 박스들 -->
  <!-- Frequent Access -->
  <rect x="100" y="120" width="140" height="60" fill="#e8f5e8" stroke="#27ae60" stroke-width="2" rx="5"/>
  <text x="170" y="140" text-anchor="middle" font-size="12" font-weight="bold">Frequent Access</text>
  <text x="170" y="155" text-anchor="middle" font-size="10">Standard 요금</text>
  <text x="170" y="170" text-anchor="middle" font-size="10">$0.023/GB</text>
  
  <!-- Infrequent Access -->
  <rect x="250" y="200" width="140" height="60" fill="#fff3e0" stroke="#f39c12" stroke-width="2" rx="5"/>
  <text x="320" y="220" text-anchor="middle" font-size="12" font-weight="bold">Infrequent Access</text>
  <text x="320" y="235" text-anchor="middle" font-size="10">Standard-IA 요금</text>
  <text x="320" y="250" text-anchor="middle" font-size="10">$0.0125/GB</text>
  
  <!-- Archive Instant -->
  <rect x="400" y="280" width="140" height="60" fill="#e3f2fd" stroke="#3498db" stroke-width="2" rx="5"/>
  <text x="470" y="300" text-anchor="middle" font-size="12" font-weight="bold">Archive Instant</text>
  <text x="470" y="315" text-anchor="middle" font-size="10">Glacier IR 요금</text>
  <text x="470" y="330" text-anchor="middle" font-size="10">$0.004/GB</text>
  
  <!-- Archive Access -->
  <rect x="550" y="360" width="140" height="60" fill="#f3e5f5" stroke="#9b59b6" stroke-width="2" rx="5"/>
  <text x="620" y="380" text-anchor="middle" font-size="12" font-weight="bold">Archive Access</text>
  <text x="620" y="395" text-anchor="middle" font-size="10">Glacier 요금</text>
  <text x="620" y="410" text-anchor="middle" font-size="10">$0.0036/GB</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="arrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#e74c3c"/>
    </marker>
  </defs>
  
  <path d="M 240 150 Q 245 175 250 220" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <path d="M 390 230 Q 395 255 400 300" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <path d="M 540 310 Q 545 335 550 380" stroke="#e74c3c" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  
  <!-- 모니터링 비용 표시 -->
  <rect x="50" y="450" width="700" height="40" fill="#fff" stroke="#34495e" stroke-width="1" rx="5"/>
  <text x="400" y="470" text-anchor="middle" font-size="14" font-weight="bold" fill="#e74c3c">모니터링 비용: $0.0025/객체/월 (1,000개 이상)</text>
</svg>

### 실습 3: 비용 효과 분석

#### CloudWatch를 통한 비용 모니터링
```
1. CloudWatch 콘솔 접속
2. "Billing" 메트릭 선택
3. 커스텀 대시보드 생성:
   - S3 스토리지 클래스별 비용
   - 월별 비용 트렌드
   - 요청 수 대비 비용 효율성
4. 알림 설정:
   - 월 예산 초과 시 SNS 알림
   - 비정상적 비용 증가 감지
```

## 📊 실제 기업 사례 기반 최적화 전략

### 사례 1: 미디어 스트리밍 회사 (Netflix 유사)
```
현황:
- 총 데이터: 500TB
- 신규 콘텐츠: 월 10TB 업로드
- 액세스 패턴: 신규 30일(빈번) → 1년(가끔) → 장기보관

최적화 전략:
1. 신규 콘텐츠: Standard (30일)
2. 1년 미만: Standard-IA
3. 1년 이상: Glacier Flexible Retrieval
4. 5년 이상: Glacier Deep Archive

비용 효과:
- 기존 Standard 전체: $11,500/월
- 최적화 후: $3,200/월
- 절약액: $8,300/월 (72% 절약)
```

### 사례 2: 금융 회사 규정 준수 데이터
```
현황:
- 규제 데이터: 7년 보관 의무
- 총 데이터: 200TB
- 액세스: 첫 1년 가끔, 이후 거의 없음

최적화 전략:
1. 첫 1년: Standard-IA
2. 1-3년: Glacier Instant Retrieval
3. 3년 이상: Glacier Deep Archive

비용 효과:
- 기존 Standard 전체: $4,600/월
- 최적화 후: $800/월
- 절약액: $3,800/월 (83% 절약)
```

## 🔄 다른 AWS 서비스와의 연계 최적화

### 1. CloudFront + S3 스토리지 클래스 최적화

<svg viewBox="0 0 800 400" xmlns="http://www.w3.org/2000/svg">
  <!-- 배경 -->
  <rect width="800" height="400" fill="#f8f9fa"/>
  
  <!-- 제목 -->
  <text x="400" y="30" text-anchor="middle" font-size="18" font-weight="bold" fill="#2c3e50">CloudFront + S3 비용 최적화 아키텍처</text>
  
  <!-- 사용자 -->
  <circle cx="100" cy="100" r="30" fill="#3498db"/>
  <text x="100" y="105" text-anchor="middle" font-size="12" fill="white">사용자</text>
  
  <!-- CloudFront -->
  <rect x="250" y="70" width="100" height="60" fill="#e74c3c" stroke="#c0392b" stroke-width="2" rx="5"/>
  <text x="300" y="95" text-anchor="middle" font-size="12" font-weight="bold" fill="white">CloudFront</text>
  <text x="300" y="110" text-anchor="middle" font-size="10" fill="white">CDN 캐싱</text>
  
  <!-- S3 Standard (Hot Data) -->
  <rect x="450" y="50" width="120" height="50" fill="#27ae60" stroke="#229954" stroke-width="2" rx="5"/>
  <text x="510" y="70" text-anchor="middle" font-size="11" font-weight="bold" fill="white">S3 Standard</text>
  <text x="510" y="85" text-anchor="middle" font-size="9" fill="white">자주 액세스</text>
  
  <!-- S3 IA (Warm Data) -->
  <rect x="450" y="120" width="120" height="50" fill="#f39c12" stroke="#e67e22" stroke-width="2" rx="5"/>
  <text x="510" y="140" text-anchor="middle" font-size="11" font-weight="bold" fill="white">S3 Standard-IA</text>
  <text x="510" y="155" text-anchor="middle" font-size="9" fill="white">가끔 액세스</text>
  
  <!-- S3 Glacier (Cold Data) -->
  <rect x="450" y="190" width="120" height="50" fill="#8e44ad" stroke="#7d3c98" stroke-width="2" rx="5"/>
  <text x="510" y="210" text-anchor="middle" font-size="11" font-weight="bold" fill="white">S3 Glacier</text>
  <text x="510" y="225" text-anchor="middle" font-size="9" fill="white">아카이브</text>
  
  <!-- 화살표 -->
  <defs>
    <marker id="arrowBlue" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#3498db"/>
    </marker>
  </defs>
  
  <!-- 연결선 -->
  <line x1="130" y1="100" x2="250" y2="100" stroke="#3498db" stroke-width="2" marker-end="url(#arrowBlue)"/>
  <line x1="350" y1="100" x2="450" y2="75" stroke="#3498db" stroke-width="2" marker-end="url(#arrowBlue)"/>
  <line x1="350" y1="100" x2="450" y2="145" stroke="#3498db" stroke-width="2" marker-end="url(#arrowBlue)"/>
  <line x1="350" y1="100" x2="450" y2="215" stroke="#3498db" stroke-width="2" marker-end="url(#arrowBlue)"/>
  
  <!-- 비용 절감 효과 -->
  <rect x="600" y="80" width="150" height="120" fill="#fff" stroke="#34495e" stroke-width="1" rx="5"/>
  <text x="675" y="100" text-anchor="middle" font-size="12" font-weight="bold" fill="#2c3e50">비용 절감 효과</text>
  <text x="675" y="120" text-anchor="middle" font-size="10" fill="#27ae60">CDN 캐시 히트율: 85%</text>
  <text x="675" y="135" text-anchor="middle" font-size="10" fill="#27ae60">S3 요청 수 85% 감소</text>
  <text x="675" y="150" text-anchor="middle" font-size="10" fill="#27ae60">데이터 전송 비용 70% 절약</text>
  <text x="675" y="165" text-anchor="middle" font-size="10" fill="#27ae60">총 비용 절감: 60%</text>
  <text x="675" y="185" text-anchor="middle" font-size="10" fill="#e74c3c">월 $2,000 → $800</text>
</svg>

#### 최적화 전략
```
1. CloudFront 캐싱 설정:
   - TTL: 24시간 (정적 콘텐츠)
   - 캐시 히트율 85% 달성
   - S3 요청 수 85% 감소

2. S3 스토리지 클래스 분리:
   - 인기 콘텐츠: Standard (20%)
   - 일반 콘텐츠: Standard-IA (60%)
   - 오래된 콘텐츠: Glacier (20%)

3. 비용 효과:
   - 기존: $2,000/월
   - 최적화 후: $800/월
   - 절약률: 60%
```

### 2. Lambda + S3 이벤트 기반 자동 최적화

#### 자동 스토리지 클래스 전환 Lambda 함수
```python
import boto3
import json
from datetime import datetime, timedelta

def lambda_handler(event, context):
    """
    S3 객체 액세스 패턴 기반 자동 스토리지 클래스 최적화
    """
    s3 = boto3.client('s3')
    
    # S3 이벤트에서 버킷과 객체 정보 추출
    for record in event['Records']:
        bucket_name = record['s3']['bucket']['name']
        object_key = record['s3']['object']['key']
        
        try:
            # 객체 메타데이터 조회
            response = s3.head_object(Bucket=bucket_name, Key=object_key)
            last_modified = response['LastModified']
            storage_class = response.get('StorageClass', 'STANDARD')
            
            # 30일 이상 된 객체 확인
            if datetime.now(last_modified.tzinfo) - last_modified > timedelta(days=30):
                if storage_class == 'STANDARD':
                    # Standard-IA로 전환
                    s3.copy_object(
                        Bucket=bucket_name,
                        Key=object_key,
                        CopySource={'Bucket': bucket_name, 'Key': object_key},
                        StorageClass='STANDARD_IA',
                        MetadataDirective='COPY'
                    )
                    
                    print(f"객체 {object_key}를 Standard-IA로 전환")
            
        except Exception as e:
            print(f"객체 {object_key} 처리 실패: {e}")
    
    return {
        'statusCode': 200,
        'body': json.dumps('스토리지 클래스 최적화 완료')
    }
```

## 🎯 SAA-C03 시험 대비 실전 문제

### 문제 1 (복수 응답형)
**MediaCorp**는 동영상 스트리밍 서비스를 운영하며 다음과 같은 요구사항이 있습니다:
- **신규 콘텐츠**: 첫 30일간 높은 액세스, 이후 급격히 감소
- **인기 콘텐츠**: 6개월간 꾸준한 액세스, 이후 가끔 액세스
- **아카이브 콘텐츠**: 연 1-2회 액세스, 즉시 검색 필요
- **비용 최적화**: 스토리지 비용을 최대한 절감하고 싶음

가장 비용 효율적인 스토리지 전략을 선택하세요. (2개 선택)

A) 모든 콘텐츠에 S3 Intelligent Tiering 적용
B) 신규 콘텐츠는 Standard, 30일 후 Standard-IA로 자동 전환
C) 아카이브 콘텐츠는 Glacier Instant Retrieval 사용
D) 인기 콘텐츠는 One Zone-IA로 저장하여 비용 절감
E) CloudFront와 연계하여 캐시 히트율 향상

### 문제 2 (선다형)
**FinanceData**는 규정 준수를 위해 거래 데이터를 7년간 보관해야 합니다. 현재 상황은 다음과 같습니다:
- **데이터 크기**: 월 100GB 증가
- **액세스 패턴**: 첫 1년은 월 1-2회, 이후는 감사 시에만 (연 1회 미만)
- **검색 요구사항**: 감사 시 12시간 내 검색 가능하면 충분
- **현재 비용**: 모든 데이터를 Standard에 저장하여 월 $500

가장 비용 효율적인 수명 주기 정책은?

A) 1년 후 Standard-IA, 3년 후 Glacier Flexible Retrieval
B) 즉시 Intelligent Tiering 적용
C) 1년 후 Glacier Instant Retrieval, 3년 후 Deep Archive
D) 6개월 후 Standard-IA, 1년 후 Glacier Flexible Retrieval

### 문제 3 (선다형)
**StartupTech**는 웹 애플리케이션의 사용자 업로드 이미지를 S3에 저장합니다. CloudFront를 통해 전 세계 사용자에게 서비스하며 다음과 같은 특징이 있습니다:
- **업로드량**: 월 10,000개 이미지 (평균 2MB)
- **액세스 패턴**: 업로드 후 첫 주에 80% 액세스, 이후 급격히 감소
- **CloudFront 캐시**: 히트율 90%, TTL 24시간
- **비용 민감**: 스타트업으로 비용 최적화가 중요

가장 적절한 스토리지 전략은?

A) 모든 이미지를 Standard에 저장
B) 업로드 즉시 Standard-IA에 저장
C) 7일 후 Standard-IA로 자동 전환하는 수명 주기 정책
D) Intelligent Tiering으로 자동 최적화

**정답 및 해설은 별도 파일에서 확인하세요: [quiz-answers-day2.md](quiz-answers-day2.md)**

## 💡 실무 팁

### 스토리지 클래스 선택 가이드
1. **액세스 빈도 분석**: CloudTrail 로그 활용
2. **비용 시뮬레이션**: 실제 사용 패턴으로 계산
3. **단계적 적용**: 중요하지 않은 데이터부터 시작
4. **정기적 리뷰**: 분기별 액세스 패턴 재분석

### 자동화 전략
1. **수명 주기 정책**: 자동 티어 이동 설정
2. **Intelligent Tiering**: 예측 불가능한 패턴에 활용
3. **모니터링**: CloudWatch 메트릭으로 비용 추적
4. **알림**: 비정상적 비용 증가 시 즉시 알림

---

## 🔗 AWS 공식 문서 참고 자료

### Amazon S3 스토리지 클래스 공식 가이드
- [S3 스토리지 클래스 개요](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [S3 Intelligent Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering.html)
- [S3 비용 최적화](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-costs.html)
- [S3 Storage Lens](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens.html)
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

#### CloudFront + S3 최적화 전략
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

### 2. API Gateway + S3 + Lambda 연계 최적화

#### 서버리스 파일 처리 아키텍처
```python
# Lambda 함수: 업로드된 파일의 스토리지 클래스 자동 최적화
import boto3
import json
from datetime import datetime

def lambda_handler(event, context):
    """
    API Gateway를 통해 업로드된 파일을 분석하여
    최적의 스토리지 클래스를 자동 선택
    """
    s3 = boto3.client('s3')
    
    # API Gateway에서 전달된 파일 정보
    bucket_name = event['bucket']
    object_key = event['key']
    file_type = event.get('file_type', 'unknown')
    access_pattern = event.get('access_pattern', 'unknown')
    
    # 파일 유형별 스토리지 클래스 결정
    storage_class_mapping = {
        'profile_image': 'STANDARD',  # 자주 액세스
        'document': 'STANDARD_IA',   # 가끔 액세스
        'backup': 'GLACIER',         # 아카이브
        'log': 'GLACIER_IR'          # 즉시 검색 가능한 아카이브
    }
    
    storage_class = storage_class_mapping.get(file_type, 'STANDARD')
    
    try:
        # 스토리지 클래스 설정
        s3.copy_object(
            Bucket=bucket_name,
            Key=object_key,
            CopySource={'Bucket': bucket_name, 'Key': object_key},
            StorageClass=storage_class,
            MetadataDirective='REPLACE',
            Metadata={
                'upload-time': datetime.now().isoformat(),
                'file-type': file_type,
                'storage-class': storage_class
            }
        )
        
        # 태그 추가 (비용 추적용)
        s3.put_object_tagging(
            Bucket=bucket_name,
            Key=object_key,
            Tagging={
                'TagSet': [
                    {'Key': 'FileType', 'Value': file_type},
                    {'Key': 'StorageClass', 'Value': storage_class},
                    {'Key': 'UploadDate', 'Value': datetime.now().strftime('%Y-%m-%d')}
                ]
            }
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': f'파일이 {storage_class}로 저장되었습니다',
                'object_key': object_key,
                'storage_class': storage_class
            })
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }
```

### 3. ElastiCache + S3 캐싱 전략

#### 다층 캐싱 아키텍처
```
계층 1: ElastiCache Redis (메모리 캐시)
- 자주 액세스하는 메타데이터
- TTL: 1시간
- 비용: $0.017/시간 (cache.t3.micro)

계층 2: S3 Standard (핫 데이터)
- 최근 30일 데이터
- 빠른 액세스 필요
- 비용: $0.023/GB

계층 3: S3 Standard-IA (웜 데이터)
- 30-90일 데이터
- 가끔 액세스
- 비용: $0.0125/GB

계층 4: S3 Glacier IR (콜드 데이터)
- 90일 이상 데이터
- 즉시 검색 가능
- 비용: $0.004/GB
```

### 4. AWS DataSync + S3 스토리지 클래스 최적화

#### 온프레미스 데이터 마이그레이션 최적화
```
1. DataSync 작업 설정:
   - 소스: 온프레미스 NFS/SMB
   - 대상: S3 버킷
   - 스토리지 클래스: 데이터 특성에 따라 선택

2. 데이터 분류별 전략:
   - 활성 데이터: Standard
   - 백업 데이터: Standard-IA
   - 아카이브 데이터: Glacier Flexible
   - 규정 준수 데이터: Glacier Deep Archive

3. 비용 최적화:
   - 초기 마이그레이션: 적절한 스토리지 클래스 선택
   - 수명 주기 정책: 자동 티어 이동 설정
   - 모니터링: CloudWatch로 비용 추적
```

### 5. AWS Backup + S3 스토리지 클래스 통합

#### 통합 백업 전략
```
1. AWS Backup 정책:
   - 일일 백업: Standard-IA
   - 주간 백업: Glacier IR
   - 월간 백업: Glacier Flexible
   - 연간 백업: Deep Archive

2. 백업 보존 정책:
   - 일일: 30일 보관
   - 주간: 12주 보관
   - 월간: 12개월 보관
   - 연간: 7년 보관

3. 비용 효과:
   - 기존 백업 비용: $500/월
   - 최적화 후: $150/월
   - 절약률: 70%
```

## 📊 스토리지 클래스 최적화 Best Practices

### 1. 액세스 패턴 분석 방법론

#### CloudTrail 기반 액세스 패턴 분석
```python
# CloudTrail 로그 분석을 통한 S3 액세스 패턴 파악
import boto3
import pandas as pd
from datetime import datetime, timedelta

def analyze_s3_access_patterns(bucket_name, days=30):
    """
    CloudTrail 로그를 분석하여 S3 객체별 액세스 패턴 분석
    """
    cloudtrail = boto3.client('cloudtrail')
    
    # 지난 30일간의 S3 이벤트 조회
    end_time = datetime.now()
    start_time = end_time - timedelta(days=days)
    
    events = cloudtrail.lookup_events(
        LookupAttributes=[
            {
                'AttributeKey': 'ResourceName',
                'AttributeValue': bucket_name
            }
        ],
        StartTime=start_time,
        EndTime=end_time
    )
    
    access_data = []
    for event in events['Events']:
        if event['EventName'] in ['GetObject', 'PutObject']:
            access_data.append({
                'object_key': event.get('Resources', [{}])[0].get('ResourceName', ''),
                'event_name': event['EventName'],
                'event_time': event['EventTime'],
                'user': event.get('Username', 'unknown')
            })
    
    # 데이터프레임으로 변환 및 분석
    df = pd.DataFrame(access_data)
    
    # 객체별 액세스 빈도 계산
    access_frequency = df.groupby('object_key').size().reset_index(name='access_count')
    
    # 스토리지 클래스 추천
    def recommend_storage_class(access_count, days):
        daily_access = access_count / days
        if daily_access > 1:
            return 'STANDARD'
        elif daily_access > 0.1:
            return 'STANDARD_IA'
        elif daily_access > 0.01:
            return 'GLACIER_IR'
        else:
            return 'GLACIER'
    
    access_frequency['recommended_class'] = access_frequency.apply(
        lambda row: recommend_storage_class(row['access_count'], days), axis=1
    )
    
    return access_frequency
```

### 2. 비용 최적화 자동화 시스템

#### 스토리지 클래스 최적화 자동화 Lambda
```python
import boto3
import json
from datetime import datetime, timedelta

def lambda_handler(event, context):
    """
    S3 객체의 액세스 패턴을 분석하여 자동으로 최적 스토리지 클래스 추천
    """
    s3 = boto3.client('s3')
    cloudwatch = boto3.client('cloudwatch')
    
    bucket_name = event['bucket_name']
    
    try:
        # 버킷의 모든 객체 조회
        paginator = s3.get_paginator('list_objects_v2')
        
        optimization_results = []
        total_savings = 0
        
        for page in paginator.paginate(Bucket=bucket_name):
            if 'Contents' not in page:
                continue
                
            for obj in page['Contents']:
                object_key = obj['Key']
                current_storage_class = obj.get('StorageClass', 'STANDARD')
                last_modified = obj['LastModified']
                size = obj['Size']
                
                # 객체 나이 계산
                age_days = (datetime.now(last_modified.tzinfo) - last_modified).days
                
                # 최적 스토리지 클래스 결정
                recommended_class = determine_optimal_storage_class(
                    age_days, size, current_storage_class
                )
                
                if recommended_class != current_storage_class:
                    # 비용 절감 계산
                    current_cost = calculate_monthly_cost(size, current_storage_class)
                    new_cost = calculate_monthly_cost(size, recommended_class)
                    savings = current_cost - new_cost
                    
                    if savings > 0:  # 비용 절감이 있는 경우만
                        optimization_results.append({
                            'object_key': object_key,
                            'current_class': current_storage_class,
                            'recommended_class': recommended_class,
                            'monthly_savings': savings,
                            'size_gb': size / (1024**3)
                        })
                        total_savings += savings
        
        # CloudWatch 메트릭 전송
        cloudwatch.put_metric_data(
            Namespace='S3/Optimization',
            MetricData=[
                {
                    'MetricName': 'OptimizationOpportunities',
                    'Value': len(optimization_results),
                    'Unit': 'Count'
                },
                {
                    'MetricName': 'PotentialMonthlySavings',
                    'Value': total_savings,
                    'Unit': 'None'
                }
            ]
        )
        
        # SNS로 결과 알림
        if optimization_results:
            send_optimization_report(optimization_results, total_savings)
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'optimization_opportunities': len(optimization_results),
                'potential_monthly_savings': total_savings,
                'recommendations': optimization_results[:10]  # 상위 10개만 반환
            })
        }
        
    except Exception as e:
        return {
            'statusCode': 500,
            'body': json.dumps(f'오류 발생: {str(e)}')
        }

def determine_optimal_storage_class(age_days, size_bytes, current_class):
    """
    객체의 나이와 크기를 기반으로 최적 스토리지 클래스 결정
    """
    size_gb = size_bytes / (1024**3)
    
    # 작은 파일 (128KB 미만)은 Standard-IA 부적합
    if size_bytes < 128 * 1024:
        if age_days > 90:
            return 'GLACIER_IR'
        else:
            return 'STANDARD'
    
    # 일반적인 최적화 규칙
    if age_days <= 30:
        return 'STANDARD'
    elif age_days <= 90:
        return 'STANDARD_IA'
    elif age_days <= 365:
        return 'GLACIER_IR'
    else:
        return 'GLACIER'

def calculate_monthly_cost(size_bytes, storage_class):
    """
    스토리지 클래스별 월간 비용 계산
    """
    size_gb = size_bytes / (1024**3)
    
    pricing = {
        'STANDARD': 0.023,
        'STANDARD_IA': 0.0125,
        'ONEZONE_IA': 0.01,
        'GLACIER_IR': 0.004,
        'GLACIER': 0.0036,
        'DEEP_ARCHIVE': 0.00099
    }
    
    return size_gb * pricing.get(storage_class, 0.023)

def send_optimization_report(results, total_savings):
    """
    최적화 결과를 SNS로 전송
    """
    sns = boto3.client('sns')
    
    message = f"""
    S3 스토리지 클래스 최적화 리포트
    
    최적화 기회: {len(results)}개 객체
    예상 월간 절약액: ${total_savings:.2f}
    
    상위 5개 최적화 기회:
    """
    
    for i, result in enumerate(results[:5], 1):
        message += f"""
    {i}. {result['object_key'][:50]}...
       현재: {result['current_class']} → 권장: {result['recommended_class']}
       월간 절약: ${result['monthly_savings']:.2f}
    """
    
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:123456789012:s3-optimization-alerts',
        Subject='S3 스토리지 클래스 최적화 리포트',
        Message=message
    )
```

### 3. 스토리지 클래스 전환 Best Practices

#### 전환 시 고려사항
```
1. 최소 저장 기간 준수:
   - Standard-IA: 30일
   - Glacier IR: 90일
   - Glacier Flexible: 90일
   - Deep Archive: 180일

2. 최소 객체 크기:
   - Standard-IA: 128KB
   - Glacier IR: 128KB
   - 작은 파일은 오히려 비용 증가 가능

3. 검색 비용 고려:
   - Standard-IA: $0.01/GB
   - Glacier IR: $0.03/GB
   - Glacier Flexible: $0.01/GB (Expedited: $0.03/GB)
   - Deep Archive: $0.02/GB

4. 전환 요청 비용:
   - 각 전환마다 요청 비용 발생
   - 빈번한 전환은 오히려 비용 증가
```

### 4. 모니터링 및 알림 시스템

#### CloudWatch 대시보드 구성
```
1. 스토리지 클래스별 사용량:
   - 각 클래스별 저장 용량
   - 월별 증감 추이
   - 비용 분포

2. 액세스 패턴 메트릭:
   - 클래스별 요청 수
   - 검색 빈도
   - 데이터 전송량

3. 비용 최적화 메트릭:
   - 최적화 기회 수
   - 예상 절약액
   - 실제 절약 효과

4. 알림 설정:
   - 비정상적 비용 증가
   - 최적화 기회 발견
   - 수명 주기 정책 실행 결과
```

### 5. 규정 준수 및 거버넌스

#### 데이터 거버넌스 프레임워크
```
1. 데이터 분류:
   - 민감도 레벨 (Public, Internal, Confidential, Restricted)
   - 보존 기간 (단기, 중기, 장기, 영구)
   - 액세스 빈도 (High, Medium, Low, Archive)

2. 자동 태깅 정책:
   - 업로드 시 자동 분류
   - 메타데이터 기반 태깅
   - 규정 준수 태그 추가

3. 감사 및 리포팅:
   - 월간 스토리지 사용 리포트
   - 규정 준수 상태 점검
   - 비용 최적화 효과 측정

4. 정책 자동 적용:
   - 데이터 분류에 따른 자동 스토리지 클래스 선택
   - 보존 기간 만료 시 자동 삭제
   - 규정 위반 시 자동 알림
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
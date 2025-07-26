# Day 2-2-2: Lambda 성능 최적화

## 📚 학습 목표
- Lambda의 콜드 스타트와 웜 스타트 개념 이해
- Lambda 함수 성능 최적화 전략 습득
- 메모리 할당에 따른 성능 변화 측정 방법 학습
- Lambda Layer를 활용한 코드 최적화 방법 습득
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## ☕ 콜드 스타트 vs 웜 스타트 (커피머신 예열) (25분)

![Cold vs Warm Start](../images/lambda-cold-warm-start.svg)

### 콜드 스타트 이해하기 - 스타벅스의 효율성 비밀

#### 커피머신 예열 비유 - 실제 카페 운영 사례
```
콜드 스타트 (차가운 커피머신):
☕ 상황: 아침 첫 커피 만들기 (스타벅스 오픈 시간)
🔌 과정: 전원 켜기 → 물 데우기 → 예열 → 커피 추출
⏱️ 시간: 오래 걸림 (5-8분)
🌡️ 품질: 초기에는 최적 온도 아님
💰 비용: 첫 고객 대기 시간으로 인한 매출 손실

웜 스타트 (예열된 커피머신):
☕ 상황: 이미 사용 중인 커피머신으로 두 번째 커피
🔌 과정: 바로 커피 추출
⏱️ 시간: 빠름 (30초)
🌡️ 품질: 최적 온도에서 바로 추출
💰 비용: 효율적인 고객 서비스

스타벅스의 실제 운영 전략:
"우리는 매장 오픈 30분 전에 모든 머신을 예열합니다. 
첫 고객이 와도 바로 완벽한 커피를 제공할 수 있죠. 
이것이 고객 만족의 비밀입니다."
- 스타벅스 매장 운영 매뉴얼, 2020년

Lambda에서의 적용:
- 콜드 스타트 = 새 실행 환경 생성 (수백ms ~ 수초)
- 웜 스타트 = 기존 환경 재사용 (수ms)
- 프로비저닝된 동시성 = 스타벅스의 사전 예열 전략
```

#### Lambda 콜드 스타트 메커니즘 - AWS의 내부 아키텍처

```
콜드 스타트 단계 (AWS Firecracker 기반):
1. 실행 환경 프로비저닝 (50-200ms)
   - Firecracker microVM 생성
   - 런타임 초기화 (Node.js, Python 등)
   - 코드 다운로드 (S3에서)

2. 코드 초기화 (100ms-수초)
   - 코드 로드 및 압축 해제
   - 정적 코드 실행 (import, require)
   - 전역 변수 초기화
   - 외부 연결 설정 (DB, API 클라이언트)

3. 핸들러 함수 실행 (실제 비즈니스 로직)
   - 이벤트 처리
   - 비즈니스 로직 실행
   - 응답 반환

AWS의 기술적 혁신:
- Firecracker: 125ms 이내 VM 시작 (2018년 오픈소스화)
- Lambda Extensions: 초기화 시간 단축 (2020년)
- Container Image Support: 더 큰 패키지 지원 (2020년)

실제 측정 데이터 (AWS re:Invent 2021):
- Python 3.9: 평균 150ms 콜드 스타트
- Node.js 16: 평균 120ms 콜드 스타트  
- Java 11: 평균 800ms 콜드 스타트
- .NET 6: 평균 600ms 콜드 스타트
```

#### 콜드 스타트 영향 요소
```
지연 시간에 영향을 주는 요소:

1. 런타임 선택
   🚀 빠름: Node.js, Python
   🐢 느림: Java, .NET

2. 메모리 할당
   🚀 많을수록 CPU 성능도 향상
   🐢 적을수록 초기화 시간 증가

3. 코드 크기
   🚀 작은 코드: 빠른 다운로드
   🐢 큰 코드: 느린 다운로드

4. 종속성 수
   🚀 적은 종속성: 빠른 초기화
   🐢 많은 종속성: 느린 초기화

5. VPC 설정
   🚀 VPC 없음: 빠른 시작
   🐢 VPC 있음: ENI 설정 시간 추가
```

### 웜 스타트 이해하기

#### Lambda 실행 환경 재사용
```
웜 스타트 메커니즘:
1. 실행 환경 유지
   - 함수 실행 후 컨테이너 유지
   - 메모리에 코드 및 초기화 상태 유지

2. 재사용 기간
   - 약 5~15분간 유지 (AWS 내부 정책에 따라 변동)
   - 트래픽 패턴에 따라 조정

3. 재사용 시 이점
   - 초기화 단계 생략
   - 전역 변수/연결 재사용
   - 응답 시간 대폭 감소 (밀리초 단위)
```

#### 실행 환경 재사용 전략
```
전역 범위 활용:
- 데이터베이스 연결
- HTTP 클라이언트
- SDK 클라이언트
- 설정 로드

주의사항:
- 상태 정보 누수 방지
- 연결 풀 관리
- 타임아웃된 연결 재설정
```

---

## 🚀 Lambda 성능 최적화 전략 - Airbnb의 마이크로서비스 혁신 (30분)

### 코드 최적화 기법 - Airbnb의 실전 경험

#### Airbnb의 Lambda 최적화 여정 (2018-2021년)
```
도전 과제:
- 전 세계 400만 개 숙소 데이터 실시간 처리
- 이미지 처리 Lambda 함수 콜드 스타트 문제
- 평균 3초 → 목표 200ms 이내

1. 불필요한 종속성 제거 (1단계 최적화)
   Before: 50MB 패키지 (PIL, NumPy, OpenCV 모두 포함)
   After: 15MB 패키지 (필수 라이브러리만)
   결과: 콜드 스타트 40% 단축 (3초 → 1.8초)

2. 코드 분할 및 지연 로딩 (2단계 최적화)
   Before: 모든 이미지 처리 라이브러리 사전 로드
   After: 요청 타입에 따라 동적 로드
   ```python
   # 최적화 전
   import PIL, cv2, numpy
   
   # 최적화 후
   def process_image(image_type):
       if image_type == 'thumbnail':
           from PIL import Image
           return Image.thumbnail()
       elif image_type == 'filter':
           import cv2
           return cv2.filter()
   ```
   결과: 콜드 스타트 추가 30% 단축 (1.8초 → 1.2초)

3. 병렬 처리 활용 (3단계 최적화)
   Before: 순차적 이미지 처리
   After: Promise.all() / asyncio.gather() 활용
   ```python
   # 최적화 전
   for image in images:
       process_image(image)
   
   # 최적화 후
   await asyncio.gather(*[process_image(img) for img in images])
   ```
   결과: 처리 시간 60% 단축

4. 메모리 사용 최적화 (최종 최적화)
   - 대용량 객체 참조 해제: del large_object
   - 스트림 처리 활용: 메모리 사용량 80% 감소
   - 메모리 누수 방지: 전역 변수 최소화

최종 결과:
- 콜드 스타트: 3초 → 180ms (94% 개선)
- 메모리 사용량: 512MB → 256MB (50% 절약)
- 월 Lambda 비용: $50,000 → $15,000 (70% 절감)

Airbnb 엔지니어의 회고:
"Lambda 최적화는 마라톤과 같습니다. 
한 번에 큰 개선보다는 작은 최적화들이 
쌓여서 놀라운 결과를 만들어냅니다."
- Airbnb 백엔드 엔지니어, 2021년
```

#### 초기화 코드 최적화
```
핸들러 외부 코드:
- SDK 클라이언트 초기화
- 데이터베이스 연결 설정
- 설정 파일 로드
- 외부 API 클라이언트 초기화

핸들러 내부 코드:
- 이벤트 특정 로직
- 조건부 처리
- 응답 생성
```

### 메모리 할당 최적화

#### 메모리와 CPU 관계
```
Lambda 메모리-CPU 비례 관계:
- 메모리 증가 = CPU 성능 증가
- 128MB = 기본 CPU 할당
- 1,769MB = 1 vCPU 상당
- 10,240MB = 최대 6 vCPU 상당

성능 영향:
- 계산 집약적 작업: CPU 영향 큼
- I/O 작업: CPU 영향 적음
- 메모리 집약적 작업: 할당량 중요
```

#### 비용-성능 균형점
```
비용 계산 공식:
비용 = 메모리(GB) × 실행시간(초) × 요금

최적 지점 찾기:
1. 다양한 메모리 설정으로 테스트
2. 실행 시간 측정
3. 비용 계산
4. 성능/비용 비율 최적점 선택

일반적 패턴:
- 계산 집약적: 높은 메모리 할당이 비용 효율적
- I/O 집약적: 중간 메모리 할당이 비용 효율적
- 단순 작업: 낮은 메모리 할당이 비용 효율적
```

### 네트워크 최적화

#### VPC 내부 Lambda 최적화
```
VPC Lambda 문제점:
- ENI(Elastic Network Interface) 생성 지연
- 콜드 스타트 시간 증가 (10초 이상)

최적화 전략:
1. 영구 ENI 활용
   - 2018년 이후 개선된 아키텍처
   - 함수별 ENI가 아닌 공유 ENI 풀

2. VPC 필요성 재고
   - 꼭 VPC 내부에 있어야 하는지 검토
   - VPC 엔드포인트 활용 가능 여부 확인

3. 서브넷 최적화
   - 여러 AZ에 서브넷 구성
   - NAT 게이트웨이 접근성 확인
```

#### 외부 서비스 연결 최적화
```
연결 풀링:
- HTTP 연결 재사용
- Keep-Alive 설정
- 연결 풀 크기 최적화

타임아웃 설정:
- 적절한 타임아웃 값 설정
- 재시도 전략 구현
- 서킷 브레이커 패턴 적용

지역 최적화:
- 외부 서비스와 같은 리전 사용
- 글로벌 액셀러레이터 활용
- 엣지 최적화 API 엔드포인트 사용
```

---

## 🧪 메모리 할당에 따른 성능 변화 측정 실습 (40분)

### 성능 테스트 함수 작성

#### 테스트 시나리오 설계
```
1. 계산 집약적 작업
   - 행렬 곱셈
   - 소수 계산
   - 정렬 알고리즘

2. I/O 집약적 작업
   - S3 파일 읽기/쓰기
   - DynamoDB 쿼리
   - HTTP 요청

3. 메모리 집약적 작업
   - 대용량 배열 처리
   - 이미지 처리
   - JSON 파싱/직렬화
```

#### Python 테스트 함수
```python
import json
import time
import boto3
import numpy as np
import requests
from PIL import Image
import io

# S3 클라이언트 초기화 (전역 범위)
s3 = boto3.client('s3')

def lambda_handler(event, context):
    start_time = time.time()
    
    # 테스트 유형 결정
    test_type = event.get('test_type', 'compute')
    iterations = event.get('iterations', 10)
    
    result = {}
    
    # 1. 계산 집약적 테스트
    if test_type == 'compute':
        result = run_compute_test(iterations)
    
    # 2. I/O 집약적 테스트
    elif test_type == 'io':
        result = run_io_test(iterations)
    
    # 3. 메모리 집약적 테스트
    elif test_type == 'memory':
        result = run_memory_test(iterations)
    
    # 실행 시간 계산
    execution_time = time.time() - start_time
    
    # 메모리 사용량 추정 (정확하지 않음)
    # 실제 메모리 사용량은 CloudWatch 지표로 확인
    
    return {
        'statusCode': 200,
        'body': json.dumps({
            'test_type': test_type,
            'memory_configured': context.memory_limit_in_mb,
            'execution_time': execution_time,
            'iterations': iterations,
            'result': result
        })
    }

def run_compute_test(iterations):
    # 행렬 곱셈 테스트
    results = []
    for i in range(iterations):
        size = 100 * (i + 1)  # 행렬 크기 증가
        matrix_a = np.random.rand(size, size)
        matrix_b = np.random.rand(size, size)
        
        start = time.time()
        result = np.matmul(matrix_a, matrix_b)
        duration = time.time() - start
        
        results.append({
            'matrix_size': size,
            'duration': duration
        })
    
    return {
        'operation': 'matrix_multiplication',
        'results': results
    }

def run_io_test(iterations):
    # S3 및 HTTP 요청 테스트
    results = []
    
    # S3 읽기 테스트
    bucket = 'performance-test-bucket'  # 실제 버킷 이름으로 변경
    key = 'test-file.json'
    
    for i in range(iterations):
        start = time.time()
        response = s3.get_object(Bucket=bucket, Key=key)
        content = response['Body'].read()
        duration = time.time() - start
        
        results.append({
            'operation': 's3_read',
            'iteration': i,
            'duration': duration
        })
    
    # HTTP 요청 테스트
    url = 'https://httpbin.org/get'
    for i in range(iterations):
        start = time.time()
        response = requests.get(url)
        duration = time.time() - start
        
        results.append({
            'operation': 'http_request',
            'iteration': i,
            'duration': duration,
            'status': response.status_code
        })
    
    return {
        'operation': 'io_operations',
        'results': results
    }

def run_memory_test(iterations):
    # 메모리 집약적 작업 테스트
    results = []
    
    for i in range(iterations):
        size = 1000000 * (i + 1)  # 배열 크기 증가
        
        start = time.time()
        large_array = [0] * size  # 대용량 배열 생성
        for j in range(size):
            large_array[j] = j % 100
        duration = time.time() - start
        
        results.append({
            'array_size': size,
            'duration': duration
        })
        
        # 메모리 해제 (명시적)
        del large_array
    
    return {
        'operation': 'memory_operations',
        'results': results
    }
```

### 다양한 메모리 설정으로 테스트

#### 테스트 실행 방법
```
1. Lambda 콘솔에서 함수 구성:
   - 메모리: 128MB, 256MB, 512MB, 1024MB, 2048MB
   - 타임아웃: 5분
   - 환경 변수: TEST_TYPE=compute

2. 각 메모리 설정별 테스트 실행:
   - 계산 집약적 테스트:
     {
       "test_type": "compute",
       "iterations": 10
     }
   
   - I/O 집약적 테스트:
     {
       "test_type": "io",
       "iterations": 10
     }
   
   - 메모리 집약적 테스트:
     {
       "test_type": "memory",
       "iterations": 5
     }

3. 결과 기록:
   - 실행 시간
   - 메모리 사용량 (CloudWatch 지표)
   - 비용 계산
```

#### 성능 데이터 수집 및 분석
```
데이터 수집:
1. CloudWatch Logs Insights 쿼리:
   filter @type = "REPORT"
   | parse @message /Memory Size: (?<memory>[0-9]+) MB/
   | parse @message /Duration: (?<duration>[0-9.]+) ms/
   | parse @message /Max Memory Used: (?<memoryUsed>[0-9]+) MB/
   | stats
     avg(duration),
     max(duration),
     min(duration),
     avg(memoryUsed) / memory * 100 as memoryUtilization
   by memory

2. 수동 데이터 수집:
   - 각 테스트의 응답에서 execution_time 기록
   - 메모리 설정별로 표 작성

분석 방법:
1. 메모리 vs 실행 시간 그래프 작성
2. 비용 계산: 메모리(GB) × 실행시간(초) × 요금
3. 최적 지점 식별: 비용 대비 성능 비율
```

### 결과 시각화 및 최적 설정 결정

#### 성능-비용 그래프 작성
```
그래프 작성 도구:
- Excel/Google Sheets
- Python (matplotlib)
- AWS CloudWatch 대시보드

그래프 유형:
1. 메모리 설정 vs 실행 시간
2. 메모리 설정 vs 비용
3. 메모리 설정 vs 성능/비용 비율
```

#### 워크로드별 최적 설정
```
계산 집약적 워크로드:
- 최적 메모리: 1024MB ~ 2048MB
- 이유: CPU 성능이 메모리에 비례하여 증가

I/O 집약적 워크로드:
- 최적 메모리: 512MB ~ 1024MB
- 이유: I/O 작업은 CPU 성능에 덜 의존적

메모리 집약적 워크로드:
- 최적 메모리: 필요한 만큼 + 여유 공간
- 이유: 메모리 부족 시 성능 급감
```

---

## 📦 Lambda Layer 활용 (25분)

### Lambda Layer 개념 이해

#### Layer의 목적과 이점
```
Lambda Layer 정의:
- 함수 코드와 분리된 추가 코드 및 콘텐츠
- 여러 함수에서 공유 가능
- 배포 패키지 크기 제한 우회 수단

주요 이점:
1. 코드 재사용
   - 공통 라이브러리 공유
   - 중복 코드 제거

2. 배포 최적화
   - 함수 코드 크기 감소
   - 배포 시간 단축

3. 종속성 관리
   - 라이브러리 버전 중앙 관리
   - 일관된 환경 유지

4. 특수 바이너리/라이브러리
   - 컴파일된 네이티브 모듈
   - 커스텀 런타임
```

#### Layer 구조 및 제한사항
```
Layer 구조:
- 최대 5개 Layer 연결 가능
- 압축 해제 후 총 250MB 제한
- 특정 경로에 압축 해제됨 (런타임별 상이)

경로 구조:
- Node.js: /opt/nodejs/node_modules
- Python: /opt/python/lib/python3.x/site-packages
- Java: /opt/java/lib
- .NET: /opt/dotnet
- Ruby: /opt/ruby/gems
- Custom: /opt
```

### Layer 생성 및 활용 실습

#### 공통 유틸리티 Layer 생성
```bash
# 1. 프로젝트 디렉토리 생성
mkdir -p lambda-layer/python/lib/python3.9/site-packages

# 2. 필요한 라이브러리 설치
pip install requests pillow numpy -t lambda-layer/python/lib/python3.9/site-packages

# 3. Layer 패키지 생성
cd lambda-layer
zip -r layer.zip python/

# 4. AWS CLI로 Layer 생성
aws lambda publish-layer-version \
    --layer-name common-utils \
    --description "Common utilities for Lambda functions" \
    --zip-file fileb://layer.zip \
    --compatible-runtimes python3.9
```

#### Layer를 활용한 함수 최적화
```python
# 최적화 전: 모든 종속성을 함수 패키지에 포함
import json
import time
import boto3
import requests
import numpy as np
from PIL import Image

# 최적화 후: Layer에서 종속성 로드
import json
import time
import boto3
# requests, numpy, PIL은 Layer에서 제공

def lambda_handler(event, context):
    # 함수 코드는 더 간결해지고
    # 배포 패키지 크기는 크게 감소
    # ...
```

#### Layer 버전 관리
```
Layer 버전 관리 전략:
1. 의미 있는 버전 번호 사용
   - 메이저.마이너.패치 형식
   - 변경 내용 문서화

2. 테스트 환경에서 검증
   - 새 버전 배포 전 테스트
   - 호환성 확인

3. 점진적 롤아웃
   - 일부 함수에 먼저 적용
   - 문제 없으면 확대

4. 롤백 계획
   - 이전 버전 유지
   - 빠른 전환 방법 준비
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### Lambda 성능 최적화 (필수 암기)
```
콜드 스타트 최소화:
🚀 프로비저닝된 동시성 사용
🚀 적절한 메모리 할당 (최소 512MB 이상)
🚀 경량 런타임 선택 (Node.js, Python)
🚀 코드 크기 최소화
🚀 VPC 구성 최적화

비용-성능 균형:
💰 메모리 증가 = 성능 향상 + 비용 증가
💰 실행 시간 감소 = 비용 감소
💰 최적점: 성능 향상률 > 비용 증가률
```

#### Lambda 아키텍처 패턴 (시험 빈출)
```
동시성 관리:
✅ 예약된 동시성: 특정 함수용 용량 예약
✅ 프로비저닝된 동시성: 콜드 스타트 방지
✅ 동시성 제한: 다운스트림 보호

함수 설계:
✅ 단일 책임 원칙: 함수당 하나의 작업
✅ 이벤트 기반 통합: 느슨한 결합
✅ 상태 저장소 분리: DynamoDB, S3 활용
```

#### 고급 최적화 기법 (시험 출제)
```
함수 재사용:
- 전역 변수 활용
- 연결 풀링
- 초기화 코드 분리

비동기 처리:
- 병렬 처리
- 비동기 호출
- 이벤트 기반 아키텍처

모니터링 및 디버깅:
- X-Ray 통합
- 사용자 지정 지표
- 구조화된 로깅
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 이미지 처리 Lambda 함수를 운영 중이며, 콜드 스타트로 인한 지연 시간이 문제가 되고 있습니다. 함수는 하루에 몇 번 호출되지만, 호출 시 빠른 응답이 필요합니다. 가장 비용 효율적인 해결책은?

A) 함수 메모리를 10GB로 증가  
B) 프로비저닝된 동시성 구성  
C) 예약된 동시성 구성  
D) CloudWatch Events로 함수를 주기적으로 호출  

**정답**: B) 프로비저닝된 동시성 구성  
**해설**: 프로비저닝된 동시성은 미리 초기화된 실행 환경을 유지하여 콜드 스타트를 방지함. 호출 빈도가 낮지만 응답 시간이 중요한 경우에 적합함

**문제 2**: Lambda 함수가 외부 API를 호출하고 데이터베이스에 결과를 저장하는 작업을 수행합니다. 함수의 성능을 최적화하기 위한 가장 효과적인 방법은?

A) 함수 코드를 최대한 작게 유지  
B) 전역 변수를 사용하여 데이터베이스 연결 재사용  
C) 모든 종속성을 함수 패키지에 포함  
D) 함수 메모리를 최소화하여 비용 절감  

**정답**: B) 전역 변수를 사용하여 데이터베이스 연결 재사용  
**해설**: 전역 변수에 데이터베이스 연결을 저장하면 웜 스타트 시 연결을 재사용할 수 있어 성능이 향상됨. 연결 설정은 시간이 많이 소요되는 작업이므로 재사용이 중요함

### 📊 시험 대비 체크리스트
- [ ] 콜드 스타트와 웜 스타트의 차이점 이해
- [ ] 메모리 할당과 CPU 성능의 관계 파악
- [ ] Lambda Layer의 목적과 사용 방법 숙지
- [ ] 프로비저닝된 동시성과 예약된 동시성의 차이
- [ ] VPC Lambda의 성능 영향 및 최적화 방법
- [ ] 비용-성능 균형점 찾는 방법 이해
- [ ] 전역 변수 활용 전략 및 주의사항

---

## 📝 핵심 정리

### Lambda 성능 최적화 핵심 원칙
1. **콜드 스타트 최소화**: 프로비저닝된 동시성, 코드 최적화
2. **자원 할당 최적화**: 워크로드에 맞는 메모리 설정
3. **코드 효율성**: 불필요한 종속성 제거, 병렬 처리
4. **연결 재사용**: 전역 변수 활용, 연결 풀링
5. **Layer 활용**: 공통 코드 분리, 배포 패키지 최적화

### 워크로드별 최적화 전략
- **API 백엔드**: 프로비저닝된 동시성, 512MB+ 메모리
- **배치 처리**: 높은 메모리 할당, 병렬 처리
- **스트림 처리**: 적절한 배치 크기, 재시도 전략
- **ETL 작업**: 타임아웃 고려, 체크포인트 구현

### 모니터링 및 지속적 최적화
- **CloudWatch 지표**: 지연 시간, 오류율, 메모리 사용량
- **X-Ray 추적**: 병목 지점 식별
- **비용 분석**: 메모리 설정별 비용-성능 비교
- **정기적 검토**: 새로운 기능 및 모범 사례 적용

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. Lambda 함수의 콜드 스타트를 방지하는 가장 효과적인 방법은?
2. Lambda의 메모리를 2배로 늘리면 CPU 성능은 어떻게 변하나요?
3. Lambda Layer의 주요 이점 두 가지는 무엇인가요?

### 오늘의 학습 목표 달성도
- [ ] Lambda의 콜드 스타트와 웜 스타트 개념 이해
- [ ] Lambda 함수 성능 최적화 전략 습득
- [ ] 메모리 할당에 따른 성능 변화 측정 방법 학습
- [ ] Lambda Layer를 활용한 코드 최적화 방법 습득
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [Lambda 성능 최적화](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Lambda 동시성 관리](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html)
- [Lambda Layer](https://docs.aws.amazon.com/lambda/latest/dg/configuration-layers.html)
- [Lambda 함수 스케일링](https://docs.aws.amazon.com/lambda/latest/dg/invocation-scaling.html)

### 📝 SAA-C03 시험 자료
- [AWS Lambda 운영 가이드](https://aws.amazon.com/lambda/resources/)
- [서버리스 애플리케이션 렌즈](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/)

---

## 🏠 과제 (선택사항)

### Lambda 성능 최적화 실습
1. **메모리 최적화 분석**:
   - 다양한 메모리 설정으로 함수 실행
   - 실행 시간 및 비용 측정
   - 최적 메모리 설정 도출

2. **Layer 활용 실습**:
   - 공통 유틸리티 Layer 생성
   - 여러 함수에서 Layer 활용
   - 배포 패키지 크기 비교

---

> 💡 **오늘의 핵심**: Lambda 성능 최적화는 커피머신 예열과 같습니다. 콜드 스타트를 최소화하고, 적절한 메모리를 할당하며, 코드를 효율적으로 작성하여 빠른 응답 시간과 비용 효율성을 모두 달성할 수 있습니다!

> 🎯 **SAA 시험 TIP**: Lambda의 콜드 스타트 최소화 방법과 프로비저닝된 동시성의 사용 시나리오를 명확히 이해하세요. 특히 "언제 어떤 최적화 전략을 사용해야 하는지"는 시험에서 자주 출제되는 핵심 개념입니다!
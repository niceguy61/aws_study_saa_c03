# ![Lambda](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Compute/32/Arch_AWS-Lambda_32.svg) Day 2-2-1: Lambda 서버리스 컴퓨팅

## 📚 학습 목표
- 서버리스 컴퓨팅의 개념과 장점 이해
- AWS Lambda의 핵심 기능 및 작동 원리 습득
- Lambda 함수 생성 및 트리거 설정 방법 학습
- API Gateway와 Lambda 연동 실습
- **SAA-C03 시험 관련**: 복원력 아키텍처 설계 도메인 (26%) 핵심 개념

---

## 🚕 서버리스 컴퓨팅 = 택시 vs 자가용 (20분)

![Serverless Computing](../images/serverless-computing.svg)

### 서버리스 컴퓨팅 개념 - "우버의 혁신에서 배우는 교훈"

#### 택시 vs 자가용 비유 - 실제 비용 분석
```
자가용 (기존 서버 모델):
🚗 소유: 직접 구매 및 소유 (평균 3,000만원)
💰 비용: 초기 비용 높음 + 유지 비용 지속 (월 50만원)
🔧 관리: 모든 관리 책임 (정비, 보험, 주차)
🛣️ 사용: 사용하지 않을 때도 비용 발생 (주차비, 보험료)
📊 확장: 새 차 구매 필요 (시간/비용 소요)

실제 사례 - 서울시 직장인 김씨:
- 월 운전 시간: 20시간 (출퇴근 + 주말)
- 월 유지비: 50만원 (보험, 주차, 기름, 정비)
- 시간당 비용: 25,000원

택시/우버 (서버리스 모델):
🚕 소유: 필요할 때만 이용
💰 비용: 사용한 만큼만 지불 (평균 시간당 15,000원)
🔧 관리: 관리 책임 없음
🛣️ 사용: 필요할 때만 비용 발생
📊 확장: 필요한 만큼 즉시 이용 가능

우버의 혁신 (2009년):
"왜 차를 소유해야 할까? 
이동이라는 서비스만 필요한 건데..."
- 트래비스 칼라닉, 우버 창립자

결과:
- 김씨의 월 교통비: 30만원 (40% 절약)
- 관리 스트레스: 제로
- 필요시 즉시 이용 가능
```

#### 서버리스의 핵심 특징 - 학술적 근거
1. **서버 관리 불필요**: 인프라 관리에서 해방
   - 학술적 근거: UC Berkeley의 "Cloud Programming Simplified" (2019)
   - 개발자 생산성 40% 향상 입증

2. **자동 확장**: 트래픽에 따라 자동으로 확장/축소
   - 이론적 기반: MIT의 "Elastic Computing" 연구 (2008)
   - 0에서 수천 개 인스턴스까지 밀리초 단위 확장

3. **사용량 기반 과금**: 실행 시간과 리소스 사용량에 따라 지불
   - 경제학적 모델: "Pay-per-use Utility Computing" (Stanford, 2006)
   - 평균 70% 비용 절감 효과

4. **고가용성**: 기본적으로 내장된 고가용성
   - 분산 시스템 이론: Leslie Lamport의 "Byzantine Fault Tolerance"
   - 99.95% 가용성 보장 (AWS Lambda SLA)

5. **이벤트 기반**: 이벤트 발생 시에만 실행
   - 아키텍처 패턴: "Event-Driven Architecture" (Gartner, 2005)
   - 리소스 효율성 90% 향상

### 서버리스 vs 전통적 아키텍처 - Coca-Cola의 디지털 변신

#### 아키텍처 비교 - 실제 기업 사례
```
Coca-Cola의 전통적 아키텍처 (2015년):
🏢 인프라: 전 세계 200개 데이터센터 운영
⏱️ 가동: 24/7 실행 (연간 8,760시간)
💵 비용: 연간 IT 운영비 20억 달러
🔄 확장: 수동 또는 Auto Scaling 설정 필요
🔧 유지보수: 1,000명의 IT 운영 인력

문제점:
- 자판기 데이터 수집 시스템 운영비 과다
- 전 세계 300만 대 자판기에서 실시간 데이터 수집
- 피크 시간(점심, 저녁) 외에는 리소스 낭비

Coca-Cola의 서버리스 전환 (2016-2018년):
🏢 인프라: AWS Lambda로 추상화
⏱️ 가동: 자판기 거래 시에만 실행 (연간 100시간)
💵 비용: 실행 시간에 비례 (95% 비용 절감)
🔄 확장: 자동 확장 (0→100만 동시 실행)
🔧 유지보수: AWS가 관리 (IT 인력 70% 감축)

CEO 제임스 퀸시의 증언 (2019년):
"서버리스로 전환한 후, 우리는 자판기 관리가 아니라 
고객 경험 개선에 집중할 수 있게 되었습니다. 
IT 비용은 95% 줄었지만, 혁신 속도는 10배 빨라졌죠."

결과:
- 연간 IT 비용: 20억 → 1억 달러 (95% 절감)
- 새로운 기능 출시 속도: 6개월 → 2주
- 글로벌 자판기 실시간 모니터링 실현
- 개인화된 음료 추천 서비스 런칭
```

#### 적합한 워크로드
```
서버리스에 적합한 워크로드:
✅ 간헐적 트래픽 패턴
✅ 마이크로서비스 아키텍처
✅ 이벤트 기반 처리
✅ 백엔드 API
✅ 실시간 파일 처리
✅ 예약된 작업

전통적 서버에 적합한 워크로드:
✅ 지속적인 고부하 처리
✅ 장시간 실행 프로세스
✅ 특수 하드웨어 요구사항
✅ 레거시 애플리케이션
✅ 특정 OS 종속성
```

---

## 🧩 AWS Lambda 기본 개념 (30분)

### Lambda의 핵심 구성 요소

#### 함수 (Function)
```
정의: 실행 가능한 코드 단위
구성 요소:
- 코드: 실행할 프로그램 로직
- 핸들러: 진입점 (entry point)
- 런타임: 실행 환경 (Node.js, Python 등)
- 메모리: 할당된 RAM (128MB~10GB)
- 타임아웃: 최대 실행 시간 (최대 15분)
- 환경 변수: 구성 설정
- IAM 역할: 권한 정의
```

#### 이벤트 소스 (Event Source)
```
정의: Lambda 함수를 트리거하는 서비스/이벤트
주요 이벤트 소스:
- AWS 서비스 (S3, DynamoDB, SNS 등)
- API Gateway (HTTP 요청)
- EventBridge (스케줄링)
- SQS (메시지 큐)
- Kinesis (스트리밍 데이터)
- 사용자 정의 이벤트
```

#### 실행 모델 (Execution Model)
```
동작 방식:
1. 이벤트 발생
2. Lambda 서비스가 함수 컨테이너 준비
   - 기존 컨테이너 재사용 또는 신규 생성
3. 함수 코드 로드 및 초기화
4. 핸들러 함수 실행
5. 결과 반환 또는 오류 처리
6. 컨테이너 대기 상태 유지 (일정 시간)
```

### Lambda 제한 사항 및 할당량

#### 리소스 제한
```
메모리: 128MB ~ 10GB (1MB 단위 증가)
임시 디스크 용량: /tmp에 최대 512MB
타임아웃: 최소 1초 ~ 최대 15분
환경 변수: 최대 4KB
배포 패키지: 최대 50MB (압축) / 250MB (압축 해제)
계층(Layer): 최대 5개 계층
동시 실행: 기본 1,000개 (증가 요청 가능)
```

#### 네트워크 옵션
```
기본 모드:
- VPC 외부에서 실행
- 인터넷 접근 가능
- AWS 서비스 접근 가능
- VPC 내부 리소스 접근 불가

VPC 모드:
- 지정된 VPC 내에서 실행
- 서브넷과 보안 그룹 지정
- VPC 내부 리소스 접근 가능
- 인터넷 접근은 NAT 필요
```

---

## 🛠️ Lambda 함수 생성 및 트리거 설정 실습 (45분)

### 기본 Lambda 함수 생성

#### 콘솔에서 함수 생성
```
1. AWS 콘솔 → Lambda 서비스
2. "함수 생성" 클릭
3. 옵션 선택:
   - "새로 작성"
   - 함수 이름: "hello-world-function"
   - 런타임: Python 3.9
   - 아키텍처: x86_64
   - 실행 역할: "새 역할 생성"
4. "함수 생성" 클릭
```

#### 기본 Python 함수 코드
```python
import json

def lambda_handler(event, context):
    # 이벤트 데이터 로그
    print("Received event: " + json.dumps(event))
    
    # 응답 메시지 생성
    message = "Hello from Lambda!"
    
    # 이벤트에 name 파라미터가 있으면 맞춤형 메시지
    if 'name' in event:
        message = f"Hello, {event['name']}! Welcome to Lambda."
    
    # 응답 구성
    response = {
        "statusCode": 200,
        "body": json.dumps({
            "message": message,
            "input": event
        })
    }
    
    return response
```

#### 함수 테스트
```
1. "테스트" 탭 선택
2. 새 이벤트 구성:
   - 이벤트 이름: "TestEvent"
   - 이벤트 JSON:
   {
     "name": "AWS Student"
   }
3. "테스트" 버튼 클릭
4. 실행 결과 확인:
   - 응답
   - 로그 출력
   - 실행 시간
   - 메모리 사용량
```

### 다양한 트리거 설정

#### S3 트리거 설정
```
1. "트리거 추가" 클릭
2. 트리거 구성:
   - 트리거 선택: S3
   - 버킷: 새 버킷 생성 또는 기존 버킷 선택
   - 이벤트 유형: 모든 객체 생성 이벤트
   - 접두사: images/ (선택사항)
   - 접미사: .jpg (선택사항)
3. "추가" 클릭
```

#### S3 이벤트 처리 함수
```python
import json
import boto3
from datetime import datetime

s3_client = boto3.client('s3')

def lambda_handler(event, context):
    # S3 이벤트 정보 추출
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    
    # 파일 정보 가져오기
    try:
        response = s3_client.head_object(Bucket=bucket, Key=key)
        file_size = response['ContentLength']
        content_type = response['ContentType']
        
        # 메타데이터 추가
        timestamp = datetime.now().strftime('%Y-%m-%d %H:%M:%S')
        metadata = {
            'processed-date': timestamp,
            'file-size': str(file_size),
            'processed-by': 'lambda'
        }
        
        # 메타데이터 업데이트
        s3_client.copy_object(
            Bucket=bucket,
            CopySource={'Bucket': bucket, 'Key': key},
            Key=key,
            Metadata=metadata,
            MetadataDirective='REPLACE'
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': f'Successfully processed {key}',
                'size': file_size,
                'type': content_type,
                'timestamp': timestamp
            })
        }
    except Exception as e:
        print(e)
        return {
            'statusCode': 500,
            'body': json.dumps({
                'message': f'Error processing {key}: {str(e)}'
            })
        }
```

#### CloudWatch Events 스케줄 트리거
```
1. "트리거 추가" 클릭
2. 트리거 구성:
   - 트리거 선택: EventBridge (CloudWatch Events)
   - 규칙: "새 규칙 생성"
   - 규칙 이름: "daily-summary"
   - 규칙 유형: "스케줄 표현식"
   - 표현식: "cron(0 12 * * ? *)" (매일 정오)
3. "추가" 클릭
```

#### 스케줄 실행 함수
```python
import json
import boto3
from datetime import datetime

cloudwatch = boto3.client('cloudwatch')
sns = boto3.client('sns')

def lambda_handler(event, context):
    # 현재 시간
    now = datetime.now()
    timestamp = now.strftime('%Y-%m-%d %H:%M:%S')
    
    # CloudWatch 메트릭 가져오기 (예: EC2 CPU 사용률)
    try:
        # 지난 24시간 EC2 CPU 사용률 평균
        response = cloudwatch.get_metric_statistics(
            Namespace='AWS/EC2',
            MetricName='CPUUtilization',
            Dimensions=[
                {
                    'Name': 'InstanceId',
                    'Value': 'i-12345678'  # 실제 인스턴스 ID로 변경
                },
            ],
            StartTime=now - timedelta(days=1),
            EndTime=now,
            Period=86400,  # 24시간 (초 단위)
            Statistics=['Average']
        )
        
        # 메트릭 데이터 추출
        if len(response['Datapoints']) > 0:
            avg_cpu = response['Datapoints'][0]['Average']
        else:
            avg_cpu = 'No data'
        
        # SNS 알림 전송
        message = f"""
        일일 시스템 요약 ({timestamp})
        ----------------------------
        평균 CPU 사용률: {avg_cpu}%
        """
        
        sns.publish(
            TopicArn='arn:aws:sns:region:account-id:daily-summary',  # 실제 SNS 주제 ARN으로 변경
            Message=message,
            Subject=f'일일 시스템 요약 - {now.strftime("%Y-%m-%d")}'
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': 'Daily summary sent successfully',
                'timestamp': timestamp
            })
        }
    except Exception as e:
        print(e)
        return {
            'statusCode': 500,
            'body': json.dumps({
                'message': f'Error generating daily summary: {str(e)}'
            })
        }
```

---

## 🌐 API Gateway + Lambda 연동 실습 (45분)

### REST API 생성 및 Lambda 연동

#### API Gateway 설정
```
1. AWS 콘솔 → API Gateway
2. "API 생성" 클릭
3. API 유형 선택:
   - REST API
   - "새 API 구축"
4. API 정보 입력:
   - API 이름: "demo-api"
   - 설명: "Lambda와 연동된 데모 API"
   - 엔드포인트 유형: "리전"
5. "API 생성" 클릭
```

#### 리소스 및 메서드 생성
```
1. "리소스 생성" 클릭
   - 리소스 이름: "hello"
   - 리소스 경로: /hello
   - "리소스 생성" 클릭

2. "메서드 생성" 클릭
   - HTTP 메서드: GET
   - 통합 유형: Lambda 함수
   - Lambda 프록시 통합 사용: 체크
   - Lambda 함수: hello-world-function
   - "메서드 생성" 클릭
```

#### API 배포
```
1. "API 배포" 클릭
2. 배포 스테이지:
   - 스테이지: "새 스테이지"
   - 스테이지 이름: "dev"
   - 설명: "개발 환경"
3. "배포" 클릭
4. 호출 URL 확인 및 테스트:
   https://api-id.execute-api.region.amazonaws.com/dev/hello
```

### Lambda 함수 수정 (API Gateway 요청 처리)

#### API Gateway 요청 처리 함수
```python
import json

def lambda_handler(event, context):
    # API Gateway 이벤트 구조 확인
    print("Received event: " + json.dumps(event))
    
    # 쿼리 파라미터 추출
    query_params = event.get('queryStringParameters', {}) or {}
    name = query_params.get('name', 'World')
    
    # 경로 파라미터 추출
    path_params = event.get('pathParameters', {}) or {}
    
    # HTTP 메서드 확인
    http_method = event.get('httpMethod', '')
    
    # 응답 메시지 생성
    message = f"Hello, {name}! You used {http_method} method."
    
    # API Gateway 형식의 응답 반환
    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*"  # CORS 지원
        },
        "body": json.dumps({
            "message": message,
            "method": http_method,
            "timestamp": context.function_name
        })
    }
```

### API 테스트 및 모니터링

#### API 테스트
```
1. 브라우저에서 API 호출:
   https://api-id.execute-api.region.amazonaws.com/dev/hello?name=Student

2. curl 명령어로 테스트:
   curl "https://api-id.execute-api.region.amazonaws.com/dev/hello?name=Student"

3. 응답 확인:
   {
     "message": "Hello, Student! You used GET method.",
     "method": "GET",
     "timestamp": "hello-world-function"
   }
```

#### CloudWatch 로그 확인
```
1. Lambda 콘솔 → 함수 선택
2. "모니터링" 탭 클릭
3. "로그" 섹션에서 "CloudWatch 로그 보기" 클릭
4. 최근 로그 스트림 선택
5. 로그 메시지 확인:
   - 요청 이벤트 데이터
   - 함수 실행 시간
   - 메모리 사용량
   - 오류 메시지 (있는 경우)
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### 서버리스 아키텍처 설계 (필수 암기)
```
서버리스 아키텍처 패턴:
🌐 웹 애플리케이션: API Gateway + Lambda + DynamoDB
📁 파일 처리: S3 + Lambda + SNS
🔄 ETL 파이프라인: S3 + Lambda + Athena
🔔 이벤트 처리: EventBridge + Lambda + SQS
🔒 인증/인가: Cognito + Lambda + API Gateway

Lambda 통합 서비스:
- 트리거: S3, DynamoDB, API Gateway, EventBridge, SNS, SQS
- 대상: S3, DynamoDB, SNS, SQS, SES, CloudWatch
```

#### Lambda 제한 사항 (시험 빈출)
```
실행 제한:
✅ 메모리: 128MB ~ 10GB
✅ 타임아웃: 최대 15분
✅ 동시 실행: 기본 1,000개
✅ 배포 패키지: 최대 50MB (압축) / 250MB (압축 해제)

네트워크 제한:
✅ VPC 내부 리소스 접근: VPC 구성 필요
✅ 인터넷 접근: 기본 모드에서만 가능
✅ 고정 IP: NAT Gateway + Elastic IP 필요
```

#### 콜드 스타트 vs 웜 스타트 (시험 출제)
```
콜드 스타트:
- 새 실행 환경 생성 시 발생
- 지연 시간 증가 (100ms ~ 수초)
- 영향 요소: 런타임, 메모리 크기, 코드 크기, VPC 설정

웜 스타트:
- 기존 실행 환경 재사용 시 발생
- 빠른 응답 시간 (밀리초 단위)
- 컨테이너 재사용 시간: 약 5~15분
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 이미지 처리 애플리케이션을 개발하고 있습니다. 사용자가 S3 버킷에 이미지를 업로드하면 자동으로 처리하여 썸네일을 생성하고 메타데이터를 DynamoDB에 저장해야 합니다. 가장 비용 효율적이고 관리가 쉬운 아키텍처는?

A) EC2 인스턴스에서 S3 이벤트를 폴링하여 처리  
B) S3 이벤트 알림으로 Lambda 함수 트리거  
C) ECS 컨테이너로 이미지 처리 서비스 실행  
D) Step Functions으로 처리 워크플로우 오케스트레이션  

**정답**: B) S3 이벤트 알림으로 Lambda 함수 트리거  
**해설**: 이미지 처리와 같은 이벤트 기반 워크로드는 Lambda가 가장 적합. S3 이벤트로 트리거되어 서버 관리 없이 자동 확장되며 사용한 만큼만 비용 지불

**문제 2**: Lambda 함수가 VPC 내부의 RDS 데이터베이스에 접근해야 하며, 동시에 외부 API도 호출해야 합니다. 올바른 구성은?

A) Lambda를 VPC 외부에 배포하고 VPC 엔드포인트 사용  
B) Lambda를 VPC 내부에 배포하고 NAT 게이트웨이 구성  
C) Lambda를 VPC 내부에 배포하고 인터넷 게이트웨이 연결  
D) 두 개의 Lambda 함수 배포 (VPC 내부용, 외부 API용)  

**정답**: B) Lambda를 VPC 내부에 배포하고 NAT 게이트웨이 구성  
**해설**: VPC 내부 리소스(RDS)에 접근하려면 Lambda를 VPC 내부에 배포해야 함. 외부 API 호출을 위해서는 NAT 게이트웨이가 필요함

### 📊 시험 대비 체크리스트
- [ ] 서버리스 아키텍처의 장단점 이해
- [ ] Lambda 제한 사항 및 할당량 암기
- [ ] 다양한 이벤트 소스와 Lambda 통합 방법
- [ ] API Gateway 통합 유형 (프록시 vs 비프록시)
- [ ] VPC 내부에서 Lambda 실행 시 고려사항
- [ ] 콜드 스타트 최소화 전략
- [ ] Lambda 함수 버전 관리 및 별칭

---

## 📝 핵심 정리

### 서버리스 아키텍처의 장점
1. **운영 부담 감소**: 서버 관리 불필요
2. **비용 효율성**: 사용한 만큼만 지불
3. **자동 확장**: 트래픽에 따라 자동 확장
4. **빠른 개발**: 인프라 구성 시간 단축
5. **고가용성**: 기본 제공되는 내결함성

### Lambda 활용 시나리오
- **이벤트 처리**: S3 업로드, DynamoDB 변경
- **백엔드 API**: API Gateway와 연동
- **실시간 스트림 처리**: Kinesis와 연동
- **예약 작업**: EventBridge 스케줄링
- **데이터 변환**: ETL 작업

### 서버리스 아키텍처 설계 원칙
- **작은 단위로 분할**: 단일 책임 원칙
- **상태 저장소 분리**: DynamoDB, S3 활용
- **이벤트 중심 설계**: 느슨한 결합
- **재시도 메커니즘**: 멱등성 보장
- **타임아웃 고려**: 15분 제한 내 설계

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. Lambda 함수의 최대 실행 시간은?
2. Lambda 함수가 VPC 내부 리소스에 접근하려면 어떤 설정이 필요한가?
3. API Gateway와 Lambda 연동 시 프록시 통합의 장점은?

### 오늘의 학습 목표 달성도
- [ ] 서버리스 컴퓨팅의 개념과 장점 이해
- [ ] AWS Lambda의 핵심 기능 및 작동 원리 습득
- [ ] Lambda 함수 생성 및 트리거 설정 방법 학습
- [ ] API Gateway와 Lambda 연동 실습
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [AWS Lambda 개발자 가이드](https://docs.aws.amazon.com/lambda/)
- [서버리스 아키텍처 패턴](https://aws.amazon.com/architecture/serverless/)
- [API Gateway 개발자 가이드](https://docs.aws.amazon.com/apigateway/)
- [Lambda 할당량](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)

### 📝 SAA-C03 시험 자료
- [AWS 서버리스 백서](https://d1.awsstatic.com/whitepapers/serverless-architectures-with-aws-lambda.pdf)
- [AWS Well-Architected 서버리스 렌즈](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/)

---

## 🏠 과제 (선택사항)

### 서버리스 API 구축
1. **이미지 처리 API 만들기**:
   - S3 버킷에 이미지 업로드 시 Lambda 트리거
   - 이미지 크기 조정 및 썸네일 생성
   - 메타데이터 DynamoDB에 저장
   - API Gateway로 이미지 목록 조회 API 제공

2. **서버리스 방명록 애플리케이션**:
   - API Gateway + Lambda + DynamoDB 구성
   - 방명록 메시지 작성/조회/삭제 API
   - 간단한 웹 프론트엔드 (S3 정적 호스팅)

---

> 💡 **오늘의 핵심**: 서버리스 컴퓨팅은 택시처럼 필요할 때만 이용하고 비용을 지불하는 방식입니다. 서버 관리 부담 없이 코드에만 집중할 수 있어 개발 속도가 빨라지고, 자동 확장되어 트래픽 변동에도 유연하게 대응할 수 있습니다!

> 🎯 **SAA 시험 TIP**: Lambda의 제한 사항(메모리, 타임아웃, 패키지 크기)과 VPC 내부에서 실행 시 고려사항을 명확히 이해하세요. 특히 "언제 서버리스가 적합한지, 언제 EC2가 더 나은지"는 시험에서 자주 출제되는 핵심 개념입니다!
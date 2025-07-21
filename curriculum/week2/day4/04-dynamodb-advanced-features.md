# Day 2-4-4: DynamoDB 고급 기능

## 📚 학습 목표
- DynamoDB Streams 및 Global Tables의 작동 원리 이해
- DAX(DynamoDB Accelerator) 캐시 구성 및 활용 방법 습득
- DynamoDB 트랜잭션 처리 메커니즘 및 구현 방법 학습
- 고급 DynamoDB 기능을 활용한 확장성 있는 아키텍처 설계 능력 개발
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## 📚 DynamoDB Streams 및 Global Tables (30분)

![DynamoDB Streams and Global Tables](../images/dynamodb-streams-global-tables.svg)

### DynamoDB Streams 개요

#### 스트림 작동 원리
```
DynamoDB Streams 정의:
- 테이블의 데이터 변경 사항을 시간 순서대로 캡처
- 최대 24시간 동안 변경 레코드 유지
- 완전 관리형 변경 데이터 캡처(CDC) 솔루션
- 각 레코드는 정확히 한 번 나타남 (중복 가능)

스트림 레코드 구조:
- 이벤트 ID: 변경 사항의 고유 식별자
- 이벤트 유형: INSERT, MODIFY, REMOVE
- 타임스탬프: 변경 발생 시간
- 항목 데이터: 변경 전/후 상태 (구성에 따라)

스트림 뷰 유형:
1. KEYS_ONLY: 수정된 항목의 키 속성만
2. NEW_IMAGE: 수정 후 항목의 전체 이미지
3. OLD_IMAGE: 수정 전 항목의 전체 이미지
4. NEW_AND_OLD_IMAGES: 수정 전후 항목의 전체 이미지
```

#### Lambda와의 통합
```
Lambda 트리거 설정:
1. DynamoDB 테이블에 스트림 활성화
2. Lambda 함수 생성
3. DynamoDB 스트림을 이벤트 소스로 구성
4. 배치 크기 및 시작 위치 설정

Lambda 함수 구현 예시 (Node.js):
```javascript
exports.handler = async (event) => {
    for (const record of event.Records) {
        const eventName = record.eventName;
        
        // 이벤트 유형에 따른 처리
        if (eventName === 'INSERT') {
            const newItem = record.dynamodb.NewImage;
            await processNewItem(newItem);
        } else if (eventName === 'MODIFY') {
            const oldItem = record.dynamodb.OldImage;
            const newItem = record.dynamodb.NewImage;
            await processModifiedItem(oldItem, newItem);
        } else if (eventName === 'REMOVE') {
            const oldItem = record.dynamodb.OldImage;
            await processRemovedItem(oldItem);
        }
    }
    return { statusCode: 200 };
};
```

일반적인 사용 사례:
- 파생 테이블 업데이트
- 검색 인덱스 동기화
- 캐시 무효화
- 알림 전송
- 감사 로그 생성
- 데이터 복제
```

#### 스트림 처리 모범 사례
```
오류 처리 전략:
- 데드 레터 큐(DLQ) 구성
- 멱등성 보장
- 재시도 로직 구현
- 부분 배치 실패 처리

성능 최적화:
- 적절한 배치 크기 설정 (기본 100)
- 병렬 처리 활용
- 처리 시간 모니터링
- 스로틀링 방지

모니터링 및 디버깅:
- CloudWatch 지표 활용
- Lambda 로그 분석
- 이벤트 소스 매핑 상태 확인
- 재시도 횟수 및 실패율 추적
```

### Global Tables 이해 및 구성

#### Global Tables 개요
```
Global Tables 정의:
- 다중 리전 복제 솔루션
- 액티브-액티브 구성 (모든 리전에서 읽기/쓰기)
- 지연 시간 단축 및 재해 복구 지원
- 리전 간 최종 일관성 모델

요구 사항:
- DynamoDB Streams 활성화 필요
- 모든 리전에서 동일한 테이블 이름
- 모든 리전에서 동일한 파티션 키
- 모든 리전에서 동일한 용량 모드 권장
```

#### 복제 및 충돌 해결
```
복제 프로세스:
1. 리전 A에서 항목 변경
2. DynamoDB Streams가 변경 사항 캡처
3. AWS 서비스가 변경 사항을 다른 리전으로 전파
4. 다른 리전의 테이블에 변경 사항 적용
5. 양방향 복제 완료

충돌 해결 전략:
- 마지막 작성자 우선(기본값)
- 타임스탬프 기반 해결
- 애플리케이션 수준 해결

지연 시간 고려사항:
- 일반적으로 리전 간 1초 미만
- 네트워크 상태에 따라 변동
- 최종 일관성 모델 인식
- 애플리케이션 설계에 지연 고려
```

#### 구성 및 모니터링
```
Global Table 생성 단계:
1. 소스 테이블 생성 (Streams 활성화)
2. DynamoDB 콘솔 → 테이블 선택
3. "Global Tables" 탭 → "복제본 생성"
4. 추가 리전 선택
5. 용량 설정 구성
6. "복제본 생성" 클릭

AWS CLI를 통한 생성:
```bash
# 글로벌 테이블 버전 2019.11.21 사용
aws dynamodb create-table \
    --table-name global-table \
    --attribute-definitions AttributeName=PK,AttributeType=S \
    --key-schema AttributeName=PK,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST \
    --stream-specification StreamViewType=NEW_AND_OLD_IMAGES

# 복제본 추가
aws dynamodb create-table \
    --table-name global-table \
    --attribute-definitions AttributeName=PK,AttributeType=S \
    --key-schema AttributeName=PK,KeyType=HASH \
    --billing-mode PAY_PER_REQUEST \
    --stream-specification StreamViewType=NEW_AND_OLD_IMAGES \
    --region us-west-2

# 글로벌 테이블로 구성
aws dynamodb update-table \
    --table-name global-table \
    --replica-updates 'Create={RegionName=us-west-2}'
```

모니터링 지표:
- ReplicationLatency
- PendingReplicationCount
- FailedReplicationCount
- ReplicationItemCount
```

---

## 🛠️ DAX 캐시 구성 (35분)

### DAX 개요 및 아키텍처

#### DAX 작동 원리
```
DAX(DynamoDB Accelerator) 정의:
- DynamoDB용 완전 관리형 인메모리 캐시
- 마이크로초 수준의 읽기 성능 제공
- 읽기 집약적 워크로드에 최적화
- 기존 DynamoDB API와 호환

캐싱 메커니즘:
1. 항목 캐시:
   - GetItem, BatchGetItem 작업 결과 캐싱
   - 기본 TTL: 5분
   - 키 기반 캐싱

2. 쿼리 캐시:
   - Query, Scan 작업 결과 캐싱
   - 기본 TTL: 5분
   - 파라미터 기반 캐싱

DAX 클러스터 구성:
- 기본 노드 + 복제본 노드 (최대 10개)
- 노드 유형: dax.r4.large, dax.r4.2xlarge 등
- 가용 영역 분산 배치
- VPC 내 배포
```

#### DAX vs DynamoDB 직접 액세스
```
성능 비교:
- 캐시 히트: 마이크로초 단위 지연 시간
- 캐시 미스: 밀리초 단위 지연 시간 (DynamoDB 직접 액세스)
- 쓰기 작업: DAX를 통해 DynamoDB로 직접 전달

일관성 모델:
- DAX: 최종 일관성 (캐시 TTL 기반)
- DynamoDB 직접 액세스: 강력한 일관성 또는 최종 일관성

적합한 사용 사례:
- DAX 적합: 읽기 집약적, 반복 읽기, 최종 일관성 허용
- 직접 액세스 적합: 쓰기 집약적, 강력한 일관성 필요, 낮은 캐시 히트율
```

#### 워크로드별 최적화
```
읽기 집약적 워크로드:
- 높은 읽기/쓰기 비율 (90/10 이상)
- 반복적인 읽기 패턴
- 일관된 액세스 패턴
- 예: 제품 카탈로그, 사용자 프로필

쿼리 집약적 워크로드:
- 동일한 쿼리 반복 실행
- 대규모 결과 집합
- 페이지네이션 사용
- 예: 검색 결과, 필터링된 목록

혼합 워크로드:
- 읽기/쓰기 균형 (70/30)
- 캐시 가능한 읽기 패턴 식별
- 강력한 일관성이 필요한 작업 분리
- 예: 소셜 미디어 피드, 게임 상태
```

### DAX 구현 및 통합

#### DAX 클러스터 생성
```
사전 요구사항:
- VPC 및 서브넷 구성
- 보안 그룹 설정
- IAM 역할 생성 (AmazonDynamoDBFullAccess)
- 서비스 연결 역할 활성화

AWS 콘솔을 통한 생성:
1. DynamoDB 콘솔 → "DAX" → "클러스터 생성"
2. 클러스터 설정:
   - 클러스터 이름
   - 노드 유형 선택
   - 클러스터 크기 (노드 수)
   - 서브넷 그룹 선택
   - IAM 역할 지정
3. 보안 설정:
   - 보안 그룹 선택
   - 암호화 설정
4. "클러스터 생성" 클릭

AWS CLI를 통한 생성:
```bash
# 서브넷 그룹 생성
aws dax create-subnet-group \
    --subnet-group-name dax-subnet-group \
    --subnet-ids subnet-12345678 subnet-23456789

# DAX 클러스터 생성
aws dax create-cluster \
    --cluster-name dax-cluster \
    --node-type dax.r4.large \
    --replication-factor 3 \
    --iam-role-arn arn:aws:iam::123456789012:role/DAXServiceRole \
    --subnet-group dax-subnet-group \
    --security-group-ids sg-12345678
```

#### 애플리케이션 통합
```
DAX 클라이언트 설치:
- Node.js: amazon-dax-client
- Java: amazon-dax-client
- Python: amazondax
- .NET: AWSSDK.DAX
- Go: aws-dax-go

Node.js 통합 예시:
```javascript
const AmazonDaxClient = require('amazon-dax-client');
const AWS = require('aws-sdk');

// DAX 클라이언트 설정
const dax = new AmazonDaxClient({
    endpoints: ['dax-cluster.region.amazonaws.com:8111'],
    region: 'us-east-1'
});

// DynamoDB 클라이언트 설정 (비교용)
const dynamodb = new AWS.DynamoDB.DocumentClient();

// DAX를 통한 항목 조회
async function getItemWithDAX(id) {
    const params = {
        TableName: 'Products',
        Key: { 'ProductId': id }
    };
    
    try {
        const result = await dax.get(params).promise();
        return result.Item;
    } catch (err) {
        console.error('DAX 조회 오류:', err);
        throw err;
    }
}

// 직접 DynamoDB 조회 (비교용)
async function getItemWithDynamoDB(id) {
    const params = {
        TableName: 'Products',
        Key: { 'ProductId': id }
    };
    
    try {
        const result = await dynamodb.get(params).promise();
        return result.Item;
    } catch (err) {
        console.error('DynamoDB 조회 오류:', err);
        throw err;
    }
}
```

Java 통합 예시:
```java
// DAX 클라이언트 설정
AmazonDaxClientBuilder daxClientBuilder = AmazonDaxClientBuilder.standard()
    .withRegion("us-east-1")
    .withEndpointConfiguration("dax-cluster.region.amazonaws.com:8111");
    
AmazonDynamoDB daxClient = daxClientBuilder.build();
DynamoDBMapper daxMapper = new DynamoDBMapper(daxClient);

// DynamoDB 클라이언트 설정 (비교용)
AmazonDynamoDBClientBuilder dynamoDbClientBuilder = AmazonDynamoDBClientBuilder.standard()
    .withRegion("us-east-1");
    
AmazonDynamoDB dynamoDbClient = dynamoDbClientBuilder.build();
DynamoDBMapper dynamoDbMapper = new DynamoDBMapper(dynamoDbClient);
```

#### 캐시 설정 및 무효화
```
TTL 설정:
- 항목 캐시 TTL 조정 (기본 5분)
- 쿼리 캐시 TTL 조정 (기본 5분)
- 워크로드 특성에 맞게 최적화

캐시 무효화 전략:
1. 자연 만료:
   - TTL 기반 자동 만료
   - 데이터 변경 빈도에 맞게 TTL 설정

2. 쓰기 작업 후 자동 무효화:
   - DAX를 통한 쓰기는 자동으로 캐시 업데이트
   - DynamoDB 직접 쓰기는 캐시 불일치 가능

3. 수동 무효화:
   - 중요 데이터 변경 시 캐시 항목 삭제
   - 새 값으로 캐시 항목 덮어쓰기
```

---

## 🔄 DynamoDB 트랜잭션 처리 (30분)

### 트랜잭션 개념 및 기능

#### 트랜잭션 작동 원리
```
DynamoDB 트랜잭션 정의:
- 여러 작업을 원자적으로 처리
- ACID 속성 보장 (원자성, 일관성, 격리성, 내구성)
- 최대 100개 항목까지 단일 트랜잭션으로 처리
- 여러 테이블에 걸친 작업 지원

트랜잭션 작업 유형:
1. TransactWriteItems:
   - Put, Update, Delete 작업 조합
   - 모두 성공하거나 모두 실패
   - 조건부 검사 지원

2. TransactGetItems:
   - 여러 항목을 원자적으로 읽기
   - 일관된 데이터 스냅샷 제공
   - 최대 100개 항목 조회
```

#### 트랜잭션 격리 수준
```
격리 특성:
- 직렬화 가능 격리 수준
- 다른 트랜잭션과 충돌 시 예외 발생
- 낙관적 동시성 제어 모델

충돌 유형:
1. 트랜잭션 충돌:
   - 동일 항목에 대한 동시 트랜잭션
   - TransactionCanceledException 발생
   - 원인: TransactionConflict

2. 조건부 검사 실패:
   - 조건이 충족되지 않음
   - TransactionCanceledException 발생
   - 원인: ConditionalCheckFailed

3. 용량 부족:
   - 프로비저닝된 처리량 초과
   - TransactionCanceledException 발생
   - 원인: ProvisionedThroughputExceeded
```

#### 비용 및 용량 소비
```
용량 소비 특성:
- 트랜잭션 작업은 2배의 용량 소비
- 준비 단계 + 커밋 단계
- 조건부 검사도 용량 소비

비용 계산 예시:
- 4KB 항목 읽기: 일반 0.5 RCU, 트랜잭션 1 RCU
- 1KB 항목 쓰기: 일반 1 WCU, 트랜잭션 2 WCU
- 조건부 검사: 추가 1 RCU

성능 영향:
- 일반 작업보다 지연 시간 증가
- 재시도 로직 필요성 증가
- 트랜잭션 크기 최소화 권장
```

### 트랜잭션 구현 사례

#### 금융 거래 구현
```
은행 계좌 이체 시나리오:
1. 출금 계좌 잔액 확인
2. 입금 계좌 존재 확인
3. 출금 계좌에서 금액 차감
4. 입금 계좌에 금액 추가
5. 거래 기록 생성

트랜잭션 구현 (Node.js):
```javascript
const AWS = require('aws-sdk');
const docClient = new AWS.DynamoDB.DocumentClient();

async function transferMoney(fromAccount, toAccount, amount) {
    const params = {
        TransactItems: [
            // 출금 계좌 잔액 확인 및 차감
            {
                Update: {
                    TableName: 'Accounts',
                    Key: { 'AccountId': fromAccount },
                    UpdateExpression: 'set Balance = Balance - :amount',
                    ConditionExpression: 'Balance >= :amount',
                    ExpressionAttributeValues: {
                        ':amount': amount
                    }
                }
            },
            // 입금 계좌에 금액 추가
            {
                Update: {
                    TableName: 'Accounts',
                    Key: { 'AccountId': toAccount },
                    UpdateExpression: 'set Balance = Balance + :amount',
                    ExpressionAttributeValues: {
                        ':amount': amount
                    }
                }
            },
            // 거래 기록 생성
            {
                Put: {
                    TableName: 'Transactions',
                    Item: {
                        'TransactionId': `TXN-${Date.now()}`,
                        'FromAccount': fromAccount,
                        'ToAccount': toAccount,
                        'Amount': amount,
                        'Timestamp': new Date().toISOString(),
                        'Status': 'COMPLETED'
                    }
                }
            }
        ]
    };
    
    try {
        await docClient.transactWrite(params).promise();
        return { success: true, message: '이체 성공' };
    } catch (err) {
        if (err.name === 'TransactionCanceledException') {
            if (err.cancellationReasons[0].Code === 'ConditionalCheckFailed') {
                return { success: false, message: '잔액 부족' };
            }
        }
        throw err;
    }
}
```

#### 재고 관리 시스템
```
주문 처리 시나리오:
1. 재고 가용성 확인
2. 재고 수량 감소
3. 주문 생성
4. 사용자 주문 내역 업데이트

트랜잭션 구현 (Java):
```java
public OrderResult processOrder(String productId, int quantity, String userId) {
    TransactWriteItemsRequest transactRequest = new TransactWriteItemsRequest()
        .withTransactItems(
            // 재고 확인 및 감소
            new TransactWriteItem().withUpdate(
                new Update()
                    .withTableName("Inventory")
                    .withKey(new HashMap<String, AttributeValue>() {{
                        put("ProductId", new AttributeValue().withS(productId));
                    }})
                    .withUpdateExpression("SET AvailableStock = AvailableStock - :qty")
                    .withConditionExpression("AvailableStock >= :qty")
                    .withExpressionAttributeValues(new HashMap<String, AttributeValue>() {{
                        put(":qty", new AttributeValue().withN(String.valueOf(quantity)));
                    }})
            ),
            
            // 주문 생성
            new TransactWriteItem().withPut(
                new Put()
                    .withTableName("Orders")
                    .withItem(new HashMap<String, AttributeValue>() {{
                        put("OrderId", new AttributeValue().withS("ORD-" + UUID.randomUUID().toString()));
                        put("UserId", new AttributeValue().withS(userId));
                        put("ProductId", new AttributeValue().withS(productId));
                        put("Quantity", new AttributeValue().withN(String.valueOf(quantity)));
                        put("OrderDate", new AttributeValue().withS(new Date().toString()));
                        put("Status", new AttributeValue().withS("PROCESSING"));
                    }})
            ),
            
            // 사용자 주문 내역 업데이트
            new TransactWriteItem().withUpdate(
                new Update()
                    .withTableName("Users")
                    .withKey(new HashMap<String, AttributeValue>() {{
                        put("UserId", new AttributeValue().withS(userId));
                    }})
                    .withUpdateExpression("SET OrderCount = OrderCount + :inc")
                    .withExpressionAttributeValues(new HashMap<String, AttributeValue>() {{
                        put(":inc", new AttributeValue().withN("1"));
                    }})
            )
        );
    
    try {
        amazonDynamoDB.transactWriteItems(transactRequest);
        return new OrderResult(true, "주문 성공");
    } catch (TransactionCanceledException e) {
        List<CancellationReason> reasons = e.getCancellationReasons();
        if (reasons.get(0).getCode().equals("ConditionalCheckFailed")) {
            return new OrderResult(false, "재고 부족");
        }
        throw e;
    }
}
```

#### 오류 처리 및 재시도 전략
```
오류 유형 및 처리:
1. 조건부 검사 실패:
   - 비즈니스 로직 오류로 처리
   - 사용자에게 적절한 메시지 제공
   - 재시도 불필요

2. 트랜잭션 충돌:
   - 일시적 오류로 처리
   - 지수 백오프 재시도
   - 최대 재시도 횟수 설정

3. 용량 부족:
   - 일시적 오류로 처리
   - 지수 백오프 재시도
   - Auto Scaling 검토

재시도 구현 (Python):
```python
import boto3
import time
import random
from botocore.exceptions import ClientError

dynamodb = boto3.client('dynamodb')

def transaction_with_retry(transaction_function, max_retries=5):
    retries = 0
    while True:
        try:
            return transaction_function()
        except ClientError as e:
            if e.response['Error']['Code'] == 'TransactionCanceledException':
                # 조건부 검사 실패는 재시도하지 않음
                if any('ConditionalCheckFailed' in reason.get('Code', '') 
                       for reason in e.response.get('CancellationReasons', [])):
                    raise
                
                # 트랜잭션 충돌 또는 용량 부족은 재시도
                if retries >= max_retries:
                    raise
                
                # 지수 백오프
                sleep_time = (2 ** retries) + random.uniform(0, 1)
                print(f"트랜잭션 충돌, {sleep_time:.2f}초 후 재시도 ({retries+1}/{max_retries})...")
                time.sleep(sleep_time)
                retries += 1
            else:
                raise
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### DynamoDB Streams 및 Lambda 통합 (필수 암기)
```
DynamoDB Streams 특성:
✅ 변경 데이터 캡처(CDC) 메커니즘
✅ 최대 24시간 데이터 보존
✅ 정확히 한 번 전달 보장 없음 (중복 가능)

Lambda 통합:
✅ 이벤트 기반 처리
✅ 비동기 처리 패턴
✅ 서버리스 아키텍처
```

#### Global Tables (시험 빈출)
```
Global Tables 특성:
✅ 다중 리전 액티브-액티브 복제
✅ 지연 시간 단축 및 재해 복구
✅ 최종 일관성 모델
✅ 마지막 작성자 우선 충돌 해결

요구사항:
✅ DynamoDB Streams 활성화 필요
✅ 모든 리전에서 동일한 테이블 구조
```

#### DAX 및 트랜잭션 (시험 출제)
```
DAX 특성:
✅ 인메모리 캐싱 서비스
✅ 마이크로초 수준 읽기 성능
✅ 항목 캐시 및 쿼리 캐시
✅ 최종 일관성 모델

트랜잭션 특성:
✅ ACID 속성 보장
✅ 최대 100개 항목 처리
✅ 2배의 용량 소비
✅ 여러 테이블에 걸친 작업 지원
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 글로벌 사용자 기반을 가진 모바일 게임을 운영하고 있습니다. 게임 데이터는 DynamoDB에 저장되며, 전 세계 사용자에게 낮은 지연 시간으로 데이터를 제공해야 합니다. 가장 적합한 솔루션은?

A) 여러 리전에 개별 DynamoDB 테이블을 생성하고 Lambda 함수로 동기화  
B) DynamoDB Global Tables 구성  
C) 단일 리전 DynamoDB와 CloudFront 배포  
D) 단일 리전 DynamoDB와 여러 리전에 DAX 클러스터 배포  

**정답**: B) DynamoDB Global Tables 구성  
**해설**: DynamoDB Global Tables는 여러 AWS 리전에 걸쳐 테이블을 복제하여 전 세계 사용자에게 낮은 지연 시간의 데이터 액세스를 제공합니다. 액티브-액티브 복제를 통해 모든 리전에서 읽기 및 쓰기가 가능하며, 자동 충돌 해결을 제공합니다. Lambda를 사용한 수동 동기화는 복잡하고 지연 시간이 길며, CloudFront는 정적 콘텐츠에 적합하고, 여러 리전의 DAX는 읽기 성능만 향상시킵니다.

**문제 2**: 전자상거래 웹사이트에서 제품 페이지 로딩 시간을 개선하려고 합니다. 제품 정보는 DynamoDB에 저장되어 있으며, 동일한 제품 페이지에 대한 반복 요청이 많습니다. 가장 비용 효율적인 솔루션은?

A) DynamoDB 읽기 용량 증가  
B) DynamoDB Auto Scaling 구성  
C) DAX(DynamoDB Accelerator) 구현  
D) ElastiCache Redis 구현  

**정답**: C) DAX(DynamoDB Accelerator) 구현  
**해설**: DAX는 DynamoDB용 인메모리 캐싱 서비스로, 자주 액세스하는 항목에 대해 마이크로초 수준의 응답 시간을 제공합니다. 동일한 제품 페이지에 대한 반복 요청이 많은 경우, DAX는 DynamoDB에 대한 읽기 부하를 줄이고 응답 시간을 크게 개선합니다. 읽기 용량 증가나 Auto Scaling은 캐싱 효과를 제공하지 않으며, ElastiCache는 별도의 통합 작업이 필요합니다.

### 📊 시험 대비 체크리스트
- [ ] DynamoDB Streams 작동 원리 및 Lambda 통합 방법 이해
- [ ] Global Tables 요구사항 및 복제 메커니즘 파악
- [ ] DAX 캐싱 계층 구성 및 적합한 사용 사례 이해
- [ ] 트랜잭션 작업의 ACID 속성 및 용량 소비 특성 파악
- [ ] 각 기능의 제한사항 및 비용 영향 이해
- [ ] 일관성 모델 및 지연 시간 특성 비교
- [ ] 오류 처리 및 재시도 전략 수립 방법 이해

---

## 📝 핵심 정리

### DynamoDB 고급 기능 활용 전략
1. **이벤트 기반 아키텍처**: Streams와 Lambda로 비동기 처리
2. **글로벌 배포**: Global Tables로 지역적 분산 및 재해 복구
3. **성능 최적화**: DAX로 읽기 성능 향상 및 비용 절감
4. **데이터 무결성**: 트랜잭션으로 복잡한 작업의 원자성 보장
5. **확장성 있는 설계**: 각 기능의 제한사항을 고려한 아키텍처

### 기능별 주요 사용 사례
- **Streams**: 이벤트 처리, 복제, 알림, 감사
- **Global Tables**: 글로벌 애플리케이션, 재해 복구, 지연 시간 최적화
- **DAX**: 읽기 집약적 워크로드, 반복 쿼리, 웹 세션
- **트랜잭션**: 금융 거래, 재고 관리, 게임 상태 변경

### 아키텍처 패턴 조합
- **글로벌 이벤트 처리**: Global Tables + Streams + Lambda
- **고성능 읽기 최적화**: DAX + GSI + 단일 테이블 설계
- **데이터 일관성 보장**: 트랜잭션 + 조건부 업데이트
- **하이브리드 일관성 모델**: 중요 작업은 트랜잭션, 일반 작업은 표준 API

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. DynamoDB Streams의 데이터 보존 기간은?
2. DAX의 기본 TTL 설정은?
3. DynamoDB 트랜잭션의 최대 항목 수는?

### 오늘의 학습 목표 달성도
- [ ] DynamoDB Streams 및 Global Tables의 작동 원리 이해
- [ ] DAX 캐시 구성 및 활용 방법 습득
- [ ] DynamoDB 트랜잭션 처리 메커니즘 및 구현 방법 학습
- [ ] 고급 DynamoDB 기능을 활용한 확장성 있는 아키텍처 설계 능력 개발
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [DynamoDB Streams 및 Lambda 트리거](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.html)
- [DynamoDB Global Tables](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)
- [DynamoDB Accelerator (DAX)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.html)
- [DynamoDB 트랜잭션](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transactions.html)

### 📝 SAA-C03 시험 자료
- [DynamoDB 고급 설계 패턴](https://aws.amazon.com/blogs/database/how-to-determine-if-amazon-dynamodb-is-appropriate-for-your-needs-and-then-plan-your-migration/)
- [DynamoDB 성능 최적화 가이드](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)

---

## 🏠 과제 (선택사항)

### DynamoDB 고급 기능 실습
1. **이벤트 처리 파이프라인 구축**:
   - DynamoDB Streams 활성화
   - Lambda 함수 연결
   - 변경 사항에 따른 처리 로직 구현

2. **DAX 성능 테스트**:
   - DAX 클러스터 구성
   - 읽기 성능 비교 테스트
   - 다양한 액세스 패턴에서 성능 측정

---

> 💡 **오늘의 핵심**: DynamoDB의 고급 기능은 확장성과 성능을 극대화하는 도구입니다. Streams와 Lambda로 이벤트 기반 아키텍처를 구축하고, Global Tables로 글로벌 사용자에게 낮은 지연 시간을 제공하며, DAX로 읽기 성능을 최적화하고, 트랜잭션으로 데이터 무결성을 보장할 수 있습니다. 각 기능의 특성과 제한사항을 이해하고 적절히 조합하여 강력한 NoSQL 아키텍처를 설계하세요!

> 🎯 **SAA 시험 TIP**: DynamoDB의 고급 기능 중에서도 특히 "Global Tables의 요구사항"과 "DAX의 적합한 사용 사례"는 시험에서 자주 출제됩니다. 또한 "Streams와 Lambda 통합"과 "트랜잭션의 ACID 속성"에 관한 문제도 빈번하게 나타납니다. 각 기능의 제한사항과 비용 영향도 함께 이해하세요!
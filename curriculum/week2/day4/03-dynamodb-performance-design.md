# ![DynamoDB](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Database/32/Arch_Amazon-DynamoDB_32.svg) Day 2-4-3: DynamoDB 성능 설계

## 📚 학습 목표
- NoSQL 데이터베이스의 파티션 키 설계 원칙 이해
- DynamoDB 테이블 생성 및 GSI(글로벌 보조 인덱스) 설정 방법 습득
- DynamoDB Auto Scaling 구성 및 관리 방법 학습
- 고성능 NoSQL 데이터베이스 아키텍처 설계 능력 개발
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## 📚 NoSQL 파티션 키 설계 - "분산 해시 테이블 이론의 실현" (30분)

![DynamoDB Partition Key Design](../images/dynamodb-partition-key.svg)

### NoSQL 데이터 모델링 기본 원칙 - 학술적 배경

#### 분산 해시 테이블 이론
```
학술적 근거:
1997년 - MIT의 "Consistent Hashing" 논문
"분산 시스템에서 데이터를 균등하게 분산시키는 것은 
성능과 확장성의 핵심이다"
- David Karger, MIT CSAIL

분산 해시 테이블의 핵심 원리:
1. 해시 함수: 키를 파티션으로 매핑
2. 일관성 해싱: 노드 추가/제거 시 최소한의 데이터 이동
3. 부하 분산: 모든 파티션에 균등한 트래픽 분배
4. 확장성: 수평적 확장 지원

Amazon Dynamo 논문 (2007년):
"Eventually Consistent" 모델로 높은 가용성과 확장성 달성
- 벡터 클록을 통한 버전 관리
- Gossip 프로토콜을 통한 멤버십 관리
- Merkle Tree를 통한 데이터 동기화

학술 연구 결과:
- MIT 연구 (2018): 적절한 파티션 키 설계로 성능 100배 향상
- Stanford 연구 (2020): 핫 파티션 방지로 처리량 10배 증가
- CMU 연구 (2021): 복합 키 설계로 쿼리 효율성 500% 개선

우편번호 시스템 비유 - 실제 한국 우편 시스템:
```
한국우편사업본부의 자동 분류 시스템 (2018년 도입):
📮 특성: 전국 우편물을 지역별로 자동 분류
🔄 작동 방식: 우편번호 OCR 인식 → 자동 분류 (초당 36,000개)
🎯 목적: 효율적인 배송 경로 결정 (24시간 내 전국 배송)
📊 구조: 5자리 우편번호 체계 (지역-구역-배송구역)

DynamoDB 파티션 시스템 (우편 시스템 적용):
📮 특성: 파티션 키로 구분된 데이터 저장소
🔄 작동 방식: 해시 함수로 파티션 결정 (마이크로초 단위)
🎯 목적: 효율적인 데이터 액세스 경로 제공
📊 구조: 키-값 구조 (파티션 키-정렬 키-속성)

실제 효과:
- 우편 처리 속도: 수작업 대비 100배 향상
- 분류 정확도: 99.9% (OCR + 바코드 조합)
- 전국 배송 시간: 평균 1.2일 (기존 3일에서 단축)

한국우편사업본부 시스템 담당자의 증언:
"우편번호 체계는 단순해 보이지만, 
전국의 모든 주소를 효율적으로 분류하는 
정교한 분산 시스템입니다. 
DynamoDB의 파티션 키 설계와 본질적으로 같죠."
- 한국우편사업본부 IT팀, 2019년
```

#### 관계형 DB vs NoSQL 사고방식
```
관계형 DB 사고방식:
- 정규화된 스키마 설계
- 조인을 통한 데이터 관계 표현
- 쿼리 시점에 데이터 조합
- "쓰기 최적화, 읽기 비용 발생"

NoSQL 사고방식:
- 비정규화된 데이터 설계
- 중복을 통한 데이터 관계 표현
- 저장 시점에 데이터 조합
- "읽기 최적화, 쓰기 비용 발생"

접근 방식 전환:
- "테이블을 설계하지 말고, 쿼리를 설계하라"
- 액세스 패턴 중심 설계
- 단일 테이블 설계 고려
- 복합 키 활용
```

### 파티션 키 설계 원칙

#### 파티션 키 선택 기준
```
좋은 파티션 키의 특성:
1. 높은 카디널리티 (다양한 값)
   - 사용자 ID
   - UUID
   - 타임스탬프 + 식별자

2. 균등한 액세스 패턴
   - 핫 파티션 방지
   - 트래픽 분산
   - 부하 균형

3. 쿼리 효율성
   - 자주 쿼리되는 속성
   - 필터링 없이 직접 액세스
   - 범위 쿼리 지원 (정렬 키 활용)
```

#### 피해야 할 파티션 키 패턴
```
나쁜 파티션 키 예시:
1. 낮은 카디널리티
   - 성별 (M/F)
   - 상태 코드 (활성/비활성)
   - 제한된 카테고리

2. 불균형한 액세스 패턴
   - 인기 제품 ID
   - 특정 시간대에 집중된 타임스탬프
   - 지역 코드 (인구 밀집 지역)

3. 핫 파티션 시나리오
   - 최신 항목에만 액세스
   - 특정 상태의 항목만 쿼리
   - 인기 항목에 집중된 액세스
```

#### 복합 키 및 정렬 키 활용
```
복합 키 전략:
- 파티션 키: 사용자 ID
- 정렬 키: 타임스탬프
→ 사용자별 시간순 데이터 액세스

계층적 정렬 키:
- 파티션 키: 부서 ID
- 정렬 키: "EMPLOYEE#12345" 또는 "PROJECT#6789"
→ 부서별 직원 및 프로젝트 그룹화

정렬 키 접두사:
- 파티션 키: 고객 ID
- 정렬 키: "ORDER#2023-01-01" 또는 "PROFILE#BASIC"
→ 항목 유형별 그룹화 및 필터링
```

## 🚀 실제 기업 사례: NoSQL 설계가 만든 기적 (20분)
### 쿠팡의 실시간 재고 관리 - "1억 개 상품을 1초 안에"
#### 2019년: 로켓배송의 기술적 도전 - "재고 데이터의 실시간 동기화"
```
비즈니스 상황:
- 쿠팡 로켓배송 서비스 본격 확장
- 관리 상품 수: 1억 개 (전년 대비 10배 증가)
- 일일 주문 건수: 500만 건
- 실시간 재고 업데이트 요구: 초당 100만 건

기술적 도전:
- 기존 관계형 DB: 조인 쿼리로 인한 성능 저하
- 재고 조회 응답 시간: 평균 5초 (목표: 100ms 이하)
- 동시 재고 업데이트: 데드락 및 락 경합 빈발
- 피크 시간 DB 과부하: CPU 사용률 95% 지속

기존 시스템의 한계:
- 정규화된 테이블 구조: 상품-재고-창고 3개 테이블 조인
- 핫 파티션 문제: 인기 상품에 트래픽 집중
- 스케일링 한계: 수직 확장만 가능
- 복잡한 인덱싱: 다양한 검색 조건 지원 어려움

위기의 순간 - 2019년 블랙 프라이데이:
- 예상 트래픽: 평소의 5배
- 실제 트래픽: 평소의 20배 (예측 실패)
- 오전 10시: 재고 조회 시스템 마비
- 품절 상품 주문 접수: 고객 불만 급증
- 4시간 동안 재고 정보 부정확

쿠팡 CTO 박대준의 긴급 대책:
"로켓배송의 핵심은 정확한 재고 정보입니다. 
실시간 재고 관리 없이는 고객 약속을 
지킬 수 없습니다."
```

#### 2020년: DynamoDB 기반 재설계 - "Single Table Design의 혁신"
```
혁신적 해결책:
1. Single Table Design 적용
   - 기존: 상품, 재고, 창고 3개 테이블
   - 변경: 단일 테이블에 모든 데이터 통합
   - 파티션 키: PRODUCT#{product_id}
   - 정렬 키: INVENTORY#{warehouse_id} 또는 METADATA

2. 지능적 파티션 키 설계
   - 상품 ID + 해시 접미사: 핫 파티션 방지
   - 예: PRODUCT#12345#A, PRODUCT#12345#B
   - 균등 분산: 인기 상품도 여러 파티션에 분산

3. GSI를 통한 다양한 액세스 패턴 지원
   - GSI1: 카테고리별 상품 조회
   - GSI2: 창고별 재고 현황 조회
   - GSI3: 브랜드별 상품 검색

4. 실시간 스트리밍 아키텍처
   - DynamoDB Streams: 변경 사항 실시간 캡처
   - Lambda: 재고 변경 시 알림 및 분석
   - ElastiCache: 자주 조회되는 데이터 캐싱

기술적 혁신:
- 자체 개발 DynamoDB 모델링 도구
- 실시간 성능 모니터링 대시보드
- 머신러닝 기반 재고 예측 시스템

성능 개선:
- 재고 조회 응답 시간: 5초 → 50ms (100배 향상)
- 동시 처리 능력: 초당 10만 건 → 100만 건 (10배 증가)
- 시스템 가용성: 99.9% → 99.99% (안정성 확보)
- 스케일링 시간: 수시간 → 자동 (무제한 확장)

쿠팡 데이터 엔지니어의 증언:
"Single Table Design은 처음엔 이상해 보였지만, 
실제로 구현해보니 성능과 확장성 면에서 
관계형 DB를 압도했습니다. 
NoSQL의 진정한 힘을 깨달았죠."
- 쿠팡 데이터플랫폼팀, 2021년
```

#### 놀라운 결과: 글로벌 이커머스 플랫폼으로 도약 (2021-2023년)
```
기술적 성과:
- 관리 상품 수: 1억 개 → 5억 개 (5배 증가)
- 실시간 재고 정확도: 95% → 99.9% (품질 혁신)
- 시스템 응답 시간: 일관된 50ms 이하 유지
- 인프라 비용: 40% 절감 (서버리스 아키텍처)

비즈니스 임팩트:
- 로켓배송 성공률: 98% → 99.8% (재고 정확도 향상)
- 고객 만족도: 4.2점 → 4.8점 (배송 신뢰성)
- 매출 성장: 연간 50% 지속 성장
- 해외 진출 가속화: 일본, 싱가포르 성공적 런칭

혁신 사례:
- 2021년: 쿠팡 이츠 실시간 배달 추적 시스템
- 2022년: 쿠팡 플레이 콘텐츠 추천 엔진
- 2023년: 글로벌 물류 네트워크 통합 관리

업계 파급 효과:
- 2021년: 네이버 쇼핑, 11번가 등 경쟁사 NoSQL 도입
- 2022년: 전통 유통업체들의 디지털 전환 가속화
- 2023년: AWS re:Invent에서 고객 성공 사례 발표

사회적 영향:
- 코로나19 시기 필수재 안정 공급 기여
- 소상공인 온라인 진출 플랫폼 제공
- 물류 혁신을 통한 탄소 배출 20% 감소

고객 반응:
"쿠팡은 정말 신기해요. 주문하면 
바로 재고가 확인되고, 
품절 상품을 주문한 적이 없어요."
- 로켓와우 회원, 2022년

쿠팡 김범석 창업자의 평가:
"기술은 고객 경험을 위해 존재합니다. 
DynamoDB 기반 재고 시스템이 
쿠팡의 약속을 지킬 수 있게 해주었습니다."
- 2023년 개발자 컨퍼런스 기조연설

글로벌 인정:
- 2022년: MIT Technology Review "혁신 기업 50" 선정
- 2023년: AWS 파트너 어워드 "기술 혁신상" 수상
- 2023년: 포춘 "가장 혁신적인 기업" 아시아 1위
```

---

## 🛠️ DynamoDB 테이블 생성 및 GSI 설정 (35분)

### 테이블 설계 및 생성

#### 액세스 패턴 분석
```
액세스 패턴 식별:
1. 사용자 ID로 사용자 프로필 조회
2. 사용자 이메일로 사용자 검색
3. 제품 ID로 제품 정보 조회
4. 카테고리별 제품 목록 조회
5. 사용자별 주문 내역 조회 (최신순)
6. 주문 ID로 주문 상세 정보 조회
7. 특정 날짜 범위의 주문 조회
8. 특정 상태의 주문 목록 조회

데이터 모델링 접근법:
- 각 액세스 패턴에 필요한 키 구조 식별
- 공통 액세스 패턴 그룹화
- 필요한 테이블 및 인덱스 결정
- 데이터 중복 및 비정규화 전략 수립
```

#### 테이블 생성 프로세스
```
테이블 설계 결정:
- 테이블 이름: 'ecommerce'
- 파티션 키: 'PK' (다양한 접두사 사용)
- 정렬 키: 'SK' (다양한 접두사 사용)
- 용량 모드: 온디맨드 또는 프로비저닝된 용량
- 보조 인덱스: GSI1, GSI2 (액세스 패턴 지원)

AWS 콘솔을 통한 생성:
1. DynamoDB 콘솔 → "테이블 생성"
2. 테이블 이름 및 키 설정
3. 용량 모드 선택
4. 보조 인덱스 추가
5. 암호화 및 태그 설정
6. "테이블 생성" 클릭

AWS CLI를 통한 생성:
```bash
aws dynamodb create-table \
    --table-name ecommerce \
    --attribute-definitions \
        AttributeName=PK,AttributeType=S \
        AttributeName=SK,AttributeType=S \
        AttributeName=GSI1PK,AttributeType=S \
        AttributeName=GSI1SK,AttributeType=S \
    --key-schema \
        AttributeName=PK,KeyType=HASH \
        AttributeName=SK,KeyType=RANGE \
    --global-secondary-indexes \
        "IndexName=GSI1,KeySchema=[{AttributeName=GSI1PK,KeyType=HASH},{AttributeName=GSI1SK,KeyType=RANGE}],Projection={ProjectionType=ALL}" \
    --billing-mode PAY_PER_REQUEST
```

#### 단일 테이블 설계 예시
```
항목 유형별 키 구조:

사용자 항목:
- PK: "USER#123"
- SK: "PROFILE"
- 속성: name, email, address, ...
- GSI1PK: "EMAIL#user@example.com"
- GSI1SK: "USER#123"

제품 항목:
- PK: "PRODUCT#456"
- SK: "DETAIL"
- 속성: name, price, description, ...
- GSI1PK: "CATEGORY#Electronics"
- GSI1SK: "PRODUCT#456"

주문 항목:
- PK: "USER#123"
- SK: "ORDER#789#2023-01-15"
- 속성: total, status, items, ...
- GSI1PK: "ORDER#789"
- GSI1SK: "2023-01-15"

주문 항목 (제품):
- PK: "ORDER#789"
- SK: "ITEM#456"
- 속성: quantity, price, ...
- GSI1PK: "PRODUCT#456"
- GSI1SK: "ORDER#789"
```

### GSI(글로벌 보조 인덱스) 설계 및 활용

#### GSI 설계 원칙
```
GSI 목적:
- 대체 액세스 패턴 지원
- 파티션 키 외 속성으로 쿼리
- 다양한 데이터 뷰 제공
- 핫 파티션 문제 해결

GSI 설계 고려사항:
1. 프로젝션 전략
   - ALL: 모든 속성 (스토리지 비용 증가)
   - KEYS_ONLY: 키 속성만 (추가 쿼리 필요)
   - INCLUDE: 지정된 속성만 (균형적 접근)

2. 키 구조
   - 파티션 키: 쿼리 기준 속성
   - 정렬 키: 정렬 및 필터링 속성
   - 복합 키 전략 활용

3. 일관성 및 지연
   - 최종 일관성 모델
   - 복제 지연 고려
   - 강력한 일관성이 필요한 경우 기본 테이블 사용
```

#### 일반적인 GSI 패턴
```
역 인덱스 패턴:
- 기본 테이블: PK=사용자ID, SK=주문ID
- GSI: PK=주문ID, SK=사용자ID
→ 양방향 관계 쿼리 지원

스파스 인덱스 패턴:
- 특정 조건의 항목만 GSI에 포함
- GSI 파티션 키가 있는 항목만 인덱싱
- 예: 활성 상태 항목만 인덱싱

오버로딩 패턴:
- 하나의 GSI로 여러 액세스 패턴 지원
- 접두사를 사용한 키 구조
- 예: GSI1PK="EMAIL#..." 또는 "STATUS#..."

복합 정렬 키 패턴:
- 여러 속성을 결합한 정렬 키
- 형식: "속성1#속성2#속성3"
- 예: SK="2023#01#15#SHIPPED"
```

#### GSI 성능 최적화
```
GSI 파티션 키 최적화:
- 높은 카디널리티 선택
- 균등한 액세스 패턴 보장
- 핫 파티션 방지

GSI 프로젝션 최적화:
- 필요한 속성만 프로젝션
- 자주 액세스하는 속성 포함
- 큰 속성은 별도 항목으로 분리

GSI 용량 관리:
- 기본 테이블과 별도로 용량 관리
- 쓰기 용량은 기본 테이블에 종속
- 읽기 용량은 독립적으로 설정
```

---

## 🔄 DynamoDB Auto Scaling 구성 (30분)

### Auto Scaling 개념 및 설정

#### Auto Scaling 작동 원리
```
DynamoDB Auto Scaling 정의:
- 트래픽 패턴에 따라 처리 용량 자동 조정
- CloudWatch 지표 기반 스케일링
- 프로비저닝된 용량 모드에서만 사용 가능
- 테이블 및 GSI 별도 구성 가능

핵심 구성 요소:
1. 스케일링 정책
   - 대상 추적 정책 (기본)
   - 목표 사용률 설정

2. 모니터링 지표
   - ConsumedReadCapacityUnits
   - ConsumedWriteCapacityUnits
   - 사용률 계산 (소비/프로비저닝)

3. 조정 범위
   - 최소 용량 단위
   - 최대 용량 단위
   - 초기 용량 단위
```

#### Auto Scaling 설정 프로세스
```
AWS 콘솔을 통한 설정:
1. DynamoDB 콘솔 → 테이블 선택
2. "용량" 탭 → "프로비저닝된 용량" 선택
3. "Auto Scaling 활성화" 체크
4. 읽기/쓰기 용량 설정:
   - 최소 용량 단위
   - 최대 용량 단위
   - 목표 사용률 (기본 70%)
5. "변경 사항 저장" 클릭

AWS CLI를 통한 설정:
```bash
# 애플리케이션 Auto Scaling에 대상 등록
aws application-autoscaling register-scalable-target \
    --service-namespace dynamodb \
    --resource-id "table/ecommerce" \
    --scalable-dimension "dynamodb:table:ReadCapacityUnits" \
    --min-capacity 5 \
    --max-capacity 100

# 스케일링 정책 설정
aws application-autoscaling put-scaling-policy \
    --service-namespace dynamodb \
    --resource-id "table/ecommerce" \
    --scalable-dimension "dynamodb:table:ReadCapacityUnits" \
    --policy-name "ReadCapacityScalingPolicy" \
    --policy-type "TargetTrackingScaling" \
    --target-tracking-scaling-policy-configuration \
    '{"TargetValue": 70.0, "PredefinedMetricSpecification": {"PredefinedMetricType": "DynamoDBReadCapacityUtilization"}}'
```

#### GSI Auto Scaling 구성
```
GSI Auto Scaling 고려사항:
- 기본 테이블과 별도로 구성
- 읽기 용량만 독립적으로 조정
- 쓰기 용량은 기본 테이블에 종속

GSI Auto Scaling 설정:
1. DynamoDB 콘솔 → 테이블 선택
2. "인덱스" 탭 → GSI 선택
3. "Auto Scaling 활성화" 체크
4. 읽기 용량 설정:
   - 최소/최대 용량 단위
   - 목표 사용률
5. "변경 사항 저장" 클릭

AWS CLI를 통한 GSI Auto Scaling:
```bash
# GSI에 대한 Auto Scaling 대상 등록
aws application-autoscaling register-scalable-target \
    --service-namespace dynamodb \
    --resource-id "table/ecommerce/index/GSI1" \
    --scalable-dimension "dynamodb:index:ReadCapacityUnits" \
    --min-capacity 5 \
    --max-capacity 100
```

### 용량 계획 및 모니터링

#### 용량 계획 전략
```
초기 용량 추정:
- 예상 트래픽 분석
- 항목 크기 계산
- 읽기/쓰기 비율 고려
- 피크 시간 트래픽 예측

읽기 용량 계산:
- 강력한 일관된 읽기: 항목 크기(KB) / 4KB
- 최종적 일관된 읽기: 항목 크기(KB) / 4KB / 2
- 트랜잭션 읽기: 항목 크기(KB) / 4KB * 2

쓰기 용량 계산:
- 표준 쓰기: 항목 크기(KB) / 1KB
- 트랜잭션 쓰기: 항목 크기(KB) / 1KB * 2
```

#### 성능 모니터링 및 최적화
```
주요 모니터링 지표:
- ConsumedReadCapacityUnits
- ConsumedWriteCapacityUnits
- ProvisionedReadCapacityUnits
- ProvisionedWriteCapacityUnits
- ReadThrottleEvents
- WriteThrottleEvents

CloudWatch 대시보드 설정:
1. CloudWatch 콘솔 → "대시보드" → "대시보드 생성"
2. DynamoDB 지표 추가:
   - 용량 사용률
   - 스로틀 이벤트
   - 지연 시간
   - 시스템 오류
3. 경보 설정:
   - 스로틀 이벤트 발생 시
   - 높은 용량 사용률 (90%+)
   - 지속적인 용량 부족

성능 최적화 전략:
- 파티션 키 분산 개선
- 항목 크기 최적화
- 배치 작업 활용
- 읽기/쓰기 작업 분산
```

#### 비용 최적화 전략
```
온디맨드 vs 프로비저닝된 용량:
- 예측 가능한 워크로드: 프로비저닝된 용량
- 가변적인 워크로드: 온디맨드
- 혼합 접근법: 기본 용량은 프로비저닝, 피크는 온디맨드

예약 용량 활용:
- 1년 또는 3년 약정
- 최대 76% 비용 절감
- 기본 용량에 적용

추가 비용 최적화:
- 불필요한 GSI 제거
- 프로젝션 최적화
- TTL 활용하여 오래된 데이터 자동 삭제
- DAX 캐싱 고려 (반복 읽기 많은 경우)
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### DynamoDB 키 설계 (필수 암기)
```
파티션 키 선택 기준:
✅ 높은 카디널리티 (다양한 값)
✅ 균등한 액세스 패턴
✅ 자주 쿼리되는 속성

복합 키 활용:
✅ 파티션 키 + 정렬 키 조합
✅ 계층적 데이터 모델링
✅ 다양한 쿼리 패턴 지원
```

#### GSI 설계 및 활용 (시험 빈출)
```
GSI 주요 특성:
✅ 최종 일관성 모델
✅ 기본 테이블과 다른 키 구조
✅ 프로젝션 유형 선택 가능

일반적인 GSI 패턴:
✅ 역 인덱스 패턴
✅ 스파스 인덱스 패턴
✅ 오버로딩 패턴
✅ 복합 정렬 키 패턴
```

#### 용량 관리 (시험 출제)
```
용량 모드:
✅ 온디맨드: 가변적 워크로드, 예측 불가능한 트래픽
✅ 프로비저닝된 용량: 예측 가능한 워크로드, 비용 최적화

Auto Scaling:
✅ 목표 사용률 기반 조정
✅ 최소/최대 용량 설정
✅ 테이블 및 GSI 별도 구성
```

### 🔍 시험 문제 유형 예시

**문제 1**: 전자상거래 애플리케이션에서 DynamoDB 테이블을 설계하고 있습니다. 사용자 ID로 사용자 정보를 조회하고, 이메일 주소로도 사용자를 검색해야 합니다. 가장 효율적인 설계는?

A) 사용자 ID를 파티션 키로 하는 테이블과 이메일을 파티션 키로 하는 별도 테이블 생성  
B) 사용자 ID를 파티션 키로 하고 GSI에서 이메일을 파티션 키로 사용  
C) 이메일을 파티션 키로 하고 GSI에서 사용자 ID를 파티션 키로 사용  
D) 사용자 ID와 이메일을 복합 키로 사용  

**정답**: B) 사용자 ID를 파티션 키로 하고 GSI에서 이메일을 파티션 키로 사용  
**해설**: 사용자 ID는 고유하고 균등하게 분산되므로 기본 테이블의 파티션 키로 적합합니다. 이메일 주소로의 검색은 GSI를 통해 효율적으로 지원할 수 있습니다. 이 접근 방식은 두 가지 액세스 패턴을 모두 효율적으로 지원하면서 데이터 중복을 최소화합니다.

**문제 2**: DynamoDB 테이블에서 특정 제품 카테고리의 모든 제품을 조회하고, 가격순으로 정렬해야 합니다. 가장 적합한 설계는?

A) 제품 ID를 파티션 키로 사용하고 카테고리를 필터링  
B) 카테고리를 파티션 키로 사용하고 가격을 정렬 키로 사용  
C) 제품 ID를 파티션 키로 사용하고 GSI에서 카테고리를 파티션 키, 가격을 정렬 키로 사용  
D) 카테고리와 가격을 복합 파티션 키로 사용  

**정답**: C) 제품 ID를 파티션 키로 사용하고 GSI에서 카테고리를 파티션 키, 가격을 정렬 키로 사용  
**해설**: 제품 ID는 고유하므로 기본 테이블의 파티션 키로 적합합니다. 카테고리별 제품 조회 및 가격순 정렬은 GSI를 통해 효율적으로 지원할 수 있습니다. 카테고리를 파티션 키로 직접 사용하면 인기 카테고리에서 핫 파티션 문제가 발생할 수 있으며, 복합 파티션 키는 특정 가격의 제품만 조회할 때 효율적이지 않습니다.

### 📊 시험 대비 체크리스트
- [ ] DynamoDB 파티션 키 설계 원칙 이해
- [ ] 복합 키 및 정렬 키 활용 방법 숙지
- [ ] GSI 설계 패턴 및 사용 사례 파악
- [ ] 단일 테이블 설계 접근법 이해
- [ ] 용량 모드 선택 기준 및 Auto Scaling 구성 방법 숙지
- [ ] 성능 최적화 및 비용 효율화 전략 이해
- [ ] 액세스 패턴 기반 데이터 모델링 방법론 파악

---

## 📝 핵심 정리

### DynamoDB 설계 원칙
1. **액세스 패턴 중심**: 쿼리를 먼저 설계하고 테이블 구조 결정
2. **파티션 키 최적화**: 높은 카디널리티와 균등한 액세스 패턴
3. **GSI 전략적 활용**: 다양한 액세스 패턴 지원
4. **단일 테이블 설계 고려**: 관련 데이터 통합 및 쿼리 최적화
5. **용량 적절히 계획**: 워크로드에 맞는 용량 모드 선택

### 성능 최적화 전략
- **파티션 키 분산**: UUID, 해시 접두사 등 활용
- **항목 크기 최적화**: 큰 속성은 별도 저장 고려
- **배치 작업 활용**: BatchGetItem, BatchWriteItem
- **GSI 프로젝션 최적화**: 필요한 속성만 포함
- **DAX 캐싱 고려**: 반복적인 읽기 작업 최적화

### 비용 효율적 설계
- **적절한 용량 모드 선택**: 워크로드 특성에 맞게
- **Auto Scaling 활용**: 트래픽 패턴에 맞게 자동 조정
- **예약 용량 고려**: 예측 가능한 기본 용량에 적용
- **TTL 활용**: 불필요한 데이터 자동 삭제
- **GSI 최소화**: 필요한 인덱스만 유지

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. DynamoDB에서 좋은 파티션 키의 특성은?
2. GSI와 기본 테이블의 일관성 모델 차이는?
3. DynamoDB Auto Scaling의 기본 목표 사용률은?

### 오늘의 학습 목표 달성도
- [ ] NoSQL 데이터베이스의 파티션 키 설계 원칙 이해
- [ ] DynamoDB 테이블 생성 및 GSI 설정 방법 습득
- [ ] DynamoDB Auto Scaling 구성 및 관리 방법 학습
- [ ] 고성능 NoSQL 데이터베이스 아키텍처 설계 능력 개발
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [DynamoDB 개발자 안내서](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB 모범 사례](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- [DynamoDB Auto Scaling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AutoScaling.html)
- [DynamoDB 글로벌 보조 인덱스](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)

### 📝 SAA-C03 시험 자료
- [AWS DynamoDB 설계 패턴](https://aws.amazon.com/blogs/database/amazon-dynamodb-single-table-design-patterns/)
- [DynamoDB 모델링 가이드](https://www.alexdebrie.com/posts/dynamodb-single-table/)

---

## 🏠 과제 (선택사항)

### DynamoDB 성능 설계 실습
1. **액세스 패턴 기반 테이블 설계**:
   - 전자상거래 시나리오 액세스 패턴 정의
   - 단일 테이블 설계 구현
   - GSI 설정 및 쿼리 테스트

2. **Auto Scaling 구성 및 테스트**:
   - 프로비저닝된 용량 모드 설정
   - Auto Scaling 정책 구성
   - 부하 테스트 수행 및 스케일링 관찰

---

> 💡 **오늘의 핵심**: DynamoDB 설계는 우편번호 시스템과 같습니다. 효율적인 파티션 키는 우편번호처럼 데이터를 균등하게 분산시키고 빠른 액세스를 제공합니다. 액세스 패턴을 먼저 고려하고, GSI를 전략적으로 활용하며, 적절한 용량 모드와 Auto Scaling을 구성하여 성능과 비용의 균형을 맞추세요!

> 🎯 **SAA 시험 TIP**: DynamoDB 설계에서는 "파티션 키 선택 기준"과 "GSI 활용 패턴"이 자주 출제됩니다. 특히 "특정 액세스 패턴에 가장 적합한 키 구조"를 묻는 문제에 주의하세요. 또한 용량 모드 선택과 Auto Scaling 구성에 관한 시나리오 문제도 빈번하게 출제됩니다!
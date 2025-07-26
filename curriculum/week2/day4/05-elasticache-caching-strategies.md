# ![ElastiCache](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Database/32/Arch_Amazon-ElastiCache_32.svg) Day 2-4-5: ElastiCache 캐싱 전략

## 📚 학습 목표
- Redis와 Memcached의 차이점 및 적합한 사용 사례 이해
- ElastiCache 클러스터 구성 및 관리 방법 습득
- 애플리케이션 캐싱 패턴 구현 및 최적화 방법 학습
- 고성능 분산 캐싱 아키텍처 설계 능력 개발
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## 📚 Redis vs Memcached (메모장 vs 화이트보드) (30분)

![Redis vs Memcached](../images/redis-vs-memcached.svg)

### 두 엔진의 기본 특성 비교

#### 메모장 vs 화이트보드 비유
```
Redis (메모장):
📝 특성: 구조화된 노트, 다양한 형식 지원
🔄 작동 방식: 페이지별 저장, 백업 가능
🎯 목적: 영구적인 기록 및 참조
📊 구조: 다양한 데이터 구조 (목록, 표, 그림)

Memcached (화이트보드):
📝 특성: 임시 메모, 단순한 형식
🔄 작동 방식: 지우고 다시 쓰기 쉬움
🎯 목적: 빠른 정보 공유 및 협업
📊 구조: 키-값 쌍 (단순 텍스트)
```

#### 기술적 차이점
```
데이터 구조:
- Redis: 문자열, 목록, 집합, 정렬된 집합, 해시, 비트맵, HyperLogLog
- Memcached: 문자열만 지원 (단순 키-값)

영속성:
- Redis: RDB 스냅샷, AOF 로그 지원
- Memcached: 영속성 없음 (메모리 전용)

복제 및 고가용성:
- Redis: 기본 제공 복제, 자동 장애 조치
- Memcached: 복제 기능 없음, 클라이언트 측 샤딩

메모리 관리:
- Redis: 더 복잡한 메모리 관리, 메모리 최적화 옵션
- Memcached: 단순한 LRU 기반 메모리 관리, 슬래브 할당자

확장성:
- Redis: 수직 확장 + 클러스터 모드 수평 확장
- Memcached: 수평 확장에 최적화
```

### 사용 사례별 최적 선택

#### Redis 적합한 사용 사례
```
1. 복잡한 데이터 구조 필요:
   - 리더보드 (정렬된 집합)
   - 실시간 분석 (집합 연산)
   - 메시지 큐 (목록)
   - 지리 공간 인덱싱

2. 고급 기능 요구:
   - 트랜잭션 지원
   - Pub/Sub 메시징
   - Lua 스크립팅
   - 키 만료 알림

3. 데이터 지속성 중요:
   - 캐시 재시작 후 복구
   - 재해 복구 요구사항
   - 백업 및 복원 필요
```

#### Memcached 적합한 사용 사례
```
1. 단순한 캐싱 요구사항:
   - 웹 페이지 캐싱
   - API 응답 캐싱
   - 세션 스토어
   - 단순 키-값 조회

2. 대규모 확장성 필요:
   - 매우 높은 처리량
   - 수평적 확장 중심
   - 다중 스레드 성능 중요

3. 메모리 효율성 중요:
   - 단순한 데이터 구조
   - 최대 메모리 활용
   - 낮은 메타데이터 오버헤드
```

#### 선택 기준 및 고려사항
```
기술적 요구사항:
- 데이터 구조 복잡성
- 지속성 요구사항
- 확장 방향 (수직 vs 수평)
- 메모리 효율성 vs 기능 풍부함

운영 고려사항:
- 팀의 기술적 친숙도
- 모니터링 및 관리 용이성
- 장애 복구 전략
- 클라우드 vs 온프레미스

성능 고려사항:
- 읽기/쓰기 비율
- 데이터 크기 및 패턴
- 지연 시간 요구사항
- 처리량 목표
```

---

## 🛠️ ElastiCache 클러스터 구성 (35분)

### 클러스터 아키텍처 설계

#### Redis 클러스터 모드
```
클러스터 모드 비활성화 (단일 노드 또는 복제 그룹):
- 단일 샤드, 최대 6개 복제본
- 모든 데이터는 기본 노드에 저장
- 복제본은 읽기 확장 및 장애 조치용
- 최대 데이터 크기: 노드 유형에 따라 제한

클러스터 모드 활성화:
- 최대 500개 샤드
- 각 샤드는 기본 노드 + 최대 5개 복제본
- 데이터는 샤드 간에 분할
- 최대 데이터 크기: 샤드 수 × 노드 유형 크기
- 키스페이스 분할 (해시 슬롯 기반)
```

#### Memcached 클러스터 구성
```
노드 구성 옵션:
- 단일 노드: 간단한 캐싱 요구사항
- 다중 노드: 수평 확장, 클라이언트 측 샤딩
- 자동 검색: 노드 자동 식별

파티셔닝 전략:
1. 클라이언트 측 샤딩:
   - 애플리케이션이 키 분산 담당
   - 일관된 해싱 알고리즘 사용
   - 노드 추가/제거 시 재분배 필요

2. 자동 검색:
   - ElastiCache 클러스터 구성 자동 검색
   - 노드 추가/제거 자동 감지
   - 클라이언트 라이브러리 지원 필요
```

#### 노드 유형 선택
```
메모리 요구사항 계산:
- 예상 데이터 크기
- 키 및 값 오버헤드
- 메타데이터 및 프래그먼테이션
- 성장 여유 공간 (30-50%)

성능 요구사항 고려:
- vCPU 수 및 네트워크 성능
- 연결 수 및 처리량
- 읽기/쓰기 비율
- 지연 시간 요구사항

노드 패밀리 유형:
- R 패밀리: 메모리 최적화 (대부분의 경우)
- M 패밀리: 범용 (균형 잡힌 워크로드)
- T 패밀리: 버스트 가능 (개발/테스트)
```

### 클러스터 생성 및 관리

#### Redis 클러스터 생성
```
사전 요구사항:
- VPC 및 서브넷 그룹
- 보안 그룹 설정
- 파라미터 그룹 (선택사항)

AWS 콘솔을 통한 생성:
1. ElastiCache 콘솔 → "Redis" → "클러스터 생성"
2. 클러스터 설정:
   - 클러스터 모드 선택
   - 노드 유형 및 수
   - 다중 AZ 활성화 여부
   - 자동 백업 구성
3. 고급 설정:
   - 보안 그룹
   - 암호화 및 인증
   - 유지 관리 기간
4. "클러스터 생성" 클릭

AWS CLI를 통한 생성:
```bash
# 복제 그룹 생성 (클러스터 모드 비활성화)
aws elasticache create-replication-group \
    --replication-group-id redis-cluster \
    --replication-group-description "Redis cluster" \
    --engine redis \
    --cache-node-type cache.r5.large \
    --num-cache-clusters 3 \
    --multi-az-enabled \
    --automatic-failover-enabled

# 클러스터 모드 활성화
aws elasticache create-replication-group \
    --replication-group-id redis-cluster-mode \
    --replication-group-description "Redis cluster mode enabled" \
    --engine redis \
    --cache-node-type cache.r5.large \
    --num-node-groups 3 \
    --replicas-per-node-group 1 \
    --cache-parameter-group default.redis6.x.cluster.on
```

#### Memcached 클러스터 생성
```
AWS 콘솔을 통한 생성:
1. ElastiCache 콘솔 → "Memcached" → "클러스터 생성"
2. 클러스터 설정:
   - 노드 유형 및 수
   - 자동 검색 활성화 여부
3. 고급 설정:
   - 보안 그룹
   - 파라미터 그룹
   - 유지 관리 기간
4. "클러스터 생성" 클릭

AWS CLI를 통한 생성:
```bash
aws elasticache create-cache-cluster \
    --cache-cluster-id memcached-cluster \
    --engine memcached \
    --cache-node-type cache.r5.large \
    --num-cache-nodes 3 \
    --az-mode cross-az \
    --engine-version 1.6.6
```

#### 모니터링 및 유지 관리
```
주요 모니터링 지표:
- CPU 사용률
- 메모리 사용률 (Redis: used_memory/maxmemory)
- 캐시 적중률/실패율
- 연결 수
- 네트워크 처리량
- 복제 지연 (Redis)

CloudWatch 경보 설정:
- 높은 CPU 사용률 (> 90%)
- 높은 메모리 사용률 (> 80%)
- 낮은 캐시 적중률 (< 80%)
- 복제 지연 증가 (> 1초)

유지 관리 전략:
- 정기적인 백업 (Redis)
- 계획된 유지 관리 기간 설정
- 블루/그린 배포 고려
- 자동 장애 조치 테스트 (Redis)
```

---

## 🔄 애플리케이션 캐싱 패턴 구현 (30분)

### 일반적인 캐싱 패턴

#### 지연 로딩 (Lazy Loading)
```
작동 방식:
1. 애플리케이션이 캐시에서 데이터 요청
2. 캐시 적중: 캐시에서 데이터 반환
3. 캐시 미스: 데이터베이스에서 데이터 로드
4. 로드된 데이터를 캐시에 저장
5. 데이터 반환

장점:
- 요청된 데이터만 캐시 (효율적인 메모리 사용)
- 구현 간단
- 사용되지 않는 데이터로 캐시 오염 없음

단점:
- 캐시 미스 시 지연 시간 증가 (3번의 네트워크 홉)
- 데이터가 오래되었을 가능성 (TTL 설정 필요)
- 캐시 웜업 기간 필요

구현 예시 (Python):
```python
def get_user(user_id):
    # 1. 캐시에서 조회
    user = cache.get(f"user:{user_id}")
    if user is not None:
        return user  # 캐시 적중
    
    # 2. 캐시 미스: DB에서 조회
    user = db.query(f"SELECT * FROM users WHERE id = {user_id}")
    
    # 3. 캐시에 저장 (TTL 1시간)
    if user:
        cache.set(f"user:{user_id}", user, ttl=3600)
    
    return user
```

#### 쓰기 전략 (Write Strategies)
```
1. Write-Through:
   - 데이터베이스 쓰기와 동시에 캐시 업데이트
   - 장점: 캐시와 DB 일관성 유지
   - 단점: 쓰기 지연 시간 증가, 사용되지 않는 데이터 캐싱

2. Write-Behind (Write-Back):
   - 캐시에 먼저 쓰고 비동기적으로 DB에 기록
   - 장점: 쓰기 성능 향상, 쓰기 배치 처리 가능
   - 단점: 데이터 손실 위험, 구현 복잡성

3. Write-Around:
   - DB에만 직접 쓰고 캐시는 건너뜀
   - 장점: 캐시 오염 방지, 쓰기 성능 향상
   - 단점: 새로 쓴 데이터 읽을 때 캐시 미스

구현 예시 (Write-Through, Java):
```java
public void updateUser(User user) {
    // 1. 데이터베이스 업데이트
    database.updateUser(user);
    
    // 2. 캐시 업데이트
    cache.set("user:" + user.getId(), user, 3600);
}
```

#### 캐시 무효화 전략
```
1. TTL(Time-To-Live) 기반:
   - 각 항목에 만료 시간 설정
   - 장점: 구현 간단, 자동 갱신
   - 단점: 만료 전 오래된 데이터 제공 가능성

2. 이벤트 기반 무효화:
   - 데이터 변경 시 관련 캐시 항목 무효화
   - 장점: 데이터 일관성 향상
   - 단점: 모든 변경 추적 필요, 복잡성 증가

3. 버전 기반 무효화:
   - 데이터에 버전 번호 추가
   - 캐시 키에 버전 포함
   - 장점: 명시적 무효화 없이 새 버전 사용
   - 단점: 키 관리 복잡성

구현 예시 (이벤트 기반, Node.js):
```javascript
function updateProduct(product) {
    // 1. 데이터베이스 업데이트
    db.products.update(product);
    
    // 2. 관련 캐시 항목 무효화
    cache.del(`product:${product.id}`);
    cache.del(`products:category:${product.categoryId}`);
    cache.del('products:featured');
}
```

### 고급 캐싱 전략

#### 계층적 캐싱
```
구현 방식:
1. 다중 캐시 계층 구성:
   - L1: 애플리케이션 내 로컬 캐시 (ms 지연)
   - L2: ElastiCache (μs-ms 지연)
   - L3: 데이터베이스 (ms-s 지연)

2. 조회 흐름:
   - L1 캐시 확인 → 적중 시 반환
   - L1 미스 → L2 캐시 확인 → 적중 시 L1에 저장 후 반환
   - L2 미스 → DB 조회 → L2, L1에 저장 후 반환

장점:
- 지연 시간 계층화
- 네트워크 홉 최소화
- ElastiCache 부하 감소

단점:
- 구현 복잡성 증가
- 일관성 관리 어려움
- 메모리 중복 사용
```

#### 캐시 사전 준비 (Cache Warming)
```
구현 방식:
1. 정기적 배치 작업:
   - 자주 액세스하는 데이터 식별
   - 정기적으로 캐시 채우기
   - 만료 전 갱신

2. 예측적 로딩:
   - 사용자 행동 분석
   - 다음에 필요할 데이터 예측
   - 백그라운드에서 미리 로드

3. 이벤트 기반 준비:
   - 특정 이벤트 발생 시 관련 데이터 캐싱
   - 예: 로그인 시 사용자 기본 데이터 캐싱

구현 예시 (배치 작업, Python):
```python
def warm_product_cache():
    # 1. 인기 제품 식별
    popular_products = db.query(
        "SELECT id FROM products ORDER BY view_count DESC LIMIT 1000"
    )
    
    # 2. 캐시 채우기
    for product_id in popular_products:
        product = db.query(f"SELECT * FROM products WHERE id = {product_id}")
        cache.set(f"product:{product_id}", product, ttl=3600)
    
    print(f"캐시 준비 완료: {len(popular_products)}개 제품")

# 스케줄러로 정기 실행 (예: 매시간)
```

#### 캐시 일관성 패턴
```
1. 읽기 후 쓰기 (Read-Through/Write-Through):
   - 모든 읽기/쓰기가 캐시 계층을 통과
   - 캐시가 데이터 소스와 일관성 유지 담당
   - 장점: 구현 간단, 일관된 패턴
   - 단점: 캐시 계층 의존성 증가

2. 쓰기 무효화 (Write-Invalidate):
   - 쓰기 시 캐시 항목 삭제
   - 다음 읽기에서 새로 로드
   - 장점: 구현 간단, 일관성 보장
   - 단점: 쓰기 후 첫 읽기 지연

3. 이중 쓰기 (Dual-Write):
   - DB와 캐시에 병렬로 쓰기
   - 장점: 지연 시간 최소화
   - 단점: 부분 실패 가능성, 일관성 문제

4. CAS(Compare-And-Set) 패턴:
   - 버전 번호로 동시 업데이트 관리
   - 장점: 경쟁 조건 방지
   - 단점: 구현 복잡성 증가
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### Redis vs Memcached 선택 (필수 암기)
```
Redis 선택 기준:
✅ 복잡한 데이터 구조 필요
✅ 고가용성 및 자동 장애 조치 필요
✅ 데이터 지속성 요구
✅ Pub/Sub 또는 트랜잭션 필요

Memcached 선택 기준:
✅ 단순한 키-값 캐싱
✅ 대규모 수평 확장 필요
✅ 다중 스레드 성능 중요
✅ 최대 메모리 효율성 필요
```

#### ElastiCache 구성 옵션 (시험 빈출)
```
Redis 구성 옵션:
✅ 클러스터 모드 활성화 vs 비활성화
✅ 다중 AZ 및 자동 장애 조치
✅ 백업 및 복원 기능
✅ 암호화 (전송 중/저장 시)

Memcached 구성 옵션:
✅ 노드 수 및 자동 검색
✅ 다중 AZ 배포
✅ 파라미터 그룹 설정
```

#### 캐싱 전략 (시험 출제)
```
캐싱 패턴:
✅ 지연 로딩 (Lazy Loading)
✅ 쓰기 전략 (Write-Through, Write-Behind)
✅ 캐시 무효화 전략
✅ TTL 설정 및 관리

성능 최적화:
✅ 캐시 적중률 향상 방법
✅ 캐시 사전 준비 (Warming)
✅ 메모리 관리 및 제거 정책
```

### 🔍 시험 문제 유형 예시

**문제 1**: 전자상거래 웹사이트에서 제품 카탈로그를 캐싱하려고 합니다. 제품 데이터는 복잡한 구조를 가지며, 고가용성과 데이터 지속성이 중요합니다. 가장 적합한 ElastiCache 엔진은?

A) 클러스터 모드가 활성화된 Memcached  
B) 클러스터 모드가 비활성화된 Memcached  
C) 클러스터 모드가 활성화된 Redis  
D) 클러스터 모드가 비활성화된 Redis  

**정답**: C) 클러스터 모드가 활성화된 Redis  
**해설**: 복잡한 데이터 구조, 고가용성 및 데이터 지속성 요구사항은 Redis를 선택해야 하는 명확한 지표입니다. 클러스터 모드를 활성화하면 데이터를 여러 샤드에 분산하여 더 큰 데이터셋을 처리하고 더 높은 처리량을 제공할 수 있습니다. Memcached는 복잡한 데이터 구조나 데이터 지속성을 지원하지 않으므로 적합하지 않습니다.

**문제 2**: 웹 애플리케이션에서 세션 데이터를 캐싱하려고 합니다. 세션 데이터는 단순한 키-값 구조이며, 높은 처리량과 수평적 확장성이 중요합니다. 가장 비용 효율적인 솔루션은?

A) 클러스터 모드가 활성화된 Redis  
B) 다중 AZ가 구성된 Redis  
C) 자동 검색이 활성화된 Memcached  
D) DynamoDB를 사용한 세션 저장  

**정답**: C) 자동 검색이 활성화된 Memcached  
**해설**: 세션 데이터는 일반적으로 단순한 키-값 구조이며, 지속성이 필수적이지 않습니다. Memcached는 단순한 키-값 캐싱에 최적화되어 있으며, 자동 검색 기능을 통해 노드를 쉽게 추가하거나 제거할 수 있어 수평적 확장성이 뛰어납니다. Redis는 더 많은 기능을 제공하지만, 단순한 세션 저장에는 오버헤드가 클 수 있습니다. DynamoDB는 캐싱 솔루션이 아니라 데이터베이스 서비스입니다.

### 📊 시험 대비 체크리스트
- [ ] Redis와 Memcached의 주요 차이점 및 선택 기준 이해
- [ ] ElastiCache 클러스터 모드 및 구성 옵션 파악
- [ ] 다양한 캐싱 패턴 및 적합한 사용 사례 이해
- [ ] 캐시 무효화 및 일관성 유지 전략 숙지
- [ ] 캐시 성능 최적화 및 모니터링 방법 이해
- [ ] 고가용성 구성 및 장애 조치 메커니즘 파악
- [ ] 비용 최적화 전략 및 노드 유형 선택 기준 이해

---

## 📝 핵심 정리

### ElastiCache 엔진 선택 가이드
1. **Redis 선택 시나리오**: 복잡한 데이터 구조, 지속성 필요, 고가용성 중요
2. **Memcached 선택 시나리오**: 단순 키-값, 최대 메모리 효율성, 다중 스레드 성능
3. **클러스터 모드 활성화**: 대규모 데이터셋, 높은 처리량, 샤딩 필요
4. **클러스터 모드 비활성화**: 단순한 구성, 읽기 복제본만 필요, 작은 데이터셋

### 효과적인 캐싱 전략
- **지연 로딩 + TTL**: 기본 패턴으로 시작, 구현 간단
- **쓰기 전략 선택**: 워크로드 특성에 맞는 쓰기 패턴 적용
- **계층적 접근**: 로컬 캐시 + ElastiCache 조합으로 지연 시간 최소화
- **사전 준비**: 중요 데이터는 미리 캐싱하여 지연 시간 일관성 유지

### 운영 모범 사례
- **적절한 크기 조정**: 메모리 요구사항 정확히 계산
- **모니터링 설정**: 주요 지표에 대한 경보 구성
- **백업 전략**: Redis의 경우 정기적인 백업 구성
- **보안 강화**: VPC 내 배치, 암호화 활성화, 보안 그룹 제한

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. Redis와 Memcached 중 데이터 지속성을 지원하는 것은?
2. Redis 클러스터 모드의 최대 샤드 수는?
3. 캐시 미스 시 데이터베이스에서 데이터를 로드하는 패턴은?

### 오늘의 학습 목표 달성도
- [ ] Redis와 Memcached의 차이점 및 적합한 사용 사례 이해
- [ ] ElastiCache 클러스터 구성 및 관리 방법 습득
- [ ] 애플리케이션 캐싱 패턴 구현 및 최적화 방법 학습
- [ ] 고성능 분산 캐싱 아키텍처 설계 능력 개발
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [ElastiCache for Redis 사용 설명서](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/WhatIs.html)
- [ElastiCache for Memcached 사용 설명서](https://docs.aws.amazon.com/AmazonElastiCache/latest/mem-ug/WhatIs.html)
- [ElastiCache 모범 사례](https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/BestPractices.html)
- [Redis vs Memcached 비교](https://aws.amazon.com/elasticache/redis-vs-memcached/)

### 📝 SAA-C03 시험 자료
- [캐싱 전략 백서](https://d1.awsstatic.com/whitepapers/performance-at-scale-with-amazon-elasticache.pdf)
- [ElastiCache 설계 패턴](https://aws.amazon.com/blogs/database/design-patterns-for-high-availability-with-amazon-elasticache-for-redis/)

---

## 🏠 과제 (선택사항)

### ElastiCache 캐싱 전략 실습
1. **다양한 캐싱 패턴 구현**:
   - 지연 로딩 패턴 구현
   - Write-Through 패턴 구현
   - 캐시 무효화 전략 테스트

2. **성능 비교 테스트**:
   - Redis vs Memcached 성능 비교
   - 다양한 데이터 크기 및 패턴 테스트
   - 캐시 적중률 및 지연 시간 측정

---

> 💡 **오늘의 핵심**: ElastiCache는 메모장(Redis)과 화이트보드(Memcached) 같습니다. 메모장은 다양한 형식을 지원하고 내용을 저장할 수 있지만, 화이트보드는 단순하고 빠르게 정보를 공유하는 데 최적화되어 있습니다. 워크로드 특성에 맞는 엔진을 선택하고, 효과적인 캐싱 패턴을 구현하여 애플리케이션 성능을 극대화하세요!

> 🎯 **SAA 시험 TIP**: ElastiCache 관련 문제에서는 "Redis vs Memcached 선택 기준"과 "클러스터 모드 활성화 vs 비활성화" 시나리오가 자주 출제됩니다. 또한 "특정 워크로드에 적합한 캐싱 패턴"을 묻는 문제도 빈번하게 나타납니다. 각 엔진의 장단점과 적합한 사용 사례를 명확히 이해하세요!
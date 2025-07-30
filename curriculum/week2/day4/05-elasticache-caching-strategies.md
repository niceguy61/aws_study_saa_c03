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

## 🛠️ 실습: Redis 캐싱 전략 구현 (3달러 내 실습)

### 실습 환경 구성

#### 비용 효율적 실습 설정
```
예상 비용 (1일 기준):
- ElastiCache Redis (cache.t3.micro): $0.017/시간 × 8시간 = $0.136
- 데이터 전송 (1GB 이내): 무료
- EC2 테스트 클라이언트 (t3.micro): $0.0104/시간 × 8시간 = $0.083
- 총 예상 비용: 약 $0.22/일

비용 절약 팁:
- 프리 티어 계정 활용
- 실습 후 즉시 리소스 삭제
- 단일 노드 구성으로 시작
- 스냅샷 생성 후 클러스터 삭제하여 재사용
```

#### Redis 클러스터 생성
```bash
# 1. 서브넷 그룹 생성
aws elasticache create-cache-subnet-group \
    --cache-subnet-group-name redis-practice-subnet-group \
    --cache-subnet-group-description "Practice subnet group for Redis" \
    --subnet-ids subnet-12345678 subnet-23456789

# 2. 보안 그룹 생성 (Redis 포트 6379 허용)
aws ec2 create-security-group \
    --group-name redis-practice-sg \
    --description "Redis practice security group"

aws ec2 authorize-security-group-ingress \
    --group-name redis-practice-sg \
    --protocol tcp \
    --port 6379 \
    --cidr 10.0.0.0/16

# 3. Redis 클러스터 생성 (단일 노드)
aws elasticache create-replication-group \
    --replication-group-id redis-practice \
    --replication-group-description "Practice Redis cluster" \
    --engine redis \
    --cache-node-type cache.t3.micro \
    --num-cache-clusters 1 \
    --cache-subnet-group-name redis-practice-subnet-group \
    --security-group-ids sg-12345678 \
    --engine-version 7.0 \
    --port 6379 \
    --at-rest-encryption-enabled \
    --transit-encryption-enabled false

# 클러스터 상태 확인
aws elasticache describe-replication-groups \
    --replication-group-id redis-practice \
    --query 'ReplicationGroups[0].Status'
```

#### EC2 테스트 클라이언트 설정
```bash
# Amazon Linux 2 인스턴스에서 실행
sudo yum update -y
sudo yum install -y python3 python3-pip redis

# Python Redis 클라이언트 설치
pip3 install redis boto3 flask

# Redis CLI로 연결 테스트
redis-cli -h redis-practice.abc123.cache.amazonaws.com -p 6379 ping
```

### 실습 1: 기본 캐싱 패턴 구현

#### Lazy Loading 패턴 구현
```python
import redis
import json
import time
import random
from datetime import datetime, timedelta

# Redis 연결 설정
redis_client = redis.Redis(
    host='redis-practice.abc123.cache.amazonaws.com',
    port=6379,
    decode_responses=True,
    socket_connect_timeout=5,
    socket_timeout=5
)

# 가상 데이터베이스 (실제로는 RDS/DynamoDB)
fake_database = {
    'user:1': {'id': 1, 'name': 'John Doe', 'email': 'john@example.com'},
    'user:2': {'id': 2, 'name': 'Jane Smith', 'email': 'jane@example.com'},
    'product:101': {'id': 101, 'name': 'iPhone 15', 'price': 1200, 'stock': 50},
    'product:102': {'id': 102, 'name': 'Galaxy S24', 'price': 1100, 'stock': 30}
}

def get_from_database(key):
    """데이터베이스에서 데이터 조회 시뮬레이션"""
    print(f"🔍 데이터베이스에서 조회: {key}")
    time.sleep(0.1)  # DB 조회 지연 시뮬레이션
    return fake_database.get(key)

def lazy_loading_get(key, ttl=300):
    """Lazy Loading 패턴으로 데이터 조회"""
    start_time = time.time()
    
    # 1. 캐시에서 조회 시도
    cached_data = redis_client.get(key)
    
    if cached_data:
        # 캐시 히트
        data = json.loads(cached_data)
        elapsed = (time.time() - start_time) * 1000
        print(f"✅ 캐시 히트: {key} ({elapsed:.2f}ms)")
        return data
    else:
        # 캐시 미스 - 데이터베이스에서 조회
        data = get_from_database(key)
        
        if data:
            # 캐시에 저장
            redis_client.setex(key, ttl, json.dumps(data))
            elapsed = (time.time() - start_time) * 1000
            print(f"❌ 캐시 미스: {key} ({elapsed:.2f}ms) - 캐시에 저장됨")
            return data
        else:
            elapsed = (time.time() - start_time) * 1000
            print(f"❌ 데이터 없음: {key} ({elapsed:.2f}ms)")
            return None

# Lazy Loading 테스트
print("=== Lazy Loading 패턴 테스트 ===")
for i in range(3):
    print(f"\n--- 라운드 {i+1} ---")
    lazy_loading_get('user:1')
    lazy_loading_get('product:101')
    time.sleep(1)
```

#### Write-Through 패턴 구현
```python
def write_through_update(key, data, ttl=300):
    """Write-Through 패턴으로 데이터 업데이트"""
    start_time = time.time()
    
    # 1. 데이터베이스 업데이트
    print(f"💾 데이터베이스 업데이트: {key}")
    fake_database[key] = data
    time.sleep(0.05)  # DB 쓰기 지연 시뮬레이션
    
    # 2. 캐시 업데이트
    redis_client.setex(key, ttl, json.dumps(data))
    
    elapsed = (time.time() - start_time) * 1000
    print(f"✅ Write-Through 완료: {key} ({elapsed:.2f}ms)")
    return True

def write_behind_update(key, data, ttl=300):
    """Write-Behind 패턴으로 데이터 업데이트"""
    start_time = time.time()
    
    # 1. 캐시에 즉시 저장
    redis_client.setex(key, ttl, json.dumps(data))
    
    # 2. 비동기 DB 업데이트를 위해 큐에 추가
    redis_client.lpush('write_queue', json.dumps({'key': key, 'data': data}))
    
    elapsed = (time.time() - start_time) * 1000
    print(f"⚡ Write-Behind 완료: {key} ({elapsed:.2f}ms) - 큐에 추가됨")
    return True

def process_write_queue():
    """Write-Behind 큐 처리"""
    while True:
        # 큐에서 작업 가져오기
        item = redis_client.brpop('write_queue', timeout=1)
        if item:
            queue_data = json.loads(item[1])
            key = queue_data['key']
            data = queue_data['data']
            
            # 데이터베이스 업데이트
            print(f"🔄 비동기 DB 업데이트: {key}")
            fake_database[key] = data
            time.sleep(0.05)
        else:
            break

# Write 패턴 테스트
print("\n=== Write 패턴 테스트 ===")
write_through_update('user:1', {'id': 1, 'name': 'John Updated', 'email': 'john.new@example.com'})
write_behind_update('product:101', {'id': 101, 'name': 'iPhone 15 Pro', 'price': 1300, 'stock': 45})

# Write-Behind 큐 처리
process_write_queue()
```

### 실습 2: 고급 캐싱 전략

#### 캐시 무효화 전략
```python
import threading
import time

def cache_invalidation_demo():
    """캐시 무효화 전략 데모"""
    
    # 1. TTL 기반 무효화
    print("=== TTL 기반 무효화 ===")
    redis_client.setex('temp_data', 5, 'This will expire in 5 seconds')
    
    for i in range(7):
        value = redis_client.get('temp_data')
        print(f"초 {i+1}: {value if value else 'EXPIRED'}")
        time.sleep(1)
    
    # 2. 이벤트 기반 무효화
    print("\n=== 이벤트 기반 무효화 ===")
    
    # 관련 캐시 키들 설정
    redis_client.setex('user:1:profile', 300, json.dumps({'name': 'John', 'email': 'john@example.com'}))
    redis_client.setex('user:1:orders', 300, json.dumps([{'id': 1, 'total': 100}]))
    redis_client.setex('user:1:preferences', 300, json.dumps({'theme': 'dark'}))
    
    # 사용자 정보 변경 시 관련 캐시 모두 무효화
    def invalidate_user_cache(user_id):
        pattern = f'user:{user_id}:*'
        keys = redis_client.keys(pattern)
        if keys:
            redis_client.delete(*keys)
            print(f"사용자 {user_id} 관련 캐시 {len(keys)}개 무효화")
    
    print("무효화 전 캐시 상태:")
    for key in ['user:1:profile', 'user:1:orders', 'user:1:preferences']:
        value = redis_client.get(key)
        print(f"  {key}: {'존재' if value else '없음'}")
    
    invalidate_user_cache(1)
    
    print("무효화 후 캐시 상태:")
    for key in ['user:1:profile', 'user:1:orders', 'user:1:preferences']:
        value = redis_client.get(key)
        print(f"  {key}: {'존재' if value else '없음'}")

cache_invalidation_demo()
```

#### 캐시 워밍 전략
```python
def cache_warming_demo():
    """캐시 워밍 전략 데모"""
    
    print("=== 캐시 워밍 데모 ===")
    
    # 인기 상품 목록 (실제로는 분석 데이터 기반)
    popular_products = ['product:101', 'product:102', 'product:103', 'product:104']
    
    def warm_cache():
        """인기 상품 캐시 사전 로드"""
        print("🔥 캐시 워밍 시작...")
        
        for product_key in popular_products:
            # 데이터베이스에서 데이터 로드
            data = get_from_database(product_key)
            if data:
                # 캐시에 저장 (긴 TTL 설정)
                redis_client.setex(product_key, 3600, json.dumps(data))
                print(f"  ✅ {product_key} 캐시 로드 완료")
        
        print("🔥 캐시 워밍 완료")
    
    def simulate_user_requests():
        """사용자 요청 시뮬레이션"""
        print("\n👥 사용자 요청 시뮬레이션...")
        
        for i in range(10):
            # 인기 상품 중 랜덤 선택
            product_key = random.choice(popular_products)
            start_time = time.time()
            
            cached_data = redis_client.get(product_key)
            elapsed = (time.time() - start_time) * 1000
            
            if cached_data:
                print(f"  요청 {i+1}: {product_key} - 캐시 히트 ({elapsed:.2f}ms)")
            else:
                print(f"  요청 {i+1}: {product_key} - 캐시 미스 ({elapsed:.2f}ms)")
    
    # 캐시 워밍 없이 요청
    print("캐시 워밍 전:")
    simulate_user_requests()
    
    # 캐시 워밍 후 요청
    warm_cache()
    print("\n캐시 워밍 후:")
    simulate_user_requests()

cache_warming_demo()
```

### 실습 3: Redis 고급 데이터 구조 활용

#### 리더보드 구현 (Sorted Sets)
```python
def leaderboard_demo():
    """Redis Sorted Sets를 활용한 리더보드 구현"""
    
    print("=== 게임 리더보드 데모 ===")
    
    # 게임 점수 데이터
    players = [
        ('player1', 1500),
        ('player2', 2300),
        ('player3', 1800),
        ('player4', 2100),
        ('player5', 1200),
        ('player6', 2500),
        ('player7', 1900),
        ('player8', 2200)
    ]
    
    # 리더보드에 점수 추가
    leaderboard_key = 'game:leaderboard'
    redis_client.delete(leaderboard_key)  # 기존 데이터 삭제
    
    for player, score in players:
        redis_client.zadd(leaderboard_key, {player: score})
    
    print("플레이어 점수 추가 완료")
    
    # 상위 5명 조회
    top_players = redis_client.zrevrange(leaderboard_key, 0, 4, withscores=True)
    print("\n🏆 상위 5명:")
    for rank, (player, score) in enumerate(top_players, 1):
        print(f"  {rank}위: {player} - {int(score)}점")
    
    # 특정 플레이어 순위 조회
    player_rank = redis_client.zrevrank(leaderboard_key, 'player3')
    player_score = redis_client.zscore(leaderboard_key, 'player3')
    print(f"\n📊 player3 순위: {player_rank + 1}위 ({int(player_score)}점)")
    
    # 점수 업데이트
    redis_client.zincrby(leaderboard_key, 300, 'player3')
    new_rank = redis_client.zrevrank(leaderboard_key, 'player3')
    new_score = redis_client.zscore(leaderboard_key, 'player3')
    print(f"점수 업데이트 후 player3: {new_rank + 1}위 ({int(new_score)}점)")

leaderboard_demo()
```

#### 실시간 분석 (HyperLogLog)
```python
def analytics_demo():
    """Redis HyperLogLog를 활용한 실시간 분석"""
    
    print("=== 실시간 방문자 분석 데모 ===")
    
    # 일일 방문자 수 추적
    today_key = f"visitors:{datetime.now().strftime('%Y-%m-%d')}"
    
    # 방문자 시뮬레이션
    visitors = [f"user_{i}" for i in range(1, 10001)]  # 10,000명의 방문자
    
    # HyperLogLog에 방문자 추가
    redis_client.delete(today_key)
    for visitor in visitors:
        redis_client.pfadd(today_key, visitor)
    
    # 고유 방문자 수 조회
    unique_visitors = redis_client.pfcount(today_key)
    print(f"📈 오늘 고유 방문자 수: {unique_visitors:,}명")
    
    # 중복 방문자 추가 테스트
    for i in range(1, 1001):  # 처음 1,000명 재방문
        redis_client.pfadd(today_key, f"user_{i}")
    
    unique_visitors_after = redis_client.pfcount(today_key)
    print(f"📈 재방문 후 고유 방문자 수: {unique_visitors_after:,}명 (변화 없음)")
    
    # 메모리 사용량 확인
    memory_usage = redis_client.memory_usage(today_key)
    print(f"💾 HyperLogLog 메모리 사용량: {memory_usage:,} bytes")

analytics_demo()
```

### 실습 4: 성능 벤치마크 및 모니터링

#### 캐시 성능 벤치마크
```python
import concurrent.futures
import statistics

def performance_benchmark():
    """캐시 성능 벤치마크"""
    
    print("=== 성능 벤치마크 ===")
    
    # 테스트 데이터 준비
    test_keys = [f"benchmark:key:{i}" for i in range(1000)]
    test_data = {'message': 'Hello World', 'timestamp': datetime.now().isoformat()}
    
    # 데이터 사전 로드
    for key in test_keys:
        redis_client.setex(key, 300, json.dumps(test_data))
    
    def single_get_test():
        """단일 GET 성능 테스트"""
        times = []
        
        for key in test_keys:
            start_time = time.time()
            redis_client.get(key)
            elapsed = (time.time() - start_time) * 1000
            times.append(elapsed)
        
        return times
    
    def concurrent_get_test(num_threads=10):
        """동시 GET 성능 테스트"""
        times = []
        
        def worker(keys_chunk):
            chunk_times = []
            for key in keys_chunk:
                start_time = time.time()
                redis_client.get(key)
                elapsed = (time.time() - start_time) * 1000
                chunk_times.append(elapsed)
            return chunk_times
        
        # 키를 스레드 수만큼 분할
        chunk_size = len(test_keys) // num_threads
        key_chunks = [test_keys[i:i + chunk_size] for i in range(0, len(test_keys), chunk_size)]
        
        with concurrent.futures.ThreadPoolExecutor(max_workers=num_threads) as executor:
            futures = [executor.submit(worker, chunk) for chunk in key_chunks]
            for future in concurrent.futures.as_completed(futures):
                times.extend(future.result())
        
        return times
    
    # 단일 스레드 테스트
    print("🔍 단일 스레드 GET 테스트...")
    single_times = single_get_test()
    
    print(f"  평균 응답 시간: {statistics.mean(single_times):.2f}ms")
    print(f"  중간값: {statistics.median(single_times):.2f}ms")
    print(f"  95 퍼센타일: {sorted(single_times)[int(len(single_times) * 0.95)]:.2f}ms")
    
    # 동시 스레드 테스트
    print("\n🚀 동시 스레드 GET 테스트...")
    concurrent_times = concurrent_get_test()
    
    print(f"  평균 응답 시간: {statistics.mean(concurrent_times):.2f}ms")
    print(f"  중간값: {statistics.median(concurrent_times):.2f}ms")
    print(f"  95 퍼센타일: {sorted(concurrent_times)[int(len(concurrent_times) * 0.95)]:.2f}ms")
    
    # 처리량 계산
    total_operations = len(test_keys)
    single_throughput = total_operations / (sum(single_times) / 1000)
    concurrent_throughput = total_operations / (max(concurrent_times) / 1000)
    
    print(f"\n📊 처리량 비교:")
    print(f"  단일 스레드: {single_throughput:.0f} ops/sec")
    print(f"  동시 스레드: {concurrent_throughput:.0f} ops/sec")

performance_benchmark()
```

#### Redis 모니터링
```python
def redis_monitoring():
    """Redis 상태 모니터링"""
    
    print("=== Redis 모니터링 ===")
    
    # Redis 정보 조회
    info = redis_client.info()
    
    print("📊 Redis 서버 정보:")
    print(f"  Redis 버전: {info['redis_version']}")
    print(f"  가동 시간: {info['uptime_in_seconds']}초")
    print(f"  연결된 클라이언트: {info['connected_clients']}")
    print(f"  사용 중인 메모리: {info['used_memory_human']}")
    print(f"  최대 메모리: {info.get('maxmemory_human', 'unlimited')}")
    
    print("\n📈 성능 지표:")
    print(f"  총 명령 처리: {info['total_commands_processed']:,}")
    print(f"  초당 명령 처리: {info['instantaneous_ops_per_sec']}")
    print(f"  키 히트율: {info.get('keyspace_hits', 0) / (info.get('keyspace_hits', 0) + info.get('keyspace_misses', 1)) * 100:.2f}%")
    
    print("\n🔑 키스페이스 정보:")
    for db_key, db_info in info.items():
        if db_key.startswith('db'):
            print(f"  {db_key}: {db_info}")

redis_monitoring()
```

### 실습 정리 및 리소스 삭제

#### 비용 절약을 위한 정리 스크립트
```bash
#!/bin/bash

echo "ElastiCache 리소스 정리 시작..."

# Redis 클러스터 삭제
aws elasticache delete-replication-group \
    --replication-group-id redis-practice \
    --no-retain-primary-cluster

# 서브넷 그룹 삭제 (클러스터 삭제 완료 후)
sleep 300  # 5분 대기
aws elasticache delete-cache-subnet-group \
    --cache-subnet-group-name redis-practice-subnet-group

# 보안 그룹 삭제
aws ec2 delete-security-group \
    --group-name redis-practice-sg

# EC2 인스턴스 종료 (테스트 클라이언트)
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0

echo "리소스 정리 완료"
echo "예상 절약 비용: 일일 $0.22"
```

### 실습 결과 분석

#### 캐싱 전략별 성능 비교
```
성능 측정 결과:
1. 응답 시간 비교
   - 캐시 히트: 평균 1-2ms
   - 캐시 미스: 평균 100-150ms (DB 조회 포함)
   - 캐시 적중률: 85-95% (워밍 후)

2. 처리량 비교
   - 단일 스레드: 5,000 ops/sec
   - 동시 스레드: 15,000 ops/sec
   - 메모리 사용량: 50MB (10,000개 키)

3. 캐싱 패턴별 특성
   - Lazy Loading: 구현 간단, 첫 요청 지연
   - Write-Through: 일관성 보장, 쓰기 지연 증가
   - Write-Behind: 쓰기 성능 우수, 데이터 손실 위험

비용 대비 효과:
- 캐시 도입 비용: 일일 $0.22
- 데이터베이스 부하 감소: 80%
- 응답 시간 개선: 98%
- 전체 시스템 처리량: 300% 향상
```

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
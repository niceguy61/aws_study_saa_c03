# Week 2 Day 4: 데이터베이스 성능 최적화

## 📅 일정 개요
**날짜**: 2주차 4일차  
**주제**: 데이터베이스 성능 최적화  
**목표**: 고성능 데이터베이스 아키텍처 설계 및 최적화 전략 수립

---

## 🎯 학습 목표

### 핵심 목표
- [ ] RDS 성능 최적화 및 Performance Insights 활용 방법 습득
- [ ] Multi-AZ와 읽기 복제본을 활용한 고가용성 아키텍처 설계
- [ ] DynamoDB 파티션 키 설계 및 GSI 활용 전략 이해
- [ ] DynamoDB 고급 기능(Streams, Global Tables, DAX, 트랜잭션) 구현
- [ ] ElastiCache를 활용한 캐싱 전략 수립 및 성능 최적화

### SAA-C03 연계 목표
- [ ] 고성능 아키텍처 설계 도메인 (24%) 핵심 개념 정리
- [ ] 복원력을 갖춘 아키텍처 설계 도메인 (26%) 관련 내용 학습
- [ ] 비용 최적화 관점에서의 데이터베이스 선택 및 구성 방법 이해

---

## 📚 강의 구성

### 1교시 (09:00-10:30): RDS 성능 최적화
**파일**: `01-rds-performance-optimization.md`
- 관계형 DB 성능 요소 이해
- RDS 인스턴스 클래스 선택 및 튜닝
- Performance Insights 활용 방법
- **실습**: MySQL RDS 인스턴스 생성 및 성능 테스트

### 2교시 (10:45-12:15): RDS 고가용성
**파일**: `02-rds-high-availability.md`
- Multi-AZ vs 읽기 복제본 비교
- 읽기 복제본을 활용한 부하 분산
- 자동 장애 조치 테스트
- **실습**: Multi-AZ 구성 및 읽기 복제본 생성

### 3교시 (13:15-14:45): DynamoDB 성능 설계
**파일**: `03-dynamodb-performance-design.md`
- NoSQL 파티션 키 설계 원칙
- DynamoDB 테이블 생성 및 GSI 설정
- Auto Scaling 구성 및 관리
- **실습**: 전자상거래 시나리오 DynamoDB 테이블 설계

### 4교시 (15:00-16:30): DynamoDB 고급 기능
**파일**: `04-dynamodb-advanced-features.md`
- DynamoDB Streams 및 Global Tables
- DAX 캐시 구성 및 활용
- 트랜잭션 처리 구현
- **실습**: Lambda와 DynamoDB Streams 연동

### 5교시 (16:45-18:00): ElastiCache 캐싱 전략
**파일**: `05-elasticache-caching-strategies.md`
- Redis vs Memcached 비교
- ElastiCache 클러스터 구성
- 애플리케이션 캐싱 패턴 구현
- **실습**: Redis 클러스터 구성 및 캐싱 패턴 테스트

---

## 🛠️ 실습 환경

### 사용 서비스
- **Amazon RDS**: MySQL, Aurora 인스턴스
- **Amazon DynamoDB**: 테이블, GSI, Streams
- **Amazon ElastiCache**: Redis 클러스터
- **AWS Lambda**: DynamoDB Streams 처리
- **Amazon EC2**: 테스트 클라이언트 (t3.micro)

### 비용 관리
- **예상 비용**: 일일 $2-3 (프리 티어 활용)
- **리소스 정리**: 실습 후 즉시 삭제
- **모니터링**: AWS Budgets 알림 설정

---

## 📋 사전 준비사항

### 기술적 요구사항
- [ ] AWS CLI 설치 및 구성
- [ ] MySQL 클라이언트 설치 (mysql-client)
- [ ] Python 3.x 및 boto3 라이브러리
- [ ] Node.js (Lambda 함수 개발용)

### 지식 요구사항
- [ ] 관계형 데이터베이스 기본 개념
- [ ] NoSQL 데이터베이스 기본 이해
- [ ] SQL 쿼리 작성 능력
- [ ] 기본적인 프로그래밍 지식 (Python/Node.js)

---

## 🎯 실습 시나리오

### 통합 시나리오: 전자상거래 플랫폼
**배경**: 중소규모 전자상거래 플랫폼의 데이터베이스 아키텍처 설계

#### 요구사항
- **사용자 관리**: 회원 정보, 로그인 세션
- **상품 관리**: 카탈로그, 재고, 가격 정보
- **주문 처리**: 주문 생성, 결제, 배송 추적
- **성능 목표**: 응답 시간 < 100ms, 가용성 99.9%

#### 아키텍처 구성
1. **RDS MySQL**: 사용자, 주문 데이터 (ACID 보장)
2. **DynamoDB**: 상품 카탈로그, 세션 데이터 (확장성)
3. **ElastiCache Redis**: 자주 조회되는 데이터 캐싱
4. **Aurora**: 읽기 집약적 분석 쿼리

---

## 📊 평가 방법

### 실습 평가 (70%)
- [ ] RDS 인스턴스 구성 및 성능 최적화
- [ ] DynamoDB 테이블 설계 및 쿼리 구현
- [ ] 캐싱 전략 구현 및 성능 측정
- [ ] 고가용성 구성 및 장애 조치 테스트

### 이론 평가 (30%)
- [ ] 데이터베이스 엔진별 특성 이해
- [ ] 성능 최적화 전략 수립 능력
- [ ] 비용 효율적 아키텍처 설계
- [ ] SAA-C03 관련 문제 해결 능력

---

## 📚 참고 자료

### AWS 공식 문서
- [Amazon RDS 사용 설명서](https://docs.aws.amazon.com/rds/)
- [Amazon DynamoDB 개발자 안내서](https://docs.aws.amazon.com/dynamodb/)
- [Amazon ElastiCache 사용 설명서](https://docs.aws.amazon.com/elasticache/)

### 추가 학습 자료
- [AWS Database Blog](https://aws.amazon.com/blogs/database/)
- [AWS Well-Architected Framework - Performance Efficiency](https://docs.aws.amazon.com/wellarchitected/latest/performance-efficiency-pillar/)
- [SAA-C03 시험 가이드](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf)

---

## 🏠 과제

### 개인 과제: 데이터베이스 성능 최적화 프로젝트
**제출 기한**: 다음 주 월요일 18:00  
**제출 방법**: AWS 계정에 ReadOnlyAccess 역할 부여

#### 과제 내용
1. **RDS 성능 최적화**:
   - MySQL RDS 인스턴스 생성 및 구성
   - Performance Insights 활성화 및 분석
   - 읽기 복제본 구성 및 부하 분산 테스트

2. **DynamoDB 설계**:
   - 전자상거래 시나리오 테이블 설계
   - GSI 구성 및 다양한 쿼리 패턴 구현
   - Auto Scaling 구성 및 부하 테스트

3. **캐싱 전략**:
   - ElastiCache Redis 클러스터 구성
   - 애플리케이션 캐싱 패턴 구현
   - 성능 개선 효과 측정

#### 평가 기준
- **기능 구현** (40%): 요구사항 충족도
- **성능 최적화** (30%): 응답 시간 및 처리량 개선
- **아키텍처 설계** (20%): 확장성 및 가용성 고려
- **비용 효율성** (10%): 리소스 사용 최적화

---

## 💡 학습 팁

### 효과적인 학습 방법
1. **실습 중심 학습**: 이론과 실습을 병행하여 이해도 향상
2. **시나리오 기반 접근**: 실제 비즈니스 요구사항을 고려한 설계
3. **성능 측정**: 최적화 전후 성능 비교로 효과 확인
4. **비용 의식**: 항상 비용 효율성을 고려한 아키텍처 설계

### SAA-C03 시험 대비
1. **핵심 개념 정리**: 각 데이터베이스 서비스의 특성과 사용 사례
2. **비교 분석**: 서비스 간 차이점과 선택 기준 이해
3. **실무 경험**: 실습을 통한 실제 구현 경험 축적
4. **문제 풀이**: 다양한 시나리오 문제 해결 연습

---

> 💡 **오늘의 핵심**: 데이터베이스 성능 최적화는 단순히 더 큰 인스턴스를 선택하는 것이 아닙니다. 워크로드 특성을 이해하고, 적절한 데이터베이스 엔진을 선택하며, 효과적인 캐싱 전략을 구현하는 것이 핵심입니다. 비용 효율성과 성능의 균형을 맞추는 아키텍처를 설계해보세요!

> 🎯 **SAA 시험 TIP**: 데이터베이스 관련 문제에서는 "워크로드 특성에 따른 최적 선택"이 핵심입니다. OLTP vs OLAP, 읽기 vs 쓰기 집약적, 일관성 vs 가용성 등의 트레이드오프를 이해하고, 각 상황에 가장 적합한 솔루션을 선택할 수 있어야 합니다!
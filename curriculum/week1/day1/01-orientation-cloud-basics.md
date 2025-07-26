# Day 1-1: 오리엔테이션 & 클라우드 컴퓨팅 기초

## 📚 학습 목표
- 5주 커리큘럼 전체 이해
- AWS 자격증 취득의 의미와 가치 파악
- 온프레미스와 클라우드 컴퓨팅의 차이점 이해
- 클라우드 컴퓨팅의 핵심 장점 습득
- **SAA-C03 시험 관련**: 클라우드 컴퓨팅 기본 개념 및 AWS 서비스 모델 이해

---

## 🎯 오리엔테이션 (30분)

### 5주 커리큘럼 개요
```
Week 1: 클라우드 기초 + 보안 아키텍처 (30%)
├── 클라우드 컴퓨팅 기초
├── AWS 글로벌 인프라
├── IAM (사용자, 그룹, 역할, 정책)
└── VPC 네트워크 보안

Week 2: 복원력 + 고성능 아키텍처 (50%)
├── EC2 & Auto Scaling
├── 서버리스 & 컨테이너
├── 스토리지 최적화
├── 데이터베이스 성능
└── 네트워크 & CDN

Week 3: 비용 최적화 + 종합 정리 (20%)
├── 컴퓨팅 비용 최적화
├── 스토리지 & DB 비용 최적화
├── Well-Architected Framework
└── 종합 정리

Week 4: 집중 문제풀이
├── 도메인별 문제풀이
├── 모의고사
└── 시험 전략
```

### AWS 자격증의 가치
- **기초 실무 역량**: 이론만이 아닌 실습을 통한 기본 활용 능력
- **취업 경쟁력**: 클라우드 역량으로 차별화된 이력서
- **성장 발판**: 클라우드 분야 진입을 위한 첫걸음
- **글로벌 인정**: 전 세계에서 통용되는 기술 역량 증명

---

## 🎓 학술적 배경: 클라우드 컴퓨팅의 발전사 (15분)

### 컴퓨팅 패러다임의 진화
```
1960s: 메인프레임 (중앙집중식)
  ↓
1980s: 개인용 컴퓨터 (분산식)
  ↓
1990s: 클라이언트-서버 (네트워크 기반)
  ↓
2000s: 웹 서비스 (인터넷 기반)
  ↓
2006: AWS 출시 (클라우드 컴퓨팅 시대)
  ↓
현재: 하이브리드/멀티클라우드
```

### 클라우드 컴퓨팅의 이론적 기반

#### 1. 가상화 기술 (Virtualization)
- **하이퍼바이저**: 물리적 하드웨어를 여러 가상 머신으로 분할
- **컨테이너화**: OS 레벨 가상화로 더 가벼운 격리
- **리소스 추상화**: 물리적 제약을 논리적으로 극복

#### 2. 분산 시스템 이론
- **CAP 정리**: 일관성(Consistency), 가용성(Availability), 분할 허용성(Partition tolerance)
- **BASE 모델**: 기본적 가용성(Basically Available), 소프트 상태(Soft state), 최종 일관성(Eventual consistency)
- **마이크로서비스 아키텍처**: 단일 애플리케이션을 작은 서비스들로 분해

#### 3. 경제학적 원리
- **규모의 경제**: 대규모 운영으로 단위 비용 절감
- **네트워크 효과**: 사용자 증가에 따른 가치 증대
- **장기 꼬리 이론**: 다양한 니치 서비스들의 집합적 가치

---

## 💡 클라우드 컴퓨팅 기초 (45분)

### 온프레미스 vs 클라우드 비교

![On-premise vs Cloud](../images/onpremise-vs-cloud.svg)

#### 온프레미스 (자가용)
```
초기 투자: 서버 구매 (수천만원)
         ↓
운영 인력: 24시간 관리 인력 필요
         ↓
유지보수: 하드웨어 교체, 소프트웨어 업데이트
         ↓
확장성: 미리 예측해서 용량 계획
```

#### 클라우드 (택시)
```
초기 투자: 사용한 만큼만 지불
         ↓
운영 관리: AWS가 인프라 관리
         ↓
자동 업데이트: 최신 기술 자동 적용
         ↓
탄력적 확장: 필요할 때 즉시 확장/축소
```

### 클라우드 컴퓨팅의 핵심 장점

#### 1. 비용 효율성
- **CAPEX → OPEX**: 자본 지출을 운영 비용으로 전환
- **사용량 기반**: 실제 사용한 리소스만 지불
- **규모의 경제**: AWS의 대규모 인프라로 비용 절감

#### 2. 확장성 (Scalability)
- **수직 확장**: 서버 성능 업그레이드 (Scale Up)
- **수평 확장**: 서버 개수 증가 (Scale Out)
- **자동 확장**: 트래픽에 따른 자동 리소스 조정

#### 3. 탄력성 (Elasticity)
- **즉시 확장**: 몇 분 내에 리소스 추가
- **즉시 축소**: 불필요한 리소스 즉시 제거
- **비용 최적화**: 필요한 만큼만 사용

#### 4. 안정성 (Reliability)
- **고가용성**: 99.99% 가동률 보장
- **장애 복구**: 자동 장애 감지 및 복구
- **백업**: 자동화된 백업 및 복원

#### 5. 보안 (Security)
- **전문 보안팀**: 24/7 보안 모니터링
- **규정 준수**: 각종 보안 인증 획득
- **암호화**: 데이터 전송 및 저장 암호화

#### 6. 글로벌 접근성
- **전 세계 배포**: 몇 분 내에 글로벌 서비스
- **지연 시간 최소화**: 사용자와 가까운 위치에서 서비스
- **재해 복구**: 여러 지역에 분산된 인프라

---

## 🏢 기업들의 클라우드 전환 사례

### 스타트업의 선택
```
문제: 초기 투자 자금 부족
해결: 클라우드로 최소 비용 시작
결과: 서비스 성장에 따라 인프라 확장
```

### 중견기업의 고민
```
문제: 기존 인프라 유지비용 증가
해결: 클라우드로 30-50% 비용 절감
결과: IT 운영비를 사업 투자로 전환
```

### 대기업의 전략
```
문제: 글로벌 확장 시 현지 인프라 구축 부담
해결: 클라우드로 전 세계 즉시 서비스
결과: 빠른 시장 진입과 비용 효율성
```

---

## 🌐 클라우드 서비스 모델

![Cloud Service Models](../images/cloud-service-models.svg)

### IaaS (Infrastructure as a Service)
- **제공**: 가상 서버, 스토리지, 네트워크
- **관리**: 운영체제부터 애플리케이션까지 직접 관리
- **예시**: Amazon EC2, Google Compute Engine
- **비유**: 빈 사무실 임대 (인테리어는 직접)

### PaaS (Platform as a Service)
- **제공**: 개발 플랫폼과 런타임 환경
- **관리**: 애플리케이션 코드만 관리
- **예시**: AWS Elastic Beanstalk, Google App Engine
- **비유**: 가구 갖춘 사무실 임대 (업무만 하면 됨)

### SaaS (Software as a Service)
- **제공**: 완성된 소프트웨어 서비스
- **관리**: 사용만 하면 됨
- **예시**: Gmail, Office 365, Salesforce
- **비유**: 호텔 (모든 서비스 제공)

---

## 🔧 실습: 클라우드 개념 이해

### 실습 1: 비용 비교 계산
```
시나리오: 웹 서비스 운영 (월 1만 사용자)

온프레미스 비용:
- 서버 구매: 3,000만원
- 월 전기료: 50만원
- 월 인건비: 300만원
- 연간 총비용: 4,200만원

클라우드 비용:
- EC2 인스턴스: 월 30만원
- 스토리지: 월 10만원
- 네트워크: 월 20만원
- 연간 총비용: 720만원

절약 효과: 3,480만원 (83% 절약)
```

### 실습 2: 확장성 시나리오
```
상황: 갑작스런 트래픽 10배 증가

온프레미스:
1. 서버 주문 (2-4주 소요)
2. 설치 및 설정 (1주 소요)
3. 총 5주 후 대응 가능
4. 트래픽 감소 후에도 고정비용

클라우드:
1. Auto Scaling 설정 (5분)
2. 자동으로 서버 10배 증가
3. 트래픽 감소 시 자동 축소
4. 사용한 만큼만 비용 지불
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### 클라우드 컴퓨팅의 6가지 장점 (AWS 공식)
1. **고정비를 가변비로 전환** (Trade capital expense for variable expense)
2. **규모의 경제로 인한 이익** (Benefit from massive economies of scale)
3. **용량 추정 불필요** (Stop guessing capacity)
4. **속도와 민첩성 향상** (Increase speed and agility)
5. **데이터센터 운영 비용 절약** (Stop spending money on running data centers)
6. **몇 분 만에 전 세계 배포** (Go global in minutes)

#### 클라우드 배포 모델 (시험 빈출)
- **퍼블릭 클라우드**: 완전히 클라우드 기반 배포
- **하이브리드**: 클라우드와 온프레미스 연결
- **온프레미스**: 프라이빗 클라우드 (레거시 IT 인프라)

#### Well-Architected Framework 5개 기둥
1. **운영 우수성** (Operational Excellence)
2. **보안** (Security)
3. **안정성** (Reliability)
4. **성능 효율성** (Performance Efficiency)
5. **비용 최적화** (Cost Optimization)

### 🔍 시험 문제 유형 예시

**문제**: 회사에서 예측할 수 없는 트래픽 패턴을 가진 웹 애플리케이션을 운영하고 있습니다. 클라우드 컴퓨팅의 어떤 특성이 이 상황에 가장 적합합니까?

A) 고가용성
B) 탄력성 (Elasticity)
C) 내구성
D) 보안

**정답**: B) 탄력성 - 수요에 따라 자동으로 리소스를 확장/축소할 수 있는 능력

### 📊 시험 대비 체크리스트
- [ ] 클라우드 컴퓨팅의 6가지 장점 암기
- [ ] 3가지 서비스 모델(IaaS, PaaS, SaaS) 구분
- [ ] 3가지 배포 모델(Public, Hybrid, On-premises) 이해
- [ ] Well-Architected Framework 5개 기둥 숙지
- [ ] 탄력성 vs 확장성 개념 구분

---

## 📝 핵심 정리

### 클라우드 컴퓨팅의 핵심 특징
1. **온디맨드 셀프서비스**: 필요할 때 즉시 리소스 할당
2. **광범위한 네트워크 접근**: 어디서나 인터넷으로 접근
3. **리소스 풀링**: 여러 사용자가 리소스 공유
4. **빠른 탄력성**: 신속한 확장과 축소
5. **측정 가능한 서비스**: 사용량 기반 과금

### 클라우드 도입 시 고려사항
- **보안**: 데이터 보호 및 규정 준수
- **비용**: 예상 사용량과 비용 계획
- **성능**: 서비스 요구사항 충족
- **종속성**: 특정 클라우드 업체 의존도
- **마이그레이션**: 기존 시스템 이전 계획

---

## 🤔 토론 주제

1. **우리 회사/프로젝트에서 클라우드를 도입한다면?**
   - 어떤 장점이 있을까?
   - 어떤 우려사항이 있을까?

2. **온프레미스가 더 적합한 경우는?**
   - 어떤 상황에서는 온프레미스가 나을까?
   - 하이브리드 클라우드는 언제 사용할까?

---

## 📚 다음 시간 예고

**AWS 글로벌 인프라 & 계정 설정**
- AWS 리전과 가용영역의 개념
- AWS 계정 생성 및 기본 설정
- 프리티어 활용법과 비용 관리
- 강사 접근 권한 설정

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. 클라우드 컴퓨팅의 6가지 장점 중 3가지를 말해보세요.
2. IaaS, PaaS, SaaS의 차이점을 설명하세요.
3. 탄력성(Elasticity)과 확장성(Scalability)의 차이는?

### 오늘의 학습 목표 달성도
- [ ] 클라우드 컴퓨팅 기본 개념 이해
- [ ] 온프레미스 vs 클라우드 비교 분석
- [ ] AWS 서비스 모델 구분
- [ ] SAA 시험 관련 핵심 개념 파악

---

## 📖 참고 자료

### 📚 학술 자료 및 연구 논문
- [NIST Cloud Computing Definition (SP 800-145)](https://csrc.nist.gov/publications/detail/sp/800-145/final) - 클라우드 컴퓨팅 공식 정의
- [IEEE Cloud Computing Standards](https://standards.ieee.org/ieee/1934/7106/) - 클라우드 컴퓨팅 표준
- [ACM Computing Surveys - Cloud Computing](https://dl.acm.org/doi/10.1145/1721654.1721672) - 클라우드 컴퓨팅 종합 조사
- [MIT Technology Review - Cloud Computing](https://www.technologyreview.com/2021/02/24/1017797/cloud-computing-amazon-microsoft-google/) - 클라우드 기술 동향
- [Harvard Business Review - Cloud Strategy](https://hbr.org/2021/01/a-practical-guide-to-hybrid-cloud-strategy) - 클라우드 전략 가이드

### 🏢 AWS 공식 문서
- [AWS 클라우드란?](https://aws.amazon.com/what-is-aws/) - AWS 소개
- [클라우드 컴퓨팅이란?](https://aws.amazon.com/what-is-cloud-computing/) - 클라우드 컴퓨팅 기초
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) - 아키텍처 설계 원칙
- [AWS 경제성 백서](https://aws.amazon.com/economics/) - 클라우드 경제학
- [AWS 백서 모음](https://aws.amazon.com/whitepapers/) - 기술 백서
- [AWS 아키텍처 센터](https://aws.amazon.com/architecture/) - 참조 아키텍처
- [AWS 고객 사례](https://aws.amazon.com/solutions/case-studies/) - 실제 도입 사례

### 📝 SAA-C03 시험 자료
- [AWS Certified Solutions Architect Associate 시험 가이드](https://aws.amazon.com/certification/certified-solutions-architect-associate/) - 공식 시험 가이드
- [AWS 샘플 문제](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Sample-Questions.pdf) - 샘플 문제
- [AWS 시험 준비 과정](https://aws.amazon.com/training/classroom/exam-readiness-aws-certified-solutions-architect-associate/) - 시험 준비 과정
- [AWS Skill Builder](https://skillbuilder.aws/) - 무료 온라인 학습

### 📊 시장 조사 및 통계
- [Gartner Cloud Market Report 2024](https://www.gartner.com/en/newsroom/press-releases/2024-04-10-gartner-forecasts-worldwide-public-cloud-end-user-spending-to-reach-679-billion-in-2024) - 클라우드 시장 전망
- [IDC Cloud Infrastructure Report](https://www.idc.com/getdoc.jsp?containerId=prUS51025823) - 클라우드 인프라 동향
- [Flexera State of the Cloud Report 2024](https://info.flexera.com/CM-REPORT-State-of-the-Cloud) - 클라우드 현황 보고서

---

## 🏠 과제 (선택사항)

### 개념 정리 과제
1. **클라우드 컴퓨팅 발전사 타임라인** 작성 (A4 1페이지)
2. **우리 학교/회사의 클라우드 도입 시나리오** 분석 (비용, 장단점 포함)
3. **SAA-C03 시험 가이드** 읽고 핵심 포인트 정리

### 실습 준비
- AWS 계정 생성 준비 (신용카드 또는 체크카드)
- 프리티어 한도 및 과금 정책 숙지

---

> 💡 **오늘의 핵심**: 클라우드는 선택이 아닌 필수! 하지만 무작정 도입하는 것이 아니라 비즈니스 요구사항에 맞는 전략적 접근이 중요합니다.

> 🎯 **SAA 시험 TIP**: 클라우드 컴퓨팅의 6가지 장점과 Well-Architected Framework는 시험에서 반드시 나오는 기본 개념입니다!
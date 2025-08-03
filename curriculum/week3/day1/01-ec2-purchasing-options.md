# Day 1-1: EC2 구매 옵션 비교

## 🎯 학습 목표
- EC2 인스턴스의 4가지 구매 옵션 완전 이해
- 비즈니스 시나리오별 최적 구매 옵션 선택 능력 습득
- SAA-C03 시험의 비용 최적화 문제 해결 능력 향상

## 📚 핵심 개념

### 1. 온디맨드 인스턴스 (On-Demand Instances)
> **비유**: 택시 이용 - 필요할 때마다 바로 이용하고 사용한 만큼만 지불

#### 특징
- **과금 방식**: 초 단위 과금 (Linux/Windows)
- **약정 없음**: 장기 계약이나 선불 결제 불필요
- **즉시 사용**: 언제든지 시작/중지 가능
- **가격**: 가장 비싼 옵션

#### 적합한 사용 사례
- **개발/테스트 환경**: 불규칙한 사용 패턴
- **단기 프로젝트**: 3개월 미만의 워크로드
- **예측 불가능한 워크로드**: 트래픽 패턴을 알 수 없는 경우
- **첫 번째 AWS 경험**: 워크로드 특성 파악 단계

#### 시험 포인트 ⭐
```
Q: 새로운 애플리케이션을 개발 중이며, 워크로드 패턴을 예측할 수 없습니다. 
   가장 적합한 EC2 구매 옵션은?
A: On-Demand Instances - 유연성이 가장 높고 약정 없이 사용 가능
```

### 2. 예약 인스턴스 (Reserved Instances)
> **비유**: 아파트 전세 - 1~3년 계약으로 할인 혜택

```mermaid
graph TB
    A[예약 인스턴스] --> B[Standard RI]
    A --> C[Convertible RI]
    
    B --> B1[최대 72% 할인]
    B --> B2[인스턴스 유형 고정]
    B --> B3[가장 높은 할인율]
    
    C --> C1[최대 54% 할인]
    C --> C2[인스턴스 유형 변경 가능]
    C --> C3[유연성 제공]
    
    style B fill:#e8f5e8
    style C fill:#fff3e0
```

#### 예약 인스턴스 유형

##### Standard Reserved Instances
- **할인율**: 최대 72% (3년 전체 선불 기준)
- **유연성**: 인스턴스 패밀리 변경 불가
- **적용**: 동일한 인스턴스 유형에만 적용

##### Convertible Reserved Instances  
- **할인율**: 최대 54% (3년 전체 선불 기준)
- **유연성**: 인스턴스 패밀리, 운영체제, 테넌시 변경 가능
- **교환**: 동등하거나 더 높은 가치의 인스턴스로 교환

#### 결제 옵션
1. **전체 선불 (All Upfront)**: 최대 할인율
2. **부분 선불 (Partial Upfront)**: 중간 할인율
3. **선불 없음 (No Upfront)**: 최소 할인율

#### 적합한 사용 사례
- **안정적인 워크로드**: 1년 이상 지속적 사용
- **예측 가능한 사용량**: 베이스라인 용량
- **비용 최적화 우선**: 장기적 비용 절감 목표

#### 시험 포인트 ⭐
```
Q: 3년간 지속적으로 사용할 예정이며, 인스턴스 유형 변경 가능성이 있는 경우?
A: Convertible Reserved Instances - 유연성과 비용 절감 모두 확보

Q: 예약 인스턴스의 최대 할인율은?
A: Standard RI 3년 전체 선불 시 최대 72%
```

### 3. 스팟 인스턴스 (Spot Instances)
> **비유**: 항공편 막차 할인 - 남는 자리를 저렴하게 이용

```mermaid
graph LR
    A[스팟 인스턴스 수명주기] --> B[시작]
    B --> C[정상 실행]
    C --> D{용량 부족?}
    D -->|아니오| C
    D -->|예| E[2분 전 알림]
    E --> F[인스턴스 중단]
    F --> G[새 인스턴스 시작]
    G --> C
    
    style E fill:#ffcdd2
    style F fill:#ffcdd2
    style C fill:#c8e6c9
```

#### 특징
- **할인율**: 온디맨드 대비 최대 90% 할인
- **중단 가능**: AWS가 용량이 필요하면 2분 전 통지 후 중단
- **스팟 가격**: 수요와 공급에 따라 실시간 변동
- **스팟 요청**: 최대 가격 설정으로 입찰

#### 스팟 인스턴스 중단 처리
1. **스팟 인스턴스 중단 알림**: 2분 전 메타데이터로 통지
2. **하이버네이션**: 메모리 상태를 EBS에 저장
3. **중단 동작**: Stop, Terminate, Hibernate 중 선택

#### 적합한 사용 사례
- **배치 처리**: 중단되어도 재시작 가능한 작업
- **빅데이터 분석**: 분산 처리로 일부 노드 중단 허용
- **CI/CD**: 빌드/테스트 환경
- **웹 크롤링**: 상태 비저장 작업

#### 부적합한 사용 사례
- **데이터베이스**: 중단 시 데이터 손실 위험
- **웹 서버**: 사용자 경험에 직접 영향
- **중요한 배치 작업**: 완료 시간이 중요한 경우

#### 시험 포인트 ⭐
```
Q: 대용량 로그 분석 작업을 비용 효율적으로 수행하려면?
A: Spot Instances - 중단 허용 가능한 배치 작업에 최적

Q: 스팟 인스턴스 중단 전 통지 시간은?
A: 2분 전 메타데이터를 통해 통지
```

### 4. 전용 호스트 (Dedicated Hosts)
> **비유**: 전용 빌딩 임대 - 물리적 서버 전체를 독점 사용

#### 특징
- **물리적 격리**: 다른 고객과 하드웨어 공유 안 함
- **라이선스 호환**: BYOL(Bring Your Own License) 지원
- **가시성**: 소켓, 코어, 호스트 ID 확인 가능
- **배치 제어**: 특정 호스트에 인스턴스 배치 가능

#### 전용 인스턴스 vs 전용 호스트

| 구분 | Dedicated Instances | Dedicated Hosts |
|------|-------------------|-----------------|
| **물리적 격리** | ✅ | ✅ |
| **하드웨어 가시성** | ❌ | ✅ |
| **BYOL 지원** | ❌ | ✅ |
| **인스턴스 배치 제어** | ❌ | ✅ |
| **비용** | 낮음 | 높음 |

#### 적합한 사용 사례
- **규정 준수**: 물리적 격리 요구사항
- **라이선스 최적화**: Windows Server, SQL Server BYOL
- **성능 민감**: 네트워크 성능 최적화 필요

#### 시험 포인트 ⭐
```
Q: 기존 Windows Server 라이선스를 AWS에서 사용하려면?
A: Dedicated Hosts - BYOL 지원으로 라이선스 비용 절약

Q: 물리적 서버 정보(소켓, 코어)를 확인해야 하는 경우?
A: Dedicated Hosts - 하드웨어 가시성 제공
```

## 💰 실제 기업 비용 최적화 사례

### 사례 1: Airbnb의 예약 인스턴스 전략 (2018년)
**상황**: 연간 AWS 비용 $100M, 30% 비용 절감 목표

#### 최적화 과정
```
1단계: 사용 패턴 분석 (3개월)
- 베이스라인 워크로드: 60%
- 가변 워크로드: 30% 
- 피크 워크로드: 10%

2단계: 구매 전략 수립
- Standard RI: 베이스라인 60% 커버
- Convertible RI: 성장 예상 영역 20%
- On-Demand: 가변 워크로드 20%

3단계: 결과
- 연간 $30M 절약 (30% 달성)
- ROI: 투자 대비 300% 수익
```

### 사례 2: Netflix의 스팟 인스턴스 활용
**상황**: 대용량 비디오 인코딩 작업 비용 최적화

#### 스팟 인스턴스 전략
```
기존 방식:
- c5.4xlarge On-Demand
- 시간당 $0.68
- 월 1,000시간 사용
- 월 비용: $680

스팟 인스턴스 적용:
- 다양한 인스턴스 유형 혼합 사용
- 평균 80% 할인 달성
- 월 비용: $136
- 절약: $544/월 (80%)

핵심 성공 요인:
- 중단 허용 가능한 워크로드 식별
- 체크포인트 기반 재시작 로직
- 여러 AZ/인스턴스 유형 분산
```

### 강사 시연 내용: AWS 요금 계산기 활용
**시연 시나리오**: t3.medium 웹서버 1년 운영 비용 비교
1. **온디맨드**: $364.44/년
2. **1년 Standard RI**: $309/년 (15% 절약)
3. **1년 Convertible RI**: $324/년 (11% 절약)
4. **스팟 인스턴스**: $109/년 (70% 절약, 중단 허용 시)

## 📊 구매 옵션 선택 가이드

### 의사결정 트리
```
워크로드 지속 기간은?
├─ 3개월 미만 → On-Demand
├─ 3-12개월
│  ├─ 중단 허용 → Spot
│  └─ 중단 불허 → On-Demand
└─ 12개월 이상
   ├─ 안정적 사용량 → Reserved Instances
   ├─ 가변적 사용량 → On-Demand + Spot 조합
   └─ 규정 준수 → Dedicated Hosts
```

### 비용 최적화 전략
1. **베이스라인 + 피크**: RI로 베이스 커버, 피크는 On-Demand/Spot
2. **혼합 전략**: 70% RI + 20% On-Demand + 10% Spot
3. **단계적 접근**: On-Demand로 시작 → 패턴 파악 → RI 전환

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **비용 최적화**: "가장 비용 효율적인 옵션은?"
2. **워크로드 특성**: "중단 허용 가능한 배치 작업"
3. **규정 준수**: "물리적 격리가 필요한 경우"
4. **라이선스**: "기존 라이선스 활용"

### 핵심 암기 사항 (시험 출제 빈도 높음)
- **온디맨드**: 유연성 최고, 비용 최고, 약정 없음
- **예약 인스턴스**: 최대 72% 할인 (Standard 3년 전체 선불)
- **스팟**: 최대 90% 할인, 2분 전 중단 통지, 배치 작업 최적
- **전용 호스트**: BYOL 지원, 하드웨어 가시성, 규정 준수

### AWS 공식 문서에서 확인해야 할 핵심 정보
- [EC2 인스턴스 유형별 요금](https://aws.amazon.com/ec2/pricing/on-demand/)
- [리전별 스팟 가격 기록](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances-history.html)
- [예약 인스턴스 권장사항](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-recommendations.html)

### 함정 문제 주의사항 (AWS 문서 기반)
- **Convertible RI**: 인스턴스 패밀리 변경 가능 (Standard는 불가) - [공식 문서](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-convertible-exchange.html)
- **스팟 인스턴스**: 데이터베이스나 웹 서버에는 부적합 - [모범 사례](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html)
- **전용 인스턴스 vs 전용 호스트**: BYOL은 전용 호스트만 지원 - [차이점 비교](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-instances.html#dedicated-instances-vs-dedicated-hosts)

## 💡 실무 팁 (AWS 모범 사례 기반)

### 예약 인스턴스 구매 전략
1. **사용량 분석**: 최소 6개월 사용 데이터 확보 - [AWS 권장사항](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-recommendations.html)
2. **점진적 구매**: 한 번에 모든 용량을 예약하지 말고 단계적 구매
3. **마켓플레이스 활용**: 불필요한 RI는 마켓플레이스에서 판매 - [마켓플레이스 가이드](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-market-general.html)

### 스팟 인스턴스 활용 팁
1. **다양한 인스턴스 유형**: 여러 유형으로 분산하여 중단 위험 감소 - [모범 사례](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html)
2. **스팟 플릿**: 자동으로 최적 인스턴스 조합 선택 - [Spot Fleet 가이드](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet.html)
3. **중단 처리**: 애플리케이션 레벨에서 중단 신호 처리 로직 구현 - [중단 처리 가이드](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html#spot-instance-termination-notices)

### AWS 공식 도구 활용
- [EC2 Instance Recommendations](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ri-recommendations.html): 예약 인스턴스 구매 권장사항
- [Spot Instance Advisor](https://aws.amazon.com/ec2/spot/instance-advisor/): 스팟 인스턴스 중단 빈도 확인
- [AWS Trusted Advisor](https://docs.aws.amazon.com/support/latest/user/trusted-advisor.html): 비용 최적화 권장사항

---

## 📝 퀴즈

### 문제 1
회사에서 1년간 지속적으로 사용할 웹 서버를 운영하려고 합니다. 비용을 최대한 절약하면서도 인스턴스 유형 변경 가능성을 고려해야 합니다. 가장 적합한 옵션은?

A) On-Demand Instances
B) Standard Reserved Instances  
C) Convertible Reserved Instances
D) Spot Instances

**정답: C) Convertible Reserved Instances**
**해설**: 1년 이상 지속 사용으로 RI가 적합하며, 인스턴스 유형 변경 가능성을 고려하면 Convertible RI가 최적입니다.

### 문제 2
대용량 로그 분석을 위한 배치 작업을 수행합니다. 작업이 중단되어도 재시작할 수 있으며, 비용을 최대한 절약하고 싶습니다. 가장 적합한 옵션은?

A) On-Demand Instances
B) Reserved Instances
C) Spot Instances  
D) Dedicated Hosts

**정답: C) Spot Instances**
**해설**: 중단 허용 가능한 배치 작업에는 최대 90% 할인이 가능한 Spot Instances가 최적입니다.

### 문제 3
기존 Windows Server 라이선스를 AWS에서 사용하여 비용을 절약하고 싶습니다. 어떤 옵션을 선택해야 할까요?

A) On-Demand Instances
B) Reserved Instances
C) Dedicated Instances
D) Dedicated Hosts

**정답: D) Dedicated Hosts**
**해설**: BYOL(Bring Your Own License)은 Dedicated Hosts에서만 지원됩니다. [AWS 공식 문서](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-hosts-BYOL.html) 참조

---

## 🔗 AWS 공식 문서 참고 자료

### EC2 구매 옵션 공식 가이드
- [Amazon EC2 구매 옵션](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
- [Amazon EC2 요금 정책](https://aws.amazon.com/ec2/pricing/)
- [AWS 요금 계산기](https://calculator.aws/)

### 예약 인스턴스 (Reserved Instances)
- [예약 인스턴스 개요](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-reserved-instances.html)
- [예약 인스턴스 구매 가이드](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-market-general.html)
- [Convertible 예약 인스턴스](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-convertible-exchange.html)
- [예약 인스턴스 마켓플레이스](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ri-market-concepts-buying.html)

### 스팟 인스턴스 (Spot Instances)
- [스팟 인스턴스 개요](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)
- [스팟 인스턴스 요청](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-requests.html)
- [스팟 플릿 (Spot Fleet)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet.html)
- [스팟 인스턴스 중단 처리](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html)
- [스팟 인스턴스 하이버네이션](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-interruptions.html#hibernate-spot-instances)

### 전용 호스트 (Dedicated Hosts)
- [전용 호스트 개요](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-hosts-overview.html)
- [전용 호스트 vs 전용 인스턴스](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-instances.html)
- [BYOL (Bring Your Own License)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-hosts-BYOL.html)

### 비용 관리 도구
- [AWS Cost Explorer](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ce-what-is.html)
- [AWS Budgets](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html)
- [AWS Cost and Usage Report](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)
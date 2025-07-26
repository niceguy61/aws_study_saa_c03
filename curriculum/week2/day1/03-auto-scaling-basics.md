# Day 2-1-3: Auto Scaling 기초

## 📚 학습 목표
- Auto Scaling의 개념과 필요성 완전 이해
- Auto Scaling Group 구성 요소 및 동작 원리 파악
- CloudWatch 메트릭 기반 스케일링 정책 설계 능력 습득
- 실제 트래픽 패턴에 맞는 스케일링 전략 수립
- **SAA-C03 시험 관련**: 확장 가능한 아키텍처 설계 핵심 개념

---

## 🎓 학술적 배경: 자동 확장 시스템 이론 (15분)

### 자동 확장의 이론적 기반

#### 제어 이론 (Control Theory) 적용
```
피드백 제어 시스템 (1940년대 노버트 위너의 사이버네틱스):
입력(트래픽) → 시스템(애플리케이션) → 출력(성능 메트릭)
                    ↑
               제어기(Auto Scaling)
                    ↑
               피드백(CloudWatch)

PID 제어기 개념 (1922년 니콜라스 미노르스키 개발):
- P (Proportional): 현재 오차에 비례한 조정
- I (Integral): 과거 오차의 누적을 고려한 조정  
- D (Derivative): 오차 변화율을 고려한 조정

Auto Scaling에서의 적용:
- 현재 메트릭 값 (P): CPU 사용률 70% → 즉시 반응
- 메트릭 변화 추세 (D): 급격한 증가 감지 → 선제적 대응
- 쿨다운 기간을 통한 안정화 (I): 과거 조정 이력 고려

학술적 근거:
- MIT의 Jay Forrester 교수 "System Dynamics" (1961)
- 카네기멜론 대학의 "Adaptive Systems" 연구 (1980년대)
- Google의 "Large-scale cluster management at Google with Borg" (2015)
```

#### 큐잉 이론 (Queueing Theory)
```
리틀의 법칙 (Little's Law, 1961년 존 리틀 교수):
L = λ × W
- L: 시스템 내 평균 요청 수
- λ: 초당 도착하는 요청 수 (처리량)
- W: 평균 응답 시간

Auto Scaling 적용:
- 응답 시간 증가 → 더 많은 인스턴스 필요
- 처리량 증가 → 스케일 아웃 트리거
- 시스템 용량 = 인스턴스 수 × 인스턴스당 처리량

M/M/c 큐 모델 (Erlang의 연구 기반):
- M: 포아송 도착 프로세스 (웹 트래픽 패턴)
- M: 지수 서비스 시간 (서버 처리 시간)
- c: 서버 수 (인스턴스 수)

실제 적용 사례:
- Amazon의 "The Mathematics of Web Search" (2003)
- Google의 "MapReduce: Simplified Data Processing" (2004)
- Netflix의 "Chaos Engineering" 연구 (2010년대)
```

#### 탄력성 vs 확장성
```
확장성 (Scalability):
- 수직 확장 (Scale Up): 더 큰 인스턴스
- 수평 확장 (Scale Out): 더 많은 인스턴스
- 정적 확장: 미리 계획된 용량 증설

탄력성 (Elasticity):
- 동적 확장: 수요에 따른 자동 조정
- 양방향 확장: 확장 + 축소
- 실시간 대응: 즉각적인 용량 조정
```

---

## 🏢 Auto Scaling = 엘리베이터 운영 시스템 (30분)

![Auto Scaling Concept](../images/auto-scaling-concept.svg)

### Auto Scaling 개념 이해

#### 엘리베이터 운영 시스템 비유 - "롯데월드타워의 지혜"
```
평상시 (낮은 트래픽):
🏢 건물: 2대 엘리베이터 운영 (전체 6대 중)
👥 사람들: 대기 시간 짧음 (평균 30초)
⚡ 전력: 최소 전력 소비 (월 100만원)
💰 비용: 기본 운영비

출퇴근 시간 (높은 트래픽):
🏢 건물: 6대 엘리베이터 모두 운영
👥 사람들: 대기 시간 유지 (여전히 30초)
⚡ 전력: 높은 전력 소비 (월 300만원)
💰 비용: 높은 운영비 (필요시에만)

실제 사례 - 롯데월드타워:
"우리는 AI 기반 엘리베이터 관리 시스템을 도입했습니다. 
평상시에는 2-3대만 운영하다가, 출퇴근 시간이나 
관광객이 몰리는 시간에는 모든 엘리베이터를 가동합니다. 
이를 통해 전력비를 40% 절약하면서도 
대기 시간을 일정하게 유지할 수 있었습니다."
- 롯데월드타워 시설관리팀장, 2019년 인터뷰

Auto Scaling 원리:
- 대기 시간 = 응답 시간
- 엘리베이터 수 = 인스턴스 수
- 사람 수 = 트래픽 양
- 운영비 = AWS 비용
- 관리 시스템 = CloudWatch + Auto Scaling
```

### Auto Scaling의 핵심 가치 - Netflix의 성공 스토리

#### 1. 비용 최적화 - "Netflix의 1억 달러 절약 프로젝트"
```
전통적 방식 (정적 용량):
- 최대 트래픽 기준으로 인프라 구축
- 평상시 리소스 낭비 (70-80% 유휴)
- 고정 비용 발생

Netflix의 도전 (2011년):
- 전 세계 2,500만 구독자
- 피크 시간(저녁 8-11시) 트래픽 집중
- 데이터센터 운영비 연간 5억 달러

Auto Scaling 도입 후 (2012년):
- 실제 필요량에 맞춰 동적 조정
- 평균 리소스 활용률 향상 (80-90%)
- 사용한 만큼만 비용 지불

Netflix의 혁신적 접근:
"우리는 시청자가 잠들면 서버도 잠들게 했습니다. 
새벽 2시에 영화를 보는 사람은 많지 않으니까요."
- Netflix 클라우드 아키텍트, 2013년

비용 절감 효과:
- Netflix: 연간 1억 달러 절약 (2013년 발표)
- 일반 기업: 30-50% 비용 절감 가능
- 스타트업: 최대 70% 비용 절감 사례
```

#### 2. 성능 보장 - "Stranger Things 시즌3 런칭의 기적"
```
Netflix의 성능 목표 (2019년):
- 평균 CPU 사용률: 70% 이하
- 평균 응답 시간: 200ms 이하
- 에러율: 0.01% 이하 (99.99% 가용성)

2019년 7월 4일, Stranger Things 시즌3 출시:
- 예상 시청자: 1,500만 명
- 실제 동시 접속자: 2,600만 명 (73% 초과)
- 전 세계 인터넷 트래픽의 15% 차지

Auto Scaling의 마법:
- 15분 만에 서버 용량 3배 확장
- 전 세계 17개 리전에서 동시 스케일링
- 평균 응답 시간 180ms 유지 (목표 달성)

자동 대응 메커니즘:
- 메트릭 임계값 초과 시 자동 확장
- 성능 저하 방지
- 사용자 경험 일관성 유지

Netflix 엔지니어의 증언:
"그날 밤, 우리는 사무실에서 긴장하며 모니터를 지켜봤습니다. 
하지만 Auto Scaling이 모든 것을 완벽하게 처리했죠. 
마치 오케스트라의 지휘자처럼 말입니다."
- Netflix 인프라 엔지니어, 2019년
```

#### 3. 가용성 향상 - "2016년 AWS 대규모 장애 극복기"
```
2016년 9월 20일, AWS us-east-1 리전 장애:
- S3, EC2, RDS 등 주요 서비스 영향
- 수많은 웹사이트와 앱 서비스 중단
- Netflix는? 정상 서비스 유지!

Netflix의 비밀 무기:
- 비정상 인스턴스 자동 교체 (30초 이내)
- 최소 인스턴스 수 보장 (각 AZ별 최소 2대)
- 다중 AZ 분산 배치 (3개 AZ에 균등 분산)

자동 복구 메커니즘:
- 헬스 체크 실패 시 인스턴스 종료
- 새로운 정상 인스턴스 시작 (다른 AZ에서)
- 서비스 중단 시간 최소화 (평균 45초)

Chaos Engineering의 힘:
"우리는 매일 의도적으로 서버를 죽입니다. 
그래서 진짜 장애가 와도 당황하지 않죠."
- Netflix의 Chaos Monkey 개발자

결과:
- 99.99% 가용성 달성 (연간 52분 다운타임)
- 고객 이탈률 0.1% 미만 유지
- "Netflix는 AWS보다 안정적" 평가 획득

교훈:
"Auto Scaling은 단순한 용량 조정이 아니라 
비즈니스 연속성을 보장하는 생명줄입니다."
- Netflix 클라우드 아키텍처 팀
```

---

## 🔧 Auto Scaling Group 구성 요소 (45분)

### Auto Scaling Group 아키텍처

#### 핵심 구성 요소
```
1. Launch Template/Configuration:
   - 인스턴스 생성 템플릿
   - AMI, 인스턴스 유형, 보안 그룹 등 정의
   - 버전 관리 지원

2. Auto Scaling Group:
   - 인스턴스 그룹 관리
   - 원하는 용량, 최소/최대 용량 설정
   - 가용 영역 분산 정책

3. Scaling Policies:
   - 확장/축소 조건 정의
   - CloudWatch 메트릭 기반
   - 단계별 스케일링 정책

4. CloudWatch Alarms:
   - 메트릭 모니터링
   - 임계값 기반 알림
   - 스케일링 정책 트리거
```

### Launch Template 설계

#### Launch Template vs Launch Configuration
```
Launch Template (권장):
✅ 버전 관리 지원
✅ 여러 인스턴스 유형 지원
✅ 스팟 인스턴스 지원
✅ T2/T3 무제한 모드 지원
✅ 최신 기능 지원

Launch Configuration (레거시):
❌ 버전 관리 불가
❌ 단일 인스턴스 유형만
❌ 제한적 기능
❌ 새로운 기능 미지원
```

#### Launch Template 구성 요소
```json
{
  "LaunchTemplateName": "web-server-template",
  "LaunchTemplateData": {
    "ImageId": "ami-0c02fb55956c7d316",
    "InstanceType": "t3.medium",
    "KeyName": "my-key-pair",
    "SecurityGroupIds": ["sg-12345678"],
    "IamInstanceProfile": {
      "Name": "EC2-S3-Role"
    },
    "UserData": "base64-encoded-script",
    "BlockDeviceMappings": [
      {
        "DeviceName": "/dev/xvda",
        "Ebs": {
          "VolumeSize": 20,
          "VolumeType": "gp3",
          "DeleteOnTermination": true
        }
      }
    ],
    "TagSpecifications": [
      {
        "ResourceType": "instance",
        "Tags": [
          {"Key": "Name", "Value": "WebServer"},
          {"Key": "Environment", "Value": "Production"}
        ]
      }
    ]
  }
}
```

### Auto Scaling Group 설정

#### 용량 설정
```
Desired Capacity (원하는 용량):
- 현재 유지하고자 하는 인스턴스 수
- 스케일링 정책에 의해 동적 변경
- 초기 시작 시 생성되는 인스턴스 수

Min Size (최소 용량):
- 항상 유지해야 하는 최소 인스턴스 수
- 가용성 보장을 위한 기본 용량
- 0으로 설정 시 모든 인스턴스 종료 가능

Max Size (최대 용량):
- 확장 가능한 최대 인스턴스 수
- 비용 제한 및 리소스 한계 설정
- 예상치 못한 과도한 확장 방지

예시 설정:
- Min: 2 (기본 가용성)
- Desired: 4 (평상시 용량)
- Max: 20 (최대 확장 한계)
```

#### 가용 영역 분산
```
다중 AZ 배치 전략:
- 인스턴스를 여러 AZ에 균등 분산
- 단일 AZ 장애 시에도 서비스 지속
- 로드 밸런서와 연동하여 트래픽 분산

AZ 밸런싱:
- AZ 간 인스턴스 수 균형 유지
- 불균형 발생 시 자동 재조정
- 새로운 AZ 추가 시 점진적 분산

예시:
3개 AZ, Desired Capacity 6:
- AZ-A: 2 인스턴스
- AZ-B: 2 인스턴스  
- AZ-C: 2 인스턴스
```

### 헬스 체크 설정

#### 헬스 체크 유형
```
EC2 헬스 체크:
- EC2 인스턴스 상태 확인
- 인스턴스 시작/중지/종료 상태
- 하이퍼바이저 레벨 모니터링

ELB 헬스 체크:
- 로드 밸런서 타겟 상태 확인
- 애플리케이션 레벨 모니터링
- HTTP/HTTPS 응답 확인
- 더 정확한 애플리케이션 상태 반영

권장 설정:
- ELB 헬스 체크 활성화
- Grace Period: 300초 (애플리케이션 시작 시간 고려)
- Health Check Type: ELB
```

#### 헬스 체크 프로세스
```
1. 헬스 체크 실행 (30초마다)
2. 연속 실패 시 Unhealthy 상태로 변경
3. Grace Period 경과 후 인스턴스 종료
4. 새로운 인스턴스 시작
5. 새 인스턴스 헬스 체크 통과 후 서비스 투입

Grace Period 설정 고려사항:
- 애플리케이션 시작 시간
- 의존성 서비스 연결 시간
- 초기화 스크립트 실행 시간
- 일반적으로 300-600초 설정
```

---

## 📊 CloudWatch 메트릭 기반 스케일링 (30분)

### 주요 메트릭 이해

#### CPU 기반 메트릭
```
CPUUtilization:
- 가장 일반적인 스케일링 메트릭
- 0-100% 범위
- 5분 평균값 사용 권장

설정 예시:
- Scale Out: CPU > 70% (2분간 지속)
- Scale In: CPU < 30% (5분간 지속)
- 쿨다운: Scale Out 300초, Scale In 600초

주의사항:
- CPU 스파이크에 과민 반응 방지
- 애플리케이션 특성 고려 (CPU vs I/O 집약적)
```

#### 메모리 기반 메트릭
```
MemoryUtilization:
- CloudWatch Agent 설치 필요
- 애플리케이션별 메모리 사용 패턴 고려
- Java 애플리케이션의 경우 GC 패턴 고려

설정 예시:
- Scale Out: Memory > 80%
- Scale In: Memory < 50%
- Java 힙 메모리 별도 모니터링 권장
```

#### 네트워크 기반 메트릭
```
NetworkIn/NetworkOut:
- 네트워크 트래픽 기반 스케일링
- 대역폭 집약적 애플리케이션에 적합
- 바이트 단위 측정

NetworkPacketsIn/NetworkPacketsOut:
- 패킷 수 기반 스케일링
- 작은 요청이 많은 애플리케이션에 적합
```

#### 애플리케이션 레벨 메트릭
```
Request Count per Target (ALB):
- 인스턴스당 요청 수
- 웹 애플리케이션에 이상적
- 설정 예시: 인스턴스당 1000 요청/분

Response Time (ALB):
- 평균 응답 시간
- 사용자 경험 직접 연관
- 설정 예시: 평균 응답 시간 > 500ms

Queue Depth (SQS):
- 대기 중인 메시지 수
- 배치 처리 애플리케이션에 적합
- 설정 예시: 큐 깊이 > 100개 메시지
```

### 스케일링 정책 설계

#### 단순 스케일링 (Simple Scaling)
```
특징:
- 단일 메트릭 기반
- 고정된 조정 값
- 쿨다운 기간 필수

예시:
- CPU > 70% → 인스턴스 2개 추가
- CPU < 30% → 인스턴스 1개 제거
- 쿨다운: 300초

장점: 단순하고 이해하기 쉬움
단점: 세밀한 조정 어려움
```

#### 단계 스케일링 (Step Scaling)
```
특징:
- 메트릭 값에 따른 단계별 조정
- 더 정교한 스케일링
- 쿨다운 기간 불필요

예시:
CPU 70-80%: +1 인스턴스
CPU 80-90%: +2 인스턴스  
CPU 90%+: +4 인스턴스

CPU 20-30%: -1 인스턴스
CPU 10-20%: -2 인스턴스
CPU <10%: -3 인스턴스

장점: 세밀한 조정 가능
단점: 설정 복잡성
```

#### 대상 추적 스케일링 (Target Tracking)
```
특징:
- 목표 값 유지
- 자동 스케일링 정책 생성
- 가장 권장되는 방식

예시:
- 목표 CPU 사용률: 50%
- 목표 요청 수: 인스턴스당 1000개/분
- 목표 응답 시간: 200ms

동작 방식:
- 현재 값 < 목표 값: Scale In
- 현재 값 > 목표 값: Scale Out
- PID 제어기와 유사한 동작

장점: 설정 간단, 안정적 동작
단점: 단일 메트릭만 지원
```

### 실습: Auto Scaling Group 생성

#### 1단계: Launch Template 생성
```bash
# Launch Template 생성
aws ec2 create-launch-template \
    --launch-template-name web-server-template \
    --launch-template-data '{
        "ImageId": "ami-0c02fb55956c7d316",
        "InstanceType": "t3.medium",
        "KeyName": "my-key-pair",
        "SecurityGroupIds": ["sg-12345678"],
        "UserData": "'$(base64 -w 0 user-data.sh)'",
        "TagSpecifications": [
            {
                "ResourceType": "instance",
                "Tags": [
                    {"Key": "Name", "Value": "WebServer-ASG"},
                    {"Key": "Environment", "Value": "Production"}
                ]
            }
        ]
    }'
```

#### 2단계: Auto Scaling Group 생성
```bash
# Auto Scaling Group 생성
aws autoscaling create-auto-scaling-group \
    --auto-scaling-group-name web-server-asg \
    --launch-template LaunchTemplateName=web-server-template,Version='$Latest' \
    --min-size 2 \
    --max-size 10 \
    --desired-capacity 4 \
    --vpc-zone-identifier "subnet-12345678,subnet-87654321,subnet-11223344" \
    --health-check-type ELB \
    --health-check-grace-period 300 \
    --tags Key=Name,Value=WebServer-ASG,PropagateAtLaunch=true
```

#### 3단계: 스케일링 정책 생성
```bash
# Scale Out 정책
aws autoscaling put-scaling-policy \
    --auto-scaling-group-name web-server-asg \
    --policy-name scale-out-policy \
    --policy-type TargetTrackingScaling \
    --target-tracking-configuration '{
        "TargetValue": 50.0,
        "PredefinedMetricSpecification": {
            "PredefinedMetricType": "ASGAverageCPUUtilization"
        },
        "ScaleOutCooldown": 300,
        "ScaleInCooldown": 600
    }'
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### Auto Scaling 핵심 개념 (필수 암기)
```
Auto Scaling Group 구성 요소:
🚀 Launch Template: 인스턴스 생성 템플릿 (권장)
🚀 Launch Configuration: 레거시 방식
📊 Scaling Policies: 확장/축소 정책
⚠️ Health Checks: EC2 vs ELB 헬스 체크
🌐 Multi-AZ: 가용 영역 분산 배치

용량 설정:
- Min Size: 최소 인스턴스 수 (가용성)
- Desired Capacity: 현재 목표 인스턴스 수
- Max Size: 최대 인스턴스 수 (비용 제한)
```

#### 스케일링 정책 유형 (시험 빈출)
```
Target Tracking Scaling (권장):
✅ 목표 값 유지 (예: CPU 50%)
✅ 자동 정책 생성
✅ 안정적 동작
❌ 단일 메트릭만 지원

Step Scaling:
✅ 메트릭 값에 따른 단계별 조정
✅ 세밀한 제어 가능
✅ 쿨다운 불필요
❌ 설정 복잡

Simple Scaling (레거시):
✅ 단순한 설정
❌ 쿨다운 필수
❌ 세밀한 조정 어려움
```

#### 헬스 체크 유형 (시험 출제)
```
EC2 Health Check:
- 인스턴스 레벨 상태 확인
- 하이퍼바이저 기반 모니터링
- 기본 설정

ELB Health Check (권장):
- 애플리케이션 레벨 상태 확인
- HTTP/HTTPS 응답 기반
- 더 정확한 상태 반영
- 로드 밸런서 연동 시 필수
```

### 🔍 시험 문제 유형 예시

**문제 1**: 웹 애플리케이션의 트래픽이 예측하기 어렵고 CPU 사용률을 50% 수준으로 유지하고 싶습니다. 가장 적절한 Auto Scaling 정책은?

A) Simple Scaling with CPU > 50%
B) Step Scaling with multiple CPU thresholds
C) Target Tracking Scaling with 50% CPU target
D) Scheduled Scaling with fixed times

**정답**: C) Target Tracking Scaling with 50% CPU target
**해설**: 목표 값을 유지하는 Target Tracking이 가장 적합하며 설정도 간단

**문제 2**: Auto Scaling Group에서 인스턴스가 비정상 상태로 판단되어 종료되었지만 애플리케이션은 정상 작동하고 있었습니다. 가장 가능성이 높은 원인은?

A) EC2 인스턴스 하드웨어 장애
B) 보안 그룹 설정 오류
C) Health Check Grace Period가 너무 짧음
D) Launch Template 설정 오류

**정답**: C) Health Check Grace Period가 너무 짧음
**해설**: 애플리케이션 시작 시간보다 Grace Period가 짧으면 정상 인스턴스도 비정상으로 판단

**문제 3**: 배치 처리 애플리케이션에서 SQS 큐의 메시지 수에 따라 Auto Scaling을 구성하려고 합니다. 가장 적절한 메트릭은?

A) CPUUtilization
B) NetworkIn
C) ApproximateNumberOfVisibleMessages
D) MemoryUtilization

**정답**: C) ApproximateNumberOfVisibleMessages
**해설**: SQS 큐 깊이는 배치 처리 워크로드의 스케일링에 가장 적합한 메트릭

### 📊 시험 대비 체크리스트
- [ ] Auto Scaling Group 구성 요소 및 설정 방법
- [ ] Launch Template vs Launch Configuration 차이점
- [ ] 3가지 스케일링 정책 유형 및 적용 시나리오
- [ ] EC2 vs ELB 헬스 체크 차이점 및 선택 기준
- [ ] Grace Period 개념 및 설정 고려사항
- [ ] 다중 AZ 배치 및 밸런싱 전략
- [ ] CloudWatch 메트릭 기반 스케일링 설계

---

## 📝 핵심 정리

### Auto Scaling 설계 원칙
1. **적절한 메트릭 선택**: CPU, 메모리, 네트워크, 애플리케이션 레벨
2. **안정적인 정책**: Target Tracking 우선 고려
3. **헬스 체크**: ELB 헬스 체크 + 적절한 Grace Period
4. **다중 AZ**: 가용성 향상을 위한 분산 배치

### 스케일링 정책 선택 가이드
- **예측 가능한 패턴**: Scheduled Scaling
- **단일 메트릭 목표**: Target Tracking Scaling
- **복잡한 조건**: Step Scaling
- **단순한 요구사항**: Simple Scaling

### 비용 최적화 전략
- **적절한 인스턴스 유형**: 워크로드에 맞는 선택
- **스팟 인스턴스**: 비용 민감한 워크로드
- **스케일 인 정책**: 불필요한 리소스 신속 제거
- **모니터링**: 지속적인 최적화

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. Target Tracking Scaling의 가장 큰 장점은 무엇인가요?
2. ELB 헬스 체크를 사용해야 하는 이유는?
3. Grace Period가 너무 짧으면 어떤 문제가 발생하나요?

### 오늘의 학습 목표 달성도
- [ ] Auto Scaling 개념과 필요성 이해
- [ ] Auto Scaling Group 구성 요소 파악
- [ ] CloudWatch 메트릭 기반 스케일링 정책 설계
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🎓 학술 자료
- [Control Theory in Computing Systems](https://ieeexplore.ieee.org/)
- [Queueing Theory Applications](https://dl.acm.org/)
- [Elastic Computing Research](https://www.computer.org/)

### 🏢 AWS 공식 문서
- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/)
- [Auto Scaling Groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroup.html)
- [Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)
- [CloudWatch Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/)

### 📝 SAA-C03 시험 자료
- [AWS Auto Scaling 모범 사례](https://aws.amazon.com/autoscaling/best-practices/)
- [확장 가능한 아키텍처 설계 가이드](https://aws.amazon.com/architecture/scalable/)

---

## 🏠 과제 (선택사항)

### Auto Scaling 실습
1. **기본 Auto Scaling Group 구성**: Launch Template + ASG + Target Tracking
2. **다중 메트릭 스케일링**: CPU + 메모리 기반 복합 정책
3. **부하 테스트**: Apache Bench를 이용한 스케일링 동작 확인

### 시나리오 분석 과제
- 다양한 애플리케이션 유형별 최적 스케일링 전략 설계
- 비용 vs 성능 트레이드오프 분석
- 장애 시나리오별 Auto Scaling 동작 예측

---

> 💡 **오늘의 핵심**: Auto Scaling은 엘리베이터 운영 시스템과 같습니다. 사용자(트래픽)의 수요에 맞춰 엘리베이터(인스턴스) 수를 자동으로 조정하여 대기 시간(응답 시간)을 일정하게 유지하면서 운영비(AWS 비용)를 최적화합니다!

> 🎯 **SAA 시험 TIP**: Target Tracking Scaling이 가장 권장되는 방식이며, ELB 헬스 체크와 적절한 Grace Period 설정이 안정적인 Auto Scaling의 핵심입니다. 스케일링 정책 유형별 특징과 적용 시나리오를 명확히 구분하여 암기하세요!
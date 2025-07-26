# AWS SAA-C03 용어집

이 용어집은 AWS Solutions Architect Associate(SAA-C03) 학습 과정에서 나오는 주요 용어와 개념을 정리한 것입니다. 주차별로 학습하는 내용에 따라 용어가 추가됩니다.

## 📋 용어집 현황
- **총 용어 수**: 150+ 개
- **마지막 업데이트**: 2025년 1월 (Week 1-2 교재 기반)
- **포함 범위**: 1주차(클라우드 기초 + 보안), 2주차(복원력 + 고성능 아키텍처)
- **분류 체계**: 서비스별, 도메인별 분류로 학습 효율성 극대화

## 🎯 사용 방법
1. **주차별 학습**: 해당 주차 학습 전후 용어 확인
2. **시험 준비**: 도메인별로 정리된 용어로 체계적 복습
3. **실습 참고**: 실습 중 모르는 용어 즉시 검색
4. **면접 준비**: 기술 면접 시 정확한 용어 사용

## 1주차: 클라우드 기초 및 보안 아키텍처

### 클라우드 컴퓨팅 기초
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 클라우드 컴퓨팅 | 인터넷을 통해 IT 리소스를 온디맨드로 제공하는 서비스 | AWS 전체 |
| CAPEX | 자본 지출(Capital Expenditure). 서버 구매와 같은 초기 투자 비용 | - |
| OPEX | 운영 지출(Operational Expenditure). 사용한 만큼 지불하는 클라우드 비용 모델 | - |
| 확장성 | 필요에 따라 리소스를 확장하거나 축소할 수 있는 능력 | Auto Scaling |
| 탄력성 | 수요 변화에 자동으로 대응하여 리소스를 조정하는 능력 | EC2, Lambda |
| IaaS | Infrastructure as a Service. 가상 서버, 스토리지 등 인프라 제공 | EC2, S3 |
| PaaS | Platform as a Service. 개발 플랫폼과 런타임 환경 제공 | Elastic Beanstalk |
| SaaS | Software as a Service. 완성된 소프트웨어 서비스 제공 | WorkMail |
| 가상화 | 물리적 하드웨어를 여러 가상 머신으로 분할하는 기술 | EC2 |
| 하이퍼바이저 | 가상화를 구현하는 소프트웨어 계층 | EC2 |

### AWS 글로벌 인프라
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 리전 | AWS 데이터 센터가 위치한 지리적 영역 | 글로벌 인프라 |
| 가용 영역(AZ) | 각 리전 내의 물리적으로 분리된 데이터 센터 | 글로벌 인프라 |
| 엣지 로케이션 | CloudFront 콘텐츠 캐싱을 위한 전 세계 지점 | CloudFront |
| 로컬 영역 | 사용자와 가까운 위치에 있는 AWS 인프라 확장 | Local Zones |

### 보안 및 IAM
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 공동 책임 모델 | AWS와 고객 간의 보안 책임 분담 구조 | 보안 |
| IAM | Identity and Access Management. AWS 리소스 접근 제어 서비스 | IAM |
| 루트 사용자 | AWS 계정 생성 시 만들어지는 모든 권한을 가진 사용자 | IAM |
| IAM 사용자 | AWS 서비스와 리소스에 접근하기 위해 생성하는 개체 | IAM |
| IAM 그룹 | IAM 사용자들의 집합으로 권한 관리 효율화 | IAM |
| IAM 역할 | 임시로 권한을 빌려주는 시스템 | IAM |
| IAM 정책 | 권한을 정의하는 JSON 문서 | IAM |
| MFA | Multi-Factor Authentication. 다중 인증 | IAM |
| STS | Security Token Service. 임시 보안 자격 증명 발급 서비스 | IAM |
| 역할 전환 | 다른 계정이나 역할의 권한을 임시로 사용하는 기능 | IAM |
| 교차 계정 액세스 | 다른 AWS 계정의 리소스에 접근하는 방법 | IAM |
| AWS Organizations | 여러 AWS 계정을 중앙에서 관리하는 서비스 | Organizations |
| SCP | Service Control Policy. 조직 단위의 권한 제어 정책 | Organizations |
| 페더레이션 | 외부 자격 증명 공급자와 AWS 간의 신뢰 관계 | IAM |
| SAML | Security Assertion Markup Language. 인증 정보 교환 표준 | IAM |
| SSO | Single Sign-On. 한 번 로그인으로 여러 서비스 접근 | IAM Identity Center |

### VPC 및 네트워킹
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| VPC | Virtual Private Cloud. AWS 클라우드 내 논리적으로 격리된 네트워크 | VPC |
| 서브넷 | VPC 내의 IP 주소 범위 | VPC |
| CIDR | Classless Inter-Domain Routing. IP 주소 할당 방법 | VPC |
| 라우팅 테이블 | 네트워크 트래픽 경로를 결정하는 규칙 집합 | VPC |
| 인터넷 게이트웨이 | VPC와 인터넷 간의 통신을 가능하게 하는 구성 요소 | VPC |
| NAT 게이트웨이 | 프라이빗 서브넷의 인스턴스가 인터넷에 접근할 수 있게 해주는 서비스 | VPC |
| 보안 그룹 | 인스턴스 레벨의 방화벽 | VPC |
| 네트워크 ACL | 서브넷 레벨의 방화벽 | VPC |
| VPC 피어링 | 두 VPC 간의 네트워크 연결 | VPC |
| VPC 엔드포인트 | VPC에서 AWS 서비스에 프라이빗하게 접근하는 방법 | VPC |
| Direct Connect | 온프레미스와 AWS 간의 전용 네트워크 연결 | Direct Connect |
| VPN | Virtual Private Network. 암호화된 네트워크 연결 | VPN |
| Transit Gateway | 여러 VPC와 온프레미스 네트워크를 연결하는 허브 | Transit Gateway |

## 2주차: 복원력 + 고성능 아키텍처

### EC2 및 컴퓨팅
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| ![EC2](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Compute/32/Arch_Amazon-EC2_32.svg) EC2 | Elastic Compute Cloud. 가상 서버 서비스 | EC2 |
| AMI | Amazon Machine Image. EC2 인스턴스 생성을 위한 템플릿 | EC2 |
| 인스턴스 유형 | EC2 인스턴스의 CPU, 메모리, 스토리지, 네트워킹 용량 조합 | EC2 |
| 인스턴스 패밀리 | 특정 워크로드에 최적화된 인스턴스 그룹 (예: C5, M5, R5) | EC2 |
| 배치 그룹 | 인스턴스의 물리적 배치를 제어하여 성능 최적화 | EC2 |
| 클러스터 배치 그룹 | 낮은 지연 시간을 위해 인스턴스를 가까이 배치 | EC2 |
| 파티션 배치 그룹 | 대규모 분산 워크로드를 위한 논리적 파티션 분리 | EC2 |
| 스프레드 배치 그룹 | 고가용성을 위해 인스턴스를 다른 하드웨어에 분산 배치 | EC2 |
| 인스턴스 스토어 | EC2 인스턴스에 물리적으로 연결된 임시 스토리지 | EC2 |
| Nitro System | AWS의 차세대 EC2 인스턴스를 위한 하드웨어 플랫폼 | EC2 |

### Auto Scaling 및 로드 밸런싱
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| ![Auto Scaling](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Compute/32/Arch_Amazon-EC2-Auto-Scaling_32.svg) Auto Scaling | 수요에 따라 EC2 인스턴스 수를 자동으로 조정 | EC2 Auto Scaling |
| Auto Scaling 그룹 | Auto Scaling으로 관리되는 EC2 인스턴스 집합 | EC2 Auto Scaling |
| 시작 템플릿 | Auto Scaling 그룹에서 인스턴스 생성 시 사용하는 설정 | EC2 Auto Scaling |
| 스케일링 정책 | Auto Scaling 그룹의 확장/축소 규칙 | EC2 Auto Scaling |
| 동적 스케일링 | 실시간 메트릭에 기반한 자동 스케일링 | EC2 Auto Scaling |
| 예측적 스케일링 | 과거 패턴을 분석하여 미래 용량을 예측하는 스케일링 | EC2 Auto Scaling |
| 대상 추적 스케일링 | 특정 메트릭 목표값을 유지하는 스케일링 정책 | EC2 Auto Scaling |
| 단계 조정 스케일링 | 임계값에 따라 단계별로 조정하는 스케일링 정책 | EC2 Auto Scaling |
| 쿨다운 기간 | 스케일링 활동 후 추가 스케일링을 방지하는 대기 시간 | EC2 Auto Scaling |
| 로드 밸런서 | 여러 컴퓨팅 리소스에 네트워크 트래픽 분산 | ELB |
| ALB | Application Load Balancer. 7계층 로드 밸런서 | ELB |
| NLB | Network Load Balancer. 4계층 로드 밸런서 | ELB |
| GLB | Gateway Load Balancer. 3계층 게이트웨이 로드 밸런서 | ELB |

### 서버리스 및 컨테이너
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 서버리스 컴퓨팅 | 서버 관리 없이 코드를 실행하는 컴퓨팅 모델 | Lambda |
| ![Lambda](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Compute/32/Arch_AWS-Lambda_32.svg) Lambda | 서버리스 컴퓨팅 서비스 | Lambda |
| 콜드 스타트 | Lambda 함수의 첫 실행 시 발생하는 지연 시간 | Lambda |
| 웜 스타트 | 이미 초기화된 Lambda 함수의 빠른 실행 | Lambda |
| Lambda Layer | Lambda 함수 간 코드 공유를 위한 패키징 메커니즘 | Lambda |

### Docker 및 컨테이너 기술
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 컨테이너 | 애플리케이션과 종속성을 패키징하는 가상화 기술 | ECS, EKS |
| Docker | 컨테이너 플랫폼 및 이미지 형식 | ECS, EKS |
| Docker 엔진 | 컨테이너를 실행하는 핵심 런타임 소프트웨어 | Docker |
| Docker 이미지 | 컨테이너 실행에 필요한 모든 것을 포함한 템플릿 | Docker |
| Docker 컨테이너 | Docker 이미지의 실행 인스턴스 | Docker |
| Dockerfile | Docker 이미지를 빌드하기 위한 명령어 스크립트 | Docker |
| Docker 레지스트리 | Docker 이미지를 저장하고 배포하는 저장소 | Docker Hub, ECR |
| Docker Hub | Docker의 공개 이미지 레지스트리 서비스 | Docker |
| 이미지 레이어 | Docker 이미지를 구성하는 읽기 전용 파일 시스템 계층 | Docker |
| 컨테이너 오케스트레이션 | 여러 컨테이너의 배포, 관리, 확장을 자동화하는 기술 | ECS, EKS |
| 멀티 스테이지 빌드 | 여러 단계로 나누어 최적화된 Docker 이미지를 생성하는 기법 | Docker |

### AWS 컨테이너 서비스
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| ![ECR](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Containers/32/Arch_Amazon-Elastic-Container-Registry_32.svg) ECR | Elastic Container Registry. AWS의 완전 관리형 컨테이너 이미지 레지스트리 | ECR |
| ![ECS](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Containers/32/Arch_Amazon-Elastic-Container-Service_32.svg) ECS | Elastic Container Service. 완전 관리형 컨테이너 오케스트레이션 | ECS |
| ![Fargate](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Containers/32/Arch_AWS-Fargate_32.svg) Fargate | 서버리스 컨테이너 실행 엔진 | ECS, EKS |
| ![EKS](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Containers/32/Arch_Amazon-Elastic-Kubernetes-Service_32.svg) EKS | Elastic Kubernetes Service. 관리형 Kubernetes 서비스 | EKS |
| Kubernetes | 컨테이너 오케스트레이션 플랫폼 | EKS |

### 스토리지
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| ![S3](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Storage/32/Arch_Amazon-Simple-Storage-Service_32.svg) S3 | Simple Storage Service. 객체 스토리지 서비스 | S3 |
| S3 스토리지 클래스 | 데이터 접근 빈도와 중요도에 따른 스토리지 옵션 | S3 |
| S3 Standard | 자주 접근하는 데이터를 위한 기본 스토리지 클래스 | S3 |
| S3 Standard-IA | 자주 접근하지 않는 데이터를 위한 스토리지 클래스 | S3 |
| S3 One Zone-IA | 단일 AZ에 저장되는 저빈도 접근 스토리지 클래스 | S3 |
| S3 Intelligent-Tiering | 접근 패턴에 따라 자동으로 스토리지 클래스를 변경 | S3 |
| S3 Glacier | 아카이브용 저비용 스토리지 클래스 | S3 |
| S3 Glacier Deep Archive | 장기 아카이브용 최저비용 스토리지 클래스 | S3 |
| S3 수명 주기 정책 | 객체의 스토리지 클래스를 자동으로 전환하는 규칙 | S3 |
| 멀티파트 업로드 | 대용량 파일을 여러 부분으로 나누어 병렬 업로드 | S3 |
| Transfer Acceleration | CloudFront 엣지 로케이션을 통한 S3 업로드 가속화 | S3 |
| ![EBS](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Storage/32/Arch_Amazon-Elastic-Block-Store_32.svg) EBS | Elastic Block Store. EC2용 블록 스토리지 | EBS |
| EBS 볼륨 유형 | 성능과 비용에 따른 EBS 스토리지 옵션 | EBS |
| gp3 | 범용 SSD 볼륨 (최신 세대) | EBS |
| io2 | 프로비저닝된 IOPS SSD 볼륨 | EBS |
| st1 | 처리량 최적화 HDD 볼륨 | EBS |
| sc1 | 콜드 HDD 볼륨 | EBS |
| IOPS | Input/Output Operations Per Second. 스토리지 성능 지표 | EBS |
| 처리량 | 단위 시간당 전송할 수 있는 데이터량 | EBS |
| ![EFS](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Storage/32/Arch_Amazon-EFS_32.svg) EFS | Elastic File System. 완전 관리형 NFS 파일 시스템 | EFS |
| ![FSx](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Storage/32/Arch_Amazon-FSx_32.svg) FSx | 고성능 파일 시스템 서비스 | FSx |
| ![Storage Gateway](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Storage/32/Arch_AWS-Storage-Gateway_32.svg) Storage Gateway | 온프레미스와 AWS 스토리지 간의 하이브리드 연결 | Storage Gateway |

### 데이터베이스
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| ![RDS](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Database/32/Arch_Amazon-RDS_32.svg) RDS | Relational Database Service. 관리형 관계형 데이터베이스 | RDS |
| Multi-AZ | 고가용성을 위한 다중 가용 영역 배포 | RDS |
| 읽기 복제본 | 읽기 성능 향상을 위한 데이터베이스 복제본 | RDS |
| Performance Insights | RDS 성능 모니터링 및 분석 도구 | RDS |
| ![DynamoDB](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Database/32/Arch_Amazon-DynamoDB_32.svg) DynamoDB | 완전 관리형 NoSQL 데이터베이스 서비스 | DynamoDB |
| 파티션 키 | DynamoDB 테이블에서 데이터 분산을 위한 기본 키 | DynamoDB |
| 정렬 키 | DynamoDB에서 파티션 내 데이터 정렬을 위한 키 | DynamoDB |
| GSI | Global Secondary Index. DynamoDB의 대체 쿼리 패턴 지원 | DynamoDB |
| LSI | Local Secondary Index. 파티션 내 대체 정렬 키 | DynamoDB |
| DynamoDB Streams | DynamoDB 테이블의 데이터 변경 사항을 캡처하는 기능 | DynamoDB |
| Global Tables | DynamoDB의 다중 리전 복제 기능 | DynamoDB |
| ![ElastiCache](aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Database/32/Arch_Amazon-ElastiCache_32.svg) ElastiCache | 인메모리 캐싱 서비스 | ElastiCache |
| Redis | 고급 데이터 구조를 지원하는 인메모리 데이터베이스 | ElastiCache |
| Memcached | 단순한 키-값 인메모리 캐시 | ElastiCache |

### 네트워킹 및 CDN
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| CloudFront | 콘텐츠 전송 네트워크(CDN) 서비스 | CloudFront |
| Route 53 | DNS 웹 서비스 | Route 53 |
| 지연 시간 기반 라우팅 | 가장 낮은 지연 시간을 제공하는 리소스로 라우팅 | Route 53 |
| 지리적 라우팅 | 사용자의 지리적 위치에 따른 라우팅 | Route 53 |
| 가중치 기반 라우팅 | 지정된 비율에 따라 트래픽을 분산하는 라우팅 | Route 53 |
| 장애 조치 라우팅 | 기본 리소스 장애 시 보조 리소스로 라우팅 | Route 53 |

## 3주차: 비용 최적화 + 종합 정리

### EC2 구매 옵션
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 온디맨드 인스턴스 | 필요할 때 인스턴스를 시작하고 사용한 시간만큼 지불 | EC2 |
| 예약 인스턴스 | 1년 또는 3년 약정으로 할인된 가격에 인스턴스 예약 | EC2 |
| 스팟 인스턴스 | AWS의 여유 컴퓨팅 용량을 경매 방식으로 이용 | EC2 |
| Savings Plans | 1년 또는 3년 약정으로 컴퓨팅 사용량에 대한 할인 제공 | EC2, Lambda, Fargate |
| 전용 호스트 | 고객 전용 물리적 EC2 서버 | EC2 |
| 전용 인스턴스 | 고객 전용 하드웨어에서 실행되는 VPC 인스턴스 | EC2 |

### 비용 관리 및 최적화
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 비용 최적화 | 불필요한 비용을 줄이면서 비즈니스 결과 개선 | AWS 비용 관리 |
| Cost Explorer | AWS 비용 및 사용량 분석 도구 | AWS 비용 관리 |
| AWS Budgets | 비용 및 사용량 예산 설정 및 추적 | AWS 비용 관리 |
| Cost and Usage Report | 상세한 비용 및 사용량 데이터 제공 | AWS 비용 관리 |
| AWS Cost Anomaly Detection | 비정상적인 비용 패턴을 자동으로 감지 | AWS 비용 관리 |
| Trusted Advisor | AWS 리소스 최적화 권장 사항 제공 | Support |
| AWS Compute Optimizer | 컴퓨팅 리소스에 대한 최적화 권장 사항 | 비용 최적화 |

### 아키텍처 설계 원칙
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| Well-Architected Framework | AWS 클라우드에서 안전하고 효율적인 시스템 설계 원칙 | - |
| 운영 우수성 | 시스템을 실행하고 모니터링하여 비즈니스 가치를 지속적으로 개선 | - |
| 보안 | 정보와 시스템을 보호하면서 비즈니스 가치 제공 | - |
| 안정성 | 장애로부터 복구하고 수요에 맞게 컴퓨팅 리소스를 동적으로 확보 | - |
| 성능 효율성 | 컴퓨팅 리소스를 효율적으로 사용하고 수요 변화에 효율성 유지 | - |
| 비용 최적화 | 불필요한 비용을 피하고 가장 낮은 가격으로 비즈니스 목표 달성 | - |
| 지속 가능성 | 클라우드 워크로드 실행 시 환경 영향 최소화 | - |

## 4주차: 집중 문제풀이 및 시험 준비

### SAA-C03 시험 도메인
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| 보안 아키텍처 설계 | AWS 리소스에 대한 보안 액세스 설계 (30%) | IAM, KMS, WAF |
| 복원력을 갖춘 아키텍처 설계 | 장애 발생 시에도 서비스를 지속할 수 있는 아키텍처 (26%) | Auto Scaling, Multi-AZ |
| 고성능 아키텍처 설계 | 워크로드 요구사항에 맞게 컴퓨팅 리소스를 효율적으로 사용 (24%) | EC2, RDS, ElastiCache |
| 비용에 최적화된 아키텍처 설계 | 불필요한 비용을 피하면서 비즈니스 요구사항 충족 (20%) | 예약 인스턴스, S3 수명주기 |

### 추가 보안 서비스
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| KMS | Key Management Service. 암호화 키 관리 서비스 | KMS |
| CloudHSM | 하드웨어 보안 모듈을 통한 키 관리 | CloudHSM |
| WAF | Web Application Firewall. 웹 애플리케이션 방화벽 | WAF |
| Shield | DDoS 공격 방어 서비스 | Shield |
| GuardDuty | 지능형 위협 탐지 서비스 | GuardDuty |
| Inspector | 애플리케이션 보안 평가 서비스 | Inspector |
| Macie | 데이터 보안 및 프라이버시 서비스 | Macie |
| Secrets Manager | 비밀 정보 관리 서비스 | Secrets Manager |
| Certificate Manager | SSL/TLS 인증서 관리 서비스 | ACM |

### 모니터링 및 로깅
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| CloudWatch | 모니터링 및 관찰 서비스 | CloudWatch |
| CloudTrail | AWS API 호출 로깅 서비스 | CloudTrail |
| Config | AWS 리소스 구성 추적 서비스 | Config |
| X-Ray | 분산 애플리케이션 추적 서비스 | X-Ray |
| Systems Manager | 운영 데이터 중앙 집중화 및 작업 자동화 | Systems Manager |

### 재해 복구 및 백업
| 용어 | 설명 | 관련 서비스 |
|------|------|------------|
| RTO | Recovery Time Objective. 목표 복구 시간 | - |
| RPO | Recovery Point Objective. 목표 복구 시점 | - |
| 백업 및 복원 | 데이터를 백업하고 필요시 복원하는 전략 | AWS Backup |
| 파일럿 라이트 | 최소한의 복제 환경을 유지하는 DR 전략 | - |
| 웜 스탠바이 | 축소된 버전의 완전 기능 환경을 유지하는 DR 전략 | - |
| 멀티 사이트 | 완전한 복제 환경을 유지하는 DR 전략 | - |
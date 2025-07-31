# 2주차 시간표: 복원력 + 고성능 아키텍처 설계

## 📅 주간 개요
- **학습 시간**: 매일 09:00 ~ 18:00 (8시간, 점심시간 1시간 포함)
- **주요 도메인**: 복원력 아키텍처 (26%) + 고성능 아키텍처 (24%) = 50%
- **실습 특징**: 성능 측정 및 부하 테스트 포함

## 📚 주간 교재 목록

### Day 1: EC2 & Auto Scaling
- [EC2 인스턴스 최적화](day1/01-ec2-instance-optimization.md)
- [EC2 스토리지 최적화](day1/02-ec2-storage-optimization.md)
- [Auto Scaling 기초](day1/03-auto-scaling-basics.md)
- [Auto Scaling 고급](day1/04-auto-scaling-advanced.md)
- [부하 테스트](day1/05-load-testing.md)
- [일일 정리](day1/06-daily-summary.md)

### Day 2: 서버리스 & 컨테이너
- [Lambda 서버리스 컴퓨팅](day2/01-lambda-serverless-computing.md)
- [Lambda 성능 최적화](day2/02-lambda-performance-optimization.md)
- [컨테이너 기초 ECS](day2/03-container-basics-ecs.md)
- [Fargate vs EC2 Launch Type](day2/04-fargate-vs-ec2-launch-type.md)
- [EKS 소개](day2/05-eks-introduction.md)
- [ECS vs EKS 상세 비교](day2/06-ecs-vs-eks-detailed-comparison.md)

### Day 3: 스토리지 성능 최적화
- [S3 성능 최적화](day3/01-s3-performance-optimization.md)
- [S3 고급 기능](day3/02-s3-advanced-features.md)
- [EBS 성능 튜닝](day3/03-ebs-performance-tuning.md)
- [EFS 및 FSx](day3/04-efs-and-fsx.md)
- [하이브리드 스토리지](day3/05-hybrid-storage.md)
- [일일 정리](day3/06-daily-summary.md)

### Day 4: 데이터베이스 성능
- [RDS 성능 최적화](day4/01-rds-performance-optimization.md)
- [RDS 고가용성](day4/02-rds-high-availability.md)
- [DynamoDB 성능 설계](day4/03-dynamodb-performance-design.md)
- [DynamoDB 고급 기능](day4/04-dynamodb-advanced-features.md)
- [ElastiCache 캐싱 전략](day4/05-elasticache-caching-strategies.md)

### Day 5: 로드 밸런서 & CDN + Week2 종합 정리
- [로드 밸런서 기초 (GLB 포함)](day5/01-load-balancer-optimization.md)
- [CloudFront 기초](day5/02-cloudfront-basics.md)
- [Week2 통합 실습](day5/03-week2-integration-lab.md)
- [Week2 복습 및 평가](day5/04-week2-review-and-exam.md)
- [일일 정리](day5/05-daily-summary.md)
- [고급 네트워킹 패턴](day5/06-advanced-networking-patterns.md)

---

## 📚 Day 1: EC2 & Auto Scaling

### 🕘 09:00 - 10:30 | EC2 인스턴스 최적화
- **강의**: 인스턴스 패밀리 및 유형 선택 (레스토랑 메뉴판)
- **실습**: 다양한 인스턴스 유형 성능 비교
- **실습**: 배치 그룹 설정 (클러스터, 파티션, 스프레드)
- **📖 교재**: [EC2 인스턴스 최적화](day1/01-ec2-instance-optimization.md)

### 🕘 10:30 - 10:45 | 휴식

### 🕘 10:45 - 12:00 | EC2 스토리지 최적화
- **강의**: EBS 볼륨 유형별 특성 (SSD vs HDD)
- **실습**: EBS 최적화 인스턴스 구성
- **실습**: 인스턴스 스토어 vs EBS 성능 테스트
- **📖 교재**: [EC2 스토리지 최적화](day1/02-ec2-storage-optimization.md)

### 🕘 12:00 - 13:00 | 점심시간

### 🕘 13:00 - 14:30 | Auto Scaling 기초
- **강의**: Auto Scaling 개념 (엘리베이터 운영 시스템)
- **실습**: Auto Scaling Group 생성 및 정책 설정
- **실습**: CloudWatch 메트릭 기반 스케일링
- **📖 교재**: [Auto Scaling 기초](day1/03-auto-scaling-basics.md)

### 🕘 14:30 - 14:45 | 휴식

### 🕘 14:45 - 16:00 | Auto Scaling 고급
- **강의**: 예측적 스케일링 vs 동적 스케일링
- **실습**: 다중 메트릭 기반 스케일링 정책
- **실습**: 스케일링 쿨다운 및 워밍업 설정
- **📖 교재**: [Auto Scaling 고급](day1/04-auto-scaling-advanced.md)

### 🕘 16:00 - 16:15 | 휴식

### 🕘 16:15 - 17:30 | 부하 테스트 실습
- **강의**: 성능 테스트 방법론
- **실습**: Apache Bench를 활용한 부하 테스트
- **실습**: Auto Scaling 동작 확인
- **📖 교재**: [부하 테스트](day1/05-load-testing.md)

### 🕘 17:30 - 18:00 | 일일 정리 & Q&A
- **퀴즈**: EC2 및 Auto Scaling 개념 확인 (15문항)
- **과제**: 트래픽 패턴별 스케일링 전략 설계
- **📖 교재**: [일일 정리](day1/06-daily-summary.md)

---

## 📚 Day 2: 서버리스 & 컨테이너

### 🕘 09:00 - 10:30 | Lambda 서버리스 컴퓨팅
- **강의**: 서버리스 개념 (택시 vs 자가용)
- **실습**: Lambda 함수 생성 및 트리거 설정
- **실습**: API Gateway + Lambda 연동
- **📖 교재**: [Lambda 서버리스 컴퓨팅](day2/01-lambda-serverless-computing.md)

### 🕘 10:30 - 10:45 | 휴식

### 🕘 10:45 - 12:00 | Lambda 성능 최적화
- **강의**: 콜드 스타트 vs 웜 스타트 (커피머신 예열)
- **실습**: 메모리 할당에 따른 성능 변화 측정
- **실습**: Lambda Layer 활용
- **📖 교재**: [Lambda 성능 최적화](day2/02-lambda-performance-optimization.md)

### 🕘 12:00 - 13:00 | 점심시간

### 🕘 13:00 - 14:30 | 컨테이너 기초 (ECS)
- **강의**: 컨테이너 개념 (배송 컨테이너)
- **실습**: Docker 이미지 생성 및 ECR 업로드
- **실습**: ECS 클러스터 및 서비스 구성
- **📖 교재**: [컨테이너 기초 ECS](day2/03-container-basics-ecs.md)

### 🕘 14:30 - 14:45 | 휴식

### 🕘 14:45 - 16:00 | Fargate vs EC2 Launch Type
- **강의**: 관리형 vs 자체 관리 컨테이너 (호텔 vs 펜션)
- **실습**: Fargate 서비스 배포
- **실습**: 비용 및 성능 비교
- **📖 교재**: [Fargate vs EC2 Launch Type](day2/04-fargate-vs-ec2-launch-type.md)

### 🕘 16:00 - 16:15 | 휴식

### 🕘 16:15 - 17:30 | EKS 소개
- **강의**: Kubernetes 기본 개념
- **실습**: EKS 클러스터 생성 (간단한 예제)
- **사례**: 언제 ECS vs EKS를 선택할까?
- **📖 교재**: [EKS 소개](day2/05-eks-introduction.md)

### 🕘 17:30 - 18:00 | ECS vs EKS 상세 비교 & 일일 정리
- **강의**: ECS와 EKS 선택 기준 및 실무 고려사항
- **퀴즈**: 서버리스 및 컨테이너 개념 확인 (15문항)
- **과제**: 마이크로서비스 아키텍처 설계
- **📖 교재**: [ECS vs EKS 상세 비교](day2/06-ecs-vs-eks-detailed-comparison.md)

---

## 📚 Day 3: 스토리지 성능 최적화

### 🕘 09:00 - 10:30 | S3 성능 최적화 (25분 강의 + 40분 실습 + 15분 실무팁)
- **강의**: S3 스토리지 클래스 선택 전략 (옷장 정리 비유)
- **삽화**: 멀티파트 vs 단일 업로드 성능 비교 차트
- **실습**: 멀티파트 업로드 구현 (Python/JavaScript)
- **실습**: Transfer Acceleration 설정 및 성능 테스트
- **실무팁**: 비용 최적화 실무 전략, 파트 크기 결정 공식
- **📖 교재**: [S3 성능 최적화](day3/01-s3-performance-optimization.md)

### 🕘 10:30 - 10:45 | 휴식

### 🕘 10:45 - 12:00 | S3 고급 기능 (30분 강의 + 25분 실습 + 20분 사례)
- **강의**: 수명 주기 정책 설계 (정보 생명주기 이론)
- **사례**: Dropbox 스토리지 혁신 사례 (페타바이트 규모 관리)
- **실습**: Intelligent Tiering 설정 및 비용 분석
- **실습**: Cross-Region Replication 구성
- **📖 교재**: [S3 고급 기능](day3/02-s3-advanced-features.md)

### 🕘 12:00 - 13:00 | 점심시간

### 🕘 13:00 - 14:30 | EBS 성능 튜닝 (25분 강의 + 40분 실습 + 25분 실무팁)
- **강의**: IOPS vs 처리량 개념 (컴퓨터 과학 이론 기반)
- **삽화**: EBS 볼륨 유형별 성능 비교표, gp2 vs gp3 성능 모델
- **사례**: Pinterest 스토리지 성능 최적화 사례
- **실습**: gp3 볼륨 성능 조정 및 마이그레이션
- **실무팁**: gp2→gp3 마이그레이션 전략, 무중단 전환 절차
- **📖 교재**: [EBS 성능 튜닝](day3/03-ebs-performance-tuning.md)

### 🕘 14:30 - 14:45 | 휴식

### 🕘 14:45 - 16:00 | EFS 및 FSx (25분 강의 + 35분 실습 + 15분 실무팁)
- **강의**: 공유 파일 시스템 이론 (분산 시스템 과제)
- **삽화**: EFS 성능 모드 및 처리량 모드 비교
- **사례**: Pixar 렌더링 시스템 혁신 (FSx for Lustre 활용)
- **실습**: EFS 성능 모드 비교 테스트
- **실습**: FSx for Lustre 구성 및 S3 통합
- **실무팁**: EFS 성능 최적화, FSx HPC 워크로드 전략
- **📖 교재**: [EFS 및 FSx](day3/04-efs-and-fsx.md)

### 🕘 16:00 - 16:15 | 휴식

### 🕘 16:15 - 17:30 | 하이브리드 스토리지 (30분 강의 + 40분 실습 + 5분 실무팁)
- **강의**: Storage Gateway 아키텍처 (하이브리드 클라우드 이론)
- **삽화**: Storage Gateway 유형별 아키텍처 비교
- **사례**: 현대자동차 글로벌 설계 협업 시스템
- **실습**: File Gateway 구성 및 성능 최적화
- **실습**: 온프레미스 연동 시나리오 테스트
- **실무팁**: 캐시 크기 산정, 단계별 마이그레이션 전략
- **📖 교재**: [하이브리드 스토리지](day3/05-hybrid-storage.md)

### 🕘 17:30 - 18:00 | 일일 정리 & Q&A
- **퀴즈**: 스토리지 성능 최적화 개념 확인 (15문항)
- **과제**: 스토리지 성능 최적화 전략 설계 (3개 시나리오)
- **Q&A**: 실무 적용 관련 질문 및 토론
- **📖 교재**: [일일 정리](day3/06-daily-summary.md)

---

## 📚 Day 4: 데이터베이스 성능

### 🕘 09:00 - 10:30 | RDS 성능 최적화
- **강의**: 관계형 DB 성능 요소 (도서관 검색 시스템)
- **실습**: RDS 인스턴스 클래스 선택 및 튜닝
- **실습**: Performance Insights 활용
- **📖 교재**: [RDS 성능 최적화](day4/01-rds-performance-optimization.md)

### 🕘 10:30 - 10:45 | 휴식

### 🕘 10:45 - 12:00 | RDS 고가용성
- **강의**: Multi-AZ vs 읽기 복제본 (백업 시스템)
- **실습**: 읽기 복제본 생성 및 부하 분산
- **실습**: 자동 장애 조치 테스트
- **📖 교재**: [RDS 고가용성](day4/02-rds-high-availability.md)

### 🕘 12:00 - 13:00 | 점심시간

### 🕘 13:00 - 14:30 | DynamoDB 성능 설계
- **강의**: NoSQL 파티션 키 설계 (우편번호 시스템)
- **실습**: DynamoDB 테이블 생성 및 GSI 설정
- **실습**: Auto Scaling 구성
- **📖 교재**: [DynamoDB 성능 설계](day4/03-dynamodb-performance-design.md)

### 🕘 14:30 - 14:45 | 휴식

### 🕘 14:45 - 16:00 | DynamoDB 고급 기능
- **강의**: DynamoDB Streams 및 Global Tables
- **실습**: DAX 캐시 구성
- **실습**: 트랜잭션 처리
- **📖 교재**: [DynamoDB 고급 기능](day4/04-dynamodb-advanced-features.md)

### 🕘 16:00 - 16:15 | 휴식

### 🕘 16:15 - 17:30 | ElastiCache 캐싱 전략
- **강의**: Redis vs Memcached (메모장 vs 화이트보드)
- **실습**: ElastiCache 클러스터 구성
- **실습**: 애플리케이션 캐싱 패턴 구현
- **📖 교재**: [ElastiCache 캐싱 전략](day4/05-elasticache-caching-strategies.md)

### 🕘 17:30 - 18:00 | 일일 정리 & Q&A
- **퀴즈**: 데이터베이스 성능 최적화 개념 확인 (15문항)
- **과제**: 통합 데이터베이스 아키텍처 설계 (전자상거래 플랫폼)
- **실습 정리**: MySQL RDS + DynamoDB + Redis 통합 테스트 결과 분석
- **비용 분석**: 실습 비용 총 $3 이내 달성 확인
- **📖 교재**: [일일 정리](day4/06-daily-summary.md)

---

## 📚 Day 5: 로드 밸런서 & CDN 기초 + Week2 종합 정리

### 🕘 09:00 - 10:30 | 로드 밸런서 기초 (GLB 포함)
- **강의**: ALB vs NLB vs GLB 차이점 (교통 정리 vs 고속도로 vs 보안검색대)
- **사례**: 넷플릭스 글로벌 스트리밍 + KB국민은행 보안 시스템
- **실습**: 경로 기반 라우팅 및 헬스 체크 설정
- **📖 교재**: [로드 밸런서 기초 (GLB 포함)](day5/01-load-balancer-optimization.md)

### 🕘 10:30 - 10:45 | 휴식

### 🕘 10:45 - 12:00 | CloudFront 기초
- **강의**: CDN 개념 (전국 편의점 체인 비유)
- **실습**: CloudFront 배포 생성 및 캐싱 설정
- **실습**: 성능 테스트 및 캐시 히트율 확인
- **📖 교재**: [CloudFront 기초](day5/02-cloudfront-basics.md)

### 🕘 12:00 - 13:00 | 점심시간

### 🕘 13:00 - 14:30 | Week2 통합 실습
- **프로젝트**: 대학교 온라인 수강신청 시스템 구축
- **실습**: EC2 + Auto Scaling + ALB + CloudFront 연동
- **실습**: 3-tier 아키텍처 구현 및 부하 테스트
- **📖 교재**: [Week2 통합 실습](day5/03-week2-integration-lab.md)

### 🕘 14:30 - 14:45 | 휴식

### 🕘 14:45 - 16:00 | Week2 복습 및 평가 (1부)
- **정리**: Week2 핵심 내용 종합 정리
- **모의고사**: SAA-C03 형식 문제 15문항
- **해설**: 문제별 상세 해설 및 학습 포인트
- **📖 교재**: [Week2 복습 및 평가](day5/04-week2-review-and-exam.md)

### 🕘 16:00 - 16:15 | 휴식

### 🕘 16:15 - 17:30 | Week2 복습 및 평가 (2부)
- **시나리오**: 실무 문제 해결 (성능 저하, 서비스 중단, 비용 급증)
- **분석**: 개인별 취약점 분석 및 보완 방법
- **토론**: 실제 기업 사례 분석 및 적용 방안
- **�  교재**: [Week2 복습 및 평가](day5/04-week2-review-and-exam.md) *(계속)*

### 🕘 17:30 - 18:00 | 일일 정리 & Week3 준비
- **퀴즈**: Day 5 이해도 점검 (15문항)
- **정리**: Week2 최종 성과 정리 및 SAA 시험 준비도 확인
- **예고**: Week3 비용 최적화 아키텍처 미리보기
- **📖 교재**: [일일 정리](day5/05-daily-summary.md)

### 🕘 추가 학습 자료 | 고급 네트워킹 패턴 (선택사항)
- **심화**: 하이브리드 로드밸런서 아키텍처 (카카오톡 사례)
- **심화**: 보안 중심 네트워킹 (신한은행 Zero Trust)
- **심화**: 글로벌 서비스 전략 (쿠팡 글로벌 확장)
- **📖 교재**: [고급 네트워킹 패턴](day5/06-advanced-networking-patterns.md)

---

## 📋 주간 학습 체크리스트

### ✅ 필수 완료 항목
- [ ] Auto Scaling Group 구성 및 테스트
- [ ] Lambda 함수 성능 최적화 실습
- [ ] 컨테이너 서비스 (ECS/Fargate) 배포
- [ ] S3 멀티파트 업로드 및 Transfer Acceleration 구성
- [ ] EBS gp3 볼륨 성능 조정 및 마이그레이션
- [ ] EFS/FSx 파일 시스템 성능 모드 비교
- [ ] Storage Gateway 하이브리드 스토리지 구성
- [ ] 데이터베이스 읽기 복제본 구성
- [ ] CloudFront 배포 설정
- [ ] 주간 과제 완료

### 📚 추가 학습 권장
- [ ] AWS Well-Architected 성능 효율성 기둥 읽기
- [ ] 실제 기업 아키텍처 사례 연구
- [ ] 성능 모니터링 대시보드 구성

### 🎯 다음 주 준비
- [ ] AWS 비용 관리 도구 살펴보기
- [ ] Reserved Instance 개념 예습
- [ ] 스토리지 클래스별 비용 비교
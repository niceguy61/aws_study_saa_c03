# CloudFront 비용 최적화

## 🎯 학습 목표
- CloudFront 요금 구조 및 Price Class 선택 전략 완전 이해
- 캐싱 정책 최적화를 통한 오리진 요청 감소 방법 습득
- 압축 및 콘텐츠 최적화를 통한 대역폭 비용 절감
- 실제 워크로드에서의 CloudFront 비용 효과 분석

## 📚 CloudFront 요금 구조 분석

### 1. CloudFront 비용 구성 요소
> **비유**: 전국 편의점 체인 - 지역별 차등 요금과 서비스 수준

```mermaid
graph TB
    A[CloudFront 비용] --> B[데이터 전송 비용]
    A --> C[HTTP/HTTPS 요청 비용]
    A --> D[추가 기능 비용]
    
    B --> B1[아웃바운드 데이터 전송]
    B --> B2[오리진으로의 데이터 전송]
    
    C --> C1[HTTP 요청]
    C --> C2[HTTPS 요청]
    
    D --> D1[전용 IP SSL]
    D --> D2[실시간 로그]
    D --> D3[Lambda@Edge]
    D --> D4[CloudFront Functions]
```

### 2. Price Class별 요금 구조

#### Price Class All (전 세계)
```
포함 지역: 모든 CloudFront 엣지 로케이션
- 북미, 유럽
- 아시아, 호주, 뉴질랜드
- 남미
- 아프리카, 중동, 인도

데이터 전송 비용 (첫 10TB):
- 북미, 유럽: $0.085/GB
- 아시아: $0.140/GB
- 남미: $0.250/GB
- 아프리카, 중동, 인도: $0.170/GB

HTTP/HTTPS 요청:
- HTTP: $0.0075/10,000 요청
- HTTPS: $0.0100/10,000 요청
```

#### Price Class 200 (북미, 유럽, 아시아, 중동, 아프리카)
```
제외 지역: 남미, 호주, 뉴질랜드

데이터 전송 비용 (첫 10TB):
- 북미, 유럽: $0.085/GB
- 아시아: $0.140/GB
- 아프리카, 중동, 인도: $0.170/GB

비용 절감: 남미 지역 제외로 약 10-15% 절약
```

#### Price Class 100 (북미, 유럽만)
```
포함 지역: 북미, 유럽만

데이터 전송 비용 (첫 10TB):
- 북미, 유럽: $0.085/GB

비용 절감: 가장 저렴한 옵션, 최대 30% 절약
사용 사례: 주요 사용자가 북미/유럽에 집중된 경우
```

### 3. 캐시 히트율과 비용 관계

```mermaid
graph LR
    A[캐시 히트율] --> B[오리진 요청 감소]
    B --> C[데이터 전송 비용 절감]
    B --> D[오리진 서버 부하 감소]
    
    E[캐시 미스] --> F[오리진 요청 증가]
    F --> G[데이터 전송 비용 증가]
    F --> H[응답 시간 증가]
    
    style A fill:#e1f5fe
    style E fill:#ffebee
```

## 🏗️ 실습: CloudFront 비용 최적화

### 실습 1: CloudFront 배포 생성 및 Price Class 설정

#### AWS 콘솔에서 CloudFront 배포 생성 시연
**강사 시연 내용:**

1. **CloudFront 배포 생성**
   - CloudFront 콘솔 → Create Distribution
   - Origin Domain: S3 버킷 또는 ALB 선택
   - Origin Path: 필요시 경로 지정

2. **Price Class 설정**
   - Distribution Settings → Price Class 선택
   - 사용자 지역 분포에 따른 최적 클래스 선택
   - 비용 vs 성능 트레이드오프 설명

3. **캐싱 동작 설정**
   - Default Cache Behavior 구성
   - TTL 설정 (Default, Maximum, Minimum)
   - 캐시 키 정책 설정

```mermaid
graph TB
    subgraph "Price Class 선택 기준"
        A[사용자 지역 분석] --> B{주요 사용자 위치}
        B -->|북미/유럽 90%+| C[Price Class 100]
        B -->|아시아 포함 필요| D[Price Class 200]
        B -->|전 세계 고른 분포| E[Price Class All]
    end
    
    C --> F[최대 30% 비용 절감]
    D --> G[10-15% 비용 절감]
    E --> H[최고 성능, 최고 비용]
```

### 실습 2: 캐싱 정책 최적화

#### 캐시 히트율 향상을 위한 설정 시연
**강사 시연 내용:**

1. **캐시 키 정책 최적화**
   - CloudFront 콘솔 → Policies → Cache key policies
   - 불필요한 헤더, 쿼리 스트링 제외
   - 캐시 키 단순화로 히트율 향상

2. **TTL 설정 최적화**
   - 정적 콘텐츠: 긴 TTL (1년)
   - 동적 콘텐츠: 짧은 TTL (1시간)
   - API 응답: 적절한 TTL 설정

3. **압축 설정**
   - Compress objects automatically 활성화
   - gzip, brotli 압축으로 전송량 50-80% 감소
   - 압축 가능한 콘텐츠 유형 확인

```mermaid
graph TB
    A[캐싱 최적화 전략] --> B[정적 콘텐츠]
    A --> C[동적 콘텐츠]
    A --> D[API 응답]
    
    B --> B1[TTL: 1년]
    B --> B2[캐시 키: 단순화]
    B --> B3[압축: 활성화]
    
    C --> C1[TTL: 1시간]
    C --> C2[조건부 캐싱]
    C --> C3[개인화 제외]
    
    D --> D1[TTL: 5분]
    D --> D2[에러 캐싱]
    D --> D3[헤더 기반 캐싱]
```

### 실습 3: CloudWatch를 통한 성능 및 비용 모니터링

#### CloudFront 메트릭 분석 시연
**강사 시연 내용:**

1. **CloudFront 메트릭 확인**
   - CloudWatch → Metrics → CloudFront
   - CacheHitRate: 캐시 히트율 모니터링
   - OriginLatency: 오리진 응답 시간
   - Requests: 총 요청 수

2. **비용 영향 분석**
   - 캐시 히트율 vs 오리진 요청 수 상관관계
   - 데이터 전송량 vs 비용 추이
   - 지역별 트래픽 분포 분석

3. **알림 설정**
   - 캐시 히트율 80% 미만 시 알림
   - 비정상적 트래픽 증가 알림
   - 오리진 에러율 증가 알림

## 📊 CloudFront 비용 최적화 전략

### 1. 콘텐츠 유형별 최적화 전략

#### 정적 콘텐츠 최적화
**강사 설명 포인트:**
- **이미지 최적화**: WebP, AVIF 포맷 사용으로 30-50% 용량 감소
- **CSS/JS 최소화**: 압축 및 번들링으로 전송량 감소
- **폰트 최적화**: WOFF2 포맷 사용, 서브셋 폰트 적용
- **긴 TTL 설정**: 1년 TTL로 캐시 히트율 극대화

#### 동적 콘텐츠 최적화
**강사 설명 포인트:**
- **API 응답 캐싱**: 변경 빈도가 낮은 API 응답 캐싱
- **개인화 분리**: 개인화 요소와 공통 요소 분리
- **조건부 요청**: ETag, Last-Modified 헤더 활용
- **에러 페이지 캐싱**: 4xx, 5xx 에러 페이지 캐싱

### 2. 오리진 최적화

#### S3 오리진 최적화
```mermaid
graph TB
    A[S3 오리진 최적화] --> B[Transfer Acceleration]
    A --> C[멀티파트 업로드]
    A --> D[압축 저장]
    A --> E[적절한 스토리지 클래스]
    
    B --> B1[업로드 속도 향상]
    C --> C1[대용량 파일 효율적 업로드]
    D --> D1[저장 공간 및 전송량 절약]
    E --> E1[자주 액세스하지 않는 파일은 IA 클래스]
```

#### ALB/ELB 오리진 최적화
**강사 설명 포인트:**
- **Keep-Alive 연결**: 오리진과의 연결 재사용
- **압축 활성화**: 오리진에서 gzip 압축 활성화
- **적절한 인스턴스 크기**: 오리진 서버 성능 최적화
- **헬스 체크 최적화**: 불필요한 헬스 체크 요청 최소화

### 3. 고급 최적화 기법

#### Lambda@Edge 활용
**강사 설명 포인트:**
- **동적 콘텐츠 생성**: 엣지에서 간단한 콘텐츠 생성
- **A/B 테스트**: 엣지에서 트래픽 분할
- **보안 헤더 추가**: 엣지에서 보안 헤더 자동 추가
- **리다이렉션**: 엣지에서 URL 리다이렉션 처리

#### CloudFront Functions 활용
**강사 설명 포인트:**
- **URL 재작성**: 간단한 URL 변환
- **헤더 조작**: 요청/응답 헤더 수정
- **캐시 키 정규화**: 일관된 캐시 키 생성
- **봇 차단**: 간단한 봇 트래픽 필터링

## 🎯 시험 대비 핵심 포인트

### 자주 출제되는 시나리오
1. **비용 최적화**: "CloudFront 비용을 줄이는 가장 효과적인 방법"
2. **Price Class 선택**: "주요 사용자가 북미/유럽에 있는 경우"
3. **캐시 최적화**: "캐시 히트율을 높이는 방법"
4. **오리진 비용**: "오리진으로의 데이터 전송 비용 절감"

### 핵심 암기 사항 (시험 출제 빈도 높음)
```
CloudFront 요금 구조:
- 데이터 전송: 지역별 차등 요금
- HTTP 요청: $0.0075/10,000 요청
- HTTPS 요청: $0.0100/10,000 요청

Price Class:
- Class 100: 북미, 유럽만 (가장 저렴)
- Class 200: 남미 제외 (중간 가격)
- Class All: 전 세계 (가장 비쌈)

캐시 최적화:
- 정적 콘텐츠: 긴 TTL (1년)
- 동적 콘텐츠: 짧은 TTL (1시간)
- 압축: 50-80% 전송량 감소
- 캐시 히트율 90% 이상 목표
```

### 함정 문제 주의사항 (AWS 문서 기반)
- **오리진 요청**: 캐시 미스 시 오리진으로의 데이터 전송 비용 발생
- **SSL 인증서**: AWS Certificate Manager 인증서는 무료, 타사 인증서는 유료
- **실시간 로그**: 추가 비용 발생 ($0.01/1백만 로그 라인)
- **Lambda@Edge**: 실행 시간과 메모리 사용량에 따른 별도 과금

## 💡 실무 팁 (AWS 모범 사례 기반)

### CloudFront 비용 최적화 체크리스트
1. **Price Class 최적화**
   - 사용자 지역 분포 분석 후 적절한 클래스 선택
   - 불필요한 지역 제외로 10-30% 비용 절감

2. **캐싱 전략 최적화**
   - 콘텐츠 유형별 차등 TTL 설정
   - 캐시 키 단순화로 히트율 향상
   - 압축 활성화로 전송량 감소

3. **오리진 최적화**
   - 오리진 서버 성능 최적화
   - Keep-Alive 연결 활용
   - 적절한 헬스 체크 간격 설정

### 일반적인 실수와 해결방안
1. **실수**: 모든 요청을 오리진으로 전달
   **해결**: 적절한 캐싱 정책 설정

2. **실수**: 불필요하게 Price Class All 사용
   **해결**: 사용자 분포 분석 후 적절한 클래스 선택

3. **실수**: 동적 콘텐츠도 긴 TTL 설정
   **해결**: 콘텐츠 특성에 맞는 TTL 설정

### 성능 모니터링 지표
1. **캐시 히트율**: 90% 이상 목표
2. **오리진 지연시간**: 100ms 이하 목표
3. **에러율**: 1% 이하 유지
4. **비용 효율성**: 월별 비용 추이 모니터링

---

## 📝 퀴즈

### 문제 1
주요 사용자가 북미와 유럽에 집중된 웹사이트의 CloudFront 비용을 최적화하려면?

A) Price Class All 사용
B) Price Class 200 사용
C) Price Class 100 사용
D) CloudFront 사용하지 않음

**정답: C) Price Class 100 사용**
**해설**: 북미와 유럽 사용자가 대부분이라면 Price Class 100을 사용하여 최대 30% 비용을 절감할 수 있습니다.

### 문제 2
CloudFront에서 캐시 히트율을 높이는 가장 효과적인 방법은?

A) TTL을 짧게 설정
B) 캐시 키를 복잡하게 설정
C) 불필요한 헤더와 쿼리 스트링 제외
D) 압축 비활성화

**정답: C) 불필요한 헤더와 쿼리 스트링 제외**
**해설**: 캐시 키를 단순화하면 동일한 콘텐츠에 대한 캐시 히트율이 향상됩니다.

### 문제 3
CloudFront에서 압축을 활성화했을 때 예상되는 효과는?

A) 캐시 히트율 감소
B) 오리진 부하 증가
C) 데이터 전송량 50-80% 감소
D) 응답 시간 증가

**정답: C) 데이터 전송량 50-80% 감소**
**해설**: gzip, brotli 압축을 통해 텍스트 기반 콘텐츠의 전송량을 크게 줄일 수 있습니다.

---

## 🔗 AWS 공식 문서 참고 자료

### CloudFront 요금 및 최적화
- [CloudFront 요금](https://aws.amazon.com/cloudfront/pricing/)
- [CloudFront 비용 최적화](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ConfiguringCaching.html)
- [Price Class 선택 가이드](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PriceClass.html)

### 캐싱 및 성능 최적화
- [캐싱 정책](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html)
- [TTL 설정](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
- [압축 설정](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ServingCompressedFiles.html)
- [캐시 동작 설정](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-values-specify.html#DownloadDistValuesCacheBehavior)

### 고급 기능
- [Lambda@Edge](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-at-the-edge.html)
- [CloudFront Functions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-functions.html)
- [실시간 로그](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/real-time-logs.html)
- [보안 헤더](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/adding-response-headers.html)

### 모니터링 및 분석
- [CloudFront 메트릭](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/monitoring-using-cloudwatch.html)
- [액세스 로그](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/AccessLogs.html)
- [캐시 통계](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-statistics.html)

### 오리진 최적화
- [S3 오리진 최적화](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [커스텀 오리진 최적화](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html#concept_CustomOrigin)
- [오리진 요청 정책](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-origin-requests.html)
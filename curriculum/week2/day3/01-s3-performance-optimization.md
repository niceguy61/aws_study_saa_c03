# ![S3](../../../aws-asset-icon/Architecture-Service-Icons_02072025/Arch_Storage/32/Arch_Amazon-Simple-Storage-Service_32.svg) Day 2-3-1: S3 성능 최적화

## 📚 학습 목표
- S3 스토리지 클래스의 특성과 적합한 사용 사례 이해
- S3 성능 최적화 기법 및 모범 사례 습득
- 멀티파트 업로드 구현 방법 학습
- Transfer Acceleration 설정 및 활용 방법 습득
- **SAA-C03 시험 관련**: 고성능 아키텍처 설계 도메인 (24%) 핵심 개념

---

## 👕 S3 스토리지 클래스 (옷장 정리) (25분)

![S3 Storage Classes](../images/s3-storage-classes.svg)

### 스토리지 클래스 개념 이해

#### 옷장 정리 비유
```
옷장 정리 전략:
👔 자주 입는 옷: 가장 접근하기 쉬운 위치
   - 빠른 접근성
   - 높은 가용성
   - 비용 고려 낮음

👕 가끔 입는 옷: 중간 선반
   - 적당한 접근성
   - 적당한 가용성
   - 비용 절감 시작

🧥 계절 옷: 수납함/진공팩
   - 접근성 낮음
   - 보관 중심
   - 비용 절감 중요

👗 오래된 옷/기념품: 다락방/지하창고
   - 매우 드문 접근
   - 장기 보관
   - 최대 비용 절감
```

#### S3 스토리지 클래스 비교
```
S3 Standard:
📊 가용성: 99.99%
⏱️ 지연 시간: 밀리초
💰 비용: 기본 ($$)
🔄 최소 저장 기간: 없음
📦 최소 객체 크기: 없음
📝 특징: 자주 접근하는 데이터

S3 Intelligent-Tiering:
📊 가용성: 99.9%
⏱️ 지연 시간: 밀리초
💰 비용: 접근 패턴에 따라 자동 조정 ($$)
🔄 최소 저장 기간: 30일
📦 최소 객체 크기: 없음
📝 특징: 접근 패턴이 변하는 데이터

S3 Standard-IA (Infrequent Access):
📊 가용성: 99.9%
⏱️ 지연 시간: 밀리초
💰 비용: 저장 비용 낮음, 검색 비용 높음 ($)
🔄 최소 저장 기간: 30일
📦 최소 객체 크기: 128KB
📝 특징: 자주 접근하지 않지만 필요시 빠른 접근 필요

S3 One Zone-IA:
📊 가용성: 99.5% (단일 AZ)
⏱️ 지연 시간: 밀리초
💰 비용: Standard-IA보다 20% 저렴 ($)
🔄 최소 저장 기간: 30일
📦 최소 객체 크기: 128KB
📝 특징: 재생성 가능한 데이터, 비용 절감 중요

S3 Glacier Instant Retrieval:
📊 가용성: 99.9%
⏱️ 지연 시간: 밀리초
💰 비용: 저장 비용 매우 낮음, 검색 비용 높음 ($)
🔄 최소 저장 기간: 90일
📦 최소 객체 크기: 128KB
📝 특징: 분기에 한 번 정도 접근하는 아카이브 데이터

S3 Glacier Flexible Retrieval:
📊 가용성: 99.99%
⏱️ 지연 시간: 분~시간 (검색 옵션에 따라)
💰 비용: 매우 저렴 ($)
🔄 최소 저장 기간: 90일
📦 최소 객체 크기: 40KB
📝 특징: 백업 및 아카이브, 검색 시간 유연성

S3 Glacier Deep Archive:
📊 가용성: 99.99%
⏱️ 지연 시간: 12시간
💰 비용: 가장 저렴 ($)
🔄 최소 저장 기간: 180일
📦 최소 객체 크기: 40KB
📝 특징: 장기 보관, 연 1-2회 접근
```

### 워크로드별 최적 스토리지 클래스

#### 데이터 수명주기별 선택
```
1. 활성 데이터 (자주 접근):
   - S3 Standard
   - 예: 웹 콘텐츠, 모바일/게임 앱, 빅데이터 분석

2. 비활성 데이터 (가끔 접근):
   - S3 Standard-IA
   - S3 Intelligent-Tiering
   - 예: 백업, 오래된 문서, 이전 프로젝트 파일

3. 아카이브 데이터 (드물게 접근):
   - S3 Glacier Instant Retrieval
   - S3 Glacier Flexible Retrieval
   - 예: 규정 준수 데이터, 의료 기록, 과거 미디어

4. 장기 보존 데이터 (거의 접근 안 함):
   - S3 Glacier Deep Archive
   - 예: 법적 보관 데이터, 디지털 보존 자료
```

#### 산업별 사용 사례
```
미디어 산업:
- 원본 콘텐츠: S3 Standard
- 이전 시즌 콘텐츠: S3 Standard-IA
- 아카이브 자료: S3 Glacier Flexible Retrieval
- 역사적 콘텐츠: S3 Glacier Deep Archive

의료 산업:
- 현재 환자 기록: S3 Standard
- 최근 6개월 기록: S3 Standard-IA
- 1-7년 기록: S3 Glacier Instant Retrieval
- 7년 이상 기록: S3 Glacier Deep Archive

금융 산업:
- 현재 거래 데이터: S3 Standard
- 최근 분기 데이터: S3 Standard-IA
- 1-7년 데이터: S3 Glacier Flexible Retrieval
- 규제 보관 데이터: S3 Glacier Deep Archive
```

### 💼 실무 팁: S3 스토리지 클래스 선택

#### 비용 최적화 실무 전략
```
🔍 접근 패턴 분석 방법:
1. CloudTrail 로그 분석으로 실제 접근 빈도 확인
2. S3 Storage Class Analysis 활용 (30일간 분석)
3. S3 Intelligent-Tiering 먼저 적용 후 패턴 파악

💰 비용 계산 실무 공식:
- Standard-IA 전환 기준: 30일 이상 + 월 1회 미만 접근
- Glacier 전환 기준: 90일 이상 + 분기 1회 미만 접근
- 128KB 미만 파일은 Standard 유지 (전환 비용 > 절약 비용)

⚡ 성능 vs 비용 트레이드오프:
- 즉시 접근 필요: Standard/Standard-IA/Intelligent-Tiering
- 몇 분 대기 가능: Glacier Flexible (Expedited 검색 옵션)
- 12시간 대기 가능: Deep Archive (최대 비용 절감)

🎯 실무 적용 시나리오:
- 웹사이트 이미지: Standard (30일) → Intelligent-Tiering
- 로그 파일: Standard (7일) → Standard-IA (90일) → Glacier
- 백업 파일: Standard-IA (즉시 복구) 또는 Glacier (비용 우선)
- 규정 준수: Glacier → Deep Archive (7년 보관 후 삭제)
```

---

## 🚀 S3 성능 최적화 기법 (30분)

### S3 성능 특성 이해

#### S3 성능 기준
```
기본 성능:
- 요청 처리량: 초당 수천 개 요청
- 첫 바이트 지연 시간: 100-200ms
- 다운로드 처리량: 버킷당 최대 25~50Gbps
- 업로드 처리량: 버킷당 최대 25~50Gbps

성능 제한 요소:
- 접두사당 초당 요청 수 (3,500 PUT/COPY/POST/DELETE, 5,500 GET/HEAD)
- 단일 연결 처리량
- 객체 크기 및 동시 연결 수
- 요청 패턴 (순차 vs 무작위)
```

#### 접두사와 병렬화
```
S3 접두사 개념:
- 버킷 내 객체 경로의 일부
- 예: s3://bucket-name/prefix1/prefix2/object.jpg
  여기서 'prefix1/prefix2/'가 접두사

접두사별 성능 특성:
- 각 접두사는 초당 3,500 PUT/COPY/POST/DELETE 요청 처리 가능
- 각 접두사는 초당 5,500 GET/HEAD 요청 처리 가능
- 접두사 수에 비례하여 성능 확장
- 무제한 접두사 생성 가능
```

### 업로드 성능 최적화

#### 멀티파트 업로드

![S3 Multipart vs Single Upload](../images/s3-multipart-vs-single-upload.svg)

```
멀티파트 업로드 개념:
- 대용량 객체를 여러 부분으로 나누어 병렬 업로드
- 각 부분은 독립적으로 업로드
- 모든 부분이 업로드되면 S3가 하나의 객체로 조합

장점:
✅ 처리량 향상 (병렬 업로드)
✅ 네트워크 문제 시 부분만 재시도
✅ 업로드 일시 중지/재개 가능
✅ 업로드 시작 전 전체 데이터 크기 모름

권장 사용 시나리오:
- 100MB 이상 객체 (필수)
- 불안정한 네트워크 환경
- 대역폭 최대 활용 필요
```

#### 멀티파트 업로드 구현
```
멀티파트 업로드 단계:
1. 멀티파트 업로드 시작 (Initiate)
2. 파트 업로드 (Upload Parts)
3. 업로드 완료 (Complete)

최적 파트 크기:
- 최소: 5MB (마지막 파트 제외)
- 최대: 5GB
- 권장: 25-100MB (네트워크 상태에 따라)
- 최대 파트 수: 10,000개

병렬화 전략:
- 파트 수 = 객체 크기 / 파트 크기
- 동시 업로드 스레드 = min(파트 수, 최대 스레드 수)
- 최대 스레드 수는 가용 리소스에 따라 조정
```

### 다운로드 성능 최적화

#### 바이트 범위 가져오기
```
바이트 범위 가져오기 개념:
- 객체의 특정 바이트 범위만 요청
- HTTP Range 헤더 사용
- 병렬로 여러 범위 요청 가능

장점:
✅ 대용량 객체의 일부만 필요할 때 효율적
✅ 병렬 다운로드로 처리량 향상
✅ 네트워크 장애 시 특정 범위만 재시도

구현 방법:
- Range 헤더: bytes=start-end
- 예: Range: bytes=0-1048575 (첫 1MB)
- 여러 스레드로 각각 다른 범위 요청
```

#### S3 Select
```
S3 Select 개념:
- 서버 측에서 객체 내용 필터링
- SQL 유사 쿼리로 필요한 데이터만 추출
- CSV, JSON, Parquet 형식 지원

장점:
✅ 네트워크 전송량 감소 (최대 80%)
✅ 애플리케이션 처리 부하 감소
✅ 쿼리 성능 향상 (최대 400%)

사용 사례:
- 로그 파일에서 특정 이벤트 추출
- CSV 데이터에서 특정 열만 가져오기
- JSON 데이터에서 특정 속성만 필터링
```

---

## 🌐 멀티파트 업로드 구현 실습 (40분)

### AWS SDK를 활용한 멀티파트 업로드

#### Python 구현 예제
```python
import boto3
import os
from concurrent.futures import ThreadPoolExecutor

def upload_file_with_multipart(file_path, bucket, key, part_size=10*1024*1024, max_workers=10):
    """
    멀티파트 업로드로 파일을 S3에 업로드
    
    :param file_path: 업로드할 로컬 파일 경로
    :param bucket: 대상 S3 버킷 이름
    :param key: 대상 S3 객체 키
    :param part_size: 각 파트 크기 (바이트)
    :param max_workers: 최대 동시 업로드 스레드 수
    """
    s3_client = boto3.client('s3')
    file_size = os.path.getsize(file_path)
    
    # 1. 멀티파트 업로드 시작
    mpu = s3_client.create_multipart_upload(Bucket=bucket, Key=key)
    upload_id = mpu['UploadId']
    
    try:
        # 파트 계산
        part_count = file_size // part_size
        if file_size % part_size > 0:
            part_count += 1
        
        print(f"파일 크기: {file_size} 바이트, 파트 크기: {part_size} 바이트, 총 파트 수: {part_count}")
        
        # 2. 파트 업로드 함수
        def upload_part(part_number):
            offset = (part_number - 1) * part_size
            bytes_to_read = min(part_size, file_size - offset)
            
            with open(file_path, 'rb') as f:
                f.seek(offset)
                part_data = f.read(bytes_to_read)
            
            response = s3_client.upload_part(
                Bucket=bucket,
                Key=key,
                UploadId=upload_id,
                PartNumber=part_number,
                Body=part_data
            )
            
            print(f"파트 {part_number}/{part_count} 업로드 완료")
            return {'PartNumber': part_number, 'ETag': response['ETag']}
        
        # 병렬로 파트 업로드
        parts = []
        with ThreadPoolExecutor(max_workers=max_workers) as executor:
            futures = [executor.submit(upload_part, i) for i in range(1, part_count + 1)]
            for future in futures:
                parts.append(future.result())
        
        # 파트 번호 기준으로 정렬
        parts.sort(key=lambda x: x['PartNumber'])
        
        # 3. 멀티파트 업로드 완료
        s3_client.complete_multipart_upload(
            Bucket=bucket,
            Key=key,
            UploadId=upload_id,
            MultipartUpload={'Parts': parts}
        )
        
        print(f"파일 '{file_path}'를 '{bucket}/{key}'로 멀티파트 업로드 완료")
        
    except Exception as e:
        # 오류 발생 시 멀티파트 업로드 중단
        s3_client.abort_multipart_upload(
            Bucket=bucket,
            Key=key,
            UploadId=upload_id
        )
        print(f"멀티파트 업로드 실패: {str(e)}")
        raise

# 사용 예
if __name__ == "__main__":
    upload_file_with_multipart(
        file_path="large_file.mp4",
        bucket="my-bucket",
        key="videos/large_file.mp4",
        part_size=25*1024*1024,  # 25MB
        max_workers=5
    )
```

#### JavaScript 구현 예제
```javascript
const AWS = require('aws-sdk');
const fs = require('fs');
const path = require('path');

async function uploadFileWithMultipart(filePath, bucket, key, partSize = 10 * 1024 * 1024, maxWorkers = 10) {
  const s3 = new AWS.S3();
  const fileSize = fs.statSync(filePath).size;
  
  // 1. 멀티파트 업로드 시작
  const multipartUpload = await s3.createMultipartUpload({
    Bucket: bucket,
    Key: key
  }).promise();
  
  const uploadId = multipartUpload.UploadId;
  
  try {
    // 파트 계산
    const partCount = Math.ceil(fileSize / partSize);
    console.log(`파일 크기: ${fileSize} 바이트, 파트 크기: ${partSize} 바이트, 총 파트 수: ${partCount}`);
    
    // 2. 파트 업로드 함수
    async function uploadPart(partNumber) {
      const start = (partNumber - 1) * partSize;
      const end = Math.min(start + partSize, fileSize);
      const bytesToRead = end - start;
      
      return new Promise((resolve, reject) => {
        const fileStream = fs.createReadStream(filePath, { start, end: end - 1 });
        
        s3.uploadPart({
          Bucket: bucket,
          Key: key,
          UploadId: uploadId,
          PartNumber: partNumber,
          Body: fileStream,
          ContentLength: bytesToRead
        }, (err, data) => {
          if (err) {
            reject(err);
            return;
          }
          
          console.log(`파트 ${partNumber}/${partCount} 업로드 완료`);
          resolve({ PartNumber: partNumber, ETag: data.ETag });
        });
      });
    }
    
    // 병렬로 파트 업로드
    const partPromises = [];
    let activeTasks = 0;
    let nextPart = 1;
    
    async function processParts() {
      while (nextPart <= partCount && activeTasks < maxWorkers) {
        const partNumber = nextPart++;
        activeTasks++;
        
        partPromises.push(
          uploadPart(partNumber).finally(() => {
            activeTasks--;
            processParts();
          })
        );
      }
    }
    
    await processParts();
    const parts = await Promise.all(partPromises);
    
    // 파트 번호 기준으로 정렬
    parts.sort((a, b) => a.PartNumber - b.PartNumber);
    
    // 3. 멀티파트 업로드 완료
    await s3.completeMultipartUpload({
      Bucket: bucket,
      Key: key,
      UploadId: uploadId,
      MultipartUpload: { Parts: parts }
    }).promise();
    
    console.log(`파일 '${filePath}'를 '${bucket}/${key}'로 멀티파트 업로드 완료`);
    
  } catch (err) {
    // 오류 발생 시 멀티파트 업로드 중단
    await s3.abortMultipartUpload({
      Bucket: bucket,
      Key: key,
      UploadId: uploadId
    }).promise();
    
    console.error(`멀티파트 업로드 실패: ${err.message}`);
    throw err;
  }
}

// 사용 예
uploadFileWithMultipart(
  'large_file.mp4',
  'my-bucket',
  'videos/large_file.mp4',
  25 * 1024 * 1024,  // 25MB
  5
);
```

### 멀티파트 업로드 성능 테스트

#### 테스트 시나리오 설정
```
테스트 환경:
- 파일 크기: 1GB
- 네트워크 대역폭: 100Mbps
- 테스트 위치: 서울 리전

테스트 구성:
1. 단일 업로드 (비교 기준)
2. 멀티파트 업로드 (10MB 파트)
3. 멀티파트 업로드 (25MB 파트)
4. 멀티파트 업로드 (50MB 파트)

측정 지표:
- 총 업로드 시간
- 평균 처리량 (MB/s)
- CPU 사용률
- 메모리 사용량
```

#### 결과 분석 및 최적화
```
테스트 결과:
1. 단일 업로드:
   - 시간: 85초
   - 처리량: 12MB/s
   - CPU: 15%
   - 메모리: 120MB

2. 멀티파트 (10MB 파트, 5 스레드):
   - 시간: 42초
   - 처리량: 24MB/s
   - CPU: 35%
   - 메모리: 180MB

3. 멀티파트 (25MB 파트, 5 스레드):
   - 시간: 35초
   - 처리량: 29MB/s
   - CPU: 40%
   - 메모리: 220MB

4. 멀티파트 (50MB 파트, 5 스레드):
   - 시간: 38초
   - 처리량: 27MB/s
   - CPU: 38%
   - 메모리: 350MB

최적 구성:
- 파트 크기: 25MB
- 동시 스레드: 5-10개
- 예상 개선: 단일 업로드 대비 2.5배 성능 향상
```

### 💼 실무 팁: 멀티파트 업로드 최적화

#### 프로덕션 환경 구성 가이드
```
🔧 파트 크기 결정 공식:
- 안정한 네트워크: 100MB (재시도 비용 < 성능 이득)
- 불안정한 네트워크: 25MB (재시도 시간 최소화)
- 모바일/저대역폭: 10MB (연결 끊김 대응)

⚡ 동시 스레드 최적화:
- CPU 코어 수 × 2 (I/O 대기 시간 활용)
- 네트워크 대역폭 고려: 100Mbps당 2-3 스레드
- 메모리 제한: 파트 크기 × 스레드 수 < 가용 메모리 50%

🛠️ 오류 처리 실무 패턴:
- 지수 백오프: 재시도 간격을 2배씩 증가
- 부분 재시도: 실패한 파트만 재업로드
- 체크섬 검증: 업로드 완료 후 ETag 비교
- 타임아웃 설정: 파트당 최대 5분 (대용량 파일)

📊 모니터링 지표:
- 업로드 성공률: 95% 이상 유지
- 평균 파트 업로드 시간: 네트워크 대역폭 기준 계산
- 재시도율: 5% 미만 유지 (네트워크 품질 지표)
- 메모리 사용량: 시스템 메모리의 70% 미만

🎯 실무 적용 사례:
- 백업 시스템: 100MB 파트, 야간 시간대 대역폭 최대 활용
- 사용자 업로드: 25MB 파트, 진행률 표시로 UX 개선
- 배치 처리: 50MB 파트, 처리량 최적화 우선
- 모바일 앱: 10MB 파트, 네트워크 변경 대응
```

---

## 🚄 Transfer Acceleration 설정 (25분)

![S3 Transfer Acceleration](../images/s3-transfer-acceleration.svg)

### Transfer Acceleration 개념

#### 작동 원리
```
S3 Transfer Acceleration 정의:
- S3 버킷에 대한 빠른 전송을 위한 기능
- CloudFront의 엣지 로케이션 네트워크 활용
- 전 세계 어디서나 빠른 업로드/다운로드 제공

작동 방식:
1. 사용자가 가장 가까운 엣지 로케이션으로 데이터 전송
2. 엣지 로케이션에서 AWS 백본 네트워크를 통해 S3 버킷으로 전송
3. 최적화된 네트워크 경로와 프로토콜 사용
4. 특별한 엔드포인트 사용: bucketname.s3-accelerate.amazonaws.com
```

#### 사용 시나리오
```
적합한 사용 사례:
✅ 전 세계 사용자가 동일한 버킷에 업로드
✅ S3 버킷이 있는 리전에서 멀리 떨어진 위치
✅ 가용 대역폭을 충분히 활용하지 못하는 경우
✅ 대용량 파일 정기 업로드

부적합한 사용 사례:
❌ 동일 리전 내 전송 (개선 효과 미미)
❌ 네트워크 대역폭이 제한적인 환경
❌ 버킷 이름에 점(.)이 포함된 경우
❌ 규정 준수로 특정 경로 필요한 경우
```

### Transfer Acceleration 설정 및 테스트

#### 버킷 설정
```
콘솔에서 설정:
1. S3 콘솔 → 버킷 선택 → 속성
2. Transfer Acceleration 섹션 → 편집
3. "활성화" 선택
4. "저장" 클릭
5. 새 엔드포인트 확인: 
   bucketname.s3-accelerate.amazonaws.com

AWS CLI로 설정:
aws s3api put-bucket-accelerate-configuration \
  --bucket my-bucket \
  --accelerate-configuration Status=Enabled
```

#### SDK 통합
```python
# Python (boto3)
import boto3

# Transfer Acceleration 사용 클라이언트 생성
s3_accelerated = boto3.client('s3',
    config=boto3.session.Config(
        s3={'use_accelerate_endpoint': True}
    )
)

# 업로드 (자동으로 가속화된 엔드포인트 사용)
s3_accelerated.upload_file(
    'large_file.mp4',
    'my-bucket',
    'videos/large_file.mp4'
)
```

```javascript
// JavaScript (AWS SDK)
const AWS = require('aws-sdk');

// Transfer Acceleration 사용 클라이언트 생성
const s3Accelerated = new AWS.S3({
  useAccelerateEndpoint: true
});

// 업로드 (자동으로 가속화된 엔드포인트 사용)
s3Accelerated.upload({
  Bucket: 'my-bucket',
  Key: 'videos/large_file.mp4',
  Body: fileStream
}).promise()
  .then(data => console.log('업로드 완료:', data))
  .catch(err => console.error('업로드 오류:', err));
```

#### 성능 테스트 및 비교
```
테스트 도구:
- AWS S3 Transfer Acceleration 속도 비교 도구
  https://s3-accelerate-speedtest.s3-accelerate.amazonaws.com/en/accelerate-speed-comparsion.html

테스트 시나리오:
1. 표준 S3 엔드포인트 vs 가속화된 엔드포인트
2. 다양한 글로벌 위치에서 테스트
3. 다양한 파일 크기 (10MB, 100MB, 1GB)

예상 결과:
- 원격 위치: 50-500% 성능 향상
- 가까운 위치: 0-50% 성능 향상
- 파일 크기가 클수록 개선 효과 증가
```

### 💼 실무 팁: Transfer Acceleration 활용 전략

#### 비용 대비 효과 분석
```
💰 비용 구조 이해:
- Transfer Acceleration 요금: 데이터 전송량 기준 (GB당)
- 표준 전송 대비 약 2배 비용
- 성능 향상이 2배 이상일 때 비용 효율적

🌍 지역별 효과 예측:
- 아시아 → 미국: 평균 300% 성능 향상 (비용 효율적)
- 유럽 → 미국: 평균 150% 성능 향상 (상황에 따라)
- 동일 대륙: 평균 50% 성능 향상 (비용 비효율적)

📊 활성화 결정 기준:
1. 업로드 위치가 버킷 리전에서 1,000km 이상 떨어진 경우
2. 사용자가 전 세계에 분산되어 있는 경우
3. 대용량 파일(100MB 이상) 업로드가 빈번한 경우
4. 업로드 시간이 비즈니스에 직접적 영향을 미치는 경우

🎯 실무 적용 패턴:
- 글로벌 CDN과 조합: 업로드는 Transfer Acceleration, 다운로드는 CloudFront
- 조건부 활성화: 지역별 성능 테스트 후 선택적 적용
- 하이브리드 전략: 중요 파일만 가속화, 일반 파일은 표준 엔드포인트
- A/B 테스트: 사용자 그룹별로 성능 및 만족도 비교

⚠️ 주의사항:
- 버킷 이름에 점(.)이 포함된 경우 사용 불가
- HTTPS만 지원 (HTTP 불가)
- 일부 AWS 서비스에서 자동 지원 안 됨 (확인 필요)
- 비용 모니터링 필수 (예상보다 높은 비용 발생 가능)
```

---

## 🎯 SAA-C03 시험 포인트

### ✅ 시험에서 자주 나오는 개념

#### 스토리지 클래스 선택 (필수 암기)
```
스토리지 클래스 선택 기준:
🔄 접근 빈도: 자주 → 가끔 → 드물게 → 거의 없음
⏱️ 검색 시간: 밀리초 → 분 → 시간 → 12시간
💰 비용 효율성: 낮음 → 중간 → 높음 → 최고

시나리오별 최적 선택:
- 자주 접근하는 중요 데이터: S3 Standard
- 접근 패턴 예측 불가: S3 Intelligent-Tiering
- 백업 데이터: S3 Standard-IA
- 재생성 가능한 데이터: S3 One Zone-IA
- 분기별 접근 데이터: S3 Glacier Instant Retrieval
- 연간 접근 데이터: S3 Glacier Flexible Retrieval
- 장기 보존 데이터: S3 Glacier Deep Archive
```

#### 성능 최적화 기법 (시험 빈출)
```
업로드 최적화:
✅ 100MB 이상 파일: 멀티파트 업로드
✅ 글로벌 업로드: Transfer Acceleration
✅ 높은 처리량: 여러 접두사 활용

다운로드 최적화:
✅ 대용량 객체 일부: 바이트 범위 요청
✅ 구조화된 데이터 필터링: S3 Select
✅ 글로벌 다운로드: CloudFront 또는 Transfer Acceleration
```

#### 성능 제한 요소 (시험 출제)
```
S3 성능 제한:
- 접두사당 초당 3,500 PUT/COPY/POST/DELETE 요청
- 접두사당 초당 5,500 GET/HEAD 요청
- 단일 접두사 제한을 피하기 위한 접두사 분산
- 접두사 예: bucket/folder1/, bucket/folder2/
```

### 🔍 시험 문제 유형 예시

**문제 1**: 회사에서 매일 수백 GB의 로그 파일을 S3에 업로드해야 합니다. 파일은 전 세계 여러 지역의 서버에서 생성되며, 업로드 속도가 느린 문제가 있습니다. 가장 비용 효율적인 해결책은?

A) 각 리전에 별도의 S3 버킷 생성  
B) S3 Transfer Acceleration 활성화  
C) 모든 파일을 EC2 인스턴스로 전송 후 S3에 업로드  
D) CloudFront 배포를 통해 파일 업로드  

**정답**: B) S3 Transfer Acceleration 활성화  
**해설**: S3 Transfer Acceleration은 전 세계 여러 위치에서 동일한 S3 버킷으로 업로드할 때 성능을 향상시키는 가장 효과적인 방법임. CloudFront는 주로 다운로드 최적화에 사용되며, 여러 버킷을 생성하면 관리 복잡성이 증가함

**문제 2**: 회사에서 5GB 크기의 비디오 파일을 S3에 업로드하는 애플리케이션을 개발 중입니다. 네트워크 연결이 불안정한 환경에서 업로드 신뢰성을 높이기 위한 최선의 방법은?

A) 더 큰 EC2 인스턴스 사용  
B) 멀티파트 업로드 구현  
C) S3 One Zone-IA 스토리지 클래스 사용  
D) 파일을 여러 개의 작은 파일로 분할  

**정답**: B) 멀티파트 업로드 구현  
**해설**: 멀티파트 업로드는 대용량 파일을 여러 부분으로 나누어 병렬로 업로드하므로, 네트워크 문제 발생 시 실패한 부분만 재시도할 수 있어 불안정한 네트워크 환경에서 신뢰성을 높임

### 📊 시험 대비 체크리스트
- [ ] S3 스토리지 클래스별 특성 및 사용 사례 이해
- [ ] 멀티파트 업로드의 작동 원리 및 구현 방법
- [ ] Transfer Acceleration의 작동 원리 및 적합한 사용 사례
- [ ] S3 성능 제한 및 최적화 기법
- [ ] 바이트 범위 요청 및 S3 Select 사용 시나리오
- [ ] 접두사 분산을 통한 성능 향상 방법
- [ ] 각 스토리지 클래스의 가용성, 내구성, 비용 특성

---

## 📝 핵심 정리

### S3 스토리지 클래스 선택 원칙
1. **접근 빈도 분석**: 데이터 접근 패턴 파악
2. **검색 시간 요구사항**: 필요한 검색 속도 결정
3. **비용 최적화**: 접근 빈도와 검색 시간에 따른 비용 균형
4. **데이터 중요도**: 가용성 및 내구성 요구사항 고려
5. **수명주기 정책**: 자동 전환으로 비용 최적화

### S3 성능 최적화 핵심 전략
- **대용량 파일**: 멀티파트 업로드 (25-100MB 파트 크기)
- **글로벌 액세스**: Transfer Acceleration 활성화
- **높은 요청률**: 접두사 분산으로 병렬화
- **선택적 데이터 접근**: 바이트 범위 요청 및 S3 Select
- **자동 계층화**: Intelligent-Tiering으로 접근 패턴 최적화

### 멀티파트 업로드 구현 핵심
- **파트 크기**: 25-100MB (네트워크 상태에 따라 조정)
- **동시 업로드**: 5-10개 스레드 (리소스에 따라 조정)
- **오류 처리**: 실패한 파트만 재시도
- **완료 확인**: 모든 파트 업로드 후 완료 호출
- **정리**: 실패 시 중단하여 미완료 파트 삭제

---

## 📊 학습 성과 측정

### 즉석 퀴즈 (5분)
1. 분기에 한 번 접근하는 데이터에 가장 적합한 S3 스토리지 클래스는?
2. 100MB 이상 파일 업로드 시 권장되는 방법은?
3. S3 Transfer Acceleration은 어떤 AWS 서비스의 인프라를 활용하나요?

### 오늘의 학습 목표 달성도
- [ ] S3 스토리지 클래스의 특성과 적합한 사용 사례 이해
- [ ] S3 성능 최적화 기법 및 모범 사례 습득
- [ ] 멀티파트 업로드 구현 방법 학습
- [ ] Transfer Acceleration 설정 및 활용 방법 습득
- [ ] SAA 시험 관련 핵심 개념 정리

---

## 📖 참고 자료

### 🏢 AWS 공식 문서
- [S3 스토리지 클래스](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [S3 성능 최적화](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [멀티파트 업로드 API](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [S3 Transfer Acceleration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html)

### 📝 SAA-C03 시험 자료
- [AWS S3 모범 사례](https://aws.amazon.com/blogs/aws/amazon-s3-performance-tips-tricks-seattle-hiring-event/)
- [S3 성능 설계 패턴](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/optimize-amazon-s3-performance-by-using-prefixes.html)

---

## 🏠 과제 (선택사항)

### S3 성능 최적화 실습
1. **멀티파트 업로드 구현**:
   - 다양한 파트 크기로 성능 테스트
   - 결과 비교 및 최적 구성 도출
   - 오류 처리 및 재시도 로직 구현

2. **Transfer Acceleration 테스트**:
   - 다양한 지역에서 속도 테스트
   - 표준 엔드포인트와 성능 비교
   - 비용 대비 성능 향상 분석

---

> 💡 **오늘의 핵심**: S3 스토리지 클래스는 옷장 정리와 같습니다. 자주 사용하는 데이터는 쉽게 접근할 수 있는 곳에, 가끔 사용하는 데이터는 중간 선반에, 거의 사용하지 않는 데이터는 멀리 보관하여 비용을 최적화할 수 있습니다. 성능 최적화는 멀티파트 업로드와 Transfer Acceleration을 통해 대용량 파일 전송 속도를 크게 향상시킬 수 있습니다!

> 🎯 **SAA 시험 TIP**: S3 스토리지 클래스의 특성(가용성, 내구성, 검색 시간, 최소 저장 기간)과 적합한 사용 사례를 명확히 이해하세요. 특히 "어떤 상황에서 어떤 스토리지 클래스가 비용 효율적인지"는 시험에서 자주 출제되는 핵심 개념입니다!
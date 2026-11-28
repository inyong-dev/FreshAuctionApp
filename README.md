
# 🍎 FreshAuctionApp

<p align="center">
  <img src="https://github.com/user-attachments/assets/ddc64b61-0ee3-4a1a-a3c7-c14f43a2a832" width="30%">
</p>

## 1. 프로젝트 개요

**공공데이터 API를 활용한 농산물 도매시장 경락가격 조회 서비스**

FreshAuctionApp은 공공데이터포털의 농수축산물 통합유통통계 API를 활용해 농산물별 경락가격을 조회하고, 검색 결과를 로컬 데이터베이스에 저장하는 Android 애플리케이션입니다.

농산물 종류와 거래 날짜, 조회 건수를 기준으로 경락가격 정보를 검색할 수 있으며, 관심 있는 검색 결과를 저장해 다시 확인할 수 있습니다.

**주요 개발 내용**
- 공공데이터 REST API 연동 및 JSON 응답 파싱
- Room을 활용한 검색 결과 및 상세 데이터 관리
- Paging3 기반 로컬 저장 목록 조회
- Firebase Authentication 기반 사용자 인증
- MVVM 구조와 Coroutine을 활용한 비동기 처리

<p align="center">
  <img src="https://github.com/user-attachments/assets/1655da57-6102-4c40-818f-f47d567b69b6" width="22%">
  <img src="https://github.com/user-attachments/assets/6c7e42f8-cad7-4389-9760-d55508464d61" width="22%">
  <img src="https://github.com/user-attachments/assets/360d6509-d0b7-4156-afc8-59746a4d8b5e" width="22%">
</p>

## 2. 주요 기능

| 기능 | 설명 |
|---|---|
| 회원가입 및 로그인 | Firebase Authentication 기반 이메일·비밀번호 인증 |
| 경락가격 검색 | 농산물 종류, 거래 날짜, 조회 건수(20·50·75·100건)를 기준으로 검색 |
| 검색 결과 조회 | 공공데이터 API에서 조회한 농산물 경락가격 표시 |
| 검색 결과 저장 | 검색 결과와 상세 데이터를 Room에 저장 |
| 저장 목록 조회 | Paging3를 활용한 로컬 저장 데이터 조회 |
| 저장 데이터 삭제 | 개별 검색 기록 및 관련 상세 데이터 삭제 |
| 로그아웃 | Firebase 인증 상태 종료 |

## 3. 기술 스택

| 분류 | 기술 | 활용 내용 |
|---|---|---|
| Language | Kotlin | Android 애플리케이션 개발 |
| Architecture | MVVM | View와 ViewModel의 역할 분리 |
| Network | OkHttp3 | 공공데이터 REST API HTTP 요청 |
| JSON | Moshi | JSON 응답을 Kotlin 데이터 클래스로 변환 |
| Local DB | Room | 검색 기록 및 경락가격 데이터 저장 |
| Paging | AndroidX Paging | 로컬 저장 목록의 페이지 단위 조회 |
| Authentication | Firebase Authentication | 이메일·비밀번호 사용자 인증 |
| Async | Kotlin Coroutines, LiveData | 비동기 작업 및 UI 데이터 상태 전달 |
| UI | Fragment, Navigation, ViewBinding | 화면 구성 및 화면 간 이동 |

## 4. 시스템 아키텍처

MVVM 구조를 기반으로 UI, 데이터 처리, 네트워크 통신, 로컬 데이터베이스의 역할을 분리했습니다.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9ca8db0b-4fe0-40be-839b-0ce00edcd801" width="85%">
</p>

**주요 구성 요소**

- **View (Fragment):** 사용자 입력 처리 및 화면 렌더링
- **ViewModel:** 검색 요청, 비동기 작업 및 LiveData 상태 관리
- **NetworkModule:** OkHttpClient 및 HTTP 요청 URL 구성
- **Moshi:** API JSON 응답을 Kotlin 객체로 변환
- **Room:** 검색 기록과 경락가격 데이터 저장 및 조회
- **Paging3:** 로컬 데이터 조회 결과를 페이지 단위로 전달

## 5. 핵심 구현

### 5.1. 공공데이터 REST API 연동

공공데이터포털에서 제공하는 농수축산물 통합유통통계 API를 연동했습니다.

**검색 조건**
- 농산물 분류 코드
- 거래 날짜
- 페이지당 조회 건수

**요청 처리 과정**

1. 사용자가 농산물과 거래 날짜, 조회 건수를 선택
2. 농산물 분류 코드를 기준으로 API 요청 URL 구성
3. OkHttp를 통해 공공데이터 서버에 HTTP 요청
4. 응답 JSON을 Moshi로 파싱
5. 변환된 경락가격 데이터를 LiveData에 전달
6. Observer를 통해 검색 결과 화면 갱신

### 5.2. Room 기반 로컬 데이터 관리

검색 결과를 다시 조회할 수 있도록 Room을 활용해 검색 기록과 상세 데이터를 분리했습니다.

**데이터 모델**

| Entity | 주요 역할 |
|---|---|
| SaveItem | 검색 날짜, 농산물명 등 검색 기록 저장 |
| FreshData | 검색 결과에 포함된 농산물별 경락가격 데이터 저장 |

**테이블 관계**

- `SaveItem.id`를 부모 키로 사용
- `FreshData.saveId`를 외래 키로 사용
- 하나의 검색 기록에 여러 경락가격 데이터 연결
- `ForeignKey.CASCADE`를 적용해 검색 기록 삭제 시 관련 상세 데이터도 함께 삭제

### 5.3. Paging3 기반 로컬 데이터 조회

검색 기록과 저장된 경락가격 데이터가 늘어날 경우 전체 데이터를 한 번에 불러오지 않도록 Paging3를 적용했습니다.

**구현 과정**

1. Room DAO에서 `DataSource.Factory` 형태로 데이터 조회
2. `PagingSource`를 통해 페이지 단위 데이터 공급
3. `PagingConfig(pageSize = 20)`으로 페이지 크기 설정
4. `LiveData<PagingData>`를 관찰해 데이터 변경 감지
5. `PagingDataAdapter`의 `submitData()`로 RecyclerView 갱신

**DiffUtil 적용**
- `areItemsTheSame()`: 데이터의 ID 비교
- `areContentsTheSame()`: 데이터 내용 비교

이를 통해 저장 목록 전체를 매번 다시 렌더링하지 않고 변경된 항목을 중심으로 UI를 갱신하도록 구성했습니다.

### 5.4. 비동기 처리 및 UI 상태 관리

Kotlin Coroutines와 LiveData를 활용해 네트워크 및 데이터베이스 작업을 처리했습니다.

- `viewModelScope`: ViewModel 생명주기에 맞춘 비동기 작업 실행
- `Dispatchers.IO`: 네트워크 및 데이터베이스 작업 실행
- `LiveData`: 검색 결과와 오류 메시지 전달
- `lifecycleScope`: Fragment 생명주기에 맞춘 비동기 작업 실행
- `SingleLiveEvent`: 화면 전환 및 일회성 이벤트 처리

## 6. 예외 처리 및 데이터 관리

### 네트워크 요청 오류 처리

- HTTP 요청을 Coroutine의 IO Dispatcher에서 실행
- API 응답이 비어 있는 경우 오류 메시지 전달
- CoroutineExceptionHandler를 통한 예외 처리
- 오류 메시지를 LiveData로 전달하고 UI에서 사용자에게 표시

### 로컬 데이터 관리

- 검색 기록과 상세 데이터를 별도 Entity로 관리
- 외래 키를 활용한 데이터 관계 설정
- 검색 기록 삭제 시 연결된 상세 데이터 함께 삭제
- 저장 데이터 조회에 Paging3 적용

## 7. 프로젝트 회고

- **데이터 관리:** 검색 기록과 상세 데이터를 별도 테이블로 분리하고 외래 키로 연결하면서 관계형 데이터 관리 구조를 구현했습니다.
- **비동기 처리:** Coroutine과 LiveData를 활용해 네트워크 요청과 UI 데이터 갱신을 분리했습니다.
- **대량 데이터 조회:** Paging3를 로컬 저장 목록에 적용해 페이지 단위로 데이터를 조회하는 방법을 익혔습니다.
- **개선 과제:** 외부 API의 응답 지연 및 실패 상황을 고려한 재시도 정책, 로컬 데이터 기반의 오프라인 조회, 네트워크 응답과 로컬 데이터의 일관성 관리가 추가로 필요합니다.

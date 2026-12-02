
# 🍎 FreshAuctionApp
> 2022-05-24~ 2022-06-11 | 개발 기간 | 개인 프로젝트 </br>
> Role Android 앱 전체 개발 (API 연동, 로컬 DB, 인증) </br>
**`Tech Stack`** `Kotlin` `MVVM` `Room` `Paging3` `OkHttp` `Moshi` `Firebase Authentication`

<p align="center">
  <img src="https://github.com/user-attachments/assets/ddc64b61-0ee3-4a1a-a3c7-c14f43a2a832" width="30%">
</p>

## 📝 1. 프로젝트 개요

**공공데이터 API를 활용한 농산물 도매시장 경락가격 조회 서비스**

FreshAuctionApp은 공공데이터포털의 농수축산물 통합유통통계 API를 연동해 농산물별 경락가격을 조회하고, 관심 있는 검색 결과를 로컬 데이터베이스에 저장하는 Android 애플리케이션입니다.

농산물 종류와 거래 날짜, 조회 건수를 기준으로 경락가격을 검색할 수 있으며, 저장한 검색 기록과 상세 데이터를 다시 조회할 수 있습니다.

**주요 개발 내용**
- 공공데이터 REST API 연동 및 JSON 응답 처리
- Room을 활용한 검색 기록 및 상세 데이터 관리
- Paging3 기반 로컬 저장 목록 조회
- Firebase Authentication 기반 사용자 인증
- MVVM 구조와 Kotlin Coroutines를 활용한 비동기 처리

| 로그인 | 검색 | 검색 결과 |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/1655da57-6102-4c40-818f-f47d567b69b6" width="75%"> | <img src="https://github.com/user-attachments/assets/6c7e42f8-cad7-4389-9760-d55508464d61" width="75%"> | <img src="https://github.com/user-attachments/assets/360d6509-d0b7-4156-afc8-59746a4d8b5e" width="75%"> |

## ✨ 2. 주요 기능

| 기능 | 설명 |
|---|---|
| 회원가입 및 로그인 | Firebase Authentication 기반 이메일·비밀번호 인증 |
| 경락가격 검색 | 농산물 종류, 거래 날짜, 조회 건수(20·50·75·100건)를 기준으로 검색 |
| 검색 결과 조회 | 공공데이터 API에서 조회한 농산물별 경락가격 확인 |
| 검색 결과 저장 | 검색 기록과 경락가격 상세 데이터 저장 |
| 저장 목록 조회 | Paging3를 활용한 페이지 단위 데이터 조회 |
| 저장 데이터 삭제 | 개별 검색 기록 및 관련 상세 데이터 삭제 |
| 로그아웃 | Firebase Authentication 인증 상태 종료 |

## 🛠️ 3. 기술 스택

| 분류 | 기술 | 활용 내용 |
|---|---|---|
| Language | Kotlin | Android 애플리케이션 개발 |
| Architecture | MVVM | View와 ViewModel의 역할 분리 |
| Network | OkHttp3, kotlin-coroutines-okhttp | 공공데이터 REST API 요청, OkHttp 호출과 Coroutine 연결 |
| JSON | Moshi | JSON 응답을 Kotlin 데이터 클래스로 변환 |
| Local DB | Room | 검색 기록 및 경락가격 데이터 저장·조회 |
| Paging | AndroidX Paging3 | 로컬 저장 목록의 페이지 단위 조회 |
| Authentication | Firebase Authentication | 이메일·비밀번호 사용자 인증 |
| Async | Kotlin Coroutines, LiveData | 비동기 작업 및 UI 데이터 상태 관리 |
| UI | Fragment, Navigation, ViewBinding | 화면 구성 및 화면 간 이동 |

## 🏗️ 4. 시스템 아키텍처

MVVM 구조를 기반으로 화면 구성, 데이터 처리, 네트워크 통신, 로컬 데이터베이스의 역할 분리

<p align="center">
  <img src="https://github.com/user-attachments/assets/9ca8db0b-4fe0-40be-839b-0ce00edcd801" width="85%">
</p>

**주요 구성 요소**

| 구성 요소 | 역할 |
|---|---|
| View (Fragment) | 사용자 입력 처리 및 검색 결과 화면 표시 |
| ViewModel | 검색 요청 관리 및 LiveData를 통한 UI 상태 전달 |
| NetworkModule | OkHttpClient 관리 및 HTTP 요청 URL 구성 |
| Moshi | API JSON 응답을 Kotlin 객체로 변환 |
| Room | 검색 기록 및 경락가격 데이터 저장·조회 |
| Paging3 | 로컬 데이터 조회 결과를 페이지 단위로 전달 |

## ⚙️ 5. 핵심 구현

### 5.1. 공공데이터 REST API 연동

공공데이터포털의 농수축산물 통합유통통계 API를 연동해 농산물별 경락가격을 조회

**API 요청 정보**

| 항목 | 내용 |
|---|---|
| 제공 기관 | 공공데이터포털 |
| API | 농수축산물 통합유통통계 (`StatsInfoService`) |
| 오퍼레이션 | `getDailyAdjStatsInfo` |
| 통신 방식 | REST API |
| 응답 형식 | JSON (`_returnType=json`) |
| 일일 트래픽 한도 | 10,000건 |

**주요 요청 파라미터**

| 파라미터 | 설명 |
|---|---|
| `std_prdlst_code` | 표준품목코드 (앱에서 선택한 농산물에 대응) |
| `delng_de` | 거래일자. 입력값의 `-`를 제거해 `yyyyMMdd`로 변환 |
| `numOfRows` | 한 페이지 결과 수 (20·50·75·100 중 선택) |
| `pageNo` | 1로 고정 |

**요청 및 응답 처리 과정**

1. 사용자가 농산물 종류, 거래 날짜, 조회 건수를 선택
2. 선택한 조건과 표준품목코드를 기준으로 요청 URL 구성
3. OkHttp를 통해 공공데이터 API에 HTTP 요청
4. Moshi를 사용해 응답 JSON을 Kotlin 데이터 클래스로 변환
5. 변환된 경락가격 데이터를 LiveData로 전달
6. Fragment에서 데이터를 관찰하고 검색 결과 화면 갱신

**네트워크 통신**
- OkHttp로 공공데이터 API 요청 및 응답 처리
- Kotlin Coroutines와 결합해 비동기 네트워크 요청 구현
- `Dispatchers.IO`에서 요청을 실행해 메인 스레드와 분리

**API 사용량**
- 개발 및 테스트 과정에서 일일 트래픽 한도를 초과한 적은 없음
- 다수의 사용자가 동시에 요청하는 상황은 검증하지 못했으며, 운영 규모가 커진다면 API 사용량 모니터링과 트래픽 증액 신청이 필요함

### 5.2. Room 기반 로컬 데이터 관리

검색 결과를 저장하고 다시 조회할 수 있도록 검색 기록과 경락가격 상세 데이터를 별도의 Entity로 관리

**데이터 모델**

| Entity | 주요 역할 |
|---|---|
| SaveItem | 검색 날짜, 농산물명 등 검색 기록 저장 |
| FreshData | 검색 결과에 포함된 농산물별 경락가격 데이터 저장 |

**테이블 관계**
- `SaveItem.id`: 검색 기록의 기본 키
- `FreshData.saveId`: 검색 기록을 참조하는 외래 키
- 하나의 검색 기록에 여러 경락가격 상세 데이터를 연결하는 1:N 관계
- `ForeignKey.CASCADE`를 적용해 검색 기록 삭제 시 연결된 상세 데이터도 함께 삭제

### 5.3. Paging3 기반 로컬 데이터 조회

저장된 검색 기록과 경락가격 데이터를 페이지 단위로 조회하기 위해 Paging3 적용

**구현 과정**
1. Room DAO에서 `PagingSource`를 반환하도록 데이터 조회
2. `Pager`와 `PagingConfig(pageSize = 20)`을 통해 페이징 설정
3. `LiveData<PagingData>`를 통해 데이터 전달
4. `PagingDataAdapter`의 `submitData()`로 RecyclerView 갱신

**DiffUtil 적용**
- `areItemsTheSame()`: 데이터 ID를 비교해 동일 항목인지 확인
- `areContentsTheSame()`: 데이터 내용을 비교해 변경 여부 확인

DiffUtil을 활용해 목록 항목의 동일 여부와 변경 여부를 구분하고, 필요한 항목만 갱신

### 5.4. Coroutine 기반 비동기 처리 및 UI 상태 관리

네트워크 요청과 데이터베이스 작업을 메인 스레드와 분리하고, 처리 결과를 UI에 전달하기 위해 Kotlin Coroutines와 LiveData를 활용

- `viewModelScope`: ViewModel 생명주기에 맞춘 비동기 작업 실행
- `Dispatchers.IO`: 네트워크 및 데이터베이스 작업 실행
- `LiveData`: 검색 결과와 오류 상태 전달
- `lifecycleScope`: Fragment 생명주기에 맞춘 비동기 작업 실행
- `SingleLiveEvent`: 화면 전환 및 일회성 이벤트 처리

## 🛡️ 6. 예외 처리

**네트워크 요청 예외 처리**
- API 응답 데이터가 비어 있는 경우 오류 메시지를 LiveData에 전달
- `CoroutineExceptionHandler`를 통해 처리되지 않은 Coroutine 예외를 감지하고 예외 메시지를 LiveData에 전달
- 조회 결과와 오류 메시지를 각각 LiveData로 관리하고, Fragment에서 오류 메시지를 화면에 표시
  
## 💡 7. 회고 및 개선 방향

- **잘한 점:** 검색 기록과 경락가격 상세 데이터를 별도 Entity로 분리하고 외래 키(ON DELETE CASCADE)로 연결해, 검색 기록 삭제 시 연관된 상세 데이터도 함께 삭제되도록 구현
- **아쉬운 점:** 외부 API 요청 실패 시 오류 메시지를 전달하는 수준으로 처리했으며, 재시도나 로컬 저장 데이터를 활용한 대체 조회까지 구현하지 못함. 동시 사용자 상황에서의 API 호출량도 검증하지 못함
- **향후 개선:**
  - 네트워크 요청 안정성: 외부 API 응답 지연 및 일시적 실패에 대응하기 위한 재시도 정책 적용
  - 오프라인 조회: 네트워크 연결이 없는 환경에서도 Room에 저장된 검색 기록과 경락가격 데이터를 조회할 수 있도록 개선
  - 데이터 최신성 관리: 저장된 경락가격 데이터가 저장 시점의 값을 유지하므로, 최신 데이터 재조회 및 로컬 데이터 갱신 정책 추가
  - API 사용량 관리: 사용량 모니터링 및 트래픽 한도 대응

## ▶️ 8. 실행 방법

<details>
<summary>펼치기</summary>

**개발 환경:** Kotlin 1.6.10, Android Gradle Plugin 7.1.2, compileSdk 32

1. 공공데이터포털에서 "농수축산물 통합유통통계" 활용 신청 후 인증키를 발급받습니다.
2. 인증키를 `local.properties`에 설정합니다
3. Firebase 프로젝트를 만들고 앱의 `applicationId`와 같은 패키지명으로 Android 앱을 등록합니다.
4. Authentication에서 이메일/비밀번호 로그인을 활성화하고, `google-services.json`을 `app/`에 넣습니다.
5. Android Studio에서 빌드 후 실행합니다.

> 개발 당시 발급받은 인증키는 활용기간이 지났을 수 있어, 실행하려면 본인 인증키가 필요합니다. 
</details>


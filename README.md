# MediCode

> 병원 약품 목록을 심평원 의약품 표준코드와 연결하고, 어긋난 품목을 찾아 처리·승인·기록하는 웹 시스템

<p align="center">
  <img src="https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/MyBatis-000000?style=flat-square" alt="MyBatis">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white" alt="Thymeleaf">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

> 이 저장소는 4인 팀 프로젝트 [hk-hospital-team2/medicode](https://github.com/hk-hospital-team2/medicode)를 포트폴리오용으로 포크한 버전입니다.<br>
> 프로젝트의 병원은 국민건강보험 일산병원의 공개 자료를 모델로 한 가상 병원입니다.

- 진행 기간: 2026.11.23 – 2026.12.11
- 참여 인원: 4명

## 문제와 목적

병원 약제부는 원내 약품 목록의 보험코드를 심평원 표준코드와 계속 맞춰야 합니다. 표준코드는 판이 바뀔 때마다 일부 코드가 생기고 끝나며, 허가 취소·양도양수·공급중단처럼 병원 밖에서 생긴 변화도 원내 목록에 반영해야 합니다. 1,800여 품목을 사람이 하나씩 대조하면 누락이 생기고, 누가 왜 바꿨는지 기록이 남지 않습니다.

MediCode는 다음 흐름을 하나의 웹 시스템으로 연결했습니다.

1. 심평원 표준코드 CSV와 병원 입찰 내역서를 DB에 적재합니다.
2. 원내 품목의 보험코드를 표준코드와 자동으로 연결합니다.
3. 형식 오류, 허가 취소, 양도양수, 중복, 식약처 공급중단·회수 품목을 찾습니다.
4. 담당자가 근거와 함께 처리하거나 연결 변경을 제안하고, 다른 사람이 승인합니다.
5. 처리와 승인 내용을 감사 이력에 남기고 다시 점검합니다.

## 시스템 구조

Spring Boot 서버가 화면과 API를 제공하고, MyBatis로 MariaDB에 직접 SQL을 실행합니다. 대량 적재는 Spring Batch로 처리하고, DB 구조는 Flyway 마이그레이션으로 관리합니다. 개발용 DB는 Docker Compose로 실행합니다.

<table align="center">
  <thead>
    <tr><th>구성 요소</th><th>역할</th><th>코드 위치</th></tr>
  </thead>
  <tbody>
    <tr><td>표준코드 적재·판 비교</td><td>심평원 CSV 적재, 판 사이 추가·종료 비교</td><td><a href="src/main/java/kr/medicode/stdcode/">stdcode/</a></td></tr>
    <tr><td>병원 약 목록</td><td>입찰 내역서(xlsx·CSV) 업로드와 병합</td><td><a href="src/main/java/kr/medicode/item/">item/</a></td></tr>
    <tr><td>보험코드 연결</td><td>원내 품목과 표준코드 자동 연결, 대체 후보 제시</td><td><a href="src/main/java/kr/medicode/link/">link/</a></td></tr>
    <tr><td>점검</td><td>점검 규칙 실행과 정확도 측정</td><td><a href="src/main/java/kr/medicode/check/">check/</a></td></tr>
    <tr><td>처리·승인</td><td>처리, 연결 변경 제안·승인, CSV 내보내기</td><td><a href="src/main/java/kr/medicode/review/">review/</a></td></tr>
    <tr><td>외부 변경</td><td>식약처 공급중단·회수 수집, 제조사 변경 반영</td><td><a href="src/main/java/kr/medicode/external/">external/</a></td></tr>
    <tr><td>감사 이력·계정</td><td>변경 기록, 로그인·역할·설정</td><td><a href="src/main/java/kr/medicode/audit/">audit/</a>, <a href="src/main/java/kr/medicode/user/">user/</a></td></tr>
    <tr><td>업무 화면</td><td>로그인 후 진입하는 탭 14개 업무 화면(/app)</td><td><a href="src/main/java/kr/medicode/web/">web/</a>, <a href="src/main/resources/static/app/">static/app/</a></td></tr>
  </tbody>
</table>

## 업무 화면

로그인하면 탭 14개로 구성된 업무 화면(`/app`)으로 들어갑니다. 아래는 병원 약 목록을 올리고, 점검 결과를 처리하고, 다른 사람이 연결 변경을 승인하는 흐름입니다. 캡처는 시험용 임시 DB에 시연용 데이터 20건만 넣어 찍었습니다.

<table align="center">
  <thead>
    <tr><th width="80">순서</th><th width="220">화면</th><th width="900">하는 일</th></tr>
  </thead>
  <tbody>
    <tr><td colspan="3" align="center"><img src="docs/images/app-dashboard.png" alt="점검현황 화면: 기본 현황, 판 갱신 현황, 오늘 할 일, 점검항목별 현황" width="100%"></td></tr>
    <tr><td align="center">1</td><td>점검현황</td><td>원내코드 수와 연결률, 승인 대기, 미처리 검토 대상을 한눈에 보고, 오늘 할 일과 점검항목별 미처리·우선검토 건수를 확인합니다.</td></tr>
    <tr><td colspan="3" align="center"><img src="docs/images/app-csv-upload.png" alt="입찰 공고 화면: 파일 올리기와 공고 목록" width="100%"></td></tr>
    <tr><td align="center">2</td><td>입찰 공고 · 올리기</td><td>입찰 내역서(xlsx)나 병원 약 목록(csv)을 공고번호·게시일과 함께 올리고, 올린 행수와 오류 건수를 공고별로 확인한 뒤 해마다 병합합니다.</td></tr>
    <tr><td colspan="3" align="center"><img src="docs/images/app-check-targets.png" alt="점검대상 화면: 점검 항목별 대상 목록과 처리 입력" width="100%"></td></tr>
    <tr><td align="center">3</td><td>점검대상 · 처리</td><td>점검 항목별 대상을 처리 상태와 우선 검토로 거르고, 약품 정보를 보며 조치 결과를 근거 메모와 함께 저장하거나 연결 변경을 제안합니다.</td></tr>
    <tr><td colspan="3" align="center"><img src="docs/images/app-approval.png" alt="승인함 화면: 연결 변경 제안 목록과 승인 전 확인" width="100%"></td></tr>
    <tr><td align="center">4</td><td>승인함 · 승인 전</td><td>다른 사람이 낸 연결 변경 제안을 열어, 새 코드가 9자리인지, 현재 판에 있는지, 취소·양도양수로 끝난 코드가 아닌지 확인한 뒤 승인하거나 반려합니다.</td></tr>
  </tbody>
</table>

## 핵심 기능과 확인 가능한 결과

아래 수치는 팀 결과보고서(2026-12-09)에 기록된 값으로, 일산병원 2026 정기입찰 품목과 심평원 표준코드 2026-08-31판을 기준으로 합니다.

### 공개 데이터 적재

- 심평원 표준코드 309,889행, 병원 약 목록 1,859개(정기입찰 1,803 + 추가 56), 식약처 공지 2,315건을 적재합니다.
- 보험코드는 문자열로 다뤄 앞자리 0을 보존하고, 저장 중 손상된 원본 파일은 적재 전에 거부합니다.

### 보험코드 자동 연결

- 제품코드, 대표코드, 포장코드 순서로 원내 품목과 표준코드를 연결합니다.
- 자동 연결 결과가 팀이 미리 작성한 정답표 1,803개와 일치했습니다.

### 점검과 2인 승인

- 점검 규칙 10개로 실데이터 검토 대상 188건(우선 검토 68건)을 찾았습니다.
- 연결 변경은 제안한 사람과 다른 사람만 승인할 수 있고, 서버와 DB 제약으로 본인 승인을 막습니다.
- 감사 이력은 추가만 가능하며 수정·삭제는 DB에서 막습니다.

### 검증

<table align="center">
  <thead>
    <tr><th align="center">구분</th><th align="center">규모</th><th align="center">결과</th></tr>
  </thead>
  <tbody>
    <tr><td align="center">자동 테스트 (JUnit 5 · Testcontainers)</td><td align="center">204개</td><td align="center">PR마다 GitHub Actions에서 실행</td></tr>
    <tr><td align="center">실데이터 쿼리 테스트</td><td align="center">23개</td><td align="center">SQL 결과를 정답과 대조</td></tr>
    <tr><td align="center">실데이터 통합테스트</td><td align="center">36개</td><td align="center">35개 통과, 1개 부분 통과(팀원 PC 환경)</td></tr>
    <tr><td align="center">점검 정확도</td><td align="center">가상 품목 16개 · 규칙 8개</td><td align="center">오탐 0 · 놓침 0</td></tr>
    <tr><td align="center">결함</td><td align="center">17건</td><td align="center">모두 수정</td></tr>
  </tbody>
</table>

## 내가 담당한 역할 · 업무 화면

- **업무 화면(/app)**: 점검현황, 약품마스터, 표준코드 검색, 보험코드 연결, 점검대상, 승인함, 입찰 공고, 연도별 비교, 바깥 변경, 판갱신 비교, 처리이력, 기준판 관리, 설정·계정, 점검 정확도의 탭 14개 화면을 만들고 기존 API에 연결했습니다. 로그인 후 `/app`으로 진입하도록 연결했습니다([`AppShellController`](src/main/java/kr/medicode/web/AppShellController.java), [`static/app/`](src/main/resources/static/app/)).
- **병원 약 목록 CSV 올리기**: [`BidCsvReader`](src/main/java/kr/medicode/item/BidCsvReader.java)로 CSV를 엑셀과 같은 형태로 읽어 기존 병합·연결·점검 흐름을 재사용했습니다. 값은 문자열로 읽어 보험코드 앞자리 0을 지키고, UTF-8과 cp949 글자 코드를 자동으로 판별하며, 오류 행은 줄 번호와 원인을 남깁니다. 시험 8개([`BidCsvReaderTests`](src/test/java/kr/medicode/item/BidCsvReaderTests.java))로 정상·오류·cp949 CSV와 열 순서 변경, 빈 파일을 확인했습니다.
- **요구사항·관리**: 요구사항 명세서 팀 공식본, 일일보고서, 식약처 공공데이터 API 호출 확인을 맡았습니다.

## 실행·재현 방법

준비물: Docker Desktop(실행 중), Git. JDK는 Gradle이 Java 17을 자동으로 받습니다.

```powershell
git clone https://github.com/Lahmless/medicode.git
cd medicode
Copy-Item .env.example .env      # 빈칸을 채웁니다 (DEVELOPMENT.md 2절)
.\gradlew.bat bootRun            # Git Bash/macOS: ./gradlew bootRun
```

- 앱은 <http://localhost:8081>에서 열립니다. 실행하면 Docker로 개발용 MariaDB가 함께 뜹니다.
- 테스트는 `.\gradlew.bat test`로 실행하며, Testcontainers가 시험용 DB를 따로 띄웁니다.
- 원본 데이터는 저장소에 포함하지 않습니다. 받는 곳과 파일 이름은 [data/README.md](data/README.md)를 참고하세요.
- 실행·DB·시험의 자세한 방법은 [DEVELOPMENT.md](DEVELOPMENT.md)에 있습니다.

## 제한 사항과 출처

- 공개 자료로 구성한 가상 병원이며 실제 병원 정보시스템(HIS)과 연동하지 않습니다. 처방 화면 안내는 범위에 포함하지 않았습니다.
- 위 수치는 팀 결과보고서 기준이며, 원본 데이터가 저장소에 없어 데이터를 따로 받아야 재현할 수 있습니다.
- 일산병원 입찰 공고·품목 내역서는 병원에 저작권이 있어 팀 학습용으로만 사용했고 원본 파일은 올리지 않았습니다.
- 데이터 출처: 공공데이터포털 의약품 표준코드(15067462), [식약처 공급중단·회수 정보 API](https://www.data.go.kr/data/15057899/openapi.do), 국민건강보험 일산병원 입찰정보 게시판
- 원본 팀 저장소: [hk-hospital-team2/medicode](https://github.com/hk-hospital-team2/medicode)

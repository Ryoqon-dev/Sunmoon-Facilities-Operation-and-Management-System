# 상세 설계

[프로젝트 개요](../README.md) · [요구사항 명세](requirements.md)

## 상태 변화

### 시설 예약

```mermaid
stateDiagram-v2
    state "승인 대기" as Pending
    state "승인" as Approved
    state "반려" as Rejected
    state "취소" as Canceled
    [*] --> Pending: 신규 신청 저장
    Pending --> Pending: 이용 시작 전 신청자 변경
    Pending --> Approved: 이용 시작 전 운영자 승인
    Pending --> Rejected: 이용 시작 전 운영자 반려
    Pending --> Canceled: 이용 시작 전 신청자 취소
    Approved --> Canceled: 이용 시작 전 신청자 또는 운영자 취소
```

- 승인 직전에 시설 수용 인원, 운영 시간, 휴무·점검과 중복을 다시 확인합니다. 다른 요청이 먼저 상태나 내용을 바꿨다면 최신 예약을 확인한 뒤 처리합니다.
- 대기 상태에서 변경해도 예약 번호를 유지합니다. 승인된 예약의 조건을 바꾸려면 이용 시작 전에 취소한 뒤 새로 신청합니다.
- 이용 시작 시각에 도달하면 해당 상태와 이력을 조회할 수 있습니다. 승인과 취소가 차례로 발생했다면 두 건의 처리 기록을 모두 유지합니다.

### 이용일별 예약 접수

```mermaid
stateDiagram-v2
    state "마감" as Closed
    state "시작 예정" as Scheduled
    state "개방" as Open
    [*] --> Closed: 접수 설정 없음
    Closed --> Scheduled: 접수 시작 시각 설정
    Closed --> Open: 운영자가 즉시 개방
    Scheduled --> Open: 예정 시각 도달 또는 즉시 개방
    Scheduled --> Closed: 예정 취소 또는 접수 마감
    Open --> Closed: 운영자가 마감
```

접수 설정은 시설과 이용일 조합별로 하나를 관리합니다. 운영자가 즉시 개방하거나 마감하면 예정 설정을 해제합니다. 실제 신청에는 시설 자체의 신규 접수 허용 여부와 해당 날짜의 접수 상태를 모두 적용합니다.

### 휴무·점검

```mermaid
stateDiagram-v2
    state "시작 예정" as Planned
    state "적용 중" as Active
    state "종료" as Ended
    state "해제" as Released
    [*] --> Planned: 제한 등록 및 충돌 검사
    Planned --> Planned: 시작 전 수정 및 재검사
    Planned --> Active: 제한 시작
    Planned --> Released: 시작 전 해제
    Active --> Released: 해제 시각부터 제한 종료
    Active --> Ended: 예정된 종료 시각 도달
```

부분 제한의 시작과 종료는 같은 이용일 안에 있어야 합니다. 이미 시작한 제한을 해제할 때는 해제 시각 이후의 시간표에 반영합니다. 여러 제한이나 예약이 남아 있으면 해당 시간에 계속 적용합니다.

## 클래스 모델

```mermaid
classDiagram
    direction LR
    Account "1" --> "0..*" LoginSession : 로그인 세션
    Account "1" --> "0..*" Reservation : 신청
    Facility "1" --> "0..*" Reservation : 시설 예약
    Facility "1" --> "0..*" IntakeSchedule : 이용일별 접수
    Facility "1" --> "0..*" FacilityBlock : 휴무와 점검
    Reservation "1" --> "0..*" DecisionLog : 처리 이력
    DecisionLog --> Account : 처리 계정
    ReservationManager ..> LoginSession : 작업 권한
    ReservationManager ..> Reservation : 접수와 처리
    ReservationManager ..> FacilityManager : 운영 조건 확인
    FacilityManager ..> Facility : 시설 관리
    FacilityManager ..> IntakeSchedule : 접수 관리
    FacilityManager ..> FacilityBlock : 제한 관리
```

| 클래스 | 관리 정보와 역할 | 주요 메서드 |
| --- | --- | --- |
| `Account` | 계정과 사용자·운영자 역할을 식별하고 인증을 확인합니다. | `login`, `hasRole` |
| `LoginSession` | 기기를 구분하고 만료와 로그아웃을 확인하며, 같은 계정의 예약 쓰기 권한을 한 세션에 부여합니다. | `isActive`, `claimEdit`, `logout` |
| `Facility` | 고유 번호, 위치, 수용 인원, 운영 시간과 신규 예약 허용 여부를 관리합니다. | `fits` |
| `Reservation` | 이용일, 시간 구간, 인원과 신청 내용, 현재 상태, 신청·갱신 시각, 재전송 구분값을 유지합니다. | `hasStarted`, `overlaps`, `applyChange`, `applyDecision` |
| `DecisionLog` | 승인·반려·취소의 결과, 사유, 처리 계정과 시각을 관리합니다. | `getSummary` |
| `IntakeSchedule` | 시설과 이용일별 접수 상태, 시작 예정 시각, 변경 계정과 시각을 관리합니다. | `open`, `close`, `schedule`, `cancelSchedule`, `openIfDue` |
| `FacilityBlock` | 휴무·점검의 제한 범위, 사유, 해제 시각과 변경 이력을 관리합니다. | `blocks`, `release` |
| `FacilityManager` | 시설 조회·저장, 시간표 표시, 접수 및 제한 일정 관리를 담당합니다. | `listFacilities`, `findFacility`, `saveFacility`, `getTimetable`, `findIntake`, `saveIntake`, `listBlocks`, `saveBlock`, `releaseBlock` |
| `ReservationManager` | 신청·변경·취소, 사용자와 운영자의 예약 조회, 운영자 처리와 시설별 집계를 담당합니다. | `submit`, `listMine`, `getDetail`, `change`, `cancelMine`, `findReservations`, `process`, `countByFacility`, `checkRequest` |

## 저장과 충돌 처리

1. **신청과 재전송** — 계정과 기기의 작업 권한을 확인합니다. 이미 접수된 동일 요청에는 기존 예약 번호와 최신 상태를 반환합니다. 새 요청은 저장 직전의 접수 가능 여부, 운영 시간, 인원, 제한, 중복과 이용 한도를 모두 만족해야 합니다.
2. **예약 변경** — 변경 대상의 이전 시간은 중복과 이용 한도 검사에서 빼고 새 시간을 검사합니다. 검사나 저장에 실패하면 원래 내용과 시간이 유지됩니다.
3. **운영자 처리** — 현재 예약이 이용 시작 전이며 처리할 수 있는 상태인지 확인합니다. 상태 변경과 처리 기록을 함께 저장한 뒤 동일 조건으로 조회 결과를 갱신합니다.
4. **통계와 접근 권한** — 본인과 운영자에게 권한이 확인된 예약 상세를 제공하고, 공개 시간표에는 시간대별 상태를 표시합니다. 통계는 이용일과 예약의 현재 상태를 기준으로 집계합니다.

## 검토 시나리오

| 상황 | 기대 결과 | 관련 요구사항 |
| --- | --- | --- |
| 두 사용자가 한 시설의 같은 날짜에 13:00–14:00를 동시에 신청합니다. | 조건을 먼저 충족해 저장된 한 건만 접수합니다. | `RE03-02` |
| 예약 응답을 받지 못해 같은 신청을 다시 보냅니다. | 기존 예약 번호와 최신 상태를 알려 주고 예약을 추가하지 않습니다. | `RE03-02` |
| 토요일에 한 사용자가 3시간의 승인 예약을 갖고 다른 시설에서 2시간을 신청합니다. | 합계 5시간으로 해당일 한도 4시간을 초과해 신청을 보류합니다. | `RE03-02` |
| 접수 시작을 예약한 뒤 운영자가 해당 날짜의 접수를 먼저 마감합니다. | 시작 예정 시각이 사라지고 그 시각이 지나도 자동으로 개방되지 않습니다. | `RE06-02`, `RE06-03` |
| 운영자가 이미 이용 중인 예약 시간에 휴무를 지정합니다. | 충돌 예약을 표시하고 제한 저장을 보류합니다. 이용 종료 이후의 시간으로 조정할 수 있습니다. | `RE06-06` |
| 한 시설의 승인 예약 한 건이 이후 취소됩니다. | 해당 건은 전체 1건, 승인 0건, 취소 1건으로 집계합니다. | `RE05-04`, `RE07-01` |

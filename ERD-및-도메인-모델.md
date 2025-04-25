
## ✅ ERD 설명 문서

---[데이터 사전 설계 링크](https://www.notion.so/1dcce1d52036809ebf1de2627e43e2d2)
---[ERD 다이어그램 및 연관관계 링크](https://www.notion.so/ERD-1dcce1d5203680d08fcec2808b18a266)
---[클래스 다이어그램 링크](https://www.notion.so/1ddce1d52036808d85d5c6456285e50d)
### 🔹 ERD 개요

> 본 ERD는 **사내 직원 관리 및 데이터 백업 시스템**의 주요 테이블과 관계를 설계한 데이터베이스 구조입니다.  
> 각 엔티티 간의 관계와 데이터 흐름을 통해 사용자, 부서, 변경 이력, 파일, 백업 정보까지 통합적으로 관리할 수 있도록 구성되었습니다.

---
# HRBank - Core Domain ERD 요약

| 테이블 | 주요 컬럼 (抜粋) | 목적 |
|--------|-----------------|------|
| **departments** | `id`(PK), `name`(UK), `description`, `foundation_date` | 부서 기본 정보 |
| **employees** | `id`(PK), `name`, `email`(UK), `emp_number`(UK), `dept_id`(FK), `position`, `status`, `profile_image_id`(FK) | 직원 기본 정보 및 소속·프로필 이미지 |
| **change_logs** | `id`(PK), `type`, `emp_id`(FK), `before_value`, `after_value`, `memo`, `ip_address`, `created_at` | 직원 데이터 변경 이력 |
| **binary_contents** | `id`(PK), `file_name`, `size`, `content_type`, `created_at` | 실제 파일(이미지·백업 등) 메타 |
| **backups** | `id`(PK), `worker`, `status`, `started_at`, `ended_at`, `file_id`(FK, nullable) | 백업 작업 실행 이력 |
| **backup_files** | `backup_id`(PK,FK), `binary_content_id`(PK,FK), `created_at` | 백업 ↔ 파일 매핑(Junction) |

---

## 관계(관계형 표기)

| From → To | 카디널리티 | 설명 |
|-----------|-----------|------|
| **departments** → **employees** | 1 : N | 한 부서에 여러 직원 소속 |
| **employees** → **binary_contents** | 1 : 0‥1 | 직원은 선택적으로 프로필 이미지 보유 |
| **employees** → **change_logs** | 1 : N | 한 직원에 대한 다수의 변경 로그 |
| **backups** → **backup_files** | 1 : N | 한 백업 작업이 여러 매핑 레코드 보유 |
| **binary_contents** → **backup_files** | 1 : N | 하나의 파일이 여러 백업에 포함될 수 있음 |
| **backups** ↔ **binary_contents** | N : M *(via `backup_files`)* | 다대다 관계를 조인 테이블로 분리 |

> `backups.file_id` 는 백업을 직접 가리키는 *선택* FK이며,  
> 실제 백업에 포함된 개별 파일들은 `backup_files` 조인 테이블 통해 관리.

### 연관관계 매핑 표
![image](https://github.com/user-attachments/assets/ba64d898-f95d-4404-843f-955dc1bb82da)


### 🔹 주요 제약 조건 요약

- `employees.dept_id`  
  → 외래키, `ON DELETE RESTRICT`: 부서 삭제 불가

- `employees.profile_image_id`, `backups.file_id`  
  → 외래키, `Nullable`, `ON DELETE SET NULL`

- `change_logs.emp_id`  
  → 외래키, `ON DELETE CASCADE`: 직원 삭제 시 로그 자동 삭제

- 고유 제약 조건 (UNIQUE)  
  → `departments.name`, `employees.emp_number` 중복 불가


### 🔹 도메인 클래스 다이어그램 설명

본 다이어그램은 직원 관리, 부서 관리, 파일 백업 및 변경 이력 추적 시스템의 **핵심 도메인 모델 클래스 구조**를 시각화합니다. 각 클래스는 시스템의 주요 개념과 그들 간의 관계를 나타냅니다.

*   **`Department`**: 부서 정보를 관리합니다 (`name`, `description`, `foundationDate`).
*   **`Employee`**: 직원 개별 정보(이름, 이메일, 사번, 입사일 등) 및 상태(`EmployeeStatus`)를 관리합니다. 각 직원은 하나의 `Department`에 소속되며(`departmentId` 참조), 선택적으로 하나의 `BinaryContent`를 프로필 이미지(`profileImageId` 참조)로 가질 수 있습니다 (1:0..1 관계).
*   **`BinaryContent`**: 파일 데이터(파일명 `fileName`, 크기 `size`, 타입 `contentType`, 생성일시 `createdAt` - *Added based on ERD*)를 나타냅니다. 주로 직원 프로필 이미지나 백업 파일 메타데이터 저장에 사용됩니다.
*   **`Backup`**: 시스템 데이터 백업 작업 이력(`worker`, `status`, `startedAt`, `endedAt`, `createdAt`)을 관리합니다. 각 백업은 여러 개의 관련 `BinaryContent` 파일(`backupFiles` 컬렉션 참조)을 가질 수 있으며 (N:M 관계, 단방향 탐색), `BackupStatus`로 현재 상태를 나타냅니다.
*   **`ChangeLog`**: 직원 정보 변경 이력(`type`, `employeeId`, `beforeValue`, `afterValue`, `memo`, `ipAddress`, `createdAt`)을 기록합니다. 각 로그는 특정 `Employee`(`employeeId` 참조)와 연결되며(1:N 관계), `ChangeLogType`으로 변경 유형을 분류합니다.

---

*이미지*
![image](https://github.com/user-attachments/assets/fb9fd343-9ec8-43c0-a8dd-eb9b2700f2b8)

---

### 🔹 Enum (열거형) 구조 요약

클래스 다이어그램에서 `<<Enumeration>>` 스테레오타입으로 표시된 클래스들은 미리 정의된 상수 값들의 집합을 나타냅니다.

*   **`EmployeeStatus`**: 직원의 재직 상태 (`ACTIVE`, `INACTIVE`, `RESIGNED`)
*   **`ChangeLogType`**: 직원 정보 변경 유형 (`CREATE_EMPLOYEE`, `UPDATE_EMPLOYEE`, `DELETE_EMPLOYEE`)
*   **`BackupStatus`**: 백업 작업의 진행 상태 (`STARTED`, `COMPLETED`, `FAILED`)

### 🔹 주요 관계 요약

*   **`Department` - `Employee`**: **1:N 관계**. 하나의 부서에는 여러 명의 직원이 소속될 수 있습니다. (`Employee`가 `departmentId`를 가짐)
*   **`Employee` - `BinaryContent` (Profile Image)**: **1:0..1 관계**. 직원은 프로필 이미지를 가지거나 가지지 않을 수 있습니다. (`Employee`가 `profileImageId`를 가짐)
*   **`Employee` - `ChangeLog`**: **1:N 관계**. 한 명의 직원에 대해 여러 변경 이력 로그가 생성될 수 있습니다. (`ChangeLog`가 `employeeId`를 가짐)
*   **`Backup` - `BinaryContent` (Backup Files)**: **N:M 관계** (다이어그램상 `Backup` → `BinaryContent` 단방향 탐색). 하나의 백업은 여러 개의 파일을 포함할 수 있고, (이론적으로) 하나의 파일은 여러 백업에 포함될 수 있습니다. 이는 `Backup` 클래스의 `backupFiles` 컬렉션(`List<BinaryContent>`)을 통해 표현됩니다.
*   **Enum 사용**: `Employee`, `ChangeLog`, `Backup` 클래스는 각각 `EmployeeStatus`, `ChangeLogType`, `BackupStatus` Enum을 사용하여 객체의 상태나 타입을 명확하게 나타냅니다 (`uses` 관계).

### 🔹 공통 상속 구조 (BaseEntity 구조)

각 테이블은 공통의 엔티티 상속 구조를 따릅니다.

- `BaseEntity`  
  → 모든 엔티티에 공통으로 적용되는 `id`, `createdAt` 속성 포함  

- `BaseUpdatableEntity`  
  → 수정 가능한 엔티티에 대해 `updatedAt` 속성 추가  

| 상속 계층 | 설명 |
|-----------|------|
| `BaseEntity` | ID와 생성시간을 모든 테이블에 공통 적용 |
| `BaseUpdatableEntity` | 수정시간이 필요한 테이블(`Employee`, `ChangeLog`, `Backup`, `Department`)에 적용 |
| `BinaryContent` | 수정 시간 필요 없음 → `BaseEntity`만 상속 |
![image](https://github.com/user-attachments/assets/f0b7e132-bad3-4f73-9f69-5e130323e03d)






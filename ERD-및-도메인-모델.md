## ✅ ERD 설명 문서

---
\[데이터 사전 설계 링크]\(https://www.notion.so/1dcce1d52036809ebf1de2627e43e2d2)
---
\[ERD 다이어그램 및 연관관계 링크]\(https://www.notion.so/ERD-1dcce1d5203680d08fcec2808b18a266)
---
\[클래스 다이어그램 링크]\(https://www.notion.so/1ddce1d52036808d85d5c6456285e50d)
---

### 🔹 ERD 개요

> 본 ERD는 **사내 직원 관리 및 데이터 백업 시스템**의 주요 테이블과 관계를 설계한 데이터베이스 구조입니다.
> 각 엔티티 간의 관계와 데이터 흐름을 통해 부서, 직원, 프로필 이미지, 변경 이력, 백업 작업 및 관련 파일 정보까지 통합적으로 관리할 수 있도록 구성되었습니다.

---

### ERD 요약

| 테이블                 | 주요 컬럼                                                                                             | 목적                                    |
| :--------------------- | :---------------------------------------------------------------------------------------------------- | :-------------------------------------- |
| **departments** | `id`(PK), `name`(UK), `description`, `foundation_date`                                                | 부서 기본 정보 관리                     |
| **employees** | `id`(PK), `name`, `email`, `emp_number`(UK), `dept_id`(FK), `position`, `status`, `profile_image_id`(FK) | 직원 기본 정보, 소속 부서 및 프로필 이미지 |
| **binary_contents** | `id`(PK), `file_name`, `size`, `content_type`                                                         | 프로필 이미지, 백업 파일 등 바이너리 데이터 메타 정보 |
| **change_logs** | `id`(PK), `type`, `emp_id`(FK), `memo`, `ip_address`                                                     | 직원 정보 변경 이력 요약                |
| **change_log_details** | `id`(PK), `change_log_id`(FK), `property_name`, `before_value`, `after_value`                           | 직원 정보 변경 상세 내역                |
| **backups** | `id`(PK), `worker`, `status`, `started_at`, `ended_at`                                                  | 백업 작업 실행 이력 관리                |
| **backup_files** | `backup_id`(PK, FK), `binary_content_id`(PK, FK)                                                        | 백업 작업과 실제 파일 간의 매핑 정보 (N:N 조인 테이블) |

---

### 관계

| From → To                      | 카디널리티   | 설명                                                         |
| :----------------------------- | :----------- | :----------------------------------------------------------- |
| `departments` → `employees`        | 1 : N        | 한 부서에 여러 직원이 소속될 수 있음                         |
| `employees` → `binary_contents`  | 1 : 0..1     | 직원은 프로필 이미지를 선택적으로 가질 수 있음               |
| `employees` → `change_logs`      | 1 : N        | 한 직원에 대해 여러 변경 로그가 기록될 수 있음               |
| `change_logs` → `change_log_details`| 1 : N        | 하나의 변경 로그는 여러 상세 변경 내역을 가질 수 있음        |
| `backups` → `backup_files`       | 1 : N        | 한 백업 작업은 여러 파일 매핑 정보를 포함할 수 있음          |
| `binary_contents` → `backup_files` | 1 : N        | 하나의 파일은 여러 백업에 포함될 수 있음 (매핑 정보 기준)    |
| `backups` ↔ `binary_contents`  | N : M (via `backup_files`) | 백업과 파일 간의 다대다 관계를 조인 테이블로 분리하여 관리 |

---

### 연관관계 매핑 표

| 엔티티 관계                      | 다중성   | 방향성                         | 부모-자식 관계                                | 연관 관계의 주인     |
| :------------------------------- | :------- | :----------------------------- | :-------------------------------------------- | :------------------- |
| `departments`<br>`employees`      | 1:N      | `employees` → `departments`   | 부모: `departments` /<br>자식: `employees`     | `employees`          |
| `employees`<br>`binary_contents` | 1:0..1   | `employees` → `binary_contents`| 부모: `binary_contents` /<br>자식: `employees` | `employees`          |
| `employees`<br>`change_logs`      | 1:N      | `change_logs` → `employees`   | 부모: `employees` /<br>자식: `change_logs`      | `change_logs`        |
| `change_logs`<br>`change_log_details` | 1:N      | `change_log_details` → `change_logs` | 부모: `change_logs` /<br>자식: `change_log_details` | `change_log_details` |
| `backups`<br>`backup_files`       | 1:N      | `backup_files` → `backups`    | 부모: `backups` /<br>자식: `backup_files`       | `backup_files`       |
| `binary_contents`<br>`backup_files` | 1:N      | `backup_files` → `binary_contents` | 부모: `binary_contents` /<br>자식: `backup_files` | `backup_files`       |

---

### 🔹 주요 제약 조건 요약

* **외래 키 (Foreign Key) 제약 조건:**
    * `employees.dept_id`: `departments.id` 참조, `ON DELETE RESTRICT` (소속된 직원이 있는 부서는 삭제 불가)
    * `employees.profile_image_id`: `binary_contents.id` 참조, `Nullable`, `ON DELETE SET NULL` (참조하는 파일 삭제 시 직원의 프로필 이미지 ID를 NULL로 설정)
    * `change_logs.emp_id`: `employees.id` 참조, `ON DELETE CASCADE` (직원 삭제 시 해당 직원의 모든 변경 로그 자동 삭제)
    * `change_log_details.change_log_id`: `change_logs.id` 참조, `ON DELETE CASCADE` (변경 로그 삭제 시 해당 로그의 모든 상세 내역 자동 삭제)
    * `backup_files.backup_id`: `backups.id` 참조 (삭제 옵션은 기본값 또는 RESTRICT 가정)
    * `backup_files.binary_content_id`: `binary_contents.id` 참조 (삭제 옵션은 기본값 또는 RESTRICT 가정)

* **고유 제약 조건 (UNIQUE):**
    * `departments.name`: 부서 이름은 고유해야 함.
    * `employees.emp_number`: 사원 번호는 고유해야 함.

### 🔹 도메인 클래스 다이어그램


*   **`Department`**: 부서 정보를 관리합니다 (`name`, `description`, `foundationDate`).
*   **`Employee`**: 직원 개별 정보(이름, 이메일, 사번, 입사일 등) 및 상태(`EmployeeStatus`)를 관리합니다. 각 직원은 하나의 `Department`에 소속되며(`departmentId` 참조), 선택적으로 하나의 `BinaryContent`를 프로필 이미지(`profileImageId` 참조)로 가질 수 있습니다 (1:0..1 관계).
*   **`BinaryContent`**: 파일 데이터(파일명 `fileName`, 크기 `size`, 타입 `contentType`, 생성일시 `createdAt` - *Added based on ERD*)를 나타냅니다. 주로 직원 프로필 이미지나 백업 파일 메타데이터 저장에 사용됩니다.
*   **`Backup`**: 시스템 데이터 백업 작업 이력(`worker`, `status`, `startedAt`, `endedAt`, `createdAt`)을 관리합니다. 각 백업은 여러 개의 관련 `BinaryContent` 파일(`backupFiles` 컬렉션 참조)을 가질 수 있으며 (N:M 관계, 단방향 탐색), `BackupStatus`로 현재 상태를 나타냅니다.
*   **`ChangeLog`**: 직원 정보 변경 이력(`type`, `employeeId`, `beforeValue`, `afterValue`, `memo`, `ipAddress`, `createdAt`)을 기록합니다. 각 로그는 특정 `Employee`(`employeeId` 참조)와 연결되며(1:N 관계), `ChangeLogType`으로 변경 유형을 분류합니다.

---

*이미지*
![image](https://github.com/user-attachments/assets/7085787a-3e09-47af-8230-c621de8ea820)

---

### 🔹 Enum (열거형) 구조 요약

클래스 다이어그램에서 `<<Enumeration>>` 스테레오타입으로 ENUM임을 명시합니다.

*   **`EmployeeStatus`**: 직원의 재직 상태 (`ACTIVE`, `INACTIVE`, `RESIGNED`)
*   **`ChangeLogType`**: 직원 정보 변경 유형 (`CREATE_EMPLOYEE`, `UPDATE_EMPLOYEE`, `DELETE_EMPLOYEE`)
*   **`BackupStatus`**: 백업 작업의 진행 상태 (`STARTED`, `COMPLETED`, `FAILED`)

### 🔹 주요 관계 요약

*   **`Department` - `Employee`**: **1:N 관계**. 하나의 부서에는 여러 명의 직원이 소속될 수 있습니다. (`Employee`가 `departmentId`를 가짐)
*   **`Employee` - `BinaryContent` (Profile Image)**: **1:0..1 관계**. 직원은 프로필 이미지를 가지거나 가지지 않을 수 있습니다. (`Employee`가 `profileImageId`를 가짐)
*   **`Employee` - `ChangeLog`**: **1:N 관계**. 한 명의 직원에 대해 여러 변경 이력 로그가 생성될 수 있습니다. (`ChangeLog`가 `employeeId`를 가짐)
*   **`Backup` - `BinaryContent` (Backup Files)**: **N:M 관계**  하나의 백업은 여러 개의 파일을 포함할 수 있고, 하나의 파일은 여러 백업에 포함될 수 있습니다. 이는 `Backup` 클래스의 `backupFiles` 컬렉션(`List<BinaryContent>`)을 통해 표현됩니다.
*   **Enum 사용**: `Employee`, `ChangeLog`, `Backup` 클래스는 각각 `EmployeeStatus`, `ChangeLogType`, `BackupStatus` Enum을 사용하여 객체의 상태나 타입을 명확하게 나타냅니다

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
![image](https://github.com/user-attachments/assets/034005ea-4c28-454e-bff7-7dd224f00e56)







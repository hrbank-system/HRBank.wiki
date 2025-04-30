## ✅ ERD 설명 문서

### [데이터 사전 설계 링크](https://awesome-print-d4d.notion.site/1dcce1d52036809ebf1de2627e43e2d2)
### [ERD 다이어그램 및 연관관계 링크](https://awesome-print-d4d.notion.site/ERD-1dcce1d5203680d08fcec2808b18a266)
### [클래스 다이어그램 링크](https://awesome-print-d4d.notion.site/1ddce1d52036808d85d5c6456285e50d)
---

### 🔹 ERD 개요

> 본 ERD는 **사내 직원 관리 및 데이터 백업 시스템**의 주요 테이블과 관계를 설계한 데이터베이스 구조입니다.
> 각 엔티티 간의 관계와 데이터 흐름을 통해 부서, 직원, 프로필 이미지, 변경 이력, 백업 작업 및 관련 파일 정보까지 통합적으로 관리할 수 있도록 구성되었습니다.

---

### ERD 요약
### ERD 요약

| 테이블                 | 주요 컬럼                                                                                                                                | 목적                                                  |
| :--------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------- |
| **departments**        | `id`(PK), `name`(UK), `description`, `foundation_date`, `created_at`, `updated_at`                                                       | 부서 기본 정보 관리                                   |
| **employees**          | `id`(PK), `name`, `email`(UK), `emp_number`(UK), `dept_id`(FK), `position`, `hire_date`, `status`, `profile_image_id`(FK, UK), `created_at`, `updated_at` | 직원 기본 정보, 소속 부서 및 프로필 이미지 관리         |
| **binary_contents**    | `id`(PK), `file_name`, `size`, `content_type`, `created_at`                                                                             | 바이너리 데이터(프로필 이미지, 백업 대상 파일 등) 메타 정보 |
| **change_logs**        | `id`(PK), `type`, `employee_number`(FK), `memo`, `ip_address`, `created_at`, `updated_at`                                                 | 직원 정보 변경 이력 요약                              |
| **change_log_details** | `id`(PK), `change_log_id`(FK), `property_name`, `before_value`, `after_value`, `created_at`, `updated_at`                                    | 직원 정보 변경 상세 내역 관리                         |
| **back_ups**           | `id`(PK), `binary_content_id`(FK), `worker`, `status`, `started_at`, `ended_at`, `created_at`                                                | 특정 바이너리 콘텐츠에 대한 백업 작업 실행 이력 관리      |

*참고: `employees.profile_image_id`는 관계 표기(`||`)에 따라 UNIQUE 제약 조건(UK)이 필요합니다.*

---

### 관계

| From → To                   | 카디널리티   | 설명                                                            |
| :-------------------------- | :----------- | :-------------------------------------------------------------- |
| `departments` → `employees`     | 1 : N (0..*) | 한 부서에 여러 직원이 소속될 수 있음 (직원은 반드시 한 부서 소속)   |
| `employees` → `binary_contents` | 1 : 0..1     | 직원은 프로필 이미지를 없거나 하나만 가질 수 있음 (이미지는 한 직원만 사용) |
| `employees` → `change_logs`     | 1 : N (0..*) | 한 직원에 대해 여러 변경 로그가 기록될 수 있음 (로그는 특정 직원 하나에 속함) |
| `change_logs` → `change_log_details`| 1 : N (0..*) | 하나의 변경 로그는 여러 상세 변경 내역을 가질 수 있음           |
| `binary_contents` → `back_ups`  | 1 : N (0..*) | 하나의 바이너리 콘텐츠는 여러 번 백업될 수 있음 (백업은 특정 파일 하나에 대한 것임) |

---

### 연관관계 매핑 표

| 엔티티 관계                      | 다중성   | 방향성                         | 부모-자식 관계                                | 연관 관계의 주인     |
| :------------------------------- | :------- | :----------------------------- | :-------------------------------------------- | :------------------- |
| `departments`<br>`employees`      | 1:N      | `employees` → `departments`   | 부모: `departments` /<br>자식: `employees`     | `employees`          |
| `employees`<br>`binary_contents` | 1:0..1   | `employees` → `binary_contents`| 부모: `binary_contents` /<br>자식: `employees` | `employees`          |
| `employees`<br>`change_logs`      | 1:N      | `change_logs` → `employees`   | 부모: `employees` /<br>자식: `change_logs`      | `change_logs`        |
| `change_logs`<br>`change_log_details` | 1:N      | `change_log_details` → `change_logs` | 부모: `change_logs` /<br>자식: `change_log_details` | `change_log_details` |
| `binary_contents`<br>`back_ups` | 1:N      | `back_ups` → `binary_contents` | 부모: `binary_contents` /<br>자식: `back_ups`    | `back_ups`           |

---

### 🔹 주요 제약 조건 요약

*   **외래 키 (Foreign Key) 제약 조건:**
    *   `employees.dept_id`: `departments.id` 참조 (`NOT NULL`), `ON DELETE RESTRICT` (일반적)
    *   `employees.profile_image_id`: `binary_contents.id` 참조 (`Nullable`, `UNIQUE`), `ON DELETE SET NULL`
    *   `change_logs.employee_number`: `employees.emp_number` 참조 (`NOT NULL`), `ON DELETE CASCADE` 
    *   `change_log_details.change_log_id`: `change_logs.id` 참조 (`NOT NULL`), `ON DELETE CASCADE`
    *   `back_ups.binary_content_id`: `binary_contents.id` 참조 (`NOT NULL`), `ON DELETE RESTRICT`

*   **고유 제약 조건 (UNIQUE):**
    *   `departments.name`
    *   `employees.email`
    *   `employees.emp_number`

![image](https://github.com/user-attachments/assets/7085787a-3e09-47af-8230-c621de8ea820)

---

### 🔹 Enum (열거형) 구조 요약

클래스 다이어그램에서 `<<Enumeration>>` 스테레오타입으로 ENUM임을 명시합니다.

*   **`EmployeeStatus`**: 직원의 재직 상태 (`ACTIVE`, `INACTIVE`, `RESIGNED`)
*   **`ChangeLogType`**: 직원 정보 변경 유형 (`CREATE_EMPLOYEE`, `UPDATE_EMPLOYEE`, `DELETE_EMPLOYEE`)
*   **`BackupStatus`**: 백업 작업의 진행 상태 (`STARTED`, `COMPLETED`, `FAILED`)
### 🔹 주요 관계 요약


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
![image](https://github.com/user-attachments/assets/765d0b9c-a60a-4a93-8b00-f1843c8ba767)







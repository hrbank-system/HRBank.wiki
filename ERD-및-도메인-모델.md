
## ✅ ERD 설명 문서

---[데이터 사전 설계 링크](https://www.notion.so/1dcce1d52036809ebf1de2627e43e2d2)
---[ERD 다이어그램 및 연관관계 링크](https://www.notion.so/ERD-1dcce1d5203680d08fcec2808b18a266)
---[클래스 다이어그램 링크](https://www.notion.so/1ddce1d52036808d85d5c6456285e50d)
### 🔹 ERD 개요

> 본 ERD는 **사내 직원 관리 및 데이터 백업 시스템**의 주요 테이블과 관계를 설계한 데이터베이스 구조입니다.  
> 각 엔티티 간의 관계와 데이터 흐름을 통해 사용자, 부서, 변경 이력, 파일, 백업 정보까지 통합적으로 관리할 수 있도록 구성되었습니다.

---

### 🔹 주요 엔티티 설명

| 테이블명 | 설명 |
|----------|------|
| `departments` | 부서 정보를 관리 (이름, 설립일 등) |
| `employees` | 직원 정보 저장, 부서 및 프로필 이미지 참조 |
| `change_logs` | 직원 정보 변경 이력 기록 (이전값/변경값 등) |
| `binary_contents` | 파일 데이터 저장 (이미지, 백업 등) |
| `backups` | 백업 수행 이력 저장 (백업 시간, 파일 등) |

## ERD 다이어그램
![image](https://github.com/user-attachments/assets/95c42ec8-65bd-4b1f-a353-d308fabfa59c)


### 🔹 엔티티 간 관계 설명

- `departments` 1:N `employees`  
  → 한 부서에 여러 직원이 소속

- `employees` 1:0..1 `binary_contents`  
  → 한 명의 직원은 선택적으로 프로필 이미지를 가질 수 있음

- `employees` 1:N `change_logs`  
  → 한 명의 직원이 여러 번 정보 변경 가능

- `backups` 1:N `binary_contents`  
  → 하나의 백업은 하나의 파일을 참조

### 연관관계 매핑 표
![image](https://github.com/user-attachments/assets/aed6aa7f-0550-44bc-ac47-c83e6d706e75)


### 🔹 주요 제약 조건 요약

- `employees.dept_id`  
  → 외래키, `ON DELETE RESTRICT`: 부서 삭제 불가

- `employees.profile_image_id`, `backups.file_id`  
  → 외래키, `Nullable`, `ON DELETE SET NULL`

- `change_logs.emp_id`  
  → 외래키, `ON DELETE CASCADE`: 직원 삭제 시 로그 자동 삭제

- 고유 제약 조건 (UNIQUE)  
  → `departments.name`, `employees.emp_number` 중복 불가


### 🔹 데이터 흐름 예시 시나리오

1. 부서를 `departments` 테이블에 등록  
2. 직원을 `employees` 테이블에 등록하면서 부서 연결  
3. `binary_contents`에 이미지 저장 후, 해당 ID를 직원의 `profile_image_id`로 참조  
4. 직원 정보가 변경될 경우 `change_logs`에 기록  
5. 백업 수행 시, `backups` 테이블에 작업 내용 기록 → `binary_contents`에 백업 파일 저장

### 🔹 도메인 클래스 다이어그램

본 다이어그램은 직원 관리, 부서 관리, 파일 백업 및 변경 이력 추적 시스템을 위한 **도메인 모델 클래스 구조**를 보여줍니다.

- **Department**: 부서 정보 관리 (이름, 설명, 설립일)
- **Employee**: 직원 개별 정보 및 상태 관리. 부서, 프로필 이미지와 연결
- **BinaryContent**: 프로필 이미지 및 백업 파일 저장소 역할 (파일 이름, 크기 등)
- **Backup**: 백업 이력 관리, 백업 상태와 파일 연결
- **ChangeLog**: 직원 정보 변경 내역 기록. 변경 전후 값 및 IP 등 포함

## 클래스 다이어그램
![image](https://github.com/user-attachments/assets/89bcd752-d401-4c02-9096-b939c2fca20b)


### 🔹 Enum 구조 요약

- `EmployeeStatus`: 직원 상태 (`ACTIVE`, `INACTIVE`, `RESIGNED`)
- `ChangeLogType`: 로그 구분 (`CREATE_EMPLOYEE`, `UPDATE_EMPLOYEE`, `DELETE_EMPLOYEE`)
- `BackupStatus`: 백업 상태 (`STARTED`, `COMPLETED`, `FAILED`)

### 🔹 관계 정리

- `Employee`는 `Department`에 소속됨  
- `Employee`는 `BinaryContent`를 프로필 이미지로 참조  
- `ChangeLog`는 직원 변경 이력을 기록하며, `ChangeLogType`을 사용  
- `Backup`은 `BinaryContent` 파일을 참조하며, `BackupStatus`를 가짐  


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






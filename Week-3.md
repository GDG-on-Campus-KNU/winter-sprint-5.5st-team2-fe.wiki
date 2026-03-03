📍 Week 3: 서비스 고도화 및 어드민 관리 시스템 구축  
사용자 편의를 위한 마이페이지 기능을 강화하고, 서비스 운영의 핵심인 관리자 전용 상품 관리(CRUD) 시스템을 완성했습니다.

<div>
와이어프레임
<img alt="week3" src="https://github.com/user-attachments/assets/1a280c0a-cfc9-47b3-9b9c-9ecda31bc8dc" />

GUI
<img alt="week3 (1)" src="https://github.com/user-attachments/assets/b46afa07-7bfa-4188-9ae3-b8f8cf637e99" />
<div>

### 📚 주요 학습 내용
* **Full CRUD**: 데이터의 생성, 조회, 수정, 삭제 사이클 완전 구현
* **Auth Guard**: 사용자 권한에 따른 라우팅 접근 제어 (Admin Check)

---

### ✨ 핵심 기능 구현 내용
#### 1️⃣ 개인화 서비스 (My Page)
- **주문/쿠폰 관리**: 기간별 주문 내역 필터링 및 쿠폰 상태별(사용 가능/완료) 탭 구분.

#### 2️⃣ 관리자 전용 상품 대시보드 (/admin/products)
- **데이터 그리드**: 등록상품 리스트 업 및 페이지네이션을 포함한 전체 상품 등록/수정 관리.  

#### 3️⃣ 수정 시스템
- **컴포넌트 재사용**: 등록과 수정 UI를 하나의 `ProductForm`으로 설계하여 코드 중복 제거.

---
### 💻 개인회고 
- 김재민 : 
- 최연우 :
- 조은비 : 이번 주차는 admin의 마이페이지 개발을 담당하였습니다. admin의 상품등록/수정 후의 ux흐름을 자연스럽게 만들고자 노력하였고, localstorage의 admin토큰 문제로 트러블 슈팅을 겪었습니다. 일반 user가 아닌 admin의 페이지를 처음 제작하여 만들면서 많은 공부가 되었습니다.
---
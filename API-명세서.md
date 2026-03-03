# 🚀 Project API Specification

**작성자**: 장성준, 김재광 (2팀 BE)

---

## 🔐 1. 인증 (Auth)

### [POST] 회원가입
- **일반 유저**: `/api/auth/signup/user`
- **관리자**: `/api/auth/signup/admin`
- **Body**: `email`, `password`, `userName`/`store`, `phone`, `address`

### [POST] 로그인/로그아웃
- **로그인**: `/api/auth/login`
  - *Response*: `accessToken`, `refreshToken`, `user` 정보
- **로그아웃**: `/api/auth/logout`

### [POST] 토큰 관리
- **갱신**: `/api/auth/refresh`
  - *Request*: `refreshToken` / *Response*: `accessToken`

### [GET] 사용자 검증
- **내 정보**: `/api/users/me`
- **중복 체크**: `/api/auth/check-email`

---

## 📦 2. 상품 (Products)

### [GET] 상품 목록 및 검색
- **전체 조회**: `/api/products`
- **상품 검색**: `/api/products/search`

### [GET] 상품 상세 정보
- **상세 조회**: `/api/products/{productId}`
- **주요 응답 데이터**:
```json
{
  "id": 9007199254740991,
  "brand": "string",
  "name": "string",
  "price": 1073741824,
  "sizesOptions": ["string"],
  "detailImages": ["string"],
  "rating": 0.1
}  

## 📦 3. 상품(Menus/Products) 도메인

### [GET] 상품 목록 및 검색
- **전체 조회**: `GET /api/products`
- **상품 검색**: `GET /api/products/search`
- **공통 응답**: 상품 ID, 브랜드, 상품명, 가격, 할인율, 재고 현황 등

### [GET] 상품 상세 조회
- **Endpoint**: `GET /api/products/{productId}`
- **상세 데이터**: `sizesOptions`, `detailImages`, `galleryImages`, `rating`, `description` 포함

---

## 🛒 4. 장바구니(Cart) 도메인

### [GET] 장바구니 조회
- **Endpoint**: `GET /api/cart`
- **응답 데이터**: 아이템 리스트(`cartItemId`, `selectedSize`, `quantity`), `subtotal`, `shippingFee`, `total`

### [POST/PATCH] 아이템 관리
- **장바구니 담기**: `POST /api/cart` (필드: `productId`, `quantity`, `selectedSize`)
- **수량/옵션 변경**: `PATCH /api/cart/{cartItemId}` (필드: `quantity`, `selectedSize`)

### [DELETE] 상품 삭제
- **단일 삭제**: `DELETE /api/cart/{cartItemId}`
- **선택 삭제**: `DELETE /api/cart` (Body: `{ "cartItemIds": [3, 4] }`)

---

## 💳 5. 주문/결제(Orders/Checkout) 도메인

### [POST] 주문 생성 및 취소
- **주문 생성**: `POST /api/orders` (Body: `orderItems`, `shippingAddress`, `couponId`)
- **주문 취소**: `POST /api/orders/{orderId}/cancel`

### [GET] 주문 내역 조회
- **전체 목록**: `GET /api/orders` (대표 이미지 및 주문 상태 포함)
- **상세 조회**: `GET /api/orders/{orderId}`

### [POST] 결제 승인
- **Endpoint**: `POST /api/orders/payments/confirm`
- **필수 정보**: `paymentKey`, `orderId`, `amount`

---

## 🎫 6. 쿠폰/혜택

### [GET] 쿠폰 관리
- **내 쿠폰 조회**: `GET /api/coupons/me` (쿠폰명, 할인 유형, 만료일 등)

### [POST] 쿠폰 적용 계산
- **Endpoint**: `POST /api/coupons/{couponId}/apply`
- **응답 데이터**: `totalAmount`, `discountAmount`, `finalAmount` (최종 결제 금액 확인용)
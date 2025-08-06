# 📚 HOLATAJA Wiki

## 🧭 목차

1. [[프로젝트 개요](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)](#프로젝트-개요)
2. [[폴더 구조](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#%ED%8F%B4%EB%8D%94-%EA%B5%AC%EC%A1%B0)](#폴더-구조)
3. [[기능별 상세 설명](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#%EA%B8%B0%EB%8A%A5%EB%B3%84-%EC%83%81%EC%84%B8-%EC%84%A4%EB%AA%85)](#기능별-상세-설명)
4. [[API 명세](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#api-%EB%AA%85%EC%84%B8)](#api-명세)
5. [[DB 스키마](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#db-%EC%8A%A4%ED%82%A4%EB%A7%88)](#db-스키마)
6. [[코드 컨벤션](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98)](#코드-컨벤션)
7. [[Git 전략](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#git-%EC%A0%84%EB%9E%B5)](#git-전략)
8. [[배포 가이드](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#%EB%B0%B0%ED%8F%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)](#배포-가이드)
9. [[FAQ](https://chatgpt.com/g/g-p-68771241bc2c8191ac28c0ca45dd47a3-kibodeu-panmae-syopingmol-peurojegteu/c/689311f3-3fe0-832a-a173-3bd2a5299b4e#faq)](#faq)

---

## 📌 프로젝트 개요

**HOLATAJA**는 타건음을 직접 들어보고, 옵션을 선택하며 나에게 맞는 키보드를 온라인에서 체험하고 구매할 수 있는 커스텀 키보드 쇼핑몰입니다.

* 온라인 타건샵 구현
* 스위치 옵션별 타건음 제공
* 장바구니, 결제, 찜하기, 리뷰/Q\&A 등 전자상거래 필수 기능 포함

---

## 📁 폴더 구조

```bash
src/
├── app/                  # Next.js 라우트
│   ├── products/         # 상품 목록/상세
│   ├── carts/            # 장바구니
│   ├── checkout/         # 결제 페이지
│   └── my/               # 마이페이지
├── components/           # 공통 UI 컴포넌트
├── data/                 # API 호출 (서버 액션 포함)
├── store/                # Zustand 상태 관리
├── types/                # 전역 타입 정의
└── utils/                # 유틸 함수
```

---

## 🧩 기능별 상세 설명

### 🔐 로그인/회원가입

* 이메일, 비밀번호, 휴대폰 등 유효성 검사
* 로그인 시 accessToken을 쿠키에 저장하여 인증 유지
* 로그인 후 유저 이름 표시

### 🛒 장바구니

* 상품 수량 조절, 삭제 기능
* 로그인한 사용자만 이용 가능
* 장바구니에 담긴 상품은 결제 페이지로 이동 가능

### 🧾 결제

* 배송 정보 자동 입력 + 수정 가능
* 결제 수단: 간편 결제, 카드, 무통장입금
* 결제 시 로딩 처리 및 유효성 검사 포함

### 🎧 타건음 기능 (사운드 토글)

* 상품 상세 페이지에서 각 스위치별 타건음을 직접 재생 가능
* 사운드 버튼 클릭 시 audio element로 타건음 재생

### 🧍 마이페이지

* 회원 정보 수정
* 구매 내역 확인
* 찜한 상품 목록
* 나의 Q\&A / 리뷰 내역 관리

### 💬 Q\&A / 리뷰

* 상품별로 Q\&A, 리뷰 작성 가능
* 별점 기반 리뷰, 수정 및 삭제 가능
* 답변이 있는 Q\&A는 클릭 시 펼쳐짐 (Accordion)

---

## 📄 API 명세 (일부 예시)

### GET /products

* 전체 상품 목록 조회

```json
[
  {
    "id": 1,
    "name": "NuPhy Air75",
    "price": 189000,
    "image": "/images/air75.png"
  }
]
```

### POST /orders

* 결제 데이터 저장

```json
{
  "user_id": 1,
  "products": [
    { "product_id": 2, "option": "blue switch", "quantity": 1 }
  ],
  "payment_method": "card",
  "address": "서울시 강남구"
}
```

---

## 🗄 DB 스키마 (Mongoose 기반)

### User

```ts
{
  _id: ObjectId,
  name: string,
  email: string,
  password: string,
  createdAt: Date
}
```

### Product

```ts
{
  _id: ObjectId,
  name: string,
  price: number,
  images: string[],
  category: string,
  options: [
    { type: string, stock: number }
  ],
  soundFiles: string[]
}
```

### Order, Review, QnA, Bookmark 등은 동일한 방식으로 관리

---

## ✍️ 코드 컨벤션

* 변수/함수: camelCase
* 컴포넌트: PascalCase
* 커밋 메시지: Conventional Commits

  * 예: `feat: 타건음 재생 기능 추가`

---

## 🌿 Git 전략

* `main`: 배포 브랜치
* `dev`: 통합 개발 브랜치
* `feature/*`: 기능 단위 브랜치
* PR 시 코드 리뷰 및 스쿼시 머지 사용

# 📚 HOLATAJA Wiki

## 🧭 목차

1. 프로젝트 개요
2. 폴더 구조
3. 기능별 상세 설명
4. API 명세
5. DB 스키마
6. 코드 컨벤션
7. 커밋 컨벤션
8. Git 전략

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
├── app/                    # Next.js 라우트
│   ├── auth/               # 로그인/회원가입
│   ├── products/           # 상품 목록/상세
│   ├── carts/              # 장바구니
│   ├── checkout/           # 결제 페이지
│   └── my/                 # 마이페이지
│   └── components-preview/ # 컴포넌트 프리뷰
├── components/             # 공통 UI 컴포넌트
├── data/                   # API 호출 (서버 액션 포함)
├── store/                  # Zustand 상태 관리
├── types/                  # 전역 타입 정의
└── utils/                  # 유틸 함수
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

### [GET] /api/products/:id

📌 **상품 상세 정보 조회**

- **메서드**: GET  
- **엔드포인트**: `/api/products/:id`  
- **인증**: 선택 (찜 여부 등 유저 정보 포함 시 필요)  
- **설명**: 특정 상품의 상세 정보와 판매자 정보, 리뷰, 북마크 상태 등을 포함한 데이터 반환

---

### ✅ 응답 데이터 구조

```ts
{
  _id: number;
  price: number;
  quantity: number;
  name: string;
  content: string;
  show: boolean;
  active: boolean;
  mainImages: Array<{
    type: 'detail' | 'info';
    originalname: string;
    name: string;
    path: string;
  }>;
  extra: {
    isNew: boolean;
    category: 'BLUE' | 'BROWN' | 'RED' | 'OTHER';
    option: string[];
    description: string;
    'function-tag': string[];
    soundfile: string;
  };
  shippingFees: number;
  seller_id: number;
  buyQuantity: number;
  createdAt: string;
  updatedAt: string;
  seller: {
    _id: number;
    email: string;
    name: string;
    phone: string;
    address: string;
    extra: {
      birthday: string;
      address: Array<{
        id: number;
        name: string;
        value: string;
      }>;
    };
  };
  replies: Array<{
    _id: number;
    rating: number;
    content: string;
    user_id: number;
    user: {
      _id: number;
      name: string;
      image: null;
    };
    createdAt: string;
  }>;
  bookmarks: number;
  myBookmarkId: number;
  options: [];
}
```

---

## 🗄 DB 스키마 (Mongoose 기반)

### 📦 ProductInfo

| 필드명         | 타입                     | 필수 | 설명 |
|----------------|--------------------------|------|------|
| `_id`          | ObjectId                 | ✅   | MongoDB 고유 ID |
| `name`         | string                   | ✅   | 상품명 |
| `price`        | number                   | ✅   | 상품 가격 |
| `quantity`     | number                   | ✅   | 재고 수량 |
| `content`      | string                   | ✅   | 상품 상세 설명 (HTML 포함 가능) |
| `show`         | boolean                  | ✅   | 사용자에게 노출 여부 |
| `active`       | boolean                  | ✅   | 판매 활성 상태 여부 |
| `mainImages`   | object[]                 | ✅   | 이미지 배열 |
| └ `type`       | 'detail' \| 'info'       | ✅   | 이미지 구분 (상세/정보) |
| └ `originalname`| string                  | ✅   | 업로드된 원본 파일명 |
| └ `name`       | string                   | ✅   | 서버 저장 파일명 |
| └ `path`       | string                   | ✅   | 이미지 경로 URL |
| `extra`        | object                   | ✅   | 추가 정보 |
| └ `isNew`      | boolean                  | ✅   | 신상품 여부 |
| └ `category`   | 'BLUE' \| 'BROWN' \| ... | ✅   | 축 종류 |
| └ `option`     | string[]                 | ✅   | 옵션 목록 |
| └ `description`| string                   | ✅   | 상품 설명 |
| └ `function-tag`| string[]                | ✅   | 기능 태그 (방수, 무선 등) |
| └ `soundfile`  | string                   | ❌   | 타건음 파일 URL |
| `shippingFees` | number                   | ✅   | 배송비 |
| `seller_id`    | number                   | ✅   | 판매자 ID (참조용) |
| `buyQuantity`  | number                   | ✅   | 누적 판매량 |
| `createdAt`    | string (Date)            | ✅   | 생성일 |
| `updatedAt`    | string (Date)            | ✅   | 수정일 |
| `seller`       | object                   | ✅   | 판매자 정보 (Populate) |
| └ `email`      | string                   | ✅   | 이메일 |
| └ `name`       | string                   | ✅   | 이름 |
| └ `phone`      | string                   | ✅   | 전화번호 |
| └ `address`    | string                   | ✅   | 주소 |
| └ `extra.birthday` | string               | ✅   | 생년월일 |
| └ `extra.address`  | object[]             | ✅   | 상세 주소 목록 (id, name, value) |
| `replies`      | object[]                 | ✅   | 상품 리뷰 목록 |
| └ `rating`     | number (1~5)             | ✅   | 별점 |
| └ `content`    | string                   | ✅   | 리뷰 내용 |
| └ `user`       | object                   | ✅   | 작성자 정보 |
| `bookmarks`    | number                   | ✅   | 찜 수 |
| `myBookmarkId` | number                   | ✅   | 내 찜 ID (없으면 0) |
| `options`      | array                    | ❌   | 옵션 데이터 (현재 미사용 또는 예정) |

---

## ✍️ 코드 컨벤션

* 변수/함수: camelCase
* 컴포넌트: PascalCase


---

## ✔️ 커밋 컨벤션
  * 예: `feat: 타건음 재생 기능 추가`


| 키워드 | 설명 |
| --- | --- |
| `feat` | 새로운 기능 추가 |
| `asset` | 에셋 추가 및 업데이트 |
| `logic` | 비즈니스 로직 수정 |
| `cont` | 진행중인 작업 |
| `refactor` | 코드 리팩토링 |
| `remove` | 파일 삭제 |
| `rename` | 파일명 수정/이동 |
| `cleanup` | 코드 정리 |
| `style` | UI/Style 추가/수정 |
| `fix` | 버그 수정 |
| `docs` | 문서 추가/수정 |
| `adddep` | 의존성 추가 |
| `remdep` | 의존성 삭제 |
| `conf` | 설정파일 추가/수정 |
| `merge` | 브랜치 합병 |
| `test` | 테스트 |

---

## 🌿 Git 전략

* `main`: 배포 브랜치
* `dev`: 통합 개발 브랜치
* `feature/*`: 기능 단위 브랜치
* PR 시 코드 리뷰 및 스쿼시 머지 사용

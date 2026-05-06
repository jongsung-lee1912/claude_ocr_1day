# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 프로젝트 개요

영수증(JPG/PNG/PDF)을 업로드하면 **Upstage Vision LLM**이 자동으로 파싱·구조화하여 지출 데이터를 관리하는 경량 웹 애플리케이션.  
**1일 스프린트** 기준 MVP 구현 목표. DB 미사용, JSON 파일 기반 저장.

> 상세 요구사항: `PRD_영수증_지출관리앱.md` (v1.3)  
> 기술 개요: `프로그램개요서_영수증_지출관리앱.md` (v1.0)

---

## 목표 디렉토리 구조

```
receipt-tracker/
├── frontend/
│     ├── src/
│     │     ├── pages/          # Dashboard.jsx, UploadPage.jsx, ExpenseDetail.jsx
│     │     ├── components/     # DropZone, ParsePreview, ExpenseCard, SummaryCard, FilterBar, Badge, Modal, Toast
│     │     └── api/
│     │           └── axios.js  # Axios 인스턴스 (VITE_API_BASE_URL 기반)
│     ├── package.json
│     └── vite.config.js
├── backend/
│     ├── main.py               # FastAPI 앱 진입점, CORS 설정, 라우터 등록
│     ├── routers/
│     │     ├── upload.py       # POST /api/upload
│     │     ├── expenses.py     # GET/DELETE/PUT /api/expenses
│     │     └── summary.py      # GET /api/summary
│     ├── services/
│     │     ├── ocr_service.py        # LangChain + Upstage 연동 (이미지→JSON)
│     │     └── storage_service.py    # expenses.json 읽기/쓰기 (load/save/append)
│     ├── data/
│     │     └── expenses.json   # 빈 배열 [] 로 초기화
│     └── requirements.txt
├── vercel.json
├── .env                        # UPSTAGE_API_KEY (이미 존재)
└── CLAUDE.md
```

---

## 개발 명령어

### 백엔드

```bash
# 가상환경 생성 및 패키지 설치
cd backend
python -m venv venv
venv\Scripts\activate          # Windows
pip install -r requirements.txt

# 서버 실행 (http://localhost:8000)
uvicorn main:app --reload

# Swagger UI 확인
# http://localhost:8000/docs
```

### 프론트엔드

```bash
# 패키지 설치 및 개발 서버 실행 (http://localhost:5173)
cd frontend
npm install
npm run dev

# 프로덕션 빌드
npm run build
```

### OCR API 테스트

```bash
curl -X POST http://localhost:8000/api/upload -F "file=@images/01_emart.png"
```

---

## 기술 스택

| 구분 | 기술 |
|------|------|
| 프론트엔드 | React v18+, Vite v5+, TailwindCSS v3+, Axios v1+ |
| 백엔드 | Python FastAPI v0.111+, Uvicorn |
| LLM 오케스트레이션 | LangChain v0.2+, `langchain-upstage` |
| OCR 모델 | Upstage `document-digitization-vision` |
| 이미지 처리 | Pillow, pdf2image |
| 데이터 저장 | JSON 파일 (`backend/data/expenses.json`) |
| 배포 | Vercel (프론트 static-build + 백엔드 서버리스) |

---

## 아키텍처 핵심 사항

### 데이터 흐름

```
브라우저 → POST /api/upload (multipart)
        → ocr_service.parse_receipt()
              → 이미지 전처리 (Base64 인코딩, PDF는 pdf2image로 변환)
              → LangChain Chain: ChatUpstage + PromptTemplate + JsonOutputParser
              → 구조화 JSON 반환
        → storage_service.append_expense() → expenses.json
```

### OCR 서비스 시스템 프롬프트 원칙

LLM에게 JSON만 응답하도록 지시. 카테고리는 `식료품|외식|교통|쇼핑|의료|기타` 중 하나로 제한. 불확실한 필드는 `null` 반환.

### 데이터 영속성 (Vercel 서버리스 제약)

Vercel 환경에서는 컨테이너 재시작 시 파일 시스템이 초기화됨.  
- 백엔드: `VERCEL=1` 환경변수 감지 시 `/tmp/expenses.json` 경로 사용  
- 프론트엔드: `localStorage` 병행 저장으로 클라이언트 영속성 유지

### 환경변수

| 변수명 | 용도 | 설정 위치 |
|--------|------|----------|
| `UPSTAGE_API_KEY` | Upstage API 인증 | `.env` / Vercel 환경변수 |
| `VITE_API_BASE_URL` | 백엔드 API URL | Vercel 환경변수 (빈 값이면 상대경로 사용) |
| `DATA_FILE_PATH` | expenses.json 경로 | Vercel 환경변수 (미설정 시 자동 감지) |

---

## 지출 데이터 JSON 스키마

```json
{
  "id": "uuid-v4-string",
  "created_at": "ISO 8601 UTC",
  "store_name": "string",
  "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM | null",
  "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{ "name": "string", "quantity": int, "unit_price": int, "total_price": int }],
  "subtotal": int,
  "discount": int,
  "tax": int,
  "total_amount": int,
  "payment_method": "string | null",
  "raw_image_path": "string | null"
}
```

---

## API 엔드포인트

| 메서드 | URL | 설명 |
|--------|-----|------|
| POST | `/api/upload` | 영수증 파일 업로드 + OCR 파싱 → UUID 부여 후 JSON 반환 |
| GET | `/api/expenses` | 전체 조회 (`?from=YYYY-MM-DD&to=YYYY-MM-DD` 필터 지원) |
| DELETE | `/api/expenses/{id}` | UUID로 삭제 (없으면 404) |
| PUT | `/api/expenses/{id}` | 부분 업데이트 |
| GET | `/api/summary` | 총합계, 이번달 합계, 카테고리별 통계 (`?month=YYYY-MM`) |

---

## 프론트엔드 라우팅

| 경로 | 페이지 | 핵심 컴포넌트 |
|------|--------|--------------|
| `/` | 메인 대시보드 | SummaryCard, FilterBar, ExpenseCard 그리드 |
| `/upload` | 업로드 | DropZone → ProgressBar → ParsePreview |
| `/expense/:id` | 상세/수정 | ReceiptImage, EditForm, 삭제 Modal |

---

## 바이브 코딩 원칙 (PRD 섹션 13)

1. **완료 기준 먼저**: 구현 전 체크리스트 3~5개를 먼저 작성
2. **신규 기술 조사 우선**: `langchain-upstage`, `pdf2image`, Vercel 서버리스 제약은 `use context7`로 최신 문서 확인 후 구현
3. **버그 분석 후 수정**: 에러 발생 시 원인 분석 → 수정 방향 제안 → 사용자 확인 후 수정

### 알려진 리스크 및 대응

| 리스크 | 대응 |
|--------|------|
| PDF 변환 실패 | Vercel 환경 Poppler 설치 여부 확인, `/tmp` 경로 사용 |
| CORS 오류 | FastAPI `allow_origins` 설정 + Vercel `vercel.json` 라우팅 확인 |
| OCR 파싱 실패 | LLM 응답 JSON 형식 확인, API Key 유효성 확인, 타임아웃 15초 설정 |
| Upstage 응답 지연 | 업로드 후 ParsePreview 노출까지 10초 이내 목표 |

---

## MVP 완료 체크리스트

- [ ] JPG/PNG/PDF 영수증 업로드 → OCR 파싱 → JSON 반환 정상 동작
- [ ] ParsePreview에서 수정 후 저장 → 대시보드 카드 목록 반영
- [ ] 10MB 초과 / 미지원 형식 → 오류 메시지 표시
- [ ] 날짜 범위 필터링 동작
- [ ] 지출 항목 삭제 (Modal 확인 포함)
- [ ] Vercel 배포 URL에서 E2E 전체 흐름 동작

---

## 테스트용 샘플 이미지

`images/` 디렉토리에 다양한 영수증 이미지가 준비되어 있음 (이마트, 스타벅스, CU, 롯데리아, 이케아, 유니클로, CGV, 메가박스, 의료, 택시 등).

### Git Push  작업은 반드시 확인을 받고 처리하세요
### Source Code가 변경되거나 라이브러리 버전이 변경되면 반드시 PRD_영수증_지출관리앱.md 문서에 해당 내용을 반영하고, @PRD_영수증_지출관리앱.md 문서에서 완료 기준를 확인하여 현재까지 완료된 내용을 기준으로 Check Box에 완료된 사항들을 모두 체크 표시하세요. 
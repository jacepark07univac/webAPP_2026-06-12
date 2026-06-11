[README (9).md](https://github.com/user-attachments/files/28845389/README.9.md)
# webAPP_2026-06-12# FormulaX — 수식 변환기

수식 이미지나 텍스트를 붙여넣으면 원하는 형식의 코드로 즉시 변환해주는 웹앱입니다.
설치 없이 HTML 파일 하나로 실행됩니다.

---

## 시작하기

1. `formula-converter.html` 파일을 브라우저로 열기
2. [Google AI Studio](https://aistudio.google.com/apikey)에서 Gemini API 키 발급
3. 우측 상단 입력창에 API 키 붙여넣기
4. 수식 입력 후 **변환** 버튼 클릭 (또는 `Ctrl + Enter`)

> 별도 설치 불필요 — 라이브러리, 서버, 패키지 전부 필요 없습니다.

---

## 지원 변환 형식

| 형식 | 설명 |
|------|------|
| 🟦 한컴오피스 한글 (HWP) | HWP 수식 편집기 전용 스크립트 |
| 🟧 MS 워드 (DOCX) | Word 수식 편집기 호환 UnicodeMath |
| 🟩 LaTeX | Overleaf · 학술 논문용 표준 LaTeX |
| ⬛ 노션 / 마크다운 | KaTeX 기반 `$...$` · `$$...$$` |
| 🟨 MathType | Insert TeX 다이얼로그에 바로 붙여넣기 |

---

## 주요 기능

**입력 방식**
- 텍스트 직접 입력
- 수식 이미지 드래그앤드롭 또는 클릭 업로드
- `Ctrl+V` — 화면 캡처 이미지 바로 붙여넣기

**히스토리**
- 변환할 때마다 자동 저장 (최대 100개, 브라우저 localStorage)
- 항목별 복사 / 불러오기 / 삭제
- 우측 상단 시계 아이콘으로 패널 열기·닫기

**배치 처리**
- 이미지 여러 장을 한 번에 선택해 순차 변환
- 진행 상황 실시간 표시 (파일명 + n/전체)
- 결과는 히스토리에 자동 적재

**기타**
- 다크 / 라이트 모드 전환
- 키 컬러: 검정 · 파랑 · 흰색

---

## 기술 스택

- HTML / CSS / JavaScript (단일 파일, 프레임워크 없음)
- [Gemini 2.5 Flash API](https://ai.google.dev/) — 텍스트 및 이미지(Vision) 변환
- localStorage — 히스토리 영속 저장

---

## 파일 구조

```
formula-converter.html   ← 전부 이 파일 하나
README.md
```

---

## 주의사항

- API 키는 브라우저에서 직접 Gemini API로 전송됩니다. 공용 PC에서 사용 시 키 노출에 주의하세요.
- Gemini API 무료 티어는 분당 요청 한도가 있습니다. 배치 처리 시 429 오류가 발생하면 잠시 후 재시도하세요.

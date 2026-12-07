## 박준영 · AI 개발자

챗봇, LLM 애플리케이션, AI 에이전트를 만들고 배포합니다.
숫자와 안전 판단은 코드와 규칙에 맡기고, LLM에는 이해와 설명을 맡기는 구조를 좋아합니다.
지금은 도면 검색 엔진 CAD Vision을 v6로 올리고 있습니다. 모델을 다시 골랐고, 새로 디자인한 대시보드를 코드에 옮기는 중입니다.

🔗 **Portfolio** · https://junyeong-portfolio-one.vercel.app

### Now building · CAD Vision v6

부품명이나 이미지, 도면 파일로 산업 도면을 찾는 검색 엔진입니다. 이미지·텍스트·구조 세 채널의 점수를 합쳐 순위를 매기고(OpenCLIP, arctic-embed와 리랭커, DXF 그래프의 GIN), FastAPI와 Next.js로 묶었습니다.

v6에서는 라이선스를 따져 모델을 다시 골랐습니다. AGPL인 YOLO를 빼고 영역 탐지는 D-FINE S(Apache-2.0)로, 분류는 이미지 임베딩 위 선형 헤드로 바꿨습니다. 탐지기·텍스트 모델·구조 인코더는 기준선을 먼저 재고 채택 규칙을 적어 둔 뒤 정했습니다. DINOv3로 바꾸려던 이미지 인코더는 측정에서 OpenCLIP을 넘지 못해 그대로 뒀습니다. 수치는 합성 도면과 특허 글에서 잰 것이고 실제 도면으로는 아직 재지 못했습니다. 라이선스를 확인하지 못한 항목도 문서에 남겨 두었습니다.

대시보드는 여섯 화면(대시보드·등록·검색·분석·뷰어·도구)을 새로 디자인했고 코드에 옮기는 중입니다. 아래 그림은 디자인 샘플이고 값은 예시입니다.

<img src="assets/cad-vision-dashboard.png" alt="CAD Vision 새 대시보드 디자인 샘플: 현황, 도면 탐색기, 분류 분포, 미리보기 (값은 예시)" width="820">

v6 모델 교체는 공개 저장소 main에 올렸고, 새 대시보드는 아직 로컬 브랜치에 있습니다. [상세](https://junyeong-portfolio-one.vercel.app/projects/cad-vision/) · [코드](https://github.com/HorangEe02/Project_yeong/tree/main/01_CAD)

### Experience

- **주주팩토리 · 대표 (개인사업자)** (2022.08 ~ 2025.08): 경산 대추 디저트 ‘대추 마들렌’을 기획하고 판매한 1인 식품 창업. 소비자 인식 설문과 SNS 반응 데이터로 제품 방향과 홍보 메시지를 정했고, 이 경험이 데이터 분석과 AI 공부로 이어졌습니다.

### Projects

| 프로젝트 | 내용 | 역할 | 링크 |
|---|---|---|---|
| **CAD Vision** | 이미지·텍스트·구조 3채널로 산업 도면을 찾는 멀티모달 검색 엔진. v6에서 모델을 다시 고르고 대시보드를 새로 디자인 | 개인 (v6 진행 중) | [상세](https://junyeong-portfolio-one.vercel.app/projects/cad-vision/) · [코드](https://github.com/HorangEe02/Project_yeong/tree/main/01_CAD) |
| **헬창지피티** | v1 팀 과제(로컬 LLM 4단계 코칭) → v2 개인 재설계(LangGraph.js 로컬 AI 코치) | v1 팀 (KDT 12기) · v2 개인 (진행 중) | [상세](https://junyeong-portfolio-one.vercel.app/projects/helchanggpt/) · [v1 코드](https://github.com/HorangEe02/KNU_KDT_12th/tree/main/Phase11) |
| **KBO 원정 응원 플래너** | 경기 하나를 고르면 티켓·교통·맛집·숙소·관광을 Gemini Tool Calling 챗봇이 한 번에 구성 | 팀 (KDT 12기) | [코드](https://github.com/HorangEe02/KNU_KDT_12th/tree/main/Phase12) |
| **AJIN Compliance** 🏆 | 직원 649명의 6개 업무를 한 화면에서 처리하는 온프레미스 제조 AI 통합 콘솔 | 팀장 (Backend·LLM Router·Infra) | [코드](https://github.com/HorangEe02/Project_yeong/tree/main/04_AJIN) · [데모](https://ajin-ai-assistant-frontend.vercel.app/showcase) |
| **직장인 점심 추천 AI** | 날씨·영양·팀 선호·음식점 4축 추천 파이프라인 + NLP 7모듈 + RAG 챗봇 | 팀 (KDT 12기) | [코드](https://github.com/HorangEe02/KNU_KDT_12th/tree/main/Phase13%2614) |

### Awards

- 🏆 **2026** KNU×아진산업 제3회 실리 AX 기술전(AX 부문) 인기상 · AJIN Compliance
- 🏆 **2025** 계명대학교 캡스톤디자인 우수상 · 대학생 307명 설문 기반 통계분석

### Tech Stack

| 분야 | 기술 | 써 본 곳 |
|---|---|---|
| **Agent · 오케스트레이션** | `LangGraph` (Python · JS) `LlamaIndex` `Tool Calling` `Multi-Agent` | 헬창지피티 v2 그래프, KBO 플래너 |
| **LLM 런타임 · 모델** | `Ollama` `LM Studio` `llama.cpp` `Gemini API` `Vertex AI` · `Gemma 4` `Qwen 3.5` `EXAONE` `LFM3` `d1-2B` | 로컬 LLM 서빙, 클라우드↔로컬 모델 전환, 용도별 모델 비교·선택 |
| **RAG · 검색** | `ChromaDB` `pgvector` `FAISS` `BM25` 하이브리드 검색 · `bge-m3` `E5` `sentence-transformers` | 근거 문서 기반 답변, 멀티모달 도면 검색, 운동·영양 검색 |
| **평가 · 안전** | 평가 문항 세트와 실행기, 규칙 + 판정 모델 가드, 구조화 출력(JSON 스키마) 검증 | 위기 신호 판정, 금지 답변 점검, 실패 사례 반복 수정 |
| **NLP · Vision** | `PyTorch` `scikit-learn` `KcELECTRA` `PaddleOCR` `YOLO` `OpenCLIP` `GNN` | 감성 분석, 영양제 라벨 OCR, 도면 이미지 검색, 승률 예측 |
| **Backend · Data** | `Python` `FastAPI` `TypeScript` `Node.js` · `PostgreSQL` `SQLite` `Redis` `Supabase` | API 서버, 영양 DB·음식 목록 구축, 사용자 기록 저장 |
| **Frontend · App** | `Next.js` `React` `Tailwind CSS` `TanStack Query` `Three.js` `Leaflet` · `Flutter` `Android (WebView)` · `Astro` | 웹 서비스, 지도·3D 뷰어, 모바일 앱, 이 포트폴리오 |
| **Infra · Deploy** | `Docker` `Docker Compose` `Caddy` `WSL` · `Vercel` `Firebase App Hosting` | 온프레미스 배포, 로컬 모델 서버, 웹 배포 |
| **통계 · 분석** | `R` `SAS` `SQL` `Pandas` `statsmodels` | 통계학 전공, ADsP · SAS 자격 |
| **AI 코딩 도구** | `Claude Code` `Codex` | 설계와 평가 기준은 직접 정하고 구현에 활용 |

### Background

| 기간 | 내용 | 기관 |
|---|---|---|
| 2025.12 ~ 2026.06 | K-Digital Training AI·빅데이터 전문가 양성과정 12기 수료 (976시간) | 경북대학교 데이터융복합연구원 |
| 2020.03 ~ 2026.02 | 통계학과 졸업 | 계명대학교 |
| 2025.06 ~ 2025.08 | Google AI Essentials 수료 (구글코리아·고용노동부 AI 스킬링 프로그램) | Google · Coursera |
| 2025.06 | ADsP 데이터분석 준전문가 취득 | 한국데이터산업진흥원 |
| 2024.07 | SAS Certified Specialist: Base Programming Using SAS 9.4 취득 | SAS Institute |

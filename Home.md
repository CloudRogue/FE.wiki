![프로젝트 이미지](https://private-user-images.githubusercontent.com/132527976/543832399-da856330-2d98-4d21-a01a-44ea2adc7155.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzAwOTM3MjIsIm5iZiI6MTc3MDA5MzQyMiwicGF0aCI6Ii8xMzI1Mjc5NzYvNTQzODMyMzk5LWRhODU2MzMwLTJkOTgtNGQyMS1hMDFhLTQ0ZWEyYWRjNzE1NS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwMjAzJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDIwM1QwNDM3MDJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03MmZjNGI5MDNhYmM1OTc2NGY5YjkyYjExZjA1YzQ1MzJjODQ2MGRiODQ4ZThjNDU0MWZkYWNjMmVlODEzNmExJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.Ub29RMqXW9sP8Fdu_uQ3nPFBf1OfzLwdcB5723zyO2g)

# 1️⃣ 프로젝트 소개
> 🏠 **"당신보다 당신의 집에 더 집착하는, 청년 주거 정책 매칭 서비스"**
복잡한 주거 정책 속에서 사용자의 자격에 딱 맞는 집을 찾아주는 청년 맞춤형 주거 비서 서비스입니다.

### 프로젝트 개요
- **서비스명:** 집착 (Zip-Chak)
- **개발 기간:** 2025.12.18 ~ 2026.01.28
- **타겟:** 복잡한 공고문과 자격 요건으로 인해 주거 지원을 망설이는 모든 무주택 청년
- **핵심 가치:** 정보 접근성 강화, 맞춤형 자격 진단, 지원 프로세스 간소화

### 프로젝트 배경 및 목적
- **정보의 파편화:** LH, SH, 마이홈 등 여러 기관에 흩어진 정보를 한데 모아 번거로움 해소
- **높은 진입장벽:** 수십 페이지의 PDF 공고문을 직접 해석해야 하는 어려움을 해결하고자 함
- **기회 상실 방지:** 복잡한 절차나 일정 관리 부재로 지원 기회를 놓치는 사례를 방지

### 주요 기능(Key Features)
- **맞춤 온보딩 & 프로필:** 9가지 핵심 질문을 통해 개인별 주거 프로필 구축
- **AI 기반 공고 요약:** AI가 PDF 공고문을 분석하여 핵심 정보만 정형 데이터로 제공
- **실시간 자격 진단:** 유저 프로필과 공고 요건을 매칭하여 지원 가능 여부 즉시 판정
- **공고 탐색 및 알림:** 관심 지역/유형별 필터링 및 카카오톡 알림을 통한 일정 관리 지원

# 2️⃣ 주요 기능
### 1. 맞춤형 온보딩 및 프로필 관리
- 주거 프로필 설정: 사용자의 나이, 소득, 자산, 거주 희망 지역 등 9가지 핵심 질문을 통해 개인별 주거 프로필을 생성합니다.
- 데이터 시각화: 입력된 정보를 바탕으로 사용자가 지원 가능한 정책 범위를 직관적으로 보여줍니다.

### 2. AI 기반 공고 정형화 및 요약
- 공고 핵심 정보 추출: 복잡한 PDF 공고문을 AI가 분석하여 지원 자격, 일정, 공급 물량 등 핵심 데이터만 추출해 보여줍니다.
- 사용자 맞춤 요약: 긴 텍스트 대신 사용자가 꼭 알아야 할 정보 위주로 정제된 UI를 제공합니다.

### 3. 실시간 자격 진단 매칭
- 자동 자격 판정: 사용자의 프로필 데이터와 특정 공고의 요건을 실시간으로 대조하여 '지원 가능', '확인 필요', '지원 불가' 여부를 즉시 판정합니다.
- 상세 요건 대조: 소득 기준이나 자산 기준 등 어떤 항목에서 조건이 충족되거나 미달되는지 상세 지표를 제공합니다.

### 4. 공고 탐색 및 스마트 필터링
- 지역/유형별 필터: LH, SH 등 기관별 공고는 물론, 행복주택, 매입임대 등 주거 유형별로 최적화된 필터링 기능을 제공합니다.
- 무한 스크롤(Cursor-based): 많은 양의 공고 데이터를 끊김 없이 탐색할 수 있도록 useInfiniteQuery를 활용한 최적화된 리스트를 제공합니다.

### 5. 지원 관리 및 알림 서비스
- 관심 공고 저장: 마음에 드는 공고를 '좋아요' 하고 마이페이지에서 통합 관리합니다.
- 일정 관리 및 알림: 공고 시작일, 마감일 등 주요 일정을 카카오톡 알림톡과 연동하여 놓치지 않게 도와줍니다.
- 지원 준비물 체크리스트: 각 공고별로 필요한 서류와 절차를 단계별로 안내합니다.

### 6. 어드민(관리자) 전용 기능
- 공고 등록 시스템: 관리자가 새로운 주거 공고를 효율적으로 등록하고, AI 분석 결과를 검토/수정할 수 있는 전용 인터페이스를 포함합니다.

# 3️⃣ 기술 스택

|구분|사용 기술|
|--|--|
|Frontend|NextJs(App Router), TypeScript, Tailwind CSS, StoryBook, SVGR, Zustand(Client State), TanStack Query(Server State), Zod, react-secure-storage, ESLint, Prettier, GitH CI/CD|
|Backend|Java, Python, Spring Boot, JPA, QueryDsl, RAG, PostgreSQL, Redis, MySQL, Docker, ECS, EC2, Nginx, RDS, ElastiCache, ECR, K6|


# 4️⃣ 팀 구성
- **PM**: 김상준
- **Product Design**: 제민주, 양채현
- **Frontend**: 이민제, 이승헌, 진현지
- **Backend**: 안지철, 신수호, 안희건

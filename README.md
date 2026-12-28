# 🙇🏻‍♂️ 안녕하세요, 데이터로 소통하는 사람 김교진입니다!

## 📬 Contact

[jamess0619@gmail.com](mailto:jamess0619@gmail.com) · [jamess0619007@gmail.com](mailto:jamess0619007@gmail.com)

## 🚀 핵심역량

**Data Analysis**　Python, pandas, ANOVA, Tukey’s HSD test<br>
**Machine Learning**　Classification, regression, model evaluation<br>
**Deep Learning**　LSTM-based time series forecasting with TensorFlow<br>
**LLM**　Fine-tuning with LoRA and QLoRA<br>
**STT**　Speech-to-text model fine-tuning<br>
**Data Engineering**　API data collection, cleaning and integrating route and vessel position data, SQL, MySQL<br>
**Mathematics and Statistics**　Linear algebra, calculus, probability, statistics<br>
**Domain Knowledge**　Road and maritime freight, decision-making by shippers, forwarders, and carriers

## 💼 경력별 프로젝트

### 현재 회사 <sub>(2026.07.01 ~ 재직중)</sub>

<details>
<summary><strong>GubiAI Pro MAP</strong> | 산업 도메인 특화 RAG 및 LLM 기반 정비 지원 시스템</summary>

지게차 정비 및 부품 매뉴얼을 기반으로 현장 정비사의 고장 진단, 정비 절차 확인 및 부품 정보 탐색을 지원하는 AI 에이전트를 개발하였습니다. 비정형 데이터의 수집 및 전처리부터 RAG 구축, LLM 미세조정, 에이전트 설계, 성능평가 및 서비스 운영까지 End-to-End AI 시스템을 구축하였습니다.

### 1. Data Engineering & RAG

- 비정형 PDF 내 텍스트, 표, 이미지 및 도면의 계층적 구조와 상호 참조 관계를 보존하는 데이터 파싱 및 전처리 파이프라인 구축
- 정비 매뉴얼과 부품 매뉴얼 간 데이터 매핑 및 PostgreSQL·pgvector 기반 데이터 저장 구조 설계
- Vector Search와 BM25를 결합하고 RRF 기반 검색 결과 통합을 적용한 Hybrid RAG 시스템 구축 및 검색 성능 최적화

### 2. LLM & AI Agent Engineering

- 산업 현장의 비표준 용어 및 전문용어를 고려한 도메인 특화 질의 정규화와 멀티턴 대화 메모리 설계
- 사용자 질의 의도에 따른 매뉴얼 검색, 근거 선별 및 답변 생성을 수행하는 다단계 AI 에이전트 파이프라인 개발
- LLM 환각 방지 및 답변 신뢰성 확보를 위한 출처 검증, 답변 재생성 및 폴백 처리 로직 구현

### 3. LLM Fine-Tuning & Evaluation

- 정비 매뉴얼 원문 및 도메인 특화 질의응답 데이터를 활용한 Continued Pre-Training(CPT) 및 Supervised Fine-Tuning(SFT) 데이터셋 구축
- Gemma 4 26B MoE·31B 모델 기반 Parameter-Efficient Fine-Tuning(PEFT) 기법인 LoRA·QLoRA 미세조정 수행
- ROUGE-L F1, Perplexity 및 근거 페이지 일치율 기반 미세조정 전후 모델 성능 비교·분석
- 실제 정비 업무 시나리오 기반 AI 에이전트 품질 검증 및 외부 시험인증기관 평가 대응

### 4. Multi-Agent Orchestration & Multimodal AI

- 멀티모달 LLM과 메인·하부 에이전트 간 역할 분담을 활용한 전기회로도 자동 분석 하네스 설계 및 개발
- 대형 전기회로도의 영역별 병렬 판독, 결과 병합 및 구역 간 연결 관계 검증을 위한 Multi-Agent Orchestration 구현
- 부품, 단자, 배선 및 전기적 동작 상태의 그래프 기반 데이터 구조화와 자연어 질의에 따른 배선 경로 동적 시각화 개발
- 정비 현장의 사용자 접근성 향상을 위한 STT 기반 음성 질의 시스템 연동 및 음성 모델 비교 연구

### 5. AI Infrastructure & MLOps

- Linux·WSL2 기반 온프레미스 GPU 서버와 RunPod 클라우드 GPU 환경을 활용한 AI 서비스 운영 및 모델 학습·평가 환경 구축
- 복수 GPU 서버를 활용한 모델별 병렬 성능평가 및 학습 산출물 통합 관리
- 모델 실험 관리, 추론 로그 수집, 에이전트별 토큰 사용량 및 처리시간 분석을 통한 AI 시스템 모니터링 체계 구축
- 장시간 AI 작업의 안정적인 실행을 위한 비동기 작업 처리, 체크포인트 기반 장애 복구 및 자동 재시도 로직 구현

### 6. 한국인공지능협회 산업지능화 인증 획득

- 도메인 특화 LLM 미세조정을 통해 근거 페이지 완전일치율 62% → 88% 개선 (Gemma 4 26B LoRA 기준)
- 정답 Perplexity 14.652 → 3.725 개선 (Gemma 4 31B QLoRA 기준)
- 멀티에이전트 기반 전기회로도 판독 및 메타데이터 구축 자동화

</details>

### 전 회사 <sub>(2025.09.01 ~ 2026.06.30)</sub>

*프로젝트 추가 예정*

### 한국무역협회 빅데이터분석과 플랫폼

2024.12.27 ~ 2025.08.27 8개월 과정

#### 1️⃣ [Vehicle Carbon Emission Prediction](https://github.com/KyoJinKim-James/KyoJinKim-Portfolio/tree/main/01_Carbon_Emission_Analysis) <sub>(팀 프로젝트)</sub>
* **내용:** 운송차량별 주행 데이터 기반 탄소 배출량 예측 모델링
* **핵심:** 물류 차량의 효율적인 운영 관리와 ESG 경영을 위한 배출량 시뮬레이션 구현

#### 2️⃣ [Logistics Chain ABM Simulation](https://github.com/KyoJinKim-James/KyoJinKim-Portfolio/tree/main/02_Logistics_Chain_ABM_Simulation) <sub>(팀 프로젝트)</sub>
* **내용:** 화주-포워더-선사 간 상호작용 모델링을 통한 공차율 감소 시뮬레이션
* **핵심:** 물류 주체별 의사결정 로직 코딩 및 비즈니스 시나리오 최적화

#### 3️⃣ [US AIS Port Arrival Prediction](https://github.com/KyoJinKim-James/KyoJinKim-Portfolio/tree/main/03_US_AIS_Port_Arrival_Prediction) <sub>(개인 프로젝트)</sub>
* **내용:** 미국 항만 입항 데이터를 기반으로 한 선박 정박 및 도착지 예측 모델
* **핵심:** 머신러닝을 활용한 항만 물류 정체 해소 및 입항 스케줄링 효율화

## 🏆 수상 내역

- **한국무역협회 최우수상** · 운송차량별 탄소배출량 예측
- **한국무역협회 우수상** · 더채움플러스 — 공차율 최소화를 위한 B2B/B2C 통합 플랫폼

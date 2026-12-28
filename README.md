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
<summary><strong>GubiAI Pro MAP</strong> | 산업 도메인 특화 RAG 및 LLM 기반 정비 지원 시스템 <sub>(26.07.01 ~ 26.12.04)</sub></summary>

지게차 정비·부품 매뉴얼 기반 AI 에이전트를 개발하고, 데이터 전처리부터 RAG 구축, LLM 미세조정, 서비스 운영까지 맡았습니다.

#### 1. Data Engineering & RAG

- 비정형 PDF의 텍스트·표·이미지·도면 간 계층 구조와 상호 참조를 보존하는 파싱·전처리 파이프라인 구축
- 정비·부품 매뉴얼 간 데이터 매핑 및 PostgreSQL·pgvector 기반 저장 구조 설계
- Vector Search와 BM25의 검색 결과를 RRF로 통합한 Hybrid RAG 시스템 구축 및 검색 성능 최적화

#### 2. LLM & AI Agent Engineering

- 현장의 비표준 용어와 전문 용어를 반영한 질의 정규화 및 멀티턴 대화 메모리 설계
- 질의 의도에 따라 매뉴얼 검색·근거 선별·답변 생성을 수행하는 다단계 AI 에이전트 파이프라인 개발
- LLM 환각을 줄이고 답변 신뢰도를 높이는 출처 검증·답변 재생성·폴백 로직 구현

#### 3. LLM Fine-Tuning & Evaluation

- 정비 매뉴얼 원문과 도메인 특화 질의응답으로 Continued Pre-Training(CPT) 및 Supervised Fine-Tuning(SFT) 데이터셋 구축
- Gemma 4 26B MoE·31B 모델에 LoRA·QLoRA 기반 Parameter-Efficient Fine-Tuning(PEFT) 적용
- ROUGE-L F1, Perplexity, 근거 페이지 일치율로 미세조정 전후 성능 비교
- 실제 정비 시나리오로 AI 에이전트 품질 검증 및 외부 시험인증기관 평가 대응

#### 4. Multi-Agent Orchestration & Multimodal AI

- 메인·하위 에이전트가 역할을 분담하는 멀티모달 LLM 기반 전기회로도 자동 분석 하네스 설계·개발
- 대형 전기회로도의 구역별 병렬 판독·결과 병합·구역 간 연결 검증을 위한 Multi-Agent Orchestration 구현
- 부품·단자·배선과 전기적 동작 상태를 그래프로 구조화하고 자연어 질의에 따라 배선 경로를 동적으로 시각화
- 정비 현장의 접근성을 높이기 위한 STT 기반 음성 질의 연동 및 음성 모델 비교 연구

#### 5. AI Infrastructure & MLOps

- Linux·WSL2 기반 온프레미스 GPU 서버와 RunPod 클라우드 GPU로 AI 서비스 운영 및 모델 학습·평가 환경 구축
- 여러 GPU 서버에서 모델별 병렬 성능 평가 및 학습 산출물 통합 관리
- 모델 실험 관리, 추론 로그 수집, 에이전트별 토큰 사용량·처리 시간 분석을 위한 모니터링 체계 구축
- 장시간 AI 작업을 위한 비동기 처리, 체크포인트 기반 장애 복구 및 자동 재시도 구현

#### 6. 한국인공지능협회 산업지능화 인증 획득

- 도메인 특화 LLM 미세조정으로 근거 페이지 완전일치율 **62% → 88%** 개선 (Gemma 4 26B LoRA)
- 정답 Perplexity **14.652 → 3.725** 개선 (Gemma 4 31B QLoRA)
- 멀티에이전트로 전기회로도 판독과 메타데이터 구축 자동화

</details>

<details>
<summary><strong>AI Meeting Agent</strong></summary>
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

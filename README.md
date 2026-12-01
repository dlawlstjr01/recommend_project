# IT Recommend — 행동 로그 기반 IT 제품 추천·비교 서비스

용도와 예산에 맞는 IT 제품(노트북, 모니터, SSD 등 20여 개 카테고리, 약 4,400개 상품)을 빠르게 찾도록 돕는 웹 서비스입니다.
상품 상세 페이지의 **체류 시간과 스크롤 깊이**를 기록해 개인화 추천을 만들고, 고른 상품들의 가격·스펙을 차트로 비교해 줍니다.

- 기간: 2025.12.17 – 2025.12.31 (3명: Front·AI 1 · Back 1 · Data 1)
- 담당: **팀장 · PM** / AI 추천 모델 / 프런트엔드 주요 화면·비교 차트

## 핵심 성과

| 지표 (테스트셋) | 값 | 의미 |
|---|---|---|
| HR@10 | 0.69 | 추천 10개 안에 실제로 본 상품이 하나라도 있을 확률 |
| Recall@10 | 0.21 | 실제로 본 상품 중 추천 10개에 들어간 비율 |
| NDCG@10 | 0.30 | 맞힌 상품을 얼마나 앞 순위에 놓았는지 |

평가 방식: 사용자별 마지막 5개 열람을 테스트로 떼어 두고 나머지로 학습 (실사용 로그가 없어 가상 사용자 5,000명의 체류 시간·스크롤 로그를 생성해 평가. 실제 서비스 성능이 아닌 파이프라인 검증용 수치)

## 추천 모델 (`python/hybrid_recommender_v16_service.py`)

1. **암묵적 선호 점수** — 열람 한 건마다 `0.7 × log(1 + 체류 시간) + 0.3 × 스크롤 깊이` 로 관심도를 계산합니다.
2. **Word2Vec (item2vec)** — 사용자의 열람 순서를 문장처럼 보고 상품 임베딩을 학습합니다. 관심도가 높은 상품은 세션에 더 자주 넣어 가중치를 줍니다.
3. **하이브리드 점수** — Word2Vec 유사도, 상품 동시 열람(co-occurrence), 인기도를 가중 결합합니다. 가중치는 검증셋에서 그리드 탐색으로 골랐습니다.
4. **후보 필터·재정렬** — 사용자가 주로 본 상위 카테고리 위주로 후보를 뽑고, 이미 본 상품은 제외합니다.

### 개선 과정

- 처음에는 Implicit 라이브러리 기반 모델을 썼지만, 상호작용 데이터가 희소해 정확도가 낮았습니다.
- 행동 로그를 반영한 Word2Vec 하이브리드로 바꾸고, 윈도 크기·가중치를 단계별로 튜닝했습니다.

## 시스템 구성

| 폴더 | 기술 | 역할 |
|---|---|---|
| `recommend_project/` | React 19 (Vite), amCharts 5 | 메인·목록·상세·비교 분석·마이페이지·고객센터 화면 |
| `server/` | Node.js (Express), MySQL | 회원·로그인(Google·Kakao), 행동 로그 저장, AI 챗봇 상담 |
| `python/` | Flask, gensim, pandas | 추천 API (`/api/recommend`), 상품 API |

## 실행 방법

```bash
# 백엔드
cd server && npm install && node server.js

# 추천 API
cd python && pip install flask flask-cors pyjwt sqlalchemy pymysql gensim pandas numpy tqdm && python main.py

# 프런트엔드
cd recommend_project && npm install && npm run dev
```

필요한 환경 변수: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `JWT_SECRET`, `GOOGLE_CLIENT_ID/SECRET`, `KAKAO_CLIENT_ID/SECRET`, `PERPLEXITY_API_KEY`

## 기술 스택

`Python` `gensim (Word2Vec)` `Flask` `pandas` `Node.js` `Express` `React` `Vite` `amCharts` `MySQL`

# 생성형 AI 보도의 매체 유형별 차이: 경제지와 종합지의 감성·프레임 분석

2022년 10월 ~ 2026년 2월 국내 경제지 3사와 종합지 3사의 생성형 AI 관련 보도 **54,588건**을 대상으로, 매체 유형(경제지/종합지)에 따른 보도 양상의 차이를 감성 분석·문장 임베딩·LDA 토픽 모델링·단어 임베딩으로 비교한 연구의 분석 코드입니다.

분석 질문은 (1) 헤드라인 감성의 시계열 변화, (2) 긍정·부정 보도의 프레임 구성 차이, (3) 주요 AI 이벤트 전후 보도 내용의 의미적 유사도 변화입니다.

## 데이터

- **출처**: 한국언론진흥재단 빅카인즈(BIGKinds) 서비스
- **대상 매체**: 경제지(한국경제·매일경제·서울경제), 종합지(조선일보·중앙일보·경향신문)
- **수집 기간**: 2022-10-01 ~ 2026-02-28
- **검색어**: "생성형 인공지능", "생성형 AI", "ChatGPT", "OpenAI", "Gemini", "Sora", "GPT-4", "LLM", "AI 에이전트", "클로드", "앤스로픽", "AI" 등을 OR 결합(제목 한정)
- **규모**: 원본 57,383건 → 전처리 후 최종 **54,588건**(경제지 41,035 / 종합지 13,553)
- 저작권상 본문은 앞 200자까지만 포함

데이터 파일(`dataset_final.xlsx`)은 노트북 실행 시 Google Drive에서 **자동 다운로드**됩니다(아래 실행 방법 참고). 별도 내려받기는 필요 없습니다.


## 분석 방법

| 단계 | 모델/기법 | 용도 |
|---|---|---|
| 감성 분석 | KR-FinBERT-SC (`snunlp/KR-FinBert-SC`) | 헤드라인 긍정·중립·부정 분류 및 연속형 감성 점수 |
| 토픽 모델링 | LDA (gensim) | 매체×감성 4분할 집단별 토픽 도출 → 프레임 분류 |
| 단어 임베딩 | FastText (gensim, skip-gram) | 'AI'·'인공지능'과 프레임 어휘 간 연관 강도 비교 |
| 문장 임베딩 | ko-sroberta-multitask (`jhgan/ko-sroberta-multitask`) | 이벤트 전후 매체 간 보도 내용 유사도 |
| 형태소 분석 | Kiwi (kiwipiepy) | 토큰화(NNG/NNP, FastText는 SL 포함) |

## 실행 환경

- **Python**: 3.12.13
- **플랫폼**: Google Colab (GPU 필수 — 감성 분석 단계)
- **GPU**: NVIDIA Tesla T4 (CUDA)

### 핵심 패키지 버전

```
gensim==4.4.0
kiwipiepy==0.23.2
transformers==5.10.2
sentence-transformers==5.5.1
torch==2.11.0+cu128
pandas==2.2.2
numpy==2.0.2
scikit-learn==1.6.1
matplotlib==3.10.0
pyLDAvis==3.4.1
gdown==5.2.2
openpyxl==3.1.5
```


## 실행 방법

1. `ai_media_framing_final.ipynb`를 Google Colab에서 엽니다.
2. **런타임 → 런타임 유형 변경 → T4 GPU**로 설정합니다.
3. 첫 번째 셀(`pip install ...`)을 실행해 패키지를 설치합니다. 위 버전으로 고정하려면 설치 셀을 다음과 같이 수정하세요.
   ```python
   !pip install -q gensim==4.4.0 kiwipiepy==0.23.2 transformers==5.10.2 \
       sentence-transformers==5.5.1 pyLDAvis==3.4.1 gdown==5.2.2 openpyxl==3.1.5
   ```
4. 위에서부터 순서대로 모든 셀을 실행합니다(데이터는 자동 다운로드).

**소요 시간 안내**: 토큰화 약 10\~20분, LDA K 탐색 약 30\~60분이 걸립니다. 토큰화·감성분석·LDA 직후 단계마다 체크포인트 저장/로드 셀이 있어 중간 결과를 보존할 수 있습니다(Google Drive 마운트 필요, 선택 사항).

## 노트북 구성

```
0.  라이브러리 설치 및 import / 한글 폰트 설정
1.  데이터 로드 (gdown 자동 다운로드) + 중복 진단
2.  행 필터링 (영문/유레카/바둑/조류독감, AI프리즘 안내문구, 정형문구, 중복)
3.  텍스트 클리닝
4.  결합 컬럼 생성 (simple_combined / weighted_combined)
5.  토큰화 (Kiwi) + 체크포인트
6.  매체유형 split (경제지 / 종합지)
7.  감성분석 (KR-FinBERT) + 시계열 시각화 + 표1·2·3 + 2023.07(양 매체 반대방향 변동 시점) 분석
8.  LDA — 4분할(매체×감성), K 탐색 → 본 학습 → 결과 출력
9.  LDA 결과 시각화 (pyLDAvis + 프레임 분포 막대그래프)
10. FastText 단어 임베딩 (경제지/종합지 독립 학습)
11. SBERT 문장 임베딩 (이벤트 전후 유사도)
```


## 산출물

- **Figure 1**: 매체유형별 월별 감성 점수 시계열(주요 AI 이벤트 표시)
- **Figure 2**: 매체×감성 그룹별 프레임 분포 막대그래프
- **Table 1·2**: 전체/매체유형별 감성 분포
- **Table 3**: 주요 이벤트 전후 단월 감성 변화량
- **Table 4~7**: 4분할 집단별 LDA 토픽 구성 및 프레임 분류
- **Table 8**: 핵심어(AI/인공지능)–프레임 어휘 평균 코사인 유사도
- **Table 9**: 이벤트 전후 매체 간 중심 임베딩 코사인 유사도

## 사용 도구 인용

- Kiwi: 이민철. 2024. Kiwi: 통계적 언어 모델과 Skip-Bigram을 이용한 한국어 형태소 분석기 구현. 디지털인문학, 1(1):109–136.
- FastText: Bojanowski et al. 2017. Enriching Word Vectors with Subword Information. TACL, 5:135–146.
- LDA: Blei et al. 2003. Latent Dirichlet Allocation. JMLR, 3:993–1022.
- gensim: Řehůřek and Sojka. 2010. Software Framework for Topic Modelling with Large Corpora. LREC 2010 Workshop.
- KR-FinBERT: Bae et al. 2021. KR-FinBert. https://huggingface.co/snunlp/KR-FinBert-SC
- ko-sroberta-multitask: Gan. 2021. https://huggingface.co/jhgan/ko-sroberta-multitask

# 실무로 통하는 인과추론 with 파이썬 - 스터디

『실무로 통하는 인과추론 with 파이썬』(마테우스 파쿠르 지음)을 공부하며 정리한 코드와 데이터입니다.
각 장의 개념 정리는 블로그에 올리고, 실습 코드는 이 저장소에 올립니다.

## 목차

| 장 | 블로그 정리 | 코드 |
| --- | --- | --- |
| 1장 인과추론 소개 | [블로그](https://jsmak.tistory.com/entry/%EC%8B%A4%EB%AC%B4%EB%A1%9C-%ED%86%B5%ED%95%98%EB%8A%94-%EC%9D%B8%EA%B3%BC%EC%B6%94%EB%A1%A0-with-%ED%8C%8C%EC%9D%B4%EC%8D%AC-1%EC%9E%A5-%EC%9D%B8%EA%B3%BC%EC%B6%94%EB%A1%A0-%EC%86%8C%EA%B0%9C) | [01장-인과추론 소개.ipynb](01장_인과추론_소개/01장-인과추론%20소개.ipynb) |
| 2장 무작위 실험 및 기초 통계 리뷰 | 작성 중 | [02장-무작위 실험 및 기초 통계 리뷰.ipynb](02장_무작위_실험_및_기초_통계_리뷰/02장-무작위%20실험%20및%20기초%20통계%20리뷰.ipynb) |
| 3장 그래프 인과모델 | 작성 중 | [03장-그래프 인과모델.ipynb](03장_그래프_인과모델/03장-그래프%20인과모델.ipynb) |
| 4장 유용한 선형회귀 | 작성 중 | [04장-유용한 선형회귀.ipynb](04장_유용한_선형회귀/04장-유용한%20선형회귀.ipynb) |

## 폴더 구조

```
causal-inference-python-study/
├── 01장_인과추론_소개/
│   ├── 01장-인과추론 소개.ipynb
│   └── data/
│       └── xmas_sales.csv
├── 02장_무작위_실험_및_기초_통계_리뷰/
│   ├── 02장-무작위 실험 및 기초 통계 리뷰.ipynb
│   └── data/
│       ├── cross_sell_email.csv
│       └── enem_scores.csv
├── 03장_그래프_인과모델/
│   ├── 03장-그래프 인과모델.ipynb
│   └── data/
│       └── cross_sell_email.csv
├── 04장_유용한_선형회귀/
│   ├── 04장-유용한 선형회귀.ipynb
│   └── data/
│       ├── rec_ab_test.csv
│       ├── risk_data.csv
│       ├── risk_data_rnd.csv
│       ├── spend_data.csv
│       └── spend_data_rnd.csv
├── LICENSE-original-code
└── README.md
```

각 장의 노트북은 같은 폴더 안의 `data/`에서 데이터를 읽습니다. 노트북이 있는 폴더에서 실행해 주세요.

## 실행 환경

```bash
pip install pandas numpy scipy matplotlib seaborn statsmodels graphviz networkx jupyter
```

- Python 3.12 이상
- pandas, numpy, scipy, matplotlib, seaborn
- 4장: statsmodels, pandas 2.2 이상
- 3장과 4장: graphviz (3장은 networkx 3.3 이상도 필요). graphviz는 파이썬 패키지와 별도로 [Graphviz 프로그램](https://graphviz.org/download/)도 설치해야 합니다.
- 2장부터 4장까지의 그래프는 한글 글꼴로 `Malgun Gothic`(Windows)을 사용합니다. Mac에서는 첫 코드 셀의 `Malgun Gothic`을 모두 `AppleGothic`으로 바꿔 주세요.

## 원본 코드와의 차이

원본 코드를 초보자가 읽기 쉽도록 다음과 같이 고쳤습니다.

- 흑백(회색 단계)이던 그래프를 색상으로 구분했습니다. (처치군: 주황빨강, 대조군: 파랑)
- `pd.DataFrame(...).assign(y=lambda d: ...)` 체인을 열을 하나씩 추가하는 코드로 풀었습니다.
- 각 코드에 한글 주석을 달았습니다.
- 2장: 검정력 그림을 새로 그리고, 신뢰구간 반복 시뮬레이션과 분산 차이를 반영한 표본 크기 계산을 추가했습니다.
- 3장: 그래프의 변수 이름을 한글로 바꾸고 비인과 경로를 색으로 표시했습니다. 연관성 흐름 치트 시트, 보정 공식으로 ATE를 구하는 코드, 선택편향을 분해하는 코드를 추가했고, 3.8.2절의 복잡한 그래프는 단순화했습니다.
- 4장: FWL 정리 그림을 하나의 가상 데이터로 다시 그렸습니다. 잠재적 결과 대체, 처치 분산 가중치 계산, A/B 테스트의 잡음 제거, 편향-분산 반복 시뮬레이션 코드를 추가했고, 표준오차 공식은 신용 한도 기준으로 바꿨습니다.

## 출처 및 라이선스

- 원본 코드와 데이터: 한국어판 [CausalInferenceLab/causal-inference-in-python-code](https://github.com/CausalInferenceLab/causal-inference-in-python-code) (원서 [matheusfacure/causal-inference-in-python-code](https://github.com/matheusfacure/causal-inference-in-python-code))
- 원본 코드는 MIT 라이선스이며, 원문은 [LICENSE-original-code](LICENSE-original-code)에 있습니다.

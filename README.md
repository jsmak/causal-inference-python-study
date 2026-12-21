# 실무로 통하는 인과추론 with 파이썬 - 스터디

『실무로 통하는 인과추론 with 파이썬』(마테우스 파쿠르 지음)을 공부하며 정리한 코드와 데이터입니다.
각 장의 개념 정리는 블로그에 올리고, 실습 코드는 이 저장소에 올립니다.

## 목차

| 장 | 블로그 정리 | 코드 |
| --- | --- | --- |
| 1장 인과추론 소개 | [블로그](https://jsmak.tistory.com/entry/%EC%8B%A4%EB%AC%B4%EB%A1%9C-%ED%86%B5%ED%95%98%EB%8A%94-%EC%9D%B8%EA%B3%BC%EC%B6%94%EB%A1%A0-with-%ED%8C%8C%EC%9D%B4%EC%8D%AC-1%EC%9E%A5-%EC%9D%B8%EA%B3%BC%EC%B6%94%EB%A1%A0-%EC%86%8C%EA%B0%9C) | [01장-인과추론 소개.ipynb](01장_인과추론_소개/01장-인과추론%20소개.ipynb) |

## 폴더 구조

```
causal-inference-python-study/
├── 01장_인과추론_소개/
│   ├── 01장-인과추론 소개.ipynb
│   └── data/
│       └── xmas_sales.csv
├── LICENSE-original-code
└── README.md
```

각 장의 노트북은 같은 폴더 안의 `data/`에서 데이터를 읽습니다. 노트북이 있는 폴더에서 실행해 주세요.

## 실행 환경

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

- Python 3.12 이상
- pandas, numpy, matplotlib, seaborn

## 원본 코드와의 차이

원본 코드를 초보자가 읽기 쉽도록 다음과 같이 고쳤습니다.

- 흑백(회색 단계)이던 그래프를 색상으로 구분했습니다. (처치군: 주황빨강, 대조군: 파랑)
- `pd.DataFrame(...).assign(y=lambda d: ...)` 체인을 열을 하나씩 추가하는 코드로 풀었습니다.
- 각 코드에 한글 주석을 달았습니다.

## 출처 및 라이선스

- 원본 코드와 데이터: 한국어판 [CausalInferenceLab/causal-inference-in-python-code](https://github.com/CausalInferenceLab/causal-inference-in-python-code) (원서 [matheusfacure/causal-inference-in-python-code](https://github.com/matheusfacure/causal-inference-in-python-code))
- 원본 코드는 MIT 라이선스이며, 원문은 [LICENSE-original-code](LICENSE-original-code)에 있습니다.

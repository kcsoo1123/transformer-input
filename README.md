# 원시 데이터에서 Transformer까지: 코드

논문 「원시 데이터에서 Transformer까지: 응용수학자를 위한 Transformer 입력 구조의 통일된 정식화」의 정의를 구현하고, 본문 예시의 값과 그림을 다시 계산하는 notebook이다.

| notebook | 논문 | 내려받는 것 |
|---|---|---|
| `1_raw_data_to_attention.ipynb` | section 2–5의 정의, Example 2.5, 2.7, 2.10, 2.13, Table 2, 3, Figure 7(c), 9 | 없음 |
| `2_trained_vision_transformer.ipynb` | Example 4.2, 4.6, Figure 12, 15 | 학습된 Vision Transformer (346 MB, 자동) |
| `3_trained_gpt2.ipynb` | Example 4.4, Figure 10, 14 | 학습된 GPT-2 (약 550 MB, 자동) |

`dog.png`는 두 번째 notebook이 읽는 224 × 224 image이다.

## 실행

```
pip install -r requirements.txt
jupyter lab
```

각 notebook은 서로 독립이며, 위에서부터 차례로 실행한다. GPU는 필요 없다. 1과 2에는 실행 결과가 들어 있고, 3은 실행하면 결과가 채워진다.

## 논문과 맞춘 표기

- 모든 행렬은 column convention을 따른다. Token $t_j$의 vector는 행렬의 $j$-번째 column이다.
- Python의 번호는 0부터이므로 $j$-번째 column은 `X[:, j-1]`이다. Vocabulary의 번호(`tokenizer`의 결과)와 layer, head의 번호는 논문처럼 1부터 센다.
- 학습된 모델의 구현에는 논문의 식에서 생략한 bias와 layer normalization이 있으므로 그대로 계산한다.

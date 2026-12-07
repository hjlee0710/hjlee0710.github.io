---
title: "[Technical Notes] Strictly Increasing Map을 적용해도 ROC-AUC가 유지되는 이유"
categories:
- AI
- Technical Notes
math: true
img_path: "/assets/img/posts/ai/technical-notes/2026-10-23-roc-auc-score-rank"
image:
  path: "/assets/img/posts/ai/technical-notes/2026-10-23-roc-auc-score-rank/thumbnail.png"
tags: [machine learning, evaluation metrics, classification, roc-auc]
---

> **해당 포스트는 [`"An introduction to ROC analysis"(Pattern Recognition Letters, 2006년)`](https://www.researchgate.net/publication/222511520_Introduction_to_ROC_analysis)를 참고하여 작성했습니다. `ROC` 분석에 대해서 더 알고 싶으신 분은 해당 논문을 한 번 읽어보시길 권해드립니다.**
{: .prompt-info }

## **ROC-AUC(Area Under the ROC Curve)란?**

`ROC-AUC(Area Under the ROC Curve)`는 모델의 분류 성능을 평가하는 지표 중 하나입니다. 기본적으로 이진 분류(`Binary Classification`)를 대상으로 하지만, 다중 라벨 분류(`Multi-label Classification`)에서도 특정 라벨을 기준으로 이진 분류 문제를 구성하여 사용할 수 있습니다.

용어를 조금 더 뜯어서 설명하면, `AUC`는 말 그대로 `ROC Curve` 아래의 면적을 의미합니다. 그리고 `ROC Curve(Receiver Operating Characteristic Curve)`는 `FPR(False Positive Rate)`을 X축, `TPR(True Positive Rate)`을 Y축으로 설정하고, 다양한 `Threshold(임계값)`에서 나타나는 모델의 분류 성능을 표현한 곡선입니다.

`TPR`과 `FPR`에 대한 자세한 설명은 앞서 작성한 [**"[Technical Notes] 생각보다 간단한 Confusion Matrix"**](../confusion-matrix/#recall-재현율-true-positive-rate) 포스트에서 확인할 수 있습니다.

예시를 하나 살펴보도록 하겠습니다.

![1]({{ page.img_path }}/1.png){: .shadow .rounded-10}

*출처: Wang et al. (CVPR 2017), Figure 5 (일부 발췌).*

위의 `ROC Curve`는 [`"ChestX-ray8: Hospital-Scale Chest X-Ray Database and Benchmarks on Weakly-Supervised Classification and Localization of Common Thorax Diseases"(CVPR, 2017년)`](https://openaccess.thecvf.com/content_cvpr_2017/html/Wang_ChestX-ray8_Hospital-Scale_Chest_CVPR_2017_paper.html) 논문 `Figure 5`의 일부입니다.

해당 논문에서는 흉부 X-ray 이미지에서 여러 질환을 분류하는 다중 라벨 분류 모델의 성능을 `ROC Curve`로 표현하고 있습니다. 각 곡선은 특정 질환 라벨에 대한 분류 성능을 나타냅니다.

위의 그림에서 알 수 있듯이 X축은 `1 - Specificity`, Y축은 `Sensitivity`로 구성되어 있습니다. [`1 - Specificity`는 `FPR`](../confusion-matrix/#specificity-특이도)과 같고, `Sensitivity`는 의료 분야에서 주로 사용하는 용어로 `TPR`과 동일하다고 생각하시면 되겠습니다.

그렇다면 위의 그래프처럼 `FPR`과 `TPR` 값은 어떻게 결정되는 걸까요?

먼저, 분류 모델이 각 데이터에 대해 예측한 `Score`가 있다고 가정하겠습니다. 이때 `Threshold`를 지정하면 `Score`를 기준으로 `Positive`와 `Negative`를 판정할 수 있습니다.

이렇게 결정된 분류 결과와 실제 정답을 비교하면, 앞서 `Confusion Matrix`에서 언급했던 `TP`, `FP`, `FN`, `TN`의 개수가 결정됩니다. 그리고 이를 이용하여 해당 `Threshold`에서의 `FPR`과 `TPR`을 계산할 수 있습니다.

> **즉, Threshold를 변화시키면서 각 Threshold에 대응하는 `(FPR, TPR)` 좌표를 계산하고, 이러한 점들을 연결하면 ROC Curve가 생성됩니다.**

위의 그래프에서는 각 좌표에 대응하는 `Threshold`가 따로 표시되어 있지 않지만, 실제로는 다양한 `Threshold`에 따른 분류 결과를 이용해 생성된 곡선이라고 이해하시면 되겠습니다.

이렇게 `ROC Curve`를 그래프로 표현할 수도 있지만, 모델의 성능을 하나의 수치로 비교하기 위해 `AUC` 값을 실험 결과로 제시하기도 합니다.

![2]({{ page.img_path }}/2.png){: .shadow .rounded-10}

*출처: Wang et al. (CVPR 2017), Table 3 (일부 발췌).*

앞서 살펴본 `ChestX-ray8 논문`에서도 `Figure 5`에 `ROC Curve`를 제시하고, `Table 3`에는 각 질환에 대한 `AUC` 값을 정리하고 있습니다.

`AUC`는 앞서 말씀드렸듯이 `ROC Curve` 아래의 면적이며, 다양한 `Threshold`에서 나타나는 분류 성능을 하나의 수치로 나타낸다는 특징이 있습니다.

> **즉, ROC-AUC는 여러 Threshold에서 나타나는 모델의 분류 성능을 ROC Curve 아래의 면적이라는 하나의 수치로 나타내는 평가 지표입니다.**

`AUC`는 0에서 1 사이의 값을 가지며, 값이 1이면 `Positive` 데이터가 모든 `Negative` 데이터보다 높은 `Score`를 받았음을 의미합니다. 반면 무작위 추측을 나타내는 `ROC Curve`의 대각선은 `AUC`가 0.5이며, 무작위 분류기의 `기대 AUC` 역시 0.5입니다.

## **Strictly Increasing Map을 적용하면 어떻게 될까?**

이번에는 `ROC-AUC`의 특별한 성질을 하나 살펴보겠습니다.

> **모델의 예측 Score에 Strictly Increasing Map을 적용하더라도 ROC-AUC는 변하지 않는다는 점입니다.**

`Strictly Increasing Map(엄격한 증가 함수)`은 입력값이 증가하면 출력값도 반드시 증가하는 함수입니다. 수학적으로 다음과 같이 정의할 수 있습니다.

$$
a>b \Longrightarrow g(a)>g(b)
$$

여기서 $g$는 `엄격한 증가 함수`이며, $a$와 $b$는 해당 함수가 정의된 구간의 값입니다.

대표적인 예시로 $g(x)=x^2$을 생각해 볼 수 있습니다. 다만 제곱 함수는 전체 실수 구간에서 엄격한 증가 함수가 아니므로, 이번에는 $0\leq x\leq1$인 `Score`에 적용한다고 가정하겠습니다.

이러한 함수를 모델의 `Score`에 적용하면 어떤 변화가 발생할까요?

### **Score에 Strictly Increasing Map 적용하기**

먼저, 모델이 4개의 데이터에 대해 다음과 같은 `Score`를 출력했다고 가정하겠습니다.

| 데이터 | 실제 정답 | 기존 Score | 변환 후 Score |
|---|---|---:|---:|
| A | Positive | 0.90 | 0.81 |
| B | Negative | 0.80 | 0.64 |
| C | Positive | 0.75 | 0.5625 |
| D | Negative | 0.60 | 0.36 |

`변환 후 Score`는 `기존 Score`에 $g(x)=x^2$을 적용한 결과입니다. 위의 표에서 알 수 있듯이 모든 데이터의 `Score`가 변경되었습니다.

하지만 두 경우의 `Score`를 비교해 보면 한 가지 공통점을 발견할 수 있습니다. `기존 Score`의 순서는 다음과 같습니다.

$$
0.90>0.80>0.75>0.60
$$

`변환 후 Score`의 순서 역시 다음과 같습니다.

$$
0.81>0.64>0.5625>0.36
$$

즉, 두 경우 모두 Score를 내림차순으로 정렬하면 `A → B → C → D` 순서가 됩니다.

> **Strictly Increasing Map을 적용하면 Score의 절대적인 크기는 변경되지만, 데이터 간 Score의 순서(Rank)는 동일하게 유지되는 것입니다.**

그런데 여기서 한 가지 의문이 생깁니다. `Strictly Increasing Map`을 적용하여 `Score`의 절대적인 크기가 변경된다면, **동일한 `Threshold`를 적용하더라도 분류 결과가 달라지면서 `(FPR, TPR)` 값도 변경될 수 있습니다.** 그렇다면 `ROC-AUC`는 왜 동일하게 유지되는 걸까요?

이러한 현상이 발생하는 이유를 이해하기 위해서는 먼저 `ROC Curve`가 생성되는 과정을 조금 더 자세히 살펴볼 필요가 있습니다.

## **ROC Curve의 생성 원리**

앞서 `ROC Curve`는 다양한 `Threshold`에 따라 계산된 `(FPR, TPR)` 좌표를 연결하여 생성한다고 설명했습니다.

그렇다면 이러한 좌표를 계산하기 위해서는 `Threshold`를 어떻게 설정해야 할까요?

단순히 생각하면 `Threshold`를 `0.1`, `0.2`, `0.3`과 같이 일정한 간격으로 변경하면서 `TPR`과 `FPR`을 계산할 수도 있을 것입니다.

하지만 이렇게 일부 `Threshold`만 사용하면 분류 결과가 변화하는 지점을 누락할 수 있으며, 계산된 `AUC`도 달라질 수 있습니다.

이를 해결하기 위해 실제 `ROC Curve`를 계산할 때에는 **모델이 출력한 Score를 기준으로 분류 결과가 변화하는 모든 지점을 확인하는 방법**을 사용할 수 있습니다.

["An Introduction to ROC Analysis"(Fawcett, 2006)](https://www.researchgate.net/publication/222511520_Introduction_to_ROC_analysis) 논문의 `Section 5. Efficient generation of ROC curves`에서는 이러한 방식으로 `ROC Curve`를 생성하는 알고리즘을 설명하고 있습니다. 해당 논문의 `Algorithm 1`에서는 모델이 출력한 Score를 내림차순으로 정렬한 후, 각 데이터의 실제 정답에 따라 `TP`와 `FP`를 누적하면서 `(FPR, TPR)` 좌표를 계산합니다.

![3]({{ page.img_path }}/3.png){: .shadow .rounded-10 width="300"}

*출처: Fawcett (2006), Algorithm 1 (일부 발췌).*

이제 앞서 사용한 `A`, `B`, `C`, `D` 데이터를 통해 `Score`를 기준으로 `Threshold`를 설정하고, `ROC Curve`를 생성하는 과정을 살펴보겠습니다.

### **예시를 통한 ROC Curve 생성 과정**

먼저, 각 데이터의 실제 정답과 기존 `Score`는 다음과 같습니다.

| 데이터 | 실제 정답 | Score |
|---|---|---:|
| A | Positive | 0.90 |
| B | Negative | 0.80 |
| C | Positive | 0.75 |
| D | Negative | 0.60 |

위의 데이터에서 실제 정답이 `Positive`인 데이터는 `A`, `C`로 총 2개이며, `Negative`인 데이터는 `B`, `D`로 총 2개입니다.

따라서 `TPR`과 `FPR`은 다음과 같이 계산할 수 있습니다.

$$
TPR = \frac{TP}{TP+FN} = \frac{TP}{2}
$$

$$
FPR = \frac{FP}{FP+TN} = \frac{FP}{2}
$$

이제 `Algorithm 1`에서 설명하는 것처럼 `Score`를 내림차순으로 정렬하고, `Threshold`를 높은 값에서 낮은 값으로 변화시키면서 `TP`와 `FP`를 누적해 보겠습니다. 이때 `Positive`로 예측하는 기준은 `Score ≥ Threshold`로 설정하겠습니다.

먼저 `Threshold`가 0.90보다 높다면 모든 데이터가 `Negative`로 예측됩니다. 따라서 `TP=0`, `FP=0`이므로 ROC 좌표는 `(0, 0)`이 됩니다.

이후 `Threshold`를 낮추면서 분류 결과가 변화하는 지점들을 확인하면 다음과 같습니다.

| Threshold | Positive로 예측되는 데이터 | TP | FP | ROC 좌표 (FPR, TPR) |
|---|---|---:|---:|---|
| 0.90 초과 | 없음 | 0 | 0 | (0.0, 0.0) |
| 0.90 | A | 1 | 0 | (0.0, 0.5) |
| 0.80 | A, B | 1 | 1 | (0.5, 0.5) |
| 0.75 | A, B, C | 2 | 1 | (0.5, 1.0) |
| 0.60 | A, B, C, D | 2 | 2 | (1.0, 1.0) |

위의 표를 조금 더 자세히 살펴보겠습니다.

먼저 `Threshold`를 0.90으로 낮추면 `A`가 새롭게 `Positive`로 예측됩니다. `A`의 실제 정답은 `Positive`이므로 `TP`가 1 증가하고, `TPR`은 0.5가 됩니다. 반면 `FP`는 여전히 0이므로 `FPR`은 0입니다.

따라서 이때의 ROC 좌표는 `(0.0, 0.5)`입니다.

이후 `Threshold`를 `0.80`으로 낮추면 `B`도 `Positive`로 예측됩니다. 하지만 `B`의 실제 정답은 `Negative`이므로 이번에는 `FP`가 1 증가합니다. 이에 따라 `FPR`이 0.5로 증가하고, ROC 좌표는 `(0.5, 0.5)`가 됩니다.

이와 같은 방식으로 `C`와 `D`도 차례대로 `Positive`로 예측되는 상태를 반영하면 위의 표와 같은 결과를 얻을 수 있습니다.

여기서 중요한 점은 **실제 `Positive`와 `Negative` 데이터의 개수는 고정되어 있으며, `Threshold`에 따라 `Positive`로 예측되는 데이터만 달라진다는 사실**입니다.

또한 `Threshold`를 일정한 간격(ex. 0.1, 0.2, ..., 1)으로 변경하지 않고, 실제 `Score`를 기준으로 분류 결과가 변화하는 지점들을 확인했습니다.

이러한 과정을 통해 다음과 같은 `ROC 좌표`들을 얻을 수 있습니다.

![4]({{ page.img_path }}/4.png){: .shadow .rounded-10 width="300"}

> **즉, ROC Curve를 생성할 때 중요한 것은 Threshold의 절대적인 값이나 일정한 간격이 아니라, Score에 따라 분류 결과가 변화하는 지점들을 확인하는 것입니다.**

참고로 [논문](https://www.researchgate.net/publication/222511520_Introduction_to_ROC_analysis)의 `Algorithm 1`에서는 동일한 `Score`를 가진 데이터가 존재하는 경우, 해당 데이터들을 함께 처리하도록 구성되어 있습니다. 이번 예시에서는 모든 데이터의 `Score`가 서로 다르므로 하나씩 처리해도 동일한 결과를 얻을 수 있습니다.

## **Strictly Increasing Map을 적용해도 ROC-AUC가 유지되는 이유**

이제 앞서 살펴본 과정을 `Strictly Increasing Map`을 적용한 `Score`에도 동일하게 적용해 보겠습니다.

앞서 모델의 `Score`에 $g(x)=x^2$을 적용하면 다음과 같이 변경된다는 사실을 확인했습니다.

| 데이터 | 실제 정답 | 기존 Score | 변환 후 Score |
|---|---|---:|---:|
| A | Positive | 0.90 | 0.81 |
| B | Negative | 0.80 | 0.64 |
| C | Positive | 0.75 | 0.5625 |
| D | Negative | 0.60 | 0.36 |

먼저, 처음에 제기했던 의문을 다시 생각해 보겠습니다.

만약 `기존 Score`와 `변환 후 Score`에 동일한 `Threshold=0.7`을 적용한다면 어떻게 될까요?

`기존 Score`에서는 `A`, `B`, `C`가 `Positive`로 예측됩니다. 따라서 `TP=2`, `FP=1`이므로 `ROC 좌표`는 `(0.5, 1.0)`이 됩니다.

반면 `변환 후 Score`에서는 `A`만 `Positive`로 예측됩니다. 따라서 `TP=1`, `FP=0`이므로 `ROC 좌표`는 `(0.0, 0.5)`가 됩니다.

| 구분 | Threshold | Positive로 예측되는 데이터 | ROC 좌표 (FPR, TPR) |
|---|---|---|---|
| 기존 Score | 0.7 | A, B, C | (0.5, 1.0) |
| 변환 후 Score | 0.7 | A | (0.0, 0.5) |

분명히 동일한 `Threshold`를 사용했지만, 서로 다른 `ROC 좌표`를 얻었습니다.

> **하지만 특정 Threshold에서의 ROC 좌표가 다르다고 해서 ROC Curve 전체가 달라지는 것은 아닙니다.**

앞서 확인한 것처럼 `ROC Curve`는 하나의 `Threshold`가 아니라, `Score`에 따라 분류 결과가 변화하는 지점들을 이용하여 생성하기 때문입니다.

따라서 변환 후 `Score`에서도 동일한 방법으로 `ROC 좌표`를 계산해 보겠습니다.

| Threshold | Positive로 예측되는 데이터 | TP | FP | ROC 좌표 (FPR, TPR) |
|---|---|---:|---:|---|
| 0.81 초과 | 없음 | 0 | 0 | (0.0, 0.0) |
| 0.81 | A | 1 | 0 | (0.0, 0.5) |
| 0.64 | A, B | 1 | 1 | (0.5, 0.5) |
| 0.5625 | A, B, C | 2 | 1 | (0.5, 1.0) |
| 0.36 | A, B, C, D | 2 | 2 | (1.0, 1.0) |

위의 표를 `기존 Score`로 계산한 결과와 비교해 보면 한 가지 특징을 발견할 수 있습니다.

> **각 ROC 좌표에 대응하는 Threshold의 값은 달라졌지만, 실제로 계산된 ROC 좌표들은 모두 동일합니다.**

이러한 결과가 나타나는 이유는 앞서 확인한 `Score Rank`와 관련이 있습니다.

`기존 Score`와 `변환 후 Score` 모두 내림차순으로 정렬하면 `A → B → C → D` 순서가 됩니다.

따라서 `Threshold`를 높은 값에서 낮은 값으로 변화시키면 두 경우 모두 동일한 순서로 데이터가 `Positive`로 예측됩니다.

그 결과 실제 정답에 따라 `TP`와 `FP`가 증가하는 순서도 동일하게 유지됩니다.

즉, 두 경우에서 계산되는 `ROC 좌표`는 동일하며, 앞서 그린 `ROC Curve`도 변하지 않습니다.

> **결국 Strictly Increasing Map을 적용하더라도 Score Rank가 유지되므로 ROC Curve 전체가 동일하게 생성되는 것입니다.**

### **ROC-AUC 계산 결과 비교**

이번에는 앞서 그린 `ROC Curve` 아래의 면적을 직접 계산해 보겠습니다.

`FPR`이 0에서 0.5로 증가하는 구간에서는 `TPR`이 0.5이므로, 해당 구간의 면적은 다음과 같습니다.

$$
A_1 = 0.5 \times 0.5 = 0.25
$$

이후 `FPR`이 0.5에서 1.0으로 증가하는 구간에서는 `TPR`이 1.0이므로, 해당 구간의 면적은 다음과 같습니다.

$$
A_2 = 0.5 \times 1.0 = 0.5
$$

따라서 전체 `AUC`는 다음과 같이 계산됩니다.

$$
AUC = A_1 + A_2 = 0.25 + 0.5 = 0.75
$$

앞서 확인했듯이 `기존 Score`와 `변환 후 Score`에서 생성되는 `ROC Curve`는 동일하므로, 두 경우 모두 `AUC=0.75`입니다.

### **ROC-AUC와 Score Rank의 관계**

앞서 참고했던 [논문](https://www.researchgate.net/publication/222511520_Introduction_to_ROC_analysis)의 `Section 7. Area under an ROC curve (AUC)`에서는 `AUC`의 중요한 통계적 성질을 설명하고 있습니다.

해당 논문에서는 `AUC`가 **무작위로 선택한 `Positive` 데이터와 `Negative` 데이터의 `Score`를 비교했을 때, `Positive` 데이터의 `Score`가 더 높을 확률**과 동등하다고 설명합니다. 단, 이 해석은 두 데이터의 `Score`가 같은 경우를 별도로 고려해야 합니다.

조금 더 쉽게 설명하면, 실제 `Positive` 데이터 중 하나와 `Negative` 데이터 중 하나를 무작위로 선택하여 `Score`를 비교하는 것입니다. 이때 `Positive` 데이터가 더 높은 `Score`를 받을 확률을 계산하면 `AUC`와 동일한 값을 얻을 수 있습니다.

이러한 설명을 앞서 사용했던 `A`, `B`, `C`, `D` 데이터에 적용해 보겠습니다. 실제 `Positive` 데이터는 `A`, `C`이며, 실제 `Negative` 데이터는 `B`, `D`입니다. 여기서 `Positive` 데이터 하나와 `Negative` 데이터 하나를 각각 동일한 확률로 선택하면 총 4개의 조합이 만들어집니다.

| 임의의 Positive 데이터 | 임의의 Negative 데이터 | Score 비교 | 결과 |
|---|---|---|---|
| A | B | 0.90 > 0.80 | O |
| A | D | 0.90 > 0.60 | O |
| C | B | 0.75 < 0.80 | X |
| C | D | 0.75 > 0.60 | O |

위의 표에서 알 수 있듯이 총 4개의 조합 중 `Positive` 데이터의 `Score`가 더 높은 경우는 3개입니다.

각 조합이 선택될 확률은 동일하므로, `Positive` 데이터의 `Score`가 더 높을 확률은 다음과 같습니다.

$$
P(\text{Positive Score} > \text{Negative Score})=\frac{3}{4}=0.75
$$

즉, 이번 예시에서는 무작위로 선택한 `Positive`와 `Negative` 데이터의 `Score`를 비교했을 때, `Positive` 데이터가 더 높은 `Score`를 받을 확률이 75%라는 의미입니다.

이는 앞서 `ROC Curve` 아래의 면적을 이용하여 계산한 `AUC=0.75`와 동일합니다.

그렇다면 `Strictly Increasing Map`을 적용한 경우에는 어떨까요?

기존 `Score`에서 `A`의 `Score`가 `B`보다 높았다면, 변환 후에도 `A`의 `Score`는 `B`보다 높습니다. 마찬가지로 나머지 데이터 간의 대소 관계도 동일하게 유지됩니다.

따라서 `Strictly Increasing Map`을 적용하더라도 위의 4개 조합에 대한 비교 결과는 변하지 않습니다.

결국 `Positive` 데이터의 `Score`가 더 높은 경우는 여전히 3개이므로, 변환 후에도 `AUC=0.75`가 됩니다.

이처럼 `AUC`는 단순히 `Score`의 절대적인 크기를 평가하는 것이 아니라, 실제 `Positive`와 `Negative` 데이터 사이의 상대적인 `Score Rank`를 기준으로 해석할 수 있습니다.

이를 수식으로 표현하면 다음과 같습니다.

$$
\boxed{\operatorname{AUC}(s)=\operatorname{AUC}(g(s))}
$$

여기서 $s$는 전체 데이터에 대한 예측 `Score`를, $g$는 해당 `Score`의 범위에서 엄격하게 증가하는 함수를 의미합니다.

참고로 이번 예시에서는 모든 데이터의 `Score`가 서로 다르지만, 일반적인 `AUC` 계산에서는 `Positive`와 `Negative` 데이터의 `Score`가 같은 경우 해당 비교에 0.5의 가중치를 부여합니다. `Strictly Increasing Map`은 기존의 동점 관계도 유지하므로, 이러한 경우에도 `AUC`는 동일하게 유지됩니다.

> **결국 ROC-AUC는 Score의 절대적인 크기보다 Positive와 Negative 데이터 사이의 상대적인 순서(Rank)에 의해 결정됩니다. 따라서 Strictly Increasing Map을 적용하더라도 Score Rank가 유지되므로 ROC-AUC 역시 동일하게 유지됩니다.**

## **마치며**

이번 글에서는 `Strictly Increasing Map`을 적용하더라도 `ROC-AUC`가 동일하게 유지되는 이유를 살펴보았습니다. 분류 모델과 관련된 논문을 읽던 중, `Strictly Increasing Map`을 적용해도 `ROC-AUC`가 변하지 않는다는 성질을 접한 것이 이번 글을 작성하게 된 계기였습니다.

처음 이 개념을 접했을 때는 "`Score`에 `Strictly Increasing Map`을 적용하면 동일한 `Threshold`에서 계산한 `ROC Curve`의 좌표도 달라지는데, 왜 `ROC-AUC`는 그대로일까?"라는 생각이 먼저 들었습니다.

이러한 의문은 `ROC Curve`를 생성할 때 `Threshold`를 어떻게 설정하는지 살펴보면서 해결할 수 있었습니다. `ROC Curve`는 `Score`에 따라 분류 결과가 변화하는 지점들을 이용하여 생성되며, `Strictly Increasing Map`을 적용하더라도 `Score Rank`가 유지되므로 동일한 `ROC 좌표`들을 얻을 수 있습니다. 따라서 그 아래의 면적인 `AUC`도 동일하게 계산됩니다.

또한 논문을 통해 `AUC`를 `Positive`와 `Negative` 데이터 사이의 `Score` 순위를 비교하는 관점에서도 해석할 수 있다는 사실을 알게 되었습니다. 이를 통해 `ROC-AUC`가 `Score`의 절대적인 크기보다 상대적인 순서(Rank)에 의존한다는 점을 더 명확하게 이해할 수 있었습니다.

솔직히 분류 모델의 `ROC-AUC`를 이렇게 상세하게 살펴보게 될 줄은 몰랐습니다. 이 포스트가 여러분께 도움이 되기를 바라며, 글을 마무리하겠습니다.
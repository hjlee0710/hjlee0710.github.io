---
title: "[Technical Notes] ROC-AUC의 Score Rank 불변성"
categories:
- AI
- Technical Notes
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

위의 `ROC Curve`는 [`"ChestX-ray8: Hospital-Scale Chest X-Ray Database and Benchmarks on Weakly-Supervised Classification and Localization of Common Thorax Diseases"(CVPR, 2017년)`](https://openaccess.thecvf.com/content_cvpr_2017/html/Wang_ChestX-ray8_Hospital-Scale_Chest_CVPR_2017_paper.html) 논문 `Figure 5`의 일부입니다.

해당 논문에서는 흉부 X-ray 이미지에서 여러 질환을 분류하는 다중 라벨 분류 모델의 성능을 ROC Curve로 표현하고 있습니다. 각 곡선은 특정 질환 라벨에 대한 분류 성능을 나타냅니다.

위의 그림에서 알 수 있듯이 X축은 `1 - Specificity`, Y축은 `Sensitivity`로 구성되어 있습니다. [`1 - Specificity`는 `FPR`](../confusion-matrix/#specificity-특이도)과 같고, `Sensitivity`는 의료 분야에서 주로 사용하는 용어로 `TPR`과 동일하다고 생각하시면 되겠습니다.

그렇다면 위의 그래프처럼 `FPR`과 `TPR` 값은 어떻게 결정되는 걸까요?

먼저, 분류 모델이 각 데이터에 대해 예측한 `Score`가 있다고 가정하겠습니다. 이때 `Threshold`를 지정하면 `Score`를 기준으로 `Positive`와 `Negative`를 판정할 수 있습니다.

이렇게 결정된 분류 결과와 실제 정답을 비교하면, 앞서 `Confusion Matrix`에서 언급했던 `TP`, `FP`, `FN`, `TN`의 개수가 결정됩니다. 그리고 이를 이용하여 해당 `Threshold`에서의 `FPR`과 `TPR`을 계산할 수 있습니다.

> **즉, Threshold를 변화시키면서 각 Threshold에 대응하는 `(FPR, TPR)` 좌표를 계산하고, 이러한 점들을 연결하면 ROC Curve가 생성됩니다.**

위의 그래프에서는 각 좌표에 대응하는 `Threshold`가 따로 표시되어 있지 않지만, 실제로는 다양한 `Threshold`에 따른 분류 결과를 이용해 생성된 곡선이라고 이해하시면 되겠습니다.

이렇게 `ROC Curve`를 그래프로 표현할 수도 있지만, 모델의 성능을 하나의 수치로 비교하기 위해 `AUC` 값을 실험 결과로 제시하기도 합니다.

![2]({{ page.img_path }}/2.png){: .shadow .rounded-10}

앞서 살펴본 `ChestX-ray8 논문`에서도 `Figure 5`에 `ROC Curve`를 제시하고, `Table 3`에는 각 질환에 대한 `AUC` 값을 정리하고 있습니다.

`AUC`는 앞서 말씀드렸듯이 `ROC Curve` 아래의 면적이며, 다양한 `Threshold`에서 나타나는 분류 성능을 하나의 수치로 나타낸다는 특징이 있습니다.

> **즉, ROC-AUC는 여러 Threshold에서 나타나는 모델의 분류 성능을 ROC Curve 아래의 면적이라는 하나의 수치로 나타내는 평가 지표입니다.**

`AUC`는 0에서 1 사이의 값을 가지며, 값이 1이면 `Positive` 데이터가 모든 `Negative` 데이터보다 높은 `Score`를 받았음을 의미합니다. 반면 무작위 추측을 나타내는 `ROC Curve`의 대각선은 `AUC`가 0.5이며, 무작위 분류기의 `기대 AUC` 역시 0.5입니다.

## **ROC-AUC의 특징: Score Rank 불변성**

`ROC-AUC`의 중요한 특징 중 하나는 **모델이 출력한 Score의 절대적인 크기가 아니라, 데이터 간 Score의 순서(Rank)에 의해 결정된다는 점**입니다.

이러한 특징을 이해하기 위해서는 먼저 ROC Curve가 생성되는 과정을 살펴볼 필요가 있습니다.

Fawcett(2006)의 Section 5에서는 ROC Curve를 생성하기 위해 데이터를 Score의 내림차순으로 정렬한 뒤, 각 데이터의 실제 정답에 따라 `TP` 또는 `FP`를 증가시키는 방법을 설명하고 있습니다.

이러한 과정은 Threshold를 높은 값에서 낮은 값으로 변경하면서 각 데이터의 분류 결과를 계산하는 것과 대응됩니다.

- Threshold가 낮아지면서 실제 Positive 데이터가 Positive로 판정되면 TPR이 증가합니다.
- Threshold가 낮아지면서 실제 Negative 데이터가 Positive로 판정되면 FPR이 증가합니다.

따라서 **서로 다른 모델에서 데이터 간 Score Rank와 동점 관계가 동일하다면, ROC Curve를 구성하는 TPR과 FPR의 변화 과정도 동일하게 나타납니다.**

결국 ROC Curve 아래의 면적인 AUC 역시 동일하게 계산됩니다.

이러한 특징은 Fawcett(2006)의 Section 7에서도 확인할 수 있습니다.

해당 논문에서는 AUC가 무작위로 선택된 Positive 데이터에 대해 모델이 무작위로 선택된 Negative 데이터보다 높은 순위를 부여할 확률과 동등하다는 통계적 성질을 설명하고 있습니다.

동점인 Score에는 0.5의 기여를 부여한다는 점을 고려하면, ROC-AUC는 Positive와 Negative 데이터 사이의 상대적인 순서를 평가한다고 이해할 수 있습니다.

## **Score Rank를 보존하는 변환에도 ROC-AUC가 동일한 이유**

앞서 살펴본 것처럼 ROC-AUC는 Score의 절대적인 크기보다 데이터 간 순서에 의해 결정됩니다.

그렇다면 모델이 출력한 Score의 크기를 변경하더라도 순서만 동일하다면 AUC는 변하지 않을까요?

이를 설명하기 위해 `Strictly Increasing Map(엄격한 증가 함수)`이라는 개념을 살펴보겠습니다.

Strictly Increasing Map은 입력값이 증가하면 출력값도 반드시 증가하는 함수입니다. 따라서 다음과 같은 관계가 성립합니다.

$$
a>b \iff g(a)>g(b)
$$

여기서 $g$는 엄격한 증가 함수입니다.

예를 들어, $0\leq x\leq1$ 범위에서 $g(x)=x^2$은 엄격한 증가 함수에 해당합니다.

다음과 같이 네 데이터에 대한 모델의 예측 결과가 있다고 가정하겠습니다.

| 데이터 | 실제 정답 | 기존 Score | 변환 후 Score |
|---|---|---|---|
| A | Positive | 0.9 | 0.81 |
| B | Negative | 0.8 | 0.64 |
| C | Positive | 0.6 | 0.36 |
| D | Negative | 0.4 | 0.16 |

제곱 함수를 적용하면서 각 데이터의 Score는 변경되었지만, Rank는 `A > B > C > D`로 동일하게 유지됩니다.

따라서 ROC Curve의 형태도 동일하게 유지되고, 두 경우 모두 AUC는 0.75로 계산됩니다.

이러한 관계는 Threshold에서도 확인할 수 있습니다.

모델의 예측 Score를 $s$, Threshold를 $t$라고 하면, 엄격한 증가 함수 $g$에 대해 다음 관계가 성립합니다.

$$
s>t \iff g(s)>g(t)
$$

즉, 모델의 Score와 Threshold에 동일한 엄격한 증가 함수를 적용하면 Positive와 Negative를 구분하는 결과가 변하지 않습니다.

따라서 모든 Threshold에 대응하는 ROC Curve의 좌표 역시 동일하게 유지됩니다.

이를 수식으로 정리하면 다음과 같습니다.

$$
\boxed{\mathrm{AUC}(s)=\mathrm{AUC}(g(s))}
$$

**결국 ROC-AUC는 Score Rank를 보존하는 엄격한 증가 함수에 대해 불변(Invariant)이라는 특징을 갖습니다.**

다만 이것은 특정 Threshold에서 계산한 TPR이나 FPR이 언제나 동일하다는 뜻은 아닙니다. Score를 변환할 때 Threshold도 대응하여 변환해야 동일한 분류 결과가 유지됩니다.

## **마치며**

이번 글에서는 ROC-AUC가 Score Rank를 보존하는 변환에 영향을 받지 않는 이유를 살펴보았습니다.

ROC-AUC는 다양한 Threshold에서 나타나는 모델의 분류 성능을 하나의 값으로 나타내는 지표이며, 특히 Positive와 Negative 데이터를 구분하는 상대적인 순서가 중요하다는 특징을 갖습니다.

이러한 특징을 이해하면 Score의 크기와 순서가 성능 평가에 어떤 영향을 주는지 구분할 수 있으며, 모델의 Calibration이나 Ensemble 기법을 이해할 때에도 활용할 수 있습니다.

## **참고문헌**

1. Fawcett, T. (2006). *An Introduction to ROC Analysis*. Pattern Recognition Letters, 27(8), 861–874. https://doi.org/10.1016/j.patrec.2005.10.010
2. Hanley, J. A., & McNeil, B. J. (1982). *The Meaning and Use of the Area Under a Receiver Operating Characteristic (ROC) Curve*. Radiology, 143(1), 29–36. https://doi.org/10.1148/radiology.143.1.7063747
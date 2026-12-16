---
title: "[Mathemetics] 회전 행렬의 역행렬과 전치 행렬이 동일한 이유"
categories:
- Mathematics
math: true
img_path: "/assets/img/posts/mathemetics/2026-12-10-rotation-matrix-feature"
tags: [mathematics, linear algebra, rotation matrix, orthogonal matrix, orthonormality, inverse matrix, transpose matrix]
---

> **해당 포스트는 `"Modern Robotics: Mechanics, Planning, and Control"`과 Gilbert Strang 교수의 MIT Linear Algebra 강의를 기반으로 작성했습니다.**
{: .prompt-info}

## **들어가기 전에**

`Computer Vision`이나 `Robotics`에서는 서로 다른 좌표계에서 표현된 점을 변환하기 위해 `Rotation Matrix(회전 행렬)`를 사용하는 경우가 많습니다.

대표적으로 `Camera Projection Equation`에서는 `World Coordinate System(월드 좌표계)`에서 표현된 3차원 점을 `Camera Coordinate System(카메라 좌표계)`에서 표현된 점으로 변환하기 위해 다음과 같은 식을 사용합니다.

$$
\mathbf{X}_{cam}=R\mathbf{X}_w+\mathbf{t}
$$

여기서 $$R$$은 월드 좌표계에서 카메라 좌표계로의 회전을 나타내는 `Rotation Matrix`이며, $$\mathbf{t}$$는 `Translation Vector(이동 벡터)`입니다.

반대로 카메라 좌표계에서 표현된 3차원 점을 월드 좌표계에서 표현된 점으로 변환하기 위해서는 다음과 같은 연산을 수행해야 합니다.

$$
\mathbf{X}_w=R^{-1}(\mathbf{X}_{cam}-\mathbf{t})
$$

그런데 `Rotation Matrix`는 일반적인 행렬과 달리 역행렬과 전치 행렬이 동일하다는 특성을 가지고 있습니다.

$$
\boxed{R^{-1}=R^T}
$$

따라서 위의 식을 다음과 같이 표현할 수 있습니다.

$$
\mathbf{X}_w=R^T(\mathbf{X}_{cam}-\mathbf{t})
$$

그렇다면 왜 `Rotation Matrix`에서는 역행렬과 전치 행렬이 동일한 것일까요?

이번 포스트에서는 행렬을 구성하는 벡터들의 특성과 벡터의 내적을 기반으로 해당 성질이 성립하는 이유를 살펴보도록 하겠습니다.

## **행렬의 벡터 표현**

본격적으로 `Rotation Matrix`의 특성을 살펴보기에 앞서 행렬을 벡터 단위로 표현하는 방법에 대해 알아보겠습니다.

일반적으로 행렬은 여러 개의 `열벡터(Column Vector)` 또는 `행벡터(Row Vector)`로 구성되어 있다고 볼 수 있습니다.

예를 들어 다음과 같은 $$3\times3$$ 행렬 $$A$$가 있다고 가정하겠습니다.

$$
A=
\begin{bmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{bmatrix}
$$

위의 행렬을 구성하는 각각의 열을 하나의 벡터로 표현하면 다음과 같습니다.

$$
\mathbf{a}_1=
\begin{bmatrix}
a_{11}\\
a_{21}\\
a_{31}
\end{bmatrix},
\quad
\mathbf{a}_2=
\begin{bmatrix}
a_{12}\\
a_{22}\\
a_{32}
\end{bmatrix},
\quad
\mathbf{a}_3=
\begin{bmatrix}
a_{13}\\
a_{23}\\
a_{33}
\end{bmatrix}
$$

따라서 기존의 행렬 $$A$$는 다음과 같이 세 개의 열벡터를 나란히 배치한 형태로 표현할 수 있습니다.

$$
A=
\begin{bmatrix}
\mathbf{a}_1 & \mathbf{a}_2 & \mathbf{a}_3
\end{bmatrix}
$$

마찬가지로 각각의 행을 하나의 벡터로 표현할 수도 있습니다.

이번 포스트에서는 `Rotation Matrix`를 구성하는 열벡터들의 특성을 이용하여 역행렬과 전치 행렬 사이의 관계를 살펴볼 예정이므로, 위와 같은 열벡터 표현을 사용하도록 하겠습니다.

## **벡터의 내적과 행렬 연산**

### **Dot Product (내적)**

두 실수 벡터의 `Dot Product(내적)`은 서로 대응하는 벡터의 성분들을 각각 곱한 후 그 결과를 모두 더하는 연산입니다.

예를 들어 다음과 같은 두 열벡터가 있다고 가정하겠습니다.

$$
\mathbf{a}=
\begin{bmatrix}
a_1\\
a_2\\
a_3
\end{bmatrix},
\quad
\mathbf{b}=
\begin{bmatrix}
b_1\\
b_2\\
b_3
\end{bmatrix}
$$

두 벡터의 내적은 다음과 같이 계산할 수 있습니다.

$$
\mathbf{a}\cdot\mathbf{b}
=
a_1b_1+a_2b_2+a_3b_3
$$

그런데 이러한 내적 연산은 행렬의 곱을 이용하여 표현할 수도 있습니다.

먼저 열벡터인 $$\mathbf{a}$$를 `Transpose(전치)`하면 다음과 같은 행벡터가 됩니다.

$$
\mathbf{a}^T=
\begin{bmatrix}
a_1 & a_2 & a_3
\end{bmatrix}
$$

이때 두 벡터 사이의 행렬 곱을 계산하면 다음과 같습니다.

$$
\begin{aligned}
\mathbf{a}^T\mathbf{b}
&=
\begin{bmatrix}
a_1 & a_2 & a_3
\end{bmatrix}
\begin{bmatrix}
b_1\\
b_2\\
b_3
\end{bmatrix}\\
&=a_1b_1+a_2b_2+a_3b_3
\end{aligned}
$$

위의 결과는 앞서 살펴본 내적의 계산 결과와 동일합니다.

> **즉, 두 실수 열벡터의 내적은 하나의 열벡터를 전치한 후 다른 열벡터와 행렬의 곱을 수행하는 것으로 표현할 수 있습니다.**

$$
\boxed{\mathbf{a}\cdot\mathbf{b}=\mathbf{a}^T\mathbf{b}}
$$

### **Dot Product의 기하학적 의미**

앞서 살펴본 내적은 벡터의 각 성분을 이용하여 계산하는 방법입니다.

하지만 내적은 두 벡터의 크기와 두 벡터 사이의 각도를 이용하여 다음과 같이 표현할 수도 있습니다.

$$
\mathbf{a}\cdot\mathbf{b}
=
\|\mathbf{a}\|\|\mathbf{b}\|\cos\theta
$$

![1]({{ page.img_path }}/1.png){: .shadow .rounded-10 width='400'}

여기서 각 기호의 의미는 다음과 같습니다.

- $$\|\mathbf{a}\|$$: 벡터 a의 크기
- $$\|\mathbf{b}\|$$: 벡터 b의 크기
- $\theta$: 두 벡터 사이의 각도

따라서 두 벡터 사이의 내적을 이용하면 두 벡터의 기하학적인 관계를 확인할 수 있습니다.

특히 이번 포스트에서 주목해야 할 부분은 다음 두 가지 경우입니다.

#### **Case 1. 서로 직교하는 두 벡터의 내적**

크기가 0이 아닌 두 벡터가 서로 직교한다면 두 벡터 사이의 각도는 90°입니다.

이때 두 벡터의 내적은 다음과 같습니다.

$$
\begin{aligned}
\mathbf{a}^T\mathbf{b}
&=\|\mathbf{a}\|\|\mathbf{b}\|\cos90^\circ\\
&=0
\end{aligned}
$$

즉, 서로 직교하는 두 벡터의 내적은 0입니다.

#### **Case 2. 벡터와 자기 자신 사이의 내적**

크기가 0이 아닌 벡터를 자기 자신과 내적하는 경우 두 벡터 사이의 각도는 0°입니다.

따라서 다음과 같은 관계가 성립합니다.

$$
\begin{aligned}
\mathbf{a}^T\mathbf{a}
&=\|\mathbf{a}\|\|\mathbf{a}\|\cos0^\circ\\
&=\|\mathbf{a}\|^2
\end{aligned}
$$

만약 해당 벡터가 크기가 1인 `Unit Vector(단위벡터)`라면 다음과 같습니다.

$$
\mathbf{a}^T\mathbf{a}=1
$$

> **즉, 서로 직교하는 두 벡터의 내적은 0이며, 단위벡터를 자기 자신과 내적한 결과는 1입니다.**

이러한 두 가지 특성은 이후 `Rotation Matrix`의 역행렬과 전치 행렬이 동일하다는 것을 증명하는 데 사용됩니다.

## **Orthogonal과 Orthonormal**

앞서 살펴본 내적의 특성을 기반으로 `Orthogonal`과 `Orthonormal`이라는 개념에 대해 알아보겠습니다.

![2]({{ page.img_path }}/2.png){: .shadow .rounded-10 width='400'}

### **Orthogonal (직교)**

크기가 0이 아닌 두 벡터 사이의 각도가 90°인 경우 두 벡터는 서로 직교한다고 합니다.

따라서 서로 직교하는 두 벡터는 다음과 같은 조건을 만족합니다.

$$
\mathbf{a}^T\mathbf{b}=0
$$

하지만 두 벡터가 서로 직교한다고 해서 반드시 각 벡터의 크기가 1인 것은 아닙니다.

예를 들어 다음 두 벡터를 살펴보겠습니다.

$$
\mathbf{a}=
\begin{bmatrix}
2\\
0
\end{bmatrix},
\quad
\mathbf{b}=
\begin{bmatrix}
0\\
3
\end{bmatrix}
$$

두 벡터의 내적은 0이지만 각 벡터의 크기는 각각 2와 3입니다.

즉, `Orthogonal`은 벡터의 크기가 아닌 벡터 사이의 직교 관계를 나타내는 개념입니다.

### **Orthonormal (정규직교)**

`Orthonormal(정규직교)`은 벡터들이 서로 직교하면서 동시에 각 벡터의 크기가 1인 경우를 의미합니다.

예를 들어 다음과 같은 두 벡터가 있다고 가정하겠습니다.

$$
\mathbf{a}=
\begin{bmatrix}
1\\
0
\end{bmatrix},
\quad
\mathbf{b}=
\begin{bmatrix}
0\\
1
\end{bmatrix}
$$

두 벡터는 다음과 같은 조건을 만족합니다.

$$
\mathbf{a}^T\mathbf{b}=0
$$

$$
\mathbf{a}^T\mathbf{a}
=
\mathbf{b}^T\mathbf{b}
=1
$$

즉, 두 벡터는 서로 직교하면서 각각의 크기가 1이므로 정규직교 관계를 만족합니다.

두 개념의 차이를 정리하면 다음과 같습니다.

| 구분 | 서로 다른 벡터 사이의 내적 | 각 벡터의 크기 |
|:---:|:---:|:---:|
| Orthogonal | 0 | 1일 필요는 없음 |
| Orthonormal | 0 | 1 |

## **Rotation Matrix의 기하학적 특성**

`Rotation Matrix(회전 행렬)`는 벡터를 원점을 기준으로 회전시키는 선형 변환을 행렬로 표현한 것입니다.

여기서 회전 변환의 중요한 특징은 벡터의 방향은 변경할 수 있지만 벡터의 크기와 벡터 사이의 각도는 유지한다는 것입니다.

예를 들어 2차원 공간에서 각각 X축과 Y축의 양의 방향을 나타내는 두 단위벡터가 있다고 가정하겠습니다.

![3]({{ page.img_path }}/3.png){: .shadow .rounded-10 width='400'}

$$
\mathbf{e}_1=
\begin{bmatrix}
1\\
0
\end{bmatrix},
\quad
\mathbf{e}_2=
\begin{bmatrix}
0\\
1
\end{bmatrix}
$$

두 벡터는 각각의 크기가 1이며, 서로 90°를 이루고 있으므로 정규직교 관계를 만족합니다.

이때 두 벡터에 동일한 회전 행렬 $$R$$을 적용하면 다음과 같습니다.

$$
\mathbf{r}_1=R\mathbf{e}_1,
\quad
\mathbf{r}_2=R\mathbf{e}_2
$$

회전 변환은 벡터의 크기와 벡터 사이의 각도를 유지하므로 회전 이후의 두 벡터 역시 정규직교 관계를 만족합니다.

그런데 여기서 주목해야 할 점은 회전 이후의 벡터들이 바로 회전 행렬을 구성하는 열벡터에 해당한다는 것입니다.

이를 3차원 공간에서 살펴보겠습니다.

$$
R=
\begin{bmatrix}
r_{11} & r_{12} & r_{13}\\
r_{21} & r_{22} & r_{23}\\
r_{31} & r_{32} & r_{33}
\end{bmatrix}
=
\begin{bmatrix}
\mathbf{r}_1 & \mathbf{r}_2 & \mathbf{r}_3
\end{bmatrix}
$$

3차원 공간의 각 좌표축 방향을 나타내는 `Standard Basis Vector(표준 기저벡터)`는 다음과 같습니다.

$$
\mathbf{e}_1=
\begin{bmatrix}
1\\0\\0
\end{bmatrix},
\quad
\mathbf{e}_2=
\begin{bmatrix}
0\\1\\0
\end{bmatrix},
\quad
\mathbf{e}_3=
\begin{bmatrix}
0\\0\\1
\end{bmatrix}
$$

먼저 첫 번째 표준 기저벡터에 회전 행렬을 곱해보겠습니다.

$$
\begin{aligned}
R\mathbf{e}_1
&=
\begin{bmatrix}
r_{11} & r_{12} & r_{13}\\
r_{21} & r_{22} & r_{23}\\
r_{31} & r_{32} & r_{33}
\end{bmatrix}
\begin{bmatrix}
1\\0\\0
\end{bmatrix}\\
&=
\begin{bmatrix}
r_{11}\\r_{21}\\r_{31}
\end{bmatrix}\\
&=\mathbf{r}_1
\end{aligned}
$$

마찬가지로 나머지 두 표준 기저벡터에 대해서도 다음과 같은 관계가 성립합니다.

$$
R\mathbf{e}_2=\mathbf{r}_2
$$

$$
R\mathbf{e}_3=\mathbf{r}_3
$$

즉, 회전 행렬을 구성하는 각각의 열벡터는 `표준 기저벡터`에 해당 회전 변환을 적용한 결과입니다.

표준 기저벡터들은 서로 정규직교 관계를 만족하며, 회전 변환은 벡터의 크기와 벡터 사이의 각도를 유지합니다.

> **따라서 회전 행렬을 구성하는 열벡터들은 서로 직교하며, 각각의 크기는 1입니다. 즉, 회전 행렬의 열벡터들은 정규직교 관계를 만족합니다.**

## **회전 행렬의 역행렬과 전치 행렬이 동일한 이유**

지금까지 살펴본 회전 행렬의 열벡터들이 만족하는 특성을 수식으로 정리하면 다음과 같습니다.

$$
R=
\begin{bmatrix}
\mathbf{r}_1 & \mathbf{r}_2 & \mathbf{r}_3
\end{bmatrix}
$$

각각의 열벡터는 크기가 1인 단위벡터이므로 다음과 같은 관계가 성립합니다.

$$
\begin{aligned}
\mathbf{r}_1^T\mathbf{r}_1&=1\\
\mathbf{r}_2^T\mathbf{r}_2&=1\\
\mathbf{r}_3^T\mathbf{r}_3&=1
\end{aligned}
$$

또한 서로 다른 열벡터들은 서로 직교하므로 다음과 같은 관계가 성립합니다.

$$
\begin{aligned}
\mathbf{r}_1^T\mathbf{r}_2&=0\\
\mathbf{r}_1^T\mathbf{r}_3&=0\\
\mathbf{r}_2^T\mathbf{r}_3&=0
\end{aligned}
$$

실수 벡터의 내적에서는 교환법칙이 성립하므로 위의 내적에서 두 벡터의 순서를 바꾸어도 결과는 동일합니다.

### **Rotation Matrix와 Transpose Matrix의 곱**

먼저 회전 행렬 $$R$$을 전치하면 다음과 같습니다.

$$
R^T=
\begin{bmatrix}
\mathbf{r}_1^T\\
\mathbf{r}_2^T\\
\mathbf{r}_3^T
\end{bmatrix}
$$

이때 전치 행렬 $$R^T$$와 기존 회전 행렬 $$R$$의 곱을 계산하면 다음과 같습니다.

$$
\begin{aligned}
R^TR
&=
\begin{bmatrix}
\mathbf{r}_1^T\\
\mathbf{r}_2^T\\
\mathbf{r}_3^T
\end{bmatrix}
\begin{bmatrix}
\mathbf{r}_1 & \mathbf{r}_2 & \mathbf{r}_3
\end{bmatrix}\\[6pt]
&=
\begin{bmatrix}
\mathbf{r}_1^T\mathbf{r}_1 &
\mathbf{r}_1^T\mathbf{r}_2 &
\mathbf{r}_1^T\mathbf{r}_3\\
\mathbf{r}_2^T\mathbf{r}_1 &
\mathbf{r}_2^T\mathbf{r}_2 &
\mathbf{r}_2^T\mathbf{r}_3\\
\mathbf{r}_3^T\mathbf{r}_1 &
\mathbf{r}_3^T\mathbf{r}_2 &
\mathbf{r}_3^T\mathbf{r}_3
\end{bmatrix}
\end{aligned}
$$

위의 행렬에서 각 성분은 기존 회전 행렬을 구성하는 열벡터들 사이의 내적에 해당합니다.

앞서 살펴본 열벡터들의 `정규직교성`을 적용하면 다음과 같습니다.

- 대각 성분(Diagonal Element)
: 동일한 열벡터 사이의 내적이므로 1입니다.

- 비대각 성분(Off-diagonal Element)
: 서로 다른 열벡터 사이의 내적이므로 0입니다.

따라서 최종적으로 다음과 같은 행렬이 도출됩니다.

$$
R^TR=
\begin{bmatrix}
1&0&0\\
0&1&0\\
0&0&1
\end{bmatrix}
=I
$$

여기서 $$I$$는 $$3\times3$$ `Identity Matrix(단위 행렬)`입니다.

$$
\boxed{R^TR=I}
$$

### **Inverse Matrix와 Transpose Matrix 사이의 관계**

일반적으로 역행렬이 존재하는 정방행렬 $$A$$에 대해서 다음과 같은 관계가 성립합니다.

$$
A^{-1}A=AA^{-1}=I
$$

앞서 도출한 회전 행렬의 특성을 다시 살펴보겠습니다.

$$
R^TR=I
$$

위의 식에서 $$R$$은 정방행렬이며 $$R^T$$가 왼쪽 역행렬의 역할을 하므로, $$R$$은 역행렬을 가집니다.

따라서 양변의 오른쪽에 회전 행렬의 역행렬인 $$R^{-1}$$을 곱할 수 있습니다.

$$
\begin{aligned}
R^TRR^{-1}&=IR^{-1}\\
R^T(RR^{-1})&=R^{-1}\\
R^TI&=R^{-1}\\
R^T&=R^{-1}
\end{aligned}
$$

결과적으로 다음과 같은 관계가 성립합니다.

$$
\boxed{R^{-1}=R^T}
$$

또한 위의 관계를 이용하면 다음과 같은 식 역시 성립한다는 것을 확인할 수 있습니다.

$$
RR^T=RR^{-1}=I
$$

따라서 회전 행렬은 다음 두 가지 관계를 모두 만족합니다.

$$
\boxed{R^TR=RR^T=I}
$$

> **즉, 회전 행렬의 역행렬과 전치 행렬이 동일한 이유는 회전 행렬을 구성하는 열벡터들이 정규직교 관계를 만족하기 때문입니다.**

## **Rotation Matrix와 Orthogonal Matrix의 관계**

지금까지 살펴본 것처럼 회전 행렬은 열벡터들이 정규직교 관계를 만족하며, 역행렬과 전치 행렬이 동일하다는 특성을 가집니다.

그렇다면 이러한 특성은 회전 행렬에서만 성립하는 것일까요? 이를 이해하기 위해 먼저 정규직교하는 열벡터로 구성된 행렬을 살펴보겠습니다.

### **Orthonormal Matrix (정규직교 행렬)**

정규직교하는 열벡터로 구성된 행렬을 `Orthonormal Matrix(정규직교 행렬)`라고 합니다.

예를 들어 다음과 같은 $$m\times n$$ 크기의 Orthonormal Matrix $$Q$$가 있다고 가정하겠습니다.

$$
Q=\begin{bmatrix}
\mathbf{q}_1&\mathbf{q}_2&\cdots&\mathbf{q}_n
\end{bmatrix}
$$

각 열벡터가 정규직교 관계를 만족한다면 다음과 같은 관계가 성립합니다.

$$
\mathbf{q}_i^T\mathbf{q}_j=
\begin{cases}
1 & i=j\\
0 & i\neq j
\end{cases}
$$

따라서 앞서 회전 행렬에서 살펴본 것과 동일한 방식으로 $$Q^TQ$$를 계산하면 다음과 같은 결과를 얻을 수 있습니다.

$$
\boxed{Q^TQ=I_n}
$$

여기서 $$I_n$$은 $$n\times n$$ 단위 행렬입니다. 정규직교하는 열벡터들은 선형독립이므로 이러한 행렬은 $$m\geq n$$인 경우에 존재할 수 있습니다.

이때 주목해야 할 점은 `Orthonormal Matrix`가 반드시 정방행렬일 필요는 없다는 것입니다. 예를 들어 다음과 같은 $$3\times2$$ 행렬을 살펴보겠습니다.

$$
Q=\begin{bmatrix}
1&0\\
0&1\\
0&0
\end{bmatrix}
$$

두 열벡터는 서로 직교하며 각각의 크기가 1이므로 정규직교 관계를 만족합니다. 실제로 행렬의 곱을 계산하면 다음과 같습니다.

$$
Q^TQ=
\begin{bmatrix}
1&0&0\\
0&1&0
\end{bmatrix}
\begin{bmatrix}
1&0\\
0&1\\
0&0
\end{bmatrix}
=\begin{bmatrix}
1&0\\
0&1
\end{bmatrix}=I_2
$$

하지만 반대 순서로 행렬의 곱을 수행하면 다음과 같습니다.

$$
QQ^T=
\begin{bmatrix}
1&0\\
0&1\\
0&0
\end{bmatrix}
\begin{bmatrix}
1&0&0\\
0&1&0
\end{bmatrix}
=\begin{bmatrix}
1&0&0\\
0&1&0\\
0&0&0
\end{bmatrix}\neq I_3
$$

즉, 위의 행렬은 정규직교 행렬에 해당하지만 정방행렬이 아니므로 일반적인 의미의 역행렬은 존재하지 않습니다.

### **Orthogonal Matrix (직교 행렬)**

우리가 참고하고 있는 [MIT 강의 자료](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/7ac32be444c25e48590f47573833ccc6_MIT18_06SCF11_Ses2.4sum.pdf)에서는 `Orthonormal Matrix`와 `Orthogonal Matrix`의 관계를 다음과 같이 설명합니다.

> **A square orthonormal matrix Q is called an orthogonal matrix.**
>
> 정방 정규직교 행렬 Q를 직교 행렬이라고 합니다.

즉, 정규직교하는 열벡터로 구성된 실수 행렬 중 정방행렬에 해당하는 행렬을 `Orthogonal Matrix(직교 행렬)`라고 합니다.

일반적인 직교 행렬을 $$Q$$라고 표현하면 다음과 같은 관계가 성립합니다.

$$
Q^TQ=I
$$

이때 $$Q$$는 정방행렬이므로 앞서 회전 행렬에서 살펴본 것과 마찬가지로 다음과 같은 관계가 성립합니다.

$$
\boxed{Q^{-1}=Q^T}
$$

따라서 다음과 같은 관계도 성립합니다.

$$
Q^TQ=QQ^T=I
$$

> **즉, 역행렬과 전치 행렬이 동일하다는 특성은 회전 행렬만의 특성이 아닌 직교 행렬의 일반적인 특성입니다.**

> **벡터와 행렬에서의 Orthogonal과 Orthonormal**
> : 앞서 벡터에서는 `Orthogonal(직교)`과 `Orthonormal(정규직교)`을 구분했습니다. 벡터들이 서로 직교하면서 각각의 크기가 1인 경우를 `Orthonormal`이라고 했습니다.
> : 하지만 행렬에서는 `Orthogonal Matrix`라는 용어 자체가 열벡터들의 정규직교성을 포함하고 있습니다.
> : 이번 포스트에서 참고한 MIT의 Linear Algebra 강의 자료에서는 정규직교하는 열벡터로 구성된 행렬을 `Orthonormal Matrix`라고 하며, 그중 정방행렬에 해당하는 행렬을 `Orthogonal Matrix`라고 정의합니다.
> : 즉, 벡터에서는 직교 관계에 단위벡터라는 조건을 추가하면 정규직교 관계가 되지만, 행렬에서는 정규직교 행렬에 정방행렬이라는 조건을 추가하면 직교 행렬이 됩니다.
> : 따라서 벡터와 행렬에서 사용하는 `Orthogonal`과 `Orthonormal`이라는 용어의 정의를 구분해서 이해할 필요가 있습니다.
{: .prompt-info}

### **Special Orthogonal Matrix (특수 직교 행렬)**

그렇다면 모든 `Orthogonal Matrix`가 `Rotation Matrix`에 해당할까요?

모든 회전 행렬은 직교 행렬에 해당하지만, 모든 직교 행렬이 회전 행렬인 것은 아닙니다.

이를 구분하기 위해서는 `Determinant(행렬식)`에 대해 살펴볼 필요가 있습니다.

직교 행렬은 다음과 같은 특성을 만족합니다.

$$
Q^TQ=I
$$

위의 식의 양변에 행렬식을 적용하면 다음과 같습니다.

$$
\begin{aligned}
\det(Q^TQ)&=\det(I)\\
\det(Q^T)\det(Q)&=1\\
\det(Q)^2&=1
\end{aligned}
$$

따라서 직교 행렬의 행렬식은 다음 두 가지 값 중 하나입니다.

$$
\det(Q)=\pm1
$$

이때 3차원 공간에서 행렬식이 1인 직교 행렬은 회전 변환을 나타내며, 행렬식이 -1인 직교 행렬은 반사를 포함하는 변환을 나타냅니다.

예를 들어 다음과 같은 2차원 행렬이 있다고 가정하겠습니다.

![4]({{ page.img_path }}/4.png){: .shadow .rounded-10 width='400'}

$$
Q=
\begin{bmatrix}
1&0\\
0&-1
\end{bmatrix}
$$

위의 행렬은 다음 조건을 만족합니다.

$$
Q^TQ=I
$$

하지만 행렬식은 -1이며, 벡터에 해당 행렬을 적용하면 Y축 성분의 부호가 반전됩니다.

$$
Q
\begin{bmatrix}
x\\y
\end{bmatrix}
=
\begin{bmatrix}
x\\-y
\end{bmatrix}
$$

이는 벡터를 X축을 기준으로 반사시키는 변환이므로 순수한 회전 변환에 해당하지 않습니다.

이처럼 직교 행렬 중 행렬식이 1인 행렬을 `Special Orthogonal Matrix(특수 직교 행렬)`라고 합니다. 2차원 및 3차원 공간에서 이러한 행렬은 순수한 회전 변환을 나타냅니다.

3차원 공간에서의 직교 행렬과 회전 행렬의 군(Group)은 다음과 같이 정의할 수 있습니다.

- **Orthogonal Group (직교군)**
: $$O(3)=\{Q\in\mathbb{R}^{3\times3}\mid Q^TQ=I\}$$

- **Special Orthogonal Group (특수 직교군)**
: $$SO(3)=\{R\in\mathbb{R}^{3\times3}\mid R^TR=I,\ \det(R)=1\}$$

따라서 다음과 같은 포함 관계가 성립합니다.

$$
SO(3)\subsetneq O(3)
$$

즉, 3차원 공간에서의 회전 행렬은 `Special Orthogonal Group`인 $$SO(3)$$에 속합니다. `Computer Vision`이나 `Robotics` 분야의 논문을 읽다 보면 $$R\in SO(3)$$라는 표현을 쓰는 경우를 간혹 볼 수 있으실 겁니다.

## **마치며**

이번 포스트에서는 회전 행렬의 역행렬과 전치 행렬이 동일한 이유를 살펴보았습니다.

회전 변환은 벡터의 크기와 벡터 사이의 각도를 유지하므로, 회전 행렬을 구성하는 열벡터들은 정규직교 관계를 만족합니다.

이러한 열벡터들의 정규직교성으로 인해 회전 행렬과 전치 행렬의 곱은 단위 행렬이 되며, 최종적으로 다음과 같은 관계가 성립합니다.

$$
R^TR=I
\quad\Longrightarrow\quad
R^{-1}=R^T
$$

또한 해당 성질은 회전 행렬만의 특성이 아니라 `Orthogonal Matrix`가 가지는 일반적인 특성이라는 것도 살펴보았습니다.

이러한 특성을 이용하면 `Computer Vision`이나 `Robotics`에서 서로 다른 좌표계 사이의 회전 변환을 되돌릴 때 역행렬을 직접 계산하지 않고 전치 행렬을 이용할 수 있습니다.

저는 학사 때 선형대수학을 공부했었는데, 다 까먹었다가 `Rotation Matrix`를 다루다 보니 자연스럽게 다시 선형대수학을 살펴본 것 같습니다. 매번 생각하는 거지만 선형대수는 참 재미있는 것 같습니다.

이 포스트가 도움이 되었기를 바랍니다. 감사합니다.

## **References**

- Kevin M. Lynch and Frank C. Park, *Modern Robotics: Mechanics, Planning, and Control*, Cambridge University Press, 2017.
  - Chapter 3, Section 3.2.1, Rotation Matrices.
  - Equations (3.17)–(3.19): Unit Norm and Orthogonality Conditions.
  - Definitions 3.1 and 3.2: Special Orthogonal Groups SO(3) and SO(2).
  - Proposition 3.1: Inverse and Transpose of a Rotation Matrix.
  - Proposition 3.4: Length Preservation under Rotation.
  - [Modern Robotics - Rotation Matrices (Part 1 of 2)](https://modernrobotics.northwestern.edu/nu-gm-book-resource/3-2-1-rotation-matrices-part-1-of-2/)
- Gilbert Strang, *Matrix Methods in Data Analysis, Signal Processing, and Machine Learning*, MIT OpenCourseWare, 18.065, Spring 2018.
  - Lecture 3: Orthonormal Columns and Orthogonal Matrices.
  - Problem 4: Preservation of Lengths and Inner Products.
  - [Lecture 3: Orthonormal Columns in Q Give Q'Q = I](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/resources/lecture-3-orthonormal-columns-in-q-give-q2019q-i/)
- MIT OpenCourseWare, *18.06SC Linear Algebra*, Fall 2011, Lecture 17.
  - p. 1, Orthonormal Vectors.
  - p. 1, Orthonormal Matrix and Orthogonal Matrix.
  - [Orthogonal matrices and Gram-Schmidt](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/7ac32be444c25e48590f47573833ccc6_MIT18_06SCF11_Ses2.4sum.pdf)
---
title: "[Mathematics] Affine Transformation과 Homogeneous Coordinates"
categories:
- Mathematics
math: true
tags: [linear algebra, affine transformation, homogeneous coordinates, computer vision]
---

## **들어가기 전에**

`Computer Vision` 분야에서 서로 다른 좌표계 간의 좌표를 변환할 때 `회전(Rotation)`과 `평행이동(Translation)`을 이용하는 경우가 많습니다.

대표적인 예시로 `World Coordinate System`에서 표현된 3차원 점의 좌표를 `Camera Coordinate System`에서 표현된 좌표로 변환하는 식이 있습니다.

$$
\boxed{
\mathbf{X}_{cam}=R\mathbf{X}_w+\mathbf{t}
}
$$

위의 식은 `Homogeneous Coordinates(동차좌표)`를 이용하여 다음과 같이 하나의 행렬 곱셈으로 표현할 수 있습니다.

$$
\boxed{
\begin{bmatrix}
\mathbf{X}_{cam} \\
1
\end{bmatrix}
=
\begin{bmatrix}
R & \mathbf{t} \\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
\mathbf{X}_w \\
1
\end{bmatrix}
}
$$

그렇다면 위와 같이 행렬 곱셈과 벡터의 덧셈으로 이루어진 식을 어떻게 하나의 행렬 곱셈으로 표현할 수 있는 것일까요?

그리고 아래와 같이 입력 좌표만 `Homogeneous Coordinates(동차좌표)`로 표현해도 동일한 좌표 변환 결과를 얻을 수 있는데, 왜 출력 좌표까지 동차좌표로 표현하는 것일까요?

$$
\boxed{
\mathbf{X}_{cam}
=
\begin{bmatrix}
R & \mathbf{t}
\end{bmatrix}
\begin{bmatrix}
\mathbf{X}_w \\
1
\end{bmatrix}
}
$$

이를 이해하기 위해서는 `Affine Transformation(아핀 변환)`과 `Homogeneous Coordinates(동차좌표)`에 대한 이해가 필요합니다.

이번 포스트에서는 `Affine Transformation`의 정의와 특징을 살펴보고, 이를 `Homogeneous Coordinates`를 이용하여 행렬로 표현하는 과정과 입력 및 출력 좌표를 모두 동차좌표로 표현하는 이유를 수학적으로 살펴보도록 하겠습니다.

## **Affine Transformation(아핀 변환)이란?**

`Affine Transformation(아핀 변환)`은 `Linear Transformation(선형 변환)`과 `Translation(평행이동)`을 결합한 형태의 변환입니다.

수학적으로는 다음과 같이 표현할 수 있습니다.

$$
\boxed{
f(\mathbf{x})=A\mathbf{x}+\mathbf{b}
}
$$

동일한 $n$차원 공간 내에서의 변환을 가정하면 각 변수는 다음과 같습니다.

- $\mathbf{x}\in\mathbb{R}^{n}$ : 변환하고자 하는 점의 좌표 벡터
- $A\in\mathbb{R}^{n\times n}$ : 선형 변환을 수행하는 행렬
- $\mathbf{b}\in\mathbb{R}^{n}$ : 평행이동을 수행하는 벡터
- $f(\mathbf{x})\in\mathbb{R}^{n}$ : `아핀 변환`이 적용된 점의 좌표 벡터

즉, 입력 좌표 벡터 $\mathbf{x}$에 행렬 $A$를 곱하여 `Linear Transformation`을 수행한 후, 벡터 $\mathbf{b}$를 더하여 `Translation`을 수행하는 것입니다.

> Affine Map과 Affine Transformation
> : 엄밀하게는 $f(\mathbf{x})=A\mathbf{x}+\mathbf{b}$ 형태의 `사상(Mapping)`을 `Affine Map(아핀 사상)`이라고 합니다.
> : 기하학에서는 역변환이 가능한 경우, 즉 동일한 차원의 공간 사이에서 행렬 $A$가 `가역행렬(Invertible Matrix)`인 경우로 `Affine Transformation`의 정의를 한정하기도 합니다.
> : 이번 포스트에서는 `아핀 변환`의 일반적인 행렬 표현을 설명할 때에는 `아핀 사상`의 정의를 사용하고, 기하학적 특징과 역변환을 설명할 때에는 행렬 $A$가 가역행렬인 경우를 가정하겠습니다.
{: .prompt-info}

> **Function, Mapping, Transformation의 차이**
> : 수학에서 `Function(함수)`, `Mapping(사상)`, `Transformation(변환)`은 기본적으로 정의역의 각 원소를 공역의 원소 하나에 대응시키는 동일한 수학적 개념입니다. 다만 사용되는 분야나 강조하고자 하는 대상에 따라 용어의 사용에 차이가 있습니다.
>
> | 용어 | 의미 | 일반적인 사용 맥락 | 대표적인 예시 |
> | :--- | :--- | :--- | :--- |
> | Function(함수) | 입력과 출력 사이의 대응 관계 | 입력값에 따른 출력값을 설명할 때 | Quadratic Function(이차함수) |
> | Mapping(사상) | 집합 또는 수학적 공간 사이의 대응 관계 | 서로 다른 집합이나 공간 사이의 대응 관계를 설명할 때 | Linear Map(선형 사상) |
> | Transformation(변환) | 특정 규칙에 따른 수학적 대상의 변환 | 좌표, 벡터, 도형 등의 기하학적 변화를 설명할 때 | Rotation Transformation(회전 변환) |
>
> 위의 구분은 엄밀한 수학적 정의에 따른 차이라기보다는 사용되는 맥락과 강조하고자 하는 대상에 따른 용어 사용의 차이입니다. 따라서 `Mapping`과 `Transformation` 역시 넓은 의미에서 `Function`에 해당합니다.
{: .prompt-info}

### **Linear Transformation과 Affine Transformation의 차이**

`Affine Transformation`을 이해하기 위해서는 먼저 `Linear Transformation`과의 차이를 살펴볼 필요가 있습니다. `Linear Transformation`은 다음의 두 가지 조건을 만족하는 변환입니다.

- **Additivity(가법성)**
: $f(\mathbf{x}+\mathbf{y})=f(\mathbf{x})+f(\mathbf{y})$

- **Homogeneity(동차성)**
: $f(c\mathbf{x})=cf(\mathbf{x})$

위의 두 조건을 하나의 식으로 표현하면 다음과 같습니다.

$$
f(\alpha\mathbf{x}+\beta\mathbf{y})
=
\alpha f(\mathbf{x})+\beta f(\mathbf{y})
$$

이러한 조건을 만족하는 유한 차원 실수 벡터 공간 사이의 선형 변환은 기저를 정하면 행렬을 이용하여 다음과 같이 표현할 수 있습니다.

$$
\boxed{
f(\mathbf{x})=A\mathbf{x}
}
$$

> **선형 변환의 중요한 특징 중 하나는 변환 전후에 원점(Origin)이 유지된다는 것입니다.**

입력 벡터 $\mathbf{x}$에 영벡터 $\mathbf{0}$을 대입하면 다음과 같습니다.

$$
f(\mathbf{0})
=
A\mathbf{0}
=
\mathbf{0}
$$

반면 `Affine Transformation`의 경우에는 다음과 같습니다.

$$
\begin{aligned}
f(\mathbf{0})
&=A\mathbf{0}+\mathbf{b}\\[8pt]
&=\mathbf{b}
\end{aligned}
$$

> **즉, $\mathbf{b}\neq\mathbf{0}$인 경우에는 변환 후 원점이 유지되지 않습니다.**

따라서 평행이동 벡터 $\mathbf{b}$가 영벡터가 아닌 `아핀 변환`은 선형 변환에 해당하지 않습니다.

반대로 $\mathbf{b}=\mathbf{0}$인 경우에는 다음과 같이 선형 변환과 동일한 형태가 됩니다.

$$
f(\mathbf{x})
=
A\mathbf{x}+\mathbf{0}
=
A\mathbf{x}
$$

> **즉, 모든 선형 변환은 아핀 사상의 특수한 형태이지만, 모든 아핀 사상이 선형 변환인 것은 아닙니다.**

### **Affine Transformation의 종류**

`아핀 변환`에 해당하는 대표적인 기하학적 변환은 다음과 같습니다.

| Transformation | 설명 |
| :--- | :--- |
| Translation(평행이동) | 점의 좌표를 일정한 방향과 크기만큼 이동시키는 변환 |
| Rotation(회전) | 점을 특정 기준을 중심으로 회전시키는 변환 |
| Scaling(크기 변환) | 각 좌표축 방향으로 크기를 확대하거나 축소하는 변환 |
| Shearing(전단 변환) | 한 좌표축 방향의 좌표를 다른 좌표축의 좌표에 비례하여 변화시키는 변환 |
| Reflection(반사) | 특정 직선 또는 평면을 기준으로 대칭시키는 변환 |

원점을 기준으로 하는 회전, 크기 변환, 전단 변환 및 반사 등은 행렬 $A$를 이용하여 표현할 수 있으며, 평행이동은 벡터 $\mathbf{b}$를 이용하여 표현할 수 있습니다.

이러한 변환들을 조합하여 다양한 형태의 `아핀 변환`을 구성할 수 있습니다.

### **Affine Transformation의 특징**

`아핀 변환`의 대표적인 특징은 `Affine Combination(아핀 결합)`이 보존된다는 것입니다.

아핀 결합이란 다음과 같이 각 계수의 합이 1인 선형 결합을 의미합니다.

$$
\sum_{i=1}^{k}\alpha_i\mathbf{x}_i,
\qquad
\sum_{i=1}^{k}\alpha_i=1
$$

이러한 아핀 결합에 `아핀 변환`을 적용하면 다음과 같습니다.

$$
\begin{aligned}
f\left(\sum_{i=1}^{k}\alpha_i\mathbf{x}_i\right)
&=
A\left(\sum_{i=1}^{k}\alpha_i\mathbf{x}_i\right)
+\mathbf{b}\\[10pt]
&=
\sum_{i=1}^{k}\alpha_i A\mathbf{x}_i
+1\cdot\mathbf{b}\\[12pt]
&=
\sum_{i=1}^{k}\alpha_i A\mathbf{x}_i
+
\underbrace{\left(\sum_{i=1}^{k}\alpha_i\right)}_{=1}
\mathbf{b}\\[10pt]
&=
\sum_{i=1}^{k}\alpha_i A\mathbf{x}_i
+
\sum_{i=1}^{k}\alpha_i\mathbf{b}\\[10pt]
&=
\sum_{i=1}^{k}\left(
\alpha_i A\mathbf{x}_i+\alpha_i\mathbf{b}
\right)\\[10pt]
&=
\sum_{i=1}^{k}\alpha_i
\left(A\mathbf{x}_i+\mathbf{b}\right)\\[10pt]
&=
\sum_{i=1}^{k}\alpha_i f(\mathbf{x}_i)
\end{aligned}
$$

> **즉, 각 점에 아핀 변환을 적용한 후 아핀 결합을 수행하는 것과 아핀 결합을 수행한 후 아핀 변환을 적용하는 것의 결과가 동일합니다.**

예를 들어 두 점 $\mathbf{x}_1$과 $\mathbf{x}_2$의 `중점(Midpoint)`은 다음과 같습니다.

$$
\mathbf{m}=\frac{1}{2}\mathbf{x}_1+\frac{1}{2}\mathbf{x}_2
$$

위의 식에 `아핀 변환`을 적용하면 다음과 같습니다.

$$
\begin{aligned}
f(\mathbf{m})
&=
f\left(\frac{1}{2}\mathbf{x}_1+\frac{1}{2}\mathbf{x}_2\right)\\[10pt]
&=
\frac{1}{2}f(\mathbf{x}_1)+\frac{1}{2}f(\mathbf{x}_2)
\end{aligned}
$$

따라서 두 점 사이의 중점은 `아핀 변환`이 적용된 후에도 변환된 두 점 사이의 중점이 됩니다.

이러한 성질로 인해 가역적인 `아핀 변환`에서는 다음과 같은 기하학적 특징이 유지됩니다.

- 직선성(Collinearity)
- 평행성(Parallelism)
- 동일한 직선 위에 존재하는 선분 간 길이의 비율
- 선분의 중점(Midpoint)

하지만 일반적인 `아핀 변환`에서는 점 사이의 `거리(Distance)`와 `각도(Angle)`가 반드시 유지되는 것은 아닙니다.

예를 들어 정사각형에 `전단 변환(Shearing)`을 적용하면 서로 마주 보는 변의 평행성은 유지되지만, 각 변 사이의 각도는 달라질 수 있습니다.

## **Homogeneous Coordinates(동차좌표)란?**

앞서 살펴본 `아핀 변환`의 일반적인 형태는 다음과 같습니다.

$$
\mathbf{y}=A\mathbf{x}+\mathbf{b}
$$

위의 식은 행렬과 벡터 간의 곱셈뿐만 아니라 벡터 간의 덧셈으로도 이루어져 있습니다.

따라서 $\mathbf{b}\neq\mathbf{0}$인 경우, 기존의 $n$차원 좌표 표현에서는 `아핀 변환`을 하나의 $n\times n$ 행렬과 입력 좌표 벡터 간의 곱셈만으로 표현할 수 없습니다.

이러한 `아핀 변환`을 하나의 행렬 곱셈으로 표현하기 위해 활용할 수 있는 것이 바로 `Homogeneous Coordinates(동차좌표)`입니다.

### **Homogeneous Coordinates의 정의**

`Homogeneous Coordinates(동차좌표)`는 $n$차원 공간상의 점을 $n+1$개의 좌표 성분으로 표현할 수 있는 좌표 표현 방식입니다.

예를 들어 2차원 공간상의 점과 3차원 공간상의 점을 각각 다음과 같이 표현할 수 있습니다.

**2차원 공간상의 점**

$$
\begin{bmatrix}
x\\
y
\end{bmatrix}
\longrightarrow
\begin{bmatrix}
x\\
y\\
1
\end{bmatrix}
$$

**3차원 공간상의 점**

$$
\begin{bmatrix}
x\\
y\\
z
\end{bmatrix}
\longrightarrow
\begin{bmatrix}
x\\
y\\
z\\
1
\end{bmatrix}
$$

여기서 중요한 점은 동차좌표의 마지막 성분이 반드시 1이어야 하는 것은 아니라는 것입니다.

동차좌표에서는 0이 아닌 임의의 스칼라 $\lambda$에 대해 서로 상수배 관계에 있는 좌표들이 동일한 점을 나타냅니다.

$$
\begin{bmatrix}
x\\
y\\
z\\
1
\end{bmatrix}
\sim
\begin{bmatrix}
\lambda x\\
\lambda y\\
\lambda z\\
\lambda
\end{bmatrix},
\qquad
\lambda\neq0
$$

예를 들어 다음의 동차좌표들은 모두 동일한 3차원 점을 나타냅니다.

$$
\begin{bmatrix}
1\\
2\\
3\\
1
\end{bmatrix}
\sim
\begin{bmatrix}
2\\
4\\
6\\
2
\end{bmatrix}
\sim
\begin{bmatrix}
3\\
6\\
9\\
3
\end{bmatrix}
$$

따라서 마지막 성분이 0이 아닌 동차좌표는 마지막 성분으로 각 좌표 성분을 나누어 기존의 `Cartesian Coordinates(데카르트 좌표)`로 변환할 수 있습니다.

$$
\begin{bmatrix}
x_h\\
y_h\\
z_h\\
w
\end{bmatrix}
\longrightarrow
\begin{bmatrix}
x_h/w\\
y_h/w\\
z_h/w
\end{bmatrix},
\qquad
w\neq0
$$

반대로 기존의 데카르트 좌표에 성분 1을 추가하면 해당 점을 나타내는 동차좌표 표현을 얻을 수 있습니다.

$$
\boxed{
\mathbf{x}_h
=
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}
}
$$

이번 포스트에서는 설명의 편의를 위해 마지막 성분이 1인 동차좌표 표현을 주로 사용하도록 하겠습니다.

## **Homogeneous Coordinates를 이용한 Affine Transformation의 행렬 표현**

그렇다면 동차좌표를 이용하여 `아핀 변환`을 어떻게 하나의 행렬 곱셈으로 표현할 수 있는지 살펴보도록 하겠습니다.

먼저 다음과 같은 `아핀 변환`이 있다고 가정하겠습니다.

$$
\boxed{
\mathbf{y}=A\mathbf{x}+\mathbf{b}
}
$$

### **입력 좌표만 Homogeneous Coordinates로 표현하는 경우**

입력 좌표 벡터 $\mathbf{x}$를 동차좌표로 표현하면 다음과 같습니다.

$$
\mathbf{x}_h
=
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}
$$

이를 이용하여 기존의 `아핀 변환`을 다음과 같이 하나의 행렬 곱셈으로 표현할 수 있습니다.

$$
\begin{aligned}
\mathbf{y}
&=A\mathbf{x}+\mathbf{b}\\[10pt]
&=A\mathbf{x}+\mathbf{b}\cdot1\\[10pt]
&=
\begin{bmatrix}
A & \mathbf{b}
\end{bmatrix}
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}\\[10pt]
&=
\begin{bmatrix}
A & \mathbf{b}
\end{bmatrix}
\mathbf{x}_h
\end{aligned}
$$

이때 변환 행렬 $M$을 다음과 같이 정의하면,

$$
M=
\begin{bmatrix}
A & \mathbf{b}
\end{bmatrix}
\in\mathbb{R}^{n\times(n+1)}
$$

기존의 `아핀 변환`을 다음과 같이 간단하게 표현할 수 있습니다.

$$
\boxed{
\mathbf{y}=M\mathbf{x}_h
}
$$

> **즉, 입력 좌표만 동차좌표로 표현하더라도 행렬 곱셈과 벡터의 덧셈으로 이루어진 아핀 변환을 하나의 행렬 곱셈으로 표현할 수 있습니다.**

다만 이 경우에는 입력 좌표 벡터가 $n+1$개의 성분으로 구성되어 있는 반면, 출력 좌표 벡터는 $n$개의 성분으로 구성되어 있습니다.

따라서 이러한 행렬 표현에는 다음과 같은 두 가지 한계가 있습니다.

- 여러 개의 아핀 변환을 행렬 곱셈만으로 합성할 수 없음
- 변환 행렬의 역행렬을 이용하여 역변환을 표현할 수 없음

이러한 한계를 해결하기 위해 입력 좌표뿐만 아니라 출력 좌표도 `Homogeneous Coordinates(동차좌표)`로 표현하는 방법을 살펴보도록 하겠습니다.

### **입력 및 출력 좌표를 모두 Homogeneous Coordinates로 표현하는 경우**

이번에는 입력 좌표 벡터 $\mathbf{x}$뿐만 아니라 출력 좌표 벡터 $\mathbf{y}$도 동차좌표로 표현해 보겠습니다.

$$
\mathbf{x}_h
=
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix},
\qquad
\mathbf{y}_h
=
\begin{bmatrix}
\mathbf{y}\\
1
\end{bmatrix}
$$

기존의 `아핀 변환` 식을 이용하면 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
\mathbf{y}_h
&=
\begin{bmatrix}
\mathbf{y}\\
1
\end{bmatrix}\\[10pt]
&=
\begin{bmatrix}
A\mathbf{x}+\mathbf{b}\\
1
\end{bmatrix}
\end{aligned}
$$

이를 하나의 행렬 곱셈으로 표현하기 위해 식을 다음과 같이 변형하겠습니다.

$$
\begin{aligned}
\mathbf{y}_h
&=
\begin{bmatrix}
A\mathbf{x}+\mathbf{b}\\
1
\end{bmatrix}\\[10pt]
&=
\begin{bmatrix}
A\mathbf{x}+\mathbf{b}\cdot1\\
\mathbf{0}^T\mathbf{x}+1\cdot1
\end{bmatrix}\\[14pt]
&=
\begin{bmatrix}
A & \mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}
\end{aligned}
$$

위의 식에서는 `Block Matrix Multiplication(블록 행렬 곱셈)`을 이용하였습니다.

여기서 $\mathbf{0}^T$는 $1\times n$ 크기의 영행벡터(Zero Row Vector)이며 다음의 조건을 만족합니다.

$$
\mathbf{0}^T\mathbf{x}=0
$$

따라서 변환 후에도 동차좌표의 마지막 성분은 1로 유지됩니다.

결과적으로 다음과 같은 식을 얻을 수 있습니다.

$$
\boxed{
\begin{bmatrix}
\mathbf{y}\\
1
\end{bmatrix}
=
\begin{bmatrix}
A & \mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}
}
$$

이때 `Homogeneous Transformation Matrix(동차 변환 행렬)` $H$를 다음과 같이 정의하면,

$$
H=
\begin{bmatrix}
A & \mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
\in\mathbb{R}^{(n+1)\times(n+1)}
$$

기존의 `아핀 변환`을 다음과 같이 간단하게 표현할 수 있습니다.

$$
\boxed{
\mathbf{y}_h=H\mathbf{x}_h
}
$$

행렬 $H$를 구성하는 각 블록의 크기와 역할은 다음과 같습니다.

| Block | Dimension | 역할 |
| :---: | :---: | :--- |
| $A$ | $n\times n$ | 선형 변환 |
| $\mathbf{b}$ | $n\times1$ | 평행이동 |
| $\mathbf{0}^T$ | $1\times n$ | 마지막 성분에 기존 좌표의 영향이 없도록 함 |
| $1$ | $1\times1$ | 마지막 좌표 성분을 유지 |

앞서 입력 좌표만 동차좌표로 표현한 경우와 비교하면 행렬의 마지막 행이 추가된 것을 확인할 수 있습니다.

이러한 행렬 표현을 이용하면 입력 좌표와 출력 좌표를 모두 $n+1$개의 성분으로 이루어진 동차좌표로 표현할 수 있습니다.

> 동차좌표를 이용하면 `아핀 변환`이 선형 변환이 되는 것인가?
> : 동차 변환 행렬 $H$에 의한 행렬 곱셈은 확장된 벡터 공간 $\mathbb{R}^{n+1}$에서 선형 변환입니다.
> : 하지만 기존의 $n$차원 좌표 공간에서 정의된 `아핀 변환` $f(\mathbf{x})=A\mathbf{x}+\mathbf{b}$는 $\mathbf{b}\neq\mathbf{0}$인 경우 여전히 선형 변환이 아닙니다.
> : > **즉, 기존의 아핀 변환 자체가 선형 변환으로 바뀐 것이 아니라, 동차좌표 표현을 이용하여 확장된 벡터 공간에서의 선형 변환으로 나타낸 것입니다.**
{: .prompt-info}

## **입력 및 출력 좌표를 모두 Homogeneous Coordinates로 표현하는 이유**

지금까지 `아핀 변환`을 하나의 행렬 곱셈으로 표현하는 두 가지 방법을 살펴보았습니다.

1. 입력 좌표만 동차좌표로 표현하는 경우
: $$\mathbf{y}=\begin{bmatrix}A & \mathbf{b}\end{bmatrix}\begin{bmatrix}\mathbf{x} \\ 1\end{bmatrix}$$
2. 입력 및 출력 좌표를 모두 동차좌표로 표현하는 경우
: $$\begin{bmatrix}\mathbf{y} \\ 1\end{bmatrix}=\begin{bmatrix}A & \mathbf{b}\\\mathbf{0}^T & 1\end{bmatrix}\begin{bmatrix}\mathbf{x} \\ 1 \end{bmatrix}$$

위의 두 가지 표현 모두 동일한 `아핀 변환`을 수행합니다.

하지만 두 번째 표현을 이용하면 입력 좌표와 출력 좌표의 표현 형식을 동일하게 유지할 수 있으며, 여러 변환을 합성하거나 역변환을 구하는 과정에서 이점을 얻을 수 있습니다.

### **Composition of Transformations(변환의 합성)**

먼저 두 개의 `아핀 변환`을 순차적으로 적용하는 경우를 가정해 보겠습니다.

$$
\begin{aligned}
\mathbf{x}_1&=A_1\mathbf{x}_0+\mathbf{b}_1\\[10pt]
\mathbf{x}_2&=A_2\mathbf{x}_1+\mathbf{b}_2
\end{aligned}
$$

첫 번째 변환식을 두 번째 변환식에 대입하면 다음과 같습니다.

$$
\begin{aligned}
\mathbf{x}_2
&=
A_2(A_1\mathbf{x}_0+\mathbf{b}_1)+\mathbf{b}_2\\[10pt]
&=
A_2A_1\mathbf{x}_0+A_2\mathbf{b}_1+\mathbf{b}_2
\end{aligned}
$$

즉, 두 개의 `아핀 변환`을 합성한 결과 역시 `아핀 변환`에 해당합니다.

그렇다면 앞서 살펴본 두 가지 행렬 표현에서는 이러한 변환의 합성을 어떻게 수행할 수 있을까요?

#### **입력 좌표만 Homogeneous Coordinates로 표현하는 경우**

각각의 `아핀 변환`에 대한 변환 행렬 $M_1$과 $M_2$를 다음과 같이 정의하겠습니다.

$$
\begin{aligned}
M_1&=
\begin{bmatrix}
A_1 & \mathbf{b}_1
\end{bmatrix}
\in\mathbb{R}^{n\times(n+1)}\\[10pt]
M_2&=
\begin{bmatrix}
A_2 & \mathbf{b}_2
\end{bmatrix}
\in\mathbb{R}^{n\times(n+1)}
\end{aligned}
$$

먼저 첫 번째 `아핀 변환`을 수행하면 다음과 같습니다.

$$
\mathbf{x}_1
=
M_1
\begin{bmatrix}
\mathbf{x}_0\\
1
\end{bmatrix}
$$

이때 첫 번째 변환의 출력 좌표 벡터 $\mathbf{x}_1$은 $n$개의 성분으로 구성되어 있습니다.

반면 두 번째 변환 행렬 $M_2$는 $n+1$개의 성분으로 이루어진 좌표 벡터를 입력으로 요구합니다.

따라서 두 번째 `아핀 변환`을 수행하기 위해서는 첫 번째 변환의 결과를 다시 동차좌표로 표현해야 합니다.

$$
\mathbf{x}_{1,h}
=
\begin{bmatrix}
\mathbf{x}_1\\
1
\end{bmatrix}
$$

그 후 두 번째 `아핀 변환`을 수행할 수 있습니다.

$$
\mathbf{x}_2
=
M_2
\begin{bmatrix}
\mathbf{x}_1\\
1
\end{bmatrix}
$$

만약 두 변환 행렬을 직접 곱하여 하나의 행렬로 결합하고자 한다면 어떻게 될까요?

$$
\underbrace{M_2}_{n\times(n+1)}
\underbrace{M_1}_{n\times(n+1)}
$$

행렬 곱셈을 수행하기 위해서는 왼쪽 행렬의 `열(Column)`의 개수와 오른쪽 행렬의 `행(Row)`의 개수가 동일해야 합니다.

하지만 위의 경우에는 $n+1\neq n$이므로 행렬 곱셈을 수행할 수 없습니다.

> **즉, 입력 좌표만 동차좌표로 표현한 경우에도 여러 아핀 변환을 합성할 수는 있지만, 동일한 형태의 변환 행렬들을 직접 곱하는 것만으로는 변환을 합성할 수 없습니다.**

#### **입력 및 출력 좌표를 모두 Homogeneous Coordinates로 표현하는 경우**

이번에는 각각의 `아핀 변환`에 대한 동차 변환 행렬 $H_1$과 $H_2$를 다음과 같이 정의하겠습니다.

$$
\begin{aligned}
H_1&=
\begin{bmatrix}
A_1 & \mathbf{b}_1\\
\mathbf{0}^T & 1
\end{bmatrix}\\[14pt]
H_2&=
\begin{bmatrix}
A_2 & \mathbf{b}_2\\
\mathbf{0}^T & 1
\end{bmatrix}
\end{aligned}
$$

이때 각각의 변환은 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
\mathbf{x}_{1,h}&=H_1\mathbf{x}_{0,h}\\[10pt]
\mathbf{x}_{2,h}&=H_2\mathbf{x}_{1,h}
\end{aligned}
$$

첫 번째 변환의 출력 좌표가 이미 동차좌표로 표현되어 있으므로 두 번째 변환의 입력 좌표로 바로 사용할 수 있습니다.

따라서 두 개의 `아핀 변환`을 다음과 같이 합성할 수 있습니다.

$$
\begin{aligned}
\mathbf{x}_{2,h}
&=H_2(H_1\mathbf{x}_{0,h})\\[10pt]
&=(H_2H_1)\mathbf{x}_{0,h}
\end{aligned}
$$

두 변환 행렬의 곱셈을 전개하면 다음과 같습니다.

$$
\begin{aligned}
H_2H_1
&=
\begin{bmatrix}
A_2 & \mathbf{b}_2\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
A_1 & \mathbf{b}_1\\
\mathbf{0}^T & 1
\end{bmatrix}\\[14pt]
&=
\begin{bmatrix}
A_2A_1 & A_2\mathbf{b}_1+\mathbf{b}_2\\
\mathbf{0}^T & 1
\end{bmatrix}
\end{aligned}
$$

두 변환 행렬을 곱한 결과 역시 기존의 동차 변환 행렬과 동일한 형태를 갖는 것을 확인할 수 있습니다.

따라서 두 개의 `아핀 변환`을 하나의 동차 변환 행렬로 표현할 수 있습니다.

$$
\boxed{
H_{combined}=H_2H_1
}
$$

$$
\mathbf{x}_{2,h}=H_{combined}\mathbf{x}_{0,h}
$$

이러한 특징은 두 개의 변환뿐만 아니라 여러 개의 변환을 합성하는 경우에도 동일하게 적용됩니다.

$$
\boxed{
\mathbf{x}_{k,h}
=
(H_kH_{k-1}\cdots H_2H_1)
\mathbf{x}_{0,h}
}
$$

> **즉, 입력 및 출력 좌표를 모두 동차좌표로 표현하면 여러 개의 아핀 변환을 별도의 좌표 표현 변환 없이 행렬 곱셈만으로 합성할 수 있습니다.**

### **Inverse Transformation(역변환)**

입력 및 출력 좌표를 모두 동차좌표로 표현하는 두 번째 이유는 역변환 역시 동일한 형태의 행렬로 표현할 수 있다는 것입니다.

먼저 다음과 같은 `아핀 변환`이 있다고 가정하겠습니다.

$$
\mathbf{y}=A\mathbf{x}+\mathbf{b}
$$

이때 행렬 $A$가 가역행렬이라면 위의 식을 다음과 같이 정리할 수 있습니다.

$$
\begin{aligned}
\mathbf{y}-\mathbf{b}
&=A\mathbf{x}\\[10pt]
\mathbf{x}
&=A^{-1}(\mathbf{y}-\mathbf{b})\\[10pt]
&=A^{-1}\mathbf{y}-A^{-1}\mathbf{b}
\end{aligned}
$$

즉, `아핀 변환`의 역변환 역시 `아핀 변환`의 형태를 갖습니다.

#### **입력 좌표만 Homogeneous Coordinates로 표현하는 경우**

앞서 정의한 변환 행렬 $M$을 이용하면 다음과 같습니다.

$$
\mathbf{y}=M\mathbf{x}_h
$$

$$
M=
\begin{bmatrix}
A & \mathbf{b}
\end{bmatrix}
\in\mathbb{R}^{n\times(n+1)}
$$

하지만 행렬 $M$은 정사각 행렬(Square Matrix)이 아니므로 일반적인 의미의 역행렬(Inverse Matrix)이 존재하지 않습니다.

따라서 다음과 같은 형태로 역변환을 표현할 수 없습니다.

$$
\mathbf{x}_h=M^{-1}\mathbf{y}
$$

물론 기존의 `아핀 변환`이 역변환 가능한 경우에는 다음과 같이 역변환을 수행하는 별도의 행렬을 구성할 수 있습니다.

$$
\begin{aligned}
\mathbf{x}
&=
\begin{bmatrix}
A^{-1} & -A^{-1}\mathbf{b}
\end{bmatrix}
\begin{bmatrix}
\mathbf{y}\\
1
\end{bmatrix} \\
&=
\begin{bmatrix}
A^{-1} & -A^{-1}\mathbf{b}
\end{bmatrix}
\mathbf{y}_h
\end{aligned}
$$

즉, 행렬 $M$에 역행렬이 존재하지 않는다고 해서 기존의 `아핀 변환` 자체가 역변환 불가능한 것은 아닙니다. 

> **다만 변환의 합성이나 역변환을 수행할 때 추가적인 연산이 필요하므로 여러 아핀 변환을 일관된 행렬 연산으로 처리하기에는 불편함이 있습니다.**

#### **입력 및 출력 좌표를 모두 Homogeneous Coordinates로 표현하는 경우**

동차 변환 행렬 $H$를 이용하면 기존의 `아핀 변환`을 다음과 같이 표현할 수 있습니다.

$$
\mathbf{y}_h=H\mathbf{x}_h
$$

$$
H=
\begin{bmatrix}
A & \mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
\in\mathbb{R}^{(n+1)\times(n+1)}
$$

이때 $H$는 정사각 행렬이며, 행렬 $A$가 가역행렬인 경우 $H$ 역시 가역행렬입니다.

따라서 위의 식의 양변에 역행렬 $H^{-1}$을 왼쪽에서 곱하면 다음과 같습니다.

$$
\begin{aligned}
H^{-1}\mathbf{y}_h
&=H^{-1}H\mathbf{x}_h\\[10pt]
&=I_{n+1}\mathbf{x}_h\\[10pt]
&=\mathbf{x}_h
\end{aligned}
$$

즉, 역행렬 $H^{-1}$을 이용하여 다음과 같이 역변환을 표현할 수 있습니다.

$$
\boxed{
\mathbf{x}_h=H^{-1}\mathbf{y}_h
}
$$

그렇다면 동차 변환 행렬 $H$의 역행렬 $H^{-1}$은 어떻게 구할 수 있을까요?

앞서 살펴본 `아핀 변환`의 역변환 식은 다음과 같습니다.

$$
\mathbf{x}=A^{-1}\mathbf{y}-A^{-1}\mathbf{b}
$$

위의 식에서 확인할 수 있듯이 `아핀 변환`의 역변환 역시 선형 변환과 평행이동으로 구성된 `아핀 변환`에 해당합니다.

| 구분 | 기존 아핀 변환 | 역변환 |
| :--- | :---: | :---: |
| 선형 변환 행렬 | $A$ | $A^{-1}$ |
| 평행이동 벡터 | $\mathbf{b}$ | $-A^{-1}\mathbf{b}$ |

따라서 기존의 `아핀 변환`을 동차 변환 행렬로 표현했던 방법과 동일한 방법을 적용하면 다음과 같습니다.

$$
\begin{aligned}
\mathbf{x}_h
&=
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}\\[10pt]
&=
\begin{bmatrix}
A^{-1}\mathbf{y}-A^{-1}\mathbf{b}\\
1
\end{bmatrix}\\[10pt]
&=
\begin{bmatrix}
A^{-1}\mathbf{y}-A^{-1}\mathbf{b}\cdot1\\
\mathbf{0}^T\mathbf{y}+1\cdot1
\end{bmatrix}\\[14pt]
&=
\begin{bmatrix}
A^{-1} & -A^{-1}\mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
\mathbf{y}\\
1
\end{bmatrix}\\[14pt]
&=
\underbrace{
\begin{bmatrix}
A^{-1} & -A^{-1}\mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
}_{H^{-1}}
\mathbf{y}_h
\end{aligned}
$$

이를 통해 동차 변환 행렬 $H$의 역행렬을 다음과 같이 유도할 수 있습니다.

$$
\boxed{
H^{-1}
=
\begin{bmatrix}
A^{-1} & -A^{-1}\mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
}
$$

실제로 위에서 유도한 행렬이 $H$의 역행렬인지 확인하기 위해 `Block Matrix Multiplication(블록 행렬 곱셈)`을 이용하여 $H^{-1}H$를 계산해 보겠습니다.

$$
\begin{aligned}
H^{-1}H
&=
\begin{bmatrix}
A^{-1} & -A^{-1}\mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
A & \mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}\\[14pt]
&=
\begin{bmatrix}
A^{-1}A & A^{-1}\mathbf{b}-A^{-1}\mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}\\[14pt]
&=
\begin{bmatrix}
I_n & \mathbf{0}\\
\mathbf{0}^T & 1
\end{bmatrix}\\[14pt]
&=I_{n+1}
\end{aligned}
$$

두 정사각 행렬의 곱셈 결과가 단위행렬(Identity Matrix)이므로 위에서 유도한 행렬이 실제로 $H$의 역행렬임을 확인할 수 있습니다.

결과적으로 `아핀 변환`과 역변환을 각각 다음과 같이 표현할 수 있습니다.

$$
\boxed{
\begin{aligned}
\mathbf{y}_h&=H\mathbf{x}_h\\[10pt]
\mathbf{x}_h&=H^{-1}\mathbf{y}_h
\end{aligned}
}
$$

앞서 입력 좌표만 동차좌표로 표현하는 경우에는 변환 행렬 $M$이 정사각 행렬이 아니므로 변환 행렬 자체의 역행렬을 이용하여 역변환을 표현할 수 없었습니다.

반면 입력 및 출력 좌표를 모두 동차좌표로 표현하는 경우에는 기존의 변환 행렬과 역변환 행렬 사이의 관계를 역행렬이라는 일관된 행렬 연산으로 표현할 수 있습니다.

> **즉, 입력 및 출력 좌표를 모두 동차좌표로 표현하면 가역적인 아핀 변환의 역변환을 기존 동차 변환 행렬의 역행렬로 표현할 수 있습니다.**

### **두 가지 행렬 표현의 비교**

마지막으로 지금까지 살펴본 내용을 정리하겠습니다.

| 구분 | 입력만 동차좌표로 표현 | 입력 및 출력 모두 동차좌표로 표현 |
| :--- | :---: | :---: |
| 변환 행렬의 크기 | $n\times(n+1)$ | $(n+1)\times(n+1)$ |
| 입력 좌표 성분의 개수 | $n+1$ | $n+1$ |
| 출력 좌표 성분의 개수 | $n$ | $n+1$ |
| 단일 행렬 곱셈을 이용한 변환 | 가능 | 가능 |
| 동일한 형태의 변환 행렬 간 직접적인 곱셈 | 불가능 | 가능 |
| 변환 행렬 자체의 역행렬 | 존재하지 않음 | $A$가 가역행렬인 경우 존재 |

입력 좌표만 동차좌표로 표현하는 방법이 수학적으로 잘못된 것은 아닙니다.

하지만 여러 좌표계 간의 변환을 반복적으로 수행하거나 역변환을 구해야 하는 경우에는 입력 및 출력 좌표를 모두 동차좌표로 표현하는 방법이 더욱 편리합니다.

## **Example: World Coordinate System에서 Camera Coordinate System으로의 변환**

이번에는 지금까지 살펴본 내용을 바탕으로 [`들어가기 전에`](#들어가기-전에)에서 언급했던 좌표계 변환식을 살펴보도록 하겠습니다.

`World Coordinate System`에서 표현된 3차원 점의 좌표를 `Camera Coordinate System`에서 표현된 좌표로 변환하는 식은 다음과 같습니다.

$$
\boxed{
\mathbf{X}_{cam}=R\mathbf{X}_w+\mathbf{t}
}
$$

각 변수는 다음과 같습니다.

- $\mathbf{X}_w\in\mathbb{R}^{3}$ : World Coordinate System에서 표현된 3차원 점의 좌표 벡터
- $\mathbf{X}_{cam}\in\mathbb{R}^{3}$ : Camera Coordinate System에서 표현된 동일한 3차원 점의 좌표 벡터
- $R\in\mathbb{R}^{3\times3}$ : Rotation Matrix(회전 행렬)
- $\mathbf{t}\in\mathbb{R}^{3}$ : Translation Vector(평행이동 벡터)

위의 식을 아핀 변환의 일반적인 형태와 비교하면 다음과 같습니다.

$$
\begin{aligned}
\mathbf{y}&=A\mathbf{x}+\mathbf{b}\\[10pt]
\mathbf{X}_{cam}&=R\mathbf{X}_w+\mathbf{t}
\end{aligned}
$$

즉, 선형 변환 행렬 $A$에 회전 행렬 $R$이 대응하며, 평행이동 벡터 $\mathbf{b}$에 $\mathbf{t}$가 대응합니다.

### **Rigid Transformation(강체 변환)**

위의 좌표계 변환식은 `아핀 변환`의 특수한 형태인 `Rigid Transformation(강체 변환)`에 해당합니다.

일반적인 `아핀 변환`에서는 행렬 $A$를 이용하여 회전뿐만 아니라 크기 변환이나 전단 변환 등을 수행할 수 있습니다.

하지만 위의 좌표계 변환에서는 행렬 $A$가 회전 행렬 $R$로 제한되며, 회전 행렬 $R$은 다음의 조건을 만족합니다.

$$
R^TR=I_3,
\qquad
\det(R)=1
$$

이러한 회전 행렬과 평행이동 벡터로 구성된 강체 변환에서는 점 사이의 거리와 각도가 유지됩니다.

따라서 일반적인 `아핀 변환`과 달리 물체의 크기나 형태가 변하지 않습니다.

### **Homogeneous Transformation Matrix를 이용한 좌표계 변환**

먼저 $$\mathbf{X}_w$$와 $$\mathbf{X}_{cam}$$을 각각 동차좌표로 표현하겠습니다.

$$
\mathbf{X}_{w,h}
=
\begin{bmatrix}
\mathbf{X}_w\\
1
\end{bmatrix},
\qquad
\mathbf{X}_{cam,h}
=
\begin{bmatrix}
\mathbf{X}_{cam}\\
1
\end{bmatrix}
$$

앞서 `아핀 변환`을 동차 변환 행렬로 표현한 것과 동일한 방법으로 식을 변형하면 다음과 같습니다.

$$
\begin{aligned}
\mathbf{X}_{cam,h}
&=
\begin{bmatrix}
\mathbf{X}_{cam}\\
1
\end{bmatrix}\\[10pt]
&=
\begin{bmatrix}
R\mathbf{X}_w+\mathbf{t}\\
1
\end{bmatrix}\\[10pt]
&=
\begin{bmatrix}
R\mathbf{X}_w+\mathbf{t}\cdot1\\
\mathbf{0}^T\mathbf{X}_w+1\cdot1
\end{bmatrix}\\[14pt]
&=
\begin{bmatrix}
R & \mathbf{t}\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
\mathbf{X}_w\\
1
\end{bmatrix}
\end{aligned}
$$

결과적으로 다음과 같은 좌표계 변환식을 유도할 수 있습니다.

$$
\boxed{
\begin{bmatrix}
\mathbf{X}_{cam}\\
1
\end{bmatrix}
=
\begin{bmatrix}
R & \mathbf{t}\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
\mathbf{X}_w\\
1
\end{bmatrix}
}
$$

이때 `World Coordinate System`에서 `Camera Coordinate System`으로의 동차 변환 행렬을 $T_{cam\leftarrow w}$로 정의하면 다음과 같습니다.

$$
T_{cam\leftarrow w}
=
\begin{bmatrix}
R & \mathbf{t}\\
\mathbf{0}^T & 1
\end{bmatrix}
\in\mathbb{R}^{4\times4}
$$

$$
\boxed{
\mathbf{X}_{cam,h}
=
T_{cam\leftarrow w}\mathbf{X}_{w,h}
}
$$

### **여러 좌표계 사이의 변환**

이번에는 `World Coordinate System`, `LiDAR Coordinate System`, `Camera Coordinate System` 사이의 좌표계 변환을 수행한다고 가정해 보겠습니다.

각각의 동차 변환 행렬을 다음과 같이 정의하겠습니다.

- $T_{L\leftarrow w}$ : World Coordinate System에서 LiDAR Coordinate System으로의 변환 행렬
- $T_{cam\leftarrow L}$ : LiDAR Coordinate System에서 Camera Coordinate System으로의 변환 행렬

먼저 `World Coordinate System`에서 표현된 3차원 점의 좌표를 `LiDAR Coordinate System`에서 표현된 좌표로 변환하면 다음과 같습니다.

$$
\mathbf{X}_{L,h}
=
T_{L\leftarrow w}\mathbf{X}_{w,h}
$$

이후 `LiDAR Coordinate System`에서 표현된 좌표를 `Camera Coordinate System`에서 표현된 좌표로 변환하면 다음과 같습니다.

$$
\mathbf{X}_{cam,h}
=
T_{cam\leftarrow L}\mathbf{X}_{L,h}
$$

두 식을 결합하면 다음과 같습니다.

$$
\begin{aligned}
\mathbf{X}_{cam,h}
&=
T_{cam\leftarrow L}
\left(T_{L\leftarrow w}\mathbf{X}_{w,h}\right)\\[12pt]
&=
\left(T_{cam\leftarrow L}T_{L\leftarrow w}\right)
\mathbf{X}_{w,h}
\end{aligned}
$$

따라서 `World Coordinate System`에서 `Camera Coordinate System`으로의 변환 행렬을 다음과 같이 구할 수 있습니다.

$$
\boxed{
T_{cam\leftarrow w}
=
T_{cam\leftarrow L}T_{L\leftarrow w}
}
$$

즉, 서로 다른 좌표계 사이의 변환을 행렬 곱셈만으로 결합할 수 있습니다.

### **Camera Coordinate System에서 World Coordinate System으로의 역변환**

반대로 `Camera Coordinate System`에서 표현된 점의 좌표를 `World Coordinate System`에서 표현된 좌표로 변환하고자 한다면 어떻게 해야 할까요?

앞서 살펴본 역변환의 정의를 이용하면 다음과 같습니다.

$$
T_{cam\leftarrow w}^{-1}
=
\begin{bmatrix}
R^{-1} & -R^{-1}\mathbf{t}\\
\mathbf{0}^T & 1
\end{bmatrix}
$$

회전 행렬 $R$은 `직교행렬(Orthogonal Matrix)`이므로 다음의 조건을 만족합니다.

$$
R^{-1}=R^T
$$

따라서 역변환 행렬은 다음과 같이 표현할 수 있습니다.

$$
\boxed{
T_{w\leftarrow cam}
=
T_{cam\leftarrow w}^{-1}
=
\begin{bmatrix}
R^T & -R^T\mathbf{t}\\
\mathbf{0}^T & 1
\end{bmatrix}
}
$$

이를 이용하여 `Camera Coordinate System`에서 `World Coordinate System`으로의 변환을 수행할 수 있습니다.

$$
\boxed{
\mathbf{X}_{w,h}
=
T_{w\leftarrow cam}\mathbf{X}_{cam,h}
}
$$

이처럼 입력 및 출력 좌표를 모두 동차좌표로 표현하면 여러 좌표계 사이의 변환 관계를 행렬 곱셈과 역행렬을 이용하여 일관된 형태로 표현할 수 있습니다.

## **마치며**

이번 포스트에서는 `Affine Transformation`의 정의와 특징을 살펴보고, `Homogeneous Coordinates`를 이용하여 `아핀 변환`을 하나의 행렬 곱셈으로 표현하는 과정을 살펴보았습니다.

입력 좌표만 동차좌표로 표현하더라도 기존의 행렬 곱셈과 벡터의 덧셈으로 이루어진 `아핀 변환`을 하나의 행렬 곱셈으로 표현할 수 있습니다.

$$
\mathbf{y}
=
\begin{bmatrix}
A & \mathbf{b}
\end{bmatrix}
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}
$$

하지만 입력 및 출력 좌표를 모두 동차좌표로 표현하면 다음과 같은 추가적인 이점을 얻을 수 있습니다.

- 여러 개의 `아핀 변환`을 행렬 곱셈만으로 합성할 수 있습니다.
- 가역적인 `아핀 변환`의 역변환을 동차 변환 행렬의 역행렬로 표현할 수 있습니다.
- 여러 좌표계 사이의 변환 관계를 동일한 좌표 표현 및 행렬 형식으로 관리할 수 있습니다.

$$
\boxed{
\begin{bmatrix}
\mathbf{y}\\
1
\end{bmatrix}
=
\begin{bmatrix}
A & \mathbf{b}\\
\mathbf{0}^T & 1
\end{bmatrix}
\begin{bmatrix}
\mathbf{x}\\
1
\end{bmatrix}
}
$$

특히 동차 변환 행렬의 마지막 행인 $[\mathbf{0}^T\mid1]$은 단순히 변환 행렬을 정사각 행렬로 만들기 위해 추가된 것이 아니라, 아핀 변환의 출력 좌표 역시 동차좌표로 표현하기 위해 추가된 것입니다.

이러한 내용을 이해하고 있다면 이후 `Camera Projection Equation`이나 `LiDAR-Camera Calibration`에서 사용되는 좌표계 변환식을 이해하는 데 도움이 될 것이라고 생각합니다.

## **References**

1. Antonio Torralba, Phillip Isola, William T. Freeman, *Foundations of Computer Vision*, MIT Press, 2024.
   - [Chapter 38. Representing Images and Geometry](https://visionbook.mit.edu/homogeneous_coordinates.html)
   - [Chapter 39. Camera Modeling and Calibration](https://visionbook.mit.edu/imaging_geometry.html)
2. Richard Hartley, Andrew Zisserman, *Multiple View Geometry in Computer Vision, 2nd Edition*, Cambridge University Press, 2004.
   - Chapter 2. Projective Geometry and Transformations of 2D
   - Chapter 6. Camera Models
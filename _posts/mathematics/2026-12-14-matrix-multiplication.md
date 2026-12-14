---
title: "[Mathemetics] Block Matrix Multiplication (블록 행렬의 곱셈)"
categories:
- Mathematics
tags: [linear algebra, matrix multiplication, block matrix]
math: true
---

## **들어가기 전에**

수식을 다루다 보면 하나의 행렬을 여러 개의 작은 행렬로 나누어 표현하거나, 이를 이용하여 행렬의 곱셈을 수행하는 경우가 있습니다.

대표적으로 `Computer Vision` 분야에서 사용하는 `Camera Projection Equation(카메라 투영식)`에서는 다음과 같은 형태의 행렬 곱셈을 확인할 수 있습니다.

$$
\begin{aligned}
\mathbf{x}_h
&=
K[I\mid\mathbf{0}]
\begin{bmatrix}
R & \mathbf{t} \\
\mathbf{0}^T & 1
\end{bmatrix}
\mathbf{X}_{w,h}\\[10pt]
&=
K[IR + \mathbf{0}\mathbf{0}^T \mid\ I \mathbf{t} + \mathbf{0}]\mathbf{X}_{w,h}\\[10pt]
&=
K[IR \mid\ I \mathbf{t}]\mathbf{X}_{w,h}
\end{aligned}
$$

위와 같이 행렬을 여러 개의 `블록(Block)`으로 나누고, 블록을 단위로 행렬의 곱셈을 수행하는 것을 `Block Matrix Multiplication(블록 행렬의 곱셈)`이라고 합니다.

이번 포스트에서는 `Block Matrix`의 개념과 이를 이용한 행렬의 곱셈 방법에 대해 간단히 살펴보겠습니다.

> 본 포스트는 David C. Lay et al.의 [Linear Algebra and Its Applications, 5th Edition](https://web.math.ucsb.edu/~bigelow/books/lay.pdf#page=136)의 `Section 2.4. Partitioned Matrices`를 참고하여 작성하였습니다.
{: .prompt-info}

## **Block Matrix란?**

`Block Matrix(블록 행렬)` 또는 `Partitioned Matrix(분할 행렬)`란 하나의 행렬을 `행(Row)`과 `열(Column)`을 기준으로 여러 개의 `부분 행렬(Submatrix)`로 분할하여 표현한 행렬을 의미합니다.

예를 들어 다음과 같은 $3 \times 3$ 크기의 행렬 $A$가 있다고 가정해 보겠습니다.

$$
A=
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{bmatrix}
$$

해당 행렬은 다음과 같이 4개의 `Block`으로 분할하여 표현할 수 있습니다.

$$
A=
\left[
\begin{array}{cc|c}
1 & 2 & 3 \\
4 & 5 & 6 \\
\hline
7 & 8 & 9
\end{array}
\right]
=
\begin{bmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{bmatrix}
$$

이때 각각의 `Block`은 다음과 같습니다.

$$
A_{11}=
\begin{bmatrix}
1 & 2 \\
4 & 5
\end{bmatrix},
\quad
A_{12}=
\begin{bmatrix}
3 \\
6
\end{bmatrix}
$$

$$
A_{21}=
\begin{bmatrix}
7 & 8
\end{bmatrix},
\quad
A_{22}=
\begin{bmatrix}
9
\end{bmatrix}
$$

일반적인 행렬에서는 $A_{ij}$가 하나의 `원소(Element)`를 나타내는 반면, 위와 같이 `Block Matrix`로 표현한 경우에는 $A_{ij}$가 하나의 부분 행렬을 나타냅니다.

> **여기서 주목할 점은 각각의 Block이 반드시 동일한 크기의 행렬일 필요는 없다는 점입니다.**

또한 기존 행렬을 여러 개의 `Block`으로 분할하더라도 행렬 자체의 크기나 원소의 값은 변경되지 않습니다. 동일한 행렬을 구조적으로 다르게 표현한 것뿐입니다.

## **Block Matrix Multiplication**

### **블록 행렬의 곱셈 방법**

`Block Matrix`로 표현된 두 행렬 $A$와 $B$가 있다고 가정해 보겠습니다.

$$
A=
\begin{bmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{bmatrix},
\quad
B=
\begin{bmatrix}
B_{11} & B_{12} \\
B_{21} & B_{22}
\end{bmatrix}
$$

각 `Block`의 크기가 곱셈을 수행할 수 있도록 적절하게 분할되어 있다면, 일반적인 행렬의 곱셈과 동일한 `행-열 규칙(Row-Column Rule)`을 적용할 수 있습니다.

$$
\begin{aligned}
AB
&=
\begin{bmatrix}
A_{11} & A_{12} \\
A_{21} & A_{22}
\end{bmatrix}
\begin{bmatrix}
B_{11} & B_{12} \\
B_{21} & B_{22}
\end{bmatrix} \\[8pt]
&=
\begin{bmatrix}
A_{11}B_{11}+A_{12}B_{21} &
A_{11}B_{12}+A_{12}B_{22} \\
A_{21}B_{11}+A_{22}B_{21} &
A_{21}B_{12}+A_{22}B_{22}
\end{bmatrix}
\end{aligned}
$$

일반적인 행렬의 곱셈에서는 각각의 원소를 곱하고 더하는 연산을 수행하지만, `Block Matrix Multiplication`에서는 각각의 `Block`에 대해 행렬의 곱셈과 덧셈을 수행합니다.

> **즉, 각각의 Block을 하나의 원소처럼 취급하여 일반적인 행렬의 곱셈 규칙을 적용하는 것입니다.**

### **블록 행렬의 곱셈 조건**

다만 `Block Matrix Multiplication`을 수행하기 위해서는 행렬을 분할하는 방식에 주의해야 합니다. 일반적인 행렬의 곱셈에서 행렬 $A$의 열의 개수와 행렬 $B$의 행의 개수가 동일해야 하는 것처럼, `Block` 단위의 곱셈에서도 동일한 조건이 성립해야 합니다.

예를 들어 행렬 $A$와 $B$를 다음과 같이 분할했다고 가정해 보겠습니다.

$$
A=
\left[
\begin{array}{c|c}
A_1 & A_2
\end{array}
\right],
\quad
B=
\left[
\begin{array}{c}
B_1 \\
\hline
B_2
\end{array}
\right]
$$

각 `Block`의 크기가 다음과 같다면,

- $A_1 \in \mathbb{R}^{m \times p}$
- $A_2 \in \mathbb{R}^{m \times q}$
- $B_1 \in \mathbb{R}^{p \times n}$
- $B_2 \in \mathbb{R}^{q \times n}$

다음과 같이 `Block Matrix Multiplication`을 수행할 수 있습니다.

$$
\begin{aligned}
AB
&=
\begin{bmatrix}
A_1 & A_2
\end{bmatrix}
\begin{bmatrix}
B_1 \\
B_2
\end{bmatrix} \\
&= A_1B_1+A_2B_2
\end{aligned}
$$

$A_1B_1$과 $A_2B_2$ 모두 $m \times n$ 크기의 행렬이므로 두 행렬을 더하는 것 또한 가능합니다.

> **따라서 행렬 $A$의 열을 분할하는 방식과 행렬 $B$의 행을 분할하는 방식이 일치해야 합니다.**

> Block Matrix Multiplication 시 주의사항
> : 두 행렬 $A$와 $B$의 전체 크기가 행렬의 곱셈을 수행할 수 있는 조건을 만족하더라도, `Block`의 분할 방식이 일치하지 않는다면 해당 분할 상태에서는 `Block Matrix Multiplication`을 수행할 수 없습니다.
> : 또한 행렬의 곱셈은 일반적으로 교환법칙이 성립하지 않으므로 각각의 `Block`을 곱하는 순서에도 주의해야 합니다.
{: .prompt-warning}

## **Block Matrix Multiplication 계산 예시**

### **일반적인 행렬의 곱셈과 비교**

다음과 같은 두 행렬 $A$와 $B$가 있다고 가정해 보겠습니다.

$$
A=
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6
\end{bmatrix},
\quad
B=
\begin{bmatrix}
1 \\
2 \\
3
\end{bmatrix}
$$

일반적인 행렬의 곱셈을 수행하면 다음과 같습니다.

$$
\begin{aligned}
AB
&=
\begin{bmatrix}
1 \times 1+2 \times 2+3 \times 3 \\
4 \times 1+5 \times 2+6 \times 3
\end{bmatrix} \\
&=
\begin{bmatrix}
14 \\
32
\end{bmatrix}
\end{aligned}
$$

이번에는 동일한 행렬을 각각 2개의 `Block`으로 분할하여 표현해 보겠습니다.

$$
A=
\left[
\begin{array}{cc|c}
1 & 2 & 3 \\
4 & 5 & 6
\end{array}
\right],
\quad
B=
\left[
\begin{array}{c}
1 \\
2 \\
\hline
3
\end{array}
\right]
$$

앞서 살펴본 `Block Matrix Multiplication`의 규칙을 적용하면 다음과 같습니다.

$$
\begin{aligned}
AB
&=
\begin{bmatrix}
1 & 2 \\
4 & 5
\end{bmatrix}
\begin{bmatrix}
1 \\
2
\end{bmatrix}
+
\begin{bmatrix}
3 \\
6
\end{bmatrix}
\begin{bmatrix}
3
\end{bmatrix} \\[8pt]
&=
\begin{bmatrix}
5 \\
14
\end{bmatrix}
+
\begin{bmatrix}
9 \\
18
\end{bmatrix} \\[8pt]
&=
\begin{bmatrix}
14 \\
32
\end{bmatrix}
\end{aligned}
$$

일반적인 행렬의 곱셈을 수행했을 때와 `Block Matrix Multiplication`을 수행했을 때의 결과가 동일하다는 것을 확인할 수 있습니다.

`Block Matrix Multiplication`은 기존 행렬의 곱셈과 다른 연산을 수행하는 것이 아니라, 기존 행렬의 곱셈을 `Block` 단위로 나누어 수행하는 방법이기 때문입니다.

### **Camera Projection Equation에서의 활용**

이번에는 `Computer Vision` 분야에서 사용되는 `Camera Projection Equation`의 일부를 예시로 살펴보겠습니다.

$$
K
\begin{bmatrix}

I & \mathbf{0}
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
Z \\
1
\end{bmatrix}
$$

이때 각 행렬은 다음과 같습니다.

- $K \in \mathbb{R}^{3 \times 3}$: `Camera Intrinsic Matrix`
- $I \in \mathbb{R}^{3 \times 3}$: `Identity Matrix(단위 행렬)`
- $\mathbf{0} \in \mathbb{R}^{3 \times 1}$: `Zero Vector(영벡터)`

먼저 우측의 `동차 좌표(Homogeneous Coordinates)`로 표현된 벡터를 다음과 같이 2개의 `Block`으로 분할할 수 있습니다. 일단 아래와 같이 $\mathbf{x}$를 정의하도록 하겠습니다.

$$
\mathbf{x}=
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
$$

그럼 우측의 `동차 좌표(Homogeneous Coordinates)`를 아래와 같이 표현할 수 있습니다.

$$
\left[
\begin{array}{c}
X \\
Y \\
Z \\
\hline
1
\end{array}
\right]
=
\begin{bmatrix}
\mathbf{x} \\
1
\end{bmatrix}
$$

이후 `Block Matrix Multiplication`을 적용하면 다음과 같이 수식을 정리할 수 있습니다.

$$
\begin{aligned}
K
\begin{bmatrix}
I & \mathbf{0}
\end{bmatrix}
\begin{bmatrix}
\mathbf{x} \\
1
\end{bmatrix}
&= K(I\mathbf{x}+\mathbf{0}\cdot 1) \\
&= K(\mathbf{x}+\mathbf{0}) \\
&= K\mathbf{x}
\end{aligned}
$$

따라서 최종적으로 다음과 같이 표현할 수 있습니다.

$$
\boxed{
K
\begin{bmatrix}
I & \mathbf{0}
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
Z \\
1
\end{bmatrix}
=
K
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
}
$$

위와 같이 행렬의 모든 원소를 나열하여 곱셈을 수행하지 않고도, `Block Matrix Multiplication`과 각 `Block`의 성질을 이용하여 수식을 간결하게 정리할 수 있습니다.

## **마치며**

이번 포스트에서는 `Block Matrix`의 개념과 `Block Matrix Multiplication`을 수행하는 방법에 대해 살펴보았습니다.

`Block Matrix Multiplication`은 일반적인 행렬의 곱셈 규칙을 부분 행렬 단위로 확장하여 적용하는 방법입니다.

특히 행렬 내부에 `단위 행렬(Identity Matrix)`이나 `영행렬(Zero Matrix)`처럼 특정한 성질을 가지는 부분 행렬이 존재하는 경우, 이러한 성질을 활용하여 복잡한 행렬의 연산을 보다 간결하게 표현할 수 있습니다.

이러한 `Block Matrix Multiplication`을 논문이나 서적에서 접했을 때, 저는 어렴풋이 이런 연산이 있나보다 생각만 했을 뿐 명확하게 살펴본 적은 없었던 것 같습니다. 이번 기회에 명확하게 연산법을 익혀놓으니까 속이 시원합니다.

이 포스트도 여러분들께 도움이 되기를 바랍니다. 감사합니다.

## References

- David C. Lay, Steven R. Lay, Judi J. McDonald, [Linear Algebra and Its Applications, 5th Edition](https://web.math.ucsb.edu/~bigelow/books/lay.pdf#page=136), Pearson, 2016, Section 2.4. Partitioned Matrices.
- Gilbert Strang, [Lecture 3: Multiplication and Inverse Matrices](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-3-multiplication-and-inverse-matrices/), MIT OpenCourseWare, 18.06 Linear Algebra.
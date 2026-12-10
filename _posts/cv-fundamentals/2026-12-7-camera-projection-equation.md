---
title: "[Computer Vision Fundamentals] Pinhole Camera Model 기반 Camera Projection Equation"
categories:
- Computer Vision Fundamentals
math: true
img_path: "/assets/img/posts/cv-fundamentals/2026-12-7-camera-projection-equation"
image:
  path: "/assets/img/posts/cv-fundamentals/2026-12-7-camera-projection-equation/thumbnail.png"
tags: [computer vision, camera geometry, pinhole camera model, camera projection, multiple view geometry, camera calibration]
---

> **해당 포스트는 `"Multiple View Geometry in Computer Vision(Second Edition)"`를 기반으로 작성했습니다.**
{: .prompt-info }

## **들어가기 전에**

`Computer Vision`에서는 3차원 공간상의 점(`3D Point`)과 2차원 이미지상의 점(`2D Image Point`) 사이의 기하학적 관계를 다루는 경우가 많습니다. 대표적으로 `LiDAR-Camera Calibration`에서는 `LiDAR`로부터 취득한 `3D Point Cloud`를 `Camera`로부터 취득한 `2D Image`에 `투영(Projection)`하기 위해 두 센서 사이의 기하학적 관계를 알아야 합니다.

그렇다면 3차원 공간상의 점을 어떻게 2차원 이미지상의 픽셀 좌표로 표현할 수 있을까요?

이를 이해하기 위해서는 `Camera`가 3차원 공간을 2차원 이미지로 표현하는 기하학적 원리와 각 좌표계 사이의 관계에 대해 알아야 합니다.

이번 포스트에서는 `Camera`의 이미지 형성 과정을 수학적으로 표현하는 가장 기본적인 `Camera Model` 중 하나인 `Pinhole Camera Model`을 살펴보고, 이를 기반으로 `Camera Projection Equation`을 유도하는 과정을 살펴보도록 하겠습니다.

## **Pinhole Camera Model이란?**

`Pinhole Camera Model(핀홀 카메라 모델)`에 대해 살펴보기에 앞서 실제 `Pinhole Camera(핀홀 카메라)`에서 이미지가 형성되는 원리를 살펴보도록 하겠습니다.

![1]({{ page.img_path }}/1.png){: .shadow .rounded-10 width='400'}

`Pinhole Camera`는 렌즈 대신 빛이 통과할 수 있는 `아주 작은 구멍(Pinhole)`을 이용하여 이미지를 형성하는 `Camera`입니다. 위의 그림과 같이 물체의 각 지점에서 나온 빛은 작은 구멍을 통과하여 반대편에 위치한 `이미지 평면(Image Plane)`에 도달하게 됩니다.

이 과정에서 물체의 위쪽에서 나온 빛은 이미지 평면의 아래쪽에 도달하고, 물체의 아래쪽에서 나온 빛은 이미지 평면의 위쪽에 도달하므로 반전된 이미지가 형성됩니다.

이때 구멍의 크기가 무한히 작다고 이상화하면, 이미지를 형성하는 모든 광선이 하나의 점을 통과한다고 가정할 수 있습니다. 이러한 점을 `투영 중심(Centre of Projection)`이라고 합니다.

> **Centre of Projection과 Camera Centre**
>
> `Pinhole Camera Model`에서 `Centre of Projection`은 `Camera Centre(카메라 중심)` 또는 `Optical Centre(광학 중심)`라고도 합니다.
>
> 여기서 `Camera Centre`는 Camera 외형의 물리적인 중심이 아닌 이미지 형성 과정에서의 기하학적인 투영 중심을 의미합니다.
{: .prompt-info}

그런데 이러한 이미지 형성 과정을 수학적으로 표현할 때는 실제 `Pinhole Camera`와 같이 이미지 평면을 반드시 투영 중심 뒤에 위치시킬 필요는 없습니다.

![2]({{ page.img_path }}/2.png){: .shadow .rounded-10 width='400'}
*Physical Image Plane and Virtual Image Plane*

위의 그림과 같이 물체와 투영 중심 사이에 `가상의 이미지 평면(Virtual Image Plane)`을 설정하더라도 물체의 각 지점과 투영 중심을 연결하는 직선은 동일합니다. 실제 이미지 평면에서는 반전된 이미지가 형성되는 반면, 가상의 이미지 평면에서는 물체와 동일한 방향의 이미지가 표현됩니다. 따라서 투영 중심을 원점으로 하고 물체가 위치한 방향을 양의 Z축으로 설정하면, 가상의 이미지 평면을 사용함으로써 이미지 반전에 따른 음의 부호 없이 투영 관계를 표현할 수 있습니다. 이러한 이미지 형성 과정을 기하학적으로 표현한 것이 아래의 그림입니다.

![3]({{ page.img_path }}/3.png){: .shadow .rounded-10}
*Pinhole Camera Geometry (Reference: Multiple View Geometry in Computer Vision, Figure 6.1, p. 154)*

위의 그림에서는 `Camera Centre` $C$를 3차원 좌표계의 원점으로 설정하고, 그 앞에 이미지 평면을 위치시켰습니다. 3차원 공간상의 임의의 점 $\mathbf{X}$와 투영 중심 $C$를 연결한 직선이 이미지 평면과 만나는 점이 바로 해당 3차원 점에 대응하는 2차원 이미지상의 점 $\mathbf{x}$가 됩니다. 이와 같이 하나의 투영 중심을 기준으로 공간상의 점을 평면에 투영하는 방식을 `Central Projection(중심 투영)`이라고 합니다.

> **즉, `Pinhole Camera Model`은 `Central Projection`을 기반으로 3차원 공간상의 점과 2차원 이미지 평면상의 점 사이의 기하학적 관계를 수학적으로 표현한 이상적인 Camera Model입니다.**

이후의 내용에서는 위의 그림과 같이 투영 중심 앞에 위치한 가상의 이미지 평면을 기준으로 설명하며, 이를 `Image Plane`이라고 표현하도록 하겠습니다.

### **Pinhole Camera Model의 기하학적 구조**

본격적으로 3차원 공간상의 점을 2차원 이미지 평면상의 점으로 투영하는 수식을 유도하기에 앞서, 앞서 살펴본 `Pinhole Camera Geometry`에 등장하는 주요 기하학적 요소들을 다시 정리하도록 하겠습니다.

![3]({{ page.img_path }}/3.png){: .shadow .rounded-10}
*Pinhole Camera Geometry (Reference: Multiple View Geometry in Computer Vision, Figure 6.1, p. 154)*

- **Camera Centre (카메라 중심, $C$)**
: 3차원 공간상의 점을 이미지 평면에 투영할 때 모든 투영선이 공통으로 통과하는 점입니다.
- **Image Plane (이미지 평면)**
: 3차원 공간상의 점이 투영되는 2차원 평면입니다. 현재 모델에서는 $Z=f$인 위치에 설정되어 있습니다.
- **Principal Axis (주축)**
: `Camera Centre`를 지나며 `Image Plane`에 수직인 직선입니다. 위의 그림에서는 3차원 좌표계의 Z축과 일치합니다.
- **Principal Point (주점, $\mathbf{p}$)**
: `Principal Axis`와 `Image Plane`이 만나는 점입니다.
- **Focal Length (초점거리, $f$)**
: `Pinhole Camera Model`에서 `Camera Centre`와 `Image Plane` 사이의 수직 거리를 의미합니다.

> **일반적인 Camera와 Pinhole Camera Model에서의 Focal Length**
>
> 일반적으로 렌즈를 사용하는 `Camera`에서의 `Focal Length(초점거리)`와 `Pinhole Camera Model`에서의 `Focal Length`는 정의하는 관점에 차이가 있습니다.
>
> ![4]({{ page.img_path }}/4.png){: .shadow .rounded-10}
> *Comparison of Focal Length in Thin Lens and Pinhole Camera Models*
>
> 먼저 위의 `Thin Lens Model(얇은 렌즈 모델)`을 살펴보겠습니다. 렌즈의 `광축(Optical Axis)`에 평행하게 입사한 광선은 렌즈에 의해 굴절되어 광축상의 한 점을 지나게 됩니다. 이러한 점을 `Focal Point(초점)`이라고 하며, 초점을 지나면서 광축에 수직인 평면을 `Focal Plane(초점면)`이라고 합니다.
>
> 이때 광학적 거리 측정의 기준이 되는 `Rear Principal Plane(후방 주평면)`과 `Focal Point` 사이의 거리를 `Focal Length`라고 합니다. 참고로 `Rear Principal Plane`의 위치는 렌즈의 광학적 특성에 의해 결정되며, 이상적인 `Thin Lens Model`에서는 렌즈의 중심 평면과 일치합니다.
>
> 여기서 주의해야 할 점은 물체의 선명한 상이 형성되는 `Image Plane`과 `Focal Plane`이 반드시 일치하지는 않는다는 것입니다. `Rear Principal Plane`부터 `Image Plane`까지의 거리는 `Image Distance`($d_i$)라고 하며, 물체까지의 거리에 따라 달라집니다. 이상적인 `Thin Lens Model`에서 물체거리가 무한대로 증가하는 극한에서는 `Image Plane`과 `Focal Plane`이 일치하게 됩니다. 다만 물체의 실제 크기가 일정하다면 상의 크기 또한 0으로 수렴하므로 물체의 형태를 구분할 수 없게 됩니다.
>
> 반면 `Pinhole Camera Model`에서는 렌즈에 의한 빛의 굴절 및 집속과 같은 광학적 특성을 고려하지 않습니다. 따라서 광학적인 의미의 `Focal Point`는 정의하지 않으며, `Camera Centre`와 `Image Plane` 사이의 수직 거리를 `Focal Length`라고 정의합니다.
>
> > **즉, 일반적인 렌즈를 사용하는 Camera에서의 `Focal Length`는 렌즈의 광학적 특성을 나타내는 파라미터인 반면, `Pinhole Camera Model`에서의 `Focal Length`는 3차원 공간상의 점을 이미지 평면에 투영할 때 투영의 크기를 결정하는 기하학적 파라미터입니다.**
{: .prompt-info}

### **Central Projection Equation**

앞서 살펴본 `Pinhole Camera Model`의 기하학적 구조를 기반으로 3차원 공간상의 점이 2차원 이미지 평면상의 점으로 투영되는 관계를 수식으로 표현해 보도록 하겠습니다.

이를 위해 앞서 살펴본 `Figure 6.1`과 같이 카메라를 기준으로 3차원 좌표계를 다음과 같이 설정하겠습니다.

- `Camera Centre`를 3차원 좌표계의 원점인 $(0,0,0)^T$으로 설정합니다.
- `Principal Axis`가 3차원 좌표계의 $Z$축과 일치하고, 카메라 앞쪽을 향하는 방향이 양의 $Z$축이 되도록 설정합니다.

이처럼 카메라를 기준으로 설정한 3차원 좌표계를 `Camera Coordinate System(카메라 좌표계)`이라고 합니다. 앞서 살펴본 가상의 `Image Plane`은 이 좌표계에서 $Z=f$인 평면에 위치합니다.

이제 3차원 공간상의 임의의 점 $\mathbf{X}$와 해당 점이 이미지 평면에 투영된 점 $\mathbf{x}$를 다음과 같이 정의하겠습니다.

$$
\mathbf{X} =
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix},
\quad
\mathbf{x} =
\begin{bmatrix}
x \\
y
\end{bmatrix}
$$

여기서 $\mathbf{X}$는 `Camera Coordinate System`에서 표현한 3차원 점이며, $\mathbf{x}$는 `Principal Point`를 원점으로 하는 2차원 이미지 좌표계에서 표현한 점입니다. 현재 이미지 좌표계의 두 좌표축은 각각 카메라 좌표계의 $X$축, $Y$축과 같은 방향을 향하고 서로 직교하며, 좌표는 픽셀 단위가 아닌 3차원 좌표와 동일한 물리적인 길이 단위로 표현하겠습니다.

아래의 `Figure 6.1` 오른쪽 그림은 이러한 투영 관계를 Y-Z 평면에서 표현한 것입니다.

![3]({{ page.img_path }}/3.png){: .shadow .rounded-10}
*Pinhole Camera Geometry (Reference: Multiple View Geometry in Computer Vision, Figure 6.1, p. 154)*

위의 그림에서 두 직각삼각형은 하나의 각을 공유하므로 삼각형의 닮음 관계가 성립합니다.

따라서 다음과 같은 비례식을 도출할 수 있습니다.

$$
\frac{y}{f} = \frac{Y}{Z}
$$

위의 식을 이미지 평면상의 좌표 $y$에 대해 정리하면 다음과 같습니다.

$$
y = f\frac{Y}{Z}
$$

마찬가지로 X-Z 평면에서도 동일한 삼각형의 닮음 관계가 성립하므로 다음과 같은 식을 도출할 수 있습니다.

$$
x = f\frac{X}{Z}
$$

따라서 3차원 공간상의 점 $\mathbf{X}$를 2차원 이미지 평면상의 점 $\mathbf{x}$로 투영하는 관계는 다음과 같이 표현할 수 있습니다.

$$
\boxed{
\begin{aligned}
x &= f\frac{X}{Z} \\
y &= f\frac{Y}{Z}
\end{aligned}
}
$$

이를 하나의 `Mapping`으로 표현하면 다음과 같습니다.

$$
(X,Y,Z)^T
\mapsto
\left(
f\frac{X}{Z},
f\frac{Y}{Z}
\right)^T
$$

위의 식이 바로 **"Multiple View Geometry in Computer Vision"**의 `Equation (6.1)`에서 제시한 기본적인 **`Central Projection`**을 나타내는 식입니다. 해당 식에서 주목해야 할 부분은 3차원 공간상의 점의 X축, Y축 좌표를 Z축 좌표로 나누는 연산입니다.

예를 들어, 두 점의 X축, Y축 좌표가 동일하고 Z축 좌표만 다르다고 가정하겠습니다.

$$
\mathbf{X}_1 =
\begin{bmatrix}
2 \\ 2 \\ 4
\end{bmatrix},
\quad
\mathbf{X}_2 =
\begin{bmatrix}
2 \\ 2 \\ 8
\end{bmatrix}
$$

이때 초점거리 $f=2$라고 가정하면 각 점이 이미지 평면에 투영된 좌표는 다음과 같습니다.

| 3D Point | $X$ | $Y$ | $Z$ | $x$ | $y$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $\mathbf{X}_1$ | 2 | 2 | 4 | 1 | 1 |
| $\mathbf{X}_2$ | 2 | 2 | 8 | 0.5 | 0.5 |

위의 예시와 같이 X축, Y축 좌표가 동일하더라도 Z축 좌표가 증가하면 이미지 평면에 투영된 점은 `Principal Point`에 가까워집니다.

이러한 특성은 동일한 크기의 물체라도 깊이가 증가할수록 이미지상에서 작게 보이는 `원근 효과(Perspective Effect)`를 설명할 수 있습니다.

## **Homogeneous Coordinates (동차 좌표)**

앞서 `Pinhole Camera Model`을 기반으로 다음과 같은 투영식을 도출하였습니다.

$$
\mathbf{x} =
\begin{bmatrix}
f\frac{X}{Z} \\
f\frac{Y}{Z}
\end{bmatrix}
$$

하지만 위의 식에는 입력 좌표 $Z$로 나누는 연산이 포함되어 있으므로, 일반적인 직교 좌표계에서는 하나의 선형 행렬 연산으로 표현할 수 없습니다. 이를 동차 좌표 사이의 선형 행렬 연산으로 표현하기 위해 사용하는 것이 바로 `Homogeneous Coordinates(동차 좌표)`입니다.

### **Homogeneous Coordinates란?**

`Homogeneous Coordinates`는 `사영 기하학(Projective Geometry)`에서 점을 표현하는 좌표 방식으로, 유한한 점의 경우 기존 좌표에 하나의 좌표 성분을 추가하여 표현할 수 있습니다.

예를 들어 2차원 공간상의 점 $(x,y)^T$는 동차 좌표계에서 다음과 같이 표현할 수 있습니다.

$$
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
$$

여기서 중요한 특징은 동차 좌표 벡터의 모든 성분에 0이 아닌 동일한 상수를 곱하더라도 동일한 점을 표현한다는 것입니다.

$$
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
\sim
\begin{bmatrix}
\lambda x \\
\lambda y \\
\lambda
\end{bmatrix},
\quad \lambda \neq 0
$$

여기서 $\sim$은 두 동차 좌표 벡터가 동일한 점을 표현한다는 의미입니다.

예를 들어 다음의 세 동차 좌표 벡터는 모두 동일한 2차원 공간상의 점 $(2,3)^T$를 표현합니다.

$$
\begin{bmatrix}
2 \\ 3 \\ 1
\end{bmatrix}
\sim
\begin{bmatrix}
4 \\ 6 \\ 2
\end{bmatrix}
\sim
\begin{bmatrix}
6 \\ 9 \\ 3
\end{bmatrix}
$$

따라서 동차 좌표로 표현된 유한한 점을 기존의 직교 좌표로 변환하려면 마지막 좌표 성분으로 나누면 됩니다.

$$
\begin{bmatrix}
a \\ b \\ w
\end{bmatrix}
\mapsto
\begin{bmatrix}
a/w \\ b/w
\end{bmatrix},
\quad w \neq 0
$$

마찬가지로 3차원 공간상의 점 $(X,Y,Z)^T$는 다음과 같은 동차 좌표로 표현할 수 있습니다.

$$
\begin{bmatrix}
X \\ Y \\ Z \\ 1
\end{bmatrix}
$$

정리하면 다음과 같습니다.

| 구분 | Cartesian Coordinates | Homogeneous Coordinates |
|:---:|:---:|:---:|
| 2D Point | $(x,y)^T$ | $(x,y,1)^T$ |
| 3D Point | $(X,Y,Z)^T$ | $(X,Y,Z,1)^T$ |

### **Central Projection의 행렬 표현**

그렇다면 앞서 도출한 `Central Projection`을 `Homogeneous Coordinates`를 이용하여 어떻게 행렬 연산으로 표현할 수 있을까요?

앞서 도출한 투영식을 동차 좌표로 표현하면 다음과 같습니다.

$$
\begin{bmatrix}
f\frac{X}{Z} \\
f\frac{Y}{Z} \\
1
\end{bmatrix}
$$

`Homogeneous Coordinates`에서는 모든 좌표 성분에 0이 아닌 동일한 상수를 곱하더라도 동일한 점을 표현한다고 하였습니다.

따라서 $Z \neq 0$인 경우 위의 동차 좌표 벡터에 $Z$를 곱하면 다음과 같습니다.

$$
Z
\begin{bmatrix}
f\frac{X}{Z} \\
f\frac{Y}{Z} \\
1
\end{bmatrix}
=
\begin{bmatrix}
fX \\
fY \\
Z
\end{bmatrix}
$$

이를 행렬의 곱으로 표현하면 다음과 같습니다.

$$
\begin{bmatrix}
fX \\
fY \\
Z
\end{bmatrix}
=
\begin{bmatrix}
f & 0 & 0 & 0 \\
0 & f & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
Z \\
1
\end{bmatrix}
$$

위의 식은 교재의 `Equation (6.2)`에 해당하며, 다음과 같이 간결하게 표현할 수 있습니다.

$$
\boxed{
\mathbf{x}_h = P\mathbf{X}_h
}
$$

여기서 각 변수는 다음과 같습니다.

- $\mathbf{X}_h$: 동차 좌표로 표현된 3차원 공간상의 점($4\times1$ Vector)
- $\mathbf{x}_h$: 동차 좌표로 표현된 2차원 이미지 평면상의 점($3\times1$ Vector)
- $P$: 3차원 공간상의 점을 이미지 평면상의 점으로 투영하는 `Camera Projection Matrix`($3\times4$ Matrix)

> **즉, `Homogeneous Coordinates`를 사용함으로써 기존의 좌표 표현에서는 비선형적인 투영 관계를 동차 좌표 사이의 선형 행렬 연산으로 표현할 수 있습니다.**

다만 실제 이미지 평면상의 2차원 좌표를 구하기 위해서는 행렬 연산 이후 마지막 좌표 성분인 $Z$로 나누는 과정이 여전히 필요합니다. `Homogeneous Coordinates`에서는 모든 좌표 성분을 0이 아닌 동일한 값으로 나누더라도 같은 점을 나타내므로, $Z$로 나누기 전과 후의 동차좌표는 동일한 점을 나타냅니다. 하지만 우리가 실제로 확인하고자 하는 이미지 평면상의 2차원 좌표는 `Cartesian Coordinates`이므로, 각 좌표 성분을 $Z$로 나누어 마지막 좌표 성분을 1로 만든 후 해당 성분을 제외합니다. 이때 마지막 좌표 성분으로 나누는 연산을 `Perspective Division`이라고 합니다.

## **Camera Intrinsic Parameters (카메라 내부 파라미터)**

`Camera Intrinsic Parameters(카메라 내부 파라미터)`는 카메라 좌표계에서 표현된 3차원 점이 이미지 평면상의 2차원 좌표로 어떻게 투영되는지를 결정하는 파라미터로, 카메라의 광학적 특성과 이미지 좌표계의 특성을 반영합니다. 카메라의 위치와 방향을 나타내는 외부 파라미터와는 구분됩니다.

대표적으로 앞서 살펴본 `Focal Length(초점거리)` 역시 카메라의 내부 파라미터에 해당합니다.

지금까지 살펴본 기본적인 `Pinhole Camera Model`에서는 투영 과정을 간단하게 표현하기 위해 이미지 평면상의 좌표계에 대해 다음과 같은 가정 및 설정을 적용했습니다.

- **첫 번째 가정**
: 이미지 평면상의 좌표계 원점이 `Principal Point`와 일치한다고 가정했습니다.

- **두 번째 설정**
: 이미지 평면상의 좌표를 픽셀 단위가 아닌 물리적인 길이 단위로 표현했습니다.

- **세 번째 가정**
: 이미지 평면상의 좌표계를 구성하는 두 좌표축이 서로 직교한다고 가정했습니다.

하지만 실제 디지털 이미지에서 사용하는 좌표계는 이러한 가정 및 설정과 다를 수 있습니다. 따라서 실제 이미지상의 픽셀 좌표를 구하기 위해서는 이미지 좌표계의 원점, 단위 및 좌표축 사이의 관계 등을 고려해야 합니다.

지금부터 이러한 요소들을 기존의 `Camera Projection Equation`에 하나씩 반영하면서 카메라의 내부 파라미터 행렬을 도출하고 일반화하는 과정을 살펴보겠습니다.

> **세 번째 가정은 당연한 것이 아닌가?**
> : 우리는 일반적으로 두 좌표축이 서로 90°를 이루는 `직교 좌표계(Orthogonal Coordinate System)`에 익숙합니다. 따라서 이미지 평면상의 두 좌표축이 서로 직교한다는 것을 굳이 가정해야 하는지 의문이 들 수 있습니다.
> : 실제로 대부분의 일반적인 카메라에서는 두 좌표축의 비직교성을 고려할 필요가 없습니다. 하지만 카메라 모델을 수학적으로 일반화하기 위해서는 두 좌표축이 서로 직교하지 않는 경우까지 고려할 수 있습니다.
> : 이러한 좌표축의 비직교성을 반영하는 내부 파라미터가 바로 `Skew Parameter`입니다. 이후 `Skew Parameter`를 다룰 때 세 번째 가정을 완화하여 카메라 모델을 일반화하는 과정을 살펴보겠습니다.
{: .prompt-info}

### **Principal Point Offset**

먼저 `첫번째 가정`인 `이미지 평면상의 좌표계 원점에 대한 가정`을 일반화해 보겠습니다. 앞서 유도한 `Camera Projection Equation`에서는 이미지 평면상의 좌표계 원점이 `Principal Point`와 일치한다고 가정했습니다.

하지만 실제 디지털 이미지에서는 일반적으로 이미지의 좌측 상단을 좌표계의 원점으로 사용하므로 `Principal Point`와 이미지 좌표계의 원점이 일치하지 않을 수 있습니다.

따라서 두 점 사이의 위치 차이를 고려해야 하며, 이러한 위치 차이를 `Principal Point Offset(주점 오프셋)`이라고 합니다.

![5]({{ page.img_path }}/5.png){: .shadow .rounded-10 width='400'}
*Image and Camera Coordinate Systems (Reference: Multiple View Geometry in Computer Vision, Figure 6.2, p. 155)*

위의 그림은 교재의 `Figure 6.2`로, `Principal Point`를 원점으로 하는 좌표계 $(x_{cam},y_{cam})$와 이미지 평면상의 좌표계 $(x,y)$ 사이의 관계를 나타낸 것입니다.

이미지 좌표계에서 `Principal Point`의 좌표를 $\mathbf{p}=(p_x,p_y)^T$라고 정의하겠습니다. 두 좌표계의 축 방향과 좌표 단위가 동일하다고 가정하면, 기존의 투영식에 $p_x$와 $p_y$를 각각 더해줌으로써 좌표계 원점 사이의 위치 차이를 반영할 수 있습니다.

따라서 `Principal Point Offset`을 고려한 투영식은 다음과 같습니다.

$$
\begin{aligned}
x &= f\frac{X}{Z}+p_x \\
y &= f\frac{Y}{Z}+p_y
\end{aligned}
$$

위의 식에서 $Z\neq0$인 경우 양변에 $Z$를 곱하면 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
Zx &= fX+p_xZ \\
Zy &= fY+p_yZ
\end{aligned}
$$

이를 `Homogeneous Coordinates`를 이용한 행렬의 곱으로 표현하면 다음과 같습니다.

$$
Z
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
=
\begin{bmatrix}
f & 0 & p_x & 0 \\
0 & f & p_y & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
\begin{bmatrix}
X \\
Y \\
Z \\
1
\end{bmatrix}
$$

여기서 $f$는 카메라의 `Focal Length`를 나타내며, $p_x$와 $p_y$는 이미지 좌표계에서 `Principal Point`의 위치를 나타냅니다. 이 세 가지 파라미터는 카메라 좌표계상의 3차원 점을 이미지 좌표계상의 2차원 점으로 투영하는 과정에 관여하는 내부 파라미터입니다.

이러한 내부 파라미터들을 별도의 행렬로 표현하기 위해 위의 $3\times4$ 행렬을 다음과 같이 $3\times3$ 행렬과 $3\times4$ 행렬의 곱으로 분리할 수 있습니다.

$$
\begin{bmatrix}
f & 0 & p_x & 0 \\
0 & f & p_y & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
=
\begin{bmatrix}
f & 0 & p_x \\
0 & f & p_y \\
0 & 0 & 1
\end{bmatrix}
\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
$$

이때 카메라의 내부 파라미터를 포함하고 있는 $3\times3$ 행렬을 $K$라고 정의하겠습니다.

$$
K =
\begin{bmatrix}
f & 0 & p_x \\
0 & f & p_y \\
0 & 0 & 1
\end{bmatrix}
$$

교재에서는 해당 행렬을 `Camera Calibration Matrix`라고 정의하며, 일반적으로 `Camera Intrinsic Matrix(카메라 내부 파라미터 행렬)`라고도 합니다.

따라서 현재까지 도출한 `Camera Projection Matrix`는 다음과 같이 표현할 수 있습니다.

$$
P=K[I\mid\mathbf{0}]
$$

여기서 $I$는 $3\times3$ `단위 행렬(Identity Matrix)`이며, $\mathbf{0}$은 $3\times1$ `영벡터(Zero Vector)`입니다.

`Principal Point Offset`은 이미지 평면상의 좌표계 원점에 대한 가정을 일반화하는 과정입니다. 따라서 앞서 `Central Projection Equation`을 유도할 때 설정한 `Camera Coordinate System`은 그대로 유지됩니다.

즉, 3차원 점은 여전히 카메라 좌표계에서 표현되므로 `Camera Projection Matrix`에서 내부 파라미터 행렬인 $K$만 변경되며, $[I\mid\mathbf{0}]$은 그대로 유지됩니다.

지금까지 이미지 평면상의 좌표계 원점에 대한 가정을 일반화했습니다. 하지만 여전히 이미지 평면상의 좌표를 물리적인 길이 단위로 표현하고 있으므로, 실제 디지털 이미지상의 픽셀 좌표를 구하기 위해서는 픽셀 단위로의 변환 과정이 필요합니다.

### **Pixel Coordinate System**

다음으로 `두 번째 설정`인 `이미지 평면상의 좌표를 표현하는 단위`에 대해 살펴보겠습니다.

지금까지 도출한 `Camera Projection Equation`에서는 `Image Plane`상의 좌표를 물리적인 길이 단위로 표현했습니다. 

예를 들어 `Focal Length`인 $f$가 mm 단위로 주어지고, 3차원 좌표 역시 mm 단위로 표현된다면 투영된 이미지 평면상의 좌표도 mm 단위로 표현됩니다.

하지만 실제 디지털 이미지는 여러 개의 `Pixel(픽셀)`로 구성되어 있으며, 이미지상의 점은 일반적으로 픽셀 단위의 좌표로 표현됩니다.

따라서 실제 이미지상의 픽셀 좌표를 구하기 위해서는 물리적인 길이 단위에서 픽셀 단위로 변환하는 과정이 필요합니다.

#### **물리적인 길이 단위에서 픽셀 단위로의 변환**

먼저 물리적인 길이 단위와 픽셀 단위 사이의 관계를 살펴보겠습니다.

예를 들어, 하나의 픽셀에 해당하는 물리적인 길이가 0.005mm라고 가정하겠습니다. 이때 해당 값의 역수를 취하면 단위 길이당 픽셀 수를 구할 수 있습니다.

$$
\frac{1}{0.005\text{ mm/pixel}}
=200\text{ pixels/mm}
$$

이는 이미지 평면상의 물리적인 길이 1mm에 200개의 픽셀이 대응한다는 의미입니다.

> **즉, 이미지 평면상의 물리적인 길이(ex. 3mm)에 단위 길이당 픽셀 수(ex. 200pixels/mm)를 곱해주면 픽셀 단위의 길이(ex. 600pixels)를 구할 수 있습니다.**

이때 이미지 평면상의 두 방향에서 단위 길이당 픽셀 수를 각각 다음과 같이 정의하겠습니다.

- $m_x$: 이미지 평면의 $x$축 방향에서 단위 길이당 픽셀 수
- $m_y$: 이미지 평면의 $y$축 방향에서 단위 길이당 픽셀 수

여기서 $m_x$와 $m_y$를 각각 정의하는 이유는 하나의 픽셀에 대응하는 물리적인 가로 길이와 세로 길이가 서로 다를 수 있기 때문입니다.

따라서 이미지 좌표계의 원점과 좌표축의 방향은 그대로 유지하면서 물리적인 길이 단위로 표현된 이미지 평면상의 좌표 $(x,y)^T$를 픽셀 좌표 $(u,v)^T$로 변환하면 다음과 같습니다.

$$
\begin{aligned}
u &= m_xx \\
v &= m_yy
\end{aligned}
$$

이를 행렬의 곱으로 표현하면 다음과 같습니다.

$$
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix}
=
\begin{bmatrix}
m_x & 0 & 0 \\
0 & m_y & 0 \\
0 & 0 & 1
\end{bmatrix}
\begin{bmatrix}
x \\
y \\
1
\end{bmatrix}
$$

#### **Camera Intrinsic Matrix의 일반화**

앞서 [`Principal Point Offset`](#principal-point-offset)을 고려하여 도출한 투영식은 다음과 같습니다.

$$
\begin{aligned}
x &= f\frac{X}{Z}+p_x \\
y &= f\frac{Y}{Z}+p_y
\end{aligned}
$$

위의 식에 물리적인 길이 단위에서 픽셀 단위로 변환하는 과정을 적용하면 다음과 같습니다.

$$
\begin{aligned}
u &= m_x\left(f\frac{X}{Z}+p_x\right) \\
v &= m_y\left(f\frac{Y}{Z}+p_y\right)
\end{aligned}
$$

이를 전개하면 다음과 같습니다.

$$
\begin{aligned}
u &= m_xf\frac{X}{Z}+m_xp_x \\
v &= m_yf\frac{Y}{Z}+m_yp_y
\end{aligned}
$$

위의 식에서 다음과 같이 새로운 파라미터를 정의하겠습니다.

$$
\begin{aligned}
f_x &= m_xf \\
f_y &= m_yf \\
c_x &= m_xp_x \\
c_y &= m_yp_y
\end{aligned}
$$

각 파라미터의 의미는 다음과 같습니다.

| 파라미터 | 의미 | 단위 |
|:---:|:---|:---:|
| $f_x$ | $x$축 방향에서 픽셀 단위로 표현한 Focal Length | pixel |
| $f_y$ | $y$축 방향에서 픽셀 단위로 표현한 Focal Length | pixel |
| $c_x$ | 픽셀 좌표계에서 Principal Point의 $u$ 좌표 | pixel |
| $c_y$ | 픽셀 좌표계에서 Principal Point의 $v$ 좌표 | pixel |

> **Focal Length가 두 개로 나누어지는 이유는 무엇일까?**
> : `Pinhole Camera Model`에서 `Focal Length`인 $f$는 `Camera Centre`와 `Image Plane` 사이의 수직 거리이므로 하나의 값을 가집니다.
> : 하지만 이를 픽셀 단위로 표현할 때는 이미지 평면의 가로 방향과 세로 방향에서 단위 길이당 픽셀 수가 서로 다를 수 있습니다.
> : 따라서 동일한 `Focal Length`라도 픽셀 단위로 변환하는 과정에서 $f_x=m_xf$와 $f_y=m_yf$라는 서로 다른 값으로 표현될 수 있습니다.
> : > **즉, 물리적인 초점거리가 두 개 존재하는 것이 아니라, 하나의 초점거리를 각 방향의 픽셀 단위로 표현한 것입니다.**
{: .prompt-info}

따라서 픽셀 단위로 표현한 `Camera Projection Equation`은 다음과 같습니다.

$$
\boxed{
\begin{aligned}
u &= f_x\frac{X}{Z}+c_x \\
v &= f_y\frac{Y}{Z}+c_y
\end{aligned}
}
$$

이를 기존의 `Camera Intrinsic Matrix`를 기준으로 살펴보면, 기존 행렬에 픽셀 단위로 변환하는 행렬을 왼쪽에서 곱한 것과 같습니다.

$$
\begin{aligned}
K
&=
\begin{bmatrix}
m_x & 0 & 0 \\
0 & m_y & 0 \\
0 & 0 & 1
\end{bmatrix}
\begin{bmatrix}
f & 0 & p_x \\
0 & f & p_y \\
0 & 0 & 1
\end{bmatrix}
\\[6pt]
&=
\begin{bmatrix}
m_xf & 0 & m_xp_x \\
0 & m_yf & m_yp_y \\
0 & 0 & 1
\end{bmatrix}
\end{aligned}
$$

앞서 정의한 파라미터를 이용하면 다음과 같이 표현할 수 있습니다.

$$
\boxed{
K=
\begin{bmatrix}
f_x & 0 & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
}
$$

위의 행렬은 교재의 `Equation (6.9)`에 해당합니다. 참고로 교재에서는 $f_x$, $f_y$를 각각 $\alpha_x$, $\alpha_y$로 표현하고 있으며, $c_x$, $c_y$를 각각 $x_0$, $y_0$로 표현하고 있습니다.

따라서 현재까지 도출한 `Camera Projection Matrix`는 다음과 같습니다.

$$
P=
\begin{bmatrix}
f_x & 0 & c_x & 0 \\
0 & f_y & c_y & 0 \\
0 & 0 & 1 & 0
\end{bmatrix}
=
K[I\mid\mathbf{0}]
$$

`Principal Point Offset`을 적용할 때와 마찬가지로, 픽셀 단위로 변환하는 과정에서도 앞서 설정한 `Camera Coordinate System`은 변경되지 않습니다. 따라서 내부 파라미터 행렬인 $K$만 변경되며, $[I\mid\mathbf{0}]$은 그대로 유지됩니다.

### **Skew Parameter**

마지막으로 `세 번째 가정`인 `이미지 평면상의 두 좌표축이 서로 직교한다는 가정`을 일반화해 보겠습니다.

지금까지는 이미지 평면상의 좌표계를 구성하는 두 좌표축이 서로 90°를 이룬다고 가정했습니다.

하지만 카메라 모델을 수학적으로 일반화하기 위해서는 두 좌표축이 서로 직교하지 않는 경우까지 고려할 수 있습니다.

이러한 좌표축의 비직교성을 반영하기 위해 도입하는 내부 파라미터가 바로 `Skew Parameter`($s$)입니다.

앞서 도출한 `Camera Intrinsic Matrix`는 다음과 같습니다.

$$
K=
\begin{bmatrix}
f_x & 0 & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
$$

여기에 `Skew Parameter`인 $s$를 추가하면 다음과 같이 표현할 수 있습니다.

$$
\boxed{
K=
\begin{bmatrix}
f_x & s & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
}
$$

이를 `Camera Projection Equation`으로 표현하면 다음과 같습니다.

$$
\begin{aligned}
u &= f_x\frac{X}{Z}+s\frac{Y}{Z}+c_x \\
v &= f_y\frac{Y}{Z}+c_y
\end{aligned}
$$

기존 투영식과 비교했을 때 달라진 부분은 $u$ 좌표를 계산하는 과정에 $s\frac{Y}{Z}$라는 항이 추가되었다는 것입니다.

기존에는 3차원 점의 $X$ 성분과 깊이 $Z$를 이용하여 이미지 평면상의 $u$ 좌표를 계산했습니다. 하지만 `Skew Parameter`를 고려하면 3차원 점의 $Y$ 성분 또한 $u$ 좌표에 영향을 미치게 됩니다.

다만 교재에서는 대부분의 일반적인 카메라에서 `Skew Parameter`가 0이라고 설명하고 있습니다. 따라서 일반적인 카메라에서는 다음과 같이 $s=0$인 `Camera Intrinsic Matrix`를 사용하는 경우가 많습니다.

> **Skew Parameter가 0이 아닌 경우는 언제일까?**
> : 일반적인 카메라에서는 이미지 센서의 픽셀 배열이 서로 직교하므로 `Skew Parameter`를 0으로 설정하는 경우가 많습니다.
> : 하지만 과거 `Frame Grabber` 기반 카메라에서는 영상 신호를 처리하는 과정에서 발생하는 타이밍 문제로 인해 이미지에 `전단 변형(Shearing)`이 발생할 수 있었습니다.
> : 또한 이미 촬영한 사진을 다시 촬영하거나 필름을 확대하는 과정에서도 `Skew Parameter`가 0이 아닌 카메라 모델이 도출될 수 있다고 합니다.
> : 이러한 상황은 우리가 휴대폰 카메라로 문서를 스캔하는 경우를 생각해 보면 쉽게 이해할 수 있습니다. 이미 인쇄된 사진을 휴대폰 카메라로 비스듬하게 촬영하면, 원본 사진에서 서로 직교하던 선들이 촬영된 이미지에서는 서로 직교하지 않을 수 있습니다.
> : 이처럼 최초의 촬영 과정과 이후의 재촬영 과정을 하나의 카메라 모델로 표현하면 `Skew Parameter`가 0이 아닌 `Camera Intrinsic Matrix`가 도출될 수 있습니다.
> : 다만 이는 휴대폰 카메라 자체의 내부 파라미터가 변경되었다는 의미가 아니라, 두 번의 투영 과정을 하나의 카메라 모델로 표현한 결과입니다.
> : 따라서 `Skew Parameter`는 일반적인 카메라에서 반드시 고려해야 하는 파라미터라기보다는, 이미지 좌표축의 비직교성까지 표현할 수 있도록 카메라 모델을 수학적으로 일반화하기 위해 도입한 파라미터라고 볼 수 있습니다.
{: .prompt-info}

### **Camera Intrinsic Parameters 정리**

지금까지 기본적인 `Pinhole Camera Model`에서 설정했던 이미지 좌표계의 원점, 단위 및 좌표축 사이의 관계를 하나씩 일반화하면서 `Camera Intrinsic Matrix`를 도출했습니다.

각 과정에서 도입한 파라미터를 정리하면 다음과 같습니다.

| 구분 | 고려한 요소 | 관련 파라미터 |
|:---:|:---|:---:|
| Basic Pinhole Camera Model | 초점거리 | $f$ |
| Principal Point Offset | 이미지 좌표계 원점과 주점 사이의 위치 차이 | $p_x,p_y$ |
| Pixel Coordinate System | 물리적인 길이 단위에서 픽셀 단위로의 변환 | $f_x,f_y,c_x,c_y$ |
| Skew Parameter | 이미지 좌표축의 비직교성 | $s$ |

최종적으로 도출한 `Camera Intrinsic Matrix`는 다음과 같습니다.

$$
\boxed{
K=
\begin{bmatrix}
f_x & s & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
}
$$

위의 행렬에는 $f_x$, $f_y$, $c_x$, $c_y$, $s$라는 5개의 내부 파라미터가 포함되어 있습니다.

따라서 카메라 좌표계에서 표현된 3차원 점을 이미지상의 픽셀 좌표로 투영하는 관계는 다음과 같이 표현할 수 있습니다.

$$
Z
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix}
=
\underbrace{
\begin{bmatrix}
f_x & s & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
}_{K}
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix}
$$

> **즉, `Camera Intrinsic Matrix`는 카메라 좌표계에서 표현된 3차원 점을 이미지상의 픽셀 좌표로 투영하는 데 필요한 내부 파라미터들을 하나의 행렬로 표현한 것입니다.**

하지만 지금까지는 3차원 공간상의 점이 앞서 설정한 `Camera Coordinate System`을 기준으로 표현되어 있다고 가정했습니다.

실제로 우리가 투영하고자 하는 3차원 점은 반드시 카메라 좌표계에서 표현되는 것은 아닙니다.

예를 들어 `LiDAR`로부터 취득한 `3D Point Cloud`는 일반적으로 `LiDAR`를 기준으로 설정한 좌표계에서 표현됩니다. 따라서 이를 카메라 이미지에 투영하기 위해서는 먼저 `LiDAR Coordinate System`과 `Camera Coordinate System` 사이의 관계를 고려해야 합니다.

> **이처럼 서로 다른 3차원 좌표계 사이의 관계를 고려하기 위해 필요한 파라미터가 바로 `Camera Extrinsic Parameters`입니다.**

## **Camera Extrinsic Parameters (카메라 외부 파라미터)**

`Camera Extrinsic Parameters(카메라 외부 파라미터)`는 카메라의 위치와 방향을 기준이 되는 외부 좌표계에 대해 나타내는 파라미터입니다.

앞서 살펴본 `Camera Intrinsic Parameters`가 카메라 좌표계에서 표현된 3차원 점을 이미지상의 픽셀 좌표로 투영하는 관계를 나타낸다면, `Camera Extrinsic Parameters`는 외부 좌표계에서 표현된 3차원 점을 카메라 좌표계상의 점으로 변환하는 관계를 나타냅니다.

이를 이해하기 위해서는 먼저 `World Coordinate System`과 `Camera Coordinate System`을 구분할 필요가 있습니다.

### **World Coordinate System과 Camera Coordinate System**

앞서 `Central Projection Equation`을 유도할 때 다음과 같이 카메라를 기준으로 3차원 좌표계를 설정했습니다.

- `Camera Centre`를 3차원 좌표계의 원점인 $(0,0,0)^T$으로 설정했습니다.
- `Principal Axis`가 3차원 좌표계의 $Z$축과 일치하도록 설정했습니다.

이처럼 카메라를 기준으로 설정한 3차원 좌표계를 `Camera Coordinate System(카메라 좌표계)`이라고 설명했습니다.

하지만 3차원 공간상의 점을 표현할 때 반드시 카메라를 기준으로 좌표계를 설정해야 하는 것은 아닙니다. 카메라의 위치나 방향과 관계없이 3차원 공간상의 특정 지점과 방향을 기준으로 좌표계를 설정할 수도 있습니다.

이러한 기준 좌표계를 `World Coordinate System(월드 좌표계)`이라고 합니다.

두 좌표계를 정리하면 다음과 같습니다.

- **Camera Coordinate System (카메라 좌표계)**
: 카메라를 기준으로 설정한 3차원 좌표계입니다. `Camera Centre`가 원점이며, `Principal Axis`가 $Z$축과 일치합니다.

- **World Coordinate System (월드 좌표계)**
: 3차원 공간상의 점과 카메라의 위치 및 방향 등을 표현하기 위해 사용하는 기준 좌표계입니다.

동일한 3차원 공간상의 점이라도 어떤 좌표계를 기준으로 표현하는지에 따라 서로 다른 좌표값을 가질 수 있습니다.

따라서 월드 좌표계에서 표현된 점을 이미지 평면에 투영하기 위해서는 먼저 해당 점을 카메라 좌표계상의 점으로 변환해야 합니다.

### **Camera Rotation and Translation**

두 좌표계 사이의 관계는 `Rotation(회전)`과 `Translation(이동)`을 이용하여 표현할 수 있습니다.

월드 좌표계에서 표현된 3차원 점을 $$\mathbf{X}_w$$, 카메라 좌표계에서 표현된 동일한 3차원 점을 $\mathbf{X}_{cam}$이라고 정의하겠습니다.

$$
\mathbf{X}_w=
\begin{bmatrix}
X_w \\
Y_w \\
Z_w
\end{bmatrix},
\quad
\mathbf{X}_{cam}=
\begin{bmatrix}
X_{cam} \\
Y_{cam} \\
Z_{cam}
\end{bmatrix}
$$

또한 월드 좌표계에서 표현한 `Camera Centre`의 위치를 $\mathbf{C}_w$라고 정의하겠습니다.

$$
\mathbf{C}_w=
\begin{bmatrix}
C_x \\
C_y \\
C_z
\end{bmatrix}
$$

월드 좌표계에서 표현된 점을 카메라 좌표계로 변환하기 위해서는 두 좌표계의 원점과 좌표축 방향의 차이를 고려해야 합니다.

#### **Translation**

먼저 월드 좌표계상의 점 $\mathbf{X}_w$에서 월드 좌표계상의 카메라 위치 $\mathbf{C}_w$를 빼줍니다.

$$
\mathbf{X}_w-\mathbf{C}_w
$$

이 연산을 통해 좌표축의 방향은 그대로 유지하면서 좌표계의 원점을 `Camera Centre`로 이동시킨 것과 동일한 좌표 표현을 얻을 수 있습니다.

하지만 아직 두 좌표계의 좌표축 방향이 일치하는 것은 아닙니다.

#### **Rotation**

따라서 카메라 좌표계의 좌표축 방향에 맞도록 회전 변환을 적용해야 합니다.

이때 월드 좌표계에서 카메라 좌표계로의 회전을 나타내는 $3\times3$ `Rotation Matrix(회전 행렬)`를 $R$이라고 정의하면, 다음과 같이 표현할 수 있습니다.

$$
\mathbf{X}_{cam}
=
R(\mathbf{X}_w-\mathbf{C}_w)
$$

이를 전개하면 다음과 같습니다.

$$
\mathbf{X}_{cam}
=
R\mathbf{X}_w-R\mathbf{C}_w
$$

여기서 다음과 같이 `Translation Vector(이동 벡터)`인 $\mathbf{t}$를 정의하겠습니다.

$$
\mathbf{t}=-R\mathbf{C}_w
$$

따라서 월드 좌표계에서 카메라 좌표계로의 변환은 다음과 같이 표현할 수 있습니다.

$$
\boxed{
\mathbf{X}_{cam}=R\mathbf{X}_w+\mathbf{t}
}
$$

여기서 $R$과 $\mathbf{t}$가 바로 카메라의 외부 파라미터에 해당합니다.

> **Translation Vector는 카메라의 위치를 의미하는 것일까?**
> : $\mathbf{t}$를 카메라의 위치라고 생각할 수 있지만, 엄밀하게 말하면 월드 좌표계에서 표현된 카메라의 위치는 $\mathbf{C}_w$입니다.
> : $\mathbf{t}$는 월드 좌표계에서 카메라 좌표계로 변환하는 과정에서 사용되는 이동 벡터이며, 두 벡터는 다음과 같은 관계를 가집니다.
> : $$\mathbf{t}=-R\mathbf{C}_w$$
> : 반대로 월드 좌표계에서의 카메라 위치를 구하기 위해서는 다음과 같이 계산해야 합니다.
> : $$\mathbf{C}_w=-R^T\mathbf{t}$$
> : 이는 [회전 행렬의 역행렬이 전치 행렬과 동일한 $R^{-1}=R^T$라는 특성](../rotation-matrix-feature/)을 이용한 것입니다.
{: .prompt-info}

#### **Homogeneous Coordinates를 이용한 좌표계 변환**

앞서 살펴본 좌표계 변환을 `Homogeneous Coordinates`를 이용하여 표현하면 다음과 같습니다.

$$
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
$$

여기서 각 행렬과 벡터의 크기는 다음과 같습니다.

- $R$: $3\times3$ Rotation Matrix
- $\mathbf{t}$: $3\times1$ Translation Vector
- $\mathbf{0}^T$: $1\times3$ Zero Vector

이때 다음과 같은 $4\times4$ 행렬을 $T_{cam\leftarrow w}$라고 정의하겠습니다.

$$
T_{cam\leftarrow w}
=
\begin{bmatrix}
R & \mathbf{t} \\
\mathbf{0}^T & 1
\end{bmatrix}
$$

이 행렬은 월드 좌표계에서 카메라 좌표계로의 `Rigid Body Transformation(강체 변환)`을 나타냅니다.

따라서 월드 좌표계상의 점을 카메라 좌표계상의 점으로 변환하는 과정은 다음과 같이 간결하게 표현할 수 있습니다.

$$
\mathbf{X}_{cam,h}
=
T_{cam\leftarrow w}\mathbf{X}_{w,h}
$$

여기서 $$\mathbf{X}_{cam,h}$$와 $\mathbf{X}_{w,h}$는 각각 카메라 좌표계와 월드 좌표계에서 동차 좌표로 표현된 3차원 점입니다.

## **Camera Projection Equation**

지금까지 `Pinhole Camera Model`을 기반으로 `Camera Intrinsic Parameters`와 `Camera Extrinsic Parameters`를 각각 도출했습니다.

이제 두 파라미터를 함께 이용하여 월드 좌표계상의 3차원 점을 이미지상의 픽셀 좌표로 투영하는 관계를 표현해 보겠습니다.

전체적인 투영 과정은 다음 두 단계로 구분할 수 있습니다.

1. `Camera Extrinsic Parameters`를 이용하여 월드 좌표계상의 3차원 점을 카메라 좌표계상의 3차원 점으로 변환합니다.
2. `Camera Intrinsic Parameters`를 이용하여 카메라 좌표계상의 3차원 점을 이미지상의 동차 좌표로 투영한 후 `Perspective Division`을 수행합니다.

앞서 내부 파라미터를 고려하여 도출한 투영식은 다음과 같습니다.

$$
\mathbf{x}_h=K[I\mid\mathbf{0}]\mathbf{X}_{cam,h}
$$

하지만 월드 좌표계에서 표현된 점을 투영하기 위해서는 다음과 같은 좌표계 변환이 선행되어야 합니다.

$$
\mathbf{X}_{cam,h}
=
\begin{bmatrix}
R & \mathbf{t} \\
\mathbf{0}^T & 1
\end{bmatrix}
\mathbf{X}_{w,h}
$$

따라서 위의 두 식을 결합하면 다음과 같습니다.

$$
\mathbf{x}_h
=
K[I\mid\mathbf{0}]
\begin{bmatrix}
R & \mathbf{t} \\
\mathbf{0}^T & 1
\end{bmatrix}
\mathbf{X}_{w,h}
$$

이때 다음과 같은 행렬 연산이 성립합니다.

따라서 위의 두 식을 결합하면 다음과 같습니다.

$$
\mathbf{x}_h
=
K[I\mid\mathbf{0}]
\begin{bmatrix}
R & \mathbf{t} \\
\mathbf{0}^T & 1
\end{bmatrix}
\mathbf{X}_{w,h}
$$

이때 행렬의 곱셈에서는 `결합법칙(Associative Law)`이 성립하므로, 다음과 같이 두 행렬의 곱을 먼저 계산할 수 있습니다.

$$
\begin{aligned}
[I\mid\mathbf{0}]
\begin{bmatrix}
R & \mathbf{t} \\
\mathbf{0}^T & 1
\end{bmatrix}
&=
\begin{bmatrix}
IR+\mathbf{0}\mathbf{0}^T &
I\mathbf{t}+\mathbf{0}\cdot1
\end{bmatrix}\\[8pt]
&=
\begin{bmatrix}
R & \mathbf{t}
\end{bmatrix}\\[8pt]
&=[R\mid\mathbf{t}]
\end{aligned}
$$

위의 연산은 `Block Matrix(블록 행렬)`의 곱셈에 해당합니다. 여기서 $$I$$는 단위 행렬이므로 $$IR=R$$, $$I\mathbf{t}=\mathbf{t}$$가 성립하며, 영벡터를 포함하는 나머지 항은 각각 영행렬과 영벡터가 됩니다.

따라서 최종적인 `Camera Projection Equation`은 다음과 같이 표현할 수 있습니다.

$$
\boxed{
\mathbf{x}_h=K[R\mid\mathbf{t}]\mathbf{X}_{w,h}
}
$$

여기서 `Camera Projection Matrix`인 $$P$$는 다음과 같이 정의됩니다.

$$
\boxed{
P=K[R\mid\mathbf{t}]
}
$$

각 행렬을 구체적으로 표현하면 다음과 같습니다.

$$
P=
\underbrace{
\begin{bmatrix}
f_x & s & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
}_{\text{Intrinsic Matrix}}
\underbrace{
\begin{bmatrix}
r_{11} & r_{12} & r_{13} & t_x \\
r_{21} & r_{22} & r_{23} & t_y \\
r_{31} & r_{32} & r_{33} & t_z
\end{bmatrix}
}_{\text{Extrinsic Matrix}}
$$

따라서 실제 이미지상의 픽셀 좌표 $(u,v)^T$와의 관계는 다음과 같이 표현할 수 있습니다.

$$
Z_{cam}
\begin{bmatrix}
u \\
v \\
1
\end{bmatrix}
=
K[R\mid\mathbf{t}]
\begin{bmatrix}
X_w \\
Y_w \\
Z_w \\
1
\end{bmatrix}
$$

여기서 주의해야 할 점은 행렬 연산 이후 `Perspective Division`을 수행할 때 사용하는 깊이가 월드 좌표계상의 $Z_w$가 아닌, 카메라 좌표계에서의 깊이인 $Z_{cam}$이라는 것입니다.

따라서 카메라 앞에 위치한 점($Z_{cam}>0$)의 픽셀 좌표는 다음과 같이 계산할 수 있습니다.

$$
\boxed{
\begin{aligned}
u &= f_x\frac{X_{cam}}{Z_{cam}}
+s\frac{Y_{cam}}{Z_{cam}}+c_x \\
v &= f_y\frac{Y_{cam}}{Z_{cam}}+c_y
\end{aligned}
}
$$

> **즉, `Camera Projection Equation`은 외부 파라미터를 이용하여 3차원 점을 카메라 좌표계로 변환하고, 내부 파라미터와 원근 나눗셈을 이용하여 해당 점에 대응하는 이미지상의 픽셀 좌표를 구하는 수식입니다.**

참고로 지금까지 도출한 `Camera Projection Equation`은 이상적인 `Pinhole Camera Model`을 기반으로 하므로 실제 렌즈에서 발생할 수 있는 `Lens Distortion(렌즈 왜곡)`은 고려하지 않았습니다.

## **마치며**

이번 포스트에서는 `Pinhole Camera Model`의 기하학적 구조를 살펴보고, 이를 기반으로 기본적인 `Central Projection Equation`을 도출했습니다.

이후 `Homogeneous Coordinates`를 이용하여 비선형적인 투영 관계를 동차 좌표 사이의 선형 행렬 연산으로 표현했으며, 실제 이미지상의 픽셀 좌표를 구하기 위해 필요한 내부 파라미터와 서로 다른 3차원 좌표계 사이의 관계를 나타내는 외부 파라미터를 살펴보았습니다.

최종적으로 도출한 `Camera Projection Matrix`는 다음과 같습니다.

$$
P=K[R\mid\mathbf{t}]
$$

처음 도출했던 기본적인 투영식과 비교하면 여러 파라미터가 추가되었지만, 이번 포스트를 통해 각 파라미터가 왜 도입되었으며 투영 과정에서 어떤 역할을 수행하는지 이해할 수 있었기를 바랍니다.

이제 `Pinhole Camera Model`을 기반으로 3차원 공간상의 점을 2차원 이미지상의 픽셀 좌표로 투영하기 위한 기본적인 이론을 살펴보았습니다. 하지만 각 파라미터의 역할을 이해하는 것과 실제 카메라의 파라미터를 어떻게 구하는가는 또 다른 이야기입니다.

나중에 기회가 된다면 `Camera Calibration`을 통해 이러한 파라미터를 추정하는 방법과 이를 구현한 코드도 함께 다루고 싶습니다.

이 포스트가 도움이 되었기를 바랍니다. 감사합니다.

> **실제 카메라에서도 위의 Camera Projection Equation을 사용할 수 있을까?**
> : 지금까지 도출한 `Camera Projection Equation`은 이상적인 `Pinhole Camera Model`을 기반으로 하므로 실제 렌즈에서 발생하는 `Lens Distortion(렌즈 왜곡)`은 고려하지 않았습니다.
> : 실제 카메라의 투영 관계를 보다 정확하게 표현하기 위해서는 `Radial Distortion(방사 왜곡)`, `Tangential Distortion(접선 왜곡)` 등의 추가적인 요소를 고려해야 할 수 있습니다.
> : 하지만 실제 카메라 모델에서도 `Pinhole Camera Model`을 기반으로 이러한 왜곡을 추가로 모델링하는 경우가 많으므로, 이번 포스트에서 도출한 투영식은 실제 카메라의 투영 관계를 이해하기 위한 기본적인 수식이라고 할 수 있습니다.
{: .prompt-info}

## **References**

- Richard Hartley and Andrew Zisserman, *Multiple View Geometry in Computer Vision*, Second Edition, Cambridge University Press, Chapter 6. Camera Models, pp. 153–157.
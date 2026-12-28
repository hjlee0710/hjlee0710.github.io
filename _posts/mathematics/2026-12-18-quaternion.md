---
title: "[Mathematics] Euler Rotation의 한계와 Quaternion"
categories:
- Mathematics
img_path: "/assets/img/posts/mathemetics/2026-12-18-quaternion"
math: true
tags: [linear algebra, rotation, euler angles, quaternion, gimbal lock, computer vision]
---

## **들어가기 전에**

`Computer Vision`과 `Robotics` 분야에서는 객체의 자세를 표현하거나 서로 다른 좌표계 사이의 변환 관계를 표현하기 위해 3차원 회전 변환을 많이 사용합니다.

대표적으로 `Euler Angle(오일러 각)`을 이용한 회전 표현과 `Quaternion(쿼터니언, 사원수)`을 이용한 회전 표현이 있습니다.

`Roll`, `Pitch`, `Yaw`와 같이 세 좌표축에 대한 회전각으로 3차원 회전을 표현하는 `Euler Rotation`은 직관적으로 이해하기 쉽다는 장점이 있습니다.

하지만 특정 회전각에서 `Gimbal Lock(짐벌락)`이라는 문제가 발생할 수 있다는 한계가 있습니다.

이를 피하기 위한 3차원 회전 표현 방법 중 하나로 `Quaternion`이 많이 사용됩니다.

이번 포스트에서는 `Euler Rotation`을 이용하여 3차원 회전을 표현하는 방법과 그 한계점을 살펴보고, 이를 극복하기 위해 `Quaternion`을 어떻게 활용하는지 알아보도록 하겠습니다.

## **Euler Rotation**

`Euler Rotation(오일러 회전)`은 3차원 회전을 순서가 정해진 각 축에 대한 회전의 조합으로 표현하는 방법입니다. 본 포스트에서는 서로 다른 세 축을 사용하는 `Tait-Bryan Angles(테이트-브라이언 각)`에 해당하는 `Roll`, `Pitch`, `Yaw`를 다루겠습니다.

먼저 3차원 회전 행렬을 유도하기 위해 2차원 회전 변환부터 살펴보겠습니다.

### **2차원 회전 변환**

2차원 직교좌표계에서 임의의 점 $(x,y)$를 원점을 기준으로 반시계 방향으로 $\theta$만큼 회전시킨다고 가정하겠습니다.

이때 2차원 회전 행렬 $R_\theta$는 다음과 같습니다.

$$
R_\theta=
\begin{bmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{bmatrix}
$$

따라서 회전 변환을 수행한 점 $(x',y')$는 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
\begin{bmatrix}
x'\\
y'
\end{bmatrix}
&=
R_\theta
\begin{bmatrix}
x\\
y
\end{bmatrix}\\[8pt]
&=
\begin{bmatrix}
x\cos\theta-y\sin\theta\\
x\sin\theta+y\cos\theta
\end{bmatrix}
\end{aligned}
$$

위의 행렬 연산을 각 좌표에 대한 수식으로 풀어 쓰면 다음과 같습니다.

$$
\begin{aligned}
x'&=x\cos\theta-y\sin\theta\\
y'&=x\sin\theta+y\cos\theta
\end{aligned}
$$

### **3차원 회전 변환**

앞서 살펴본 2차원 회전 변환을 확장하여 3차원 직교좌표계의 각 축에 대한 회전 행렬을 유도할 수 있습니다.

본 포스트에서는 `Right-handed Coordinate System(오른손 좌표계)`에서 열벡터의 왼쪽에 회전 행렬을 곱하는 표기법을 사용하겠습니다. 좌표계 자체를 바꾸는 것이 아니라 고정된 좌표계에서 점이나 벡터를 회전시키는 `Active Rotation(능동 회전)`을 기준으로 설명합니다.

> Right-handed Coordinate System이란?
> : `Right-handed Coordinate System(오른손 좌표계)`은 `Right-hand Rule(오른손 법칙)`에 따라 세 좌표축의 방향을 정의하는 3차원 좌표계입니다.
> : ![1]({{ page.img_path }}/1.png){: .shadow .rounded-10 width="300" .normal}
> : 위의 그림과 같이 오른손의 검지, 중지, 엄지손가락이 각각 X축, Y축, Z축의 양의 방향에 대응합니다.
> : 이를 각 좌표축의 단위 벡터 사이의 `Cross Product(외적)`로 표현하면 다음과 같습니다.
> : $$\mathbf{e}_x\times\mathbf{e}_y=\mathbf{e}_z$$
> : 또한 오른손의 엄지손가락을 회전축의 양의 방향으로 향하게 하면 나머지 손가락이 감기는 방향이 양의 회전 방향에 해당합니다.
{: .prompt-info}

#### **Z축에 대한 회전 변환**

Z축을 기준으로 회전 변환을 수행하는 경우 X축과 Y축에 대한 좌표는 변할 수 있지만 Z축에 대한 좌표는 변경되지 않습니다.

따라서 앞서 유도한 2차원 회전 변환 수식에 $z'=z$를 추가하면 다음과 같습니다.

$$
\begin{aligned}
x'&=x\cos\theta-y\sin\theta\\
y'&=x\sin\theta+y\cos\theta\\
z'&=z
\end{aligned}
$$

이를 행렬로 표현하면 다음과 같습니다.

$$
\begin{bmatrix}
x'\\
y'\\
z'
\end{bmatrix}
=
\begin{bmatrix}
\cos\theta&-\sin\theta&0\\
\sin\theta&\cos\theta&0\\
0&0&1
\end{bmatrix}
\begin{bmatrix}
x\\
y\\
z
\end{bmatrix}
$$

따라서 Z축에 대한 회전 행렬 $R_z(\theta)$는 다음과 같습니다.

$$
R_z(\theta)=
\begin{bmatrix}
\cos\theta&-\sin\theta&0\\
\sin\theta&\cos\theta&0\\
0&0&1
\end{bmatrix}
$$

#### **Y축에 대한 회전 변환**

마찬가지로 Y축을 기준으로 회전 변환을 수행하는 경우 Y축에 대한 좌표는 변경되지 않습니다.

$$
\begin{aligned}
x'&=x\cos\theta+z\sin\theta\\
y'&=y\\
z'&=-x\sin\theta+z\cos\theta
\end{aligned}
$$

따라서 Y축에 대한 회전 행렬 $R_y(\theta)$는 다음과 같습니다.

$$
R_y(\theta)=
\begin{bmatrix}
\cos\theta&0&\sin\theta\\
0&1&0\\
-\sin\theta&0&\cos\theta
\end{bmatrix}
$$

#### **X축에 대한 회전 변환**

마지막으로 X축을 기준으로 회전 변환을 수행하는 경우 X축에 대한 좌표는 변경되지 않습니다.

$$
\begin{aligned}
x'&=x\\
y'&=y\cos\theta-z\sin\theta\\
z'&=y\sin\theta+z\cos\theta
\end{aligned}
$$

따라서 X축에 대한 회전 행렬 $R_x(\theta)$는 다음과 같습니다.

$$
R_x(\theta)=
\begin{bmatrix}
1&0&0\\
0&\cos\theta&-\sin\theta\\
0&\sin\theta&\cos\theta
\end{bmatrix}
$$

### **Roll, Pitch, Yaw**

앞서 직교좌표계를 구성하는 각각의 축에 대한 회전 행렬을 유도하였습니다.

이러한 회전 행렬을 활용하여 3차원 객체의 자세를 표현하기 위해서는 각 회전축에 대한 회전각을 정의해야 합니다.

항공기나 선박 등의 움직임을 표현할 때 많이 사용되는 `Roll(롤)`, `Pitch(피치)`, `Yaw(요)`라는 개념이 있습니다.

![2]({{ page.img_path }}/2.png){: .shadow .rounded-10 width="300"}

본 포스트에서는 위의 그림에서와 같이 X축, Y축, Z축을 각각 Roll, Pitch, Yaw의 회전축으로 사용하겠습니다. 강체의 기준 자세에서 진행 방향을 X축, 위쪽 방향을 Z축으로 정의합니다. Y축은 오른손 좌표계의 조건을 만족하도록 정의합니다.

| 회전각 | 회전축 | 기호 |
|---|---|---|
| Roll | X축 | $\alpha$ |
| Pitch | Y축 | $\beta$ |
| Yaw | Z축 | $\gamma$ |

각 회전각을 앞서 유도한 회전 행렬에 적용하면 $R_x(\alpha)$, $R_y(\beta)$, $R_z(\gamma)$로 표현할 수 있습니다.

하지만 여기서 주의해야 할 점이 있습니다.

> **3차원 회전에서는 회전 변환을 수행하는 순서에 따라 결과가 달라질 수 있기 때문에 회전 순서 또한 정의해야 합니다.**

본 포스트에서는 고정된 직교좌표계의 Z축, Y축, X축을 기준으로 `Yaw`, `Pitch`, `Roll` 순서로 회전 변환을 수행한다고 가정하겠습니다. 이는 고정된 축에 대한 `Extrinsic Rotation(외재적 회전)`에 해당합니다.

따라서 최종적인 회전 행렬 $R$은 다음과 같습니다.

$$
R=R_x(\alpha)R_y(\beta)R_z(\gamma)
$$

열벡터를 사용하는 경우 벡터에 가장 가까운 오른쪽 회전 행렬부터 적용되므로, 위의 행렬은 Z축, Y축, X축 순서의 고정축 회전을 나타냅니다.

이를 이용하면 3차원 공간상의 임의의 점 $(x,y,z)$에 대한 회전 변환을 다음과 같이 표현할 수 있습니다.

$$
\begin{bmatrix}
x'\\
y'\\
z'
\end{bmatrix}
=
R_x(\alpha)R_y(\beta)R_z(\gamma)
\begin{bmatrix}
x\\
y\\
z
\end{bmatrix}
$$

앞서 유도한 각 회전축에 대한 회전 행렬을 대입하면 다음과 같습니다.

$$
\begin{aligned}
R
&=R_x(\alpha)R_y(\beta)R_z(\gamma)\\[8pt]
&=
\begin{bmatrix}
1&0&0\\
0&\cos\alpha&-\sin\alpha\\
0&\sin\alpha&\cos\alpha
\end{bmatrix}
\begin{bmatrix}
\cos\beta&0&\sin\beta\\
0&1&0\\
-\sin\beta&0&\cos\beta
\end{bmatrix}
\begin{bmatrix}
\cos\gamma&-\sin\gamma&0\\
\sin\gamma&\cos\gamma&0\\
0&0&1
\end{bmatrix}
\end{aligned}
$$

위의 행렬 곱셈을 수행하면 다음과 같은 3차원 회전 행렬을 얻을 수 있습니다.

$$
R=
\begin{bmatrix}
\cos\beta\cos\gamma
&
-\cos\beta\sin\gamma
&
\sin\beta
\\
\sin\alpha\sin\beta\cos\gamma+\cos\alpha\sin\gamma
&
-\sin\alpha\sin\beta\sin\gamma+\cos\alpha\cos\gamma
&
-\sin\alpha\cos\beta
\\
-\cos\alpha\sin\beta\cos\gamma+\sin\alpha\sin\gamma
&
\cos\alpha\sin\beta\sin\gamma+\sin\alpha\cos\gamma
&
\cos\alpha\cos\beta
\end{bmatrix}
$$

이처럼 각 회전축에 대한 회전각을 이용하여 하나의 3차원 회전 행렬을 구성할 수 있습니다.

> 회전 순서에 관하여
> : 3차원 회전 행렬의 곱셈은 일반적으로 교환법칙이 성립하지 않습니다.
> : 예를 들어 X축과 Z축에 대해 각각 90도 회전하는 회전 행렬을 구하면 다음과 같습니다.
> : $$R_x(90^\circ)=\begin{bmatrix}1&0&0\\0&0&-1\\0&1&0\end{bmatrix},\qquad R_z(90^\circ)=\begin{bmatrix}0&-1&0\\1&0&0\\0&0&1\end{bmatrix}$$
> : 두 회전 행렬의 곱셈 순서를 다르게 하여 계산하면 다음과 같습니다.
> : $$\begin{aligned}R_xR_z&=\begin{bmatrix}0&-1&0\\0&0&-1\\1&0&0\end{bmatrix}\\[8pt]R_zR_x&=\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix}\end{aligned}$$
> : 위의 계산 결과에서 확인할 수 있듯이 다음과 같은 관계가 성립합니다.
> : $$R_xR_z\neq R_zR_x$$
> : 따라서 동일한 `Roll`, `Pitch`, `Yaw` 값을 사용하더라도 회전 순서에 따라 서로 다른 회전 변환을 나타낼 수 있습니다.
{: .prompt-warning}

## **Euler Rotation의 한계**

`Euler Rotation`은 각각의 회전축에 대한 회전각을 사용하므로 3차원 객체의 자세를 직관적으로 표현할 수 있습니다.

하지만 특정 회전각에서 `Gimbal Lock(짐벌락)`이라는 문제가 발생한다는 한계가 있습니다.

### **Gimbal Lock**

`Gimbal`은 하나의 축을 기준으로 회전할 수 있도록 구성된 회전 지지 장치입니다.

회전축이 서로 다른 3개의 `Gimbal`을 사용하면 3차원 공간에서 자세를 조절할 수 있는 구조를 구성할 수 있습니다.

![3]({{ page.img_path }}/3.png){: .shadow .rounded-10}

위의 그림에서 가장 외부에 존재하는 파란색 프레임은 X축을 기준으로 회전하는 `X Gimbal`, 중간에 존재하는 빨간색 프레임은 Y축을 기준으로 회전하는 `Y Gimbal`, 가장 내부에 존재하는 초록색 프레임은 Z축을 기준으로 회전하는 `Z Gimbal`입니다.

각각의 `Gimbal`은 서로 연결되어 있기 때문에 외부 프레임의 회전에 따라 내부 프레임의 회전축도 함께 움직입니다.

따라서 `X Gimbal`을 회전시키면 내부에 존재하는 `Y Gimbal`과 `Z Gimbal`도 함께 회전하며, `Y Gimbal`을 회전시키면 내부에 존재하는 `Z Gimbal`도 함께 회전합니다.

초기 상태에서는 3개의 회전축이 서로 수직을 이루고 있습니다.

하지만 Y축을 기준으로 `Y Gimbal`을 90도 회전시키면 `X Gimbal`과 `Z Gimbal`의 회전축이 일치하게 됩니다.

이러한 상태에서는 두 회전축을 중심으로 하는 회전이 서로 독립적이지 않기 때문에 순간적으로 독립적인 회전 자유도(`Degree of Freedom`, DoF)가 하나 줄어듭니다.

> **이처럼 두 회전축이 일치하여 독립적인 회전 자유도를 잃는 현상을 Gimbal Lock이라고 합니다.**

### **Gimbal Lock의 수학적 표현**

위의 짐벌 구조처럼 물체와 함께 움직이는 좌표축을 기준으로 하는 회전을 `Intrinsic Rotation(내재적 회전)`이라고 합니다.

위의 짐벌 구조에서 외부 프레임부터 X축 → Y축 → Z축 순서로 내재적 회전을 수행하면, 앞서 유도한 고정축 Z축 → Y축 → X축 순서의 외재적 회전과 동일한 회전 행렬을 얻을 수 있습니다. 따라서 앞서 유도한 회전 행렬을 이용하여 `Gimbal Lock`이 발생하는 원리를 수학적으로 살펴보겠습니다.

$$
R=R_x(\alpha)R_y(\beta)R_z(\gamma)
$$

이때 `Pitch`에 해당하는 $\beta$가 90도라고 가정하겠습니다.

$$
\cos\beta=0,\qquad\sin\beta=1
$$

이를 회전 행렬에 대입하여 정리하면 다음과 같습니다.

$$
R=
\begin{bmatrix}
0&0&1\\
\sin(\alpha+\gamma)&\cos(\alpha+\gamma)&0\\
-\cos(\alpha+\gamma)&\sin(\alpha+\gamma)&0
\end{bmatrix}
$$

위의 회전 행렬에서 주목해야 할 점은 `Roll`에 해당하는 $\alpha$와 `Yaw`에 해당하는 $\gamma$가 각각 독립적으로 나타나지 않는다는 것입니다. 회전 행렬은 두 각의 합인 $\alpha+\gamma$에 의해서만 결정됩니다.

예를 들어 다음과 같은 두 회전각의 조합을 생각해보겠습니다.

| | Roll | Pitch | Yaw |
|---|---:|---:|---:|
| Case 1 | 10° | 90° | 20° |
| Case 2 | 0° | 90° | 30° |

두 경우 모두 $\alpha+\gamma=30^\circ$이므로 동일한 회전 행렬을 갖습니다.

> **즉, `Roll`과 `Yaw`에 해당하는 회전각을 독립적으로 구분할 수 없게 됩니다.**

이 회전 순서에서는 $\beta=-90^\circ$인 경우에도 회전 행렬이 두 각의 차이인 $\alpha-\gamma$에 의해서만 결정되므로 두 각을 독립적으로 구분할 수 없습니다.

> Gimbal Lock이 발생하면 3차원 회전 자체가 불가능해지는 것인가요?
> : 물리적인 `Gimbal` 장치에서는 독립적인 회전축을 잃어 특정 방향으로의 순간적인 회전이 제한될 수 있습니다.
> : 하지만 수학적인 `Euler Angle` 표현에서의 `Gimbal Lock`은 강체 자체의 회전 자유도가 사라지는 것이 아니라 회전각을 표현하는 과정에서 특이점(`Singularity`)이 발생하는 것을 의미합니다.
{: .prompt-info}

이러한 `Euler Angle` 표현의 특이점을 피하기 위한 방법 중 하나로 `Quaternion`을 사용할 수 있습니다. `Quaternion`은 세 축에 대한 회전각의 조합 대신 임의의 단위 회전축과 그 축에 대한 회전각을 이용하여 하나의 3차원 회전을 표현할 수 있습니다.

## **Quaternion**

`Quaternion(쿼터니언, 사원수)`은 `Complex Number(복소수)`의 개념을 네 개의 실수 성분으로 확장한 수 체계입니다.

일반적인 복소수가 하나의 실수 성분과 하나의 허수 단위에 대응하는 성분으로 구성된다면, `Quaternion`은 하나의 실수 성분과 세 허수 단위에 대응하는 성분으로 구성됩니다.

$$
q=a+bi+cj+dk
$$

여기서 $a$, $b$, $c$, $d$는 실수이며, $i$, $j$, $k$는 다음의 연산 규칙을 따르는 허수 단위입니다.

$$
i^2=j^2=k^2=ijk=-1
$$

$$
\begin{aligned}
ij&=k,&ji&=-k\\
jk&=i,&kj&=-i\\
ki&=j,&ik&=-j
\end{aligned}
$$

위의 연산 규칙에서 확인할 수 있듯이 `Quaternion`의 곱셈은 일반적으로 교환법칙이 성립하지 않습니다.

### **Scalar와 Vector로 표현하는 Quaternion**

`Quaternion`을 3차원 회전 변환에 활용하기 위해 실수 성분과 세 허수 단위의 계수를 각각 `Scalar(스칼라)`와 `Vector(벡터)`로 표현할 수 있습니다.

$$
q=(q_w,\mathbf{q}_v)
$$

여기서 각각의 성분은 다음과 같습니다.

$$
q_w=a,\qquad
\mathbf{q}_v=
\begin{bmatrix}
b\\
c\\
d
\end{bmatrix}
$$

즉, `Quaternion`은 하나의 `Scalar`와 3개의 성분을 갖는 `Vector`로 구성된 순서쌍으로 표현할 수 있습니다.

### **Unit Quaternion**

3차원 회전 변환을 표현할 때는 일반적으로 `크기(Norm)`가 1인 `Unit Quaternion(단위 쿼터니언)`을 사용합니다.

`Quaternion` $q$의 `Norm`은 다음과 같습니다.

$$
\lVert q\rVert=\sqrt{a^2+b^2+c^2+d^2}
$$

따라서 0이 아닌 `Quaternion` $q$를 다음과 같이 정규화하여 `Unit Quaternion` $\hat{q}$를 구할 수 있습니다.

$$
\hat{q}
=
\frac{q}{\lVert q\rVert}
=
\frac{q}{\sqrt{a^2+b^2+c^2+d^2}}
$$

이렇게 생성한 `Unit Quaternion`은 다음의 조건을 만족합니다.

$$
\lVert\hat{q}\rVert=1
$$

### **Quaternion을 이용한 3차원 회전 표현**

앞서 `Quaternion`을 하나의 `Scalar`와 세 개의 성분을 갖는 `Vector`로 표현할 수 있다는 것을 살펴보았습니다.

$$
\hat{q}=(\hat{q}_w,\hat{\mathbf{q}}_v)
$$

이때 `Unit Quaternion`은 크기가 1이므로 다음과 같은 관계가 성립합니다.

$$
\hat{q}_w^2+\lVert\hat{\mathbf{q}}_v\rVert^2=1
$$

위의 관계는 우리가 일반적으로 알고 있는 삼각함수의 항등식과 같은 형태를 갖습니다.

$$
\cos^2\phi+\sin^2\phi=1
$$

따라서 $0\leq\phi\leq\pi$인 보조 각도 $\phi$를 이용하여 `Scalar` 성분을 $\cos\phi$로, `Vector` 성분의 크기를 $\sin\phi$로 표현할 수 있습니다. 벡터 성분이 0이 아니라면 그 방향을 나타내는 단위 벡터를 $\hat{\mathbf{v}}$라고 하겠습니다.

$$
\hat{q}=
\left(
\cos\phi,
\hat{\mathbf{v}}\sin\phi
\right)
$$

벡터 성분이 영벡터인 경우에는 $\hat{q}=(\pm1,\mathbf{0})$이므로 단위 벡터 $\hat{\mathbf{v}}$의 방향을 임의로 선택할 수 있습니다.

이러한 표현 방식을 활용하면 `Unit Quaternion`을 회전축과 회전각을 이용하여 표현할 수 있습니다. 단, 여기서의 $\phi$는 아직 실제 3차원 회전각 $\theta$와 동일하다고 정의하지 않았습니다.

![4]({{ page.img_path }}/4.png){: .shadow .rounded-10 width="300"}
*임의의 회전축에 대한 3차원 회전 변환*

위의 그림과 같이 임의의 단위 회전축 $\hat{\mathbf{v}}$를 기준으로 벡터 $\mathbf{p}$를 $\theta$만큼 회전시키는 상황을 가정하겠습니다.

오른손 법칙에 따른 회전을 표현하는 `Unit Quaternion`은 실제 회전각 $\theta$의 절반인 $\phi=\theta/2$를 사용하여 다음과 같이 표현할 수 있습니다.

$$
\boxed{
\hat{q}=
\left(
\cos\frac{\theta}{2},
\hat{\mathbf{v}}\sin\frac{\theta}{2}
\right)
}
$$

여기서 각 변수의 의미는 다음과 같습니다.

- $\hat{\mathbf{v}}$: 회전축을 나타내는 단위 벡터
- $\theta$: 해당 회전축을 기준으로 하는 실제 회전각

> 왜 $\phi=\theta/2$로 표현할까요?
> : 실제 회전각의 절반을 사용하는 이유는 [**"Quaternion의 Sandwich Product와 3차원 회전 변환"**](../quaternion-sandwich-product/) 포스트에서 구체적으로 설명하겠습니다.
{: .prompt-info}

### **Quaternion을 이용한 실제 회전 변환**

앞서 `Euler Rotation`에서는 3차원 벡터 $\mathbf{p}$의 회전 변환을 회전 행렬 $R$을 이용하여 다음과 같이 수행하였습니다.

$$
\mathbf{p}'=R\mathbf{p}
$$

그렇다면 `Quaternion`을 이용하여 실제로 벡터를 회전시키려면 어떻게 해야 할까요?

먼저 3차원 벡터 $\mathbf{p}$를 실수부가 0인 `Pure Quaternion(순허수 쿼터니언)`으로 표현합니다.

$$
p=(0,\mathbf{p})
$$

앞서 정의한 `Unit Quaternion` $\hat{q}$와 그 역원 $\hat{q}^{-1}$을 각각 양쪽에 곱하여 회전 변환을 수행할 수 있습니다.

$$
\boxed{
p'=\hat{q}\,p\,\hat{q}^{-1}
}
$$

여기서 $p'=(0,\mathbf{p}')$는 3차원 벡터 $\mathbf{p}$에 대응하는 순허수 쿼터니언 $p$를 `Unit Quaternion` $\hat{q}$로 회전시킨 결과입니다.

$\hat{q}^{-1}$은 곱셈에 대한 역원이며, $\hat{q}$가 단위 쿼터니언이므로 벡터 성분의 부호를 반대로 바꾸어 $\hat{q}^{-1}=(\hat{q}_w,-\hat{\mathbf{q}}_v)$로 구할 수 있습니다.

이처럼 `Pure Quaternion`의 양쪽에 `Quaternion`과 그 역원을 곱하는 회전 연산을 `Sandwich Product`라고 합니다. 연산 결과도 실수부가 0인 `Pure Quaternion`이므로 벡터 성분 $\mathbf{p}'$를 취하면 회전된 3차원 벡터를 구할 수 있습니다.

> Sandwich Product를 사용하는 이유
> : 왜 `Quaternion`을 한 번 곱하는 것이 아니라 그 역원을 반대쪽에 곱하는지, 그리고 이러한 연산이 어떻게 3차원 회전을 구현하는지는 [**"Quaternion의 Sandwich Product와 3차원 회전 변환"**](../quaternion-sandwich-product/) 포스트에서 자세히 살펴보겠습니다.
{: .prompt-info}

### **Quaternion을 이용한 회전각 추출**

앞서 회전축과 회전각을 이용하여 `Unit Quaternion`을 표현하는 방법에 대해 살펴보았습니다.

그렇다면 반대로 `Unit Quaternion`이 주어졌을 때 해당 `Quaternion`이 나타내는 회전각을 어떻게 구할 수 있을까요?

먼저 앞서 살펴본 `Unit Quaternion`의 표현식을 `Scalar`와 `Vector` 성분으로 나누면 다음과 같습니다.

$$
\begin{aligned}
\hat{q}_w&=\cos\frac{\theta}{2}\\[6pt]
\hat{\mathbf{q}}_v
&=\hat{\mathbf{v}}\sin\frac{\theta}{2}
\end{aligned}
$$

회전각 $\theta$의 범위를 $0\leq\theta\leq2\pi$로 설정하겠습니다. 여기서 구하는 회전각은 주어진 `Unit Quaternion`에 대응하는 회전각이며, 실제로 회전한 횟수나 누적 회전량을 의미하지는 않습니다.

이때 $\lVert\hat{\mathbf{v}}\rVert=1$이고 $0\leq\theta/2\leq\pi$이므로 다음과 같은 관계가 성립합니다.

$$
\begin{aligned}
\lVert\hat{\mathbf{q}}_v\rVert
&=
\lVert\hat{\mathbf{v}}\rVert
\sin\frac{\theta}{2}\\[8pt]
&=
\sin\frac{\theta}{2}
\end{aligned}
$$

따라서 `Unit Quaternion`의 `Scalar` 성분과 `Vector` 성분의 크기를 이용하여 각각 $\cos(\theta/2)$와 $\sin(\theta/2)$를 구할 수 있습니다.

이를 `atan2`에 입력하면 다음과 같이 회전각의 절반을 구할 수 있습니다.

$$
\frac{\theta}{2}
=
\operatorname{atan2}
\left(
\lVert\hat{\mathbf{q}}_v\rVert,
\hat{q}_w
\right)
$$

따라서 회전각을 추출하는 공식은 다음과 같습니다.

$$
\theta=
2\operatorname{atan2}
\left(
\lVert\hat{\mathbf{q}}_v\rVert,
\hat{q}_w
\right)
$$

하지만 동일한 회전 변환도 회전축의 방향과 회전각을 다르게 표현할 수 있습니다. 따라서 두 자세 사이의 회전 오차를 계산할 때는 상대 회전 변환에 대응하는 최소 회전각을 구하는 것이 중요합니다.

예를 들어 오른손 법칙에 따라 Z축의 양의 방향을 회전축으로 하여 $270^\circ$만큼 회전하는 경우와 그 반대 방향을 회전축으로 하여 $90^\circ$만큼 회전하는 경우는 동일한 회전 변환을 나타냅니다.

따라서 위의 경우 최소 회전각은 $270^\circ$가 아닌 $90^\circ$입니다.

그렇다면 `Quaternion`을 이용하여 최소 회전각을 어떻게 구할 수 있을까요?

이를 알아보기 위해 하나 더 짚고 넘어가야 하는 `Quaternion`의 성질이 있습니다. 바로 $\hat{q}$와 $-\hat{q}$가 동일한 3차원 회전 변환을 나타낸다는 점입니다.

앞서 살펴본 `Sandwich Product`를 이용한 회전 변환 공식은 다음과 같습니다.

$$
p'=\hat{q}p\hat{q}^{-1}
$$

이때 모든 성분의 부호를 반대로 바꾼 $-\hat{q}$를 이용하여 회전 변환을 수행해 보겠습니다. $(-\hat{q})^{-1}=-\hat{q}^{-1}$이므로 다음과 같은 결과를 얻을 수 있습니다.

$$
\begin{aligned}
p'
&=(-\hat{q})p(-\hat{q})^{-1}\\[8pt]
&=(-\hat{q})p(-\hat{q}^{-1})\\[8pt]
&=\hat{q}p\hat{q}^{-1}
\end{aligned}
$$

위의 연산 결과에서 확인할 수 있듯이 $\hat{q}$와 $-\hat{q}$는 동일한 3차원 회전 변환을 나타냅니다.

> **이처럼 하나의 3차원 회전 변환에 두 개의 `Unit Quaternion`이 대응하는 특성을 `Double Cover(이중 덮개)`라고 합니다.**

이제 이러한 특성을 활용하여 최소 회전각을 구하는 방법을 살펴보겠습니다.

앞서 살펴본 `Unit Quaternion`의 실수부는 다음과 같습니다.

$$
\hat{q}_w=\cos\frac{\theta}{2}
$$

따라서 실수부의 부호에 따라 회전각의 범위를 다음과 같이 구분할 수 있습니다.

| 실수부의 부호 | 반각의 범위 | 회전각의 범위 |
|---|---|---|
| $\hat{q}_w>0$ | $0\leq\theta/2<\pi/2$ | $0\leq\theta<\pi$ |
| $\hat{q}_w=0$ | $\theta/2=\pi/2$ | $\theta=\pi$ |
| $\hat{q}_w<0$ | $\pi/2<\theta/2\leq\pi$ | $\pi<\theta\leq2\pi$ |

즉, 앞서 설정한 회전각의 범위에서는 실수부가 음수인 경우 회전각이 $180^\circ$를 초과합니다.

이때 $\hat{q}$ 대신 모든 성분의 부호를 반대로 바꾼 $-\hat{q}$를 사용해 보겠습니다. 삼각함수의 관계 $\cos(\pi-\theta/2)=-\cos(\theta/2)$ 및 $\sin(\pi-\theta/2)=\sin(\theta/2)$를 이용하면 다음과 같이 정리할 수 있습니다.

$$
\begin{aligned}
-\hat{q}
&=
\left(
-\cos\frac{\theta}{2},
-\hat{\mathbf{v}}\sin\frac{\theta}{2}
\right)\\[8pt]
&=
\left(
\cos\frac{2\pi-\theta}{2},
(-\hat{\mathbf{v}})\sin\frac{2\pi-\theta}{2}
\right)
\end{aligned}
$$

위의 수식에서 확인할 수 있듯이 $-\hat{q}$는 기존 회전축의 반대 방향인 $-\hat{\mathbf{v}}$를 기준으로 $2\pi-\theta$만큼 회전하는 것을 의미합니다.

따라서 기존 회전각이 $\pi<\theta\leq2\pi$의 범위에 존재한다면, 모든 성분의 부호를 반대로 바꾸어 동일한 회전 변환을 $0\leq2\pi-\theta<\pi$의 회전각으로 표현할 수 있습니다. 단, 항등 회전($\theta=0$ 또는 $\theta=2\pi$)에서는 회전축의 방향을 임의로 선택할 수 있습니다.

> **즉, 실수부가 음수인 경우에는 `Quaternion`의 모든 성분의 부호를 반대로 바꿈으로써 동일한 회전 변환을 더 작은 회전각으로 표현할 수 있습니다.**

따라서 하나의 회전 변환을 나타내는 두 개의 `Unit Quaternion` 중 실수부가 음수가 아닌 것을 선택하면 최소 회전각을 구할 수 있습니다. 즉, 최소 회전각 $\theta_{\min}$은 $\min(\theta,2\pi-\theta)$에 해당합니다.

또한 `Quaternion`의 모든 성분의 부호를 반대로 바꾸더라도 `Vector` 성분의 크기는 변하지 않습니다.

$$
\lVert-\hat{\mathbf{q}}_v\rVert
=
\lVert\hat{\mathbf{q}}_v\rVert
$$

실수부가 음수인 경우 부호를 반대로 바꾸고, 음수가 아닌 경우에는 그대로 사용하므로 실수부에 절댓값을 적용한 것과 같습니다. 따라서 최소 회전각의 절반에 대한 삼각함수의 값은 다음과 같습니다.

$$
\begin{aligned}
\cos\frac{\theta_{\min}}{2}&=|\hat{q}_w|\\[8pt]
\sin\frac{\theta_{\min}}{2}&=\lVert\hat{\mathbf{q}}_v\rVert
\end{aligned}
$$

앞서 살펴본 회전각 추출 공식과 마찬가지로 `atan2`를 이용하면 최종적으로 다음과 같은 최소 회전각을 구할 수 있습니다.

$$
\boxed{
\theta_{\min}=
2\operatorname{atan2}
\left(
\lVert\hat{\mathbf{q}}_v\rVert,
|\hat{q}_w|
\right)
}
$$

위의 수식을 이용하면 회전하지 않은 상태(`Identity Rotation`, 항등 회전)를 기준으로 `Unit Quaternion`이 나타내는 최소 회전각을 $0\leq\theta_{\min}\leq\pi$의 범위에서 계산할 수 있습니다.

> atan2란?
> : 일반적인 `arctan(Arctangent, 역탄젠트 함수)`은 탄젠트 값을 입력받아 각도를 구하는 함수입니다. 예를 들어 $x\neq0$인 경우 $\tan\theta=y/x$라는 관계를 이용할 수 있습니다.
> : 하지만 $y/x$의 값만으로는 $x$와 $y$ 각각의 부호를 알 수 없으므로 해당 점이 어느 사분면에 위치하는지 구분할 수 없다는 한계가 있습니다.
> : ![7]({{ page.img_path }}/7.png){: .shadow .rounded-10}
> : 예를 들어 위의 그림과 같이 제2사분면에 위치한 점 $(-1,1)$에 대해 양의 X축을 기준으로 각도를 구하고자 한다면, 실제로 구하고 싶은 각도는 $135^\circ$입니다. 하지만 `arctan`을 이용하면 다음과 같은 결과를 얻습니다.
> : $$\arctan\left(\frac{1}{-1}\right)=-45^\circ$$
> : 이러한 한계를 보완하기 위해 `atan2`를 사용할 수 있습니다. `atan2`는 $y/x$의 비율을 입력받는 것이 아니라 $y$와 $x$를 각각 입력받아 두 값의 부호를 고려하므로 올바른 사분면에 해당하는 각도를 구할 수 있습니다.
> : $$\operatorname{atan2}(1,-1)=135^\circ$$
> : 또한 $x=0$이고 $y\neq0$인 경우에도 각도를 구할 수 있습니다.
> : 수학적으로 원점 $(0,0)$의 방향각은 정의되지 않습니다. 일반적인 주값의 범위는 `arctan`의 경우 $(-\pi/2,\pi/2)$, `atan2`의 경우 $(-\pi,\pi)$입니다. 구현에 따라 경계값의 처리는 달라질 수 있습니다. 그림에서는 각도를 도(°) 단위로 표현하였지만, 일반적인 프로그래밍 환경에서는 라디안(Radian) 단위로 각도를 반환합니다.
{: .prompt-info}

## **Quaternion의 장단점**

### **Gimbal Lock 문제를 피할 수 있는 이유**

`Euler Rotation`에서는 3차원 회전을 세 개의 회전각으로 표현하기 때문에 특정 회전각에서 회전축이 중첩되는 문제가 발생할 수 있습니다.

반면 `Unit Quaternion`은 하나의 실수 성분과 3차원 벡터 성분으로 모든 3차원 회전을 표현할 수 있습니다. 세 축에 대한 회전각을 순차적으로 사용하는 표현이 아니므로, 중간 회전각에 의해 두 회전축이 중첩되는 `Gimbal Lock`과 같은 특이점이 발생하지 않습니다.

또한 $3\times3$ 크기의 `Rotation Matrix(회전 행렬)`는 9개의 성분으로 구성되지만, `Unit Quaternion`은 4개의 성분으로 3차원 회전을 표현할 수 있습니다. 두 표현 모두 실제 회전의 자유도는 3입니다.

### **Quaternion의 한계**

물론 `Quaternion`에도 단점이 존재합니다.

- `Euler Angle`에 비해 회전 방향을 직관적으로 해석하기 어렵습니다.
- `Unit Quaternion`으로 회전을 표현하려면 크기가 1이라는 제약을 유지해야 합니다. 예를 들어 딥러닝 모델이 출력한 쿼터니언이 0이 아니면서 크기가 1이 아니라면 단위 쿼터니언으로 정규화할 수 있습니다. 연속적인 수치 연산 과정에서도 크기가 1에서 벗어나면 다시 정규화해야 할 수 있습니다.
- 앞서 살펴본 `Double Cover`의 특성에 의해 $\hat{q}$와 $-\hat{q}$는 성분의 부호가 서로 다르지만 동일한 3차원 회전 변환을 나타냅니다. 따라서 두 `Quaternion` 사이의 성분 차이를 이용하여 회전 오차를 계산(Euclidean Distance)하면, 실제로는 동일한 회전 변환임에도 오차가 발생할 수 있으므로 주의해야 합니다.

또한 `Quaternion`을 이용하여 회전을 표현하더라도 다시 `Euler Angle`로 변환하였을 때 특이점에 해당하는 자세라면 회전각들을 유일하게 결정할 수 없습니다. 이는 `Quaternion`의 특이점이 아니라 `Euler Angle` 표현의 한계입니다.

> Quaternion의 자유도는 4개인가요?
> : `Quaternion`은 4개의 실수 성분으로 구성되어 있지만, 3차원 회전을 표현하는 `Unit Quaternion`은 다음의 제약 조건을 만족해야 합니다.
> : $$\hat{q}_w^2+\lVert\hat{\mathbf{q}}_v\rVert^2=1$$
> : 따라서 독립적인 자유도는 $4-1=3$이며, 3차원 회전의 자유도와 동일합니다. 이는 성분의 개수와 자유도가 서로 다른 개념이라는 것을 보여줍니다.
{: .prompt-info}

## **마치며**

이번 포스트에서는 `Euler Rotation`을 이용하여 3차원 회전 변환을 표현하는 방법과 `Gimbal Lock`이 발생하는 원리에 대해 살펴보았습니다.

또한 이러한 한계를 피하기 위해 사용되는 `Quaternion`의 기본 개념과 `Unit Quaternion`을 이용한 회전 표현 및 최소 회전각을 계산하는 방법에 대해 알아보았습니다.

딥러닝 모델을 이용하여 3차원 회전 변환을 예측하는 경우에도 `Quaternion`을 활용하는 것이 유리한 부분이 있는 것 같습니다. `Euler Angle`에서 발생하는 `Gimbal Lock` 문제를 피할 수 있을 뿐만 아니라, `Rotation Matrix`를 구성하는 9개의 성분을 직접 예측하는 대신 4개의 성분만으로 3차원 회전 변환을 표현할 수 있기 때문입니다.

물론 앞서 살펴본 `Double Cover`의 특성이나 `Unit Quaternion`으로 정규화하는 과정 등을 고려해야 합니다.

이 포스트가 도움이 되기를 바라며, 마무리하도록 하겠습니다. 감사합니다.

## **References**

- John Vince, [**"Rotation Transforms for Computer Graphics"**](https://doi.org/10.1007/978-0-85729-154-7), Springer, 2011.
  - Rotation Transforms in the Plane, pp. 85–101.
  - Rotation Transforms in Space, pp. 115–142.

- John Vince, [**"Quaternions for Computer Graphics"**](https://doi.org/10.1007/978-0-85729-760-0), Springer, 2011.
  - Quaternion Algebra, pp. 47–71.
  - Quaternions in Space, pp. 89–129.

- Joan Solà, [**"Quaternion kinematics for the error-state Kalman filter"**](https://arxiv.org/abs/1711.02508), arXiv:1711.02508, 2017.
  - Sections 1.1–1.2. Definition of quaternion and main quaternion properties
  - Section 2.4. The rotation group and the quaternion (특히 Sections 2.4.3–2.4.6 및 Table 1)

- Xudong Lv et al., [**"LCCNet: LiDAR and Camera Self-Calibration Using Cost Volume Network"**](https://openaccess.thecvf.com/content/CVPR2021W/WAD/papers/Lv_LCCNet_LiDAR_and_Camera_Self-Calibration_Using_Cost_Volume_Network_CVPRW_2021_paper.pdf), CVPR Workshops, 2021.
  - Section 3.3.1. Regression Loss, Equation (5)

- Luca Carlone, [**"16.485: Visual Navigation for Autonomous Vehicles (VNAV), Lecture 2–3"**](https://ocw.mit.edu/courses/16-485-visual-navigation-for-autonomous-vehicles-vnav-fall-2020/3d420ad5fb33e6cd304834b3ede12f6f_MIT16_485F20_lec02and03.pdf), MIT OpenCourseWare, Fall 2020.
  - Roll-Pitch-Yaw의 특이점, p. 8. (본문과 회전 순서는 다르지만 중간 회전각에서 발생하는 특이점의 원리를 참고하였습니다.)

- Python 공식 문서, [**"math — Mathematical functions: Trigonometric functions"**](https://docs.python.org/3/library/math.html#math.atan2).
  - `math.atan`, `math.atan2`
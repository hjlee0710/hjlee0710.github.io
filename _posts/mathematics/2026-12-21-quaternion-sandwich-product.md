---
title: "[Mathematics] Quaternion의 Sandwich Product와 3차원 회전 변환"
categories:
- Mathematics
img_path: "/assets/img/posts/mathemetics/2026-12-21-quaternion-sandwich-product"
math: true
tags: [linear algebra, rotation, quaternion, sandwich product, computer vision]
---

## **들어가기 전에**

앞선 [**"Euler Rotation의 한계와 Quaternion"**](../quaternion/#quaternion) 포스트에서는 `Euler Angle`을 이용한 3차원 회전 표현의 한계와 `Unit Quaternion`의 기본 개념에 대해 살펴보았습니다.

임의의 단위 회전축 $\hat{\mathbf{v}}$를 기준으로 $\theta$만큼 회전하는 `Unit Quaternion`은 다음과 같이 표현할 수 있었습니다.

$$
\hat{q}=\left(
\cos\frac{\theta}{2},
\hat{\mathbf{v}}\sin\frac{\theta}{2}
\right)
$$

이를 이용하여 벡터를 회전시키는 연산은 다음과 같았습니다.

$$
p'=\hat{q}\,p\,\hat{q}^{-1}
$$

> **그런데 왜 실제 회전각인 $\theta$의 절반을 사용하고, 왜 회전하고자 하는 벡터를 나타내는 쿼터니언 $p$의 양쪽에 $\hat{q}$와 그 역원을 곱해야 할까요?**

이번 포스트에서는 위의 `Sandwich Product` 공식이 어떻게 유도되는지 알아보겠습니다. 먼저 `Quaternion`의 곱셈과 역원을 유도하고, 임의의 축에 대한 회전의 기하학적 특성을 이용하여 실제 회전 연산과 반각이 사용되는 이유를 살펴보겠습니다.

> 사전 학습 권장 포스트
> : `Quaternion`의 정의, Scalar와 Vector 표현, Unit Quaternion에 대한 내용은 [**"Euler Rotation의 한계와 Quaternion"**](../quaternion/) 포스트에서 먼저 학습하시는 것을 권장합니다.
> : 이번 포스트에서도 앞선 포스트와 동일하게 오른손 좌표계에서 고정된 좌표계에 대한 능동 회전을 고려합니다. 굵은 글씨 $\mathbf{p}$는 3차원 벡터를, 일반 글씨 $p=(0,\mathbf{p})$는 그에 대응하는 `Pure Quaternion`을 나타냅니다.
{: .prompt-info}

## **Quaternion의 기본 연산**

`Quaternion`의 곱셈과 역원을 유도하기 전에 앞선 포스트에서 사용한 허수 단위의 연산 규칙을 다시 살펴보겠습니다.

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

이후 수식에서 실수 $a$는 필요에 따라 벡터 성분이 0인 쿼터니언 $(a,\mathbf{0})$과 동일하게 취급하겠습니다.

### **Quaternion의 곱셈**

앞서 살펴본 허수 단위 $i$, $j$, $k$의 연산 규칙을 활용하여 두 `Quaternion` 사이의 곱셈 공식을 유도해 보겠습니다.

두 `Quaternion`을 각각 다음과 같이 정의하겠습니다.

$$
\begin{aligned}
q_1&=a+u_xi+u_yj+u_zk\\
q_2&=b+v_xi+v_yj+v_zk
\end{aligned}
$$

두 `Quaternion`의 허수부 사이의 곱셈을 먼저 살펴보겠습니다.

$$
\begin{aligned}
&(u_xi+u_yj+u_zk)(v_xi+v_yj+v_zk)\\[8pt]
&=-(u_xv_x+u_yv_y+u_zv_z)\\
&\quad+(u_yv_z-u_zv_y)i\\
&\quad+(u_zv_x-u_xv_z)j\\
&\quad+(u_xv_y-u_yv_x)k
\end{aligned}
$$

위의 연산 결과에서 실수부와 허수부에 해당하는 수식에 주목할 필요가 있습니다.

- **실수부**: 두 벡터 사이의 `Dot Product(내적)`에 음의 부호를 적용한 값
- **벡터 성분(허수부의 계수)**: 두 벡터 사이의 `Cross Product(외적)`에 해당하는 성분

따라서 두 `Quaternion`의 벡터 성분을 다음과 같이 정의하면,

$$
\mathbf{u}=
\begin{bmatrix}
u_x\\u_y\\u_z
\end{bmatrix},
\qquad
\mathbf{v}=
\begin{bmatrix}
v_x\\v_y\\v_z
\end{bmatrix}
$$

허수부 사이의 곱셈 결과를 스칼라와 벡터로 구성된 순서쌍으로 다음과 같이 표현할 수 있습니다.

$$
(0,\mathbf{u})(0,\mathbf{v})
=
(-\mathbf{u}^T\mathbf{v},\mathbf{u}\times\mathbf{v})
$$

이제 실수부까지 포함한 두 `Quaternion`을 다음과 같이 표현하겠습니다.

$$
q_1=(a,\mathbf{u}),\qquad
q_2=(b,\mathbf{v})
$$

앞서 유도한 허수부 사이의 곱셈 결과를 활용하면 다음과 같습니다.

$$
\begin{aligned}
q_1q_2
&=(a,\mathbf{u})(b,\mathbf{v})\\[8pt]
&=(ab,\mathbf{0})
+(0,a\mathbf{v})
+(0,b\mathbf{u})\\
&\quad+(-\mathbf{u}^T\mathbf{v},
\mathbf{u}\times\mathbf{v})
\end{aligned}
$$

이를 실수부와 허수부에 대해 각각 정리하면 최종적으로 다음과 같은 `Quaternion`의 곱셈 공식을 얻을 수 있습니다.

$$
\boxed{
q_1q_2=
\left(
ab-\mathbf{u}^T\mathbf{v},
a\mathbf{v}+b\mathbf{u}+\mathbf{u}\times\mathbf{v}
\right)
}
$$

### **Quaternion의 켤레와 역원**

`Quaternion`을 이용하여 3차원 회전 변환을 수행하기 위해서는 `Quaternion`의 곱셈뿐만 아니라 `역원(Inverse Element)`에 대해서도 알아야 합니다.

특정 연산에서 어떤 원소와 결합하였을 때 `항등원(Identity Element)`을 얻을 수 있도록 하는 원소를 해당 원소의 `역원`이라고 합니다.

예를 들어 가역행렬 $A$와 역행렬 $A^{-1}$ 사이에는 다음과 같은 관계가 성립합니다.

$$
AA^{-1}=A^{-1}A=I
$$

마찬가지로 0이 아닌 `Quaternion` $q$와 곱셈에 대한 역원 $q^{-1}$ 사이에는 다음과 같은 관계가 성립합니다.

$$
qq^{-1}=q^{-1}q=1
$$

여기서 $1$은 `Quaternion` 곱셈의 항등원인 $(1,\mathbf{0})$을 의미합니다.

그렇다면 `Quaternion`의 역원은 어떻게 구할 수 있을까요?

이를 위해 `Conjugate Quaternion(켤레 쿼터니언)`이라는 개념을 활용합니다.

임의의 `Quaternion` $q$를 다음과 같이 정의하겠습니다.

$$
q=(q_w,\mathbf{q}_v)
$$

실수부는 그대로 유지하고 허수부의 부호를 반대로 바꾼 `Conjugate Quaternion`은 다음과 같습니다.

$$
q^*=(q_w,-\mathbf{q}_v)
$$

앞서 유도한 `Quaternion`의 곱셈 공식을 활용하여 $q$와 $q^*$를 곱하면 다음과 같습니다.

$$
\begin{aligned}
qq^*
&=(q_w,\mathbf{q}_v)(q_w,-\mathbf{q}_v)\\[8pt]
&=\left(
q_w^2+\mathbf{q}_v^T\mathbf{q}_v,
-q_w\mathbf{q}_v+q_w\mathbf{q}_v
-\mathbf{q}_v\times\mathbf{q}_v
\right)\\[8pt]
&=\left(q_w^2+\lVert\mathbf{q}_v\rVert^2,\mathbf{0}\right)\\[8pt]
&=(\lVert q\rVert^2,\mathbf{0})
\end{aligned}
$$

반대 순서로 곱하는 경우에도 동일한 결과를 얻을 수 있으므로 다음과 같은 관계가 성립합니다.

$$
qq^*=q^*q=\lVert q\rVert^2
$$

0이 아닌 `Quaternion`에 대해 양변을 $\lVert q\rVert^2$로 나누면 다음과 같습니다.

$$
q\frac{q^*}{\lVert q\rVert^2}
=
\frac{q^*}{\lVert q\rVert^2}q
=1
$$

따라서 `Quaternion`의 역원은 다음과 같이 표현할 수 있습니다.

$$
\boxed{
q^{-1}=\frac{q^*}{\lVert q\rVert^2}
}
$$

3차원 회전 변환에 주로 사용되는 `Unit Quaternion`은 크기가 1이므로 다음과 같은 관계가 성립합니다.

$$
\boxed{
\hat{q}^{-1}=\hat{q}^*
}
$$

즉, `Unit Quaternion`에서는 허수부의 부호를 반대로 바꾸는 것만으로 역원을 구할 수 있습니다.

## **임의의 회전축에 대한 3차원 회전 변환**

앞서 `Euler Rotation`에서는 3차원 벡터 $\mathbf{p}$를 회전시키기 위해 다음과 같이 회전 행렬 $R$을 이용하였습니다.

$$
\mathbf{p}'=R\mathbf{p}
$$

그렇다면 회전 행렬 대신 `Quaternion`을 이용하는 경우에는 어떻게 회전 변환을 수행할까요?

이를 알아보기 위해 먼저 임의의 축에 대한 3차원 회전 변환의 기하학적 특성을 살펴보겠습니다.

### **회전축에 평행한 성분과 수직인 성분**

원점을 지나는 임의의 단위 회전축 $\hat{\mathbf{v}}$를 기준으로 3차원 벡터 $\mathbf{p}$를 $\theta$만큼 회전시킨다고 가정하겠습니다.

이때 벡터 $\mathbf{p}$를 회전축에 평행한 성분과 수직인 성분으로 분리할 수 있습니다.

$$
\mathbf{p}=\mathbf{p}_{\parallel}+\mathbf{p}_{\perp}
$$

회전축은 단위 벡터이므로 내적을 이용하여 투영한 성분과 나머지 성분을 각각 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
\mathbf{p}_{\parallel}&=(\hat{\mathbf{v}}^T\mathbf{p})\hat{\mathbf{v}}\\[6pt]
\mathbf{p}_{\perp}&=\mathbf{p}-\mathbf{p}_{\parallel}
\end{aligned}
$$

![5]({{ page.img_path }}/5.png){: .shadow .rounded-10}
*회전축에 평행한 성분과 수직인 성분*

위의 그림과 같이 벡터 $\mathbf{p}$를 회전축을 기준으로 회전시키면 다음과 같은 특성을 확인할 수 있습니다.

- 회전축에 평행한 성분 $\mathbf{p}_{\parallel}$은 변경되지 않습니다.
- 회전축에 수직인 성분 $\mathbf{p}_{\perp}$은 회전축에 수직인 평면에서 $\theta$만큼 회전합니다.

따라서 회전 변환을 수행한 벡터 $\mathbf{p}'$도 마찬가지로 다음과 같이 표현할 수 있습니다.

$$
\mathbf{p}'=\mathbf{p}'_{\parallel}+\mathbf{p}'_{\perp}
$$

이제 우리가 구하고자 하는 벡터 $\mathbf{p}'$를 유도하기 위해 각각의 성분을 살펴보겠습니다.

먼저 회전축에 평행한 성분 $\mathbf{p}'_{\parallel}$은 회전 변환을 수행하더라도 변경되지 않기 때문에 다음과 같습니다.

$$
\mathbf{p}'_{\parallel}=\mathbf{p}_{\parallel}
$$

그렇다면 회전축에 수직인 성분 $\mathbf{p}'_{\perp}$은 어떻게 구할 수 있을까요?

이를 알아보기 위해 위의 그림에서 **회전축 $\hat{\mathbf{v}}$에 수직인 평면**을 2차원 평면으로 살펴보겠습니다.

![6]({{ page.img_path }}/6.png){: .shadow .rounded-10 width="300"}
*회전축에 수직인 평면에서의 2차원 회전 변환*

위의 그림에서 회전축 $$\hat{\mathbf{v}}$$는 2차원 평면을 수직으로 관통하여 우리를 향하는 방향으로 설정하였습니다. 회전 변환을 수행하기 전의 벡터 $$\mathbf{p}_{\perp}$$가 0이 아니라고 가정하고 이를 수평 방향으로 배치하면, $$\mathbf{p}'_{\perp}$$를 수평 방향과 수직 방향의 성분으로 분리할 수 있습니다. 여기서 수직 방향은 회전축의 방향이 아닌 그림의 2차원 평면 내에서 $$\mathbf{p}_{\perp}$$에 수직인 방향을 의미합니다.

먼저 수평 방향의 성분은 그림에서 확인할 수 있듯이 다음과 같습니다.

$$
\cos\theta\,\mathbf{p}_{\perp}
$$

하지만 수직 방향의 성분을 표현하기 위해서는 $$\mathbf{p}_{\perp}$$와 수직인 방향의 벡터가 필요합니다. 이를 위해 회전축 $$\hat{\mathbf{v}}$$와 $$\mathbf{p}_{\perp}$$ 사이의 `Cross Product(외적)`를 활용합니다.

$$
\hat{\mathbf{v}}\times\mathbf{p}_{\perp}
$$

위의 외적을 통해 구한 벡터는 `Right-hand Rule(오른손 법칙)`에 따라 $\mathbf{p}_{\perp}$로부터 양의 회전 방향으로 90도 회전한 벡터에 해당합니다.

또한 $\hat{\mathbf{v}}$는 단위 벡터이며, $\hat{\mathbf{v}}$와 $\mathbf{p}_{\perp}$는 서로 수직이기 때문에 다음과 같은 관계가 성립합니다.

$$
\begin{aligned}
\lVert\hat{\mathbf{v}}\times\mathbf{p}_{\perp}\rVert
&=
\lVert\hat{\mathbf{v}}\rVert
\lVert\mathbf{p}_{\perp}\rVert
\sin90^\circ\\[8pt]
&=\lVert\mathbf{p}_{\perp}\rVert
\end{aligned}
$$

즉, $$\hat{\mathbf{v}}\times\mathbf{p}_{\perp}$$는 $$\mathbf{p}_{\perp}$$와 크기가 같고 방향은 서로 수직이며, 회전축 $$\hat{\mathbf{v}}$$에 수직인 평면 위에 존재하는 벡터입니다.

따라서 회전된 벡터 $$\mathbf{p}'_{\perp}$$의 수직 방향 성분은 다음과 같이 표현할 수 있습니다.

$$
\sin\theta(\hat{\mathbf{v}}\times\mathbf{p}_{\perp})
$$

이렇게 구한 수평 방향의 성분과 수직 방향의 성분을 더하면 다음과 같습니다.

$$
\boxed{
\mathbf{p}'_{\perp}
=
\cos\theta\,\mathbf{p}_{\perp}
+
\sin\theta(\hat{\mathbf{v}}\times\mathbf{p}_{\perp})
}
$$

이제 회전축에 평행한 성분 $$\mathbf{p}'_{\parallel}$$과 수직인 성분 $$\mathbf{p}'_{\perp}$$을 모두 구하였습니다.

이를 활용하여 최종적으로 회전 변환을 수행한 벡터 $\mathbf{p}'$를 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
\mathbf{p}'
&=\mathbf{p}'_{\parallel}+\mathbf{p}'_{\perp}\\[8pt]
&=\mathbf{p}_{\parallel}
+\cos\theta\,\mathbf{p}_{\perp}
+\sin\theta(\hat{\mathbf{v}}\times\mathbf{p}_{\perp})
\end{aligned}
$$

따라서 임의의 단위 회전축 $\hat{\mathbf{v}}$를 기준으로 벡터 $\mathbf{p}$를 $\theta$만큼 회전시키는 3차원 회전 변환은 다음과 같습니다.

$$
\boxed{
\mathbf{p}'
=
\mathbf{p}_{\parallel}
+\cos\theta\,\mathbf{p}_{\perp}
+\sin\theta(\hat{\mathbf{v}}\times\mathbf{p}_{\perp})
}
$$

> **위의 수식이 우리가 `Quaternion`을 이용하여 구현하고자 하는 3차원 회전 변환입니다.**

이제 위의 수식을 `Quaternion`의 연산으로 표현하는 방법에 대해 살펴보도록 하겠습니다.

## **Pure Quaternion을 이용한 회전 변환 표현**

먼저 3차원 벡터를 `Quaternion`의 연산에 활용하기 위해 실수부가 0인 `Pure Quaternion(순허수 쿼터니언)`으로 표현하겠습니다.

단위 회전축 $\hat{\mathbf{v}}$를 다음과 같이 표현하겠습니다.

$$
n=(0,\hat{\mathbf{v}})
$$

마찬가지로 회전 변환을 수행하고자 하는 벡터와 평행 및 수직 성분을 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
p&=(0,\mathbf{p})\\
p_{\parallel}&=(0,\mathbf{p}_{\parallel})\\
p_{\perp}&=(0,\mathbf{p}_{\perp})
\end{aligned}
$$

> **이처럼 우리가 생각하는 일반적인 3차원 벡터를 `Pure Quaternion`으로 표현할 수 있습니다.**

$$
\mathbf{p}'
=
\mathbf{p}_{\parallel}
+\cos\theta\,\mathbf{p}_{\perp}
+\sin\theta(\hat{\mathbf{v}}\times\mathbf{p}_{\perp})
$$

앞서 유도한 위의 공식을 `Quaternion`만으로 이루어진 연산으로 표현하기 위해서는 $\hat{\mathbf{v}}\times\mathbf{p}_{\perp}$에 대응하는 순허수 쿼터니언 조합을 구해야 합니다.

두 순허수 쿼터니언의 곱셈 공식에 내적과 외적이 포함되어 있으므로, $np_{\perp}$를 계산해 보겠습니다. 앞서 유도한 `Quaternion`의 곱셈 공식을 활용하여 $n$과 $p_{\perp}$를 곱하면 다음과 같습니다.

$$
\begin{aligned}
np_{\perp}
&=(0,\hat{\mathbf{v}})(0,\mathbf{p}_{\perp})\\[8pt]
&=\left(
-\hat{\mathbf{v}}^T\mathbf{p}_{\perp},
\hat{\mathbf{v}}\times\mathbf{p}_{\perp}
\right)
\end{aligned}
$$

$\hat{\mathbf{v}}$와 $\mathbf{p}_{\perp}$는 서로 수직이기 때문에 내적의 결과가 0입니다.

따라서 다음과 같은 관계가 성립합니다.

$$
np_{\perp}
=(0,\hat{\mathbf{v}}\times\mathbf{p}_{\perp})
$$

이를 활용하면 앞서 정의한 3차원 회전 변환을 `Quaternion`의 연산으로 표현할 수 있습니다.

$$
\begin{aligned}
p'
&=(0,\mathbf{p}')\\[8pt]
&=\left(0,\mathbf{p}_{\parallel}
+\cos\theta\,\mathbf{p}_{\perp}
+\sin\theta(\hat{\mathbf{v}}\times\mathbf{p}_{\perp})\right)\\[8pt]
&=p_{\parallel}
+\cos\theta\,p_{\perp}
+\sin\theta\,np_{\perp}\\[8pt]
&=p_{\parallel}
+(\cos\theta+n\sin\theta)p_{\perp}
\end{aligned}
$$

즉, 다음과 같은 형태로 3차원 회전 변환을 표현할 수 있습니다.

$$
\boxed{
p'=p_{\parallel}
+(\cos\theta+n\sin\theta)p_{\perp}
}
$$

하지만 위의 수식을 그대로 활용한다면 회전 변환을 수행하기 위해 벡터를 회전축에 평행한 성분과 수직인 성분으로 분리해야 합니다.

따라서 벡터를 분리하지 않고 전체 벡터에 동일한 쿼터니언 연산을 적용할 수 있는 방법을 찾아보겠습니다.

## **Sandwich Product를 이용한 3차원 회전 변환**

앞서 기하학적으로 유도한 3차원 회전 변환을 `Quaternion`의 연산으로 표현하면 다음과 같습니다.

$$
p'=p_{\parallel}
+(\cos\theta+n\sin\theta)p_{\perp}
$$

하지만 위의 수식을 그대로 활용한다면 회전 변환을 수행하기 위해 벡터를 회전축에 평행한 성분과 수직인 성분으로 분리해야 합니다.

우리가 회전 행렬을 이용하여 3차원 회전 변환을 수행할 때는 벡터를 각 성분으로 분리하지 않고 하나의 행렬 연산으로 회전 변환을 수행하였습니다.

마찬가지로 `Quaternion`을 이용하는 경우에도 벡터를 각 성분으로 분리하지 않고 회전 변환을 수행할 수 있는 연산을 유도해 보겠습니다.

먼저 앞서 살펴본 `Unit Quaternion`의 표현식을 이용하여 임의의 보조 각도 $\phi$에 대한 쿼터니언을 다음과 같이 정의하겠습니다.

$$
\hat{q}=(\cos\phi,\hat{\mathbf{v}}\sin\phi)
=\cos\phi+n\sin\phi
$$

아직 $\phi$가 실제 회전각 $\theta$와 어떤 관계를 갖는지는 정하지 않겠습니다.

벡터 $\mathbf{p}$를 회전시키기 위해 $\hat{q}$를 한쪽에만 곱하는 경우를 생각해 보겠습니다. `Quaternion`의 곱셈 공식을 적용하면 다음과 같습니다.

$$
\begin{aligned}
\hat{q}p
&=(\cos\phi,\hat{\mathbf{v}}\sin\phi)(0,\mathbf{p})\\[8pt]
&=\left(
-\sin\phi(\hat{\mathbf{v}}^T\mathbf{p}),
\cos\phi\,\mathbf{p}
+\sin\phi(\hat{\mathbf{v}}\times\mathbf{p})
\right)
\end{aligned}
$$

위의 연산 결과에서 확인할 수 있듯이 실수부가 항상 0이 되는 것은 아닙니다. 따라서 $\hat{q}$를 한쪽에만 곱하는 연산으로는 일반적인 3차원 벡터의 회전 변환을 표현할 수 없습니다.

우리가 구현하고자 하는 3차원 회전 변환은 다음과 같은 조건을 만족해야 합니다.

- 회전축에 평행한 성분은 그대로 유지되어야 합니다.
- 회전축에 수직인 성분은 회전축을 기준으로 $\theta$만큼 회전해야 합니다.
- 연산 결과는 실수부가 0인 `Pure Quaternion`이어야 합니다.

그렇다면 $\hat{q}$를 왼쪽에 곱하고 다른 `Quaternion`을 오른쪽에 추가로 곱하면 위의 조건을 만족할 수 있지 않을까요?

먼저 회전축에 평행한 성분이 그대로 유지되어야 한다는 조건에 주목해 보겠습니다.

$\hat{q}=\cos\phi+n\sin\phi$로 표현할 수 있으므로 회전축에 대응하는 `Pure Quaternion`인 $n$과 $\hat{q}$ 사이에는 곱셈의 교환법칙이 성립합니다.

$$
\begin{aligned}
\hat{q}n
&=(\cos\phi+n\sin\phi)n\\[8pt]
&=n(\cos\phi+n\sin\phi)\\[8pt]
&=n\hat{q}
\end{aligned}
$$

이때 오른쪽에 $\hat{q}^{-1}$을 곱하면 다음과 같습니다.

$$
\begin{aligned}
\hat{q}n\hat{q}^{-1}
&=n\hat{q}\hat{q}^{-1}\\[8pt]
&=n
\end{aligned}
$$

즉, $\hat{q}$와 $\hat{q}^{-1}$을 양쪽에 각각 곱하면 회전축에 대응하는 `Pure Quaternion`인 $n$이 그대로 유지됩니다.

그렇다면 이러한 연산이 회전축에 평행한 성분과 수직인 성분에 대해서도 우리가 원하는 회전 변환을 수행할 수 있는지 살펴보겠습니다.

만약 두 성분에 대해 동일한 형태의 연산으로 회전 변환을 수행할 수 있다면, `Quaternion` 곱셈의 분배법칙을 활용하여 두 성분을 하나의 연산으로 통합할 수 있을 것입니다.

### **회전축에 평행한 성분에 대한 Quaternion 연산**

먼저 회전축에 평행한 성분 $p_{\parallel}$의 양쪽에 $\hat{q}$와 $\hat{q}^{-1}$을 각각 곱하면 어떠한 결과를 얻을 수 있는지 살펴보겠습니다.

이를 위해 $n$과 $p_{\parallel}$ 사이의 곱셈의 특성을 파악할 필요가 있습니다.

회전축 $\hat{\mathbf{v}}$와 회전축에 평행한 성분 $\mathbf{p}_{\parallel}$ 사이의 외적 결과는 0입니다.

두 벡터의 방향이 같거나 반대라면 그 사이의 각도에 대한 사인값이 0이기 때문입니다. $\mathbf{p}_{\parallel}$이 영벡터인 경우에도 외적의 결과는 0입니다.

$$
\hat{\mathbf{v}}\times\mathbf{p}_{\parallel}
=\mathbf{0}
$$

따라서 `Quaternion`의 곱셈 공식을 적용하면 다음과 같습니다.

$$
\begin{aligned}
np_{\parallel}
&=(0,\hat{\mathbf{v}})(0,\mathbf{p}_{\parallel})\\[8pt]
&=\left(
-\hat{\mathbf{v}}^T\mathbf{p}_{\parallel},
\hat{\mathbf{v}}\times\mathbf{p}_{\parallel}
\right)\\[8pt]
&=\left(
-\hat{\mathbf{v}}^T\mathbf{p}_{\parallel},
\mathbf{0}
\right)
\end{aligned}
$$

반대로 곱셈의 순서를 바꾸어 연산하면 다음과 같습니다.

$$
\begin{aligned}
p_{\parallel}n
&=(0,\mathbf{p}_{\parallel})(0,\hat{\mathbf{v}})\\[8pt]
&=\left(
-\mathbf{p}_{\parallel}^T\hat{\mathbf{v}},
\mathbf{p}_{\parallel}\times\hat{\mathbf{v}}
\right)\\[8pt]
&=\left(
-\mathbf{p}_{\parallel}^T\hat{\mathbf{v}},
\mathbf{0}
\right)
\end{aligned}
$$

$\hat{\mathbf{v}}$와 $\mathbf{p}_{\parallel}$은 서로 평행하므로 외적의 결과는 영벡터가 되며, 내적은 교환법칙이 성립하므로 다음과 같은 관계가 성립합니다.

$$
\hat{\mathbf{v}}^T\mathbf{p}_{\parallel}
=
\mathbf{p}_{\parallel}^T\hat{\mathbf{v}}
$$

따라서 다음과 같은 관계를 도출할 수 있습니다.

$$
\boxed{
np_{\parallel}=p_{\parallel}n
}
$$

즉, 벡터 성분이 서로 평행한 두 `Pure Quaternion` 사이에는 곱셈의 교환법칙이 성립합니다.

이를 활용하면 회전을 표현하기 위해 정의한 $\hat{q}$와 $p_{\parallel}$ 사이에도 교환법칙이 성립한다는 것을 확인할 수 있습니다.

$$
\begin{aligned}
\hat{q}p_{\parallel}
&=(\cos\phi+n\sin\phi)p_{\parallel}\\[8pt]
&=\cos\phi\,p_{\parallel}
+np_{\parallel}\sin\phi\\[8pt]
&=p_{\parallel}\cos\phi
+p_{\parallel}n\sin\phi\\[8pt]
&=p_{\parallel}(\cos\phi+n\sin\phi)\\[8pt]
&=p_{\parallel}\hat{q}
\end{aligned}
$$

이때 양변의 오른쪽에 $\hat{q}^{-1}$을 곱하면 다음과 같습니다.

$$
\begin{aligned}
\hat{q}p_{\parallel}\hat{q}^{-1}
&=p_{\parallel}\hat{q}\hat{q}^{-1}\\[8pt]
&=p_{\parallel}
\end{aligned}
$$

따라서 다음과 같은 관계를 얻을 수 있습니다.

$$
\boxed{
\hat{q}p_{\parallel}\hat{q}^{-1}
=p_{\parallel}
}
$$

즉, 회전축에 평행한 성분의 양쪽에 $\hat{q}$와 $\hat{q}^{-1}$을 각각 곱하면 기존의 성분이 그대로 유지됩니다.

이를 통해 우리가 구현하고자 했던 회전 변환의 첫 번째 조건을 만족한다는 것을 확인할 수 있습니다.

그렇다면 회전축에 수직인 성분에도 동일한 연산을 수행하면 어떠한 결과를 얻을 수 있을까요?

### **회전축에 수직인 성분에 대한 Quaternion 연산**

회전축 $\hat{\mathbf{v}}$와 회전축에 수직인 성분 $\mathbf{p}_{\perp}$ 사이의 내적 결과는 0입니다.

$$
\hat{\mathbf{v}}^T\mathbf{p}_{\perp}=0
$$

따라서 `Quaternion`의 곱셈 공식을 적용하면 다음과 같습니다.

$$
\begin{aligned}
np_{\perp}
&=(0,\hat{\mathbf{v}})(0,\mathbf{p}_{\perp})\\[8pt]
&=\left(
-\hat{\mathbf{v}}^T\mathbf{p}_{\perp},
\hat{\mathbf{v}}\times\mathbf{p}_{\perp}
\right)\\[8pt]
&=(0,\hat{\mathbf{v}}\times\mathbf{p}_{\perp})
\end{aligned}
$$

반대로 곱셈의 순서를 바꾸어 연산하면 다음과 같습니다.

$$
\begin{aligned}
p_{\perp}n
&=(0,\mathbf{p}_{\perp})(0,\hat{\mathbf{v}})\\[8pt]
&=\left(
-\mathbf{p}_{\perp}^T\hat{\mathbf{v}},
\mathbf{p}_{\perp}\times\hat{\mathbf{v}}
\right)\\[8pt]
&=(0,\mathbf{p}_{\perp}\times\hat{\mathbf{v}})
\end{aligned}
$$

외적은 곱셈의 순서를 바꾸면 부호가 반대로 바뀌는 `반교환법칙(Anticommutativity)`이 성립합니다.

$$
\mathbf{p}_{\perp}\times\hat{\mathbf{v}}
=
-\hat{\mathbf{v}}\times\mathbf{p}_{\perp}
$$

따라서 다음과 같은 관계를 도출할 수 있습니다.

$$
\boxed{
np_{\perp}=-p_{\perp}n
}
$$

앞서 살펴본 회전축에 평행한 성분과 달리, 벡터 성분이 서로 수직인 두 `Pure Quaternion` 사이에는 곱셈의 반교환법칙이 성립합니다.

한편 $\hat{q}$는 `Unit Quaternion`이므로 앞서 유도한 역원의 성질에 의해 다음과 같이 표현할 수 있습니다.

$$
\hat{q}^{-1}
=\hat{q}^*
=\cos\phi-n\sin\phi
$$

이를 활용하여 $p_{\perp}$와 $\hat{q}^{-1}$을 곱하면 다음과 같습니다.

$$
\begin{aligned}
p_{\perp}\hat{q}^{-1}
&=p_{\perp}(\cos\phi-n\sin\phi)\\[8pt]
&=\cos\phi\,p_{\perp}
-p_{\perp}n\sin\phi\\[8pt]
&=\cos\phi\,p_{\perp}
+np_{\perp}\sin\phi\\[8pt]
&=(\cos\phi+n\sin\phi)p_{\perp}\\[8pt]
&=\hat{q}p_{\perp}
\end{aligned}
$$

이때 양변의 왼쪽에 $\hat{q}$를 곱하면 다음과 같습니다.

$$
\begin{aligned}
\hat{q}p_{\perp}\hat{q}^{-1}
&=\hat{q}\hat{q}p_{\perp}\\[8pt]
&=\hat{q}^2p_{\perp}
\end{aligned}
$$

따라서 다음과 같은 관계를 얻을 수 있습니다.

$$
\boxed{
\hat{q}p_{\perp}\hat{q}^{-1}
=\hat{q}^2p_{\perp}
}
$$

즉, 회전축에 수직인 성분의 양쪽에 $\hat{q}$와 $\hat{q}^{-1}$을 각각 곱하면 왼쪽에 $\hat{q}$를 두 번 곱하는 것과 동일한 결과를 얻을 수 있습니다.

### **Quaternion에서 회전각의 절반을 사용하는 이유**

앞서 회전축에 평행한 성분과 수직인 성분의 양쪽에 $\hat{q}$와 $\hat{q}^{-1}$을 각각 곱하였을 때 어떠한 결과를 얻을 수 있는지 살펴보았습니다.

| 구분 | Quaternion 연산 결과 |
|---|---|
| 회전축에 평행한 성분 | $\hat{q}p_{\parallel}\hat{q}^{-1}=p_{\parallel}$ |
| 회전축에 수직인 성분 | $\hat{q}p_{\perp}\hat{q}^{-1}=\hat{q}^2p_{\perp}$ |

위의 두 결과와 `Quaternion` 곱셈의 분배법칙을 이용하면 벡터 $p$의 양쪽에 $\hat{q}$와 $\hat{q}^{-1}$을 각각 곱하는 연산을 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
\hat{q}p\hat{q}^{-1}
&=\hat{q}(p_{\parallel}+p_{\perp})\hat{q}^{-1}\\[8pt]
&=\hat{q}p_{\parallel}\hat{q}^{-1}
+\hat{q}p_{\perp}\hat{q}^{-1}\\[8pt]
&=p_{\parallel}+\hat{q}^2p_{\perp}
\end{aligned}
$$

그렇다면 위의 연산이 실제로 우리가 구현하고자 하는 3차원 회전 변환과 일치하도록 하려면 $\hat{q}$를 어떻게 정의해야 할까요?

앞서 기하학적으로 유도한 회전 변환 공식은 다음과 같았습니다.

$$
p'=p_{\parallel}+(\cos\theta+n\sin\theta)p_{\perp}
$$

두 수식을 비교해 보면 회전축에 평행한 성분은 모두 동일하게 유지되는 반면, 회전축에 수직인 성분에 곱해지는 항에는 차이가 있습니다.

따라서 두 연산이 동일한 3차원 회전 변환을 나타내도록 하기 위해서는 $\hat{q}$를 다음과 같은 관계를 만족하도록 정의하면 됩니다.

$$
\hat{q}^2=\cos\theta+n\sin\theta
$$

이러한 관계를 만족하는 $\hat{q}$를 구하기 위해 앞서 임의의 보조 각도 $\phi$를 이용하여 정의한 `Unit Quaternion`을 제곱해 보겠습니다.

$$
\hat{q}=\cos\phi+n\sin\phi
$$

이를 제곱하면 다음과 같습니다.

$$
\begin{aligned}
\hat{q}^2
&=(\cos\phi+n\sin\phi)^2\\[8pt]
&=\cos^2\phi
+2n\cos\phi\sin\phi
+n^2\sin^2\phi
\end{aligned}
$$

여기서 $n$은 단위 회전축에 대응하는 `Pure Quaternion`이므로 다음과 같은 관계가 성립합니다.

$$
\begin{aligned}
n^2
&=(0,\hat{\mathbf{v}})(0,\hat{\mathbf{v}})\\[8pt]
&=\left(
-\hat{\mathbf{v}}^T\hat{\mathbf{v}},
\hat{\mathbf{v}}\times\hat{\mathbf{v}}
\right)\\[8pt]
&=(-1,\mathbf{0})\\[8pt]
&=-1
\end{aligned}
$$

이를 앞서 전개한 제곱식에 대입하면 다음과 같습니다.

$$
\begin{aligned}
\hat{q}^2
&=\cos^2\phi
+2n\cos\phi\sin\phi
+n^2\sin^2\phi\\[8pt]
&=\cos^2\phi-\sin^2\phi
+2n\cos\phi\sin\phi
\end{aligned}
$$

여기에 삼각함수의 배각공식을 적용하면 다음과 같습니다.

$$
\boxed{
\hat{q}^2=\cos(2\phi)+n\sin(2\phi)
}
$$

위의 연산 결과에서 확인할 수 있듯이 `Unit Quaternion`을 제곱하면 삼각함수에 입력되는 각도가 두 배가 됩니다.

앞서 우리가 구현하고자 하는 회전 변환을 수행하기 위해서는 다음과 같은 관계가 성립해야 한다고 하였습니다.

$$
\hat{q}^2=\cos\theta+n\sin\theta
$$

따라서 두 수식을 비교하면 다음과 같은 관계를 만족하도록 $\phi$를 설정할 수 있습니다.

$$
\cos(2\phi)+n\sin(2\phi)
=
\cos\theta+n\sin\theta
$$

$$
2\phi=\theta
$$

$$
\boxed{
\phi=\frac{\theta}{2}
}
$$

결과적으로 회전축에 수직인 성분의 양쪽에 $\hat{q}$와 $\hat{q}^{-1}$을 각각 곱하면 $\hat{q}$를 두 번 곱하는 것과 동일한 결과를 얻으며, 이 과정에서 보조 각도 $\phi$의 두 배에 해당하는 회전각이 적용됩니다.

> **따라서 우리가 원하는 실제 회전각 $\theta$만큼 회전 변환을 수행하기 위해서는 `Unit Quaternion`을 정의할 때 회전각의 절반인 $\theta/2$를 사용해야 합니다.**

### **최종적인 Quaternion 회전 변환 공식**

이제 $\phi=\theta/2$로 설정하면 $\hat{q}^2=\cos\theta+n\sin\theta$가 되므로 앞서 기하학적으로 유도한 회전 변환 공식을 다음과 같이 표현할 수 있습니다.

$$
\begin{aligned}
p'
&=p_{\parallel}
+(\cos\theta+n\sin\theta)p_{\perp}\\[8pt]
&=p_{\parallel}+\hat{q}^2p_{\perp}
\end{aligned}
$$

그리고 앞서 살펴본 각 성분에 대한 `Quaternion`의 연산 결과를 다음과 같이 정리할 수 있습니다.

| 구분 | Quaternion 연산 |
|---|---|
| 회전축에 평행한 성분 | $p_{\parallel}=\hat{q}p_{\parallel}\hat{q}^{-1}$ |
| 회전축에 수직인 성분 | $\hat{q}^2p_{\perp}=\hat{q}p_{\perp}\hat{q}^{-1}$ |

위의 결과에서 확인할 수 있듯이 회전축에 평행한 성분과 수직인 성분을 모두 왼쪽에 $\hat{q}$를 곱하고 오른쪽에 $\hat{q}^{-1}$을 곱하는 동일한 형태로 표현할 수 있습니다.

따라서 위의 두 결과를 회전 변환 공식에 대입한 뒤 `Quaternion` 곱셈의 분배법칙을 이용하면 다음과 같습니다.

$$
\begin{aligned}
p'
&=p_{\parallel}+\hat{q}^2p_{\perp}\\[8pt]
&=\hat{q}p_{\parallel}\hat{q}^{-1}
+\hat{q}p_{\perp}\hat{q}^{-1}\\[8pt]
&=\hat{q}
(p_{\parallel}+p_{\perp})
\hat{q}^{-1}\\[8pt]
&=\hat{q}p\hat{q}^{-1}
\end{aligned}
$$

결과적으로 회전축에 평행한 성분과 수직인 성분을 하나의 `Quaternion` 연산으로 통합할 수 있습니다.

$$
\boxed{
p'=\hat{q}\,p\,\hat{q}^{-1}
}
$$

이처럼 `Pure Quaternion`의 양쪽에 `Quaternion`과 그 역원을 곱하는 연산을 `Sandwich Product`라고 합니다.

연산의 결과는 실수부가 0인 `Pure Quaternion`이므로 다음과 같이 표현할 수 있습니다.

$$
p'=(0,\mathbf{p}')
$$

이때 벡터 성분인 $\mathbf{p}'$가 회전 변환을 수행한 3차원 벡터에 해당합니다.

> **즉, `Sandwich Product`를 이용하면 벡터를 회전축에 평행한 성분과 수직인 성분으로 직접 분리하지 않아도, 회전축에 평행한 성분은 그대로 유지하고 수직인 성분에만 회전 변환을 적용할 수 있습니다.**

또한 앞서 [**"Quaternion에서 회전각의 절반을 사용하는 이유"**](#quaternion에서-회전각의-절반을-사용하는-이유)에서 확인한 것처럼 $\phi=\theta/2$로 설정합니다.

따라서 최종적으로 임의의 단위 회전축 $\hat{\mathbf{v}}$를 기준으로 $\theta$만큼 회전하는 `Unit Quaternion`은 다음과 같이 표현할 수 있습니다.

$$
\boxed{
\hat{q}=
\left(
\cos\frac{\theta}{2},
\hat{\mathbf{v}}\sin\frac{\theta}{2}
\right)
}
$$

이처럼 `Quaternion`은 X축, Y축, Z축에 대한 세 번의 회전으로 분해하지 않고 임의의 축에 대한 회전으로 3차원 회전을 표현할 수 있습니다.

## **마치며**

이번 포스트에서는 `Quaternion`의 곱셈과 역원을 유도하고, 회전축에 평행한 성분과 수직인 성분의 특성을 이용하여 `Sandwich Product`가 어떻게 3차원 회전 변환을 구현하는지 살펴보았습니다.

`Quaternion`를 공부하면서 `Sandwich Product`를 유도해내는 과정이 참 신기하고 재미있었던 것 같습니다.

이 포스트가 도움이 되기를 바랍니다. 감사합니다.


## **References**

- John Vince, [**"Quaternions for Computer Graphics"**](https://doi.org/10.1007/978-0-85729-760-0), Springer, 2011.
  - Quaternion Algebra, pp. 47–71.
  - 3D Rotation Transforms, pp. 73–88.
  - Quaternions in Space, pp. 89–129.

- John Vince, [**"Rotation Transforms for Computer Graphics"**](https://doi.org/10.1007/978-0-85729-154-7), Springer, 2011.
  - Quaternion Transforms in Space, pp. 155–180.

- Joan Solà, [**"Quaternion kinematics for the error-state Kalman filter"**](https://arxiv.org/abs/1711.02508), arXiv:1711.02508, 2017.
  - Section 1.2. Main quaternion properties
  - Section 1.3. Additional quaternion properties
  - Section 2.1. The 3D vector rotation formula, Figure 1 및 Equation (54)
  - Sections 2.4.3 and 2.4.5. Quaternion and rotation vector / The rotation action
  - Section 2.8. Quaternion and isoclinic rotations: explaining the magic
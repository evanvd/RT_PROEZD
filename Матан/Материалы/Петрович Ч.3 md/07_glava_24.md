# ГЛАВА XXIV. ИНТЕГРАЛЫ, ЗАВИСЯЩИЕ ОТ ПАРАМЕТРА

## § 1. Собственные интегралы

Пусть $f(x, \alpha)$ — функция двух переменных, определённая при $x \in [a; b]$, $\alpha \in \Omega$ ($\Omega$ — произвольное множество), и при этом для всех $\alpha \in \Omega$ функция $f(x, \alpha)$ как функция от $x$ интегрируема по Риману на отрезке $[a; b]$. Тогда можно рассмотреть функцию
$$I(\alpha) = \int_a^b f(x, \alpha)\,dx, \quad \alpha \in \Omega$$
(интеграл, зависящий от параметра). В дальнейшем мы будем рассматривать случай $\Omega \subset \mathbb{R}$.

**Теорема 24.1 (непрерывность по параметру).** *Пусть функция двух переменных $f(x, \alpha)$ непрерывна на прямоугольнике*
$$X = \{(x, \alpha) : a \le x \le b, \; A \le a \le B\}.$$
*Тогда функция $I(\alpha) = \int_a^b f(x, \alpha)\,dx$ непрерывна на отрезке $[A; B]$.*

$\square$ Для любых $t$ и $\alpha$ (лишь бы $\alpha, \alpha + t \in [A; B]$):
$$I(\alpha + t) - I(\alpha) = \int_a^b f(x, \alpha + t)\,dx - \int_a^b f(x, \alpha)\,dx = \int_a^b (f(x, \alpha + t) - f(x, \alpha))\,dx.$$
Так как функция $f(x, \alpha)$ непрерывна на компакте $X$, то она равномерно непрерывна на $X$. В частности отсюда следует, что
$$\forall \varepsilon > 0 \longrightarrow \exists \delta > 0 : \quad \forall t, \; |t| < \delta, \quad \forall x, \alpha, \; (x, \alpha) \in X, \; (x, \alpha + t) \in X \longrightarrow$$
$$\longrightarrow |f(x, \alpha + t) - f(x, \alpha)| < \frac{\varepsilon}{b - a}.$$
Тогда при всех $\alpha \in [A; B]$
$$|I(\alpha + t) - I(\alpha)| \le \int_a^b |f(x, \alpha + t) - f(x, \alpha)|\,dx \le \frac{\varepsilon}{b - a}(b - a) = \varepsilon,$$
значит, функция $I(\alpha)$ равномерно непрерывна на $[A; B]$. $\blacksquare$

**Теорема 24.2 (интегрирование по параметру).** *Пусть функция двух переменных $f(x, \alpha)$ непрерывна на прямоугольнике*
$$X = \{(x, \alpha) : a \le x \le b, \; A \le \alpha \le B\}.$$
*Тогда*
$$\int_A^B \left\{\int_a^b f(x, \alpha)\,dx\right\} d\alpha = \int_a^b \left\{\int_A^B f(x, \alpha)\,d\alpha\right\} dx.$$

$\square$ В этой теореме переменные $x$ и $\alpha$ равноправны. Оба повторных интеграла существуют и равны $\iint_X f(x, \alpha)\,dx\,d\alpha$ по теореме 19.19 о сведении кратного интеграла к повторному. $\blacksquare$

Если отказаться от непрерывности функции $f$ как функции двух переменных на прямоугольнике $X$, то теоремы эти теряют силу, хотя повторные интегралы могут существовать.

**Пример 24.1.** Функция $I(\alpha) = \int_0^1 \frac{\alpha}{x^2 + \alpha^2}\,dx$, $\alpha \in [0; 1]$ разрывна в точке $\alpha = 0$. В самом деле,
$$I(\alpha) = \alpha \cdot \frac{1}{\alpha} \operatorname{arctg} \frac{x}{\alpha}\Bigg|_0^1 = \operatorname{arctg} \frac{1}{\alpha} \quad \text{при } \alpha > 0, \quad \text{и } \lim_{\alpha \to +0} I(\alpha) = \frac{\pi}{2};$$
в то же время $I(0) = 0$. Условия теоремы 24.1 не выполнены, так как функция двух переменных $f(x, \alpha) = \frac{\alpha}{x^2 + \alpha^2}$ не имеет предела при $x \to 0$, $\alpha \to 0$, значит, не является непрерывной на прямоугольнике $X = \{(x, \alpha)$: $0 \le x \le 1$, $0 \le \alpha \le 1\}$; более того, она даже неограничена в любой сколь угодно малой окрестности точки $(0, 0)$: $f(\alpha, \alpha) = \frac{1}{2\alpha}$.

**Пример 24.2.** Доказать, что
$$\int_0^1 \left\{\int_0^1 \frac{\alpha^2 - x^2}{(x^2 + \alpha^2)^2}\,dx\right\} d\alpha \ne \int_0^1 \left\{\int_0^1 \frac{\alpha^2 - x^2}{(x^2 + \alpha^2)^2}\,d\alpha\right\} dx,$$
хотя оба повторных интеграла существуют.

$\square$ Имеем при $\alpha > 0$ (в интеграле сделана замена $x = \alpha \operatorname{tg} t$):
$$I(\alpha) = \int_0^1 \frac{\alpha^2 - x^2}{(x^2 + \alpha^2)^2}\,dx = \int_0^{\operatorname{arctg}\frac{1}{\alpha}} \frac{\alpha^2(1 - \operatorname{tg}^2 t)}{\alpha^4(1 + \operatorname{tg}^2 t)^2} \cdot \frac{\alpha\,dt}{\cos^2 t} =$$
$$= \frac{1}{\alpha} \int_0^{\operatorname{arctg}\frac{1}{\alpha}} \frac{\cos^4 t(1 - \operatorname{tg}^2 t)}{\cos^2 t}\,dt = \frac{1}{\alpha} \int_0^{\operatorname{arctg}\frac{1}{\alpha}} \cos 2t\,dt =$$
$$= \frac{\sin 2t}{2\alpha}\Bigg|_0^{\operatorname{arctg}\frac{1}{\alpha}} = \frac{2 \cdot \frac{1}{\alpha}}{2\alpha\left(1 + \frac{1}{\alpha^2}\right)} = \frac{1}{\alpha^2 + 1};$$
поэтому левый повторный интеграл равен
$$\int_0^1 I(\alpha)\,d\alpha = \int_0^1 \frac{d\alpha}{1 + \alpha^2} = \operatorname{arctg} \alpha\Bigg|_0^1 = \frac{\pi}{4}.$$
Легко видеть, что при замене $x \leftrightarrow \alpha$ правый повторный интеграл превращается в левый со знаком «$-$»; так как оба повторных интеграла существуют, то правый равен $-\frac{\pi}{4}$, и они различны. Условия теоремы 24.2 не выполнены, так как функция двух переменных $f(x, \alpha) = \frac{\alpha^2 - x^2}{(x^2 + \alpha^2)^2}$ неограничена на прямоугольнике $X = \{(x, \alpha)$: $0 \le x \le 1$, $0 \le \alpha \le 1\}$: $f(\alpha, 2\alpha) = -\frac{3}{25\alpha^2}$. Значит, $f$ не интегрируема на $X$. $\blacksquare$

**Теорема 24.3 (дифференцирование по параметру).** *Пусть функция двух переменных $f(x, \alpha)$ непрерывна на прямоугольнике $X = \{(x, \alpha)$: $a \le x \le b$, $A \le \alpha \le B\}$ вместе со своей частной производной $\frac{\partial f}{\partial \alpha}(x, \alpha)$ (имеется в виду, что $\frac{\partial f}{\partial \alpha}$ продолжается с $\operatorname{int} X$ на $X$ до функции, непрерывной на $X$). Тогда функция $I(\alpha) = \int_a^b f(x, \alpha)\,dx$ непрерывно дифференцируема на $[A; B]$ и для всех $\alpha \in [A; B]$ выполняется равенство $I'(\alpha) = \int_a^b \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx$ (в точках $A$ и $B$ производная односторонняя), т.е.*
$$\frac{d}{d\alpha}\left(\int_a^b f(x, \alpha)\,dx\right) = \int_a^b \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx.$$

$\square$ По теореме 24.2, применённой к непрерывной функции $\frac{\partial f}{\partial \alpha}$ на прямоугольнике $X_\alpha = \{(x, \xi)$: $a \le x \le b$, $A \le \xi \le \alpha\}$, $A \le \alpha \le B$, имеем при всех $\alpha \in [A; B]$ (см. также рис. 24.1):
$$\int_A^\alpha \left\{\int_a^b \frac{\partial f}{\partial \alpha}(x, \xi)\,dx\right\} d\xi = \int_a^b \left\{\int_A^\alpha \frac{\partial f}{\partial \alpha}(x, \xi)\,d\xi\right\} dx =$$
$$= \int_a^b (f(x, \alpha) - f(x, A))\,dx = \int_a^b f(x, \alpha)\,dx + C,$$

<!-- figure: page=247, bbox=[265, 140, 392, 435], file=fig_24_1.png -->
> ![[fig_24_1.png]]
> *Рис. 24.1*

где $C = -\int_a^b f(x, A)\,dx$ (применена формула Ньютона–Лейбница к функции $\frac{\partial f}{\partial \alpha}(x, \xi)$ на отрезке $A \le \xi \le \alpha$). Так как функция $\frac{\partial f}{\partial \alpha}$ непрерывна на $X$, то функция $g(\xi) = \int_a^b \frac{\partial f}{\partial \alpha}(x, \xi)\,dx$ непрерывна на $[A; B]$ по теореме 24.1. Тогда функция $\Phi(\alpha) = \int_A^\alpha g(\xi)\,d\xi$ непрерывно дифференцируема на $[A; B]$ и
$$\Phi'(\alpha) = g(\alpha) = \int_a^b \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx, \quad A \le \alpha \le B.$$
С другой стороны, по только что доказанному
$$\Phi'(\alpha) = \frac{d}{d\alpha}\left(\int_A^\alpha \left\{\int_a^b \frac{\partial f}{\partial \alpha}(x, \xi)\,dx\right\} d\xi\right) =$$
$$= \frac{d}{d\alpha}\left(\int_a^b f(x, \alpha)\,dx + C\right) = I'(\alpha), \quad A \le \alpha \le B.$$
Нужное равенство получено. Этим автоматически установлена непрерывная дифференцируемость функции $I(\alpha)$ на $[A; B]$. $\blacksquare$

**Пример 24.3.** Пусть $f(x, \alpha) = \ln(x^2 + \alpha^2)$. Доказать, что функция $I(\alpha) = \int_0^1 f(x, \alpha)\,dx$ непрерывно дифференцируема на $[0; 1]$, но $I'_+(0) \ne \int_0^1 \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx\Big|_{\alpha=0}$.

$\square$ Вычислим $I(\alpha)$ при $\alpha > 0$, применяя интегрирование по частям:
$$I(\alpha) = \int_0^1 \ln(x^2 + \alpha^2)\,dx = x \cdot \ln(x^2 + \alpha^2)\Big|_0^1 - \int_0^1 x \cdot \frac{2x}{x^2 + \alpha^2}\,dx =$$
$$= \ln(1 + \alpha^2) - 2\int_0^1 \left(1 - \frac{\alpha^2}{x^2 + \alpha^2}\right) dx =$$
$$= \ln(1 + \alpha^2) - 2 + 2\alpha^2 \cdot \frac{1}{\alpha}\operatorname{arctg} \frac{x}{\alpha}\Big|_0^1 =$$
$$= \ln(1 + \alpha^2) - 2 + 2\alpha\operatorname{arctg} \frac{1}{\alpha} = \ln(1 + \alpha^2) - 2 + 2\alpha\operatorname{arcctg} \alpha, \quad \alpha > 0.$$
Легко видеть, что $\lim_{\alpha \to +0} I(\alpha) = -2$.

Отметим также, что $I(0) = \int_{0\leftarrow}^1 \ln x^2\,dx = 2\int_{0\leftarrow}^1 \ln x\,dx$ — сходящийся несобственный интеграл. Его нетрудно вычислить: $I(0) = 2\left(x\ln x\Big|_{+0}^1 - \int_0^1 x \cdot \frac{1}{x}\,dx\right) = -2$, так как $\lim_{x \to +0} x\ln x = 0$ (см. пример 5.7). Значит, функция $I(\alpha)$ непрерывна на $[0; 1]$ (из теоремы 24.1 это не следует, потому что при $\alpha = 0$ интеграл несобственный). Далее, $I'(\alpha) = \frac{2\alpha}{1 + \alpha^2} + 2\operatorname{arcctg} \alpha - \frac{2\alpha}{1 + \alpha^2} = 2\operatorname{arcctg} \alpha$, и $\lim_{\alpha \to +0} I'(\alpha) = \pi$. Так как функция $I(\alpha)$ непрерывна справа в точке $0$, то $I'_+(0) = \pi$ (теорема 4.16). Итак, функция $I(\alpha)$ непрерывно дифференцируема на $[0; 1]$. Вместе с тем $\frac{\partial f}{\partial \alpha} = \frac{2\alpha}{x^2 + \alpha^2}$ и $\int_0^1 \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx$ равен $0$ при $\alpha = 0$. Теорема 24.3 здесь неприменима, потому что $\int_0^1 f(x, \alpha)\,dx$ — несобственный при $\alpha = 0$, а функция $\frac{\partial f}{\partial \alpha}$ не является непрерывной на прямоугольнике $\{(x, \alpha)$: $0 \le x \le 1$, $0 \le \alpha \le 1\}$. $\blacksquare$

## § 2. Несобственные интегралы. Равномерная сходимость

В равенстве $I(\alpha) = \int_a^b f(x, \alpha)\,dx$ интеграл может рассматриваться как несобственный. Например, пусть при каждом $\alpha \in \Omega$ функция $f(x, \alpha)$ как функция от $x$ интегрируема по Риману на любом отрезке $[a; b']$, где $a < b' < b$ ($b$ — конечно или $+\infty$), и существует
$$\int_a^{\to b} f(x, \alpha)\,dx = \lim_{b' \to b - 0} \int_a^{b'} f(x, \alpha)\,dx.$$
Тогда $I(\alpha) = \int_a^{\to b} f(x, \alpha)\,dx$ — несобственный интеграл с особенностью $b$, зависящий от параметра $\alpha$. Сходимость интеграла означает, что
$$\forall \alpha \in \Omega, \quad \forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi \in (b'; b) \longrightarrow \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| < \varepsilon;$$
при этом $b' = b'(\alpha, \varepsilon)$. Если $b$ конечно и не является особенностью, т.е. интеграл при некоторых $\alpha \in \Omega$ — собственный, то мы имеем дело с частным случаем несобственного интеграла с особенностью $b$. Аналогично можно определить интеграл с особенностью в левом конце $a$ ($a$ — конечно или $-\infty$): $I(\alpha) = \int_{a\leftarrow}^b f(x, \alpha)\,dx$. Сходимость его означает, что
$$\forall \alpha \in \Omega, \quad \forall \varepsilon > 0 \longrightarrow \exists a' \in (a; b) : \forall \xi \in (a; a') \longrightarrow \left|\int_{a\leftarrow}^\xi f(x, \alpha)\,dx\right| < \varepsilon;$$
при этом $a' = a'(\alpha, \varepsilon)$.

**Определение 24.1.** Несобственный интеграл
$$\int_a^{\to b} f(x, \alpha)\,dx$$
с особенностью $b$ сходится равномерно по $\alpha \in \Omega$, если
$$\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi \in (b'; b), \quad \forall \alpha \in \Omega \longrightarrow \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| < \varepsilon.$$
Несобственный интеграл $\int_{a\leftarrow}^b f(x, \alpha)\,dx$ с особенностью $a$ сходится равномерно по $\alpha \in \Omega$, если
$$\forall \varepsilon > 0 \longrightarrow \exists a' \in (a; b) : \forall \xi \in (a; a'), \quad \forall \alpha \in \Omega \longrightarrow \left|\int_{a\leftarrow}^\xi f(x, \alpha)\,dx\right| < \varepsilon.$$

Равномерная сходимость по $\alpha \in \Omega$ отличается от сходимости для любого $\alpha \in \Omega$ тем, что $b' = b'(\varepsilon)$ (соответственно $a' = a'(\varepsilon)$); $b'$ (или $a'$) можно выбрать не зависящим от $\alpha \in \Omega$.

Теоремы 24.1–24.3 переносятся на случай несобственного интеграла при дополнительных условиях равномерной сходимости некоторых интегралов.

**Теорема 24.4 (непрерывность по параметру).** *Пусть функция двух переменных $f(x, \alpha)$ непрерывна на множестве*
$$X = \{(x, \alpha) : a \le x < b, \quad A \le \alpha \le B\},$$
*где $b$ — конечно или $+\infty$, причём интеграл*
$$I(\alpha) = \int_a^{\to b} f(x, \alpha)\,dx$$
*сходится равномерно по $\alpha \in [A; B]$. Тогда функция $I(\alpha)$ непрерывна на отрезке $[A; B]$.*

$\square$ Зафиксируем $\varepsilon > 0$. Из равномерной сходимости интеграла следует, что $\exists b' \in (a; b)$: $\forall \xi \in (b'; b)$, $\forall \alpha \in [A; B] \longrightarrow \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| < \frac{\varepsilon}{3}$. Зафиксируем одно такое значение $\xi$ (см. рис. 24.2). По теореме 24.1 собственный интеграл $\int_a^\xi f(x, \alpha)\,dx$ — непрерывная функция от $\alpha$ на отрезке $[A; B]$. Тогда эта функция равномерно непрерывна на $[A; B]$ и
$$\exists \delta > 0 : \forall \alpha, \alpha + t \in [A; B], \quad |t| < \delta \longrightarrow \left|\int_a^\xi f(x, \alpha + t)\,dx - \int_a^\xi f(x, \alpha)\,dx\right| < \frac{\varepsilon}{3}.$$

<!-- figure: page=250, bbox=[460, 530, 615, 870], file=fig_24_2.png -->
> ![[fig_24_2.png]]
> *Рис. 24.2*

Окончательно имеем
$$\forall \varepsilon > 0 \longrightarrow \exists \delta > 0 : \forall \alpha, \alpha + t \in [A; B], \quad |t| < \delta \longrightarrow$$
$$\longrightarrow |I(\alpha + t) - I(\alpha)| = \left|\int_a^{\to b} f(x, \alpha + t)\,dx - \int_a^{\to b} f(x, \alpha)\,dx\right| =$$
$$= \left|\int_a^\xi f(x, \alpha + t)\,dx + \int_\xi^{\to b} f(x, \alpha + t)\,dx - \int_a^\xi f(x, \alpha)\,dx - \int_\xi^{\to b} f(x, \alpha)\,dx\right| \le$$
$$\le \left|\int_\alpha^\xi f(x, \alpha + t)\,dx - \int_\alpha^\xi f(x, \alpha)\,dx\right| + \left|\int_\xi^{\to b} f(x, \alpha + t)\,dx\right| + \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| < \frac{\varepsilon}{3} + \frac{\varepsilon}{3} + \frac{\varepsilon}{3} = \varepsilon;$$
значит, функция $I(\alpha)$ равномерно непрерывна на $[A; B]$. $\blacksquare$

**Теорема 24.5 (перестановка собственного и несобственного интегралов).** *В условиях теоремы 24.4*
$$\int_A^B \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha = \int_a^{\to b} \left\{\int_A^B f(x, \alpha)\,d\alpha\right\} dx \tag{24.1}$$
*(оба повторных интеграла существуют и равны).*

$\square$ По теореме 24.4 функция $I(\alpha) = \int_a^{\to b} f(x, \alpha)\,dx$ непрерывна на $[A; B]$. Поэтому повторный интеграл слева в (24.1) существует как собственный интеграл Римана. Далее, в силу равномерной сходимости интеграла $I(\alpha)$
$$\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi \in (b'; b), \quad \forall \alpha \in [A; B] \longrightarrow \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| < \frac{\varepsilon}{B - A}.$$
При фиксированном $\xi \in (b'; b)$ применим теорему 24.2 (см. рис. 24.2):
$$\int_A^B \left\{\int_a^\xi f(x, \alpha)\,dx\right\} d\alpha = \int_a^\xi \left\{\int_A^B f(x, \alpha)\,d\alpha\right\} dx. \tag{24.2}$$
Так как
$$\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b)\text{: } \forall \xi \in (b'; b) \longrightarrow$$
$$\longrightarrow \left|\int_A^B \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha - \int_A^B \left\{\int_a^\xi f(x, \alpha)\,dx\right\} d\alpha\right| =$$
$$= \left|\int_A^B \left\{\int_\xi^{\to b} f(x, \alpha)\,dx\right\} d\alpha\right| \le \int_A^B \frac{\varepsilon}{B - A}\,d\alpha = \varepsilon,$$
то существует
$$\lim_{\xi \to b - 0} \int_A^B \left\{\int_a^\xi f(x, \alpha)\,dx\right\} d\alpha = \int_A^B \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha.$$
В силу (24.2) существует
$$\lim_{\xi \to b - 0} \int_a^\xi \left\{\int_A^B f(x, \alpha)\,d\alpha\right\} dx = \int_A^B \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha.$$
Это значит, что существует повторный интеграл справа в (24.1), и равенство (24.1) выполняется. $\blacksquare$

**Теорема 24.6 (дифференцирование по параметру).** *Пусть функция двух переменных $f(x, \alpha)$ непрерывна на множестве*
$$X = \{(x, \alpha) : a \le x < b, \quad A \le \alpha \le B\},$$
*где $b$ — конечно или $+\infty$, вместе со своей частной производной $\frac{\partial f}{\partial \alpha}(x, \alpha)$ (имеется в виду, что $\frac{\partial f}{\partial \alpha}$ продолжается с $\operatorname{int} X$ на $X$ до функции, непрерывной на $X$). Пусть далее $\int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx$ сходится равномерно по $\alpha \in [A; B]$, а интеграл $I(\alpha) = \int_a^{\to b} f(x, \alpha)\,dx$ сходится при $\alpha = A$. Тогда интеграл $I(\alpha)$ сходится при всех $\alpha \in [A; B]$; при этом функция $I(\alpha)$ непрерывно дифференцируема на $[A; B]$ и для всех $\alpha \in [A; B]$ выполняется равенство $I'(\alpha) = \int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx$ (в точках $A$ и $B$ производная односторонняя), т.е.*
$$\frac{d}{d\alpha}\left(\int_a^{\to b} f(x, \alpha)\,dx\right) = \int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx.$$

$\square$ По теореме 24.5, применённой к непрерывной функции $\frac{\partial f}{\partial \alpha}$ на множестве $X_\alpha = \{(x, \xi)$: $a \le x < b$, $A \le \xi \le \alpha\}$, $A \le \alpha \le B$, имеем при всех $\alpha \in [A; B]$ (см. также рис. 24.1):
$$\int_A^\alpha \left\{\int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \xi)\,dx\right\} d\xi = \int_a^{\to b} \left\{\int_A^\alpha \frac{\partial f}{\partial \alpha}(x, \xi)\,d\xi\right\} dx =$$
$$= \int_a^{\to b} (f(x, \alpha) - f(x, A))\,dx = \int_a^{\to b} f(x, \alpha)\,dx + C,$$
где $C = -\int_a^{\to b} f(x, A)\,dx$ (здесь применены формула Ньютона–Лейбница к функции $\frac{\partial f}{\partial \alpha}(x, \xi)$ на отрезке $A \le \xi \le \alpha$ и сходимость $I(\alpha)$ при $\alpha = A$). В частности, отсюда следует сходимость $I(\alpha)$ при всех $\alpha \in [A; B]$. Так как функция $\frac{\partial f}{\partial \alpha}$ непрерывна на множестве $X$ и $\int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \xi)\,dx$ сходится равномерно по $\xi \in [A; B]$, то по теореме 24.4 функция $g(\xi) = \int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \xi)\,dx$ непрерывна на $[A; B]$. Тогда функция $\Phi(\alpha) = \int_A^\alpha g(\xi)\,d\xi$ непрерывно дифференцируема на $[A; B]$ и $\Phi'(\alpha) = g(\alpha) = \int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \alpha)\,dx$, $A \le \alpha \le B$. С другой стороны, по только что доказанному
$$\Phi'(\alpha) = \frac{d}{d\alpha}\left(\int_A^\alpha \left\{\int_a^{\to b} \frac{\partial f}{\partial \alpha}(x, \xi)\,dx\right\} d\xi\right) =$$
$$= \frac{d}{d\alpha}\left(\int_a^{\to b} f(x, \alpha)\,dx + C\right) = I'(\alpha), \quad A \le \alpha \le B.$$
Нужное равенство получено. Этим автоматически установлена непрерывная дифференцируемость функции $I(\alpha)$ на $[A; B]$. $\blacksquare$

Теоремы 24.4–24.6 сохраняются вместе с доказательствами для несобственных интегралов с особенностью в левом конце $a$ промежутка интегрирования.

**Теорема 24.7 (перестановка двух несобственных интегралов).** *Пусть функция двух переменных $f(x, \alpha)$ непрерывна и неотрицательна на множестве $X = \{(x, \alpha)$: $a \le x < b$, $A \le \alpha < B\}$, где $b$ и $B$ конечны или равны $+\infty$, причём $\int_a^{\to b} f(x, \alpha)\,dx$ сходится равномерно по $\alpha \in [A; B']$ для любого $B' \in (A; B)$, а $\int_A^{\to B} f(x, \alpha)\,d\alpha$ сходится равномерно по $x \in [a; b']$ для любого $b' \in (a; b)$. Тогда*
$$\int_A^{\to B} \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha = \int_a^{\to b} \left\{\int_A^{\to B} f(x, \alpha)\,d\alpha\right\} dx \tag{24.3}$$
*(если один из повторных интегралов сходится, то сходится и другой, и они равны).*

$\square$ Так как $x$ и $\alpha$ здесь равноправны, то для определённости будем считать, что сходится правый повторный интеграл в (24.3). Но $\int_a^{\to b} f(x, \alpha)\,dx$ сходится равномерно по $\alpha \in [A; B']$ для любого $B' \in (A; B)$, поэтому по теореме 24.5
$$\int_A^{B'} \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha = \int_a^{\to b} \left\{\int_A^{B'} f(x, \alpha)\,d\alpha\right\} dx. \tag{24.4}$$
В силу неотрицательности функции $f$ повторный интеграл справа в (24.4) не превосходит повторного интеграла справа в (24.3), поэтому
$$g(B') \equiv \int_A^{B'} \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha \le \int_a^{\to b} \left\{\int_A^{\to B} f(x, \alpha)\,d\alpha\right\} dx$$
при всех $B' \in (A; B)$.

Но функция $g(B')$ возрастает на $(A; B)$ и в силу только что доказанного ограничена сверху; поэтому существует конечный $\lim_{B' \to B - 0} g(B')$, т.е. сходится повторный интеграл слева в (24.3), и
$$\int_A^{\to B} \left\{\int_a^{\to b} f(x, \alpha)\,dx\right\} d\alpha \le \int_a^{\to b} \left\{\int_A^{\to B} f(x, \alpha)\,d\alpha\right\} dx.$$
Так как оба повторных интеграла сходятся, то, поменяв местами $x$ и $\alpha$, повторим все рассуждения. Последнее неравенство будет доказано в другую сторону, т.е. получим равенство (24.3). $\blacksquare$

**Замечание.** Отсюда следует также, что если один из повторных интегралов в (24.3) расходится, т.е. в силу неотрицательности $f$ равен $+\infty$, то другой также равен $+\infty$; теорема 24.7 формально сохраняется и в этом случае.

Применение теоремы 24.7 на практике всегда довольно громоздко, поэтому она приведена в упрощённом варианте — для неотрицательной функции $f$.

Теорема 24.7 может быть применена при выводе интеграла Пуассона $\int_0^{+\infty} e^{-x^2}\,dx$, при выводе основного соотношения между интегралами Эйлера $B(p, q) = \frac{\Gamma(p)\cdot\Gamma(q)}{\Gamma(p+q)}$. Нам удалось в этих вопросах обойтись без неё.

Приведём некоторые признаки равномерной сходимости интегралов, аналогичные признакам с такими же названиями для равномерной сходимости рядов (см. § 2 гл. XVI). Эти признаки будут сформулированы и доказаны для несобственных интегралов с особенностями в правом конце промежутка интегрирования (в случае особенности в левом конце формулировки и доказательства теорем аналогичны).

**Теорема 24.8 (признак Вейерштрасса).** *Пусть при всех $\alpha \in \Omega$ функция $f(x, \alpha)$ как функция от $x$ интегрируема по Риману на любом отрезке $[a; b']$, где $a < b' < b$ ($b$ — конечно или $+\infty$), причём $\forall \alpha \in \Omega$, $\forall x \in [a; b) \longrightarrow |f(x, \alpha)| \le \varphi(x)$, где $\int_a^{\to b} \varphi(x)\,dx$ — сходящийся несобственный интеграл с единственной особенностью $b$. Тогда $\int_a^{\to b} f(x, \alpha)\,dx$ сходится равномерно по $\alpha \in \Omega$.*

$\square$ $\int_a^{\to b} f(x, \alpha)\,dx$ сходится абсолютно при всех $\alpha \in \Omega$ по признаку сравнения с $\int_a^{\to b} \varphi(x)\,dx$. Далее,
$$\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi \in (b'; b) \longrightarrow \int_\xi^{\to b} \varphi(x)\,dx < \varepsilon.$$
Тогда
$$\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi \in (b'; b), \quad \forall \alpha \in \Omega \longrightarrow$$
$$\longrightarrow \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| \le \int_\xi^{\to b} |f(x, \alpha)|\,dx \le \int_\xi^{\to b} \varphi(x)\,dx < \varepsilon;$$
значит, $\int_a^{\to b} f(x, \alpha)\,dx$ сходится равномерно по $\alpha \in \Omega$. $\blacksquare$

**Пример 24.4.** Исследовать равномерную сходимость $\int_0^{+\infty} e^{-\alpha x} \sin x\,dx$ по $\alpha \in [\alpha_0; +\infty]$, где $\alpha_0 > 0$.

$\square$ При всех $\alpha > 0$ интеграл абсолютно сходится по признаку сравнения сходимости, так как $|e^{-\alpha x} \sin x| \le e^{-\alpha x}$ при всех $x$, а $\int_0^{+\infty} e^{-\alpha x}\,dx$ сходится.

На луче $[\alpha_0; +\infty)$, где $\alpha_0 > 0$, оценка продолжается до не зависящей от $\alpha$: $|e^{-\alpha x} \sin x| \le e^{-\alpha_0 x}$. Так как $\int_0^{+\infty} e^{-\alpha_0 x}\,dx$ сходится, то $\int_0^{+\infty} e^{-\alpha x} \sin x\,dx$ сходится равномерно по $\alpha \in [\alpha_0; +\infty)$ по признаку Вейерштрасса. $\blacksquare$

**Пример 24.5.** Доказать, что $\int_0^{+\infty} e^{-\alpha x} \sin x\,dx$ сходится неравномерно по $\alpha \in (0; +\infty)$.

$\square$ Воспользуемся отрицанием определения равномерной сходимости:
$$\exists \varepsilon > 0 : \forall b' \in (0; +\infty) \longrightarrow \exists \xi \in (b'; +\infty),$$
$$\exists \alpha > 0 : \left|\int_\xi^{+\infty} e^{-\alpha x} \sin x\,dx\right| \ge \varepsilon.$$
Так как
$$\int_\xi^{+\infty} e^{-\alpha x} \sin x\,dx = \left.\frac{e^{-\alpha x}(-\alpha \sin x - \cos x)}{\alpha^2 + 1}\right|_\xi^{+\infty} = \frac{e^{-\alpha\xi}(\alpha \sin \xi + \cos \xi)}{\alpha^2 + 1}$$
(мы воспользовались результатом примера 8.1, а также тем, что $\lim_{x \to +\infty} e^{-\alpha x} = 0$), то при $\xi = 2\pi n$, $\alpha = \frac{1}{2\pi n}$, $n \in \mathbb{N}$, имеем
$$\left|\int_\xi^{+\infty} e^{-\alpha x} \sin x\,dx\right| = \frac{e^{-1}}{1 + \frac{1}{(2\pi n)^2}} \ge \frac{e^{-1}}{1 + \frac{1}{4\pi^2}} = \varepsilon.$$
Итак, $\exists \varepsilon > 0$: $\forall b' > 0 \longrightarrow \exists \xi = 2\pi n > b'$, $\exists \alpha = \frac{1}{2\pi n} > 0$: $\left|\int_\xi^{+\infty} e^{-\alpha x} \sin x\,dx\right| \ge \varepsilon$. Интеграл не является равномерно сходящимся по $\alpha \in (0; +\infty)$. $\blacksquare$

**Теорема 24.9 (критерий Коши равномерной сходимости интегралов).** *Пусть при всех $\alpha \in \Omega$ функция $f(x, \alpha)$ как функция от $x$ интегрируема по Риману на любом отрезке $[a; b']$, где $a < b' < b$ ($b$ — конечно или $+\infty$). Тогда $\int_a^{\to b} f(x, \alpha)\,dx$ сходится равномерно по $\alpha \in \Omega \Longleftrightarrow$*
$$\Longleftrightarrow \forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi', \xi'' \in (b'; b), \forall \alpha \in \Omega \longrightarrow \left|\int_{\xi'}^{\xi''} f(x, \alpha)\,dx\right| < \varepsilon. \tag{24.5}$$

$\square$ $\Rightarrow$ Так как интеграл сходится равномерно, то
$$\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi', \xi'' \in (b'; b), \quad \forall \alpha \in \Omega \longrightarrow \left|\int_{\xi'}^{\to b} f(x, \alpha)\,dx\right| < \frac{\varepsilon}{2},$$
$$\left|\int_{\xi''}^{\to b} f(x, \alpha)\,dx\right| < \frac{\varepsilon}{2}.$$
Значит,
$$\left|\int_{\xi'}^{\xi''} f(x, \alpha)\,dx\right| \le \left|\int_{\xi'}^{\to b}\right| + \left|\int_{\xi''}^{\to b}\right| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon.$$

$\Leftarrow$ Пусть $\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b)$: $\forall \xi', \xi'' \in (b'; b)$, $\forall \alpha \in \Omega \longrightarrow \left|\int_{\xi'}^{\xi''} f(x, \alpha)\,dx\right| < \varepsilon$. Тогда при всех $\alpha \in \Omega$ интеграл сходится по критерию Коши сходимости несобственного интеграла (теорема 13.6). Переходя в (24.5) к пределу при $\xi'' \to b - 0$, получим
$$\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b) : \forall \xi' \in (b'; b), \quad \forall \alpha \in \Omega \longrightarrow \left|\int_{\xi'}^{\to b} f(x, \alpha)\,dx\right| \le \varepsilon,$$
т.е. интеграл сходится равномерно по $\alpha \in \Omega$. $\blacksquare$

**Пример 24.6.** Доказать, что $\int_0^{+\infty} e^{-\alpha x} \sin x\,dx$ сходится неравномерно по $\alpha \in (0; +\infty)$, применяя теорему 24.9.

$\square$ Воспользуемся отрицанием условия критерия Коши равномерной сходимости несобственного интеграла:
$$\exists \varepsilon > 0 : \forall b' \in (0; +\infty) \longrightarrow \exists \xi', \xi'' \in (b'; +\infty), \quad \exists \alpha > 0 : \left|\int_{\xi'}^{\xi''} e^{-\alpha x} \sin x\,dx\right| \ge \varepsilon.$$
Возьмём $\xi' = 2\pi n$, $\xi'' = 2\pi n + \pi$, $\alpha = \frac{1}{2\pi n + \pi}$, $n \in \mathbb{N}$. Так как на отрезке $[\xi'; \xi'']$ выполняются неравенства $\alpha x \le \alpha \xi'' = 1$, $\sin x \ge 0$, то
$$\left|\int_{\xi'}^{\xi''} e^{-\alpha x} \sin x\,dx\right| = \int_{\xi'}^{\xi''} e^{-\alpha x} \sin x\,dx \ge e^{-1} \int_{2\pi n}^{2\pi n + \pi} \sin x\,dx = 2e^{-1}.$$
Итак,
$$\exists \varepsilon = 2e^{-1} > 0 : \forall b' > 0 \longrightarrow \exists \xi' = 2\pi n > b', \ \exists \xi'' = 2\pi n + \pi > b', \ \exists \alpha = \frac{1}{2\pi n + \pi} > 0 :$$
$$\left|\int_{\xi'}^{\xi''} e^{-\alpha x} \sin x\,dx\right| \ge \varepsilon.$$
Интеграл не является равномерно сходящимся по $\alpha \in (0; +\infty)$ по критерию Коши. $\blacksquare$

Приведём ещё один критерий равномерной сходимости интеграла, который фактически является переформулировкой определения.

**Лемма 24.1.** *$\int_a^{\to b} f(x, \alpha)\,dx$ равномерно сходится по $\alpha \in \Omega \Longleftrightarrow \lim_{\xi \to b - 0} \sup_{\alpha \in \Omega} \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| = 0$.*

$\square$ $\Rightarrow$ Из определения равномерной сходимости следует, что $\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b)$: $\forall \xi \in (b'; b) \longrightarrow \sup_{\alpha \in \Omega} \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| \le \varepsilon$; значит, предел этого выражения при $\xi \to b - 0$ равен $0$.

$\Leftarrow$ Если $\forall \varepsilon > 0 \longrightarrow \exists b' \in (a; b)$: $\forall \xi \in (b', b) \longrightarrow \sup_{\alpha \in \Omega} \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| < \varepsilon$, то $\forall \alpha \in \Omega \longrightarrow \left|\int_\xi^{\to b} f(x, \alpha)\,dx\right| < \varepsilon$, следовательно, интеграл сходится равномерно по $\alpha \in \Omega$. $\blacksquare$

**Пример 24.7.** Напомним, что $\int_1^{+\infty} \frac{dx}{x^\alpha}$ сходится $\Longleftrightarrow \alpha > 1$ (пример 13.1). Будет ли эта сходимость равномерной по $\alpha \in (1; +\infty)$?

$\square$ Так как при $\alpha > \alpha_0 > 1$ выполняются неравенства $0 < \frac{1}{x^\alpha} \le \frac{1}{x^{\alpha_0}}$, а $\int_1^{+\infty} \frac{dx}{x^{\alpha_0}}$ сходится, то наш интеграл сходится равномерно по $\alpha \in [\alpha_0; +\infty)$ по признаку Вейерштрасса. А вот по $\alpha \in (1; +\infty)$ сходимость неравномерна. В самом деле,
$$\sup_{\alpha > 1} \left|\int_\xi^{+\infty} \frac{dx}{x^\alpha}\right| = \sup_{\alpha > 1} \left.\frac{x^{-\alpha+1}}{-\alpha+1}\right|_\xi^{+\infty} = \sup_{\alpha > 1} \frac{1}{(\alpha - 1)\xi^{\alpha - 1}} = +\infty$$
при любом фиксированном $\xi > 1$, так как при $\alpha$, очень близких к $1$, последнее выражение может принимать сколь угодно большие положительные значения. Поэтому сходимость интеграла по $\alpha > 1$ неравномерна. $\blacksquare$

**Теорема 24.10 (признак Дирихле).** *Пусть для каждого $\alpha \in \Omega$ функция $f(x, \alpha)$ как функция от $x$ непрерывна на $[a; b)$, где $b$ конечно или $+\infty$, а функция $g(x, \alpha)$ как функция от $x$ непрерывно дифференцируема на $[a; b)$, причём:*
1) *$\exists M > 0$: $\forall x \in [a; b)$, $\forall \alpha \in \Omega \longrightarrow \left|\int_a^x f(t, \alpha)\,dt\right| \le M$ (т.е. первообразная $F(x, \alpha) = \int_a^x f(t, \alpha)\,dt$ ограничена на $[a; b)$ равномерно по $\alpha \in \Omega$);*
2) *$\frac{\partial g}{\partial x}(x, \alpha) \le 0$ при $x \in (a; b)$ (т.е. для каждого $\alpha \in \Omega$ функция $g(x, \alpha)$ как функция от $x$ убывает на $(a; b)$);*
3) *$\forall x \in (a; b)$, $\forall \alpha \in \Omega \longrightarrow |g(x, \alpha)| \le p(x)$, где $\lim_{x \to b - 0} p(x) = 0$ (это можно сформулировать так: $\lim_{x \to b - 0} g(x, \alpha) = 0$ равномерно по $\alpha \in \Omega$).*

*Тогда $\int_a^{\to b} f(x, \alpha)g(x, \alpha)\,dx$ сходится равномерно по $\alpha \in \Omega$.*

$\square$ Доказательство дословно повторяет доказательство теоремы 13.11 (признака Дирихле сходимости несобственных интегралов), только функции $f$, $F$, $g$ и $g' = \frac{\partial g}{\partial x}$ приобретают второй аргумент $\alpha$, применяется неравенство $|g(x, \alpha)| \le p(x)$ и все оценки выполняются $\forall \alpha \in \Omega$. $\blacksquare$

**Пример 24.8.** Доказать, что интеграл $\int_1^{+\infty} \frac{e^{-\alpha x} \sin x}{x}\,dx$ сходится равномерно по $\alpha \in [0; +\infty)$.

$\square$ Функция $f(x, \alpha) = \sin x$ не зависит от $\alpha$ и имеет ограниченную первообразную $-\cos x$. Функция $g(x, \alpha) = \frac{1}{xe^{\alpha x}}$ как функция от $x$ убывает на $(1; +\infty)$ при любом $\alpha \ge 0$, при этом $0 < g(x, \alpha) \le \frac{1}{x}$ при всех $\alpha \ge 0$, $x \ge 1$, а $\lim_{x \to +\infty} \frac{1}{x} = 0$. Интеграл сходится равномерно по $\alpha \in [0; +\infty)$ по признаку Дирихле. $\blacksquare$

## § 3. Вычисление интегралов

Изложенная выше теория позволяет вычислять некоторые определённые (собственные или несобственные) интегралы не вычисляя первообразные, а при помощи перестановки двух интегралов или дифференцирования по параметру. Эти приёмы требуют аккуратного обоснования соответствующих переходов, т.е. аккуратной проверки выполнения условий теорем 24.1–24.7.

**Пример 24.9.** Вычислить $\int_0^{+\infty} \frac{e^{-ax} - e^{-bx}}{x}\,dx$ ($a, b > 0$).

$\square$ Заметим, что $\int_0^{+\infty} \frac{e^{-ax} - e^{-bx}}{x}\,dx = \int_0^{+\infty} dx \int_a^b e^{-x\alpha}\,d\alpha$. Поменяем порядок интегрирования:
$$\int_0^{+\infty} dx \int_a^b e^{-x\alpha}\,d\alpha = \int_a^b d\alpha \int_0^{+\infty} e^{-x\alpha}\,dx.$$
Для оправдания перестановки двух интегралов нужно доказать, что $\int_0^{+\infty} e^{-x\alpha}\,dx$ сходится равномерно по $\alpha \in [a; b]$ (теорема 24.5). Это следует из признака Вейерштрасса, так как при всех $x \ge 0$ имеет место неравенство $|e^{-\alpha x}| \le e^{-ax}$, а $\int_0^{+\infty} e^{-ax}\,dx$ сходится (мы считаем, что $a < b$). Продолжая цепочку равенств, получим
$$\int_0^{+\infty} \frac{e^{-ax} - e^{-bx}}{x}\,dx = \int_a^b \left.\left(\frac{e^{-x\alpha}}{-\alpha}\right)\right|_0^{+\infty} = \int_a^b \frac{d\alpha}{\alpha} = \ln \frac{b}{a}.$$
Если $a > b$, то исходный интеграл и выражение $\ln \frac{b}{a}$ сменят знак при замене $a$ на $b$ и равенство между ними сохранится, при $a = b$ это равенство также выполнено. $\blacksquare$

**Пример 24.10.** Вычислить $I(\alpha) = \int_0^{+\infty} \frac{e^{-\alpha x} \sin x}{x}\,dx$, $\alpha \ge 0$.

$\square$ Из примера 24.8 следует, что $\int_1^{+\infty} \frac{e^{-\alpha x} \sin x}{x}\,dx$ сходится равномерно по $\alpha \ge 0$, поэтому функция
$$I_1(\alpha) = \int_1^{+\infty} \frac{e^{-\alpha x} \sin x}{x}\,dx$$
непрерывна на любом отрезке $[0; B]$, $B > 0$ (теорема 24.4). Далее,
$$I_2(\alpha) = \int_0^1 \frac{e^{-\alpha x} \sin x}{x}\,dx$$
— собственный интеграл при всех $\alpha$. Для применения теоремы 24.1 и доказательства того, что функция $I_2(\alpha)$ непрерывна на любом отрезке $[0; B]$, $B > 0$, нужно обратить внимание на то, что функция двух переменных
$$f(x, \alpha) = \begin{cases} \frac{e^{-\alpha x} \sin x}{x}, & \text{если } x \ne 0, \\ 1, & \text{если } x = 0 \end{cases}$$
непрерывна на прямоугольнике $X = \{(x, \alpha)$: $0 \le x \le 1$, $0 \le \alpha \le B\}$. Это следует из того, что функция
$$g(x) = \begin{cases} \frac{\sin x}{x}, & \text{если } x \ne 0, \\ 1, & \text{если } x = 0 \end{cases}$$
непрерывна на $[0; 1]$ и поэтому как функция двух переменных непрерывна на $X$, а $f(x, \alpha) = e^{-\alpha x} g(x)$. Обоснование непрерывности $f(x, \alpha)$ как функции двух переменных на $X$ нужно для строгости изложения.

Итак, функция $I_2(\alpha)$, а значит, и функция $I(\alpha) = I_1(\alpha) + I_2(\alpha)$ непрерывны на любом отрезке $[0; B]$, $B > 0$. Так как $B$ — произвольное, то функция $I(\alpha)$ непрерывна на $[0; +\infty)$. Далее, дифференцируя по параметру интеграл $I(\alpha)$, получим
$$I'(\alpha) = -\int_0^{+\infty} e^{-\alpha x} \sin x\,dx. \tag{24.6}$$
Для обоснования возможности применения теоремы 24.6 нужно заметить, что последний интеграл сходится равномерно по $\alpha \in [\alpha_0; +\infty)$ для любого $\alpha_0 > 0$ (пример 24.4). Поэтому по теореме 24.6 равенство (24.6) выполняется при $\alpha \in [\alpha_0; \alpha_1]$, где $0 < \alpha_0 < \alpha_1$. Но любую точку $\alpha > 0$ можно поместить в интервал $(\alpha_0; \alpha_1)$, где $0 < \alpha_0 < \alpha_1$, поэтому равенство (24.6) выполняется при всех $\alpha > 0$. Из результата примера 8.1 следует, что
$$I'(\alpha) = \left.\frac{e^{-\alpha x}(\alpha \sin x + \cos x)}{\alpha^2 + 1}\right|_0^{+\infty} = -\frac{1}{\alpha^2 + 1}, \quad \alpha > 0,$$
поэтому $I(\alpha) = -\arctg \alpha + C$, $\alpha > 0$. Для нахождения $C$ заметим, что $|I(\alpha)| \le \int_0^{+\infty} e^{-\alpha x}\,dx = \frac{1}{\alpha} \to 0$ при $\alpha \to +\infty$, поэтому $C = \frac{\pi}{2}$. Итак, $I(\alpha) = \frac{\pi}{2} - \arctg \alpha = \arcctg \alpha$, $\alpha > 0$. В силу непрерывности функций $I(\alpha)$ и $\arcctg \alpha$ на $[0; +\infty)$, равенство имеет место при всех $\alpha \ge 0$, т.е. $I(\alpha) = \arcctg \alpha$, $\alpha \ge 0$. $\blacksquare$

**Следствие 1.** *$I(0) = \int_0^{+\infty} \frac{\sin x}{x}\,dx = \frac{\pi}{2}$. Этот интеграл называется интегралом Дирихле.*

**Следствие 2.** *Рассмотрим интеграл $J(\beta) = \int_0^{+\infty} \frac{\sin \beta x}{x}\,dx$. При $\beta > 0$ заменой $\beta x = t$ интеграл сводится к $\int_0^{+\infty} \frac{\sin t}{t}\,dt = \frac{\pi}{2}$. При остальных $\beta$ нужно воспользоваться нечётностью функции $J(\beta)$. Итак,*
$$\int_0^{+\infty} \frac{\sin \beta x}{x}\,dx = \frac{\pi}{2}\operatorname{sign}\beta = \begin{cases} \frac{\pi}{2}, & \text{если } \beta > 0, \\ 0, & \text{если } \beta = 0, \\ -\frac{\pi}{2}, & \text{если } \beta < 0. \end{cases}$$

**Пример 24.11.** Доказать, что $\int_0^{+\infty} \frac{\sin \beta x}{x}\,dx$ сходится неравномерно по $\beta \in (0; +\infty)$.

$\square$ Если бы интеграл этот сходился равномерно по $\beta \in (0; +\infty)$, то он сходился бы равномерно и по $\beta \in [0; +\infty)$, так как при $\beta = 0$ он сходится, а если интеграл сходится равномерно по $\beta \in \Omega$ и сходится при $\beta = \beta_0$, то он сходится равномерно по $\beta \in \Omega \cup \{\beta_0\}$ (аналогично следствию из леммы 16.3). Но если интеграл $J(\beta)$ сходится равномерно по $\beta \in [0; B]$, то функция $J(\beta)$ непрерывна на $[0; B]$ (теорема 24.4), а это не так: $J(\beta) = \frac{\pi}{2}\operatorname{sign}\beta$. Мы получили косвенное доказательство неравномерной сходимости интеграла $J(\beta)$ по $\beta \in (0; +\infty)$. Непосредственное доказательство можно получить рассмотрением $\sup_{\beta > 0} \left|\int_\xi^{+\infty} \frac{\sin \beta x}{x}\,dx\right|$. Заметим, что для строгости рассуждений нужно проверить, что функция
$$f(x, \beta) = \begin{cases} \frac{\sin \beta x}{x}, & \text{если } x \ne 0, \\ \beta, & \text{если } x = 0 \end{cases}$$
непрерывна на множестве $X = \{(x, \beta)$: $x \ge 0$, $0 \le \beta \le B\}$. $\blacksquare$

**Пример 24.12.** Вычислить $\int_0^{+\infty} \frac{x^\alpha \cdot \ln x}{x^2 + 1}$, $|\alpha| < 1$.

$\square$ После замены $x^2 = t$ интеграл примет вид
$$\int_0^{+\infty} \frac{t^{\alpha/2} \ln\sqrt{t}}{1 + t} \cdot \frac{dt}{2\sqrt{t}} = \frac{1}{4} I\left(\frac{\alpha - 1}{2}\right), \tag{24.7}$$
где $I(p) = \int_0^{+\infty} \frac{t^p \ln t}{1 + t}\,dt$, $p = \frac{\alpha - 1}{2} \in (-1; 0)$.

На основании признаков сравнения сходимости знакопостоянных интегралов и примеров 13.9 и 13.10 легко видеть, что при $p \in (-1; 0)$ сходятся
$$I_1(p) = \int_{0\leftarrow}^1 \frac{t^p \ln t}{1 + t}\,dt \quad \text{и} \quad I_2(p) = \int_1^{+\infty} \frac{t^p \ln t}{1 + t}\,dt.$$
Отметим, что
$$J(p) = \int_0^{+\infty} \frac{t^p}{1 + t}\,dt = B(p + 1, -p) = -\frac{\pi}{\sin \pi p} \tag{24.8}$$
(см. (22.15) и теорему 22.13). При этом
$$J(p) = J_1(p) + J_2(p), \quad J_1(p) = \int_{0\leftarrow}^1 \frac{t^p}{1 + t}\,dt, \quad J_2(p) = \int_1^{+\infty} \frac{t^p}{1 + t}\,dt.$$
Интегралы $I_1(p)$ и $I_2(p)$ являются формально продифференцированными по $p$ по отношению к интегралам $J_1(p)$ и $J_2(p)$. Если $p_1$ и $p_2$ — такие числа, что $-1 < p_1 < p_2 < 0$, то интегралы $I_1(p)$ и $I_2(p)$ сходятся равномерно на $[p_1, p_2]$ по признаку Вейерштрасса, так как при $p_1 \le p \le p_2$
$$\left|\frac{t^p \ln t}{1 + t}\right| < \frac{t^{p_1}}{1 + t} |\ln t|, \quad 0 < t < 1;$$
$$\left|\frac{t^p \ln t}{1 + t}\right| < \frac{t^{p_2} \ln t}{1 + t}, \quad t > 1,$$
а интегралы $I_1(p_1)$ и $I_2(p_2)$ сходятся.

По теореме 24.6 $J'(p) = J_1'(p) + J_2'(p) = I_1(p) + I_2(p) = I(p)$ при $p \in [p_1; p_2]$. А так как любое число $p \in (-1; 0)$ можно заключить в некоторый отрезок $[p_1; p_2] \subset (-1; 0)$, то равенство $I(p) = J'(p)$ верно при всех $p \in (-1; 0)$.

Из (24.8) следует, что $I(p) = \frac{\pi^2 \cos \pi p}{\sin^2 \pi p}$ при $p \in (-1; 0)$, а из (24.7) искомый интеграл равен $\frac{\pi^2 \sin \frac{\pi\alpha}{2}}{4\cos^2 \frac{\pi\alpha}{2}}$, $-1 < \alpha < 1$. $\blacksquare$

### Упражнения к главе XXIV

24.1. Доказать, что функция $\Gamma(p)$ непрерывна на $(0; +\infty)$ и в любой точке $p > 0$ имеет производные всех порядков, также непрерывные на $(0; +\infty)$, причём $\Gamma^{(k)}(p) = \int_0^{+\infty} x^{p-1} (\ln x)^k e^{-x}\,dx$, $k = 1, 2, 3, \ldots$

24.2. Сформулировать и доказать аналогичное утверждение для функции двух переменных $B(p, q)$, $p, q > 0$.

24.3. Исследовать равномерную сходимость интегралов:

а) $\int_{0\leftarrow}^1 \frac{dx}{x^\alpha}$ по $\alpha \in (-\infty; \alpha_0)$, $\alpha_0 < 1$ и по $\alpha \in (-\infty; 1)$;

б) $\int_2^{+\infty} \frac{dx}{x(\ln x)^\alpha}$ по $\alpha \in (\alpha_0; +\infty)$, $\alpha_0 > 1$ и по $\alpha \in (1; +\infty)$;

в) $\int_0^{+\infty} e^{-\alpha x^2}\,dx$ по $\alpha \in (\alpha_0; +\infty)$, $\alpha_0 > 0$ и по $\alpha \in (0; +\infty)$;

г) $\int_0^{+\infty} e^{-(x-\alpha)^2}\,dx$ по $\alpha \in (-\infty; \alpha_0)$, $\alpha_0 \in \mathbb{R}$ и по $\alpha \in (-\infty; +\infty)$;

д) $\int_0^{+\infty} \alpha e^{-\alpha x}\,dx$ по $\alpha \in (\alpha_0; +\infty)$, $\alpha_0 > 0$ и по $\alpha \in (0; +\infty)$;

е) $\int_0^{+\infty} \frac{\sin \alpha x}{x}\,dx$ по $\alpha \in (\alpha_0; +\infty)$, $\alpha_0 > 0$ и по $\alpha \in (0; +\infty)$ (во втором случае провести непосредственное, а не косвенное доказательство);

ж) $\int_1^{+\infty} \frac{\sin x}{x^\alpha}\,dx$ по $\alpha \in (\alpha_0; +\infty)$, $\alpha_0 > 0$ и по $\alpha \in (0; +\infty)$;

з) $\int_0^{+\infty} \frac{\sin x^2}{1 + x^\alpha}\,dx$ по $\alpha \in [0; +\infty)$.

24.4. Доказать признак Абеля равномерной сходимости интегралов. Пусть для каждого $\alpha \in \Omega$ функция $f(x, \alpha)$ как функция от $x$ непрерывна на $[a; b)$, где $b$ конечно или $+\infty$, а функция $g(x, \alpha)$ как функция от $x$ непрерывно дифференцируема на $[a; b)$, причём:
1) $\int_a^{\to b} f(x, \alpha)\,dx$ сходится равномерно по $\alpha \in \Omega$;
2) для каждого $\alpha \in \Omega$ функция $g(x, \alpha)$ как функция от $x$ монотонна на $(a; b)$;
3) $\exists C > 0$: $\forall x \in [a; b)$, $\forall \alpha \in \Omega \longrightarrow |g(x, \alpha)| \le C$ (т.е. функция $g$ ограничена на $[a; b)$ равномерно по $\alpha \in \Omega$).

Тогда $\int_a^{\to b} f(x, \alpha)g(x, \alpha)\,dx$ сходится равномерно по $\alpha \in \Omega$.

24.5. Доказать, что если функция $f$ непрерывна на $[a; b)$, где $b$ конечно или $+\infty$, и $\int_a^{\to b} f(x)\,dx$ сходится, то $\int_a^{\to b} e^{-\alpha x} f(x)\,dx$ сходится равномерно по $\alpha \in [0; +\infty)$ и $\lim_{\alpha \to +0} \int_a^{\to b} e^{-\alpha x} f(x)\,dx = \int_a^{\to b} f(x)\,dx$.

24.6. Применяя перестановку двух интегралов, вычислить:

а) $\int_0^1 \frac{x^a - x^b}{\ln x}\,dx$, $a, b > 0$;

б) $\int_0^{+\infty} \frac{e^{-ax} - e^{-bx}}{x}\sin \lambda x\,dx$, $a, b > 0$;

в) $\int_0^{+\infty} \frac{e^{-ax} - e^{-bx}}{x}\cos \lambda x\,dx$, $a, b > 0$;

г) $\int_0^{+\infty} \frac{\arctg ax - \arctg bx}{x}\,dx$, $a, b > 0$.

24.7. Применяя дифференцирование по параметру, вычислить:

а) интегралы из упражнения 24.6 б, в, г;

б) $\int_0^{\pi/2} \frac{\arctg(\alpha \tg x)}{\tg x}\,dx$;

в) $\int_0^{\pi/2} \ln(\alpha^2 - \sin^2 x)\,dx$, $\alpha \ge 1$;

г) $\int_0^1 \frac{\arctg \alpha x}{x\sqrt{1 - x^2}}\,dx$;

д) $\int_1^{+\infty} \frac{\arctg \alpha x}{x^2\sqrt{x^2 - 1}}\,dx$;

е) $\int_0^1 \frac{\ln(1 - \alpha^2 x^2)}{x\sqrt{1 - x^2}}\,dx$, $|\alpha| \le 1$.

24.8. Используя интеграл Дирихле, вычислить:

а) $\int_0^{+\infty} \frac{1 - \cos \alpha x}{x^2}\,dx$;

б) $\int_0^{+\infty} \frac{\sin x^2}{x}\,dx$;

в) $\int_0^{+\infty} \frac{\sin^2 x}{x^2}\,dx$;

г) $\int_0^{+\infty} \frac{\sin^3 x}{x^3}\,dx$;

д) $\int_0^{+\infty} \frac{\cos \alpha x - \cos \beta x}{x^2}\,dx$;

е) $\int_0^{+\infty} \frac{\sin^2 x \cos \alpha x}{x^2}\,dx$.

24.9. Используя интеграл Пуассона, вычислить:

а) $\int_{-\infty}^{+\infty} e^{-(\alpha x^2 + 2\beta x)}\,dx$, $\alpha > 0$;

б) $\int_0^{+\infty} \frac{e^{-\alpha x^2} - e^{-\beta x^2}}{x^2}\,dx$, $\alpha, \beta > 0$.

24.10. Вычислить интегралы Лапласа:
$$I(\alpha) = \int_0^{+\infty} \frac{\cos \alpha x}{1 + x^2}\,dx \quad \text{и} \quad J(\alpha) = \int_0^{+\infty} \frac{x \sin \alpha x}{1 + x^2}\,dx.$$

24.11. Вычислить
$$\int_0^{+\infty} \frac{\ln x}{\sqrt[3]{x}(x + 1)}\,dx$$
(применить дифференцирование по параметру в $\int_0^{+\infty} \frac{x^{p-1}}{1 + x}\,dx$, $0 < p < 1$).

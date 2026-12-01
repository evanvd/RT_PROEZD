# ГЛАВА XXVI. ЭЛЕМЕНТЫ ТЕОРИИ ОБОБЩЁННЫХ ФУНКЦИЙ

## § 1. Пространства $D$ и $D'$

**Определение 26.1.** Носителем функции $\varphi$, определённой при всех $x \in \mathbb{R}$, называется замыкание множества точек $\{x \in \mathbb{R} : \varphi(x) \ne 0\}$. Применяется обозначение $\operatorname{supp}\varphi$:
$$\operatorname{supp}\varphi = \overline{\{x \in \mathbb{R} : \varphi(x) \ne 0\}}.$$

**Определение 26.2.** Функция $\varphi$, определённая при всех $x \in \mathbb{R}$, называется финитной, если её носитель — ограниченное множество (иными словами, $\exists B > 0$: $\forall x, |x| \ge B \longrightarrow \varphi(x) = 0$).

**Определение 26.3.** Пространством $D$ называется множество финитных функций, бесконечно дифференцируемых в любой точке $x \in \mathbb{R}$.

Легко видеть, что множество $D$ является линейным пространством относительно операций сложения и умножения на действительное число.

**Пример 26.1.** Рассмотрим функцию-«шапочку»
$$\varphi(x) = \begin{cases} e^{-\frac{a^2}{a^2 - x^2}}, & \text{если } |x| < a, \; a > 0; \\ 0, & \text{если } |x| \ge a \end{cases}$$
(график такой функции изображён на рис. 26.1). Покажем, что $\varphi \in D$.

<!-- figure: page=287, bbox=[702, 290, 865, 722], file=fig_26_1.png -->
> ![[fig_26_1.png]]
> *Рис. 26.1*

$\square$ Достаточно показать, что функция эта бесконечно дифференцируема в точке $x = a$. Тогда в точке $x = -a$ она будет бесконечно дифференцируема в силу чётности (для доказательства можно применить лемму 4.4), остальные точки сомнений не вызывают.

Докажем сначала, что при любом $n = 1, 2, \ldots$
$$\lim_{x\to a-0} \frac{\varphi(x)}{(a - x)^n} = +0. \tag{26.1}$$
Для этого достаточно показать, что
$$\lim_{x\to a-0} \ln\frac{\varphi(x)}{(a - x)^n} = \lim_{x\to a-0} \left(-\frac{a^2}{a^2 - x^2} - n\ln(a - x)\right) = -\infty. \tag{26.2}$$
После замены переменной $t = a - x$ в пределе $\lim_{t\to+0} t\ln t = 0$ (пример 5.7) получим ($t \to +0$ при $x \to a - 0$; $t \ne 0$ при $x \ne a$): $\lim_{x\to a-0} (a - x)\ln(a - x) = 0$. Значит, $\lim_{x\to a-0} (a^2 - x^2)\ln(a - x) = 0$ и $\ln(a - x) = o\left(\frac{1}{a^2 - x^2}\right)$, $x \to a - 0$, поэтому
$$\lim_{x\to a-0} \left(-\frac{a^2}{a^2 - x^2} - n\ln(a - x)\right) = -\infty.$$
Но $\lim_{u\to-\infty} e^u = +0$; после замены $u = \ln\frac{\varphi(x)}{(a - x)^n}$ из $(26.2)$ получим $(26.1)$.

Так как $\lim_{x\to a-0} \varphi(x) = 0$, то функция $\varphi$ непрерывна в точке $a$. Далее, $\varphi'_-(a) = \lim_{t\to a-0} \frac{\varphi(t)}{t - a} = 0$ вследствие $(26.1)$. Так как $\varphi'_+(a) = 0$, то $\varphi'(a) = 0$. Выпишем значения $\varphi'(x)$ при $x > 0$:
$$\varphi'(x) = \begin{cases} -\frac{2xa^2}{(a^2 - x^2)^2}\varphi(x), & \text{если } x \in (0; a); \\ 0, & \text{если } x \ge a. \end{cases} \tag{26.3}$$
Покажем по индукции, что при $k = 1, 2, \ldots$
$$\varphi^{(k)}(x) = \begin{cases} \frac{P_k(x)}{(a^2 - x^2)^{2k}}\varphi(x), & \text{если } x \in (0; a); \\ 0, & \text{если } x \ge a, \end{cases} \tag{26.4}$$
где $P_k(x)$ — многочлен. При $k = 1$ утверждение уже доказано. Пусть оно верно для некоторого $k \in \mathbb{N}$, докажем его справедливость для следующего значения $k + 1$. При $x \in (0; a)$ имеем
$$\begin{aligned}
\varphi^{(k+1)}(x) &= (\varphi^{(k)}(x))' = \varphi'(x)\cdot\frac{P_k(x)}{(a^2 - x^2)^{2k}} + \\
&+ \varphi(x)\cdot\frac{(a^2 - x^2)^{2k}\cdot P'_k(x) + P_k(x)\cdot 2k(a^2 - x^2)^{2k-1}\cdot 2x}{(a^2 - x^2)^{4k}} = \varphi(x)\cdot\frac{P_{k+1}(x)}{(a^2 - x^2)^{2k+2}}
\end{aligned}$$
(здесь учтено $(26.3)$).

Далее,
$$(\varphi^{(k)})'_-(a) = \lim_{t\to a-0} \frac{\varphi^{(k)}(t) - \varphi^{(k)}(a)}{t - a} = \lim_{t\to a-0} \frac{\frac{P_k(t)\varphi(t)}{(a^2 - t^2)^{2k}} - 0}{t - a} = 0$$
вследствие $(26.1)$. Так как $(\varphi^{(k)})'_+(a) = 0$, то $\varphi^{(k+1)}(a) = 0$. Но $\varphi^{(k)}(x) = 0$ при $x > a$, поэтому равенство $(26.4)$ доказано. В частности, доказано, что $\varphi^{(k)}(a) = 0$ при всех $k = 1, 2, \ldots$ $\blacksquare$

**Определение 26.4.** Говорят, что последовательность функций $\varphi_n \in D$ сходится в $D$ к функции $\varphi \in D$, если при каждом $k = 0, 1, 2, \ldots$ последовательность $\varphi_n^{(k)}(x)$ равномерно сходится к $\varphi^{(k)}(x)$ на $(-\infty; +\infty)$ и все $\varphi_n(x)$ обращаются в нуль вне некоторого отрезка $[A; B]$.

**Пример 26.2.** Пусть $\varphi_0(x)$ — функция из примера 26.1 при фиксированном $a > 0$. Тогда последовательность $\varphi_n(x) = \frac{1}{n}\varphi_0(x)$ сходится к функции $\varphi(x) \equiv 0$ в пространстве $D$, так как все $\varphi_n(x) = 0$ при $|x| > a$ и при любом $k = 0, 1, 2, \ldots$ последовательность $\varphi_n^{(k)}(x) = \frac{1}{n}\varphi_0^{(k)}(x) \rightrightarrows 0$ на $(-\infty; +\infty)$.

До сих пор в нашем курсе сходимость в функциональных пространствах задавалась некоторой нормой ($\varphi_n \to \varphi$, если $\|\varphi_n - \varphi\| \to 0$). В пространстве $D$ можно ввести различные нормы (например, $\|\varphi\| = \max_{x\in\mathbb{R}} |\varphi(x)|$), но сходимость ни в одной из этих норм не соответствует сходимости в $D$ в смысле определения 26.4.

$\square$ В самом деле, рассмотрим последовательность функций $\varphi_n(x) = \frac{1}{n}\varphi(x, m)$, где функция $\varphi(x, a)$ определена в примере 26.1 ($m$ — фиксированное натуральное число). Как отмечалось в примере 26.2, $\varphi_n(x) \to 0$ в пространстве $D$. Если сходимость в $D$ соответствует сходимости в некоторой норме $\|\cdot\|$, то при фиксированном натуральном $m$ норма $\|\varphi_n\|$ стремится к нулю при $n \to \infty$. Во всяком случае найдётся номер $n_m$ такой, что $\|\varphi_{n_m}\| < \frac{1}{m}$, значит, $\|\varphi_{n_m}\| \to 0$ при $m \to \infty$. Но сходимость в $D$ соответствует сходимости в норме $\|\cdot\|$, поэтому $\varphi_{n_m} \to 0$ в пространстве $D$ при $m \to \infty$. Вспомним теперь, что $\operatorname{supp}\varphi_{n_m} = [-m; m]$, поэтому нет отрезка, вне которого все $\varphi_{n_m}(x)$ обращаются в нуль; это противоречит сходимости в $D$ последовательности $\varphi_{n_m}$. $\blacksquare$

Пространство $D$ обычно называют пространством основных функций.

**Определение 26.5.** Функция $f$, областью определения которой является пространство $D$, а множество значений принадлежит $\mathbb{R}$, называется линейным непрерывным функционалом на $D$, если
$$\forall \varphi_1, \varphi_2 \in D, \quad \forall \alpha, \beta \in \mathbb{R} \longrightarrow f(\alpha\varphi_1 + \beta\varphi_2) = \alpha f(\varphi_1) + \beta f(\varphi_2)$$
(линейность) и для любой последовательности $\varphi_n$, сходящейся к $\varphi$ в пространстве $D$, выполняется равенство $\lim_{n\to\infty} f(\varphi_n) = f(\varphi)$ (непрерывность).

В дальнейшем вместо записи $f(\varphi)$ будет применяться запись $(f, \varphi)$; например, $\lim_{n\to\infty} (f, \varphi_n) = (f, \varphi)$.

**Определение 26.6.** Обобщённой функцией называется любой линейный непрерывный функционал на пространстве $D$; множество всех обобщённых функций обозначается $D'$.

Легко видеть, что $D'$ — линейное пространство относительно операций сложения и умножения на действительное число. Если $f_1, f_2 \in D'$, $\alpha, \beta \in \mathbb{R}$, то $f = \alpha f_1 + \beta f_2 \in D'$ (это функционал такой, что $\forall \varphi \in D \longrightarrow (f, \varphi) = \alpha(f_1, \varphi) + \beta(f_2, \varphi)$; понятно, что этот функционал также линеен и непрерывен).

**Пример 26.3.** Функционал $\delta \in D'$ такой, что $(\delta, \varphi) = \varphi(0)$ для всех $\varphi \in D$, называется дельта-функцией. Если $a \in \mathbb{R}$, то функционал $\delta_a \in D'$ такой, что $(\delta_a, \varphi) = \varphi(a)$ для всех $\varphi \in D$, называется сдвинутой дельта-функцией. Покажем, что $\delta_a$ — линейный непрерывный функционал на $D$ ($\delta$ — частный случай $\delta_a$ при $a = 0$).

$\square$ Если $\varphi_1, \varphi_2 \in D$, $\alpha, \beta \in \mathbb{R}$, то
$$(\delta_a, \alpha\varphi_1 + \beta\varphi_2) = \alpha\varphi_1(a) + \beta\varphi_2(a) = \alpha(\delta_a, \varphi_1) + \beta(\delta_a, \varphi_2);$$
функционал линеен. Далее, если $\varphi_n \to \varphi$ в $D$, то $\varphi_n \rightrightarrows \varphi$ на $(-\infty; +\infty)$; следовательно, $(\delta_a, \varphi_n) = \varphi_n(a) \to \varphi(a) = (\delta_a, \varphi)$; функционал непрерывен. $\blacksquare$

Естественно возникает вопрос, почему линейные непрерывные функционалы на $D$ называются обобщёнными функциями и какие функции они обобщают.

**Определение 26.7.** Функции одной переменной, абсолютно интегрируемые на любом конечном отрезке, будем называть обычными функциями. Если $f$ — обычная функция, то функционал $\{f\}$ на $D$, действующий по формуле $(\{f\}, \varphi) = \int_{-\infty}^{+\infty} f(x)\varphi(x)\,dx$, $\varphi \in D$, называется регулярным функционалом, соответствующим функции $f$.

**Лемма 26.1.** *Если $f$ — обычная функция, то функционал $\{f\}$ определён на всём пространстве $D$ и является обобщённой функцией.*

$\square$ Пусть $\operatorname{supp}\varphi \subset [A; B]$. Так как функция $\varphi(x)$ ограничена на $[A; B]$ в силу своей непрерывности на этом отрезке, то
$$\exists M > 0 : \forall x \in [A; B] \longrightarrow |\varphi(x)| \le M \Rightarrow |f(x)\varphi(x)| \le M|f(x)|.$$
Так как $|f(x)| \in L_R[A, B]$, то по признаку сравнения сходимости также $|f(x)\varphi(x)| \in L_R[A, B]$. Но $\varphi(x) = 0$ при $x \notin [A; B]$, поэтому абсолютно сходится $\int_{-\infty}^{+\infty} f(x)\varphi(x)\,dx$, т.е. функционал $\{f\}$ определён на всём $D$. Линейность функционала очевидна, так как если $\varphi_1, \varphi_2 \in D$, $\alpha, \beta \in \mathbb{R}$, то $(\{f\}, \alpha\varphi_1 + \beta\varphi_2) = \int_{-\infty}^{+\infty} f(x)(\alpha\varphi_1(x) + \beta\varphi_2(x))\,dx = \alpha\int_{-\infty}^{+\infty} f(x)\varphi_1(x)\,dx + \beta\int_{-\infty}^{+\infty} f(x)\varphi_2(x)\,dx = \alpha(\{f\}, \varphi_1) + \beta(\{f\}, \varphi_2)$.

Докажем непрерывность функционала $\{f\}$. Пусть $\varphi_n \to \varphi$ в $D$. Тогда $\exists [A; B]$: $\forall x \notin [A; B] \longrightarrow \varphi_n(x) = 0$. Кроме того, $\varphi_n \rightrightarrows \varphi$ на $(-\infty; +\infty)$, а значит, и на $[A; B]$; $\forall x \notin [A; B] \longrightarrow \varphi(x) = 0$. Из равномерной сходимости следует, что $\forall \varepsilon > 0 \to \exists n_0$: $\forall n \ge n_0$, $\forall x \in [A; B] \to |\varphi_n(x) - \varphi(x)| < \frac{\varepsilon}{C}$, где $C = \int_A^B |f(x)|\,dx$. Так как
$$|(\{f\}, \varphi_n) - (\{f\}, \varphi)| = \left|\int_{-\infty}^{+\infty} f(x)\varphi_n(x)\,dx - \int_{-\infty}^{+\infty} f(x)\varphi(x)\,dx\right| = \left|\int_A^B f(x)(\varphi_n(x) - \varphi(x))\,dx\right| \le \frac{\varepsilon}{C}\cdot\int_A^B |f(x)|\,dx = \varepsilon$$
при $n \ge n_0$, то $\lim_{n\to\infty} (\{f\}, \varphi_n) = (\{f\}, \varphi)$, т.е. $\{f\}$ — непрерывный функционал. $\blacksquare$

Обычными функциями, порождающими регулярные функционалы на $D$ (т.е. регулярные обобщённые функции), являются, например,
$$x, \;\; x^2, \;\; \sin x, \;\; \cos x, \;\; e^x, \;\; \frac{1}{1 + x^2}, \;\; \frac{1}{\sqrt{|x|}}, \;\; \frac{\sin x}{x}, \;\; \ln|x|.$$
Примеры функций, не являющихся обычными (т.е. абсолютно интегрируемыми на любом конечном отрезке):
$$\frac{1}{x}, \;\; \frac{1}{x^2}, \;\; \frac{1}{x + 1}, \;\; \frac{1}{x^2 - 1}, \;\; \frac{\cos x}{x}, \;\; \frac{e^x}{x}.$$

**Лемма 26.2.** *Если обычные функции $f$ и $g$ таковы, что $\int_A^B |f(x) - g(x)|\,dx = 0$ на любом отрезке $[A; B]$, то соответствующие регулярные функционалы совпадают, т.е. $\forall \varphi \in D \longrightarrow (\{f\}, \varphi) = (\{g\}, \varphi)$.*

$\square$ Пусть $\varphi(x) = 0$ вне $[A; B]$. Тогда
$$|(\{f\}, \varphi) - (\{g\}, \varphi)| = \left|\int_{-\infty}^{+\infty} f(x)\varphi(x)\,dx - \int_{-\infty}^{+\infty} g(x)\varphi(x)\,dx\right| = \left|\int_A^B (f(x) - g(x))\varphi(x)\,dx\right| \le M\int_A^B |f(x) - g(x)|\,dx = 0$$
(здесь $M = \max_{[A; B]} |\varphi(x)|$). Поэтому $(\{f\}, \varphi) = (\{g\}, \varphi)$. $\blacksquare$

Обычно $\{\,\}$ в символе для регулярного функционала опускают и под $f$ понимают не только обычную функцию, но и соответствующий ей регулярный функционал; более того, для регулярной обобщённой функции применяется символ $f(x)$, хотя обобщённая функция — это функционал на $D$, и значение её в точке $x$ не имеет смысла.

Как правило, идут и дальше. Запись $\int_{-\infty}^{+\infty} f(x)\varphi(x)\,dx$ применяют для обозначения $(f, \varphi)$ не только для регулярной, но и для произвольной обобщённой функции $f$. Так, обобщённые функции $\delta$ и $\delta_a$ записывают как $\delta(x)$ и $\delta(x - a)$; применяются записи
$$\int_{-\infty}^{+\infty} \delta(x)\varphi(x)\,dx = \varphi(0); \quad \int_{-\infty}^{+\infty} \delta(x - a)\varphi(x)\,dx = \varphi(a).$$
Эти интегралы следует воспринимать как удобные символы для обозначения $(\delta, \varphi)$ и $(\delta_a, \varphi)$, но не в буквальном смысле.

**Определение 26.8.** Линейный непрерывный функционал на пространстве $D$, не являющийся регулярным, называется сингулярным.

**Пример 26.4.** $\delta$ и $\delta_a$ — сингулярные обобщённые функции.

$\square$ Пусть при некотором $a \in \mathbb{R}$ функционал $\delta_a$ регулярен. Рассмотрим функцию-«шапочку»:
$$\varphi_\varepsilon(x) = \begin{cases} e^{-\frac{\varepsilon^2}{\varepsilon^2 - (x - a)^2}}, & \text{если } |x - a| < \varepsilon; \\ 0, & \text{если } |x - a| \ge \varepsilon; \end{cases} \quad \varphi_\varepsilon \in D.$$
Так как $\delta_a$ соответствует некоторой обычной функции $f$, то
$$(\delta_a, \varphi_\varepsilon) = \int_{-\infty}^{+\infty} f(x)\varphi_\varepsilon(x)\,dx = \varphi_\varepsilon(a) = \frac{1}{e}, \quad \text{т.е.} \quad \int_{a-\varepsilon}^{a+\varepsilon} f(x)\varphi_\varepsilon(x)\,dx = \frac{1}{e}.$$
Но функция $f$ абсолютно интегрируема в любой окрестности точки $a$, и из определения сходимости интеграла от функции $|f(x)|$ следует, что $\lim_{\varepsilon\to+0} \int_{a-\varepsilon}^{a+\varepsilon} |f(x)|\,dx = 0$. Тогда найдётся $\varepsilon > 0$ такое, что $\int_{a-\varepsilon}^{a+\varepsilon} |f(x)|\,dx < 1$, и так как $|\varphi_\varepsilon(x)| \le \frac{1}{e}$ при всех $x$, то
$$\left|\int_{a-\varepsilon}^{a+\varepsilon} f(x)\varphi_\varepsilon(x)\,dx\right| \le \frac{1}{e}\int_{a-\varepsilon}^{a+\varepsilon} |f(x)|\,dx < \frac{1}{e}.$$
Но левый интеграл в этой цепочке неравенств равен $\frac{1}{e}$; полученное противоречие доказывает сингулярность функционала $\delta_a$ при всех $a$. $\blacksquare$

**Определение 26.9.** Пусть $f \in D'$, обычная функция $p(x)$ бесконечно дифференцируема на $(-\infty; +\infty)$. Тогда $\forall \varphi \in D \longrightarrow p\varphi \in D$, и обобщённая функция $pf$ определяется так:
$$\forall \varphi \in D \longrightarrow (pf, \varphi) = (f, p\varphi).$$

Докажем корректность этого определения.

$\square$ Линейность такого функционала на $D$ очевидна; докажем непрерывность. Пусть $\varphi_n \to \varphi$ в $D$. Тогда $p\varphi_n \to p\varphi$ в $D$. В самом деле, $p\varphi_n = 0$ там, где $\varphi_n = 0$, т.е. вне некоторого отрезка $[A; B]$, и $(p\varphi_n)^{(k)} \rightrightarrows (p\varphi)^{(k)}$ при всех $k = 0, 1, 2, \ldots$ на $(-\infty; +\infty)$. Это следует из того, что функция $p$ и её производные всех порядков ограничены на любом конечном отрезке, а $\varphi_n^{(k)} \rightrightarrows \varphi^{(k)}$ на $(-\infty; +\infty)$; остаётся применить формулу Лейбница (теорема 4.10). Значит,
$$(pf, \varphi_n) = (f, p\varphi_n) \longrightarrow (f, p\varphi) = (pf, \varphi).$$
$\blacksquare$

**Пример 26.5.** Если функция $p(x)$ бесконечно дифференцируема на $(-\infty; +\infty)$, то $p(x)\delta(x) = p(0)\delta(x)$.

$\square$ Имеем $\forall \varphi \in D$:
$$(p\delta, \varphi) = (\delta, p\varphi) = p(0)\varphi(0) = (p(0)\delta, \varphi).$$
Значит, $p\delta = p(0)\delta$ в пространстве $D'$. В частности, $x\delta(x) = 0$ (нулевая обобщённая функция); $(\cos x + \operatorname{ch} x + e^x\sin x)\delta(x) = 2\delta(x)$, и т.д. $\blacksquare$

## § 2. Сходимость в пространстве $D'$

**Определение 26.10.** Говорят, что последовательность обобщённых функций $f_n \in D'$ сходится в $D'$ к обобщённой функции $f \in D'$, если для любой функции $\varphi \in D$ выполняется равенство $\lim_{n\to\infty} (f_n, \varphi) = (f, \varphi)$ («слабая сходимость функционалов»); применяется обозначение $\lim_{n\to\infty} f_n \overset{D'}{=} f$. Аналогично, $\lim_{\varepsilon\to\varepsilon_0} f_\varepsilon \overset{D'}{=} f$, если $\forall \varphi \in D \longrightarrow \lim_{\varepsilon\to\varepsilon_0} (f_\varepsilon, \varphi) = (f, \varphi)$ (если семейство обобщённых функций $f_\varepsilon$ определено при $\varepsilon \in \mathring{U}_\delta(\varepsilon_0)$, $\varepsilon_0$ — один из 6 СПС).

**Пример 26.6.** Докажем, что
$$\lim_{n\to\infty} \sin nx \overset{D'}{=} 0, \quad \lim_{n\to\infty} \cos nx \overset{D'}{=} 0.$$

$\square$ В самом деле, $\forall \varphi \in D$
$$(\sin nx, \varphi) = \int_{-\infty}^{+\infty} \varphi(x)\sin nx\,dx \longrightarrow 0 = (0, \varphi)$$
по лемме Римана; аналогично доказы­вается второе равенство. Отметим, что в обычном смысле эти пределы не существуют, разве что $\lim_{n\to\infty} \sin nx = 0$ при $x = \pi k$, $k \in \mathbb{Z}$, и $\lim_{n\to\infty} \cos nx = 1$ при $x = 2\pi k$, $k \in \mathbb{Z}$. $\blacksquare$

**Лемма 26.3.** *Если $f_n$, $n = 1, 2, \ldots$ и $f$ — обычные (абсолютно интегрируемые на любом конечном отрезке) функции, причём $f_n(x) \to f(x)$ в $L_R[A, B]$ на любом отрезке $[A; B]$, то $f_n \overset{D'}{\to} f$.*

$\square$ Пусть $\varphi \in D$, $\varphi(x) = 0$ вне отрезка $[A; B]$. Тогда
$$|(f_n, \varphi) - (f, \varphi)| = \left|\int_{-\infty}^{+\infty} f_n(x)\varphi(x)\,dx - \int_{-\infty}^{+\infty} f(x)\varphi(x)\,dx\right| \le \int_A^B |f_n(x) - f(x)| \cdot |\varphi(x)|\,dx.$$
Так как $\exists C > 0$: $\forall x \in [A; B] \longrightarrow |\varphi(x)| \le C$, то
$$|(f_n, \varphi) - (f, \varphi)| \le C\int_A^B |f_n(x) - f(x)|\,dx \to 0,$$
т.е. $(f_n, \varphi) \to (f, \varphi)$ при $n \to \infty$. $\blacksquare$

Таким образом, сходимость в $D'$ обобщает сходимость в среднем на любом конечном отрезке и тем более обобщает равномерную сходимость на любом конечном отрезке.

**Пример 26.7.** Доказать, что $\lim_{\varepsilon\to+0} \frac{\varepsilon}{x^2 + \varepsilon^2} \overset{D'}{=} \pi\delta(x)$.

$\square$ Пусть $\varphi \in D$, $\varphi(x) = 0$ вне отрезка $[-A; A]$, $A > 0$. Тогда
$$\left(\frac{\varepsilon}{x^2 + \varepsilon^2}, \varphi\right) = \int_{-A}^A \frac{\varepsilon\varphi(x)}{x^2 + \varepsilon^2}\,dx$$
(отметим, что $\frac{\varepsilon}{x^2 + \varepsilon^2} \in L_R(-\infty, +\infty)$ при всех $\varepsilon > 0$). Рассмотрим при любом $x \ne 0$ функцию $\lambda(x) = \frac{\varphi(x) - \varphi(0)}{x} = \varphi'(\xi(x))$, где $\xi(x) \in (0; x)$ (или $\xi(x) \in (x; 0)$, смотря что больше); здесь применена теорема Лагранжа. Так как $\varphi \in D$, то и $\varphi' \in D$, и функция $\varphi'$ ограничена на $(-\infty; +\infty)$; поэтому $|\lambda(x)| \le M$ при всех $x \ne 0$. Тогда $\varphi(x) = \varphi(0) + x\lambda(x)$, и
$$\left(\frac{\varepsilon}{x^2 + \varepsilon^2}, \varphi\right) = \varepsilon\varphi(0)\int_{-A}^A \frac{dx}{x^2 + \varepsilon^2} + \varepsilon\int_{-A}^A \frac{x\lambda(x)}{x^2 + \varepsilon^2}\,dx \equiv I_1 + I_2.$$
Имеем
$$I_1 = \left.\varepsilon\varphi(0)\cdot\frac{1}{\varepsilon}\operatorname{arctg}\frac{x}{\varepsilon}\right|_{-A}^A = \varphi(0)\cdot 2\operatorname{arctg}\frac{A}{\varepsilon} \longrightarrow \pi\varphi(0) \quad \text{при } \varepsilon \to +0.$$
Далее,
$$|I_2| \le M\varepsilon\int_{-A}^A \frac{|x|\,dx}{x^2 + \varepsilon^2} = 2M\varepsilon\int_0^A \frac{x\,dx}{x^2 + \varepsilon^2} = \left.M\varepsilon\ln(x^2 + \varepsilon^2)\right|_0^A = M\varepsilon\ln(A^2 + \varepsilon^2) - 2M\varepsilon\ln\varepsilon.$$
Легко видеть, что $\lim_{\varepsilon\to+0} M\varepsilon\ln(A^2 + \varepsilon^2) = 0$ и $\lim_{\varepsilon\to+0} \varepsilon\ln\varepsilon = 0$ (пример 5.7), поэтому $|I_2|$ не превосходит неотрицательного выражения, стремящегося к нулю, и $\lim_{\varepsilon\to+0} I_2 = 0$. Значит, $\lim_{\varepsilon\to+0} \left(\frac{\varepsilon}{x^2 + \varepsilon^2}, \varphi\right) = \pi\varphi(0) = (\pi\delta(x), \varphi)$. $\blacksquare$

**Пример 26.8.** Рассмотрим последовательность ступенчатых функций:
$$f_n(x) = \begin{cases} h_n, & \text{если } a - \frac{1}{n} < x < a + \frac{1}{n}; \\ 0, & \text{если } |x - a| \ge \frac{1}{n}, \; n = 1, 2, \ldots \end{cases}$$
(график такой функции изображён на рис. 26.2), причём $\int_{-\infty}^{+\infty} f_n(x)\,dx = q$. Докажем, что $\lim_{n\to\infty} f_n(x) = q\delta(x - a)$.

<!-- figure: page=297, bbox=[255, 262, 495, 748], file=fig_26_2.png -->
> ![[fig_26_2.png]]
> *Рис. 26.2*

$\square$ Так как $\int_{-\infty}^{+\infty} f_n(x)\,dx = \frac{2}{n}h_n$, то $h_n = \frac{1}{2}nq$, $n = 1, 2, \ldots$ Пусть $\varphi \in D$. Тогда
$$(f_n, \varphi) = \int_{a-\frac{1}{n}}^{a+\frac{1}{n}} f_n(x)\varphi(x)\,dx = h_n\int_{a-\frac{1}{n}}^{a+\frac{1}{n}} \varphi(x)\,dx = h_n\cdot\frac{2}{n}\cdot\varphi(\xi_n) = q\varphi(\xi_n),$$
где $\xi_n \in \left[a - \frac{1}{n}; a + \frac{1}{n}\right]$ — применена теорема о среднем для интеграла Римана. Так как $\lim_{n\to\infty} \xi_n = a$, а функция $\varphi$ непрерывна в точке $x = a$, то $\lim_{n\to\infty} (f_n, \varphi) = q\varphi(a) = (q\delta(x - a), \varphi)$. $\blacksquare$

Последовательность функций $f_n$ примера 26.8 обычно называют $\delta$-образной. Геометрически пример 26.8 можно трактовать так: последовательность ступенчатых функций, основания которых стягиваются в точку $x = a$, а высоты стремятся к $+\infty$ так, что площадь под графиком функции остаётся постоянной величиной $q$, стремится к функции, равной $0$ всюду, кроме точки $x = a$ и равной $+\infty$ в этой точке, причём площадь под графиком этой функции равна $q$. Чисто математически такая трактовка функции $q\delta(x - a)$ лишена смысла, но она имеет глубокий физический смысл.

Рассмотрим электрический заряд $q$ (на прямой линии), сосредоточенный в очень малой окрестности точки $a$. Плотность распределения такого заряда задаётся ступенчатой функцией. Если окрестность точки $a$ сужать, а величину заряда оставлять неизменной, то получится $\delta$-образная последовательность ступенчатых функций. Реальных точечных зарядов не бывает, любой заряд имеет некоторую (пусть очень малую) протяжённость. Но очень удобно считать заряд малой протяжённости точечным. Тогда математической абстракцией для выражения плотности его распределения будет служить именно функция $q\delta(x - a)$. Аналогично можно рассмотреть плотность распределения точечной массы, плотность излучения точечного источника и т.д. Теория обобщённых функций возникла для математически строгого описания таких точечных физических процессов; впоследствии она стала широко применяться в теории уравнений математической физики.

## § 3. Дифференцирование обобщённых функций

**Определение 26.11.** Пусть $f \in D'$. Тогда обобщённая функция $f' \in D'$ называется производной $f$, если $\forall \varphi \in D \longrightarrow (f', \varphi) = -(f, \varphi')$.

Докажем корректность этого определения.

$\square$ Функционал, очевидно, линеен; докажем его непрерывность. В самом деле, если $\varphi_n \to \varphi$ в $D$, то и $\varphi'_n \to \varphi'$ в $D$ (это сразу следует из определения сходимости в $D$). Поэтому если $\varphi_n \to \varphi$ в $D$, то $(f', \varphi_n) = -(f, \varphi'_n) \longrightarrow -(f, \varphi') = (f', \varphi)$, и функционал $f'$ непрерывен. $\blacksquare$

Проверим также, что если $f$ — обычная функция, кусочно-гладкая на любом конечном отрезке, то определение 26.11 даёт обычную производную $f'$, кусочно-непрерывную на любом конечном отрезке, т.е. $\{f\}' = \{f'\}$.

$\square$ Имеем $\forall \varphi \in D$:
$$(\{f'\}, \varphi) = \int_{-\infty}^{+\infty} f'(x)\varphi(x)\,dx = \left.f(x)\varphi(x)\right|_{-\infty}^{+\infty} - \int_{-\infty}^{+\infty} f(x)\varphi'(x)\,dx = -(\{f\}, \varphi') = (\{f\}', \varphi);$$
здесь использовано то, что $\varphi(x) = 0$ в некоторой окрестности $\infty$. $\blacksquare$

**Пример 26.9.** Производная $\delta$-функции — такая обобщённая функция $\delta'$, что $\forall \varphi \in D \longrightarrow (\delta', \varphi) = -(\delta, \varphi') = -\varphi'(0)$. Производная от сдвинутой $\delta$-функции $\delta_a$ — такая обобщённая функция $\delta'_a$, что
$$\forall \varphi \in D \longrightarrow (\delta'_a, \varphi) = -(\delta_a, \varphi') = -\varphi'(a).$$

**Лемма 26.4.** *Оператор дифференцирования в пространстве $D'$ линеен, т.е. $\forall f_1, f_2 \in D'$, $\forall \alpha, \beta \in \mathbb{R} \longrightarrow (\alpha f_1 + \beta f_2)' = \alpha f'_1 + \beta f'_2$.*

$\square$ Имеем $\forall \varphi \in D$
$$((\alpha f_1 + \beta f_2)', \varphi) = -(\alpha f_1 + \beta f_2, \varphi') = -\alpha(f_1, \varphi') - \beta(f_2, \varphi') = \alpha(f'_1, \varphi) + \beta(f'_2, \varphi) = (\alpha f'_1 + \beta f'_2, \varphi). \quad \blacksquare$$

**Лемма 26.5.** *Оператор дифференцирования в пространстве $D'$ непрерывен, т.е. если $f_n \to f$ в $D'$, то и $f'_n \to f'$ в $D'$.*

$\square$ Имеем $\forall \varphi \in D$
$$(f'_n, \varphi) = -(f_n, \varphi') \longrightarrow -(f, \varphi') = (f', \varphi),$$
т.е. $f'_n \to f'$ в $D'$. $\blacksquare$

Аналогично если $\lim_{\varepsilon\to\varepsilon_0} f_\varepsilon \overset{D'}{=} f$, то и $\lim_{\varepsilon\to\varepsilon_0} f'_\varepsilon \overset{D'}{=} f'$.

Таким образом, дифференцирование обобщённых функций выгодно отличается от дифференцирования обычных функций тем, что производная определена для каждой обобщённой функции (как производная в смысле определения 26.11, а не производная в отдельных точках, лишённая смысла для обобщённых функций), причём операция предельного перехода перестановочна с операцией дифференцирования, что для обычных функций не всегда имеет место.

**Пример 26.10.** Показать, что
$$\lim_{n\to\infty} n\sin nx \overset{D'}{=} 0, \quad \lim_{n\to\infty} n\cos nx \overset{D'}{=} 0.$$

$\square$ Из примера 26.6 следует, что $\sin nx \overset{D'}{=} 0$. Применяя лемму 26.5, получим: $(\sin nx)' \overset{D'}{\to} 0$. Так как функция $\sin nx$ непрерывно дифференцируема, то её обобщённая производная совпадает с обычной, т.е. $(\sin nx)' = n\cos nx$ в $D'$, т.е. $n\cos nx \overset{D'}{\to} 0$. Аналогично доказы­вается другое утверждение. $\blacksquare$

**Пример 26.11.** Найти $\lim_{\varepsilon\to+0} \frac{\varepsilon x}{(x^2 + \varepsilon^2)^2}$ в $D'$.

$\square$ Из примера 26.7 следует, что $\lim_{\varepsilon\to+0} \frac{\varepsilon}{x^2 + \varepsilon^2} = \pi\delta(x)$ в $D'$. Применяя лемму 26.5 (точнее, оговорку к ней для случая $\varepsilon \to \varepsilon_0$), получим: $\lim_{\varepsilon\to+0} \left(\frac{\varepsilon}{x^2 + \varepsilon^2}\right)' \overset{D'}{=} \pi\delta'(x)$. Так как функция $\frac{\varepsilon}{x^2 + \varepsilon^2}$ непрерывно дифференцируема, то её обобщённая производная совпадает с обычной, т.е. $\left(\frac{\varepsilon}{x^2 + \varepsilon^2}\right)' = -\frac{2\varepsilon x}{(x^2 + \varepsilon^2)^2}$ в $D'$. Поэтому $\lim_{\varepsilon\to+0} \frac{\varepsilon x}{(x^2 + \varepsilon^2)^2} = -\frac{\pi}{2}\delta'(x)$. $\blacksquare$

**Лемма 26.6.** *Пусть $f \in D'$, а $p(x)$ — обычная бесконечно дифференцируемая функция. Тогда $(pf)' = p'f + pf'$ (сохраняется обычная формула производной произведения).*

$\square$ $\forall \varphi \in D$ имеем
$$((pf)', \varphi) = -(pf, \varphi') = -(f, p\varphi') = -(f, (p\varphi)' - p'\varphi) = -(f, (p\varphi)') + (f, p'\varphi) = (f', p\varphi) + (p'f, \varphi) = (pf' + p'f, \varphi),$$
т.е. $(pf)' = pf' + p'f$ в $D'$. $\blacksquare$

**Пример 26.12.** Если функция $p(x)$ бесконечно дифференцируема на $(-\infty; +\infty)$, то $p(x)\delta'(x) = p(0)\delta'(x) - p'(0)\delta(x)$.

$\square$ Из леммы 26.6 следует, что $(p\delta)' = p'\delta + p\delta'$. Поэтому $p\delta' = (p\delta)' - p'\delta$. Из примера 26.5 теперь легко получим, что $p(x)\delta'(x) = (p(0)\delta(x))' - p'(0)\delta(x) = p(0)\delta'(x) - p'(0)\delta(x)$. $\blacksquare$

В частности, $x\delta'(x) = -\delta(x)$; $x^2\delta'(x) = 0$; $(x + 1)^2\delta'(x) = \delta'(x) - 2\delta(x)$, и т.д.

Разберём теперь такой важный в приложениях вопрос, как дифференцирование функций со скачками. В точке разрыва обычная производная (конечная) не существует. Но обычная функция с точками разрыва имеет производную в смысле обобщённых функций, которая не является регулярным функционалом на $D$. Для обычной функции, кусочно непрерывно дифференцируемой на любом конечном отрезке (определение 22.12), обобщённая производная выражается через сдвинутые $\delta$-функции.

**Теорема 26.1.** *Пусть функция $f$ кусочно непрерывно дифференцируема на некотором отрезке $[A; B]$ и кусочно-гладкая на каждом отрезке $[A'; A]$ и $[B; B']$, где $A' < A < B < B'$. Тогда если $x_i$, $i = 1, \ldots, N$ — точки разрыва $f$ на отрезке $[A; B]$, а $d_i$, $i = 1, \ldots, N$ — скачки функции $f$ соответственно в этих точках, то*
$$\{f\}' = \{f'\} + \sum_{i=1}^N d_i\delta(x - x_i).$$

**Замечание.** Напомним, что все точки разрыва кусочно непрерывно дифференцируемой функции первого рода, и их конечное число на соответствующем отрезке. В условиях теоремы 26.1 функция $f'$ кусочно-непрерывна на любом конечном отрезке (в точках разрыва не определена), поэтому $f$ и $f'$ определяют регулярные функционалы $\{f\}$ и $\{f'\}$.

Рассмотрим сначала простейший случай — функцию $\theta(x)$ (тэта-функция Хевисайда):
$$\theta(x) = \begin{cases} 1, & x > 0, \\ 0, & x < 0 \end{cases}$$
(график функции $y = \theta(x - a)$, $a \in \mathbb{R}$, изображён на рис. 26.3).

<!-- figure: page=301, bbox=[782, 158, 878, 406], file=fig_26_3.png -->
> ![[fig_26_3.png]]
> *Рис. 26.3*

**Лемма 26.7.** *$(\theta(x - a))' = \delta(x - a)$ в $D'$.*

$\square$ $\theta(x - a)$ — обычная функция, причём $\{(\theta(x - a))'\} = 0$, так как $(\theta(x - a))' = 0$ при $x \ne a$ (лемма 26.2). Если $(\theta(x - a))'$ — производная в $D'$, то при всех $\varphi \in D$
$$((\theta(x - a))', \varphi) = -(\theta(x - a), \varphi') = -\int_{-\infty}^{+\infty} \theta(x - a)\varphi'(x)\,dx = -\int_a^{+\infty} \varphi'(x)\,dx = -\left.\varphi(x)\right|_a^{+\infty} = \varphi(a) = (\delta(x - a), \varphi). \quad \blacksquare$$

Докажем теперь теорему 26.1.

$\square$ Рассмотрим функцию $g(x) = f(x) - \sum_{i=1}^N d_i\theta(x - x_i)$. Функция $f$, так же, как и функция $\sum_{i=1}^N d_i\theta(x - x_i)$, имеет разрывы в точках $x_1, \ldots, x_N$ и только в них. Будем считать, что точки разрыва расположены в порядке возрастания: $x_1 < x_2 < \ldots < x_N$.

<!-- figure: page=302, bbox=[548, 150, 864, 860], file=fig_26_4.png -->
> ![[fig_26_4.png]]
> *Рис. 26.4*

Так как $g(x) = f(x)$ при $x < x_1$, то $g(x_1 - 0) = f(x_1 - 0)$. При $x_1 < x < x_2$ имеет место равенство $g(x) = f(x) - d_1$, поэтому $g(x_1 + 0) = f(x_1 + 0) - d_1 = f(x_1 + 0) - (f(x_1 + 0) - f(x_1 - 0)) = f(x_1 - 0) = g(x_1 - 0)$; функция $g$ имеет устранимый разрыв в точке $x_1$. При этом $g(x_2 - 0) = f(x_2 - 0) - d_1$ (см. рис. 26.4). Далее, при $x_2 < x < x_3$ имеет место равенство $g(x) = f(x) - d_1 - d_2$, поэтому $g(x_2 + 0) = f(x_2 + 0) - d_1 - d_2 = f(x_2 + 0) - d_1 - (f(x_2 + 0) - f(x_2 - 0)) = f(x_2 - 0) - d_1 = g(x_2 - 0)$; функция $g$ имеет устранимый разрыв в точке $x_2$. Так как при $x_i < x < x_{i+1}$, $i = 1, \ldots, N - 1$, имеет место равенство $g(x) = f(x) - d_1 - d_2 - \ldots - d_i$, то $g(x_i + 0) = f(x_i + 0) - d_1 - d_2 - \ldots - d_i = f(x_i + 0) - d_1 - d_2 - \ldots - d_{i-1} - (f(x_i + 0) - f(x_i - 0)) = f(x_i - 0) - d_1 - \ldots - d_{i-1} = g(x_i - 0)$; функция $g$ имеет устранимый разрыв в точке $x_i$.

Итак, функция $g$ кусочно непрерывно дифференцируема на отрезке $[A; B]$, причём все её разрывы устранимы, а на каждом отрезке $[A'; A]$ и $[B; B']$, где $A' < A < B < B'$, функция $g$ является кусочно-гладкой. Доопределив функцию $g$ в точках разрыва предельными значениями, получим функцию, кусочно-гладкую на любом конечном отрезке; по лемме 26.2 эта функция задаёт тот же регулярный функционал, что и функция $g$. Тогда $\{g\}' = \{g'\}$, а
$$\{f\}' = \left\{g + \sum_{i=1}^N d_i\theta(x - x_i)\right\}' = \{g\}' + \sum_{i=1}^N d_i(\theta(x - x_i))' = \{g'\} + \sum_{i=1}^N d_i\delta(x - x_i)$$
(здесь применена лемма 26.7). Остаётся заметить, что $\{g'\} = \{f'\}$ (обычные производные функций $f$ и $g$ совпадают во всех точках кроме $x = x_i$, $i = 1, \ldots, N$; по лемме 26.2 совпадают соответствующие регулярные функционалы), поэтому $\{f\}' = \{f'\} + \sum_{i=1}^N d_i\delta(x - x_i)$. $\blacksquare$

**Пример 26.13.** Найти $f'$, $f''$, $f'''$ в $D'$ от функции $f(x) = |x|$.

$\square$ Так как функция $f$ кусочно-гладкая на любом конечном отрезке, то $\{f\}' = \{f'\} = \operatorname{sign} x$, т.е. $f' = \operatorname{sign} x$ в $D'$. Далее, функция $f'$ удовлетворяет условиям теоремы 26.1. У неё единственный разрыв в точке $x = 0$, в этой точке $d = f'(+0) - f'(-0) = 2$. Так как $f'' = 0$ во всех точках, кроме точки разрыва $f'$, то
$$\{f'\}' = \{f''\} + 2\delta(x) = 2\delta(x),$$
т.е. $f'' = 2\delta(x)$ в $D'$, а $f''' = 2\delta'(x)$ в $D'$. $\blacksquare$

**Пример 26.14.** Найти $f'$, $f''$, $f'''$ в $D'$ от функции $f(x) = \operatorname{sign} x \cdot \cos x$.

$\square$ Функция $f$ удовлетворяет условиям теоремы 26.1, разрыв в точке $x = 0$, $d = 2$. Так как обычная $f' = -\operatorname{sign} x \cdot \sin x$, то $\{f\}' = \{f'\} + 2\delta(x)$, т.е. $f' = -\operatorname{sign} x \cdot \sin x + 2\delta(x)$ в $D'$. Далее, $f' = -\operatorname{sign} x \cdot \sin x$ — кусочно-гладкая функция на любом конечном отрезке, $f'' = -\operatorname{sign} x \cdot \cos x$, поэтому $\{f'\}' = \{f''\} = -\operatorname{sign} x \cdot \cos x$, откуда $f'' = -\operatorname{sign} x \cdot \cos x + 2\delta'(x)$ в $D'$. Поэтому $f''' = -f' + 2\delta''(x) = \operatorname{sign} x \cdot \sin x - 2\delta(x) + 2\delta''(x)$ в $D'$. $\blacksquare$

Отметим, что $\forall \varphi \in D \longrightarrow (\delta'', \varphi) = -(\delta', \varphi') = (\delta, \varphi'') = \varphi''(0)$; $(\delta''', \varphi) = -\varphi'''(0)$ и т.д.

### Упражнения к главе XXVI

26.1. Пусть функция $\varphi \in D$. Доказать, что существует функция $\psi \in D$ такая, что $\psi' = \varphi \Longleftrightarrow \int_{-\infty}^{+\infty} \varphi(x)\,dx = 0$.

26.2. Пусть $\varphi_n \in D$, $n = 1, 2, \ldots$, все $\varphi_n(x) = 0$ вне некоторого отрезка $[A; B]$ и $\varphi_n \rightrightarrows \varphi$, $x \in (-\infty; +\infty)$, где $\varphi \in D$. Следует ли отсюда, что $\varphi_n \to \varphi$ в пространстве $D$?

26.3. Являются ли обычными в смысле определения 26.7 функции
$$\frac{1 - \cos x}{|x|^{5/2}}; \quad \frac{1 - \cos x}{x^3}; \quad \frac{1 + \cos x}{x}; \quad \ln\left|\frac{x - a}{x + a}\right|; \quad \frac{e^{x^2} - 1}{x}; \quad \frac{\sin x - x + \frac{x^3}{6}}{x^6}?$$

26.4. Доказать, что функционал, обозначаемый $\mathcal{P}\frac{1}{x}$ (регуляризация $\frac{1}{x}$), действующий на любую функцию $\varphi \in D$ как
$$\left(\mathcal{P}\frac{1}{x}, \varphi\right) = (\text{v.p.})\int_{-\infty}^{+\infty} \frac{\varphi(x)}{x}\,dx = \lim_{\varepsilon\to+0} \left(\int_{-\infty}^{-\varepsilon} \frac{\varphi(x)}{x}\,dx + \int_\varepsilon^{+\infty} \frac{\varphi(x)}{x}\,dx\right),$$
определён при всех $\varphi \in D$ и является обобщённой функцией.

26.5. Доказать, что если две непрерывные на $(-\infty; +\infty)$ функции $f$ и $g$ порождают одинаковые регулярные функционалы $\{f\}$ и $\{g\}$, то $f(x) = g(x)$ в любой точке $x$.

26.6. Ряд из обобщённых функций $\sum_{n=1}^\infty u_n(x)$ называется сходящимся к обобщённой функции $S(x)$, если последовательность частичных сумм ряда $\sum_{k=1}^n u_k(x)$ сходится к $S(x)$ в $D'$. Доказать, что если ряд $\sum_{n=1}^\infty u_n(x)$ сходится к $S(x)$ в $D'$, то при любом $j = 1, 2, \ldots$ ряд $\sum_{n=1}^\infty u_n^{(j)}(x)$ сходится к $S^{(j)}(x)$ в $D'$.

26.7. Доказать следующее обобщение теоремы 26.1. Пусть функция $f$ кусочно непрерывно дифференцируема на каждом конечном отрезке и $x_n$, $n = 1, 2, \ldots$, — её точки разрыва (их не более чем счётное множество), а $d_n$, $n = 1, 2, \ldots$, — скачки функции $f$ соответственно в этих точках. Тогда
$$\{f\}' = \{f'\} + \sum_{i=1}^\infty d_i\delta(x - x_i)$$
(порядок, в котором занумерованы точки разрыва, роли не играет).

26.8. Доказать, что в пространстве $D'$ имеет место равенство
$$\sum_{n=1}^\infty \cos nx = -\frac{1}{2} + \pi\sum_{k=-\infty}^{+\infty} \delta(x - 2\pi k)$$
(сумма последнего ряда понимается как $\lim_{n\to\infty} \sum_{k=-n}^n$).

*Указание.* Воспользоваться тем, что $\sum_{n=1}^\infty \cos nx = \left(\sum_{n=1}^\infty \frac{\sin nx}{n}\right)'$ (упражнение 26.6), а $\sum_{n=1}^\infty \frac{\sin nx}{n} = \frac{\pi - x}{2}$, $0 < x < 2\pi$ (пример 22.4); сходимость частичных сумм последнего ряда к $\frac{\pi - x}{2}$ в $D'$ следует из сходимости в среднем на $[0; 2\pi]$ (лемма 26.3), которая в свою очередь следует из сходимости в среднем квадратичном. Остаётся применить упражнение 26.7.

26.9. Доказать, что при всех $k = 1, 2, \ldots$
$$\lim_{n\to\infty} n^k\sin nx \overset{D'}{=} 0; \quad \lim_{n\to\infty} n^k\cos nx \overset{D'}{=} 0.$$

26.10. Доказать, что $(\ln|x|)' = \mathcal{P}\frac{1}{x}$ (см. упражнение 26.4).

26.11. Доказать, что если $f \in D'$ и $f' = 0$, то $f = C$ в $D'$ (регулярный функционал, соответствующий постоянной функции).

26.12. Доказать, что в $D'$:

а) $\lim_{\varepsilon\to+0} \frac{1}{x}\sin\frac{x}{\varepsilon} = \pi\delta(x)$;

б) $\lim_{t\to+0} \frac{1}{\sqrt{t}}e^{-\frac{x^2}{t}} = \sqrt{\pi}\delta(x)$.

26.13. Найти в $D'$ производные $f'$, $f''$, $f'''$ для обычных функций

а) $f(x) = (x + 1)\operatorname{sign} x$;

б) $f(x) = |x|e^x$;

в) $f(x) = |x|^3\cos x$.

26.14. Доказать, что обобщённая функция $y = \theta(x)e^{-\lambda x}$ удовлетворяет дифференциальному уравнению $y' + \lambda y = \delta(x)$, $\lambda \in \mathbb{R}$.

26.15. Доказать, что обобщённая функция $y = \theta(x)\frac{\sin kx}{k}$ удовлетворяет дифференциальному уравнению $y'' + k^2 y = \delta(x)$, $k \ne 0$.

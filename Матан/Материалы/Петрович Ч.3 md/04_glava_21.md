# ГЛАВА XXI. ТЕОРИЯ ПОЛЯ

## § 1. Вектор «набла» и действия с ним

В этой главе мы считаем, что в пространстве $\mathbb{R}^3$ задана прямоугольная система координат с правым ортонормированным базисом $(\vec{e}_1, \vec{e}_2, \vec{e}_3)$. «Набла» ($\nabla$) — это символический вектор, имеющий в этом базисе координатный столбец $\left(\frac{\partial}{\partial x}, \frac{\partial}{\partial y}, \frac{\partial}{\partial z}\right)^T$ (в общем случае пространства $\mathbb{R}^n$ вектор $\nabla$ был введён в § 3 главы X).

Термин «функция» в этой главе будет применяться наряду с равнозначным термином «поле» (это дань физическим приложениям изучаемой теории). Будут рассматриваться скалярные поля $u(x, y, z)$ и векторные поля $\vec{a}(x, y, z)$, непрерывные, непрерывно дифференцируемые и т.д. в некоторой области $G \subset \mathbb{R}^3$ или в её замыкании $\overline{G}$.

**Определение 21.1.** Градиентом дифференцируемого скалярного поля $u(x, y, z)$ в области $G \subset \mathbb{R}^3$ называется вектор $\nabla u = \left(\frac{\partial u}{\partial x}, \frac{\partial u}{\partial y}, \frac{\partial u}{\partial z}\right)^T$, обозначаемый также $\operatorname{grad} u$.

Более общее определение градиента в $\mathbb{R}^n$ было дано в § 3 главы X (определение 10.4).

**Определение 21.2.** Дивергенцией (или расходимостью) дифференцируемого векторного поля $\vec{a}(x, y, z) = (P, Q, R)^T$ в области $G \subset \mathbb{R}^3$ называется скаляр $(\nabla, \vec{a}) = \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z}$, обозначаемый также $\operatorname{div}\vec{a}$.

**Определение 21.3.** Ротором (или вихрем) дифференцируемого векторного поля $\vec{a}(x, y, z) = (P, Q, R)^T$ в области $G \subset \mathbb{R}^3$ называется вектор
$$[\nabla, \vec{a}] = \left(\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z},\, \frac{\partial P}{\partial z} - \frac{\partial R}{\partial x},\, \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right)^T,$$
обозначаемый также $\operatorname{rot}\vec{a}$.

Математической теорией поля называется часть математического анализа функций трёх переменных, в которой изучаются утверждения и действия, связанные с понятиями градиента, дивергенции, ротора и некоторых происходящих от них понятий, которые будут введены позже.

Приведём формальные правила операций с вектором $\nabla$, которые используются при выводе различных соотношений теории поля.

I. $\nabla$ — линейный оператор в пространстве дифференцируемых функций. Он действует на то, что стоит справа и только на то, что стоит справа, $\nabla$ нельзя переставлять с выражением, стоящим справа от него (см. § 3 главы X).

II. $\nabla$ — дифференциальный оператор. Если $\nabla$ действует на некоторое произведение скалярных или векторных функций, не содержащих $\nabla$, то сначала одна из них считается постоянной и дифференцирование применяется к другой, затем наоборот, и результаты складываются.

III. $\nabla$ — вектор. Выполняются все правила действий с векторами, при этом нужно следить, чтобы $\nabla$ не оказался правее того, на что действует (в этом случае нужно воспользоваться коммутативностью или антикоммутативностью соответствующей операции, чтобы «поставить $\nabla$ на место»).

Выведем практически исчерпывающий набор свойств операций с символом $\nabla$; везде $\lambda, \mu \in \mathbb{R}$; $u, v, \vec{a}, \vec{b}$ — непрерывно дифференцируемые (а при двукратном применении $\nabla$ — дважды непрерывно дифференцируемые) скалярные или векторные поля.

$1^\circ$ $\operatorname{grad}(\lambda u + \mu v) = \lambda\operatorname{grad} u + \mu\operatorname{grad} v$.

$2^\circ$ $\operatorname{div}(\lambda\vec{a} + \mu\vec{b}) = \lambda\operatorname{div}\vec{a} + \mu\operatorname{div}\vec{b}$.

$3^\circ$ $\operatorname{rot}(\lambda\vec{a} + \mu\vec{b}) = \lambda\operatorname{rot}\vec{a} + \mu\operatorname{rot}\vec{b}$.

$\square$ Эти свойства очевидны в силу линейности оператора $\nabla$. $\blacksquare$

$4^\circ$ $\operatorname{grad}(uv) = u\operatorname{grad} v + v\operatorname{grad} u$.

$\square$ Так как оператор $\nabla$ действует на произведение $uv$ (обычное произведение скалярных функций), то сначала будем считать, что $v$ — постоянная величина и $\nabla$ действует только на $u$; тогда скаляр $v$ можно вынести за знак $\nabla$. Это запишем так: $\nabla_u(uv) = v \cdot \nabla_u u = v\operatorname{grad} u$. Затем будем считать, что $u$ — постоянная величина и $\nabla$ действует только на $v$; тогда скаляр $u$ можно вынести за знак $\nabla$. Это запишем так: $\nabla_v(uv) = u \cdot \nabla_v v = u\operatorname{grad} v$. Окончательно:
$$\nabla(uv) = \nabla_u(uv) + \nabla_v(uv) = v \cdot \nabla_u u + u \cdot \nabla_v v = v\operatorname{grad} u + u\operatorname{grad} v. \quad \blacksquare$$

$5^\circ$ $\operatorname{div}\operatorname{rot}\vec{a} = 0$.

$\square$ $(\nabla, [\nabla, \vec{a}]) = (\nabla, \nabla, \vec{a}) = 0$, так как смешанное произведение, в котором два вектора совпадают, равно нулю. $\blacksquare$

Конечно, может возникнуть сомнение в правомерности таких формальных действий. Попробуем доказать свойство $5^\circ$ непосредственно (естественно считать, что функции дважды непрерывно дифференцируемы в соответствующей области или на её замыкании).
$$
\begin{aligned}
(\nabla, [\nabla, \vec{a}]) &= \frac{\partial}{\partial x}\left(\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}\right) + \frac{\partial}{\partial y}\left(\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}\right) + \frac{\partial}{\partial z}\left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) = \\
&= \frac{\partial^2 R}{\partial x\partial y} - \frac{\partial^2 Q}{\partial x\partial z} + \frac{\partial^2 P}{\partial y\partial z} - \frac{\partial^2 R}{\partial y\partial x} + \frac{\partial^2 Q}{\partial z\partial x} - \frac{\partial^2 P}{\partial z\partial y} = 0,
\end{aligned}
$$
так как для дважды непрерывно дифференцируемой функции смешанные частные производные, взятые в разном порядке, равны. Но доказательство того, что смешанное произведение трёх векторов, два из которых равны, проходит в координатах по той же алгебраической схеме:
$$
\begin{aligned}
\begin{vmatrix} a_1 & a_2 & a_3 \\ a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \end{vmatrix} &= a_1(a_2 b_3 - a_3 b_2) + a_2(a_3 b_1 - a_1 b_3) + a_3(a_1 b_2 - a_2 b_1) = \\
&= a_1 a_2 b_3 - a_1 a_3 b_2 + a_2 a_3 b_1 - a_2 a_1 b_3 + a_3 a_1 b_2 - a_3 a_2 b_1 = 0.
\end{aligned}
$$
Во всех случаях формальное доказательство по правилам I, II, III можно заменить на алгебраически эквивалентное непосредственное координатное доказательство, что и рекомендуется проделать сомневающимся.

$6^\circ$ $\operatorname{rot}\operatorname{grad}\vec{u} = \vec{0}$.

$\square$ $[\nabla, \nabla u] = \vec{0}$ — векторное произведение двух коллинеарных векторов. $\blacksquare$

$7^\circ$ $\operatorname{div}(u\vec{a}) = u\operatorname{div}\vec{a} + (\operatorname{grad} u, \vec{a})$.

$\square$ $(\nabla, u\vec{a}) = (\nabla_u, u\vec{a}) + (\nabla_{\vec{a}}, u\vec{a}) = (\nabla_u u, \vec{a}) + u(\nabla_{\vec{a}}, \vec{a}) = (\operatorname{grad} u, \vec{a}) + u\operatorname{div}\vec{a}$. $\blacksquare$

Здесь мы воспользовались тем, что скалярный множитель в одной из компонент скалярного произведения можно вынести за знак скалярного произведения, а также можно перенести как множитель в другую компоненту. В следующем свойстве аналогичные действия проведутся для векторного произведения.

$8^\circ$ $\operatorname{rot}(u\vec{a}) = u\operatorname{rot}\vec{a} + [\operatorname{grad} u, \vec{a}]$.

$\square$ $[\nabla, u\vec{a}] = [\nabla_u, u\vec{a}] + [\nabla_{\vec{a}}, u\vec{a}] = [\nabla_u u, \vec{a}] + u[\nabla_{\vec{a}}, \vec{a}] = [\operatorname{grad} u, \vec{a}] + u\operatorname{rot}\vec{a}$. $\blacksquare$

$9^\circ$ $\operatorname{div}[\vec{a}, \vec{b}] = (\vec{b}, \operatorname{rot}\vec{a}) - (\vec{a}, \operatorname{rot}\vec{b})$.

$\square$ $(\nabla, [\vec{a}, \vec{b}]) = (\nabla_{\vec{a}}, [\vec{a}, \vec{b}]) + (\nabla_{\vec{b}}, [\vec{a}, \vec{b}]) = (\vec{b}, [\nabla_{\vec{a}}, \vec{a}]) - (\vec{a}, [\nabla_{\vec{b}}, \vec{b}]) = (\vec{b}, \operatorname{rot}\vec{a}) - (\vec{a}, \operatorname{rot}\vec{b})$. $\blacksquare$

При преобразовании первого слагаемого мы воспользовались тем, что для трёх векторов $\vec{c}$, $\vec{a}$, $\vec{b}$ (здесь $\vec{c} = \nabla_{\vec{a}}$) имеют место равенства
$$(\vec{c}, [\vec{a}, \vec{b}]) = (\vec{c}, \vec{a}, \vec{b}) = (\vec{b}, \vec{c}, \vec{a}) = (\vec{b}, [\vec{c}, \vec{a}]);$$
циклическая перестановка в смешанном произведении понадобилась для того, чтобы поставить вектор $\vec{b}$ левее вектора $\vec{c} = \nabla_{\vec{a}}$ (этот дифференциальный оператор не действует на $\vec{b}$). После этого оператор $\nabla_{\vec{a}}$ стоит левее только от вектора $\vec{a}$, на который он и действует. Во втором слагаемом мы воспользовались антикоммутативностью векторного произведения для того, чтобы привести его к виду, аналогичному первому слагаемому.

Введём новую операцию, применяемую к дважды непрерывно дифференцируемым скалярным и векторным полям:
$$\Delta = (\nabla, \nabla) = \frac{\partial^2}{\partial x^2} + \frac{\partial^2}{\partial y^2} + \frac{\partial^2}{\partial z^2}.$$
Такой дифференциальный оператор называется лапласианом. Для скалярного поля $u$
$$\Delta u = \frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} + \frac{\partial^2 u}{\partial z^2}.$$
Для векторного поля $\vec{a} = (P, Q, R)^T$
$$\Delta\vec{a} = (\Delta P, \Delta Q, \Delta R)^T.$$

$10^\circ$ $\operatorname{div}\operatorname{grad} u = \Delta u$.

$\square$ $(\nabla, \nabla u) = (\nabla, \nabla)u = \Delta u$. $\blacksquare$

$11^\circ$ $\operatorname{rot}\operatorname{rot}\vec{a} = \operatorname{grad}\operatorname{div}\vec{a} - \Delta\vec{a}$.

$\square$ $[\nabla, [\nabla, \vec{a}]] = \nabla(\nabla, \vec{a}) - (\nabla, \nabla)\vec{a} = \operatorname{grad}\operatorname{div}\vec{a} - \Delta\vec{a}$. $\blacksquare$

Здесь мы воспользовались известной из аналитической геометрии формулой двойного векторного произведения:
$$[\vec{A}, [\vec{B}, \vec{C}]] = \vec{B}(\vec{A}, \vec{C}) - \vec{C}(\vec{A}, \vec{B}). \tag{21.1}$$
Так как произведения скалярных или векторных функций здесь нет, то формула применяется однократно. Здесь $\vec{A} = \vec{B} = \nabla$, $\vec{C} = \vec{a}$. Во втором слагаемом выражение $\vec{a}(\nabla, \nabla)$ не имеет смысла, и его следует формально переписать в виде $(\nabla, \nabla)\vec{a}$, что даёт $\Delta\vec{a}$.

Как уже отмечалось в § 3 главы X, символ $(\vec{b}, \nabla)$, где $\vec{b} = (b_1, b_2, b_3)^T$ — это дифференциальный оператор $(\vec{b}, \nabla) = b_1\frac{\partial}{\partial x} + b_2\frac{\partial}{\partial y} + b_3\frac{\partial}{\partial z}$. Его можно применять к стоящим справа от него дифференцируемым скалярным и векторным функциям. Возникают новые операции.

Если $u$ — дифференцируемое скалярное поле, то скаляр $(\vec{b}, \nabla)u = b_1\frac{\partial u}{\partial x} + b_2\frac{\partial u}{\partial y} + b_3\frac{\partial u}{\partial z}$ называется градиентом скаляра $u$ по вектору $\vec{b}$. Выражение $(\vec{b}, \nabla)u$ можно записать в виде $(\vec{b}, \operatorname{grad} u)$. Примером применения такой операции является производная дифференцируемой функции $u$ по направлению $\vec{l} = (l_1, l_2, l_3)^T$, где $l_1^2 + l_2^2 + l_3^2 = 1$ (теорема 10.5):
$$\frac{\partial u}{\partial \vec{l}} = l_1\frac{\partial u}{\partial x} + l_2\frac{\partial u}{\partial y} + l_3\frac{\partial u}{\partial z} = (\vec{l}, \operatorname{grad} u) = (\vec{l}, \nabla)u.$$

Если $\vec{a} = (a_1, a_2, a_3)^T$ — дифференцируемое векторное поле, то вектор
$$(\vec{b}, \nabla)\vec{a} = \left(b_1\frac{\partial a_1}{\partial x} + b_2\frac{\partial a_1}{\partial y} + b_3\frac{\partial a_1}{\partial z},\; b_1\frac{\partial a_2}{\partial x} + b_2\frac{\partial a_2}{\partial y} + b_3\frac{\partial a_2}{\partial z},\; b_1\frac{\partial a_3}{\partial x} + b_2\frac{\partial a_3}{\partial y} + b_3\frac{\partial a_3}{\partial z}\right)^T$$
называется градиентом вектора $\vec{a}$ по вектору $\vec{b}$.

$12^\circ$ $\operatorname{rot}[\vec{a}, \vec{b}] = (\vec{b}, \nabla)\vec{a} - (\vec{a}, \nabla)\vec{b} - \vec{b}\operatorname{div}\vec{a} + \vec{a}\operatorname{div}\vec{b}$.

$\square$ $[\nabla, [\vec{a}, \vec{b}]] = [\nabla_{\vec{a}}, [\vec{a}, \vec{b}]] + [\nabla_{\vec{b}}, [\vec{a}, \vec{b}]] = (\vec{b}, \nabla_{\vec{a}})\vec{a} - \vec{b}(\nabla_{\vec{a}}, \vec{a}) + \vec{a}(\nabla_{\vec{b}}, \vec{b}) - (\vec{a}, \nabla_{\vec{b}})\vec{b} = (\vec{b}, \nabla)\vec{a} - b\operatorname{div}\vec{a} + \vec{a}\operatorname{div}\vec{b} - (\vec{a}, \nabla)\vec{b}$. $\blacksquare$

При преобразовании первого слагаемого по формуле (21.1) $\vec{A} = \nabla_{\vec{a}}$, $\vec{B} = \vec{a}$, $\vec{C} = \vec{b}$; выражение $\vec{B}(\vec{A}, \vec{C}) = \vec{a}(\nabla_{\vec{a}}, \vec{b})$ не имеет смысла, но его можно переписать формально в виде $(\vec{b}, \nabla_{\vec{a}})\vec{a}$, после чего оператор $\nabla_{\vec{a}}$ стоит слева от вектора $\vec{a}$, на который он действует, и справа от вектора $\vec{b}$, на который он не действует. Во втором слагаемом мы воспользовались антикоммутативностью векторного произведения для того, чтобы привести его к виду, аналогичному первому слагаемому.

$13^\circ$ $\operatorname{grad}(\vec{a}, \vec{b}) = (\vec{a}, \nabla)\vec{b} + (\vec{b}, \nabla)\vec{a} + [\vec{a}, \operatorname{rot}\vec{b}] + [\vec{b}, \operatorname{rot}\vec{a}]$.

$\square$ Имеем
$$[\vec{a}, \operatorname{rot}\vec{b}] = [\vec{a}, [\nabla_{\vec{b}}, \vec{b}]] = \nabla_{\vec{b}}(\vec{a}, \vec{b}) - \vec{b}(\vec{a}, \nabla_{\vec{b}}).$$
Второе слагаемое перепишем в виде $(\vec{a}, \nabla_{\vec{b}})\vec{b}$, т.е. просто $(\vec{a}, \nabla)\vec{b}$ ($\nabla$ в любом случае не действует на $\vec{a}$). Тогда имеем
$$\nabla_{\vec{b}}(\vec{a}, \vec{b}) = (a, \nabla)\vec{b} + [\vec{a}, \operatorname{rot}\vec{b}].$$
Аналогично $\nabla_{\vec{a}}(\vec{a}, \vec{b}) = (\vec{b}, \nabla)\vec{a} + [\vec{b}, \operatorname{rot}\vec{a}]$. Складывая последние два равенства, получим нужное выражение для $\nabla_{\vec{b}}(\vec{a}, \vec{b}) + \nabla_{\vec{a}}(\vec{a}, \vec{b}) = \nabla(\vec{a}, \vec{b})$. $\blacksquare$

Доказанное равенство очень громоздко, и на практике для упрощения выражений вида $\operatorname{grad}(\vec{a}, \vec{b})$ обычно пользуются координатными записями.

**Замечание.** Не все выражения, содержащие $\operatorname{grad}$, $\operatorname{div}$ и $\operatorname{rot}$, имеют смысл. Например, бессмысленно выражение $\operatorname{rot}\operatorname{div}\vec{a}$, так как дивергенция — это скаляр, а ротор определён для векторных полей.

Докажем ещё одно свойство градиента, вывод которого осуществляется через координатные записи.

$14^\circ$ Если $f$ — дифференцируемая функция одной переменной, то $\operatorname{grad} f(u) = f'(u) \cdot \operatorname{grad} u$.

$\square$ $\frac{\partial f(u)}{\partial x} = f'(u) \cdot \frac{\partial u}{\partial x}$, $\frac{\partial f(u)}{\partial y} = f'(u) \cdot \frac{\partial u}{\partial y}$, $\frac{\partial f(u)}{\partial z} = f'(u) \cdot \frac{\partial u}{\partial z}$ (применена формула для частных производных сложной функции). Объединяя эти координатные равенства в одно векторное, получим нужный результат. $\blacksquare$

## § 2. Формула Остроградского–Гаусса

**Определение 21.4.** Область $G \subset \mathbb{R}_{xyz}^3$ называется канонической, если она одновременно задаётся как неравенствами
$$\psi(x, y) < z < \varphi(x, y), \quad (x, y) \in G_1$$
($G_1$ — измеримая область в $\mathbb{R}_{xy}^2$), где функции $\psi$ и $\varphi$ непрерывны в $\overline{G_1}$, так и неравенствами
$$\xi(y, z) < x < \eta(y, z), \quad (y, z) \in G_2$$
($G_2$ — измеримая область в $\mathbb{R}_{yz}^2$), где функции $\xi$ и $\eta$ непрерывны в $\overline{G_2}$, а также неравенствами
$$\alpha(z, x) < y < \beta(z, x), \quad (y, z) \in G_3$$
($G_3$ — измеримая область в $\mathbb{R}_{zx}^2$), где функции $\alpha$ и $\beta$ непрерывны в $\overline{G_3}$.

Замыкание канонической области является простым множеством одновременно относительно всех трёх координатных осей.

Формула Остроградского–Гаусса связывает значение поверхностного интеграла второго рода по границе области в $\mathbb{R}^3$ со значением некоторого тройного интеграла по всей области.

**Теорема 21.1 (формула Остроградского–Гаусса).** *Пусть $G$ — каноническая область в пространстве $\mathbb{R}^3$, векторное поле $\vec{a}(x, y, z) = (P, Q, R)^T$ непрерывно дифференцируемо в $\overline{G}$. Тогда*
$$\iiint_G \operatorname{div}\vec{a}\,dx\,dy\,dz = \iint_{\partial G} (\vec{a}, d\vec{S}), \quad \text{т.е.}$$
$$\iiint_G \left(\frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z}\right) dx\,dy\,dz = \iint_{\partial G} (P\,dy\,dz + Q\,dz\,dx + R\,dx\,dy)$$
*(граница области ориентирована внешней нормалью).*

**Замечание.** Доказательство теоремы проходит для более общего случая, когда $P, Q, R$ непрерывны в $\overline{G}$, $\frac{\partial P}{\partial x}$, $\frac{\partial Q}{\partial y}$, $\frac{\partial R}{\partial z}$ непрерывны и ограничены в $G$, причём существуют конечные
$$
\begin{aligned}
\lim_{z \to \varphi(x, y) - 0} \frac{\partial R}{\partial z}, \quad &\lim_{z \to \psi(x, y) + 0} \frac{\partial R}{\partial z}, \quad (x, y) \in \overline{G_1}, \\
\lim_{x \to \eta(y, z) - 0} \frac{\partial P}{\partial x}, \quad &\lim_{x \to \xi(y, z) + 0} \frac{\partial P}{\partial x}, \quad (y, z) \in \overline{G_2}, \\
\lim_{y \to \beta(z, x) - 0} \frac{\partial Q}{\partial y}, \quad &\lim_{y \to \alpha(z, x) + 0} \frac{\partial Q}{\partial y}, \quad (z, x) \in \overline{G_3}
\end{aligned}
$$
(обозначения как в определении 21.4).

$\square$ По теореме о сведении кратного интеграла к повторному, применённой к $\overline{G}$ как к простому множеству относительно оси $z$,
$$\iiint_{\overline{G}} \frac{\partial R}{\partial z}\,dx\,dy\,dz = \iint_{\overline{G_1}} dx\,dy \int_{\psi(x, y)}^{\varphi(x, y)} \frac{\partial R(x, y, z)}{\partial z}\,dz.$$
Тройной интеграл существует по теореме 19.5 (в более общем случае по теореме 19.9). Так как граница области $G$ состоит из графиков непрерывных функций $z = \varphi(x, y)$ и $z = \psi(x, y)$ на измеримом компакте $\overline{G_1}$, а также части цилиндрической поверхности, то $\mu\partial G = 0$. Тройной интеграл по множеству $G$ такой же, как и по множеству $\overline{G}$.

При фиксированных $(x, y) \in G_1$ функция $R(x, y, z)$ непрерывна по $z$ на отрезке $[\psi(x, y); \varphi(x, y)]$, непрерывно дифференцируема на интервале $(\psi(x, y); \varphi(x, y))$ и $\frac{\partial R}{\partial z}$ имеет конечные пределы в концах интервала. С учётом теоремы 4.16 эта функция непрерывно дифференцируема на $[\psi(x, y); \varphi(x, y)]$, и по формуле Ньютона–Лейбница
$$\int_{\psi(x, y)}^{\varphi(x, y)} \frac{\partial R(x, y, z)}{\partial z}\,dz = R(x, y, \varphi(x, y)) - R(x, y, \psi(x, y)).$$
Применяя сведение тройного интеграла к повторному, имеем
$$
\begin{aligned}
\iiint_G \frac{\partial R}{\partial z}\,dx\,dy\,dz &= \iint_{\overline{G_1}} dx\,dy \int_{\psi(x, y)}^{\varphi(x, y)} \frac{\partial R(x, y, z)}{\partial z}\,dz = \\
&= \iint_{\overline{G_1}} R(x, y, \varphi(x, y))\,dx\,dy - \iint_{\overline{G_1}} R(x, y, \psi(x, y))\,dx\,dy = \\
&= \iint_{\Gamma_{\varphi\uparrow}} R(x, y, z)\,dx\,dy - \iint_{\Gamma_{\psi\uparrow}} R(x, y, z)\,dx\,dy,
\end{aligned}
$$

<!-- figure: page=139, bbox=[422, 138, 638, 452], file=fig_21_1.png -->
> ![[fig_21_1.png]]
> *Рис. 21.1. Внешняя нормаль к границе канонической области $G$*

где последние два поверхностных интеграла второго рода берутся по верхним сторонам графиков соответствующих непрерывных функций на компакте $\overline{G_1}$ (см. определение 20.17). Внешняя сторона $\partial G$ соответствует верхней стороне графика функции $\varphi$ и нижней стороне графика функции $\psi$, поэтому в последнее выражение интегралы по внешним сторонам соответствующих кусков $\partial G$ войдут со знаком «$+$» (см. рис. 21.1).

Остался нерассмотренным интеграл $\iint_S R(x, y, z)\,dx\,dy$, где $S$ — часть цилиндрической поверхности, входящая в $\partial G$ (см. рис. 21.1). Но для этого интеграла соответствующая вектор-функция $\vec{a} = (0, 0, R)^T$, а вектор $\vec{\nu}$ нормали к $S$ ортогонален оси $z$, поэтому $(\vec{a}, \vec{\nu}) = 0$, и $\iint_S R\,dx\,dy = \iint_S (\vec{a}, \vec{\nu})\,dS = 0$. Окончательно имеем
$$\iiint_G \frac{\partial R}{\partial z}\,dx\,dy\,dz = \iint_{\partial G} R(x, y, z)\,dx\,dy,$$
где поверхностный интеграл второго рода берётся по внешней стороне $\partial G$. Аналогично, рассматривая $\overline{G}$ как простое множество относительно осей $x$ и $y$, получим
$$\iiint_G \frac{\partial P}{\partial x}\,dx\,dy\,dz = \iint_{\partial G} P(x, y, z)\,dy\,dz,$$
$$\iiint_G \frac{\partial Q}{\partial y}\,dx\,dy\,dz = \iint_{\partial G} Q(x, y, z)\,dz\,dx.$$
Складывая полученные три равенства, придём к нужной формуле. $\blacksquare$

Поверхностный интеграл второго рода в теории поля называют потоком векторного поля через выбранную сторону поверхности. Таким образом, поток непрерывно дифференцируемого векторного поля через внешнюю сторону границы канонической области в $\mathbb{R}^3$ равен тройному интегралу от дивергенции поля по всей области.

Имеет место следующее обобщение этой теоремы.

**Теорема 21.1$'$.** *Пусть $G$ — ограниченное открытое множество в $\mathbb{R}^3$, граница $\partial G$ которого состоит из конечного числа КГП. При этом $G$ разбивается на конечное число канонических областей $G_1, \ldots, G_N$. Это значит, что $\overline{G_1}, \ldots, \overline{G_N}$ образуют разбиение $\overline{G}$; разные $G_i$ не имеют общих точек, а $\overline{G_i}$ могут иметь лишь общие участки границ. Тогда $\iiint_G \operatorname{div}\vec{a}\,dx\,dy\,dz = \iint_{\partial G} (\vec{a}, d\vec{S})$, если векторное поле $\vec{a}$ непрерывно дифференцируемо в $\overline{G}$ (граница $G$ ориентирована внешней нормалью).*

$\square$ Для каждой $G_i$, $i = 1, \ldots, N$,
$$\iiint_{G_i} \operatorname{div}\vec{a}\,dx\,dy\,dz = \iint_{\partial G_i} (\vec{a}, d\vec{S}),$$
где поверхностный интеграл берётся по внешней стороне $\partial G_i$.

Суммируя эти равенства по $i$ от $1$ до $N$, имеем
$$\iiint_G \operatorname{div}\vec{a}\,dx\,dy\,dz = \sum_{i=1}^N \iint_{\partial G_i} (\vec{a}, d\vec{S}).$$
В последней сумме интегралы по общим участкам границ берутся дважды; внешние нормали к соседним $\partial G_i$ противоположно направлены, поэтому общие слагаемые уничтожаются. Остаётся $\iint_{\partial G} (\vec{a}, d\vec{S})$ по внешней стороне $\partial G$. $\blacksquare$

Формула Остроградского–Гаусса может применяться для нахождения объёмов трёхмерных фигур. Если эта формула применима к области $G$, то возьмём $P = x$, $Q = y$, $R = z$, тогда $\frac{\partial P}{\partial x} = \frac{\partial Q}{\partial y} = \frac{\partial R}{\partial z} = 1$ и
$$\iiint_G 3\,dx\,dy\,dz = \iint_{\partial G} (x\,dy\,dz + y\,dz\,dx + z\,dx\,dy),$$
откуда $\mu G = \frac{1}{3}\iint_{\partial G} (x\,dy\,dz + y\,dz\,dx + z\,dx\,dy)$, последний интеграл берётся по внешней стороне $\partial G$.

**Пример 21.1.** Так как шар радиуса $a$, заданный неравенством $x^2 + y^2 + z^2 \le a^2$, — замыкание канонической области $G$, то его объём $V = \frac{1}{3}\iint_{\partial G} (x\,dy\,dz + y\,dz\,dx + z\,dx\,dy) = \frac{1}{3} \cdot 4\pi a^3$ (см. пример 20.11). С другой стороны, если объём шара считать известным из других соображений, то интеграл из примера 20.11 можно вычислить как $3V = 4\pi a^3$.

**Теорема 21.2 (геометрический смысл дивергенции).** *Пусть вектор-функция $\vec{a}(x, y, z)$ непрерывно дифференцируема в окрестности точки $M_0 \in \mathbb{R}^3$. Тогда*
$$\operatorname{div}\vec{a}(M_0) = \lim_{k \to \infty} \frac{\iint_{\partial G_k} (\vec{a}, d\vec{S})}{\mu G_k},$$
*где $G_1 \supset G_2 \supset \ldots \supset G_k \supset \ldots \ni M_0$ — последовательность канонических областей таких, что вектор-функция $\vec{a}$ непрерывно дифференцируема в $\overline{G_1}$ и $\lim_{k \to \infty} \operatorname{diam} G_k = 0$ (например, последовательность окрестностей точки $M_0$, радиусы которых стремятся к нулю); интегралы берутся по внешней стороне $\partial G_k$.*

$\square$ По теореме Остроградского–Гаусса
$$\iint_{\partial G_k} (\vec{a}, d\vec{S}) = \iiint_{G_k} \operatorname{div}\vec{a}\,dx\,dy\,dz \equiv \iiint_{\overline{G_k}} \operatorname{div}\vec{a}\,dx\,dy\,dz.$$
По теореме 19.15 о среднем последний интеграл равен
$$\operatorname{div}\vec{a}(M_k) \cdot \iiint_{\overline{G_k}} dx\,dy\,dz = \operatorname{div}\vec{a}(M_k) \cdot \mu G_k,$$
где $M_k \in \overline{G_k}$ (здесь использовано то, что функция $\operatorname{div}\vec{a}$ непрерывна в замыкании измеримой области $G_k$).

Легко показать, что всегда $\operatorname{diam}\overline{X} = \operatorname{diam} X$, где $X \subset \mathbb{R}^n$. В самом деле, пусть $\operatorname{diam} X = d$, и точки $A, B \in \overline{X}$. Тогда существуют последовательности точек $A_k \in X$, $B_k \in X$, $k = 1, 2, \ldots$, такие, что $\lim_{k \to \infty} A_k = A$, $\lim_{k \to \infty} B_k = B$. Значит,
$$\forall \varepsilon > 0 \to \exists k_0 : \forall k \ge k_0 \longrightarrow \rho(A_k, A) < \varepsilon, \quad \rho(B_k, B) < \varepsilon;$$
$$\rho(A, B) \le \rho(A, A_k) + \rho(A_k, B_k) + \rho(B_k, B) < \operatorname{diam} X + 2\varepsilon = d + 2\varepsilon.$$
Так как $\varepsilon > 0$ — любое, то $\rho(A, B) \le d$; следовательно, $\operatorname{diam}\overline{X} \le d$. Но $\operatorname{diam}\overline{X} \ge \operatorname{diam} X = d$, значит, $\operatorname{diam}\overline{X} = d$.

Возвращаясь к доказательству теоремы 21.2, имеем
$$\rho(M_k, M_0) \le \operatorname{diam}\overline{G_k} = \operatorname{diam} G_k \to 0 \quad \text{при } k \to \infty,$$
и $\lim_{k \to \infty} M_k = M_0$. В силу непрерывности функции $\operatorname{div}\vec{a}$ в точке $M_0$,
$$\operatorname{div}\vec{a}(M_0) = \lim_{k \to \infty} \operatorname{div}\vec{a}(M_k) = \lim_{k \to \infty} \frac{\iint_{\partial G_k} (\vec{a}, d\vec{S})}{\mu G_k}. \quad \blacksquare$$

В упражнениях 11.17 и 14.2 указана схема доказательств того, что мера множества в $\mathbb{R}^2$ и значения криволинейных интегралов первого и второго рода не зависят от выбора прямоугольных систем координат в пространствах соответствующих размерностей. Усложняя рассуждения, можно доказать, что мера множества в $\mathbb{R}^3$ и значения поверхностных интегралов первого и второго рода не зависят от выбора прямоугольных систем координат. После этого можно утверждать, что дивергенция векторного поля не зависит от выбора прямоугольной системы координат в $\mathbb{R}^3$.

В формуле Остроградского–Гаусса, как и в формуле Грина, каноничность области $G$ нужна только для упрощения доказательства. Формула Остроградского–Гаусса выполняется для ограниченного открытого множества $G$, граница которого является объединением конечного числа КГП, и для векторного поля $\vec{a}$, непрерывно дифференцируемого в замыкании множества $G$ (этот факт мы примем без доказательства).

## § 3. Формула Стокса

**Теорема 21.3 (формула Стокса).** *Пусть*

$1^\circ$ *Вектор-функция $\vec{a} = (P, Q, R)^T$ непрерывно дифференцируема в области $G \subset \mathbb{R}_{xyz}^3$;*

$2^\circ$ *$S$ — дважды непрерывно дифференцируемая ПГП, заданная уравнением $\vec{r} = \vec{r}(u, v)$, $(u, v) \in \overline{D}$, где к области $D$ применима формула Грина, а граница $D$ — простая замкнутая кусочно-гладкая кривая $\gamma$, причём $S \subset G$;*

$3^\circ$ *ориентация $S$ согласована с ориентацией её края $\Gamma$.*

*Тогда $\int_\Gamma (\vec{a}, d\vec{r}) = \iint_S (\operatorname{rot}\vec{a}, d\vec{S})$.*

**Замечание.** Под дважды непрерывно дифференцируемостью $S$ понимается дважды непрерывная дифференцируемость вектор-функции $\vec{r}(u, v)$ в $\overline{D}$.

$\square$ Параметризуем кривую $\gamma$: $u = u(t)$, $v = v(t)$, $t \in [\alpha; \beta]$, так, что при возрастании $t$ от $\alpha$ к $\beta$ кривая $\gamma$ обходится в положительном направлении в плоскости $\mathbb{R}_{uv}^2$. Функции $u$ и $v$ непрерывны на отрезке $[\alpha; \beta]$ и отрезок этот разбивается на конечное число отрезков, на каждом из которых они непрерывно дифференцируемы. Так как $\Gamma$ является образом $\gamma$ при биективном отображении вектор-функцией $\vec{r}(u, v) = (x(u, v), y(u, v), z(u, v))^T$, то $\Gamma$ также параметризуется параметром $t \in [\alpha; \beta]$:
$$x = x(u(t), v(t)), \quad y = y(u(t), v(t)), \quad z = z(u(t), v(t)).$$
При этом, как отмечалось в § 3 главы XX, со стороны поверхности, ориентированной нормалью $\vec{\nu} = +\frac{[\vec{r}_u, \vec{r}_v]}{|[\vec{r}_u, \vec{r}_v]|}$, обход $\Gamma$, соответствующий возрастанию $t$, также осуществляется против часовой стрелки (т.е. эта ориентация $S$ согласована с ориентацией $\Gamma$, соответствующей возрастанию $t$). Из равенства $\vec{r}'(t) = u'(t) \cdot \vec{r}_u + v'(t)\vec{r}_v$ следует, что кривая $\Gamma$ является гладкой на всех промежутках изменения $t$, на которых является гладкой кривая $\gamma$ (см. конец § 1 главы XX), и, следовательно, в целом, в силу биективности отображения, $\Gamma$ — простая замкнутая кусочно-гладкая кривая. Тогда
$$
\begin{aligned}
\int_\Gamma P(x, y, z)\,dx &= \int_\alpha^\beta P(x(u(t), v(t)), y(u(t), v(t)), z(u(t), v(t))) x'(t)\,dt = \\
&= \int_\alpha^\beta P(x(u(t), v(t)), y(u(t), v(t)), z(u(t), v(t))) \times \\
&\qquad\qquad \times (x_u \cdot u'(t) + x_v \cdot v'(t))\,dt = \int_\gamma (P \cdot x_u\,du + P \cdot x_v\,dv)
\end{aligned}
$$
(при преобразовании криволинейного интеграла второго рода в $\mathbb{R}_{xyz}^3$ в интеграл по отрезку и затем при преобразовании интеграла по отрезку в криволинейный интеграл второго рода в $\mathbb{R}_{uv}^2$ учтено, что направление обхода кривой в обоих случаях соответствует возрастанию $t$).

Последний интеграл по формуле Грина преобразуем в двойной интеграл по области $D$, получим
$$\iint_D \left(\frac{\partial}{\partial u}\left(P\frac{\partial x}{\partial v}\right) - \frac{\partial}{\partial v}\left(P\frac{\partial x}{\partial u}\right)\right) du\,dv.$$
Здесь использовано то, что функции $x_u$ и $x_v$ непрерывно дифференцируемы в $\overline{D}$ в силу дважды непрерывной дифференцируемости $x(u, v)$. Преобразуем этот двойной интеграл:
$$\iint_D \left(\frac{\partial P}{\partial u}\frac{\partial x}{\partial v} + P\frac{\partial^2 x}{\partial u\,\partial v} - \frac{\partial P}{\partial v}\frac{\partial x}{\partial u} - P\frac{\partial^2 x}{\partial v\partial u}\right) du\,dv.$$
Смешанные частные производные, взятые в разном порядке, равны (это следует из дважды непрерывной дифференцируемости функции $x(u, v)$ в $D$). Преобразуя $\frac{\partial P}{\partial u}$ и $\frac{\partial P}{\partial v}$ как частные производные сложных функций, приведём интеграл к виду
$$
\begin{aligned}
&\iint_D \left(\left(\frac{\partial P}{\partial x}\frac{\partial x}{\partial u} + \frac{\partial P}{\partial y}\frac{\partial y}{\partial u} + \frac{\partial P}{\partial z}\frac{\partial z}{\partial u}\right)\frac{\partial x}{\partial v} - \right. \\
&\qquad\qquad \left. - \left(\frac{\partial P}{\partial x}\frac{\partial x}{\partial v} + \frac{\partial P}{\partial y}\frac{\partial y}{\partial v} + \frac{\partial P}{\partial z}\frac{\partial z}{\partial v}\right)\frac{\partial x}{\partial u}\right) du\,dv = \\
&\qquad = \iint_D \left(\frac{\partial P}{\partial z} \cdot \frac{D(z, x)}{D(u, v)} - \frac{\partial P}{\partial y} \cdot \frac{D(x, y)}{D(u, v)}\right) du\,dv = \\
&\qquad\qquad\qquad\qquad = \iint_S \left(\frac{\partial P}{\partial z}\,dz\,dx - \frac{\partial P}{\partial y}\,dx\,dy\right)
\end{aligned}
$$
(здесь использованы формула для вычисления поверхностного интеграла второго рода из § 4 главы XX и соответствие данной ориентации $S$ знаку «$+$» в формуле для $\vec{\nu}$).

Аналогично
$$
\begin{aligned}
\int_\Gamma Q(x, y, z)\,dy &= \iint_S \left(\frac{\partial Q}{\partial x}\,dx\,dy - \frac{\partial Q}{\partial z}\,dy\,dz\right), \\
\int_\Gamma R(x, y, z)\,dz &= \iint_S \left(\frac{\partial R}{\partial y}\,dy\,dz - \frac{\partial R}{\partial x}\,dz\,dx\right).
\end{aligned}
$$
Складывая полученные три равенства, имеем
$$
\begin{aligned}
\int_\Gamma (P\,dx + Q\,dy + R\,dz) &= \\
= \iint_S \left(\left(\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}\right) dy\,dz + \left(\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}\right) dz\,dx + \right. \\
\left. + \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dx\,dy\right),
\end{aligned}
$$
т.е.
$$\int_\Gamma (\vec{a}, d\vec{r}) = \iint_S (\operatorname{rot}\vec{a}, d\vec{S}). \quad \blacksquare$$

Криволинейный интеграл второго рода по простой замкнутой кусочно-гладкой кривой в теории поля называют циркуляцией векторного поля вдоль замкнутого контура. Таким образом, циркуляция непрерывно дифференцируемого векторного поля вдоль замкнутого контура равна при выполнении условий теоремы 21.3 потоку ротора этого векторного поля через ту сторону поверхности, натянутой на этот контур, с которой обход контура виден против часовой стрелки.

Формула Стокса сохраняется для ориентируемых КГП в следующем виде.

**Теорема 21.3$'$.** *Пусть*

1) *вектор-функция $\vec{a} = (P, Q, R)^T$ непрерывно дифференцируема в области $G \subset \mathbb{R}_{xyz}^3$;*

2) *$S$ — ориентируемая КГП (см. определения 20.11 и 20.14) такая, что все ПГП $S_i$ дважды непрерывно дифференцируемы и задаются уравнениями $\vec{r} = \vec{r}(u, v)$, $(u, v) \in \overline{D_i}$, $i = 1, 2, \ldots, N$, где к областям $D_i$ применима формула Грина, а границы $D_i$ — простые замкнутые кусочно-гладкие кривые $\gamma_i$, причём $S \subset G$;*

3) *ориентация $S$ согласована с ориентацией её края $\Gamma$.*

*Тогда $\int_\Gamma (\vec{a}, d\vec{r}) = \iint_S (\operatorname{rot}\vec{a}, d\vec{S})$.*

$\square$ В самом деле, если $S = \bigcup_{i=1}^N S_i$, где $S_i$, $i = 1, 2, \ldots, N$, — ПГП, имеющие общие точки разве что по своим краям $\Gamma_i$, то
$$\int_{\Gamma_i} (\vec{a}, d\vec{r}) = \iint_{S_i} (\operatorname{rot}\vec{a}, d\vec{S}), \quad i = 1, 2, \ldots, N, \tag{21.2}$$
где ориентации $\Gamma_i$ и $S_i$ согласованы. Из определения 20.14 ориентируемой КГП следует, что согласование ориентаций можно осуществить так, чтобы на всех имеющихся общих участках краёв $\Gamma_i$ и $\Gamma_j$, $i \ne j$, ориентации $\Gamma_i$ и $\Gamma_j$ были противоположны. Тогда, суммируя равенства (21.2) по $i$ от $1$ до $N$, получим
$$\sum_{i=1}^N \int_{\Gamma_i} (\vec{a}, d\vec{r}) = \iint_S (\operatorname{rot}\vec{a}, d\vec{S}),$$
причём в выражении, стоящем слева, взаимно уничтожаются интегралы по противоположно ориентированным общим участкам краёв. Тогда если $\Gamma$ — край КГП $S$, то
$$\int_\Gamma (\vec{a}, d\vec{r}) = \iint_S (\operatorname{rot}\vec{a}, d\vec{S});$$
ориентации $S$ и $\Gamma$ согласованы. $\blacksquare$

Мы отмечали выше (пример 20.15), что край КГП не обязан быть связной кривой. В этом случае $\int_\Gamma (\vec{a}, d\vec{r})$ — это сумма интегралов по всем участкам связности.

Заметим, что если в формуле Стокса изменить ориентацию $S$, то для согласованности нужно изменить и ориентацию $\Gamma$; оба выражения изменят знак, и равенство сохранится.

Для быстрого запоминания координатной записи формулы Стокса нужно понимать, что последнее из трёх слагаемых в поверхностном интеграле второго рода в точности повторяет подынтегральное выражение в формуле Грина, а остальные получаются из него циклическими перестановками переменных. И вообще, формула Грина получается из формулы Стокса в случае поверхности, целиком лежащей в плоскости $Oxy$.

**Теорема 21.4 (геометрический смысл проекции ротора на произвольное направление).** *Пусть вектор-функция $\vec{a}(x, y, z)$ непрерывно дифференцируема в окрестности точки $M_0 \in \mathbb{R}^3$; $\vec{\nu}$ — произвольный единичный вектор. Тогда*
$$(\operatorname{rot}\vec{a}, \vec{\nu})(M_0) = \lim_{k \to \infty} \frac{\int_{\Gamma_k} (\vec{a}, d\vec{r})}{\mu S_k},$$
*где $\Gamma_k$, $k = 1, 2, \ldots$, — последовательность окружностей, лежащих в плоскости, проходящей через точку $M_0$ перпендикулярно вектору $\vec{\nu}$, центры которых — точка $M_0$, а радиусы стремятся к нулю; $\mu S_k$ — площади кругов $S_k$, ограниченных этими окружностями; направление обхода $\Gamma_k$ из конца вектора $\vec{\nu}$ видно против часовой стрелки.*

$\square$ Применим формулу Стокса к кривой $\Gamma_k$ и поверхности $S_k$:
$$\int_{\Gamma_k} (\vec{a}, d\vec{r}) = \iint_{S_k} (\operatorname{rot}\vec{a}, d\vec{S}) = \iint_{S_k} (\operatorname{rot}\vec{a}, \vec{\nu})\,dS$$

<!-- figure: page=147, bbox=[425, 140, 598, 452], file=fig_21_2.png -->
> ![[fig_21_2.png]]
> *Рис. 21.2. Ориентация круга $S_k$ и окружности $\Gamma_k$*

(ориентации $\Gamma_k$ и $S_k$ такие, как на рис. 21.2, поверхностный интеграл в формуле Стокса приведён к интегралу первого рода). Здесь $S_k$ — круг как ПГП, являющаяся частью плоскости; если внутренность этого круга рассмотреть как область $G_k \subset \mathbb{R}_{uv}^2$, то ПГП $S_k$ может быть параметризована так:
$$\vec{r} = \vec{r}_0 + \vec{e}_1 u + \vec{e}_2 v, \quad (u, v) \in \overline{G_k},$$
где $\vec{r}_0$ — радиус-вектор точки $M_0$, $\vec{e}_1$ и $\vec{e}_2$ — ортонормированный базис в $\mathbb{R}_{uv}^2$. Тогда поверхностный интеграл первого рода приводится к двойному интегралу
$$\iint_{\overline{G_k}} (\operatorname{rot}\vec{a}, \vec{\nu}) \cdot |[\vec{r}_u, \vec{r}_v]|\,du\,dv = \iint_{\overline{G_k}} (\operatorname{rot}\vec{a}, \vec{\nu})\,du\,dv,$$
так как $|[\vec{r}_u, \vec{r}_v]| = |[\vec{e}_1, \vec{e}_2]| = 1$. В последнем интеграле подынтегральное выражение — функция от $u$ и $v$. По теореме о среднем 19.15 этот интеграл равен
$$(\operatorname{rot}\vec{a}, \vec{\nu})(M_k) \cdot \iint_{\overline{G_k}} du\,dv = (\operatorname{rot}\vec{a}, \vec{\nu})(M_k) \cdot \mu\overline{G_k} = (\operatorname{rot}\vec{a}, \vec{\nu})(M_k) \cdot \mu S_k,$$
где $M_k \in \overline{G_k}$ или, если $M_k$ рассматривать как точку поверхности $S_k$, $M_k \in S_k$. Так $\rho(M_k, M_0) \to 0$ (это расстояние не превосходит радиуса круга $S_k$), то $\lim_{k \to \infty} M_k = M_0$. В силу непрерывности функции $(\operatorname{rot}\vec{a}, \vec{\nu})$ в точке $M_0$
$$(\operatorname{rot}\vec{a}, \vec{\nu})(M_0) = \lim_{k \to \infty} (\operatorname{rot}\vec{a}, \vec{\nu})(M_k) = \lim_{k \to \infty} \frac{\int_{\Gamma_k} (\vec{a}, d\vec{r})}{\mu S_k}. \quad \blacksquare$$

В упражнении 14.2 указана схема доказательства того, что значения криволинейного интеграла первого и второго рода не зависят от выбора прямоугольной системы координат.

Так как площадь круга $S_k$ также не зависит от выбора прямоугольной системы координат, то проекция ротора на любое направление (а значит, и сам ротор) не зависит от выбора прямоугольной правой системы координат в $\mathbb{R}^3$.

## § 4. Потенциальные векторные поля. Независимость криволинейного интеграла второго рода от пути интегрирования

**Определение 21.5.** Непрерывно дифференцируемая скалярная функция $u$ называется потенциалом непрерывного векторного поля $\vec{a} = (P, Q, R)^T$ в области $G \subset \mathbb{R}^3$, если в этой области $\vec{a} = \operatorname{grad} u$ (т.е. $P = \frac{\partial u}{\partial x}$, $Q = \frac{\partial u}{\partial y}$, $R = \frac{\partial u}{\partial z}$). Аналогичное определение даётся для области $G \subset \mathbb{R}^2$; там $\vec{a} = (P, Q)^T$, $P = \frac{\partial u}{\partial x}$, $Q = \frac{\partial u}{\partial y}$.

**Определение 21.6.** Векторное поле $\vec{a}$ называется потенциальным в области $G \subset \mathbb{R}^3$ (или $\mathbb{R}^2$), если оно имеет потенциал в этой области.

**Определение 21.7.** Пусть ориентированная кусочно-гладкая кривая в $\mathbb{R}^2$ или $\mathbb{R}^3$ задаётся уравнением $\vec{r} = \vec{r}(t)$, $t \in [a; b]$, причём точка, соответствующая значению параметра $t = a$ является начальной, а соответствующая значению $t = b$ — конечной. Кривая называется замкнутой, если начальная и конечная точки её совпадают (сравнить с определением 6.13 неориентированной простой замкнутой кривой).

**Теорема 21.5.** *Пусть вектор-функция $\vec{a}$ непрерывна в области $G \subset \mathbb{R}^3$ (или $\mathbb{R}^2$). Тогда следующие 3 утверждения равносильны.*

$1^\circ$ *$\int_\Gamma (\vec{a}, d\vec{r}) = 0$ по любой замкнутой кусочно-гладкой кривой $\Gamma \subset G$.*

$2^\circ$ *$\int_\gamma (\vec{a}, d\vec{r})$ по кусочно-гладкой кривой $\gamma \subset G$ зависит только от начальной и конечной точек кривой, но не зависит от самой кривой.*

$3^\circ$ *Векторное поле $\vec{a}$ имеет потенциал.*

*При выполнении каждого из этих условий $\int_\gamma (\vec{a}, d\vec{r}) = u(B) - u(A)$, где $A$ — начальная, $B$ — конечная точка кривой, $u$ — потенциал.*

$\square$ Рассмотрим случай $\mathbb{R}^3$ (случай $\mathbb{R}^2$ разбирается аналогично).

$1^\circ \Rightarrow 2^\circ$ (см. рис. 21.3). Рассмотрим две кусочно-гладкие кривые $\gamma_1$ и $\gamma_2$ с общим началом $A$ и концом $B$. Они образуют замкнутую ориентированную кусочно-гладкую кривую $\Gamma$ (сначала из точки $A$ движемся к точке $B$ по кривой $\gamma_1$, затем обратно из $B$ в $A$ по кривой $\gamma_2$). Тогда
$$0 = \int_\Gamma (\vec{a}, d\vec{r}) = \int_{A\gamma_1 B} + \int_{B\gamma_2 A} = \int_{A\gamma_1 B} - \int_{A\gamma_2 B}, \quad \text{т.е.} \quad \int_{A\gamma_1 B} = \int_{A\gamma_2 B}$$
(интегралы по кривым $\gamma_1$ и $\gamma_2$ с общими началом $A$ и концом $B$ совпадают). Отметим, что кривая $\Gamma$ может иметь точки самопересечения, т.е. не обязана являться простой замкнутой.

<!-- figure: page=150, bbox=[70, 178, 250, 445], file=fig_21_3.png -->
> ![[fig_21_3.png]]
> *Рис. 21.3. Две кривые $\gamma_1$ и $\gamma_2$ с общим началом $A$ и концом $B$*

<!-- figure: page=150, bbox=[70, 490, 255, 838], file=fig_21_4.png -->
> ![[fig_21_4.png]]
> *Рис. 21.4. Путь интегрирования в области $G$*

$2^\circ \Rightarrow 3^\circ$. Пусть $A = (x_0, y_0, z_0) \in G$ — фиксированная точка, $B = (x, y, z) \in G$ — произвольная точка. Так как $\int_\gamma (\vec{a}, d\vec{r})$ зависит только от начальной и конечной точек кривой, то выражение $u(x, y, z) = \int_A^B (\vec{a}, d\vec{r})$ определяет однозначную функцию точки $B$, не зависящую от кусочно-гладкой кривой $\gamma$ с началом в $A$ и концом в $B$. Докажем, что $u$ — потенциал векторного поля $\vec{a}$.

Так как $G$ — область, то точка $B$ входит в $G$ вместе с некоторой окрестностью, и для достаточно малых $\tau$ точка $C(x + \tau, y, z)$ и весь отрезок $BC$ целиком принадлежат $G$ (см. рис. 21.4). Тогда
$$
\begin{aligned}
u(x + \tau, y, z) - u(x, y, z) &= \int_A^C (\vec{a}, d\vec{r}) - \int_A^B (\vec{a}, d\vec{r}) = \int_B^C (\vec{a}, d\vec{r}) = \\
&= \int_B^C P(\xi, \eta, \zeta)\,d\xi + Q(\xi, \eta, \zeta)\,d\eta + R(\xi, \eta, \zeta)\,d\zeta.
\end{aligned}
$$
Этот интеграл не зависит от кусочно-гладкой кривой, соединяющей точки $B$ и $C$, его можно брать по отрезку $BC$. Параметризуем отрезок $BC$: $\xi = t$, $\eta = y$, $\zeta = z$, $t \in [x; x + \tau]$ ($x, y, z$ — фиксированные числа, координаты точки $B$; $t$ — параметр). Если $\tau < 0$, то отрезок $BC$ всё равно пробегается от $B$ к $C$; в этом случае ориентация отрезка соответствует убыванию $t$. Тогда
$$u(x + \tau, y, z) - u(x, y, z) = \int_x^{x+\tau} P(t, y, z)\,dt = P(\tau_0, y, z) \cdot \tau,$$
где $\tau_0 = \tau_0(\tau) \in [x; x + \tau]$; здесь применена теорема о среднем для определённого интеграла по отрезку.

Так как $\lim_{\tau \to 0} \tau_0(\tau) = x$, а функция $P$ непрерывна по первому аргументу, то $\lim_{\tau \to 0} P(\tau_0, y, z) = P(x, y, z)$ и существует
$$\frac{\partial u}{\partial x}(x, y, z) = \lim_{\tau \to 0} \frac{u(x + \tau, y, z) - u(x, y, z)}{\tau} = \lim_{\tau \to 0} P(\tau_0, y, z) = P(x, y, z).$$
Аналогично, $\frac{\partial u}{\partial y} = Q$, $\frac{\partial u}{\partial z} = R$. Значит, функция $u$ непрерывно дифференцируема в области $G$ и является потенциалом поля $\vec{a}$.

$3^\circ \Rightarrow 1^\circ$. Пусть $P = \frac{\partial u}{\partial x}$, $Q = \frac{\partial u}{\partial y}$, $R = \frac{\partial u}{\partial z}$ в области $G$; $\gamma$ — произвольная кусочно-гладкая кривая в $G$, параметризуемая параметром $t$: $x = x(t)$, $y = y(t)$, $z = z(t)$, $t \in [\alpha; \beta]$; $A = (x(\alpha), y(\alpha), z(\alpha))$ — начало, $B = (x(\beta), y(\beta), z(\beta))$ — конец кривой. Тогда
$$
\begin{aligned}
\int_\gamma (P\,dx + Q\,dy + R\,dz) &= \int_\alpha^\beta \left(\frac{\partial u}{\partial x}x'(t) + \frac{\partial u}{\partial y}y'(t) + \frac{\partial u}{\partial z}z'(t)\right) dt = \\
&= \int_\alpha^\beta \frac{d}{dt}(u(x(t), y(t), z(t)))\,dt = \\
&= u(x(\beta), y(\beta), z(\beta)) - u(x(\alpha), y(\alpha), z(\alpha)) = u(B) - u(A).
\end{aligned}
$$
Для замкнутой кусочно-гладкой кривой $\Gamma \subset G$ начало и конец совпадают, т.е. $A = B$ и $\int_\Gamma (\vec{a}, d\vec{r}) = 0$.

Попутно доказано, что при наличии потенциала для кривой $\gamma$ с началом $A$ и концом $B$ интеграл равен $u(B) - u(A)$. Равенство $\int_A^B (\vec{a}, d\vec{r}) = u(B) - u(A)$ является аналогом формулы Ньютона–Лейбница для потенциальных полей. $\blacksquare$

**Замечание.** Потенциал непрерывного векторного поля определяется однозначно с точностью до прибавления произвольной постоянной $C$.

$\square$ В самом деле, пусть непрерывная вектор-функция $\vec{a}$ имеет два потенциала $u$ и $v$ в области $G$. Тогда если $A$ — фиксированная, а $B$ — произвольная точка области $G$, то $\int_A^B (\vec{a}, d\vec{r}) = u(B) - u(A) = v(B) - v(A)$, т.е. $u(B) = v(B) + u(A) - v(A)$. Так как $u(A) - v(A) = C$ (постоянная величина), то $u(B) = v(B) + C$ для любой точки $B \in G$. $\blacksquare$

Для дальнейшего нам понадобятся определения нескольких типов односвязных областей в $\mathbb{R}^2$ и $\mathbb{R}^3$. Отметим, что имеет место теорема Жордана.

**Теорема 21.6.** *Любая замкнутая кусочно-гладкая кривая на плоскости является общей границей двух непересекающихся открытых множеств $G_1$ и $G_2$, одно из которых ограничено («внутренняя область»), другое неограничено («внешняя область»).*

Эту теорему мы приводим без доказательства. В дальнейшем будем считать подобные факты геометрически очевидными.

**Определение 21.8.** Область $G \subset \mathbb{R}^2$ называется односвязной, если любая замкнутая кусочно-гладкая кривая $\Gamma \subset G$ является границей ограниченного открытого множества $D$, целиком принадлежащего $G$.

Односвязность области надо представлять себе так, что область не имеет «дырок», а граница её является связным множеством. Если из плоскости выбросить точку или любой компакт $F$, то оставшееся множество будет областью, но не односвязной. Любая простая замкнутая кусочно-гладкая кривая такая, что выбрасываемый компакт лежит внутри этой кривой, ограничивает открытое множество, которое не принадлежит целиком данной области, так как содержит то, что выбрасывается.

Теорема Жордана была бы не нужна, если под замкнутой кусочно-гладкой кривой понимать такую кусочно-гладкую кривую на плоскости, которая является границей некоторого ограниченного открытого множества.

**Определение 21.9.** Замкнутой КГП называется такая КГП, которая является границей некоторого ограниченного открытого множества в $\mathbb{R}^3$.

**Определение 21.10.** Область $G \subset R^3$ называется объёмно односвязной, если любая замкнутая КГП $S \subset G$ является границей ограниченного открытого множества $D$, целиком принадлежащего $G$.

Объёмную односвязность области в $\mathbb{R}^3$ надо представлять так, что область не имеет «дырок», а граница её является связным множеством. Если из $\mathbb{R}^3$ выбросить точку или любой компакт, то оставшееся множество будет областью, но не объёмно односвязной.

**Определение 21.11.** Область $G \subset \mathbb{R}^3$ называется поверхностно односвязной, если любая замкнутая кусочно-гладкая кривая $\Gamma \subset G$ является краем КГП $S$, целиком принадлежащей $G$.

**Замечание.** Для полной строгости изложения здесь нужно утверждение, аналогичное теореме Жордана (для каждой замкнутой кусочно-гладкой кривой в $\mathbb{R}^3$ найдётся КГП, краем которой является данная кривая). Как мы уже отмечали, такой факт придётся считать геометрически очевидным.

<!-- figure: page=153, bbox=[472, 222, 662, 460], file=fig_21_5.png -->
> ![[fig_21_5.png]]
> *Рис. 21.5. Поверхность $S$ с краем $\Gamma$, не пересекающая компакт $F$*

<!-- figure: page=153, bbox=[472, 560, 650, 795], file=fig_21_6.png -->
> ![[fig_21_6.png]]
> *Рис. 21.6. Контур, охватывающий выброшенную прямую*

Если из $\mathbb{R}^3$ выбросить точку или любой компакт $F$ (см. рис. 21.5), то оставшееся множество будет поверхностно односвязной областью, так как на любую замкнутую кусочно-гладкую кривую $\Gamma$, не имеющую общих точек с выброшенным компактом, можно «натянуть» КГП $S$, также не имеющую общих точек с $F$. А вот если из $\mathbb{R}^3$ выбросить прямую (см. рис. 21.6), то оставшееся множество будет областью, но не поверхностно односвязной, так как на «обруч», насаженный на эту прямую, невозможно «натянуть» КГП, не имеющую общих точек с этой прямой.

**Теорема 21.7.** *Если непрерывно дифференцируемое векторное поле $\vec{a} = (P, Q)^T$ потенциально в области $G \subset \mathbb{R}^2$, то $\frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}$ в области $G$. Обратно, если в односвязной области $G \subset \mathbb{R}^2$ для непрерывно дифференцируемого векторного поля $\vec{a} = (P, Q)^T$ выполняется равенство $\frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}$, то поле $\vec{a}$ потенциально в $G$.*

$\square$ Если поле потенциально, то найдётся непрерывно дифференцируемая функция $u$ такая, что $P = \frac{\partial u}{\partial x}$, $Q = \frac{\partial u}{\partial y}$ (так как $P$ и $Q$ — непрерывно дифференцируемые функции, то $u$ — дважды непрерывно дифференцируемая функция в $G$). Тогда
$$\frac{\partial^2 u}{\partial x\partial y} = \frac{\partial^2 u}{\partial y\partial x}, \quad \text{т.е.} \quad \frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}.$$

Обратно, пусть $\frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}$ в односвязной области $G$, а $\Gamma$ — замкнутая кусочно-гладкая кривая в $G$. В силу односвязности $G$ кривая $\Gamma$ является границей ограниченного открытого множества $D \subset G$. По формуле Грина (мы приняли без доказательства, что формула Грина справедлива в этом общем случае)
$$\int_\Gamma (P\,dx + Q\,dy) = \iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dx\,dy = 0$$
(граница считается положительно ориентированной). Так как $\int_\Gamma (\vec{a}, d\vec{r}) = 0$ по любой замкнутой кусочно-гладкой кривой в $G$, то поле $\vec{a}$ потенциально в области $G$. $\blacksquare$

Условие односвязности области $G$ во второй части теоремы 21.7 существенно. В неодносвязной области условие $\frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}$ не является достаточным для потенциальности поля.

**Пример 21.2.** Векторное поле $\vec{a} = \left(-\frac{y}{x^2 + y^2}, \frac{x}{x^2 + y^2}\right)^T$ не является потенциальным в области $G = \mathbb{R}^2 \setminus \{(0, 0)\}$, хотя условие $\frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}$ выполнено.

$\square$ Сразу отметим, что область $G$ не является односвязной (плоскость, из которой выброшена точка). Так как $P = -\frac{y}{x^2 + y^2}$, $Q = \frac{x}{x^2 + y^2}$, то $\frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y} = \frac{y^2 - x^2}{(x^2 + y^2)^2}$. Рассмотрим теперь $\int_\Gamma (\vec{a}, d\vec{r})$ по окружности $x = a\cos t$, $y = a\sin t$, $0 \le t \le 2\pi$, пробегаемой в сторону возрастания $t$, т.е. против часовой стрелки.

Имеем
$$\int_\Gamma \frac{x\,dy - y\,dx}{x^2 + y^2} = +\int_0^{2\pi} \frac{a\cos t \cdot a\cos t + a\sin t \cdot a\sin t}{a^2}\,dt = \int_0^{2\pi} dt = 2\pi \ne 0.$$

Так как по некоторой замкнутой гладкой кривой, лежащей в области $G$, циркуляция поля $\vec{a}$ отлична от нуля, то поле не является потенциальным в области $G$. $\blacksquare$

Приведём трёхмерный аналог теоремы 21.7.

**Теорема 21.8.** *Если непрерывно дифференцируемое векторное поле $\vec{a}$ потенциально в области $G \subset \mathbb{R}^3$, то $\operatorname{rot}\vec{a} = \vec{0}$ в области $G$. Обратно, если в поверхностно односвязной области $G \subset \mathbb{R}^3$ для непрерывно дифференцируемого векторного поля $\vec{a}$ выполняется равенство $\operatorname{rot}\vec{a} = \vec{0}$, то поле $\vec{a}$ потенциально в $G$.*

$\square$ Если поле потенциально, то найдётся непрерывно дифференцируемая вектор-функция $u$ такая, что $\vec{a} = \operatorname{grad} u$ (так как $\vec{a}$ — непрерывно дифференцируемая вектор-функция, то функция $u$ дважды непрерывно дифференцируема в $G$). Тогда $\operatorname{rot}\vec{a} = \operatorname{rot}\operatorname{grad} u = \vec{0}$ в $G$ (свойство $6^\circ$ в § 1 этой главы).

Обратно, пусть $\operatorname{rot}\vec{a} = 0$ в поверхностно односвязной области $G$, а $\Gamma$ — замкнутая кусочно-гладкая кривая в $G$. В силу поверхностной односвязности $G$ кривая $\Gamma$ является краем КГП $S \subset G$. Будем считать, что можно применить формулу Стокса (то, что поверхность $S$ разбивается на дважды непрерывно дифференцируемые ПГП, в теореме Стокса несущественно, но очень упрощает доказательство). Из общего варианта формулы Грина, принятого нами без доказательства, следует, что эта формула применима к плоским областям, образами замыканий которых при отображении на $S$ являются ПГП, входящие в $S$. Тогда по теореме Стокса
$$\int_\Gamma (\vec{a}, d\vec{r}) = \iint_S (\operatorname{rot}\vec{a}, d\vec{S}) = 0.$$
Так как $\int_\Gamma (\vec{a}, d\vec{r}) = 0$ по любой замкнутой кусочно-гладкой кривой в области $G$, то поле $\vec{a}$ потенциально в $G$. $\blacksquare$

Условие поверхностной односвязности области $G$ во второй части теоремы 21.8 существенно.

**Пример 21.3.** Векторное поле $\vec{a} = \left(-\frac{y}{x^2 + y^2}, \frac{x}{x^2 + y^2}, 0\right)^T$ не является потенциальным в области $G$, полученной выбрасыванием из $\mathbb{R}^3$ прямой $x = y = 0$, хотя $\operatorname{rot}\vec{a} = \vec{0}$.

$\square$ Отметим, что область $G$ не является поверхностно односвязной. Легко видеть, что $\operatorname{rot}\vec{a} = \vec{0}$ в $G$ ($\frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x}$ как в примере 21.2, а остальные частные производные, входящие в выражение для $\operatorname{rot}\vec{a}$, равны 0). Вместе с тем, если $\Gamma$ — окружность $x = a\cos t$, $y = a\sin t$, $z = 0$, $0 \le t \le 2\pi$ (как в примере 21.2), то $\int_\Gamma (\vec{a}, d\vec{r}) = \int_\Gamma \frac{x\,dy - y\,dx}{x^2 + y^2} = 0$; поле $\vec{a}$ не является потенциальным в $G$. $\blacksquare$

**Пример 21.4.** Доказать, что центральное поле $\vec{a} = f(r)\vec{r}$, где $\vec{r} = (x, y, z)^T$, $r = |\vec{r}| = \sqrt{x^2 + y^2 + z^2}$, $f$ — непрерывно дифференцируемая функция одной переменной во всех ненулевых точках — потенциально в области $G = \mathbb{R}^3 \setminus \{(0, 0, 0)\}$.

$\square$ Область $G$ является поверхностно односвязной (пространство $\mathbb{R}^3$ с выколотой точкой). Поэтому достаточно проверить, что $\operatorname{rot}\vec{a} = \vec{0}$ в области $G$. По свойству $8^\circ$ в § 1 этой главы
$$\operatorname{rot}(f(r)\vec{r}) = f(r)\operatorname{rot}\vec{r} + [\operatorname{grad} f(r), \vec{r}].$$
Но $\operatorname{rot}\vec{r} = \begin{vmatrix} \vec{e}_1 & \vec{e}_2 & \vec{e}_3 \\ \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\ x & y & z \end{vmatrix} = \vec{0}$, так как частные производные всё время берутся от другой независимой переменной, а по свойству $14^\circ$ в § 1 этой главы
$$\operatorname{grad} f(r) = f'(r)\operatorname{grad} r.$$
Остаётся заметить, что
$$\operatorname{grad} r = \left(\frac{\partial r}{\partial x}, \frac{\partial r}{\partial y}, \frac{\partial r}{\partial z}\right)^T = \left(\frac{x}{r}, \frac{y}{r}, \frac{z}{r}\right)^T = \frac{1}{r}\vec{r},$$
поэтому $\operatorname{rot}(f(r)\vec{r}) = \left[\frac{f'(r)}{r}\vec{r}, \vec{r}\right] = \vec{0}$. $\blacksquare$

В частности, потенциальным является кулоновское поле $\vec{a} = \frac{q}{r^3}\vec{r}$ точечного заряда $q$, помещённого в начало координат.

## § 5. Соленоидальные векторные поля

**Определение 21.12.** Векторное поле $\vec{a}$ называется соленоидальным в области $G \subset \mathbb{R}^3$, если поток этого поля через любую замкнутую КГП $S \subset G$ равен нулю.

**Теорема 21.9.** *Если непрерывно дифференцируемое векторное поле $\vec{a}$ соленоидально в области $G \subset \mathbb{R}^3$, то $\operatorname{div}\vec{a} = 0$ в области $G$. Обратно, если в объёмно односвязной области $G \subset \mathbb{R}^3$ для непрерывно дифференцируемого векторного поля $\vec{a}$ выполняется равенство $\operatorname{div}\vec{a} = 0$, то поле $\vec{a}$ соленоидально в $G$.*

$\square$ Если точка $M_0 \in G$, то по теореме 21.2 о геометрическом смысле дивергенции
$$\operatorname{div}\vec{a}(M_0) = \lim_{k \to \infty} \frac{\iint_{\partial G_k} (\vec{a}, d\vec{S})}{\mu G_k},$$
где в качестве $G_k$ можно взять последовательность окрестностей точки $M_0$, радиусы которых стремятся к нулю. Так как все интегралы в этом равенстве равны нулю при $G_k \subset G$ (т.е. при $k \ge k_0$), то $\operatorname{div}\vec{a}(M_0) = 0$, а $M_0$ — произвольная точка $G$. Первая часть теоремы доказана.

Обратно, пусть $\operatorname{div}\vec{a} = 0$ в объёмно односвязной области $G$, а $S$ — замкнутая КГП в $G$. В силу объёмной односвязности $G$ поверхность $S$ является границей ограниченного открытого множества $D \subset G$. По формуле Остроградского–Гаусса (мы приняли без доказательства, что формула Остроградского–Гаусса справедлива в этом общем случае)
$$\iint_S (\vec{a}, d\vec{S}) = \iiint_D \operatorname{div}\vec{a}\,dx\,dy\,dz = 0$$
(поверхность $S$ ориентирована внешней нормалью). Так как $\iint_S (\vec{a}, d\vec{S}) = 0$ по любой замкнутой КГП в $G$, то поле $\vec{a}$ соленоидально в области $G$. $\blacksquare$

Условие объёмной односвязности области $G$ во второй части теоремы 21.9 существенно.

**Пример 21.5.** Исследовать соленоидальность центрального поля $\vec{a} = f(r)\vec{r}$ в области $G = \mathbb{R}^3 \setminus \{(0, 0, 0)\}$ (см. пример 21.4).

$\square$ Аналогично примеру 21.4
$$\operatorname{div}(f(r)\vec{r}) = f(r)\operatorname{div}\vec{r} + (\operatorname{grad} f(r), \vec{r}) = 3f(r) + \left(\frac{f'(r)}{r}\vec{r}, \vec{r}\right) = 3f(r) + \frac{f'(r)}{r} \cdot r^2 = 3f(r) + rf'(r), \quad r > 0$$
(здесь использованы свойства $7^\circ$ и $14^\circ$ из § 1 этой главы, а также равенства $\operatorname{div}\vec{r} = \frac{\partial x}{\partial x} + \frac{\partial y}{\partial y} + \frac{\partial z}{\partial z} = 3$ и $\operatorname{grad} f(r) = \frac{f'(r)}{r}\vec{r}$). Дивергенция центрального поля обращается в нуль для функций, удовлетворяющих дифференциальному уравнению $3f(r) + rf'(r) = 0$. Для нахождения общего решения этого уравнения проще всего домножить обе его части на $r^2$. Получим
$$3r^2 f(r) + r^3 f'(r) = 0, \quad \text{т.е.} \quad (r^3 f(r))' = 0,$$
откуда $r^3 f(r) = C$, т.е. $f(r) = \frac{C}{r^3}$, где $C$ — произвольная постоянная. Дивергенция центрального поля тождественно равна нулю тогда и только тогда, когда поле кулоновское.

Но область $G$ не является объёмно односвязной (пространство $\mathbb{R}^3$ с выколотой точкой), поэтому отсюда нельзя сделать вывод о соленоидальности поля во всей области $G$. Кулоновское поле $\vec{a} = \frac{q}{r^3}\vec{r}$, $q \ne 0$, соленоидально в любой объёмно односвязной области, не содержащей начала координат (например, в полупространстве, заданном неравенством $z > 0$), но не соленоидально во всей области $G = \mathbb{R}^3 \setminus \{(0, 0, 0)\}$. В самом деле, рассмотрим сферу $S$, заданную уравнением $x^2 + y^2 + z^2 = R^2$, т.е. $r = R$. Поток поля $\vec{a}$ через внешнюю сторону сферы нельзя найти по формуле Остроградского–Гаусса, так как поле не является непрерывным в шаре $D$, который ограничен этой сферой (разрыв в начале координат). Но если воспользоваться тем, что на сфере $r = R$, то
$$\iint_S (\vec{a}, d\vec{S}) = \iint_S \left(\frac{q}{r^3}\vec{r}, d\vec{S}\right) = \frac{q}{R^3} \iint_S (\vec{r}, d\vec{S}).$$
Здесь уже можно применить формулу Остроградского–Гаусса. Так как $\operatorname{div}\vec{r} = 3$, то поток равен $\frac{q}{R^3} \iiint_D 3\,dx\,dy\,dz = \frac{3q}{R^3} \cdot V$, где $V = \frac{4}{3}\pi R^3$ — объём шара. Поэтому поток кулоновского поля через внешнюю сторону сферы равен $4\pi q$ (простейшая форма закона Гаусса электростатики). Так как поток этот не равен нулю, то поле не является соленоидальным в области $G$. $\blacksquare$

Из этого примера можно сделать вывод, что степень расстояния в формуле закона Кулона (или в аналогичном законе всемирного тяготения) в конечном счёте обусловлена трёхмерностью нашего пространства. В этом случае $\operatorname{div}\vec{r} = 3$, и если поток центрального поля через любую замкнутую поверхность, не охватывающую источник, равен нулю, то это поле должно иметь вид $\vec{a} = \frac{q}{r^3}\vec{r}$.

В заключение отметим, что потенциальное поле характеризуется скалярной функцией $u$ (скалярный потенциал), а соленоидальное поле характеризуется векторной функцией $\vec{A}$, называемой векторным потенциалом.

**Определение 21.13.** Непрерывно дифференцируемая вектор-функция $\vec{A}$ называется векторным потенциалом непрерывного векторного поля $\vec{a}$ в области $G \subset \mathbb{R}^3$, если в этой области $\vec{a} = \operatorname{rot}\vec{A}$.

Легко видеть, что для непрерывно дифференцируемого векторного поля $\vec{a}$, имеющего в области $G$ векторный потенциал, $\operatorname{div}\vec{a} = 0$ в $G$ (из свойства $5^\circ$ в § 1 этой главы следует, что $\operatorname{div}\vec{a} = \operatorname{div}\operatorname{rot}\vec{A} = 0$). Поэтому в объёмно односвязной области из наличия векторного потенциала следует соленоидальность поля. В общем случае имеет место следующая теорема, которую мы доказывать не будем, так как в наш курс не входит теория векторного потенциала.

**Теорема 21.10.** *Если непрерывно дифференцируемое векторное поле $\vec{a}$ имеет векторный потенциал в области $G \subset \mathbb{R}^3$, то оно соленоидально в области $G$. Обратно, если непрерывно дифференцируемое векторное поле $\vec{a}$ соленоидально в области $G$ (или хотя бы $\operatorname{div}\vec{a} = 0$ в $G$), то любая точка из области $G$ имеет окрестность, в которой это поле имеет векторный потенциал.*

### Упражнения к главе XXI

21.1. Упростить выражения (здесь $\vec{a}, \vec{b}$ — непрерывно дифференцируемые векторные поля, $\vec{c}$ — постоянный вектор, $\vec{r} = (x, y, z)^T$):

а) $\operatorname{grad}(\vec{a}, \vec{r})$; б) $\operatorname{grad}((\vec{a}, \vec{r})(\vec{b}, \vec{r}))$;

в) $\operatorname{grad}(\vec{a}, \vec{b}, \vec{r})$; г) $\operatorname{grad}|[\vec{a}, \vec{r}]|^2$;

д) $\operatorname{div}[\vec{c}, \vec{r}]$; е) $\operatorname{div}[\vec{r}, [\vec{c}, \vec{r}]]$;

ж) $\operatorname{rot}[\vec{c}, \vec{r}]$; з) $\operatorname{rot}[\vec{r}, [\vec{c}, \vec{r}]]$;

и) $\operatorname{rot}((\vec{r}, \vec{a})\vec{b})$.

21.2. Доказать, что $\operatorname{grad}\frac{1}{r} = -\frac{\vec{r}}{r^3}$, $r = |\vec{r}| = \sqrt{x^2 + y^2 + z^2}$. Найти общий вид функции, являющейся потенциалом кулоновского поля $\vec{a} = \frac{q}{r^3}\vec{r}$. Имеет ли кулоновское поле векторный потенциал:

а) во всей области определения;

б) в некоторой окрестности произвольной точки, отличной от начала координат?

21.3. Вычислить $\int_\Gamma \frac{x\,dy - y\,dx}{x^2 + y^2}$ по положительно ориентированной кусочно-гладкой замкнутой кривой на плоскости, если:

а) начало координат лежит вне кривой $\Gamma$;

б) кривая $\Gamma$ охватывает начало координат один раз;

в) кривая $\Gamma$ охватывает начало координат два раза (см. рис. 21.7).

<!-- figure: page=161, bbox=[148, 138, 275, 378], file=fig_21_7.png -->
> ![[fig_21_7.png]]
> *Рис. 21.7. Кривая $\Gamma$, дважды охватывающая начало координат*

Почему в случаях б) и в) нельзя применить формулу Грина непосредственно к данному интегралу?

21.4. Вычислить
$$\int_\Gamma ((x^2 + yz)\,dx + (y^2 + xz)\,dy + (z^2 + xy)\,dz)$$
по участку винтовой линии $x = a\cos t$, $y = a\sin t$, $z = bt$, $0 \le t \le 2\pi$:

а) непосредственно;

б) по отрезку, соединяющему начало и конец кривой, применяя теорему 21.5;

в) заметив, что
$$(x^2 + yz, y^2 + xz, z^2 + xy)^T = \operatorname{grad}\left(\frac{x^3 + y^3 + z^3}{3} + xyz\right).$$

21.5. Применяя теорему 21.5, вычислить интеграл по любой кусочно-гладкой кривой в области определения векторного поля с началом в точке $A$ и концом в точке $B$:

а) $\int_\Gamma ((x^4 + 4xy^3)\,dx + (6x^2 y^2 - 5y^4)\,dy)$, $A = (3, 1)$, $B = (1, 2)$;

б) $\int_\Gamma \frac{x\,dx + y\,dy + z\,dz}{\sqrt{x^2 + y^2 + z^2}}$, $A = (2, 2, 1)$, $B = (-3, 4, 0)$;

в) $\int_\Gamma \frac{x\,dy - y\,dx}{x^2 + y^2}$, $A = (2, 2)$, $B = (1, \sqrt{3})$.

В последнем примере считать, что кривая $\Gamma$ лежит в полуплоскости $x > 0$.

21.6. Применяя теорему Остроградского–Гаусса, вычислить:

а) $\iint_S ((x^2 + z)\,dx\,dy + (2y + e^z)\,dz\,dx)$ по внутренней стороне эллипсоида $\frac{x^2}{4} + y^2 + \frac{z^2}{9} = 1$;

б) $\iint_S (z^2\,dy\,dz + z^3 x^3\,dx\,dy)$ по внешней стороне полусферы $(x - a)^2 + (y - b)^2 + z^2 = R^2$, $z \ge 0$;

в) $\iint_S yz^2\,dz\,dx$ по внешней стороне цилиндрической поверхности $x^2 + y^2 = a^2$, $0 \le z \le 1$ (указание: в примерах б) и в) поверхность не является замкнутой; для применения теоремы Остроградского–Гаусса нужно рассмотреть также интегралы по «крышкам», дополняющим поверхности до замкнутых).

21.7. Применяя теорему Стокса, вычислить
$$\int_\Gamma ((y^2 - z^2)\,dx + (z^2 - x^2)\,dy + (x^2 - y^2)\,dz)$$
по линии пересечения поверхности куба $0 \le x \le a$, $0 \le y \le a$, $0 \le z \le a$ плоскостью $x + y + z = \frac{3a}{2}$; обход линии пересечения виден из точки $(0, 0, 1)$ против часовой стрелки.

21.8. Дважды непрерывно дифференцируемая функция $u(x, y, z)$ называется гармонической в области $G \subset \mathbb{R}^3$, если $\Delta u = 0$ в области $G$. Найти все гармонические в области $G = \mathbb{R}^3 \setminus \{(0, 0, 0)\}$ функции вида $u = f(r)$, где $r = \sqrt{x^2 + y^2 + z^2}$, $f$ — дважды непрерывно дифференцируемая функция при $r > 0$.

21.9. Доказать, что $\operatorname{div}(u\operatorname{grad} u) = u\Delta u + |\operatorname{grad} u|^2$ для дважды непрерывно дифференцируемого поля $u(x, y, z)$.

21.10. Применяя результат упражнения 21.9, доказать, что если функция $u(x, y, z)$ дважды непрерывно дифференцируема в замыкании области $G \subset \mathbb{R}^3$, к которой применима теорема Остроградского–Гаусса, и гармонична в $G$, то $\iint_{\partial G} (u\operatorname{grad} u, d\vec{S}) = \iiint_G |\operatorname{grad} u|^2\,dx\,dy\,dz$ (граница $\partial G$ ориентирована внешней нормалью). Вывести отсюда теорему единственности для гармонических функций: если две дважды непрерывно дифференцируемые в $\overline{G}$ и гармонические в $G$ функции $u_1$ и $u_2$ совпадают на границе $G$, то они совпадают во всей области $G$.

21.11. Доказать первую часть теоремы 21.10.

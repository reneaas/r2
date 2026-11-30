# Oppgaver: Følger og rekker


:::::::::::::::{exercise} Oppgave 1

:::::::::::::{part} a
Følgen $\{a_n\}$ er gitt ved 

$$
a_n = 2^{n + 1} \qfor n \in \natural
$$


Finn de 5 første leddene i følgen.


:::::{answer}
$$
4, 8, 16, 32, 64
$$

::::{solution}

$$
\begin{align*}
a_1 &= 2^{1 + 1} = 4 \\
\\
a_2 &= 2^{2 + 1} = 8 \\
\\
a_3 &= 2^{3 + 1} = 16 \\
\\
a_4 &= 2^{4 + 1} = 32 \\
\\
a_5 &= 2^{5 + 1} = 64 \\
\end{align*}
$$



Dermed er de fem første leddene i følgen

$$
4, 8, 16, 32, 64
$$

::::
:::::

:::::::::::::


:::::::::::::{part} b
Følgen $\{b_m\}$ er gitt ved 

$$
b_m = \dfrac{1}{m + 1} \qfor m \in \natural
$$

Finn de 5 første leddene i følgen.


:::::{answer}
$$
\dfrac{1}{2}, \dfrac{1}{3}, \dfrac{1}{4}, \dfrac{1}{5}, \dfrac{1}{6}
$$

::::{solution}

$$
\begin{align*}
b_1 &= \dfrac{1}{1 + 1} = \dfrac{1}{2} \\
\\
b_2 &= \dfrac{1}{2 + 1} = \dfrac{1}{3} \\
\\
b_3 &= \dfrac{1}{3 + 1} = \dfrac{1}{4} \\
\\
b_4 &= \dfrac{1}{4 + 1} = \dfrac{1}{5} \\
\\
b_5 &= \dfrac{1}{5 + 1} = \dfrac{1}{6}
\end{align*}
$$

Altså er de fem første leddene i følgen

$$
\dfrac{1}{2}, \dfrac{1}{3}, \dfrac{1}{4}, \dfrac{1}{5}, \dfrac{1}{6}
$$

::::
:::::

:::::::::::::


:::::::::::::{part} c
Følgen $\{c_k\}$ er gitt ved 

$$
c_k = (k - 2)^2 \qfor k \in \natural
$$

Finn de 5 første leddene i følgen.



:::::{answer}
$$
1, 0, 1, 4, 9
$$

::::{solution}
$$
\begin{align*}
c_1 &= (1 - 2)^2 = 1 \\
\\
c_2 &= (2 - 2)^2 = 0 \\
\\
c_3 &= (3 - 2)^2 = 1 \\
\\
c_4 &= (4 - 2)^2 = 4 \\
\\
c_5 &= (5 - 2)^2 = 9
\end{align*}
$$


Altså er de fem første leddene i følgen

$$
1, 0, 1, 4, 9
$$

::::
:::::


:::::::::::::




:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 2
:::::::::::::{part} a
En følge $\{a_n\}$ er gitt ved 

$$
a_{n + 1} = 3a_n + 2 \qfor n \in \natural \qder a_1 = 2
$$

Bestem de 5 første leddene i følgen.


:::::{answer}
$$
2, 8, 26, 80, 242
$$

::::{solution}
$$
\begin{align*}
a_2 &= 3a_1 + 2 = 3\cdot 2 + 2 = 8 \\
\\
a_3 &= 3a_2 + 2 = 3\cdot 8 + 2 = 26 \\
\\
a_4 &= 3a_3 + 2 = 3\cdot 26 + 2 = 80 \\
\\
a_5 &= 3a_4 + 2 = 3\cdot 80 + 2 = 242
\end{align*}
$$

Dermed er de fem første leddene i følgen 

$$
2, 8, 26, 80, 242
$$

::::
:::::

:::::::::::::



:::::::::::::{part} b
En følge $\{b_m\}$ er gitt ved 

$$
b_{m + 1} = \dfrac{b_m}{2} \qfor m \in \natural \qder b_1 = 400
$$

Bestem de 5 første leddene i følgen.


:::::{answer}
$$
400, 200, 100, 50, 25
$$

::::{solution}
$$
\begin{align*}
b_2 &= \dfrac{b_1}{2} = \dfrac{400}{2} = 200 \\
\\
b_3 &= \dfrac{b_2}{2} = \dfrac{200}{2} = 100 \\
\\
b_4 &= \dfrac{b_3}{2} = \dfrac{100}{2} = 50 \\
\\
b_5 &= \dfrac{b_4}{2} = \dfrac{50}{2} = 25
\end{align*}
$$

Dermed er de fem første leddene i følgen 

$$
400, 200, 100, 50, 25
$$

::::
:::::

:::::::::::::


:::::::::::::{part} c
En følge $\{c_k\}$ er gitt ved 

$$
c_{k + 1} = 4c_k \qfor k \in \natural \qder c_3 = 16
$$

Bestem de 5 første leddene i følgen.


:::::{answer}

$$
1, 4, 16, 64, 256
$$

::::{solution}
Vi har at $c_3 = 16$ som betyr at

$$
c_2 = \dfrac{c_3}{4} = 4 \qog c_1 = \dfrac{c_2}{4} = 1
$$

De resterende leddene får vi ved:

$$
c_4 = 4c_3 = 4 \cdot 16 = 64
$$

og 

$$
c_5 = 4c_4 = 4 \cdot 64 = 256
$$

Altså er de fem første leddene i følgen

$$
1, 4, 16, 64, 256
$$
::::
:::::


:::::::::::::


:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 3
:::::::::::::{part} a
En rekke er gitt ved 

$$
S = \sum_{n = 1}^5 (2n + 5)
$$

Bestem $S$.


:::::{answer}
$$
S = \sum_{n = 1}^5 (2n + 5) = 55
$$

::::{solution}
$$
\begin{align*}
S &= \sum_{n = 1}^5 (2n + 5) \\
\\
&= (2\cdot 1 + 5) + (2\cdot 2 + 5) + (2\cdot 3 + 5) + (2\cdot 4 + 5) + (2\cdot 5 + 5) \\
\\
&= 7 + 9 + 11 + 13 + 15 \\
\\
&= 55
\end{align*}
$$
::::
:::::

:::::::::::::


:::::::::::::{part} b
En rekke er gitt ved 

$$
R = \sum_{m = 1}^4 (2^m + 1)
$$

Bestem $R$.


:::::{answer}
$$
R = \sum_{m = 1}^4 (2^m + 1) = 34
$$


::::{solution}
$$
\begin{align*}
R &= \sum_{m = 1}^4 (2^m + 1) \\
\\
&= (2^1 + 1) + (2^2 + 1) + (2^3 + 1) + (2^4 + 1) \\
\\
&= 3 + 5 + 9 + 17 \\
\\
&= 34
\end{align*}
$$
::::
:::::

:::::::::::::


:::::::::::::{part} c
En rekke er gitt ved 

$$
T = \sum_{k = 2}^6 (k^2 + 1)
$$

Bestem $T$.


:::::{answer}
$$
T = \sum_{k = 2}^6 (k^2 + 1) = 95
$$

::::{solution}
$$
\begin{align*}
T &= \sum_{k = 2}^6 (k^2 + 1) \\
\\
&= (2^2 + 1) + (3^2 + 1) + (4^2 + 1) + (5^2 + 1) + (6^2 + 1) \\
\\
&= 5 + 10 + 17 + 26 + 37 \\
\\
&= 95
\end{align*}
$$
::::
:::::
:::::::::::::


:::::::::::::::



---


:::::::::::::::{exercise} Oppgave 4
:::::::::::::{part} a
Gitt likningen

$$
\sum_{n = 1}^5 (3n + 2) = \sum_{k = 0}^4 a_k
$$

Bestem et mulig uttrykk for $a_k$.


:::::{answer}
$$
a_k = 3k + 5
$$

::::{solution}
Vi setter $k = n - 1$ slik at $n = k + 1$. Da får vi 

$$
\sum_{k = 0}^4 \left( 3(k + 1) + 2 \right) = \sum_{k = 0}^4 (3k + 5)
$$

som gir at 

$$
a_k = 3k + 5
$$
::::
:::::


:::::::::::::


:::::::::::::{part} b
Gitt likningen

$$
\sum_{m = 0}^{99} \dfrac{1}{3^{m + 1}} = \sum_{k = 1}^{100} b_k
$$

Bestem et mulig uttrykk for $b_k$.


:::::{answer}
$$
b_k = \frac{1}{3^k}
$$

::::{solution}
Vi setter $k = m + 1$ som gir $m = k - 1$. Da har vi at 

$$
\sum_{k = 1}^{100} b_k = \sum_{k = 1}^{100} \frac{1}{3^{k + 1 - 1}} = \sum_{k = 1}^{100} \frac{1}{3^k}
$$

Altså er 

$$
b_k = \frac{1}{3^k}
$$
::::
:::::


:::::::::::::



:::::::::::::{part} c
Gitt likningen

$$
\sum_{n = 1}^{10} \dfrac{1}{(n + 2)^2} = \sum_{k = x}^{y} \dfrac{1}{k^2}
$$

Bestem $x$ og $y$.


:::::{answer}
$$
x = 3 \and y = 12
$$

::::{solution}
Vi har at $k = n + 2$. 

Startverdien til $n$ er $n = 1$ som betyr at startverdien til $k$ er $k = 1 + 2 = 3$. 

Sluttverdien til $n$ er $n = 10$ som betyr at sluttverdien til $k$ er $k = 10 + 2 = 12$.

Dermed er 

$$
x = 3 \and y = 12
$$
::::
:::::


:::::::::::::


:::::::::::::{part} d
Gitt likningen

$$
\sum_{n = -5}^{5} 2^{n + 5} = \sum_{m = x}^{y} 2^m
$$

Bestem $x$ og $y$.


:::::{answer}

$$
x = 0 \and y = 10
$$

::::{solution}
Vi har at $m = n + 5$. 

Startverdien til $n$ er $n = -5$ som gir at startverdien til $m$ er $m = -5 + 5 = 0$.

Sluttverdien til $n$ er $n = 5$ som gir at sluttverdien til $m$ er $m = 5 + 5 = 10$.

Dermed er 

$$
x = 0 \and y = 10
$$
::::
:::::


:::::::::::::


:::::::::::::::


---



:::::::::::::::{exercise} Oppgave 5

:::::::::::::{part} a
En følge $\{F_n\}$ er gitt ved 

$$
F_{n + 2} = F_{n + 1} + F_n \qfor n \in \natural \qder F_1 = 1 \qog F_2 = 1
$$


Bestem de 5 første leddene i følgen.


:::::{answer}

$$
1, 1, 2, 3, 5
$$

::::{solution}
Vi har at $F_1 = 1$ og $F_2 = 1$. Da får vi 

$$
F_3 = F_2 + F_1 = 1 + 1 = 2
$$

$$
F_4 = F_3 + F_2 = 2 + 1 = 3
$$

$$
F_5 = F_4 + F_3 = 3 + 2 = 5
$$

Dermed er de fem første leddene i følgen

$$
1, 1, 2, 3, 5
$$
::::
:::::

:::::::::::::



:::::::::::::{part} b
En følge $\{G_n\}$ er gitt ved 

$$
G_{n + 2} = G_{n + 1}G_n \qfor n \in \natural \qder G_1 = 2 \qog G_2 = 3
$$

Bestem de 5 første leddene i følgen.


:::::{answer}
$$
2, 3, 6, 18, 108
$$

::::{solution}
Vi har at $G_1 = 2$ og $G_2 = 3$. Da får vi 

$$
G_3 = G_2 G_1 = 3 \cdot 2 = 6
$$

$$
G_4 = G_3 G_2 = 6 \cdot 3 = 18
$$

$$
G_5 = G_4 G_3 = 18 \cdot 6 = 108
$$

De fem første leddene i følgen er dermed 

$$
2, 3, 6, 18, 108
$$
::::
:::::


:::::::::::::


:::::::::::::::



---


:::::::::::::::{exercise} Oppgave 6

En legende sier som følger: [Carl Friedrich Gauss](https://en.wikipedia.org/wiki/Carl_Friedrich_Gauss), ca. 10 år gammel, var en forstyrrende elev og fikk angiveligvis som straff å summere de 100 første naturlige tallene. Læreren tenkte at dette ville holde Gauss opptatt en stund, men lille Gauss kom på en smart idé hvor han løste oppgaven umiddelbart. Han skrev opp summen av tallene på to måter: 

$$
\begin{align*}
S &= 1 + 2 + 3 + \ldots + 98 + 99 + 100 \\
\\
S &= 100 + 99 + 98 + \ldots + 3 + 2 + 1
\end{align*}
$$

Herfra brukte han et lurt grep som gjorde at han kunne bestemme $S$ med en likning.

:::::::::::::{part} a
Bruk strategien til Gauss til å finne verdien til $S$.


:::::{answer}
$$
S = 5050
$$

::::{solution}
$$
\begin{align*}
S &= 1 + 2 + 3 + \ldots + 98 + 99 + 100 \\
\\
S &= 100 + 99 + 98 + \ldots + 3 + 2 + 1 \\
\\
2S &= \underbrace{101 + 101 + 101 + \ldots + 101}_{100 \, \mathrm{ledd}} \\
\\
2S &= 101 \cdot 100 \\
\\
S &= \frac{101 \cdot 100}{2} = 5050
\end{align*}
$$

Dermed er summen av de 100 første naturlige tallene

$$
S = 5050
$$
::::
:::::

:::::::::::::


:::::::::::::{part} b
Bestem summen av rekka

$$
R = 2 + 4 + \ldots + 98 + 100
$$


:::::{answer}
$$
R = 2550
$$

::::{solution}
$$
\begin{align*}
R &= 2 + 4 + \ldots + 98 + 100 \\
\\
R &= 100 + 98 + \ldots + 4 + 2 \\
\\
2R &= \underbrace{102 + 102 + \ldots + 102}_{50 \, \mathrm{ledd}} \\
\\
2R &= 102 \cdot 50 \\
\\
R &= \frac{102 \cdot 50}{2} = 2550
\end{align*}
$$
::::
:::::


:::::::::::::


:::::::::::::{part} c
Bestem summen av rekka 

$$
T = 1 + 3 + \ldots + 97 + 99
$$


:::::{answer}

$$
T = 2500
$$

::::{solution}
$$
\begin{align*}
T &= 1 + 3 + \ldots + 97 + 99 \\
\\
T &= 99 + 97 + \ldots + 3 + 1 \\
\\
2T &= \underbrace{100 + 100 + \ldots + 100}_{50 \, \mathrm{ledd}} \\
\\
2T &= 100 \cdot 50 \\
\\
T &= \frac{100 \cdot 50}{2} = 2500
\end{align*}
$$
::::
:::::


:::::::::::::

:::::::::::::::


---



:::::::::::::::{exercise} Oppgave 7

En rekke er gitt ved

$$
S = \dfrac{1}{\sqrt{1} + \sqrt{2}} + \dfrac{1}{\sqrt{2} + \sqrt{3}} + \dfrac{1}{\sqrt{3} + \sqrt{4}} + \ldots + \dfrac{1}{\sqrt{99} + \sqrt{100}}
$$


:::::::::::::{part} a
:::{hint} Hint
Konjugatsetningen sier at $(a + b)(a - b) = a^2 - b^2$. 

Gang med noe i teller og nevner ved å bruke konjugatsetningen så du blir kvitt brøkene. Vi kaller det å **konjugere** uttrykket.
:::


Vis at 


$$
\dfrac{1}{\sqrt{x} + \sqrt{x + 1}} = \sqrt{x + 1} - \sqrt{x}
$$


::::{solution}
$$
\begin{align*}
\dfrac{1}{\sqrt{x} + \sqrt{x + 1}} &= \dfrac{1}{\sqrt{x} + \sqrt{x + 1}} \cdot \dfrac{\sqrt{x} - \sqrt{x + 1}}{\sqrt{x} - \sqrt{x + 1}} \\
\\
&= \dfrac{\sqrt{x} - \sqrt{x + 1}}{(\sqrt{x} + \sqrt{x + 1})(\sqrt{x} - \sqrt{x + 1})} \\
\\
&= \dfrac{\sqrt{x} - \sqrt{x + 1}}{\sqrt{x}^2 - \sqrt{x + 1}^2} \\
\\
&= \dfrac{\sqrt{x} - \sqrt{x + 1}}{x - (x + 1)} \\
\\
&= \dfrac{\sqrt{x} - \sqrt{x + 1}}{-1} \\
\\
&= \sqrt{x + 1} - \sqrt{x}
\end{align*}
$$
::::



:::::::::::::


:::::::::::::{part} b
Bestem $S$. 


:::::{answer}

$$
S = 9
$$

::::{solution}
$$
\begin{align*}
S &= \dfrac{1}{\sqrt{1} + \sqrt{2}} + \dfrac{1}{\sqrt{2} + \sqrt{3}} + \dfrac{1}{\sqrt{3} + \sqrt{4}} + \ldots + \dfrac{1}{\sqrt{99} + \sqrt{100}} \\
\\
&= \sum_{n = 1}^{99}\dfrac{1}{\sqrt{n} + \sqrt{n + 1}} \\
\\
&= \sum_{n = 1}^{99} (\sqrt{n + 1} - \sqrt{n}) \\
\\
&= \sum_{n = 1}^{99} \sqrt{n + 1} - \sum_{n = 1}^{99} \sqrt{n} \\
\\
&= \sum_{n = 2}^{100} \sqrt{n} - \sum_{n = 1}^{99} \sqrt{n} \\
\\
&= \sqrt{100} + \sum_{n = 2}^{99} \sqrt{n} - \sum_{n = 2}^{99} \sqrt{n} - \sqrt{1} \\
\\
&= \sqrt{100} - \sqrt{1} \\
\\
&= 10 - 1 \\
\\
&= 9
\end{align*}
$$
::::
:::::


:::::::::::::

:::::::::::::::
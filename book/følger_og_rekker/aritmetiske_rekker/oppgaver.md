# Oppgaver: Aritmetiske rekker


:::::::::::::::{exercise} Oppgave 1
:::::::::::::{part} a
En aritmetisk følge $\{a_n\}$ har startledd $2$ og differanse $5$.

Finn en eksplisitt formel for $a_n$.


:::::{answer}
$$
a_n = 5n - 3 \qfor n = 1, 2, 3, \ldots
$$

::::{solution}
Formelen for det $n$-te leddet er 

$$
a_n = a_1 + d(n - 1)
$$

Vi har at $a_1 = 2$ og $d = 5$ som gir

$$
a_n = 2 + 5(n - 1) = 2 + 5n - 5 = 5n - 3 \qfor n = 1, 2, 3, \ldots
$$
::::
:::::

:::::::::::::

:::::::::::::{part} b
En aritmetisk følge $\{b_n\}$ har startledd $-3$ og differanse $2$.

Finn en eksplisitt formel for $b_n$.

:::::{answer}
$$
b_n = 2n - 5 \qfor n = 1, 2, 3, \ldots
$$

::::{solution}
Startleddet er $b_1 = -3$ og differansen er $d = 2$. Da blir

$$
b_n = b_1 + d(n - 1) = -3 + 2(n - 1) = -3 + 2n - 2 = 2n - 5
$$

for $n = 1, 2, 3, \ldots$
::::

:::::
:::::::::::::


:::::::::::::{part} c
En aritmetisk følge $\{c_n\}$ har startledd $20$ og differanse $-3$.

Finn en eksplisitt formel for $c_n$.

:::::{answer}
$$
c_n = -3n + 23 \qfor n = 1, 2, 3, \ldots
$$

::::{solution}
Startleddet er $c_1 = 20$ og differansen er $d = -3$. Da blir formelen for det $n$-te leddet:

$$
c_n = c_1 + d(n - 1) = 20 - 3(n - 1) = 20 - 3n + 3 = -3n + 23
$$

for $n = 1, 2, 3, \ldots$
::::
:::::

:::::::::::::

:::::::::::::::


---


:::::::::::::::{exercise} Oppgave 2

:::::::::::::{part} a
En aritmetisk følge $\{a_n\}$ er gitt ved 

$$
3, 8, 13, 18, 23, \ldots
$$

Finn en eksplisitt formel for $a_n$.

:::::{answer}
$$
a_n = 5n - 2
$$

::::{solution}
Startleddet er $a_1 = 3$ og differansen er $d = 5$. Dermed blir

$$
a_n = a_1 + d(n - 1) = 3 + 5(n - 1) = 3 + 5n - 5 = 5n - 2
$$
::::
:::::

:::::::::::::

:::::::::::::{part} b
En aritmetisk følge $\{b_n\}$ er gitt ved

$$
50, 45, 40, 35, 30, \ldots
$$

Finn en eksplisitt formel for $b_n$.


:::::{answer}
$$
b_n = -5n + 55
$$

::::{solution}
Startleddet er $b_1 = 50$ og differansen er $d = -5$. Dermed blir

$$
b_n = b_1 + d(n - 1) = 50 - 5(n - 1) = 50 - 5n + 5 = -5n + 55
$$
::::
:::::

:::::::::::::


:::::::::::::{part} c
En aritmetisk følge $\{c_n\}$ er gitt ved

$$
-10, -3, 4, 11, 18, \ldots
$$

Finn en eksplisitt formel for $c_n$.


:::::{answer}
$$
c_n = 7n - 17
$$

::::{solution}
Startleddet er $c_1 = -10$ og differansen er $d = 7$. Dermed blir

$$
c_n = c_1 + d(n - 1) = -10 + 7(n - 1) = -10 + 7n - 7 = 7n - 17
$$
::::
:::::

:::::::::::::

:::::::::::::::


---



:::::::::::::::{exercise} Oppgave 3

:::::::::::::{part} a
En aritmetisk rekke er gitt ved

$$
S = 2 + 5 + 8 + 11 + \ldots + 50
$$


Finn summen av rekka.

:::::{answer}
$$
S = 442
$$

::::{solution}
Rekka har startledd $a_1 = 2$ med en differanse $d = 3$. Derfor får vi at 

$$
a_n = 2 + 3(n - 1) = 2 + 3n - 3 = 3n - 1
$$

Det siste leddet i rekka er lik $50$ som gir 

$$
a_n = 50 \liff 3n - 1 = 50 \liff 3n = 51
$$

som gir 

$$
n = 17
$$

Summen av rekka er derfor

$$
S = \dfrac{a_1 + a_{17}}{2} \cdot 17 = \frac{2 + 50}{2} \cdot 17 = 26 \cdot 17 = 442
$$

::::
:::::

:::::::::::::



:::::::::::::{part} b
En aritmetisk rekke er gitt ved

$$
S = 100 + 96 + 92 + \ldots + 4
$$

Finn summen av rekka.


:::::{answer}
$$
S = 1300
$$


::::{solution}
Rekka har startledd $a_1 = 100$ og differanse $d = -4$. Det $n$-te leddet er derfor gitt ved 

$$
a_n = 100 - 4(n - 1) = 100 - 4n + 4 = -4n + 104
$$

Det siste leddet i rekka er $a_n = 4$ som gir

$$
-4n + 104 = 4 \liff -4n = -100 \liff n = 25
$$

Altså er det $25$ ledd i rekka. Summen av rekka blir derfor

$$
S = \dfrac{a_1 + a_{25}}{2} \cdot 25 = \dfrac{100 + 4}{2} \cdot 25 = 52 \cdot 25 = 1300
$$

::::
:::::

:::::::::::::


:::::::::::::{part} c
En aritmetisk rekke er gitt ved 

$$
S = -8 - 3 + 2 + 7 + \ldots + 47
$$

Bestem summen av rekka.



:::::{answer}
$$
S = 234
$$

::::{solution}
Rekka har startledd $a_1 = -8$ og differanse $d = 5$. Det $n$-te leddet i rekka er derfor gitt ved

$$
a_n = -8 + 5(n - 1) = -8 + 5n - 5 = 5n - 13
$$

Det siste leddet i rekka er $a_n = 47$ som gir

$$
5n - 13 = 47 \liff 5n = 60 \liff n = 12
$$

Altså er det $12$ ledd i rekka. Summen av rekka blir derfor

$$
S = \dfrac{a_1 + a_{12}}{2} \cdot 12 = \dfrac{-8 + 47}{2} \cdot 12 = \dfrac{39}{2} \cdot 12 = 234
$$

::::
:::::


:::::::::::::


:::::::::::::::




---



:::::::::::::::{exercise} Oppgave 4
For en aritmetisk følge $\{a_n\}$ gjelder

$$
a_{n + 1} - a_n = 5 \qog a_1 = 3
$$

En rekke er gitt ved 

$$
S = a_1 + a_2 + a_3 + \ldots + a_{30}
$$

:::::::::::::{part} a
Finn summen av rekka. 


:::::{answer}
$$
S = 2265
$$

::::{solution}
Siden $a_{n + 1} - a_n = 5$ er $d = 5$ og $a_1 = 3$ som gir at 

$$
a_n = a_1 + d(n - 1) = 3 + 5(n - 1) = 5n - 2
$$

Det siste leddet i rekka blir da 

$$
a_{30} = 5 \cdot 30 - 2 = 150 - 2 = 148
$$

Summen av rekka blir derfor

$$
S = \dfrac{a_1 + a_{30}}{2} \cdot 30 = \dfrac{3 + 148}{2} \cdot 30 = \dfrac{151}{2} \cdot 30 = 151 \cdot 15 = 2265
$$
::::
:::::

:::::::::::::



En annen rekke er gitt ved 

$$
R = a_1 + a_3 + a_5 + \ldots + a_{29}
$$


:::::::::::::{part} b
Bestem $R$.


:::::{answer}
$$
R = 1095
$$

::::{solution}
Rekka $R$ er summen av annen hvert ledd i $\{a_n\}$. Dette betyr at rekka består av $15$ ledd. Det siste leddet er gitt ved 

$$
a_{29} = 5 \cdot 29 - 2 = 145 - 2 = 143
$$

Summen av rekka blir derfor

$$
R = \dfrac{a_1 + a_{29}}{2} \cdot 15 = \dfrac{3 + 143}{2} \cdot 15 = \dfrac{146}{2} \cdot 15 = 73 \cdot 15 = 1095
$$
::::
:::::

:::::::::::::


:::::::::::::::


---


:::::::::::::::{exercise} Oppgave 5
For en aritmetisk følge $\{a_n\}$ er

$$
a_7 - a_2 = 20 \qog a_3 = 5
$$

En rekke $S$ er gitt ved 

$$
S = a_1 + a_2 + a_3 + \ldots + a_{50}
$$

:::::::::::::{part} a
Bestem $S$.


:::::{answer}
$$
S = 4750
$$

::::{solution}
Siden $a_7 - a_2 = 20$ får vi at 

$$
a_7 - a_2 = (7 - 2)d = 5d = 20 \limplies d = 4
$$

Samtidig har vi at 

$$
a_3 = 5 \limplies a_1 = 5 - 2d = 5 - 8 = -3
$$

Dermed er 

$$
a_n = -3 + 4(n - 1) = 4n - 7
$$

Vi har derfor at 

$$
a_{50} = 4 \cdot 50 - 7 = 200 - 7 = 193
$$

som gir at summen av rekka blir


$$
\begin{align*}
S &= \dfrac{a_1 + a_{50}}{2} \cdot 50 \\
\\
&= \dfrac{-3 + 193}{2} \cdot 50 \\
\\
&= \dfrac{190}{2} \cdot 50 \\
\\
&= 95 \cdot 50 \\
\\
&= 4750
\end{align*}
$$
::::
:::::


:::::::::::::

En annen rekke $R$ er gitt ved 

$$
R = a_2 + a_4 + a_6 + \ldots + a_{50}
$$

:::::::::::::{part} b
Bestem $R$.


:::::{answer}
$$
R = 2425
$$


::::{solution}
Siden vi skal summere opp annenhvert ledd, så får rekka $25$ ledd. Vi har at startleddet i rekka blir:

$$
a_2 = a_1 + d = -3 + 4 = 1. 
$$

Da blir summen av rekka:

$$
\begin{align*}
R &= \dfrac{1 + 193}{2} \cdot 25 \\
\\
&= \dfrac{194}{2} \cdot 25 \\
\\
&= 97 \cdot 25 \\
\\
&= 2425
\end{align*}
$$
::::
:::::


:::::::::::::





:::::::::::::::


---



:::::::::::::::{exercise} Oppgave 6
Ta quizen!

::::::::{quiz-2}
:::::::{quiz-question}
La $\{a_n\}$ være en aritmetisk følge. Hvilket alternativ er riktig? 

::::::{quiz-answer}
---
correct:
---
$$
a_5 = \dfrac{a_3 + a_7}{2}
$$
::::::

::::::{quiz-answer}
$$
a_6 = \dfrac{a_5 + a_8}{2}
$$
::::::


::::::{quiz-answer}
$$
a_7 = \dfrac{a_5 + a_{10}}{2}
$$
::::::


::::::{quiz-answer}
$$
a_{9} = \dfrac{a_{7} + a_{12}}{2}
$$
::::::

:::::::



:::::::{quiz-question}
La $\{b_n\}$ være en aritmetisk følge. Hvilket alternativ er riktig?

::::::{quiz-answer}
---
correct:
---
$$
b_{15} = \dfrac{b_{11} + b_{19}}{2}
$$
::::::


::::::{quiz-answer}
$$
b_{5} = \dfrac{b_{3} + b_{8}}{2}
$$
::::::


::::::{quiz-answer}
$$
b_{21} = \dfrac{b_{16} + b_{23}}{2}
$$
::::::


::::::{quiz-answer}
$$
b_{8} = \dfrac{b_{6} + b_{11}}{2}
$$
::::::



:::::::


:::::::{quiz-question}
La $\{c_n\}$ være en aritmetisk følge. Hvilket alternativ er riktig?

::::::{quiz-answer}
---
correct:
---
$$
c_{20} = \dfrac{c_{18} + c_{22}}{2}
$$
::::::

::::::{quiz-answer}
$$
c_{15} = \dfrac{c_{12} + c_{17}}{2}
$$
::::::


::::::{quiz-answer}
$$
c_{10} = \dfrac{c_{8} + c_{13}}{2}
$$
::::::


::::::{quiz-answer}
$$
c_{5} = \dfrac{c_{1} + c_{7}}{2}
$$
::::::

:::::::


:::::::{quiz-question}
La $\{d_n\}$ være en aritmetisk følge. Hvilket alternativ er riktig?

::::::{quiz-answer}
---
correct:
---
$$
d_{11} = \dfrac{d_{7} + d_{15}}{2}
$$
::::::


::::::{quiz-answer}
$$
d_{16} = \dfrac{d_{13} + d_{18}}{2}
$$
::::::


::::::{quiz-answer}
$$
d_{50} = \dfrac{d_{45} + d_{54}}{2}
$$
::::::

::::::{quiz-answer}
$$
d_{67} = \dfrac{d_{62} + d_{73}}{2}
$$
::::::

:::::::



::::::::

:::::::::::::::


---




:::::::::::::::{exercise} Oppgave 7
I en aritmetisk følge $\{a_n\}$ er 

$$
a_1 + a_3 + a_5 = 21
$$


:::::::::::::{part} a 
Finn $a_3$.

:::::{answer}
$$
a_3 = 7
$$

::::{solution}
Leddet $a_3$ ligger midt mellom $a_1$ og $a_5$ i følgen $\{a_n\}$. Dermed vil gjennomsnittet av $a_1$ og $a_5$ være lik $a_3$:

$$
\dfrac{a_1 + a_5}{2} = a_3 \liff a_1 + a_5 = 2a_3
$$

Vi setter inn i likningen:

$$
a_3 + (a_1 + a_5) = 21
$$

$$
a_3 + 2a_3 = 21 \liff 3a_3 = 21 \liff a_3 = 7
$$

::::

:::::

:::::::::::::

I en aritmetisk følge $\{b_n\}$ er 

$$
b_1 + b_2 + b_3 + b_4 + b_5 = 25
$$

:::::::::::::{part} b
Finn $b_3$.


:::::{answer}
$$
b_3 = 5
$$

::::{solution}
Leddet $b_3$ ligger midt mellom $b_2$ og $b_4$ som betyr at gjennomsnittet av de to leddene er lik $b_3$:

$$
\dfrac{b_2 + b_4}{2} = b_3 \liff b_2 + b_4 = 2b_3
$$

Leddet $b_3$ ligger også midt mellom $b_1$ og $b_5$ som også betyr at 

$$
\dfrac{b_1 + b_5}{2} = b_3 \liff b_1 + b_5 = 2b_3
$$

Dermed blir likningen

$$
b_1 + b_2 + b_3 + b_4 + b_5 = 25
$$

$$
(b_1 + b_5) + b_3 + (b_2 + b_4) = 25
$$

$$
2b_3 + b_3 + 2b_3 = 25
$$

$$
5b_3 = 25
$$

$$
b_3 = 5
$$
::::

:::::

:::::::::::::


:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 8
I en aritmetisk følge $\{a_n\}$ er $a_3 = 8$.


:::::::::::::{part} a
Finn summen

$$
a_1 + a_3 + a_5
$$

:::::{answer}

$$
a_1 + a_3 + a_5 = 24
$$

::::{solution}
Leddet $a_3$ ligger midt mellom $a_1$ og $a_5$, så dermed er 

$$
\dfrac{a_1 + a_5}{2} = a_3 \liff a_1 + a_5 = 2a_3
$$

Dermed blir summen 

$$
\begin{align*}
a_1 + a_3 + a_5 &= (a_1 + a_5) + a_3 \\
\\
&= 2a_3 + a_3 \\
\\
&= 3a_3 \\
\\
&= 3 \cdot 8 \\
\\
&= 24
\end{align*}
$$
::::


:::::

:::::::::::::



:::::::::::::{part} b
Finn summen

$$
a_1 + a_2 + a_3 + a_4 + a_5
$$


:::::{answer}
$$
a_1 + a_2 + a_3 + a_4 + a_5 = 40
$$

::::{solution}
Vi har at 
* gjennomsittet av $a_1$ og $a_5$ er lik $a_3$. 
* gjennomsnittet av $a_2$ og $a_4$ er lik $a_3$. 

Da får vi at

$$
a_1 + a_5 = 2a_3 \and a_2 + a_4 = 2a_3
$$

Dermed blir summen 

$$
a_1 + a_2 + a_3 + a_4 + a_5 = 5a_3 = 5 \cdot 8 = 40
$$
::::
:::::


:::::::::::::


I en annen aritmetisk følge $\{b_n\}$ er $b_{100} = 400$ 


:::::::::::::{part} c
Finn summen

$$
b_1 + b_2 + \ldots + b_{199}
$$

:::::{answer}
$$
b_1 + b_2 + \ldots + b_{100} + \ldots + b_{199} = 79600
$$

::::{solution}
Vi har at 

$$
b_{100} = \dfrac{b_1 + b_{199}}{2} = \dfrac{b_{2} + b_{198}}{2} = \cdots = \dfrac{b_{99} + b_{101}}{2}
$$

Dermed er 

$$
\begin{align*}
b_1 + b_2 + \ldots + b_{100} + \ldots + b_{199} &= 199 b_{100} = 199 \cdot 400 = 79600
\end{align*}
$$
::::

:::::

:::::::::::::



:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 9
I en aritmetisk følge $\{a_n\}$ er

$$
a_1 + a_5 + a_9 = 0 \and a_9 = 8
$$

:::::::::::::{part} a
Finn en eksplisitt formel for $a_n$.


:::::{answer}
$$
a_n = 2n - 10
$$

::::{solution}
Vi har at $a_5$ er lik gjennomsnittet av $a_1$ og $a_9$ i følgen $\{a_n\}$:

$$
\dfrac{a_1 + a_9}{2} = a_5 \liff a_1 + a_9 = 2a_5
$$

Men da får vi at 

$$
a_1 + a_5 + a_9 = 0 \liff 3a_5 = 0 \liff a_5 = 0
$$


Siden summen av de tre leddene er lik $0$, må altså $a_5$ = 0. Og da må det også bety at $a_1 = -a_9 = -8$. 

Differansen i følgen $\{a_n\}$ blir da

$$
d = \dfrac{a_9 - a_5}{9 - 5} = \dfrac{8 - 0}{4} = 2
$$

Dermed kan vi skrive opp en eksplisitt formel for det $n$-te leddet i følgen:

$$
a_n = a_1 + (n - 1)d = -8 + (n - 1) \cdot 2 = -8 + 2n - 2 = 2n - 10
$$

::::
:::::

:::::::::::::

En rekke tilfredsstiller

$$
a_1 + a_2 + \ldots + a_{n} = 220
$$


:::::::::::::{part} b
Bestem hvor mange ledd det er i rekka.

:::::{answer}
$$
n = 20
$$

::::{solution}
Summen av rekka er generelt gitt ved

$$
S_n = \dfrac{a_1 + a_n}{2} \cdot n = \dfrac{-8 + 2n - 10}{2} \cdot n = \dfrac{2n - 18}{2} \cdot n = (n - 9)n
$$

Rekka skal være lik $220$ som gir likningen

$$
n(n - 9) = 220 \liff n^2 - 9n - 220 = 0
$$

Vi bruker $abc$-formelen:

$$
n = \dfrac{9 \pm \sqrt{(-9)^2 - 4 \cdot 1 \cdot (-220)}}{2 \cdot 1} = \dfrac{9 \pm \sqrt{81 + 880}}{2} = \dfrac{9 \pm \sqrt{961}}{2} = \dfrac{9 \pm 31}{2}
$$

Det vil bare være den positive løsningen som gir mening, og denne blir

$$
n = \dfrac{9 + 31}{2} = \dfrac{40}{2} = 20
$$

Altså er det $20$ ledd i rekka.


::::

:::::
:::::::::::::

:::::::::::::::

---


:::::::::::::::{exercise} Oppgave 10
I en aritmetisk følge $\{a_n\}$ er

$$
a_5 - a_2 = 9 \qog a_2 = -4
$$

:::::::::::::{part} a
Finn en eksplisitt formel for $a_n$.


:::::{answer}
$$
a_n = 3n - 10
$$

::::{solution}
Vi har at 

$$
a_5 - a_2 = 9 \and a_5 - a_2 = 3d
$$

som betyr at differansen er

$$
3d = 9 \liff d = 3
$$

Startleddet i rekka blir da

$$
a_1 = a_2 - d = -4 - 3 = -7
$$

Formelen for det $n$-te leddet er da 

$$
a_n = a_1 + d(n - 1) = -7 + 3(n - 1) = -7 + 3n - 3 = 3n - 10
$$


::::

:::::

:::::::::::::

Rekka $S$ er gitt ved 

$$
S = a_1 + a_2 + a_3 + \ldots + a_{100}
$$


:::::::::::::{part} b
Bestem $S$.

:::::{answer}
$$
S = 14150
$$

::::{solution}
Det siste leddet i rekka blir

$$
a_{100} = 3 \cdot 100 - 10 = 300 - 10 = 290
$$

Da blir summen av rekka lik:


$$
S = \dfrac{a_1 + a_{100}}{2} \cdot 100 = \dfrac{-7 + 290}{2} \cdot 100 = \dfrac{283}{2} \cdot 100 = 283 \cdot 50 = 14150
$$

::::
:::::

:::::::::::::

:::::::::::::::




---



:::::::::::::::{exercise} Oppgave 11
En rekke er gitt ved 

$$
S = \ln e^2 + \ln e^4 + \ln e^6 + \ldots + \ln e^{100} 
$$


:::::::::::::{part} a
Finn $S$.


:::::{answer}
$$
S = 2550
$$

::::{solution}
Vi skriver om uttrykket ved å bruke sammenhengen mellom $e^x$ og $\ln x$:

$$
\begin{align*}
S &= \ln e^2 + \ln e^4 + \ln e^6 + \ldots + \ln e^{100} \\
\\
&= 2 + 4 + 6 + \ldots + 100
\end{align*}
$$

Altså er dette en aritmetisk rekke med startledd $a_1 = 2$ og differanse $d = 2$. Det siste leddet i rekka er $a_n = 100$ som betyr at vi summerer opp de $50$ første partallene. Da får vi

$$
S = \dfrac{a_1 + a_{50}}{2} \cdot 50 = \dfrac{2 + 100}{2} \cdot 50 = 51 \cdot 50 = 2550
$$
::::
:::::

:::::::::::::

En annen rekke er gitt ved

$$
R = \ln 2 + \ln 4 + \ln 8 + \ldots + \ln 1024
$$

:::::::::::::{part} b
Finn $R$.


:::::{answer}
$$
R = 55 \ln 2
$$
::::{solution}
Vi starter med å uttrykke tallene som potenser av $2$ og bruker logaritmeregler for å skrive uttrykket rekka enklere:

$$
\begin{align*}
R &= \ln 2 + \ln 4 + \ln 8 + \ldots + \ln 1024 \\
\\
&= \ln 2 + \ln 2^2 + \ln 2^3 + \ldots + \ln 2^{10} \\
\\
&= \ln 2 + 2\cdot \ln 2 + 3 \cdot \ln 2 + \ldots + 10\cdot \ln 2 \\
\\
&= (1 + 2 + 3 + \ldots + 10)\cdot \ln 2 \\
\\
&= \dfrac{(10 + 1)}{2} \cdot 10 \cdot \ln 2 \\
\\
&= 55 \ln 2
\end{align*}
$$
::::
:::::


:::::::::::::


Gitt uttrykket:

$$
L = \log_2 \left(2 \cdot 4 \cdot 8 \cdot \ldots \cdot 8192\right)
$$


:::::::::::::{part} c
Bestem $L$.

:::::{answer}
$$
L = 91
$$

::::{solution}
Vi har at 

$$
\begin{align*}
L &= \log_2 \left(2 \cdot 4 \cdot 8 \cdot \ldots \cdot 8192\right) \\
\\
&= \log_2 2 + \log_2 4 + \log_2 8 + \ldots + \log_2 8192 \\
\\
&= \log_2 2 + \log_2 2^2 + \log_2 2^3 + \ldots + \log_2 2^{13} \\
\\
&= 1 + 2 + 3 + \ldots + 13 \\
\\
&= \dfrac{(13 + 1)}{2} \cdot 13 = 91
\end{align*}
$$
::::
:::::



:::::::::::::

:::::::::::::::

# Følger og rekker

:::{goals} 
* utforske egenskaper ved ulike rekker og gjøre rede for praktiske anvendelser av egenskaper ved rekker
:::


## Følger

En **følge** er en ordnet liste med tall. Som oftest har følgen et bestemt mønster, men det må den ikke nødvendigvis ha. I R2 så kommer vi likevel til å jobbe med følger som har bestemte mønsteret. For eksempel er 

$$
2, 4, 6, 8, 10
$$ 

en følge som består av fem **ledd**. Vi kaller det første tallet $a_1$ i følgen for det første **leddet**, det andre tallet $a_2$ for det andre leddet, og så videre. 
Det $n$-te leddet i en følge skriver vi som $a_n$. Følgen kan bestå av endelig mange ledd, eller det kan være uendelig mange ledd. 
Vi kaller $n$ for **indeksen** til det $n$-te leddet $a_n$. Fordi det er tungvint å skrive ut alle leddene i en følge $a_1, a_2, \ldots, a_n$, så har man blitt enige om at man bruker skrivemåten $\{a_n\}$ for å referere til følgen.

Merk at det naturligvis er lov å bruke andre bokstaver enn $n$. Vi kan like gjerne bruke $m$ eller $k$ når vi skriver følgen.


:::::::::::::::{summary} Definisjon: Følge
En følge $\{a_n\}$ er en ordnet liste med tall. Det $n$-te leddet i en følge skriver vi som $a_n$, og skriver følgen som

$$
\{a_n\} = a_1, \, a_2, \, a_3, \, \ldots
$$

Dersom følgen har $N$ ledd, så skriver vi noen ganger $\{a_n\}_{n=1}^N$ for å angi at indeksen går fra $n = 1$ til $n = N$.

$$
\{a_n\}_{n=1}^N  = a_1, a_2, a_3, \ldots, a_N
$$


:::::::::::::::


---


:::::::::::::::{example} Eksempel 1
Nedenfor vises noen kjente tallfølger.

::::::::{grid}
---
gutter: 2
columns: 12
---
::::::{grid-item-card}
---
columns: 6
---
**Partallene**
^^^
$$
\{2n\} = 2, 4, 6, 8, 10, \ldots
$$

::::::

::::::{grid-item-card}
---
columns: 6
---
**Oddetallene**
^^^
$$
\{2m - 1\} = 1, 3, 5, 7, 9, \ldots
$$

::::::


::::::{grid-item-card}
---
columns: 6
---
**Kvadrattallene**
^^^
$$
\{k^2\} = 1, 4, 9, 16, 25, \ldots
$$

::::::


::::::{grid-item-card}
---
columns: 6
---
**Stambrøkene**
^^^
$$
\left\{\dfrac{1}{\ell}\right\} = 1, \frac{1}{2}, \frac{1}{3}, \frac{1}{4}, \ldots
$$

::::::
::::::::


:::::::::::::::


:::::::::::::::{summary} Representasjoner av følger
Leddene i en følge kan representeres på to måter med

1. en **eksplisitt formel** som gir verdien til det $n$-te leddet direkte.
2. en **rekursjonsformel** som forteller hvordan vi finner det neste leddet dersom vi kjenner verdien til det forrige leddet.


::::::::{grid}
---
gutter: 2
columns: 12
---
::::::{grid-item-card}
---
columns: 6
---
**Eksplisitt formel**
^^^
$$
a_n = 3 + 2(n - 1)
$$

::::::

::::::{grid-item-card}
---
columns: 6
---
**Rekursjonsformel**
^^^
$$
a_{n + 1} = a_n + 2 \qder a_1 = 3
$$

::::::

::::::::



:::::::::::::::




:::::::::::::::{example} Eksempel 2
En følge $\{a_n\}$ er gitt ved den eksplisitte formelen 

$$
a_n = 2n + 3 \qfor n = 1, 2, 3, \ldots
$$

Finn de fem første leddene i følgen.


::::{solution}
---
open:
---
Vi regner ut verdiene i følgen for $n = 1, 2, 3, 4, 5$

:::{table}
width: 50%
labels: $n$, $a_n = 2n + 3$
$1$, $2 \cdot 1 + 3 = 5$
$2$, $2 \cdot 2 + 3 = 7$
$3$, $2 \cdot 3 + 3 = 9$
$4$, $2 \cdot 4 + 3 = 11$
$5$, $2 \cdot 5 + 3 = 13$
:::

Altså er de fem første leddene i følgen gitt ved 

$$
5, 7, 9, 11, 13
$$


::::


:::::::::::::::


---


:::::::::::::::{example} Eksempel 3
En tallfølge er definert som 

$$
a_{n + 1} = 2 a_n + 1 \qfor n = 1, 2, 3, \ldots \qder a_1 = 4.
$$

Bestem $a_4$ (det fjerde leddet i følgen).

::::{solution}
---
open:
---
Vi bruker rekursjonsformelen til å regne ut $a_2$, $a_3$ og $a_4$.

$$
\begin{align*}
a_2 &= 2 a_1 + 1 = 2 \cdot 4 + 1 = 9 \\
\\
a_3 &= 2 a_2 + 1 = 2 \cdot 9 + 1 = 19 \\
\\
a_4 &= 2 a_3 + 1 = 2 \cdot 19 + 1 = 39
\end{align*}
$$

Altså er $a_4 = 39$.
::::

:::::::::::::::


## Rekker
En **rekke** er en sum av leddene i en følge. 


:::::::::::::::{summary} Definisjon: Rekke
En rekke $S_N$ med $N$ ledd er summen av tallene i en tallfølge $a_1, a_2, \ldots, a_N$. Det vil si

$$
S_N = a_1 + a_2 + a_3 + \ldots + a_N
$$

Vi kaller $S_N$ for **delsummen** (med $N$ ledd) til rekka $S$ som har uendelig mange ledd:

$$
S = a_1 + a_2 + a_3 + \ldots
$$
:::::::::::::::

Så en rekke er altså summen av leddene i en følge. Vi kan illustrere sammenhengen mellom følger og rekker slik:

::::::::{grid}
---
gutter: 2
columns: 12
---
::::::{grid-item-card}
---
columns: 6
---
**Følge**
^^^
$$
a_1, a_2, a_3, \ldots, a_N
$$


**Eksempel**:

$$
1, 4, 9, 16, 25
$$

::::::

::::::{grid-item-card}
---
columns: 6
---
**Rekke**
^^^
$$
S_N = a_1 + a_2 + a_3 + \ldots + a_N
$$

**Eksempel**:

$$
S_5 = 1 + 4 + 9 + 16 + 25
$$

::::::

::::::::



## Summetegn og rekker

Vi bruker ofte summetegnet $\sum$ til å skrive rekker på en mer kompakt måte.


:::::::::::::::{summary} Summetegn


En rekke 

$$
S_N = a_1 + a_2 + a_3 + \ldots + a_N
$$ 

kan skrives med summetegn som følger:

$$
S_N = \sum_{n=1}^N a_n
$$

der notasjonen forteller oss at vi skal plusse sammen leddene $a_n$ for $n = 1, 2, 3, \ldots, N$. Vi kaller $n$ for *summeindeksen*. Vi kaller $n = 1$ og $n = N$ for *summasjonsgrenser*.
:::::::::::::::


---


:::::::::::::::{example} Eksempel 4
En rekke er gitt ved

$$
S_4 = \sum_{n = 1}^4 (2n + 1)
$$

Bestem verdien til $S_4$.


::::{solution}
---
open:
---
Vi har at

$$
\begin{align*}
S_4 &= \sum_{n = 1}^4 (2 \cdot \textcolor{red}{n} + 1) \\
\\
&= (2 \cdot \textcolor{red}{1} + 1) + (2 \cdot \textcolor{red}{2} + 1) + (2 \cdot \textcolor{red}{3} + 1) + (2 \cdot \textcolor{red}{4} + 1) \\
\\
&= 3 + 5 + 7 + 9 \\
\\
&= 24
\end{align*}
$$
::::
:::::::::::::::



---



Noen ganger kan det være nyttig å bytte opp på summeindeksen og summasjonsgrenser for å skrive rekka på enklere måte. 


:::::::::::::::{example} Eksempel 5
En rekke er gitt ved 

$$
S = \sum_{n = 1}^5 (n - 1)^2
$$


Skriv om rekka slik at summeindeksen starter på $0$.


::::{solution}
---
open:
---
Vi har at rekka går fra $n = 1$ til $n = 5$. Setter vi $k = n - 1$ som en *ny* summeindeks, vil rekka i stedet gå fra $k = 0$ til $k = 4$. Vi har at 

$$
k = n - 1 \liff n = k + 1
$$

Som gir oss at 

$$
S = \sum_{n = 1}^5 (n - 1)^2 = \sum_{k = 0}^4 (\underbrace{k + 1}_{n} - 1)^2 = \sum_{k = 0}^4 k^2
$$
::::

:::::::::::::::

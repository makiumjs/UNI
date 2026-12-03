# Ripasso Rapido — Lezione 2: Prerequisiti

> **Obiettivo**: Fissare i 7 blocchi della Lezione 2 ed evitare le trappole classiche dei quiz (2.1–2.30).  
> **Nota**: La Lezione 1 è solo presentazione del corso; la parte tecnica da padroneggiare è tutta qui nella **Lezione 2**.

---

## 0. Dizionario dei Simboli (Come si leggono in italiano)

Prima di fare calcoli, ecco la traduzione in italiano di ogni simbolo che vedi nei PDF:

| Simbolo | Come si legge | Cosa significa in pratica |
| :---: | :--- | :--- |
| $\in$ | "appartiene a" | L'elemento sta dentro quell'insieme (es. $3 \in \mathbb{N}$ = "3 è un numero naturale") |
| $\notin$ | "non appartiene a" | L'elemento NON sta dentro quell'insieme (es. $-3 \notin \mathbb{N}$) |
| $\mid$ | "tale che" | Introduce una regola/condizione dentro le graffe $\{ \dots \}$ |
| $\neq$ | "diverso da" | Non è uguale (es. $n \neq 0$ = "$n$ non può essere 0") |
| $\leqslant$ / $\geqslant$ | "minore o uguale" / "maggiore o uguale" | Include anche il numero di confine (es. $-3 \leqslant n$ include il $-3$) |
| $\emptyset$ | "insieme vuoto" | Un contenitore con dentro **zero** elementi |
| $\forall$ | "per ogni" | Vale per **tutti** gli elementi, nessuna eccezione |
| $\exists$ | "esiste" | Ne basta **almeno uno** |
| $\Rightarrow$ | "implica" / "allora" | "Se è vero ciò che sta a sinistra, allora è vero ciò che sta a destra" |
| $\iff$ | "se e solo se" | Vale in entrambe le direzioni (equivalenza) |
| $\sum$ | "sommatoria" | Somma tutti i termini uno dopo l'altro |
| $\Delta$ | "delta" | Numero che si calcola nelle eq. di 2° grado: $\Delta = b^2 - 4ac$ |
| $\lambda, \mu, \alpha$ | "lambda, mi, alfa" | Lettere greche usate come **parametri** (numeri fissati ma generici) |

### I 5 Insiemi di Numeri
* $\mathbb{N}$ = **Naturali**: $\{0, 1, 2, 3, \dots\}$ *(solo positivi e zero, niente virgole, niente negativi)*
* $\mathbb{Z}$ = **Interi**: $\{\dots, -2, -1, 0, 1, 2, \dots\}$ *(interi sia positivi che negativi)*
* $\mathbb{Q}$ = **Razionali**: tutte le frazioni (es. $\frac{1}{2}, -\frac{3}{4}, 5$)
* $\mathbb{R}$ = **Reali**: tutti i numeri sulla retta (anche $\sqrt{2}, \pi$)
* $\mathbb{C}$ = **Complessi**: numeri con l'unità immaginaria $i$ (dove $i^2 = -1$), tipo $2 + 3i$

---

## 1. Insiemi e Numeri
* **Per caratteristica vs elencazione**: leggi con calma gli estremi (`<` esclude, `⩽` include) e le condizioni extra (es. `n ≠ 0`).
  * *Esempio*: $\{n \in \mathbb{Z} \mid -3 \leqslant n < 2, n \neq 0\} = \{-3, -2, -1, 1\}$.
* **Insiemi numerici**:
  * $\mathbb{N} = \{0, 1, 2, \dots\}$ *(si ferma a 0 verso sinistra!)*
  * $\mathbb{Z} = \{\dots, -2, -1, 0, 1, 2, \dots\}$ *(infinito sia a sinistra che a destra)*
  * $\mathbb{Q}$ (frazioni), $\mathbb{R}$ (anche $\sqrt{2}, \pi, e$), $\mathbb{C} = \{a + bi\}$ (dove $i^2 = -1$).
  * Un numero reale è un complesso con parte immaginaria nulla: es. $2 + 0i = 2 \in \mathbb{R}$.
* **Prodotto cartesiano $A^n$**: tutte le $n$-uple ordinate.
  * *Esempio*: $\{0, 1\}^3$ ha $2^3 = 8$ terne da $(0,0,0)$ a $(1,1,1)$.

> ⚠️ **Trappola $\sqrt{a}$**: Il simbolo $\sqrt{a}$ indica la **radice quadrata principale** (unica e **non negativa**).  
> Quindi $\sqrt{9} = \mathbf{3}$ (e **non** $\pm 3$!). Invece l'equazione $x^2 = 9$ ha due soluzioni: $x = \pm 3$.

---

## 2. Logica, Implicazioni e Dimostrazioni
* **Proposizione**: una frase che può essere **solo vera o falsa**. Le domande (es. *"Il cielo è azzurro?"*) **non** sono proposizioni.
* **Data l'implicazione $P \Rightarrow Q$** (*"se $P$ allora $Q$"*):
  * **Inversa**: $Q \Rightarrow P$ (*scambi ipotesi e tesi*)
  * **Contronominale** (equivalente a $P \Rightarrow Q$!): $\text{non } Q \Rightarrow \text{non } P$ (*scambi e neghi entrambe*)
* **Negazione dei quantificatori**:
  * $\exists$ (*esiste*) diventa $\forall$ (*per ogni*), e viceversa.
  * Si nega la proprietà finale.
  * *Esempio*: *"esiste $x$ pari tale che $2x$ è pari"* $\xrightarrow{\text{negazione}}$ *"per ogni $x$ pari, $2x$ è dispari"*.
* **Tipi di dimostrazione** (nel corso):
  * **Deduttiva**: catena $P \Rightarrow \dots \Rightarrow Q$.
  * **Per assurdo**: si dimostra $\text{non } Q \Rightarrow \text{non } P$ (o si nega $Q$ arrivando a contraddire un fatto vero).
  * **Per induzione**: caso base ($n_0$) + passo induttivo ($n \Rightarrow n+1$).

---

## 3. Algebra, Sommatorie, Sistemi e Numeri Complessi
* **Parametri vs incognite**: per convenzione $a, b, c$ sono parametri (costanti fissate), $x, y, z$ sono incognite.
  * Se un parametro moltiplica l'incognita, **discuti sempre il caso in cui si annulla**!
  * *Esempio*: $(a+1)x = 1 \implies$ se $a \neq -1$ allora $x = \frac{1}{a+1}$; se $a = -1$ diventa $0 = 1$ (nessuna soluzione).
* **Sommatoria $\sum_{i=m}^{n} a_i$**: sostituisci $i$ da $m$ a $n$ e somma.
  * *Esempio*: $\sum_{i=0}^{5} 2i = 0 + 2 + 4 + 6 + 8 + 10 = 30$.
* **Sistemi lineari**: se un'equazione è somma/combinazione delle altre è **dipendente** e puoi eliminarla. Le variabili rimaste libere diventano parametri (es. $z = \alpha$).
* **Divisione tra complessi**: moltiplica numeratore e denominatore per il **coniugato** del denominatore (cambiando segno alla parte immaginaria), ricordando $i^2 = -1$.
  * *Esempio*: $\frac{2-4i}{3-i} \cdot \frac{3+i}{3+i} = \frac{6+2i-12i+4}{9+1} = \frac{10-10i}{10} = 1 - i$.

---

## 4. Polinomi ed Equazioni Polinomiali
* **Zeri in $\mathbb{C}$**: un polinomio di grado $n$ ha **esattamente $n$ zeri in $\mathbb{C}$** (contati ciascuno con la propria molteplicità).
* **Equazioni di 2° grado ($ax^2 + bx + c = 0$)**:
  * $\Delta = b^2 - 4ac$. Se $\Delta < 0$, le soluzioni sono complesse: $x_{1/2} = \frac{-b \pm \sqrt{|\Delta|}\,i}{2a}$.
* **Zeri razionali e Ruffini**: se $p(1) = 0$, allora $p(x)$ è divisibile per $(x - 1)$. Abbassi il grado dividendo per $(x - 1)$ e poi risolvi il polinomio di 2° grado rimasto.
* **Divisione tra polinomi**: attenzione ai **segni nella sottrazione** ad ogni passaggio! Controlla sempre che `quoziente × divisore + resto = dividendo`.

---

## 5. Funzioni (Iniettiva, Surgettiva, Composta)
* **Surgettiva**: ogni elemento del codominio è raggiunto ($\text{Im}(f) = \text{Codominio}$).
* **Iniettiva**: input diversi danno output diversi ($x_1 \neq x_2 \implies f(x_1) \neq f(x_2)$).
  * *Trucco*: se una variabile sparisce (es. $f(x, y) = (x, x)$ dove $y$ è ignorata), allora **non è iniettiva** ($f(1,0) = f(1,5)$).
* **Composizione $(g \circ h)(x) = g(h(x))$**: si applica **prima** la funzione più a destra ($h$), poi il risultato si passa a quella a sinistra ($g$).

---

## 6. Relazioni di Equivalenza
Una relazione $\sim$ è di equivalenza se soddisfa tutte e tre le proprietà:
1. **Riflessiva**: $x \sim x$
2. **Simmetrica**: $x \sim y \implies y \sim x$
3. **Transitiva**: $x \sim y$ e $y \sim z \implies x \sim z$

* **Classe di equivalenza $[x]$**: l'insieme di **tutti** gli elementi equivalenti a $x$ (non solo uno!).

---

## 7. Rette e Piani nello Spazio
* **Rette nello spazio**:
  * **Complanari**: stanno sullo stesso piano (coincidenti, incidenti o parallele).
  * **Sghembe**: non stanno sullo stesso piano (non si intersecano e non sono parallele). Nei disegni si riconoscono dal "taglio" sulla linea che passa sotto.
* **Equazione di un piano**: $ax + by + cz + d = 0$ (1 equazione in 3 incognite).
* **Equazione di una retta nello spazio** (forma implicita): sistema di **2 piani incidenti** (i coefficienti $(a_1, b_1, c_1)$ e $(a_2, b_2, c_2)$ **non** devono essere proporzionali!).
  * Se sono proporzionali anche nel termine noto $\implies$ stesso piano.
  * Se sono proporzionali tranne nel termine noto $\implies$ piani paralleli distinti (nessuna intersezione).
* **Appartenenza a un fascio di piani**: sostituisci le coordinate $(x, y, z)$ del punto nell'equazione $\lambda(\dots) + \mu(\dots) = 0$ e verifica quale coppia $(\lambda, \mu)$ dà $0 = 0$.

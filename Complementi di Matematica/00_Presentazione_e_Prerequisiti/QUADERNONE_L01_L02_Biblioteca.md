# Quadernone da Biblioteca — Lezioni 1 e 2 (Partendo da Zero)

> **Come usare questo documento in biblioteca**:
> * Tieni davanti questo file, un **quaderno a quadretti** e una **penna**.
> * **Non leggere tutto di fila**: leggi **un blocco**, poi vai in Parte 3 e prova gli esercizi di quel livello sul quaderno.
> * Se un concetto non ti è chiaro, rileggi l'**esempio svolto passo-passo** del blocco: non c'è nulla di dato per scontato.

---

## Parte 0 — Lezione 1: Come funziona l'esame (in parole semplici)

La **Lezione 1** non ha calcoli matematici: serve solo a dirti come il professore valuta l'esame il **9 febbraio**.

1. **Com'è fatto lo scritto**: ci sono domande a risposta multipla (1 punto se giusta, 0 se sbagliata) e domande aperte / esercizi (da 0 a 3 punti ciascuno). Il voto massimo è 30/30.
2. **La regola sulle domande aperte di teoria**: il prof **boccia le risposte copiate a memoria** dalle dispense. Vuole capire se hai capito davvero: devi spiegare il concetto **con parole tue**.
3. **La regola sugli esercizi**: scrivere solo il risultato finale (es. `x = 3`) **non basta**. Devi scrivere sul foglio i **passaggi intermedi** e dire quale **regola** hai usato (es. *"Uso Ruffini perché..."*).
4. **Ammissione**: bisognava scaricare tutto il materiale dalla piattaforma (e tu l'hai già fatto!).

---

## Parte 1 — Dizionario dei Simboli (Niente Panico!)

In matematica i simboli non servono a complicare la vita: sono solo **abbreviazioni** per scrivere più velocemente frasi italiane normalissime. Ogni volta che vedi un simbolo, **leggilo in italiano ad alta voce**.

### 1.1 I 5 Tipi di Numeri (Immagina 5 scatole una dentro l'altra)

1. **$\mathbb{N}$ (Numeri Naturali)**: sono i numeri per **contare** gli oggetti: $0, 1, 2, 3, 4, \dots$
   * *Regola*: **niente numeri col meno** (niente debiti) e **niente virgole** (niente metà). Lo $0$ è incluso.
2. **$\mathbb{Z}$ (Numeri Interi)**: come $\mathbb{N}$, ma aggiungiamo i **numeri negativi** (come i gradi sotto zero del termometro o i piani interrati -1, -2): $\dots, -3, -2, -1, 0, 1, 2, 3, \dots$
   * *Regola*: ancora **niente virgole**.
3. **$\mathbb{Q}$ (Numeri Razionali)**: qui entrano le **frazioni** (e quindi i numeri con la virgola finita o periodica), come $\frac{1}{2}$ (mezza torta), $-\frac{3}{4}$, $0{,}5$.
   * *Attenzione*: anche $5$ è una frazione perché puoi scriverlo $\frac{5}{1}$! Quindi $\mathbb{N}$ sta dentro $\mathbb{Z}$, che sta dentro $\mathbb{Q}$.
4. **$\mathbb{R}$ (Numeri Reali)**: sono **tutti** i numeri che stanno su una linea continua (inclusi quelli con infinite cifre dopo la virgola che non si ripetono mai, come $\pi = 3{,}14159\dots$ o $\sqrt{2} = 1{,}4142\dots$).
5. **$\mathbb{C}$ (Numeri Complessi)**: sono i numeri reali più un numero speciale chiamato **$i$** (l'unità immaginaria), costruito apposta per poter fare la radice dei numeri negativi (lo vediamo bene nel Blocco 4!).

### 1.2 I Simboli Principali Tradotti in Italiano

| Simbolo | Come si legge | Esempio concreto | Traduzione in italiano |
| :---: | :--- | :--- | :--- |
| $\in$ | **"sta dentro"** | $3 \in \mathbb{N}$ | "3 sta dentro la scatola dei Naturali" (Vero!) |
| $\notin$ | **"non sta dentro"** | $-2 \notin \mathbb{N}$ | "-2 non sta dentro i Naturali" (Vero!) |
| $\subseteq$ | **"è contenuto in"** | $\mathbb{N} \subseteq \mathbb{Z}$ | "Tutti i numeri di $\mathbb{N}$ stanno anche in $\mathbb{Z}$" |
| $\mid$ | **"tale che / con la regola che"** | $\{n \in \mathbb{N} \mid n < 4\}$ | "I numeri di $\mathbb{N}$ **con la regola che** sono minori di 4" |
| $<$ e $>$ | **"minore" / "maggiore"** | $n < 4$ | "Più piccolo di 4" (**il 4 è escluso!**) |
| $\leqslant$ e $\geqslant$ | **"minore o uguale" / "maggiore o uguale"** | $n \leqslant 4$ | "Fino a 4" (**la stanghetta sotto vuol dire che il 4 è INCLUSO!**) |
| $\neq$ | **"diverso da"** | $n \neq 0$ | "Salta lo 0 / lo 0 è escluso" |
| $\emptyset$ | **"insieme vuoto"** | $A = \emptyset$ | "Una scatola con dentro **zero** cose" |
| $\forall$ | **"per ogni"** | $\forall x \in \mathbb{R}$ | "**Per tutti** i numeri reali, nessuno escluso" |
| $\exists$ | **"esiste"** | $\exists x \in \mathbb{Z}$ | "**C'è almeno un** numero intero..." |
| $\Rightarrow$ | **"implica / allora"** | $P \Rightarrow Q$ | "**Se** è vero $P$, **allora** è vero $Q$" |
| $\iff$ | **"se e solo se"** | $P \iff Q$ | "Le due frasi vogliono dire la stessa cosa (andata e ritorno)" |
| $\sum$ | **"somma tutto"** | $\sum_{i=1}^{3} i$ | "Metti $i=1$, poi $2$, poi $3$ e somma: $1 + 2 + 3 = 6$" |
| $\lambda, \mu, \alpha$ | **lettere greche** | $\alpha = 2$ | Sono solo **nomi di numeri fissati** (come usare $a, b, c$) |

---

## Parte 2 — Lezione 2 Spiegata Passo-Passo (7 Blocchi)

### Blocco 1: Insiemi, Radici Quadrate e Coppie di Numeri

#### 1. Cos'è un insieme e come si legge
Un **insieme** è semplicemente una **scatola** che contiene oggetti (di solito numeri), racchiusi tra parentesi graffe `{ ... }`.
Ci sono due modi per descrivere la scatola:
* **Per elencazione**: scrivi proprio la lista di tutto quello che c'è dentro. Esempio: $A = \{2, 4, 6\}$.
* **Per caratteristica**: invece della lista, scrivi una **regola**.
  * *Esempio svolto*: cosa c'è dentro $\{n \in \mathbb{Z} \mid -2 \leqslant n < 2\}$?
    1. `n ∈ ℤ` → cerco numeri **interi** (quindi sì ai negativi, no alle virgole).
    2. `-2 ⩽ n` → c'è la stanghetta sotto, quindi parto da **`-2` incluso**.
    3. `n < 2` → **non** c'è la stanghetta sotto, quindi mi fermo **prima del `2`** (`2` escluso).
    4. Risultato: `{-2, -1, 0, 1}`.

#### 2. Insieme Finito vs Insieme Infinito
* **Finito**: se puoi contare quanti elementi ha (es. $\{0, 1, 2\}$ ha 3 elementi).
* **Infinito**: se la lista non finisce mai.
  * *Trucco d'esame*: $\{n \in \mathbb{N} \mid n < 5\}$ è **finito** (`0, 1, 2, 3, 4` — in $\mathbb{N}$ sotto lo `0` non puoi andare!). Invece $\{n \in \mathbb{Z} \mid n < 5\}$ è **infinito** (in $\mathbb{Z}$ puoi scendere all'infinito: `4, 3, 2, 1, 0, -1, -2, -3, ...`).

#### 3. Operazioni tra due scatole ($A$ e $B$)
Immagina due scatole: $A = \{1, 2, 3\}$ e $B = \{3, 4, 5\}$.
* **Intersezione ($A \cap B$)**: prendi solo gli elementi **in comune** (presenti in entrambe) $\longrightarrow \{3\}$.
* **Unione ($A \cup B$)**: butti tutto insieme (senza ripetere due volte il 3!) $\longrightarrow \{1, 2, 3, 4, 5\}$.
* **Differenza ($A \setminus B$)**: prendi $A$ e ci togli via tutto quello che sta anche in $B$ $\longrightarrow \{1, 2\}$.
* **Formula del conteggio**: se conti gli elementi di $A$ (3) + quelli di $B$ (3) ottieni 6, ma hai contato due volte il numero in comune (il 3)! Quindi:
  $$\#(A \cup B) = \#A + \#B - \#(A \cap B) = 3 + 3 - 1 = 5.$$

#### 4. ⚠️ La Trappola della Radice Quadrata ($\sqrt{\phantom{a}}$)
* Quando trovi scritto **$\sqrt{9}$**, la risposta è **SOLO $+3$** (MAI $\pm 3$!).
* *Perché?* Perché per convenzione il simbolo $\sqrt{\phantom{a}}$ indica la **radice quadrata principale**, che per definizione è sempre un numero **positivo o zero**.
* **Attenzione ai numeri negativi al quadrato**: quanto fa $\sqrt{(-5)^2}$?
  * Prima fai il quadrato dentro: $(-5) \cdot (-5) = +25$.
  * Poi fai la radice di $25$: $\sqrt{25} = \mathbf{+5}$ (e **non** $-5$!).
  * In generale, $\sqrt{a^2} = |a|$ (cioè il numero **senza il segno meno**, detto *modulo* o *valore assoluto*).

#### 5. Prodotto Cartesiano ($A \times B$)
Vuol dire: **crea tutte le possibili coppie ordinate** scegliendo il 1° elemento da $A$ e il 2° elemento da $B$.
* *Esempio*: $A = \{1, 2\}$ e $B = \{a, b\}$.
  * $A \times B = \{(1, a),\; (1, b),\; (2, a),\; (2, b)\}$ (in totale $2 \times 2 = 4$ coppie).
* Se vedi $\{0, 1\}^3$, vuol dire $\{0, 1\} \times \{0, 1\} \times \{0, 1\}$: tutte le possibili combinazioni di 3 cifre fatte di `0` e `1` (come i bit in informatica: da `(0,0,0)` a `(1,1,1)`, in tutto $2 \times 2 \times 2 = 8$ terne).

---

### Blocco 2: Logica (Come ragionare sulle frasi)

#### 1. Cos'è una proposizione?
È una frase di cui puoi dire con certezza se è **VERA** o **FALSA**.
* *"Roma è in Italia"* → Proposizione (Vera).
* *"2 + 2 = 5"* → Proposizione (Falsa, ma è comunque una proposizione!).
* *"Che ore sono?"* oppure *"Chiudi la porta!"* → **NON** sono proposizioni (non puoi rispondere "Vero" o "Falso" a una domanda o a un comando).

#### 2. "Se P allora Q" ($P \Rightarrow Q$): Inversa vs Contronominale
Prendiamo una frase vera: **"Se sei a Roma ($P$), allora sei in Italia ($Q$)."**
Da questa frase possiamo costruirne altre due che nei quiz confondono tutti:
* **IMPLICAZIONE INVERSA** ($Q \Rightarrow P$): **scambi semplicemente le due parti**.
  * *"Se sei in Italia, allora sei a Roma."* → **Attenzione: è FALSA!** (Puoi essere a Milano!).
* **CONTRONOMINALE** ($\text{non } Q \Rightarrow \text{non } P$): **scambi le due parti E le neghi entrambe**.
  * *"Se NON sei in Italia, allora NON sei a Roma."* → **È sempre VERA quanto la frase originale!**

> **Trucco da ricordare**: L'**inversa** cambia il senso (può diventare falsa); la **contronominale** è un modo diverso di dire esattamente la stessa cosa (è sempre equivalente all'originale).

#### 3. Come si nega una frase con "Per ogni" ($\forall$) o "Esiste" ($\exists$)
Se qualcuno afferma una regola generale, come fai a dimostrare che **ha torto** (negarla)?
* Se dice: *"Tutti i cani sono neri"* ($\forall$) $\longrightarrow$ per smentirlo ti basta dire: *"**Esiste almeno un** cane che **non** è nero"* ($\exists$).
* Se dice: *"Esiste un maiale che vola"* ($\exists$) $\longrightarrow$ per smentirlo devi dire: *"**Tutti** i maiali **non** volano"* ($\forall$).

**Regola meccanica in 2 passi**:
1. Cambia $\forall$ in $\exists$ (e viceversa).
2. Nega il verbo o il simbolo finale (`=` diventa `≠`, `<` diventa `⩾`, `>` diventa `⩽`, `pari` diventa `dispari`).

#### 4. I 3 Tipi di Dimostrazione
Quando un teorema dice "Se $P$, allora $Q$":
1. **Deduttiva**: parti da $P$, fai passaggi logici diretti e arrivi a $Q$ (*"Se $n$ è pari, $n = 2k$, quindi $4n = 8k$, quindi è divisibile per 8"*).
2. **Per assurdo**: vuoi dimostrare $P \Rightarrow Q$, allora fingi che $Q$ sia **falso** ($\text{non } Q$) e mostri che così facendo crolla qualcosa che sai essere vero ($\text{non } P$, o una contraddizione impossibile).
3. **Per induzione** (per formule che valgono per tutti i numeri interi $n \geqslant 1$): è come far cadere una fila infinita di tessere del domino:
   * *Passo 1 (Caso base)*: fai cadere la prima tessera (verifichi a mano che la formula funziona per $n = 1$).
   * *Passo 2 (Passo induttivo)*: dimostri che **se** cade una tessera qualsiasi $n$, **allora** fa cadere la successiva $n + 1$. Così cadono tutte all'infinito!

---

### Blocco 3: Algebra, Sommatorie, Equazioni e Disequazioni

#### 1. La Sommatoria ($\sum$)
Il simbolo $\sum$ è semplicemente un **ciclo `for` di programmazione** che somma i risultati!
$$\sum_{i=1}^{4} 2i$$
Significa: *"Fai girare $i$ da $1$ fino a $4$; ogni volta calcola $2i$ e somma tutto insieme"*:
* $i = 1 \to 2 \cdot 1 = 2$
* $i = 2 \to 2 \cdot 2 = 4$
* $i = 3 \to 2 \cdot 3 = 6$
* $i = 4 \to 2 \cdot 4 = 8$
* Totale: $2 + 4 + 6 + 8 = \mathbf{20}$.
*(La **produttoria $\prod$** è identica, ma invece di sommare **moltiplica** tutti i risultati!).*

#### 2. Equazioni con un Parametro
Un'equazione normale ha un'incognita ($x$) da trovare, es. $2x = 6 \implies x = \frac{6}{2} = 3$.
Ma se davanti alla $x$ c'è una lettera fissata chiamata **parametro** (es. $a$ o $k$), non puoi dividere alla cieca! **Ricorda: in matematica è VIETATO dividere per zero!**
* *Esempio*: risolvi $(a - 2)x = 10$.
  * Se $a \neq 2$: il numero $(a - 2)$ non è zero, quindi posso dividere $\implies x = \frac{10}{a - 2}$.
  * Se $a = 2$: al posto di $(a - 2)$ c'è $0$, quindi l'equazione diventa $0 \cdot x = 10$, cioè $0 = 10$, che è **impossibile (nessuna soluzione)**!

#### 3. Sistemi di Equazioni (Trovare valori che vanno bene per TUTTE le righe)
In un sistema con $\{ \dots \}$, cerchi dei numeri che funzionino contemporaneamente in **tutte** le equazioni.
* **Equazioni dipendenti (il trucco per risparmiare fatica)**: guarda questo sistema:
  $$\begin{cases} x + y = 3 \\ 2x - y = 0 \\ 3x = 3 \end{cases}$$
  Se sommi la 1ª riga e la 2ª riga ottieni $(x + 2x) + (y - y) = 3 + 0 \implies 3x = 3$, che è **esattamente la 3ª riga**! Quindi la 3ª riga non ti dà nessuna informazione nuova: è **dipendente** e la puoi cancellare!
* **Variabili libere**: se hai più incognite che equazioni (es. 3 incognite $x, y, z$ e solo 2 equazioni utili), una incognita resta "libera" di valere quello che vuoi: la chiami con una lettera greca (es. $z = \alpha$) ed esprimi le altre in funzione di $\alpha$.

#### 4. Disequazioni di 2° Grado ($ax^2 + bx + c > 0$ oppure $< 0$)
Una disequazione chiede: *"Per quali $x$ questa parabola sta sopra lo zero ($>0$) o sotto lo zero ($<0$)?"*
Procedura fissa in **3 passi** (con $a > 0$, cioè $x^2$ positivo):
1. Trasforma in equazione ($= 0$) e calcola $\Delta = b^2 - 4ac$.
2. Guarda quante soluzioni trovi:
   * **$\Delta > 0$ (2 soluzioni $x_1 < x_2$)**: la parabola è una U che taglia l'asse in $x_1$ e $x_2$.
     * Se cerchi **$> 0$**: è positiva **fuori** (a sinistra di $x_1$ e a destra di $x_2$: $x < x_1$ oppure $x > x_2$).
     * Se cerchi **$< 0$**: è negativa **dentro** (tra $x_1$ e $x_2$: $x_1 < x < x_2$).
   * **$\Delta = 0$ (1 soluzione $\bar{x}$)**: tocca lo zero solo in $\bar{x}$, altrove è sempre positiva.
   * **$\Delta < 0$ (nessuna soluzione reale)**: non tocca mai lo zero, sta tutta sopra! Quindi $> 0$ è **sempre vero ($\mathbb{R}$)**, mentre $< 0$ è **impossibile ($\emptyset$)**.

---

### Blocco 4: Numeri Complessi ($\mathbb{C}$) — Niente Paura di $i$!

Nei numeri reali non puoi fare $\sqrt{-1}$ perché nessun numero reale moltiplicato per se stesso fa $-1$ (sia $1\cdot 1$ che $(-1)\cdot(-1)$ fanno $+1$).
I matematici hanno allora inventato un numero nuovo chiamato **$i$**, con **una sola regola**:
$$i^2 = -1$$

Un numero complesso si scrive sempre nella forma **$a + bi$** (es. $3 + 2i$), dove $3$ è la *parte reale* e $2$ è la *parte immaginaria*.
* **Come si sommano/sottraggono**: esattamente come i polinomi (numeri con numeri, $i$ con $i$).
  * $(3 + 2i) + (1 - 5i) = (3 + 1) + (2 - 5)i = 4 - 3i$.
* **Come si moltiplicano**: moltiplica tutto con tutto e, appena vedi **$i^2$**, sostituiscilo con **$-1$**!
  * *Esempio passo-passo*: $(2 + 3i) \cdot (4 - i)$
    1. Moltiplica: $2\cdot 4 + 2\cdot(-i) + 3i\cdot 4 + 3i\cdot(-i) = 8 - 2i + 12i - 3i^2$
    2. Metti insieme le $i$: $8 + 10i - 3i^2$
    3. Trasforma $i^2$ in $-1$: $8 + 10i - 3 \cdot (-1) = 8 + 10i + 3 = \mathbf{11 + 10i}$.
* **Coniugato ($\bar{z}$)**: è lo stesso numero, ma cambi il segno davanti alla $i$.
  * Esempio: il coniugato di $2 - 5i$ è $2 + 5i$.
  * *Trucco magico*: se moltiplichi un numero per il suo coniugato, la $i$ **sparisce sempre**!
    $$(a + bi)(a - bi) = a^2 - b^2 i^2 = a^2 + b^2.$$
* **Come si divide**: non puoi lasciare la $i$ sotto la linea di frazione! Per toglierla, moltiplica **sia sopra che sotto** per il coniugato di quello che sta sotto:
  * *Esempio*: $\frac{5 + i}{2 - i} = \frac{(5 + i)(2 + i)}{(2 - i)(2 + i)} = \frac{10 + 5i + 2i + i^2}{4 - i^2} = \frac{10 + 7i - 1}{4 + 1} = \frac{9 + 7i}{5} = \frac{9}{5} + \frac{7}{5}i$.

---

### Blocco 5: Polinomi (Divisioni, Resto, Ruffini e Zeri)

Un **polinomio** in una variabile $x$ è una somma di potenze di $x$ moltiplicate per dei numeri, tipo $p(x) = 2x^3 - 5x + 1$.
* Il **grado** ($\deg(p)$) è l'esponente più grande della $x$ (nell'esempio è $3$). Il numero senza $x$ (qui $+1$) è il *termine noto*.

#### 1. Divisione tra polinomi in colonna (come alle elementari!)
Dividere $p(x)$ per $d(x)$ vuol dire trovare quoziente $q(x)$ e resto $r(x)$ tali che $p(x) = q(x)\cdot d(x) + r(x)$.
* *Esempio passo-passo*: dividiamo $3x^2 + 5x - 1$ per $x + 2$:
  1. Guarda solo i due termini più grandi: $\frac{3x^2}{x} = \mathbf{3x}$ (questo è il primo pezzo del quoziente!).
  2. Moltiplica $3x$ per tutto il divisore $(x + 2)$: ottieni $3x^2 + 6x$.
  3. **Sottrai** dal dividendo (cambiando i segni!): $(3x^2 + 5x - 1) - (3x^2 + 6x) = -x - 1$.
  4. Ripeti col termine più grande rimasto: $\frac{-x}{x} = \mathbf{-1}$ (secondo pezzo del quoziente!).
  5. Moltiplica $-1 \cdot (x + 2) = -x - 2$.
  6. **Sottrai**: $(-x - 1) - (-x - 2) = -x - 1 + x + 2 = \mathbf{+1}$ (questo è il resto!).
  * Risultato: quoziente $q(x) = 3x - 1$, resto $r(x) = 1$.

#### 2. Due scorciatoie geniali: Teorema del Resto e Ruffini
* **Teorema del Resto**: se dividi $p(x)$ per $(x - \alpha)$, non serve fare la divisione in colonna per sapere il resto: il resto è semplicemente **$p(\alpha)$** (cioè metti il numero $\alpha$ al posto della $x$!).
  * *Occhio al segno!* Se dividi per $(x + 2)$, scrivilo come $(x - (-2))$, quindi devi mettere **$-2$** al posto della $x$!
* **Teorema di Ruffini**: un numero $\alpha$ è uno **zero** (o *radice*) del polinomio (cioè $p(\alpha) = 0$) **se e solo se** $p(x)$ si divide esattamente per $(x - \alpha)$ con resto $0$.
* **Molteplicità di uno zero**: è quante volte di fila puoi dividere per $(x - \alpha)$!
  * Esempio: in $p(x) = (x - 1)^2 (x + 3)$, lo zero $1$ ha **molteplicità $2$** (compare al quadrato), mentre $-3$ ha **molteplicità $1$**.
* **Quanti zeri ha un polinomio?**
  * Per il **Teorema Fondamentale dell'Algebra**, se conti anche i numeri complessi $\mathbb{C}$ (e conti ciascuno con la sua molteplicità), un polinomio di grado $n$ ha **sempre esattamente $n$ zeri**!
  * Inoltre, se il polinomio ha coefficienti reali e trovi uno zero complesso (es. $2 + i$), anche il suo **coniugato** ($2 - i$) è automaticamente uno zero!

---

### Blocco 6: Funzioni (La Macchinetta Input → Output)

Pensa a una **funzione** $f : \mathcal{I} \to \mathcal{J}$ come a una macchinetta:
* **Dominio ($\mathcal{I}$)**: gli ingredienti (input) che puoi mettere dentro.
* **Codominio ($\mathcal{J}$)**: la scatola dove finiscono i risultati (output).
* **Immagine ($\text{Im}(f)$)**: i risultati che la macchinetta riesce **davvero** a produrre.
* **Controimmagine ($\text{Preim}_f(y)$)**: chiedersi *"quali input $x$ devo mettere dentro per ottenere come risultato $y$?"*.

**Le 3 etichette fondamentali di una funzione:**
1. **Iniettiva**: **input diversi danno SEMPRE output diversi** (nessuna collisione!).
   * *Come riconoscerla subito*: se due input diversi danno lo stesso risultato (es. $f(1) = 1$ e $f(-1) = 1$, oppure se una variabile viene ignorata come in $f(x, y) = (x, x)$ dove $f(1, 0) = f(1, 9)$), allora **NON è iniettiva**.
2. **Surgettiva**: tutti gli elementi del codominio $\mathcal{J}$ vengono raggiunti almeno una volta (nessuno resta fuori).
   * Esempio che **non** è surgettivo: $f : \mathbb{R} \to \mathbb{R}$ definita da $f(x) = x^2$ (non otterrai mai $-4$ come risultato, perché un quadrato non è mai negativo!).
3. **Bigettiva (o Invertibile)**: è **sia iniettiva che surgettiva**. Ogni output ha **un solo** input che lo genera: quindi puoi costruire la macchinetta al contrario, chiamata **funzione inversa ($f^{-1}$)**.

**Composizione di funzioni ($g \circ f$)**:
* Attenzione all'ordine! $(g \circ f)(x) = g(f(x))$ vuol dire:
  1. Prendi $x$ e passalo **prima** dentro $f$ (quella più a destra, più vicina a $x$).
  2. Prendi il risultato ottenuto e passalo dentro $g$ (quella a sinistra).

---

### Blocco 7: Relazioni di Equivalenza, Rette e Piani

#### 1. Relazioni di Equivalenza ($\sim$)
Una regola di somiglianza tra due elementi (es. *"avere lo stesso nome"*, *"avere la stessa età"*) è una **relazione di equivalenza** se supera questi **3 controlli**:
1. **Riflessiva**: ogni elemento è simile a se stesso? (*Marco ha lo stesso nome di Marco?* Sì).
2. **Simmetrica**: se A è simile a B, allora B è simile ad A? (*Se Marco e Marco2 hanno lo stesso nome, vale anche al contrario?* Sì).
3. **Transitiva**: se A è simile a B e B è simile a C, allora A è simile a C? (*Se A e B hanno lo stesso nome, e B e C hanno lo stesso nome, allora A e C hanno lo stesso nome?* Sì).

Se supera tutti e 3 i controlli, la relazione divide l'insieme in tanti gruppi separati chiamati **classi di equivalenza** (es. il gruppo di *tutte* le persone che si chiamano "Marco").

#### 2. Rette e Piani nel Piano ($\mathbb{R}^2$) e nello Spazio ($\mathbb{R}^3$)
* **Retta nel piano (2D)**: è una singola equazione con $x$ e $y$: $ax + by + c = 0$ (oppure $y = mx + q$, dove $m$ è la pendenza).
  * Due rette sono **parallele** se i numeri davanti a $x$ e $y$ sono proporzionali (es. $2x + 3y + 1 = 0$ e $4x + 6y - 5 = 0$: ho moltiplicato per 2 sia il 2 che il 3).
* **Piano nello spazio (3D)**: è una **singola equazione** con $x, y, z$: $ax + by + cz + d = 0$.
  * Due piani sono **paralleli** se i 3 numeri davanti a $x, y, z$ sono proporzionali.
* **Retta nello spazio (3D)**: nello spazio, una retta nasce quando **due piani si tagliano**! Quindi in forma implicita è sempre un **sistema di 2 equazioni** (2 piani), a patto che i coefficienti $(a_1, b_1, c_1)$ e $(a_2, b_2, c_2)$ **NON** siano proporzionali (altrimenti sarebbero paralleli e non si taglierebbero!).
* **Rette nello spazio (Complanari vs Sghembe)**:
  * **Complanari**: giacciono sullo stesso foglio di carta (possono incrociarsi in un punto, essere parallele o coincidere).
  * **Sghembe**: non stanno sullo stesso piano! Immagina un ponte autostradale e la strada che ci passa sotto: non sono paralleli e non si toccano mai.
* **Fascio di piani**: è l'insieme di tutti i piani che si costruiscono mescolando due piani $\alpha$ e $\beta$ con due parametri $\lambda$ e $\mu$:
  $$\lambda(\text{equazione di }\alpha) + \mu(\text{equazione di }\beta) = 0.$$
  * *Come trovare il piano del fascio che passa per un punto $P(x_0, y_0, z_0)$*: metti i numeri di $P$ al posto di $x, y, z$, fai i conti e trovi una piccola equazione tra $\lambda$ e $\mu$ (es. $2\lambda + \mu = 0$), poi scegli due numeri comodi che la soddisfano (es. $\lambda = 1, \mu = -2$).
* **Distanza tra due punti** $A(x_A, y_A, z_A)$ e $B(x_B, y_B, z_B)$: è semplicemente il Teorema di Pitagora in 3D:
  $$\overline{AB} = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}.$$

---

## Parte 3 — Palestra Progressiva (40 Esercizi: da 1/10 a 10/10)

### 🟢 Livello 1–2/10: Riscaldamento Assoluto (Simboli e Insiemi)
**Ex 1 (1/10).** Traduci in italiano e di' se è Vero o Falso:
* (a) $-4 \in \mathbb{N}$
* (b) $-4 \in \mathbb{Z}$
* (c) $\frac{3}{2} \in \mathbb{Z}$
* (d) $5 + 0i \in \mathbb{R}$

**Ex 2 (1/10).** Scrivi per elencazione (lista dei numeri):
* (a) $\{n \in \mathbb{N} \mid n < 5\}$
* (b) $\{n \in \mathbb{Z} \mid -3 < n \leqslant 1\}$
* (c) $\{n \in \mathbb{Z} \mid -2 \leqslant n \leqslant 2,\; n \neq 0\}$

**Ex 3 (2/10).** Dati $A = \{1, 2, 3, 4\}$ e $B = \{3, 4, 5\}$, trova:
* (a) $A \cap B$
* (b) $A \cup B$
* (c) $A \setminus B$
* (d) $\#(A \cup B)$

**Ex 4 (2/10).** Indica quali di questi insiemi sono **infiniti**:
* (a) $\{n \in \mathbb{N} \mid n \leqslant 100\}$
* (b) $\{n \in \mathbb{Z} \mid n < 0\}$
* (c) $\{n \in \mathbb{N} \mid n > 10\}$

**Ex 5 (2/10).** Calcola senza farti ingannare:
* (a) $\sqrt{25}$
* (b) $\sqrt{(-7)^2}$
* (c) Razionalizza $\frac{6}{\sqrt{3}}$

**Ex 6 (2/10).** Scrivi tutti gli elementi di $\{0, 2\} \times \{1, 3, 5\}$. Quanti sono?

---

### 🟡 Livello 3–4/10: Costruzione (Logica, Sommatorie, Prodotti Cartesiani)
**Ex 7 (3/10).** Quali delle seguenti **non** sono proposizioni?
* (a) $2 + 2 = 5$
* (b) Chi ha vinto la partita?
* (c) Tutti i gatti volano.
* (d) Fai silenzio!

**Ex 8 (3/10).** Data l'implicazione *"Se piove, allora prendo l'ombrello"*:
* (a) Scrivi l'**inversa**.
* (b) Scrivi la **contronominale**.
* (c) Quale delle due ha lo stesso valore di verità della frase originale?

**Ex 9 (4/10).** Nega le seguenti proposizioni:
* (a) *"Per ogni $x \in \mathbb{R}$ si ha $x^2 \geqslant 0$"*
* (b) *"Esiste $n \in \mathbb{N}$ tale che $n > 10$"*
* (c) *"Esiste $x \in \mathbb{N}$ dispari tale che $x + 1$ è pari"*

**Ex 10 (4/10).** Calcola le seguenti sommatorie e produttorie:
* (a) $\sum_{i=1}^{4} i^2$
* (b) $\sum_{i=0}^{3} (3i - 1)$
* (c) $\sum_{i=4}^{2} 5i$
* (d) $\prod_{i=1}^{4} i$

**Ex 11 (4/10).** Dato $A = \{a, b\}$, scrivi per elencazione $A^3$. Quanti elementi ha?

**Ex 12 (4/10).** Dati due insiemi finiti $\mathcal{I}_1$ e $\mathcal{I}_2$ tali che $\#\mathcal{I}_1 = 12$, $\#\mathcal{I}_2 = 9$ e $\#(\mathcal{I}_1 \cup \mathcal{I}_2) = 16$, quanto vale $\#(\mathcal{I}_1 \cap \mathcal{I}_2)$?

**Ex 13 (4/10).** Semplifica e indica $|a|$ nei casi giusti: se $x = -4$, quanto vale $\sqrt{x^2} + x$?

**Ex 14 (4/10).** Scrivi la negazione dell'implicazione *"Dato $n \in \mathbb{N}$, se $n$ è multiplo di $4$ allora $n$ è pari"* trovando: (a) inversa, (b) contronominale, e di' se l'inversa è vera o falsa (con un controesempio se falsa).

---

### 🟠 Livello 5–6/10: Intermedio (Complessi, Parametri, Sistemi, Funzioni)
**Ex 15 (5/10).** Calcola con i numeri complessi:
* (a) $(3 - 2i) + (-1 + 5i)$
* (b) $(2 + 3i) \cdot (4 - i)$
* (c) $\overline{7 - 4i}$
* (d) $(1 + i)^2$

**Ex 16 (5/10).** Calcola la divisione tra numeri complessi e trova parte reale e parte immaginaria:
* (a) $\frac{5 + i}{2 - i}$
* (b) $\frac{1}{3 + 4i}$

**Ex 17 (5/10).** Risolvi in $\mathbb{C}$ l'equazione $(2 + i)z - 3 = 1 - 2i$.

**Ex 18 (6/10).** Risolvi nell'incognita $x \in \mathbb{R}$ al variare del parametro $k \in \mathbb{R}$:
$$(k - 3)x = k^2 - 9$$

**Ex 19 (6/10).** Risolvi le seguenti disequazioni in $\mathbb{R}$:
* (a) $x^2 - 5x + 6 > 0$
* (b) $x^2 - 4x + 4 \leqslant 0$
* (c) $x^2 + 2x + 5 < 0$

**Ex 20 (6/10).** Verifica se le seguenti funzioni sono **iniettive**, **surgettive** o **bigettive**:
* (a) $f : \mathbb{R} \ni x \mapsto 3x - 2 \in \mathbb{R}$
* (b) $g : \mathbb{R} \ni x \mapsto x^2 \in \mathbb{R}$
* (c) $h : \mathbb{R}^2 \ni (x, y) \mapsto (y, y) \in \mathbb{R}^2$

**Ex 21 (6/10).** Date $f : \mathbb{R}^2 \ni (x, y) \mapsto (x + y, 2x) \in \mathbb{R}^2$ e $g : \mathbb{R}^2 \ni (a, b) \mapsto (b - 1, a^2) \in \mathbb{R}^2$, calcola $(g \circ f)(x, y)$ e $(f \circ g)(a, b)$.

**Ex 22 (6/10).** Trova la controimmagine $\text{Preim}_f(5)$ per $f : \mathbb{R} \ni x \mapsto x^2 + 1 \in \mathbb{R}$.

---

### 🔴 Livello 7–8/10: Avanzato (Polinomi, Ruffini, Equivalenze, Geometria)
**Ex 23 (7/10).** Esegui la divisione tra polinomi trovando quoziente $q(x)$ e resto $r(x)$:
$$(2x^3 - 3x^2 + 4x - 5) : (x - 2)$$

**Ex 24 (7/10).** Usando il **Teorema del Resto**, senza fare la divisione, trova il resto di $(x^4 - 3x^2 + 2x - 7) : (x + 1)$.

**Ex 25 (7/10).** Trova tutti gli zeri in $\mathbb{R}$ e in $\mathbb{C}$ (con relativa molteplicità) di:
* (a) $p(x) = x^3 - 4x^2 + 5x - 2$
* (b) $q(x) = x^3 - x^2 + x - 1$

**Ex 26 (7/10).** Scomponi in fattori lineari su $\mathbb{C}$ il polinomio $p(x) = 2x^2 + 2x + 5$.

**Ex 27 (8/10).** Risolvi il seguente sistema lineare in $\mathbb{Q}$:
$$\begin{cases} x + 2y - z = 1 \\ 2x + 3y + z = 0 \\ 3x + 5y = 1 \end{cases}$$

**Ex 28 (8/10).** Verifica se la relazione $\mathcal{R}$ su $\mathbb{Z}$ definita da "$a \sim b \iff a - b$ è pari" è una relazione di equivalenza. In caso affermativo, quali sono le classi di equivalenza?

**Ex 29 (8/10).** Dati i piani $\alpha : 2x - y + 3z - 1 = 0$ e $\beta : x + y - z + 2 = 0$:
* (a) Il sistema formato da $\alpha$ e $\beta$ rappresenta una retta? Perché?
* (b) Scrivi l'equazione del fascio di piani generato da $\alpha$ e $\beta$.
* (c) Trova una coppia $(\lambda, \mu)$ che individua il piano del fascio passante per $P = (1, 1, 0)$.

**Ex 30 (8/10).** Verifica se la retta $r : 2x - 3y + 4 = 0$ e la retta $s : -4x + 6y - 1 = 0$ nel piano sono parallele, incidenti o coincidenti. Trova poi la distanza tra $A = (1, -2, 3)$ e $B = (4, 2, 3)$.

**Ex 31 (8/10).** Calcola $\arccos\left(-\frac{\sqrt{2}}{2}\right)$, $\arcsin\left(\frac{1}{2}\right)$ e $\arctan(-1)$ (in gradi e radianti).

**Ex 32 (8/10).** Un polinomio $p(x) \in \mathbb{R}[x]$ di grado $4$ ha come radici $1$ (con molteplicità $2$) e $2 + i$. Qual è la quarta radice? Scrivi $p(x)$ sapendo che il coefficiente di $x^4$ è $1$.

---

### 🔥 Livello 9–10/10: Sfida d'Esame (Dimostrazioni & Problemi Completi)
**Ex 33 (9/10 — Induzione).** Dimostra per induzione che per ogni $n \geqslant 1$:
$$\sum_{i=1}^{n} (2i - 1) = n^2.$$

**Ex 34 (9/10 — Induzione).** Dimostra per induzione che per ogni $n \geqslant 1$, il numero $7^n - 1$ è divisibile per $6$.

**Ex 35 (9/10 — Dimostrazione per assurdo).** Dimostra per assurdo che $\sqrt{3} \notin \mathbb{Q}$. *(Suggerimento: ricalca la dimostrazione di $\sqrt{2} \notin \mathbb{Q}$ usando la divisibilità per $3$)*.

**Ex 36 (9/10 — Funzione inversa).** Data $f : \mathbb{R} \setminus \{1\} \to \mathbb{R} \setminus \{2\}$ definita da $f(x) = \frac{2x + 3}{x - 1}$:
* (a) Dimostra che $f$ è iniettiva e surgettiva.
* (b) Trova la formula esplicita della funzione inversa $f^{-1}(y)$.

**Ex 37 (10/10 — Polinomio di grado 4).** Trova tutti gli zeri in $\mathbb{C}$ (con molteplicità) di:
$$p(x) = x^4 - 2x^3 + 2x^2 - 2x + 1$$
*(Suggerimento: cerca prima gli zeri razionali con la Proposizione 2.55!).*

**Ex 38 (10/10 — Sistema parametrico).** Al variare di $k \in \mathbb{R}$, risolvi il sistema:
$$\begin{cases} x + y + z = 2 \\ 2x + 3y + kz = 5 \\ x + 2y + (k-1)z = 3 \end{cases}$$

**Ex 39 (10/10 — Geometria nello spazio).** Dati i punti $A(1, 0, 2)$, $B(3, -1, 4)$ e il fascio di piani $\lambda(x - 2y + z - 1) + \mu(2x + y - 3z + 5) = 0$:
* (a) Trova i due piani del fascio che contengono rispettivamente $A$ e $B$.
* (b) Esiste un piano del fascio che li contiene entrambi? Perché?

**Ex 40 (10/10 — Domanda Aperta Tipo Esame, 3 punti).** Spiega con **parole tue** (senza copiare definizioni a memoria):
1. Che differenza c'è tra implicazione inversa e contronominale, facendo un esempio.
2. Perché $\sqrt{(-3)^2} \neq -3$ e che legame c'è con la funzione modulo $|a|$.

---

## Parte 4 — Soluzioni Complete Passo-Passo

### Soluzioni Livello 1–2/10
* **Ex 1:** (a) **Falso** ($-4$ è negativo, non sta in $\mathbb{N}$); (b) **Vero** ($\mathbb{Z}$ ha i negativi); (c) **Falso** ($3/2 = 1{,}5$ ha la virgola, non sta in $\mathbb{Z}$); (d) **Vero** ($5 + 0i = 5$ ha parte immaginaria nulla).
* **Ex 2:** (a) $\{0, 1, 2, 3, 4\}$; (b) $\{-2, -1, 0, 1\}$; (c) $\{-2, -1, 1, 2\}$.
* **Ex 3:** (a) $A \cap B = \{3, 4\}$; (b) $A \cup B = \{1, 2, 3, 4, 5\}$; (c) $A \setminus B = \{1, 2\}$; (d) $\#(A \cup B) = 5$.
* **Ex 4:** (a) Finito ($101$ elementi, da $0$ a $100$); (b) **Infinito** ($-1, -2, -3, \dots$); (c) **Infinito** ($11, 12, 13, \dots$).
* **Ex 5:** (a) $5$ (solo positivo); (b) $|-7| = 7$; (c) $\frac{6}{\sqrt{3}} \cdot \frac{\sqrt{3}}{\sqrt{3}} = \frac{6\sqrt{3}}{3} = 2\sqrt{3}$.
* **Ex 6:** $\{(0,1), (0,3), (0,5), (2,1), (2,3), (2,5)\}$ → $2 \times 3 = 6$ coppie.

### Soluzioni Livello 3–4/10
* **Ex 7:** (b) e (d) **non** sono proposizioni (una è una domanda, l'altra è un ordine). (a) e (c) sono proposizioni (false, ma vere/false!).
* **Ex 8:** (a) Inversa: *"Se prendo l'ombrello, allora piove"*; (b) Contronominale: *"Se non prendo l'ombrello, allora non piove"*; (c) La **contronominale**.
* **Ex 9:** (a) *"Esiste $x \in \mathbb{R}$ tale che $x^2 < 0$"*; (b) *"Per ogni $n \in \mathbb{N}$ si ha $n \leqslant 10$"*; (c) *"Per ogni $x \in \mathbb{N}$ dispari, $x+1$ è dispari"*.
* **Ex 10:** (a) $1 + 4 + 9 + 16 = 30$; (b) $-1 + 2 + 5 + 8 = 14$; (c) $0$ (indice iniziale $4 > 2$); (d) $1\cdot 2\cdot 3\cdot 4 = 24$.
* **Ex 11:** $2^3 = 8$ terne: $(a,a,a), (a,a,b), (a,b,a), (a,b,b), (b,a,a), (b,a,b), (b,b,a), (b,b,b)$.
* **Ex 12:** $\#(\mathcal{I}_1 \cap \mathcal{I}_2) = 12 + 9 - 16 = 5$.
* **Ex 13:** $\sqrt{(-4)^2} + (-4) = |-4| - 4 = 4 - 4 = 0$.
* **Ex 14:** (a) Inversa: *"se $n$ è pari allora $n$ è multiplo di $4$"* → **Falsa**, controesempio $n = 2$ ($2$ è pari ma non è multiplo di $4$). (b) Contronominale: *"se $n$ è dispari allora $n$ non è multiplo di $4$"* (Vera).

### Soluzioni Livello 5–6/10
* **Ex 15:** (a) $2 + 3i$; (b) $8 - 2i + 12i - 3i^2 = 11 + 10i$; (c) $7 + 4i$; (d) $1 + 2i + i^2 = 2i$.
* **Ex 16:**
  * (a) $\frac{(5+i)(2+i)}{4+1} = \frac{10+7i-1}{5} = \frac{9}{5} + \frac{7}{5}i$ (Re $= 9/5$, Im $= 7/5$).
  * (b) $\frac{3-4i}{9+16} = \frac{3}{25} - \frac{4}{25}i$ (Re $= 3/25$, Im $= -4/25$).
* **Ex 17:** $(2+i)z = 4 - 2i \implies z = \frac{(4-2i)(2-i)}{4+1} = \frac{8-4i-4i+2i^2}{5} = \frac{6-8i}{5} = \frac{6}{5} - \frac{8}{5}i$.
* **Ex 18:** $(k-3)x = (k-3)(k+3)$:
  * Se $k \neq 3 \implies x = k + 3$.
  * Se $k = 3 \implies 0\cdot x = 0 \implies$ **tutti gli $x \in \mathbb{R}$** sono soluzioni.
* **Ex 19:**
  * (a) Radici $2, 3$ ($\Delta > 0$, $>0$): $x < 2$ oppure $x > 3$.
  * (b) $(x-2)^2 \leqslant 0 \implies$ unico valore $x = 2$ ($\{2\}$).
  * (c) $\Delta = 4 - 20 = -16 < 0$: sempre $>0$, quindi $<0$ è **$\emptyset$** (nessuna soluzione).
* **Ex 20:**
  * (a) $f$ è **bigettiva** (retta obliqua: per ogni $y$, unico $x = \frac{y+2}{3}$).
  * (b) $g$ non è né iniettiva ($g(1) = g(-1) = 1$) né surgettiva ($g(x) \geqslant 0$, $-1$ non è raggiunto).
  * (c) $h$ non è iniettiva ($h(1,2) = h(5,2) = (2,2)$) né surgettiva ($(1,2)$ non ha controimmagine).
* **Ex 21:**
  * $(g \circ f)(x, y) = g(x+y, 2x) = (2x - 1,\; (x+y)^2)$.
  * $(f \circ g)(a, b) = f(b-1, a^2) = (b - 1 + a^2,\; 2b - 2)$.
* **Ex 22:** $x^2 + 1 = 5 \implies x^2 = 4 \implies \text{Preim}_f(5) = \{-2, 2\}$.

### Soluzioni Livello 7–8/10
* **Ex 23:** $q(x) = 2x^2 + x + 6$, resto $r(x) = 7$. *(Verifica: $(2x^2+x+6)(x-2) + 7 = 2x^3 - 3x^2 + 4x - 12 + 7 = 2x^3 - 3x^2 + 4x - 5$).*
* **Ex 24:** Per il Teorema del Resto, divido per $x - (-1)$ quindi calcolo $p(-1) = (-1)^4 - 3(-1)^2 + 2(-1) - 7 = 1 - 3 - 2 - 7 = -11$.
* **Ex 25:**
  * (a) $p(1) = 1 - 4 + 5 - 2 = 0 \implies$ divido per $(x-1)$ e ottengo $(x-1)(x^2 - 3x + 2) = (x-1)^2(x-2)$. Zeri: **$1$ (molt. 2)** e **$2$ (molt. 1)** (sia in $\mathbb{R}$ che in $\mathbb{C}$).
  * (b) $q(x) = x^2(x-1) + (x-1) = (x-1)(x^2+1)$. In $\mathbb{R}$: solo **$1$ (molt. 1)**. In $\mathbb{C}$: **$1, i, -i$** (ciascuno con molt. 1).
* **Ex 26:** $2x^2 + 2x + 5 = 0 \implies x_{1/2} = \frac{-2 \pm \sqrt{4 - 40}}{4} = \frac{-2 \pm 6i}{4} = -\frac{1}{2} \pm \frac{3}{2}i$. Quindi $p(x) = 2\left(x + \frac{1}{2} - \frac{3}{2}i\right)\left(x + \frac{1}{2} + \frac{3}{2}i\right)$.
* **Ex 27:** La 3ª equazione è esattamente la somma della 1ª e della 2ª, quindi è dipendente e si elimina. Dalle prime due: sottraendo $2\cdot(\text{1ª})$ dalla 2ª $\to -y + 3z = -2 \implies y = 3z + 2$; sostituendo nella 1ª: $x = 1 - 2(3z+2) + z = -5z - 3$. Con $z = \alpha \in \mathbb{Q}$: $(x, y, z) = (-5\alpha - 3,\; 3\alpha + 2,\; \alpha)$.
* **Ex 28:** **Sì**: (1) $a - a = 0$ è pari (riflessiva); (2) se $a - b$ è pari, $b - a = -(a - b)$ è pari (simmetrica); (3) se $a - b$ e $b - c$ sono pari, $(a - b) + (b - c) = a - c$ è pari (transitiva). Le classi di equivalenza sono **2**: $[0] = \{\text{numeri pari}\}$ e $[1] = \{\text{numeri dispari}\}$.
* **Ex 29:**
  * (a) **Sì**, perché $(2, -1, 3)$ e $(1, 1, -1)$ non sono proporzionali (i due piani si intersecano).
  * (b) $\lambda(2x - y + 3z - 1) + \mu(x + y - z + 2) = 0$.
  * (c) Sostituendo $(1, 1, 0)$: $\lambda(2 - 1 + 0 - 1) + \mu(1 + 1 - 0 + 2) = 0 \implies 0\lambda + 4\mu = 0 \implies \mu = 0$, e scegliendo $\lambda = 1$ abbiamo **$ (\lambda, \mu) = (1, 0) $** (cioè il piano $\alpha$ stesso!).
* **Ex 30:** I coefficienti $(2, -3)$ e $(-4, 6)$ sono proporzionali ($\times (-2)$), ma i termini noti $4$ e $-1$ no ($4 \cdot (-2) = -8 \neq -1$), quindi le rette sono **parallele distinte**. Distanza $AB = \sqrt{(4-1)^2 + (2-(-2))^2 + (3-3)^2} = \sqrt{9 + 16 + 0} = 5$.
* **Ex 31:** $\arccos(-\frac{\sqrt{2}}{2}) = 135^\circ = \frac{3\pi}{4}$; $\arcsin(\frac{1}{2}) = 30^\circ = \frac{\pi}{6}$; $\arctan(-1) = -45^\circ = -\frac{\pi}{4}$.
* **Ex 32:** Poiché i coefficienti sono reali, insieme a $2 + i$ c'è anche il coniugato **$2 - i$**. Quindi $p(x) = (x-1)^2(x - (2+i))(x - (2-i)) = (x-1)^2(x^2 - 4x + 5) = x^4 - 6x^3 + 14x^2 - 14x + 5$.

### Soluzioni Livello 9–10/10
* **Ex 33:**
  * *Caso base ($n=1$)*: $\sum_{i=1}^1 (2i-1) = 1 = 1^2$. Vero.
  * *Passo induttivo*: suppongo $\sum_{i=1}^n (2i-1) = n^2$. Allora $\sum_{i=1}^{n+1} (2i-1) = n^2 + (2(n+1) - 1) = n^2 + 2n + 1 = (n+1)^2$. Dimostrato.
* **Ex 34:**
  * *Caso base ($n=1$)*: $7^1 - 1 = 6$, divisibile per $6$.
  * *Passo induttivo*: suppongo $7^n - 1 = 6k$ ($k \in \mathbb{N}$). Allora $7^{n+1} - 1 = 7 \cdot 7^n - 1 = 7(6k + 1) - 1 = 42k + 6 = 6(7k + 1)$, che è multiplo di $6$.
* **Ex 35:** Supponiamo per assurdo $\sqrt{3} = \frac{n}{m}$ con $n, m$ primi tra loro. Allora $n^2 = 3m^2 \implies n^2$ è divisibile per $3 \implies n$ è divisibile per $3$ ($n = 3k$). Sostituendo: $9k^2 = 3m^2 \implies m^2 = 3k^2 \implies$ anche $m$ è divisibile per $3$. Assurdo perché $n$ e $m$ erano primi tra loro.
* **Ex 36:**
  * (a) *Iniettiva*: $\frac{2x_1+3}{x_1-1} = \frac{2x_2+3}{x_2-1} \implies (2x_1+3)(x_2-1) = (2x_2+3)(x_1-1) \implies 2x_1x_2 - 2x_1 + 3x_2 - 3 = 2x_1x_2 - 2x_2 + 3x_1 - 3 \implies 5x_2 = 5x_1 \implies x_1 = x_2$. *Surgettiva*: per ogni $y \neq 2$, risolvo $y = \frac{2x+3}{x-1} \implies yx - y = 2x + 3 \implies x(y-2) = y + 3 \implies x = \frac{y+3}{y-2}$ (che non vale mai $1$ perché $y+3 = y-2 \implies 3 = -2$ impossibile).
  * (b) $f^{-1}(y) = \frac{y+3}{y-2}$.
* **Ex 37:** Zeri razionali possibili: $\pm 1$. Proviamo $x=1$: $1 - 2 + 2 - 2 + 1 = 0$! Dividendo per $(x-1)$ otteniamo $x^3 - x^2 + x - 1 = (x-1)(x^2+1)$. Quindi $p(x) = (x-1)^2(x^2+1)$ → zeri in $\mathbb{C}$: **$1$ (molt. 2)**, **$i$ (molt. 1)**, **$-i$ (molt. 1)**.
* **Ex 38:** Notiamo che $(\text{1ª}) + (\text{3ª}) - (\text{2ª})$ dà $(1+1-2)x + (1+2-3)y + (1+k-1-k)z = 2 + 3 - 5 \implies 0 = 0$! Quindi la 3ª equazione è sempre dipendente dalle prime due per **ogni $k \in \mathbb{R}$**! Restano le prime due: $x + y + z = 2$ e $2x + 3y + kz = 5$. Sottraendo $2\cdot(\text{1ª})$ dalla 2ª: $y + (k-2)z = 1 \implies y = 1 - (k-2)\alpha$, e quindi $x = 2 - y - \alpha = 1 + (k-3)\alpha$, con $z = \alpha \in \mathbb{R}$.
* **Ex 39:**
  * (a) Sostituendo $A(1,0,2)$: $\lambda(1-0+2-1) + \mu(2+0-6+5) = 2\lambda + \mu = 0 \implies (\lambda, \mu) = (1, -2)$. Sostituendo $B(3,-1,4)$: $\lambda(3+2+4-1) + \mu(6-1-12+5) = 8\lambda - 2\mu = 0 \implies (\lambda, \mu) = (1, 4)$.
  * (b) **No**, perché le due coppie $(1, -2)$ e $(1, 4)$ **non sono proporzionali** (individuano due piani diversi del fascio; nessun singolo piano del fascio contiene entrambi i punti).
* **Ex 40 (Modello rielaborazione personale):**
  * (1) *Inversa* scambia causa ed effetto ($Q \Rightarrow P$) e può essere falsa anche se l'originale è vera (es. *"se è un cane ha 4 zampe"* è vera, *"se ha 4 zampe è un cane"* è falsa). *Contronominale* scambia e nega entrambi ($\text{non } Q \Rightarrow \text{non } P$) ed è sempre equivalente all'originale (*"se non ha 4 zampe non è un cane"* è vera).
  * (2) $\sqrt{\cdot}$ restituisce sempre la radice principale (non negativa), quindi $\sqrt{(-3)^2} = \sqrt{9} = +3$, che coincide con $|-3| = 3$. In generale $\sqrt{a^2} = |a|$ proprio perché per $a < 0$ il quadrato cancella il segno meno.

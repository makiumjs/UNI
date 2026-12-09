# Quadernone da Biblioteca — Lezioni 1 e 2 (Da Zero a Livello 10/10)

> **Come usare questo documento**:
> 1. Tieni davanti **solo questo file**, un **quaderno a quadretti** e una **penna**.
> 2. Leggi la spiegazione di un blocco alla volta, poi fai subito gli esercizi corrispondenti **senza guardare le soluzioni** in fondo.
> 3. Se ti blocchi, rileggi l'esempio svolto del blocco; solo alla fine controlla le **Soluzioni Passo-Passo** in Parte 4.

---

## Parte 0 — Lezione 1: Le 4 Regole d'Oro dell'Esame

La Lezione 1 non contiene matematica, ma spiega come si prende il voto:
1. **Struttura scritta**: domande chiuse (`0` o `1` punto) + domande aperte ed esercizi (`0–3` punti ciascuno). Orale integrativo facoltativo.
2. **Domande aperte di teoria**: **vietato copiare le frasi delle dispense**. Il docente valuta solo la **rielaborazione personale** (devi saperlo spiegare con parole tue corrette).
3. **Esercizi**: non basta il risultato finale; devi scrivere i **passaggi numerici principali** e citare i **risultati teorici** usati (es. *"Per il Teorema di Ruffini..."*).
4. **Ammissione**: devi aver scaricato **tutto** il materiale dalla piattaforma (già fatto!).

---

## Parte 1 — Dizionario dei Simboli (Traduzione in Italiano)

Non dare nulla per scontato: ogni simbolo è solo un'abbreviazione di una frase italiana.

| Simbolo | Si legge | Significato pratico |
| :---: | :--- | :--- |
| $\in$ / $\notin$ | appartiene / non appartiene | "sta dentro" / "non sta dentro" |
| $\subseteq$ | è sottoinsieme di | "è contenuto dentro" |
| $\cap$ / $\cup$ | intersezione / unione | elementi **in comune** ("e") / **tutti insieme** ("o") |
| $\setminus$ | meno (differenza) | togli gli elementi del secondo insieme |
| $\mid$ | tale che | introduce la regola dentro `{ ... }` |
| $\emptyset$ | insieme vuoto | scatola vuota (0 elementi) |
| $\#\mathcal{I}$ | cardinalità di $\mathcal{I}$ | quanti elementi ci sono dentro $\mathcal{I}$ |
| $\forall$ | per ogni | vale per **tutti**, nessuna eccezione |
| $\exists$ / $\nexists$ | esiste / non esiste | ne basta **almeno uno** / non ce n'è nemmeno uno |
| $\Rightarrow$ | implica | "se è vero a sinistra, **allora** è vero a destra" |
| $\iff$ | se e solo se | vale in entrambe le direzioni (equivalenza) |
| $\sum_{i=m}^{n}$ | sommatoria | somma tutti i termini sostituendo $i$ da $m$ a $n$ |
| $\prod_{i=m}^{n}$ | produttoria | moltiplica tutti i termini sostituendo $i$ da $m$ a $n$ |
| $\deg(p)$ | grado di $p$ | esponente massimo del polinomio $p$ |
| $\bar{z}$ | z coniugato | cambia segno alla parte con la $i$ (es. $\overline{2+3i} = 2-3i$) |
| $\lambda, \mu, \alpha$ | lambda, mi, alfa | lettere greche usate come **parametri** (numeri fissati) |

### Le 5 Scatole Numeriche
* $\mathbb{N} = \{0, 1, 2, 3, \dots\}$ *(Naturali: include lo $0$, niente negativi, niente virgole)*
* $\mathbb{Z} = \{\dots, -2, -1, 0, 1, 2, \dots\}$ *(Interi: positivi, $0$ e negativi, niente virgole)*
* $\mathbb{Q} = \{\frac{n}{m} \mid n \in \mathbb{Z}, m \in \mathbb{N}\setminus\{0\}\}$ *(Razionali: tutte le frazioni)*
* $\mathbb{R}$ *(Reali: tutti i numeri sulla retta, anche $\sqrt{2}, \pi, e$)*
* $\mathbb{C} = \{a + bi \mid a, b \in \mathbb{R}\}$ *(Complessi: dove $i^2 = -1$)*

Vale la catena: $\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R} \subseteq \mathbb{C}$.

---

## Parte 2 — Lezione 2 Spiegata Semplice (7 Blocchi)

### Blocco 1: Insiemi, Radice Quadrata, Modulo e Prodotto Cartesiano
* **Elencazione vs Caratteristica**:
  * Per elencazione: scrivi gli elementi, es. $\{1, 2, 3\}$.
  * Per caratteristica: scrivi la regola, es. $\{n \in \mathbb{Z} \mid -2 \leqslant n < 2\} = \{-2, -1, 0, 1\}$.
  * **Regola d'oro sugli estremi**: `<` / `>` **esclude** il numero; `⩽` / `⩾` **include** il numero!
* **Finito vs Infinito**:
  * $\{n \in \mathbb{N} \mid n < 10\}$ è **finito** (in $\mathbb{N}$ ci si ferma a $0$).
  * $\{n \in \mathbb{Z} \mid n < 10\}$ è **infinito** (in $\mathbb{Z}$ si scende all'infinito: $-1, -2, -3, \dots$).
* **Intersezione e Unione**:
  * $A \cap B$: solo ciò che sta **in entrambi**.
  * $A \cup B$: tutto ciò che sta **in almeno uno** dei due.
  * Formula utile: $\#A + \#B = \#(A \cup B) + \#(A \cap B)$.
* **⚠️ Trappola della Radice Quadrata ($\sqrt{a}$)**:
  * Per $a \geqslant 0$, $\sqrt{a}$ indica la **radice quadrata principale**, cioè l'**unico** numero **non negativo** il cui quadrato è $a$.
  * Quindi $\sqrt{9} = \mathbf{3}$ (e **MAI** $\pm 3$!).
  * Invece $\sqrt{a^2} = |a|$ *(modulo o valore assoluto)*: se $a = -5$, $\sqrt{(-5)^2} = \sqrt{25} = 5 = |-5|$.
* **Prodotto Cartesiano ($A \times B$ e $A^n$)**:
  * $A \times B = \{(x, y) \mid x \in A, y \in B\}$ è l'insieme di tutte le **coppie ordinate** (l'ordine conta: $(1,2) \neq (2,1)$).
  * $\{0, 1\}^3$ contiene tutte le $2^3 = 8$ terne di $0$ e $1$.

---

### Blocco 2: Logica e Dimostrazioni
* **Proposizione**: una frase a cui si può rispondere **Vero** o **Falso**.
  * Le **domande** (*"Piove?"*) o i comandi (*"Apri la porta!"*) **non** sono proposizioni.
* **Implicazione ($P \Rightarrow Q$)** (*"Se $P$ allora $Q$"*):
  * $P$ si chiama **ipotesi** (condizione *sufficiente*); $Q$ si chiama **tesi** (condizione *necessaria*).
  * **Inversa**: $Q \Rightarrow P$ *(scambi ipotesi e tesi — NON è equivalente all'originale!)*.
  * **Contronominale**: $\text{non } Q \Rightarrow \text{non } P$ *(scambi E neghi entrambe — è **sempre equivalente** a $P \Rightarrow Q$!)*.
  * *Esempio*: "$x$ pari $\Rightarrow$ $2x$ pari"
    * Inversa: "$2x$ pari $\Rightarrow$ $x$ pari" *(falsa se $x=3$: $6$ è pari ma $3$ è dispari!)*.
    * Contronominale: "$2x$ dispari $\Rightarrow$ $x$ dispari" *(vera!)*.
* **Negazione dei quantificatori**:
  * $\forall$ diventa $\exists$, e $\exists$ diventa $\forall$.
  * Poi si nega la condizione finale (`=` $\leftrightarrow$ `≠`, `<` $\leftrightarrow$ `⩾`, `>` $\leftrightarrow$ `⩽`, `∈` $\leftrightarrow$ `∉`, "pari" $\leftrightarrow$ "dispari").
  * *Esempio*: negazione di *"Esiste $x \in \mathbb{N}$ pari tale che $2x$ è pari"* $\longrightarrow$ *"Per ogni $x \in \mathbb{N}$ pari, $2x$ è dispari"*.
* **I 3 Tipi di Dimostrazione**:
  1. **Deduttiva**: catena diretta $P \Rightarrow \dots \Rightarrow Q$.
  2. **Per assurdo**: si dimostra $\text{non } Q \Rightarrow \text{non } P$ (oppure si suppone $\text{non } Q$ e si arriva a una contraddizione, come nella dimostrazione che $\sqrt{2} \notin \mathbb{Q}$).
  3. **Per induzione** (quando c'è un intero $n \geqslant n_0$):
     * *Caso base*: verifichi che la formula vale per $n = n_0$ (es. $n=1$).
     * *Passo induttivo*: **supponi** che valga per $n$ (*ipotesi induttiva*) e **dimostri** che vale per $n+1$.

---

### Blocco 3: Algebra, Sommatorie, Equazioni, Sistemi e Disequazioni
* **Sommatoria**: $\sum_{i=1}^{4} (2i - 1) = (2\cdot 1 - 1) + (2\cdot 2 - 1) + (2\cdot 3 - 1) + (2\cdot 4 - 1) = 1 + 3 + 5 + 7 = 16$.
  * Caso limite: se l'indice sotto è maggiore di quello sopra (es. $\sum_{i=5}^{3} a_i$), la somma vale **$0$** (per la produttoria $\prod$ vale **$1$**).
* **Equazioni con parametri**: un parametro (es. $a, k$) è un numero fissato ma sconosciuto. Quando dividi per un'espressione che contiene il parametro, **devi sempre discutere il caso in cui vale $0$**!
  * *Esempio*: $(a - 2)x = 5$:
    * se $a \neq 2 \implies x = \frac{5}{a-2}$;
    * se $a = 2 \implies 0\cdot x = 5 \implies$ **nessuna soluzione**.
* **Sistemi di equazioni lineari**:
  * **3 operazioni lecite** (lasciano le stesse soluzioni): (I) scambiare due equazioni; (II) moltiplicare un'equazione per un numero **non nullo**; (III) sommare a un'equazione un multiplo di un'altra.
  * Se un'equazione è combinazione delle altre è **dipendente** e puoi cancellarla!
  * Le variabili che restano libere diventano **parametri** (es. $z = \alpha$).
* **Disequazioni di 2° grado ($ax^2 + bx + c > 0$ con $a > 0$)**:
  * Risolvi $ax^2 + bx + c = 0$ con $\Delta = b^2 - 4ac$:
    * Se $\Delta > 0$ (due radici $x_1 < x_2$): **$>0$** vuole valori **esterni** ($x < x_1$ o $x > x_2$); **$<0$** vuole valori **interni** ($x_1 < x < x_2$).
    * Se $\Delta = 0$ (una radice $\bar{x}$): $ax^2+bx+c = a(x-\bar{x})^2 \geqslant 0$ sempre (è $>0$ per $x \neq \bar{x}$, mai $<0$).
    * Se $\Delta < 0$: il polinomio è **sempre positivo** ($>0$ sempre vero $\to \mathbb{R}$; $<0$ mai vero $\to \emptyset$).

---

### Blocco 4: Numeri Complessi ($\mathbb{C}$)
Dato $z = a + bi$ (con $a, b \in \mathbb{R}$ e $i^2 = -1$):
* **Addizione/Sottrazione**: $(a+bi) + (c+di) = (a+c) + (b+d)i$.
* **Moltiplicazione**: moltiplica termine a termine e sostituisci **$i^2 = -1$**:
  $$(2 + 3i)(1 - 4i) = 2 - 8i + 3i - 12i^2 = 2 - 5i - 12(-1) = 14 - 5i.$$
* **Coniugato**: $\overline{a + bi} = a - bi$. *(I numeri reali sono gli unici che coincidono col proprio coniugato)*.
* **Inverso e Divisione**: per togliere la $i$ dal denominatore, moltiplica sopra e sotto per il **coniugato del denominatore**:
  $$\frac{2 - 4i}{3 - i} = \frac{(2 - 4i)(3 + i)}{(3 - i)(3 + i)} = \frac{6 + 2i - 12i - 4i^2}{9 - i^2} = \frac{10 - 10i}{10} = 1 - i.$$

---

### Blocco 5: Polinomi ed Equazioni Polinomiali
* **Grado**: $\deg(p)$ è l'esponente massimo ($-\infty$ per il polinomio nullo $0$).
  * Grado del prodotto: $\deg(p \cdot q) = \deg(p) + \deg(q)$.
  * Grado della somma: $\deg(p + q) \leqslant \max(\deg(p), \deg(q))$.
* **Divisione tra polinomi**: $p(x) = q(x) \cdot d(x) + r(x)$ con $\deg(r) < \deg(d)$.
  * Ad ogni passo dividi il termine di grado massimo del dividendo per quello del divisore, moltiplichi per $d(x)$ e **sottrai** (occhio ai segni!).
* **Teorema del Resto**: il resto della divisione di $p(x)$ per $(x - \alpha)$ è semplicemente **$p(\alpha)$**.
* **Teorema di Ruffini**: $\alpha$ è uno zero di $p(x)$ (cioè $p(\alpha) = 0$) $\iff p(x)$ è divisibile per $(x - \alpha)$.
* **Zeri e Molteplicità**:
  * **Teorema fondamentale dell'algebra**: ogni polinomio di grado $n \geqslant 1$ a coefficienti complessi ha **esattamente $n$ zeri in $\mathbb{C}$**, contati ciascuno con la sua **molteplicità** (il massimo esponente $m$ tale che $(x-\alpha)^m$ divide $p(x)$).
  * Se $p(x)$ è a coefficienti **reali** e ha una radice complessa $\alpha$, allora ha anche il suo coniugato $\bar{\alpha}$!
  * **Trucco zeri razionali** (coefficienti interi): se $\frac{b}{c} \in \mathbb{Q}$ è uno zero, allora $b$ divide il termine noto $a_0$ e $c$ divide il coefficiente direttore $a_n$.

---

### Blocco 6: Funzioni
Data $f : \mathcal{I} \to \mathcal{J}$ ($\mathcal{I}$ = dominio, $\mathcal{J}$ = codominio):
* **Immagine**: $\text{Im}(f) = \{f(x) \mid x \in \mathcal{I}\}$ (i valori davvero raggiunti).
* **Controimmagine** di $y$: $\text{Preim}_f(y) = \{x \in \mathcal{I} \mid f(x) = y\}$ (gli input che finiscono in $y$).
* **Surgettiva**: $\text{Im}(f) = \mathcal{J}$ (ogni elemento del codominio è raggiunto almeno una volta).
* **Iniettiva**: $x_1 \neq x_2 \implies f(x_1) \neq f(x_2)$ (cioè $f(x_1) = f(x_2) \implies x_1 = x_2$: due input diversi non danno mai lo stesso output).
* **Bigettiva (o Invertibile)**: sia iniettiva che surgettiva (ogni $y \in \mathcal{J}$ ha esattamente 1 controimmagine). Esiste allora $f^{-1} : \mathcal{J} \to \mathcal{I}$.
* **Composizione**: $(g \circ f)(x) = g(f(x))$ — **si applica prima la funzione a destra ($f$)** e poi quella a sinistra ($g$)!

---

### Blocco 7: Relazioni di Equivalenza, Rette e Piani
* **Relazione di equivalenza ($\sim$)**: deve soddisfare tutte e 3 le proprietà:
  1. **Riflessiva**: $x \sim x$
  2. **Simmetrica**: $x \sim y \implies y \sim x$
  3. **Transitiva**: $x \sim y$ e $y \sim z \implies x \sim z$
  * **Classe di equivalenza $[x]$**: l'insieme di **tutti** gli elementi equivalenti a $x$. Le classi formano una **partizione** (insieme quoziente).
* **Rette nel piano**: $ax + by + c = 0$ (implicita) oppure $y = mx + q$ (esplicita, con $m = -a/b$ coeff. angolare).
  * Due rette sono **parallele** $\iff (a, b)$ e $(a', b')$ sono proporzionali.
* **Piani nello spazio**: $ax + by + cz + d = 0$ (1 equazione!).
  * Due piani sono **paralleli** $\iff (a, b, c)$ e $(a', b', c')$ sono proporzionali.
  * **Fascio di piani**: $\lambda(ax+by+cz+d) + \mu(a'x+b'y+c'z+d') = 0$. Per trovare il piano del fascio passante per un punto $P$, sostituisci le coordinate di $P$ e risolvi in $(\lambda, \mu)$.
* **Rette nello spazio**:
  * **Complanari**: sullo stesso piano (coincidenti, incidenti, parallele).
  * **Sghembe**: NON stanno sullo stesso piano (né parallele, né incidenti).
  * **Forma implicita**: sistema di **2 piani incidenti** $\begin{cases} a_1x+b_1y+c_1z+d_1=0 \\ a_2x+b_2y+c_2z+d_2=0 \end{cases}$ dove $(a_1,b_1,c_1)$ e $(a_2,b_2,c_2)$ **NON** sono proporzionali!
* **Distanza tra due punti**: $AB = \sqrt{(x_B-x_A)^2 + (y_B-y_A)^2 + (z_B-z_A)^2}$.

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

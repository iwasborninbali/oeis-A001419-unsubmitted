> **Unverified report of a ChatGPT agent** (thread `prior-art-a001419`, sent 2026-11-29T09:24:56Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll start with the two OEIS entries, then trace the literature on lattice-animal pattern theorems and polyomino holes, checking definitions, publication dates, and subsequent citations. I’ll distinguish verified full-text results from search leads and inaccessible sources.

I found a decisive general theorem by Neal Madras (1999) and an explicit application to holes in Érika Roldán Roa’s 2018 thesis. The indexed A000105 entry also credits Madras in a January 2024 comment. I’m checking earlier sources, later citations, and whether A001419 itself has been updated. Direct OEIS page requests have returned HTTP 403, so that part of the audit may remain incomplete.

The backward search uncovered an earlier source: Whittington and Soteros stated the site-animal pattern theorem in print in 1990, attributing it to a 1988 personal communication from Madras. The 1999 paper remains the earliest full proof I have located; the 1990 statement changes the priority history.

# **Independent literature-search report**

****Athanor lab — OEIS A001419: “Almost all polyominoes are holey”**** Search date: 29 November 2026 Scope: mathematical prior art, publication priority, OEIS coverage and related contemporary research.

Verdict

known-present

****The conjecture is proved, including a substantially stronger exponential estimate.****

- ****1990:**** Whittington and Soteros publish the applicable pattern theorem, attributing it to a 1988 communication from Neal Madras.
- ****1999:**** Madras publishes a general proof in **A pattern theorem for lattice clusters**.
- ****2018:**** Érika Roldán Roa explicitly proves the result for polyominoes in her doctoral thesis, Corollaries 3 and 4, p. 40.
- ****2024:**** Johann Peters records the resolution of the conjecture in OEIS A000105.
- ****2026:**** Baralić and Uppal reiterate the result, citing Roldán's thesis.

The indexed version of A001419 still presents the statement as a conjecture. The proposed reference addition is justified, although the mathematical result and its resolution are already known.

The result holds for fixed, one-sided and free polyominoes. The probability of having no holes tends to zero exponentially in all three classes. ![](https://www.google.com/s2/favicons?domain=https://www.statslab.cam.ac.uk&sz=32)statslab.cam.ac.uk+4

## **1. Vocabulary**

The principal discovery was that the claim belongs to the literature on ****pattern theorems for lattice animals****, rather than primarily to the enumerative literature on polyominoes.

| Area | Vocabulary used |
| --- | --- |
| Enumerative combinatorics | Polyomino, polyominoes, polyominos, n-omino, square animal, cell growth |
| Statistical mechanics | Lattice animal, site animal, bond animal, lattice cluster, branched polymer, percolation cluster |
| Topology | Hole, holey, hole-free, unholey, simply connected, multiply connected, first Betti number, homology |
| Asymptotic combinatorics | Almost all, typical, asymptotic proportion, growth constant, connective constant, exponential rarity |
| Proof methods | Pattern theorem, proper pattern, pattern avoidance, Madras's theorem, Kesten's pattern theorem |
| Symmetry conventions | Fixed, free, one-sided, translation classes, rotations, reflections |
| Probability | Uniform random polyomino, random lattice animal, probability tending to one |
| French | Polyominos, trous, théorème, asymptotique |
| German | Polyominos, Löcher, Wachstum, fast alle |
| Russian | Полимино, дыр, асимптотика |
| Spanish | Poliominós, agujeros, teorema patrón |

Notation used for identifying equivalent statements:

$$
\frac{A001419(n)}{A000105(n)}\longrightarrow1,
$$

$$
\frac{A000104(n)}{A000105(n)}\longrightarrow0,
$$

and, more generally,

$$
\limsup_{n\to\infty} B_n^{1/n}
<
\lim_{n\to\infty} T_n^{1/n},
$$

where $T_n$ counts all polyominoes and $B_n$ counts those without holes.

The last formulation was especially productive in identifying stronger prior art.

## **2. Search log**

****Audit qualification:**** The substantive literature search succeeded, but the complete search protocol could not be finished. In particular, direct OEIS entry and revision-history requests repeatedly returned HTTP 403. Search-engine-indexed entry text was accessible.

The search interface also did not consistently expose per-query result totals, and an exact count of screened records was not retained for every batch. I use `NR` for an unavailable result count and `NL` for a screening count that was not logged, rather than inventing numbers. Queries grouped within a row were run separately.

### **2.1 OEIS and numerical fingerprints**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `https://oeis.org/A001419`; `https://oeis.org/A000105` | HTTP 403 | 0 direct | Indexed copies located |
| 2 | Indexed OEIS | `site:oeis.org/A001419 polyominoes holey Mason` | NR | ≥1 | F1 |
| 3 | Indexed OEIS | `site:oeis.org/A000105 polyominoes references` | NR | ≥1 | F2 |
| 4 | Indexed OEIS | `site:oeis.org/A001419 "REFERENCES" "LINKS" "CROSSREFS"` | NR | ≥1 | F1 |
| 5 | Indexed OEIS | `site:oeis.org/A000105 "REFERENCES" "LINKS" "CROSSREFS" "Madras"` | NR | ≥1 | F2, F4 |
| 6 | Indexed OEIS | `site:oeis.org/A001419 "Conjecture" "Madras" "Roldán"` | NR | NL | No direct correction found |
| 7 | OEIS internal format and history | Entry internal-format, history and draft URLs | HTTP 403 | 0 direct | History unverified |
| 8 | Indexed OEIS | `site:oeis.org/A000104 Madras holey` | NR | NL | Complementary sequence |
| 9 | Indexed OEIS | `site:oeis.org "one-sided" "with holes" polyominoes` | NR | NL | Related classifications |
| 10 | Indexed OEIS | `site:oeis.org "A389193" "A389190" "A389191"` | NR | NL | F8 |
| 11 | Plain web, numbers only | `"1, 6, 37, 195, 979, 4663, 21474"` | NR | ≥1 | F9 |
| 12 | Plain web, numbers only | `"425449, 1849252, 7946380, 33840946"` | NR | NL | No additional theorem |
| 13 | Plain web, differences only | `"5, 31, 158, 784, 3684, 16811"` | NR | NL | No additional theorem |
| 14 | Indexed OEIS, fingerprints | Rows 11–13 with `site:oeis.org` | NR | NL | A001419 and related entries |
| 15 | Indexed OEIS, original offset | `site:oeis.org/A001419 "0, 0, 0, 0, 0, 0, 1, 6"` | NR | NL | No new identification |
| 16 | Indexed OEIS | `site:oeis.org "A001419" "A000104" "A057418"` | NR | ≥3 | F1, F8 |
| 17 | OEIS Wiki | `https://oeis.org/wiki/PF-Polyomino-Holeyness` | 1 | 1 | F8 |
| 18 | Indexed OEIS Wiki | `site:oeis.org/wiki/PF-Polyomino-Holeyness Madras Roldan growth conjecture` | NR | ≥4 | F2, F8 |
| 19 | Indexed OEIS cross-references | `site:oeis.org/A001419 "CROSSREFS"`; `site:oeis.org/A000105 "CROSSREFS"` | NR | NL | Cross-reference leads |

### **2.2 Mathematical literature and citation indexes**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 20 | General full-text web index | `polyominoes almost all have holes pattern theorem lattice animals holes` | NR | NL | F4, F5 |
| 21 | General full-text web index | `polyominoes holes asymptotic simply connected pattern theorem Madras` | NR | NL | F4, F5 |
| 22 | General full-text web index | `random polyominoes homology holes Roldan pattern theorem asymptotic` | NR | NL | F5 |
| 23 | General full-text web index | `lattice animals hole free growth constant polyomino holes pattern theorem earlier 1980` | NR | NL | Historical leads |
| 24 | General full-text web index | `"polyominoes" "holes" "exponentially" Madras Roldán` | NR | NL | F5, F6 |
| 25 | arXiv, unrestricted years | `https://arxiv.org/abs/math/9902161`; `https://arxiv.org/pdf/math/9902161` | 2 | 2 | F4 |
| 26 | zbMATH Open | `site:zbmath.org "lattice clusters" Madras` | NR | NL | Bibliographic lead; direct access blocked |
| 27 | Semantic Scholar | `site:semanticscholar.org "A pattern theorem for lattice clusters" Madras` | NR | NL | Citation leads |
| 28 | OpenAlex | `site:openalex.org "A pattern theorem for lattice clusters"`; direct DOI-based work lookup | NR | NL | Direct lookup unsuccessful |
| 29 | Google Scholar | Direct title search for Madras's paper | Unavailable | 0 | None inspected |
| 30 | MaRDI and general citation discovery | `"A pattern theorem for lattice clusters" Madras earlier holes animals` | NR | ≥1 | F4; backward and forward citations |
| 31 | arXiv, recent literature | `site:arxiv.org polyominoes holes pattern theorem homology` — 730-day recency restriction | NR | NL | F6, F12 |
| 32 | Historical full-text search | `"polyominoes" "without holes" "growth constant" before:1999-01-01` | NR | NL | No earlier explicit proof |
| 33 | Historical full-text search | `"lattice animals" "holes" "exponentially" before:1999-01-01` | NR | NL | Historical leads |
| 34 | Historical full-text search | `"lattice animals" "pattern theorem" before:1999-01-01` | NR | NL | F3 |
| 35 | Historical citation chasing | `"Madras" "pattern theorem" "1988" animals unpublished` | NR | NL | F3 |
| 36 | Historical citation chasing | `"Lattice animals: rigorous results and wild guesses" Whittington Soteros 1990` | NR | ≥1 | F3 |
| 37 | Historical citation chasing | `"Madras" "pattern theorem" "1988" lattice animals` | NR | NL | F3 |
| 38 | Historical citation chasing | `Janse van Rensburg Madras 1997 lattice animals pattern theorem weighted 2.4 2.8` | NR | NL | F10 |
| 39 | Historical citation chasing | `"Metropolis Monte Carlo simulation of lattice animals" Madras pdf pattern theorem` | NR | ≥2 | F10 |
| 40 | Historical citation chasing | `"pattern theorem" "site animals" Madras before:1999-01-01` | NR | NL | F3, F4 |
| 41 | Author bibliography | Neal Madras, research and publication list | 1 | 1 | F4, F10 |
| 42 | Thesis full text | Roldán Roa thesis, CIMAT institutional repository and supervisor's copy | 2 | 2 | F5 |
| 43 | Forward citation chasing | `"polyominoes" "holes" "pattern theorem" -site:oeis.org` | NR | NL | F5, F6 |
| 44 | Forward citation chasing | `"polyominoes" "almost all" "holes" -site:oeis.org` | NR | NL | F5, F7 |
| 45 | Related-field search | `"lattice animals" "hole" "pattern theorem"` | NR | NL | F3, F4 |
| 46 | Older enumeration literature | `"polyominoes" "holes" "Read" "growth" 1962` | NR | NL | Enumeration leads |
| 47 | Older enumeration literature | `"polyominoes" "without holes" "Müller" Szymanski configurations` | NR | NL | Enumeration leads |
| 48 | Algebraic combinatorics | `"multiply connected polyominoes" asymptotic growth` | NR | NL | F9 |
| 49 | Recent arXiv literature | `site:arxiv.org polyomino holes "Shirakawa" 2025` | NR | ≥1 | F12 |
| 50 | Conference literature | `Roldan polyominoes holes Gathering for Gardner 2018 almost all` | NR | NL | F7 |

### **2.3 Other sources, public discussions and contemporary work**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 51 | A-number citations | `"A001419" polyomino -site:oeis.org -iwasborninbali` | NR | NL | Enumeration literature |
| 52 | A-number citations | `"A000105" "holes" polyomino -site:oeis.org -iwasborninbali` | NR | NL | Related counts |
| 53 | MathOverflow | `site:mathoverflow.net polyominoes holes almost all` | NR | NL | No additional proof |
| 54 | Mathematics Stack Exchange | `site:math.stackexchange.com polyominoes holes asymptotic` | NR | ≥1 | F11 |
| 55 | SeqFan | `site:list.seqfan.eu polyominoes holes A001419` | NR | NL | No relevant proof surfaced |
| 56 | SeqFan | `site:seqfan.eu "A001419"` | NR | NL | No relevant proof surfaced |
| 57 | Wikipedia | `site:en.wikipedia.org polyomino holes enumeration` | NR | ≥1 | Definitions and counts |
| 58 | MathWorld | `site:mathworld.wolfram.com polyomino holes` | NR | ≥1 | Definitions and counts |
| 59 | Erdős Problems | `site:erdosproblems.com polyomino holes` | Access restricted | 0 direct | Not identified as a named Erdős problem |
| 60 | GitHub | `site:github.com polyomino holes "A001419" -iwasborninbali` | NR | NL | No independent proof surfaced |
| 61 | GitHub | `site:github.com polyomino holes "pattern theorem" -iwasborninbali` | NR | NL | No independent proof surfaced |
| 62 | Zenodo | `site:zenodo.org polyomino holes pattern theorem`; `site:zenodo.org polyomino holes Madras` | NR | NL | No additional proof surfaced |
| 63 | AI mathematical-results collections | `site:matharena.ai arxivmath polyomino deep holes` | NR | ≥1 | F13 |
| 64 | French-language search | `"polyominos" "trous" "théorème" asymptotique` | NR | NL | No earlier proof |
| 65 | German-language search | `"Polyominos" "Löcher" Wachstum fast alle` | NR | NL | No earlier proof |
| 66 | Russian-language search | `"полимино" "дыр" асимптотика` | NR | NL | No earlier proof |
| 67 | Spanish-language search | `"poliominós" "agujeros" teorema patrón` | NR | NL | No earlier proof |
| 68 | Specialist enumeration resources | Joseph Myers's polyomino tables; Tomás Oliveira e Silva's linked enumeration resource | 2 attempted | 1 accessible | Finite enumeration |

No Athanor lab publication, repository or personal page belonging to Aleksei Kudriashov was used as independent prior art. No external writing, registration or communication was performed.

## **3. Findings**

### **F1 — A001419: the unresolved wording in the target entry**

Reference missing in indexed version

****Bibliographic record:**** The OEIS Foundation, **The On-Line Encyclopedia of Integer Sequences**, A001419, number of n-celled polyominoes with holes.

****URL:**** [oeis.org/A001419](https://oeis.org/A001419)

****Location:**** COMMENTS, block signed John Mason, 6 September 2022.

****Quotation:****

> Conjecture: Almost all polyominoes are holey.

The entry gives the equivalent ratio involving A000105. It also supplies the complementary enumeration formula

$$
A001419(n)=A000105(n)-A000104(n).
$$

****Discovery:**** Rows 1–6, 16, 19.

****Status:**** `read in full text` — indexed entry text only; direct live entry access was unsuccessful.

****Relation:**** Same statement, presented as a conjecture.

****Public date:**** Comment dated 6 September 2022.

I did not find the Madras reference or the Roldán thesis in the indexed reference and link sections of A001419. This is not a verified statement about unpublished drafts or subsequent unindexed revisions. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

### **F2 — A000105: the conjecture has already been resolved in the OEIS**

Already in the OEIS

****Bibliographic record:**** The OEIS Foundation, A000105, number of free polyominoes with $n$ cells.

****URLs:**** [A000105](https://oeis.org/A000105); [internal representation](https://oeis.org/A000105/internal).

****Location:**** COMMENTS, John Mason, 11 December 2021, with a subsequent correction by Johann Peters.

****Quotation:****

> This is true, a consequence of Madras's 1999 pattern theorem. - Johann Peters, Jan 06 2024

The original comment formulates the conjecture as the proportion of holeless polyominoes tending to zero. This is exactly equivalent to the A001419 formulation.

The entry's LINKS section also includes Madras's 1999 paper and its arXiv version.

****Discovery:**** Rows 3, 5, 18–19.

****Status:**** `read in full text` — indexed entry text; direct live access blocked.

****Relation:**** Same statement, explicitly identified as established.

****Public date:**** The conjecture comment is dated 11 December 2021; the resolution is dated 6 January 2024. The exact publication timestamp of the edit was not independently reconstructed.

This finding independently establishes that the proposed submission is an improvement to an existing OEIS record, not a new mathematical discovery or the first recognition of the theorem within the OEIS. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

### **F3 — Whittington and Soteros, 1990: earliest published applicable theorem located**

****Bibliographic record:****

S. G. Whittington and C. E. Soteros. “Lattice animals: Rigorous results and wild guesses.” In G. R. Grimmett and D. J. A. Welsh (eds.), **Disorder in Physical Systems: A Volume in Honour of J. M. Hammersley**. Oxford: Clarendon Press, 1990, pp. 323–335.

****Full text:**** [Cambridge-hosted chapter PDF](https://www.statslab.cam.ac.uk/~grg1000/books/hammfest/19-sgw.pdf).

****Exact location:**** Section 4, pp. 329–330, especially equation (4.2).

****Quotation:****

> The theorem is valid if bond animals are replaced by site animals

The corresponding equation is

$$
\limsup_{n\to\infty}\frac{\log A_n(P)}{n}
<
\log\Lambda,
\tag{4.2}
$$

where $A_n(P)$ counts site animals avoiding a proper pattern $P$, and $\Lambda$ is the site-animal growth constant.

This applies directly to the pattern consisting of an occupied square ring surrounding an unoccupied central site. Holeless animals necessarily avoid that pattern.

****Discovery:**** Rows 34–37, through backward citation chasing from Madras's work.

****Status:**** `read in full text`.

****Relation:**** Stronger and more general statement; the conjecture follows immediately.

****Public date:**** 1990.

#### **Priority attribution**

The chapter attributes the pattern theorem to Madras. Its bibliography, p. 334, identifies the source as:

> Madras, N. (1988). Personal communication.

Thus, the literature documents the theorem as having been obtained by Madras in 1988. However, that does not establish a public publication date of 1988, and I did not locate the underlying communication.

The chapter states the theorem and gives applications. It is not the full original proof of the general pattern theorem.

****Historical significance:**** 1990, rather than 1999, is the earliest published statement of the applicable result that I located. Mathematical attribution remains with Neal Madras. ![](https://www.google.com/s2/favicons?domain=https://www.statslab.cam.ac.uk&sz=32)statslab.cam.ac.uk+2

### **F4 — Neal Madras, 1999: general rigorous proof**

Primary theorem reference

****Bibliographic record:****

Neal Madras. “A pattern theorem for lattice clusters.” **Annals of Combinatorics** ****3**** (1999), 357–384.

****Identifier:**** [arXiv:math/9902161](https://arxiv.org/abs/math/9902161).

****Full text:**** [arXiv PDF](https://arxiv.org/pdf/math/9902161).

****Exact locations in the author's PDF:****

- Section 2.3: proper patterns and cluster axioms.
- Section 2.4, Theorem 2.1, p. 10, equation (16): the pattern theorem.
- Section 3.3, Proposition 3.1, p. 15: applicability of the cluster axiom to site animals.
- Section 3.4: application to the relevant lattice-cluster families.
- Section 4: proofs of the principal theorems.

****Quotation — Proposition 3.1:****

> Axiom (CA4) holds for bond animals, site animals, and bond trees.

Theorem 2.1 gives, in the unweighted case relevant here, an estimate of the form

$$
\limsup_{n\to\infty}
\left|\mathcal G_n[\leq\epsilon n;P]\right|^{1/n}
<
\lambda
$$

for some $\epsilon>0$.

Here the exceptional family contains the size-$n$ clusters with at most $\epsilon n$ occurrences of a prescribed proper pattern.

****Discovery:**** Rows 20–30, 40–41, and A000105's references.

****Status:**** `read in full text`.

****Relation:**** Substantially stronger than the claimed limit.

The theorem implies that almost every large site animal has not merely one hole but at least a positive constant times $n$ holes, with an exponentially small exceptional proportion.

****First verified public date:**** 12 February 1999, the arXiv submission date.

There is also a public seminar record:

Neal Madras, “A Pattern Theorem for Lattice Clusters,” Fields Institute, 9 September 1998. [Seminar record](https://www.fieldsinstitute.ca/talks/Pattern-Theorem-Lattice-Clusters).

The seminar record is `abstract only` evidence of an earlier public presentation, not an earlier inspected proof.

Madras's introduction credits earlier pattern-theorem work for self-avoiding walks to Kesten, 1963. The animal theorem requires a different proof; Kesten's walk theorem is not, by itself, the required polyomino reference. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+4

### **F5 — Érika Roldán Roa, 2018: explicit proof of the polyomino statement**

Best direct reference for A001419

****Bibliographic record:****

Érika B. Roldán Roa. **Topological, geometric and combinatorial properties of random polyominoes**. Doctoral thesis in Probability and Statistics, Centro de Investigación en Matemáticas (CIMAT), Mexico, May 2018. Supervisors: Matthew Kahle and Víctor Pérez-Abreu C.

****Full text:****

- [CIMAT institutional repository](https://cimat.repositorioinstitucional.mx/jspui/bitstream/1008/982/1/TE%20707.pdf)
- [Supervisor-hosted PDF](https://www.cimat.mx/~pabreu/TesisErikaRoldan.pdf)

****Exact location:**** Chapter 3, §3.2, particularly Theorem 4, p. 35, and Corollaries 3 and 4, p. 40.

****Exact quotation — Corollary 3:****

> The number of polyominoes with holes grows exponentially faster than the number of polyominoes without holes.

Corollary 4 gives

$$
\lim_{n\to\infty}\mathbb P[H_{\epsilon n}]=1,
\tag{3.15}
$$

where $H_{\epsilon n}$ is the event that the randomly selected $n$-omino has more than $\epsilon n$ holes.

Theorem 4 proves the necessary strict separation of exponential growth rates:

$$
\limsup_{n\to\infty}
|E^n_{\epsilon n}|^{1/n}<\lambda.
\tag{3.3}
$$

The exceptional family $E^n_{\epsilon n}$ is defined using occurrences of a unit-hole pattern. The proof occupies pp. 36–40.

****Definition check:**** Section 3.3, p. 42, explicitly confirms that the family contains one representative of each integer-translation class. These are ****fixed polyominoes****, in OEIS terminology.

The result passes to one-sided and free polyominoes by the bounded-orbit argument given below.

****Discovery:**** Rows 20–24, 42–45.

****Status:**** `read in full text`.

****Relation:**** The exact claim is explicitly stated and proved, together with a substantially stronger result.

****Date:**** Thesis dated May 2018; declaration signed 10 May 2018. The original repository deposit date was not established.

This is the most directly relevant reference found. Unlike the 1999 general theorem, it requires the reader to perform essentially no mathematical translation from another field. The only remaining step for A001419 is passing from fixed to free polyominoes. ![](https://www.google.com/s2/favicons?domain=https://www.cimat.mx&sz=32)cimat.mx+3

### **F6 — Baralić and Uppal, 2026: recent explicit acknowledgment**

****Bibliographic record:****

Đorđe Baralić and Shiven Uppal. “Polyominoes with maximal number of deep holes.” Preprint, 2026.

****Identifier and full text:**** [arXiv:2601.06840v1](https://arxiv.org/html/2601.06840v1).

****Exact location:**** Section 1, introduction; reference [14].

****Quotation:****

> polyominoes with holes grow exponentially faster than simply connected polyominoes.

The paper cites Roldán Roa's 2018 thesis for this fact.

****Discovery:**** Rows 24, 31, 43; forward citation chasing from the thesis.

****Status:**** `read in full text`.

****Relation:**** Same statement in stronger exponential form, acknowledged as prior work rather than established anew.

****First public date:**** 11 January 2026.

The main research problem of this preprint concerns the maximum possible number of **deep holes**, whose boundaries avoid other boundary components. It is not a new solution to the prevalence conjecture.

Terminology requires caution: its use of **free** in connection with holelessness is not necessarily the OEIS convention of identifying shapes under rotations and reflections. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+2

### **F7 — Roldán's subsequent public expositions**

****Bibliographic record A:****

Érika Berenice Roldán Roa, “Polyominoes with Maximally Many Holes,” Gathering for Gardner 13, April 2018.

The indexed description of the presentation explicitly says that almost all polyominoes have holes and that the two families have different exponential growth rates.

****Status:**** `not opened` — video retrieval failed; only the indexed description was inspected.

The presentation may establish an explicit public statement before the May 2018 thesis date. I cannot verify when the relevant wording was first publicly available or whether it occurs in the actual recording.

****Bibliographic record B:****

Érika Roldán, interview with Kevin Knudson and Evelyn Lamb, **My Favorite Theorem**, episode 66, 15 May 2021.

****Full transcript:**** [Episode 66 — Érika Roldán](https://kpknudson.com/my-favorite-theorem/2021/5/15/episode-66-erika-roldn).

****Location:**** Discussion of random polyominoes and asymptotic hole counts.

****Quotation:****

> it will have most likely a linear amount of holes with respect to the number of tiles.

****Discovery:**** Row 50 and associated author/public-exposition searches.

****Status:**** `read in full text` for the interview transcript.

****Relation:**** Public exposition of the stronger result; no new proof.

****Public date:**** 15 May 2021 for the verified transcript. ![](https://www.google.com/s2/favicons?domain=https://www.youtube.com&sz=32)YouTube+1

### **F8 — Equivalent and neighboring OEIS sequences**

****Bibliographic record:**** The OEIS Foundation, various entries and the OEIS Wiki polyomino classification.

****Full classification:**** [PF-Polyomino-Holeyness](https://oeis.org/wiki/PF-Polyomino-Holeyness).

****Location:**** Classification table and the comments/formulas of indexed entries.

| OEIS entry | Object |
| --- | --- |
| [A000105](https://oeis.org/A000105) | All free polyominoes |
| [A000104](https://oeis.org/A000104) | Free holeless polyominoes |
| [A001419](https://oeis.org/A001419) | Free polyominoes with at least one hole |
| [A001168](https://oeis.org/A001168) | All fixed polyominoes |
| [A006724](https://oeis.org/A006724) | Fixed holeless polyominoes |
| [A389193](https://oeis.org/A389193) | Fixed polyominoes with holes |
| [A000988](https://oeis.org/A000988) | All one-sided polyominoes |
| [A057418](https://oeis.org/A057418) | Free polyominoes with exactly one hole |
| [A057419](https://oeis.org/A057419) | Fixed polyominoes with exactly one hole |
| [A359520](https://oeis.org/A359520) | Free holey polyominoes with simply connected interiors |

****Quotation:**** A389193 is classified as

> Number of fixed polyominoes of area n with holes.

Its defining relationship is

$$
A389193(n)=A001168(n)-A006724(n).
$$

Consequently, a fixed-polyomino version of the target conjecture is

$$
\lim_{n\to\infty}
\frac{A389193(n)}{A001168(n)}=1.
$$

I also found an analogous OEIS correction for triangular animals: A000577 records that almost all polyiamonds have holes, attributing this to Madras's theorem in a comment dated 6 January 2024 by Johann Peters.

****Discovery:**** Rows 8–10, 16–19.

****Status:**** `read in full text` for the OEIS Wiki classification; indexed text for the inspected sequence entries.

****Relation:**** Equivalent enumerative formulations and generalizations.

****Dates:**** A389193 is dated September 2025; the analogous A000577 comment is dated January 2024. Individual creation and revision dates of all other related entries were not reconstructed. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OeisWiki+4

### **F9 — Numerical fingerprints in commutative algebra**

****Bibliographic record:****

Carla Mascia, Giancarlo Rinaldo and Francesco Romeo. “Primality of multiply connected polyominoes.” 2019 preprint.

****Identifier:**** [arXiv:1907.08438](https://arxiv.org/abs/1907.08438).

****Exact location:**** Section 2, definitions; Section 3, enumeration table.

The table contains the following counts of multiply connected polyominoes:

| Cells | Count |
| --- | --- |
| 7 | 1 |
| 8 | 6 |
| 9 | 37 |
| 10 | 195 |
| 11 | 979 |
| 12 | 4663 |
| 13 | 21474 |
| 14 | 96496 |

These agree with the corresponding A001419 values.

****Discovery:**** Rows 11 and 48.

****Status:**** `read in full text`.

****Relation:**** Related only; independent use of the same enumerative object in the study of polyomino ideals. No asymptotic prevalence theorem was identified in the inspected sections.

****First public date:**** 19 July 2019.

This is a successful number-only identification of the object in a neighboring mathematical field. It supplies evidence for the terminology **multiply connected polyominoes**, but it is not the missing proof reference. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **F10 — Earlier lattice-animal work requiring further priority investigation**

****Bibliographic record A:****

E. J. Janse van Rensburg and N. Madras. “Metropolis Monte Carlo simulation of lattice animals.” **Journal of Physics A: Mathematical and General** ****30**** (1997), 8035–8066.

Madras's 1999 paper, introduction, p. 6, specifically says:

> applications of the pattern theorem for weighted animals can be found in Sections 2.4 and 2.8

of this 1997 work.

****Discovery:**** Rows 38–41.

****Status:**** `known from a citation`; the relevant 1997 full text was not opened.

****Relation:**** Potential earlier application or proof of a pattern theorem. Its exact strength remains unverified.

****Public date:**** 1997.

****Bibliographic record B:****

N. Madras, C. E. Soteros and S. G. Whittington. “Statistics of lattice animals.” **Journal of Physics A: Mathematical and General** ****21**** (1988), 4617–4635.

Madras's 1999 paper identifies an earlier result of these authors separating the growth constants of bond trees and bond animals.

****Status:**** `known from a citation`.

****Relation:**** Related only on the evidence inspected. A bond-tree rarity theorem is not automatically a holelessness theorem for site animals.

****Public date:**** 1988.

These are the principal outstanding historical leads. In particular, the inaccessible 1997 work prevents an unconditional assertion that 1999 was the first publication containing a full applicable proof. The 1990 theorem statement and the 1999 proof themselves are verified. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **F11 — A prior public question about the same asymptotic problem**

****Bibliographic record:**** RavenclawPrefect, “What is the asymptotic behavior of large polyominoes? How many of them tile the plane?”, Mathematics Stack Exchange, 30 December 2020.

****URL:**** [Mathematics Stack Exchange question 3966361](https://math.stackexchange.com/questions/3966361/what-is-the-asymptotic-behavior-of-large-polyominoes-how-many-of-them-tile-the).

****Quotation:****

> What can be said about the rate at which the fraction of hole-y polyominoes approaches 1?

****Discovery:**** Row 54.

****Status:**** `read in full text`.

****Relation:**** Same question, including the rate of convergence; not a proof.

****Public date:**** 30 December 2020.

The inspected discussion did not supply the Madras or Roldán proof. This provides evidence that the established result was not universally known in recreational and enumerative polyomino discussions even after 2018. ![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange+1

### **F12 — Extremal polyomino literature**

****Bibliographic record A:****

Matthew Kahle and Érika Roldán. “Polyominoes with maximally many holes.” **Geombinatorics** ****29****(1) (2019), 5–20.

****Identifier:**** [arXiv:1807.10231](https://arxiv.org/abs/1807.10231).

****Location:**** Introduction and main theorems.

The principal asymptotic result concerns the maximum possible number $f(n)$ of holes in an $n$-omino:

$$
f(n)\sim\frac n2.
$$

****Discovery:**** General polyomino-hole searches and thesis citation chasing.

****Status:**** `read in full text`.

****Relation:**** Related only. A maximum over all shapes does not imply anything about the proportion of shapes attaining even one hole.

****First public date:**** 26 July 2018.

****Bibliographic record B:**** Shirakawa, recent polyomino-hole research, [arXiv:2510.22446](https://arxiv.org/abs/2510.22446), October 2025.

****Status:**** `abstract only`.

****Relation:**** Neighboring contemporary research; not verified as addressing the uniform prevalence problem.

****First public date:**** 25 October 2025.

The same distinction applies to other papers concerning the minimum number of cells required to create a given number of holes. They are not counterexamples or substitute proofs of the target conjecture. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+1

### **F13 — AI mathematical-results collection, 2026**

****Bibliographic record:**** MathArena, **ArXivMath** benchmark.

****URL:**** [matharena.ai/arxivmath](https://matharena.ai/arxivmath/).

****Exact location:**** January Q11, “Polyominoes with maximal number of deep holes.”

The problem asks for

$$
\lim_{n\to\infty}\frac{h_n}{n},
$$

where $h_n$ is the ****maximum**** number of deep holes achievable by an $n$-omino.

The benchmark gives the answer $1/3$, derived from Baralić and Uppal's recent paper, and reports model attempts at obtaining it.

****Discovery:**** Row 63.

****Status:**** `read in full text`.

****Relation:**** Related only; concerns extremal rather than typical behavior.

****Public date:**** 2026; precise first posting date not verified.

This is evidence that polyomino-hole problems appear in contemporary AI mathematical-reasoning collections. It is not evidence that an AI system first established the A001419 claim or that this claim remains an active unsolved problem. ![](https://www.google.com/s2/favicons?domain=https://matharena.ai&sz=32)matharena.ai

## **4. Mathematical comparison and verification**

This section checks explicitly that the literature establishes the claim for the ****free**** polyominoes counted by A001419, not merely a related lattice model.

### **4.1 The proper pattern**

Consider the following local configuration of lattice sites:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20320%20210%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%2280%22%20y%3D%2212%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%2212%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22186%22%20y%3D%2212%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%2280%22%20y%3D%2265%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%2265%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22none%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22186%22%20y%3D%2265%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%2280%22%20y%3D%22118%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22133%22%20y%3D%22118%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22186%22%20y%3D%22118%22%20width%3D%2253%22%20height%3D%2253%22%20fill%3D%22%237598b6%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.5%22%2F%3E%3Crect%20x%3D%22138%22%20y%3D%2270%22%20width%3D%2243%22%20height%3D%2243%22%20rx%3D%222%22%20fill%3D%22%23d97706%22%20fill-opacity%3D%220.09%22%20stroke%3D%22%23d97706%22%20stroke-dasharray%3D%224%203%22%20stroke-width%3D%221.5%22%2F%3E%3Ctext%20x%3D%22159.5%22%20y%3D%2294%22%20fill%3D%22%23d97706%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%3EHOLE%3C%2Ftext%3E%3Ctext%20x%3D%22159.5%22%20y%3D%22190%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22middle%22%3EEight%20occupied%20sites%3B%20one%20forbidden%20site%3C%2Ftext%3E%3C%2Fsvg%3E)Required occupied siteRequired empty site

In Madras's notation, take

$$
P_1=\{-1,0,1\}^2\setminus\{(0,0)\},
\qquad
P_2=\{(0,0)\}.
$$

The pattern is proper: connected site animals containing it can be extended to arbitrarily large sizes while keeping the central site empty.

Every occurrence forces a genuine bounded component of the complement. Distinct translations of the pattern have distinct central cells and therefore force distinct holes.

This choice deliberately avoids any ambiguity about holes connected diagonally to the exterior, or about simple connectivity of a polyomino's interior as opposed to that of the union of closed cells.

It also avoids confusing a ****site animal**** with a ****bond animal****. A cycle in a bond animal need not have the same meaning as a hole in a polyomino. The occupied-site ring above does.

### **4.2 Exponential rarity of holeless fixed polyominoes**

Let

$$
T_n=\#\{\text{fixed }n\text{-ominoes}\},
$$

$$
B_n=\#\{\text{fixed holeless }n\text{-ominoes}\}.
$$

A holeless polyomino cannot contain the prescribed pattern. By F4,

$$
\limsup_{n\to\infty} B_n^{1/n}
<
\lambda,
$$

where

$$
\lambda=\lim_{n\to\infty}T_n^{1/n}.
$$

The strict inequality implies that there exists $q$, with $0<q<1$, such that

$$
\frac{B_n}{T_n}=O(q^n).
$$

Thus the proportion with holes is

$$
\boxed{1-O(q^n).}
$$

This proves substantially more than convergence to one.

### **4.3 Passage from fixed to one-sided and free polyominoes**

Rotations act on fixed polyominoes in orbits of size at most four. Rotations and reflections together act in orbits of size at most eight.

Let $T'_n,B'_n$ be the total and holeless counts in either quotient class, and let $d=4$ or $8$, respectively. Then

$$
\frac{T_n}{d}\leq T'_n\leq T_n,
\qquad
B'_n\leq B_n.
$$

Consequently,

$$
0\leq\frac{B'_n}{T'_n}
\leq d\frac{B_n}{T_n}
=O(q^n).
$$

For free polyominoes this gives

$$
\boxed{
\frac{A001419(n)}{A000105(n)}
\longrightarrow1.
}
$$

There is no need to assume that almost all polyominoes have trivial symmetry groups.

| Equivalence convention | Claim established? | Method |
| --- | --- | --- |
| Fixed | Yes, exponentially | Direct application of Madras; explicit proof by Roldán |
| One-sided | Yes, exponentially | Quotient by rotations |
| Free | Yes, exponentially | Quotient by rotations and reflections |

The same argument transfers the stronger linear-number-of-holes result to all three classes.

The proof above is my verification of applicability of the established theorem. It is not being presented as an independently novel result.

## **5. Answers to Q1–Q5**

### **Q1. Is the statement, or a stronger one, already established?**

High confidence

****Yes.**** A stronger theorem is established.

The earliest historical attribution found is to Neal Madras in 1988, through a personal communication recorded in the literature. The earliest published applicable theorem statement located is Whittington and Soteros, 1990, equation (4.2).

The earliest full applicable proof I inspected is Madras, 1999, Theorem 2.1. Roldán Roa, 2018, explicitly states and proves the polyomino-hole result in Corollary 3 and gives the stronger linear-hole probability result in Corollary 4.

| Date | Milestone |
| --- | --- |
| 1988 | Madras's theorem, documented retrospectively as a personal communication |
| 1990 | Published statement applying to site animals |
| 1997 | Earlier applications cited by Madras; full text not verified |
| September 1998 | Public Fields Institute seminar |
| February 1999 | Public arXiv version of the general proof |
| May 2018 | Explicit polyomino theorem and proof in Roldán's thesis |
| January 2026 | Explicit acknowledgment in Baralić and Uppal |

****Findings:**** F3–F7, F10.

Confidence in mathematical validity is high. Confidence in absolute historical priority of the first full published proof is medium, because the 1997 work and certain other early sources remain uninspected.

### **Q2. Is the statement already in the OEIS?**

High confidence for indexed entries

****Yes, in A000105.**** The resolution is explicitly recorded in Johann Peters's comment dated 6 January 2024, and the Madras paper is linked.

The indexed A001419 entry still retains the conjectural wording from 2022. I found no corresponding Madras or Roldán reference there.

The complementary sequence A000104 and the fixed analogue A389193 also encode the same asymptotic question.

No alternative offset changes the mathematical content. The zero terms before the first holey polyomino merely reflect the minimum size of such an object.

****Pending drafts:**** Unknown. The direct history and draft inspection could not be completed.

****Findings:**** F1, F2, F8, F9.

### **Q3. Is the claim contradicted anywhere?**

High confidence

****No contradiction was found.****

Moreover, the general theorem supplies a rigorous argument against any proposed alternative limit smaller than one, provided the object and sampling convention agree with the claim sheet.

Several potentially confusing differences were identified:

- Counting exactly one hole instead of at least one hole.
- Counting fixed rather than free polyominoes.
- Counting maximum possible holes rather than typical holes.
- Distinguishing ordinary holes from deep holes.
- Distinguishing holes in a closed-cell union from simple connectivity of its interior.

None constitutes a mathematical contradiction.

The finite sequence counts found in the commutative-algebra literature agree with the corresponding A001419 values.

****Findings:**** F3–F6, F8–F9, F12–F13.

### **Q4. Is the object known under another name or in another field?**

High confidence

****Yes.**** This is the decisive reason the older literature can be missed.

In statistical mechanics and probability, fixed polyominoes are square-lattice ****site animals****, and the relevant mathematical result is a pattern theorem for lattice clusters.

In stochastic topology, the property is formulated as positivity, or linear growth, of the first Betti number:

$$
\beta_1>0,
\qquad
\mathbb P(\beta_1>\epsilon n)\longrightarrow1.
$$

In commutative algebra, the same class appears under the name **multiply connected polyominoes**, including exactly matching numerical counts.

Repeating Q1–Q3 using these vocabularies gives an established theorem, an equivalent OEIS statement and no identified contradiction.

****Findings:**** F3–F6, F9.

### **Q5. Is someone working on it now?**

Medium confidence

There is contemporary research on polyomino holes, but I found ****no evidence that the basic asymptotic prevalence conjecture is currently treated as an unresolved problem****.

The most relevant recent publication found is Baralić and Uppal's January 2026 preprint. It explicitly treats the exponential prevalence of holey polyominoes as known, citing the 2018 thesis.

Current neighboring problems include extremal numbers of holes, deep holes and quantitative properties of polyomino topology. MathArena has also included a related extremal problem in its 2026 AI benchmark.

The searches do not establish that no unpublished or ongoing work exists. Conference programs, repositories and the full forward-citation network were not exhaustively audited.

****Findings:**** F6, F12, F13.

## **6. Verdict**

Classification

# **known-present**

The mathematical claim is established in the literature and its resolution already appears in OEIS A000105. The indexed version of A001419 nevertheless retains the conjectural wording and lacks the directly relevant proof reference.

The result follows from a lattice-animal pattern theorem published as a statement in 1990, with a full proof inspected in Madras's 1999 paper. Roldán Roa's 2018 doctoral thesis provides an explicit, stronger formulation about polyomino holes. The lab should therefore submit a bibliographic correction to A001419 rather than claim a new theorem or create a new sequence on the basis of this result.

### **Recommended OEIS submission**

The most useful reference line is:

É. B. Roldán Roa, **Topological, geometric and combinatorial properties of random polyominoes**, Ph.D. thesis, CIMAT, 2018, Section 3.2, Theorem 4 and Corollaries 3–4, pp. 35–40.

[Full thesis](https://www.cimat.mx/~pabreu/TesisErikaRoldan.pdf)

For mathematical attribution, I recommend also including the primary theorem reference:

N. Madras, **A pattern theorem for lattice clusters**, Annals of Combinatorics, 3 (1999), 357–384, Theorem 2.1; arXiv:math/9902161.

[Original theorem](https://arxiv.org/abs/math/9902161)

If a COMMENTS amendment accompanies the reference, the following wording would be mathematically precise:

Writing

The conjecture follows from Madras's pattern theorem (1999); see also Roldán Roa (2018), Corollaries 3 and 4, p. 40. In fact, the proportion of holeless polyominoes tends to 0 exponentially. The result for fixed polyominoes extends to free polyominoes since each free polyomino corresponds to at most 8 fixed polyominoes. See also the comment by Johann Peters in A000105 dated Jan 06 2024.

For a submission restricted to exactly one reference, I would choose ****Roldán Roa (2018), Corollary 3, p. 40****, because it states the requested conclusion explicitly. For attribution of the underlying mathematical discovery, Madras is essential.

## **7. Not covered**

The following limitations prevent this report from being described as a completed exhaustive execution of every requirement in the lab's `LITERATURE-SEARCH.md`.

| Outstanding item | Limitation |
| --- | --- |
| OEIS live entries | Direct requests repeatedly returned HTTP 403. Indexed text was used instead. |
| OEIS revision history | Full revision history and exact edit-publication timestamps were not verified. |
| Pending OEIS drafts | Not accessible; no conclusion about their contents. |
| OEIS cross-references | Principal relevant entries inspected, but not every individual cross-referenced entry. |
| Full sequence fingerprint | Leading terms, shifted nonzero terms, an interior run and differences searched; an exhaustive whole-sequence native OEIS search was not completed. |
| zbMATH Open | Queried, but the full native record was inaccessible. |
| Google Scholar | Direct search unavailable. General full-text indexing substituted. |
| OpenAlex and Semantic Scholar | Queried, but exhaustive native forward-citation exports were not obtained. |
| Citation-chasing saturation | Several productive backward and forward paths followed, but not all citing works screened to a proven stopping point. |
| Janse van Rensburg and Madras, 1997 | Relevant sections 2.4 and 2.8 remain uninspected. |
| Madras et al., 1988 | Full text not inspected. |
| Older enumeration literature | Not every book, proceedings chapter and historical enumeration reference was accessible in full text. |
| Recent arXiv coverage | Targeted recent searches completed; no exhaustive category-wide MSC/arXiv screening. |
| April 2018 presentation | Indexed video description found; recording not successfully retrieved. |
| Specialist databases and archives | Targeted queries conducted, not complete archive-by-archive screening. |
| Languages | English and limited French, German, Russian and Spanish searches. Other languages were not searched systematically. |
| Search record counts | Exact returned and screened totals were not consistently available or recorded. |

These limitations matter primarily for ****absolute historical priority, pending OEIS changes and the completeness of contemporary-research coverage****. They do not undermine the positive identification of the theorem.

****Final conclusion:**** The mathematical question is resolved with high confidence. The remaining work is bibliographic maintenance and, optionally, further investigation of the publication history between 1988 and 1999. The lab has a verified direct reference in Roldán Roa's 2018 thesis, an established general proof in Madras's 1999 paper, and independent confirmation that the corresponding OEIS conjecture was already marked as resolved in A000105 in January 2024.

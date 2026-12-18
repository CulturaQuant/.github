<p align="center">
  <img src="assets/icon.png" alt="CulturaQuant" width="150">
</p>

<h1 align="center">CulturaQuant</h1>

<p align="center">
  <b>Quantization and Brazilian cultural knowledge in small language models.</b><br>
  Built at <a href="https://ai-horizon-labs.github.io/">AI Horizon Labs</a>.
</p>

Quantization compresses small language models but erodes the long tail of rare knowledge. For a Brazilian deployment that tail includes regional cultural facts, so a practitioner choosing a bit width needs to know whether a loss follows from a fact being Brazilian or merely from its being rare.

CulturaQuant is a multiple-choice probe drawn from Wikidata that asks which region a Brazilian cultural figure or event comes from. Each item is paired with an equally rare cultural fact from another country, so the comparison isolates Brazilian origin rather than rarity.

## What the probe measured

| | |
|---|---|
| Brazilian items against their rarity-matched controls at 8-bit | +0.2 percentage points [-0.4, 0.7], every per-model interval crossing zero |
| Largest pooled gap the design can still exclude | about 1.8 percentage points |
| At 4-bit | a penalty only in the Qwen2.5 family, 3.1 to 3.5 points |
| Pooled differential at 4-bit | +0.7 percentage points [-0.1, 1.6] |
| Full-precision accuracy from the rarest to the most popular band | 21.4% to 52.1%, with a five-way chance floor of 20% |

The paper appeared at ENIAC 2026, in the main track.

## The paper page

The project page has the findings as animated figures, the abstract, the links and the citation.

<p align="center">
  <a href="https://culturaquant.github.io/">
    <img src="assets/page.png" alt="Project page of CulturaQuant" width="720">
  </a>
</p>

## Repositories

<table>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CristhianKapelinski/culturaquant-artifact"><img src="assets/icon.png" alt="culturaquant-artifact" width="120"></a>
</td>
<td valign="middle">
<a href="https://github.com/CristhianKapelinski/culturaquant-artifact"><b>culturaquant-artifact</b></a><br>
The artifact of the paper, with the probe, the code and the data behind its numbers. It stays at its original address because the published paper cites it.
</td>
</tr>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CulturaQuant/culturaquant.github.io"><img src="assets/page.png" alt="culturaquant.github.io" width="280"></a>
</td>
<td valign="middle">
<a href="https://github.com/CulturaQuant/culturaquant.github.io"><b>culturaquant.github.io</b></a><br>
The source of the project page, in English, Portuguese and Spanish.
</td>
</tr>
</table>

## People

We work at [AI Horizon Labs](https://ai-horizon-labs.github.io/), a research group on
artificial intelligence and software engineering at the Universidade Federal do Pampa
(UNIPAMPA), on the Alegrete campus in Rio Grande do Sul, Brazil.

<table>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/CristhianKapelinski"><img src="https://github.com/CristhianKapelinski.png?size=200" width="120" alt="Cristhian Kapelinski"></a>
</td>
<td valign="top">
<b>CRISTHIAN KAPELINSKI</b> works on security, privacy, and machine learning at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA). He has held research fellowships with the Brazilian National Research and Education Network (RNP), where he led the AnonShield and AnonLFI pseudonymization frameworks, with the Instituto Tecnológico de Aeronáutica (ITA), and with the LARC laboratory of the University of São Paulo (USP). His interests include privacy and memorization in language models, their use in security operations and the attacks against them, and large-scale measurement of software ecosystems.
<br><br>
<a href="https://orcid.org/0009-0005-5750-022X">ORCID</a> ·
<a href="http://lattes.cnpq.br/0100277568164430">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=lV1lq-0AAAAJ">Scholar</a> ·
<a href="https://github.com/CristhianKapelinski">GitHub</a> ·
<a href="https://www.linkedin.com/in/cristhiankapelinski">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">&nbsp;</td>
<td valign="top">
<b>DIONATAN SCHMIDT</b>, AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA).
<br><br>
<a href="https://orcid.org/0009-0006-1453-6860">ORCID</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">&nbsp;</td>
<td valign="top">
<b>ALINE LUNKES</b>, AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA).
<br><br>
<a href="https://orcid.org/0000-0002-1846-4853">ORCID</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/diegokreutz"><img src="https://github.com/diegokreutz.png?size=200" width="120" alt="Diego Kreutz"></a>
</td>
<td valign="top">
<b>DIEGO KREUTZ</b> is a professor and researcher at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), where he has taught since 2008 and coordinates the group. He received the B.S. degree in computer science and the M.Sc. degrees in production engineering and in informatics from the Universidade Federal de Santa Maria (UFSM), and the Ph.D. degree in computing, and has carried out research at the University of Lisbon, the University of Luxembourg and Monash University. His interests include cybersecurity and adversarial AI, language models, AutoML, distributed systems and networks, and software artifact engineering.
<br><br>
<a href="https://orcid.org/0000-0003-0830-0238">ORCID</a> ·
<a href="http://lattes.cnpq.br/2781747995973774">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=JcL8biEAAAAJ">Scholar</a> ·
<a href="https://github.com/diegokreutz">GitHub</a> ·
<a href="https://www.linkedin.com/in/diegokreutz/">LinkedIn</a>
</td>
</tr>
</table>

Lattes is the Brazilian national registry of researcher CVs, maintained by CNPq, the federal
research council.

## Citing

```bibtex
@inproceedings{kapelinski2026culturaquant,
  author    = {Cristhian Kapelinski and Dionatan Schmidt and Aline Lunkes and Diego Kreutz},
  title     = {CulturaQuant: Quantization and Brazilian Cultural Knowledge in Small Language Models},
  booktitle = {Anais do XXIII Encontro Nacional de Intelig{\^e}ncia Artificial e Computacional},
  year      = {2026},
  pages     = {1816--1827},
  publisher = {SBC},
  address   = {Porto Alegre, RS, Brasil},
  doi       = {10.5753/eniac.2026.31375},
  url       = {https://sol.sbc.org.br/index.php/eniac/article/view/46927}
}
```

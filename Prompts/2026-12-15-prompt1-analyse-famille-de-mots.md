# Corpus Prométhée — Prompts et résultats

Corpus : *Corpus final.pdf*, 20 textes (traductions françaises + originaux grecs et latins) sur Prométhée et les origines de la civilisation. 332 blocs de texte, 12 705 tokens français analysés.

> Note : le début de la conversation ayant été tronqué, le prompt 1 est restitué sous forme reformulée et son résultat l'est à partir des données conservées (le détail des familles à 7 textes et moins figure intégralement dans le résultat du prompt 2).

---

## Prompt 1

> « Identifie les familles de mots françaises dans le corpus, et classe-les en ordre décroissant d'importance (nombre de textes dans lesquels elles apparaissent). »

## Résultat 1 — Familles de mots françaises, classées par nombre de textes

| Rang | Famille | Nombre de textes sur 20 |
|---|---|---|
| 1 | VIVRE | 17 |
| 2 | BIEN | 16 |
| 3 | NOURRIR | 13 |
| 4 | NAÎTRE-NATURE | 12 |
| 5 | GENRE | 11 |
| 6 | FORCE | 10 |
| 7-15 | MAL, FEU, JUSTE, MORT, ANIMAL, HABITER, LOI, UTILE, NOMBRE | 9 |
| 16-24 | CITÉ, ART, NOM, GUERRE, ABRI, PAROLE, VILLE, MER, BESOIN | 8 |
| 25-29 | RAISON, COMMENCER, ORIGINE, ESPÈCE, IGNORER | 7 |

Familles moins fréquentes (6 textes et moins) : PEUPLE, DEMEURER, SEMBLER, INVENTER, SOLEIL, TRAVAIL, LUMIÈRE, VOIX, DÉSIR, TROMPER, ÂME, ASSEMBLER, COMMUN, SAGESSE, ALIMENT, VÊTEMENT, CULTIVER, ROI, CORPS, BÊTE, CONNAÎTRE, PEINE, ESPRIT, PUISSANT, RICHESSE, NÉCESSAIRE, FROID, JUGER, POLITIQUE, FER, LANGAGE, MAISON, VIOLENCE, COUVRIR, FLAMME, ARGENT, CHASSE, SIGNE, CACHER, CIEL, HONNEUR, PAUVRETÉ, DIVIN, VOLER, CRAINDRE, GROTTE, SOMMEIL, AUTEL, EXPÉRIENCE, LABOUR, MÉMOIRE, PAIX, MÉTIER, PERFIDE, BRONZE, FOUDRE, MÉTAL, MENTIR, PEUR, PIÈGE, FOURBE, SAVOIR, VENT, ÉCLAT, NUAGE, PLUIE, DÉMESURE, VICTIME, SEMENCE, CHAMP, TYRANNIE, INDUSTRIE, RUSE, CONSEIL, DÉCOUVRIR, DUPER, FAUX, FRAUDE, SURPRENDRE, TECHNIQUE, OUTIL, SCIENCE.

Soit **111 familles** au total.

---

## Prompt 2

> « Pour chaque famille de mot, donne-moi son équivalent latin ou grec et ses occurrences dans le corpus (c'est-à-dire dans les textes grecs/latins originaux). »

## Résultat 2 — Équivalents grecs et latins et occurrences dans les originaux

**Rappel** : le corpus contient les originaux pour **14 textes grecs** (Anaximandre, Anaxagore, Archélaos, Aristote, Démocrite, Denys d'Halicarnasse, Eschyle, Platon *Lois*, Polybe, Protagoras, Sophocle, Théogonie, Thucydide, *Travaux*) et **5 textes latins** (Cicéron, Lucrèce, Pline, Sénèque, Vitruve). **Ovide n'a pas d'original** dans le PDF : ses familles ne peuvent donc avoir d'équivalent latin attesté. Les occurrences sont données sous la forme *n occurrences / m textes sources*.

### Familles majeures (10 à 17 textes français)

| Famille | Équivalent grec | Équivalent latin |
|---|---|---|
| **VIVRE** | βίος, ζῆν, ζάω : 23 occ. / 10 textes | vita, vivere (+ victus, vivarium) : 7 occ. / 4 textes |
| **BIEN** | ἀγαθός, ἐσθλός : 12 occ. / 4 textes | bene, beneficentia : 3 occ. / 1 texte |
| **NOURRIR** | τροφή, τρέφειν, σῖτος : 18 occ. / 9 textes | vesci, saginare, cibus : 3 occ. / 2 textes |
| **NAÎTRE-NATURE** | φύσις, φύεσθαι : 19 occ. / 4 textes | natura, nasci : 4 occ. / 2 textes |
| **GENRE** | γένος, γίγνεσθαι : 58 occ. / 11 textes (dont γενος 17× chez Polybe) | genus : 3 occ. / 3 textes |
| **FORCE** | δύναμις, κράτος, ἰσχύς, βίη : 23 occ. / 7 textes | vis, vir, fortitudo : 7 occ. / 3 textes |

### Familles à 9 textes

| Famille | Grec | Latin |
|---|---|---|
| **MAL** | κακόν : 23 occ. / 6 textes | male : 1 occ. |
| **FEU** | πῦρ : 9 occ. / 3 textes | ignis, exustio : 4 occ. / 2 textes |
| **JUSTE** | δίκη, δίκαιος, ἀδικία : 19 occ. / 5 textes | ius, iura : 5 occ. / 3 textes |
| **MORT** | θνητός, θάνατος : 13 occ. / 4 textes | mortalis : 2 occ. / 1 texte |
| **ANIMAL** | ζῷον : 8 occ. / 4 textes | animalia : 1 occ. |
| **HABITER** | οἰκεῖν, κατοικεῖν, ναιετάειν, οἴκησις : 16 occ. / 7 textes | casae, aedificatio : 2 occ. / 1 texte |
| **LOI** | νόμος, θέμις : 7 occ. / 5 textes | lex : 6 occ. / 3 textes |
| **UTILE** | χρήσιμος : 4 occ. / 3 textes | utilis, usus : 5 occ. / 3 textes |
| **NOMBRE** | ἀριθμός : 1 occ. | numerus : 1 occ. |

### Familles à 8 et 7 textes

| Famille | Grec | Latin |
|---|---|---|
| **CITÉ** | πόλις : 26 occ. / 6 textes | urbs : 2 occ. |
| **ART** | τέχνη, ἔργον : 26 occ. / 10 textes | ars : 2 occ. |
| **NOM** | ὄνομα, ὀνομασία : 9 occ. / 4 textes | vocabulum : 1 occ. |
| **GUERRE** | πόλεμος : 15 occ. / 7 textes | — (bellum absent) |
| **ABRI** | καταφυγεῖν : 1 occ. | tutela, abditus : 2 occ. / 2 textes |
| **PAROLE** | φωνή, ἔπος, μῦθος : 9 occ. / 7 textes | sermo, oratio, fari, voces : 5 occ. / 2 textes |
| **VILLE** | ἄστυ absent | urbs : 2 occ. (mêmes occurrences que CITÉ) |
| **MER** | θάλασσα : 7 occ. / 5 textes | pelagus : 1 occ. |
| **BESOIN** | χρεία : 3 occ. / 3 textes | usus, opus, necessaria : 3 occ. / 2 textes |
| **RAISON** | λόγος, γνώμη, ἔννοια : 20 occ. / 9 textes | ratio : 4 occ. / 1 texte |
| **COMMENCER** | ἀρχή : 24 occ. / 7 textes | coepisse, initium : 6 occ. / 2 textes |
| **ORIGINE** | γένεσις, ἀρχή : 21 occ. / 6 textes | — |
| **ESPÈCE** | φῦλον, εἶδος : 4 occ. / 3 textes | — |
| **IGNORER** | ἀγνοεῖν : 2 occ. / 2 textes | inscientia : 1 occ. |

### Familles plus rares (6 textes et moins), classées par occurrences dans les originaux

| Famille | Grec | Latin |
|---|---|---|
| TRAVAIL, MÉTIER, TECHNIQUE | ἔργον (12/6, partagé avec ART), τέχνη (14/6) | opus (2), labor (1) |
| ALIMENT | τροφή, σῖτος : 14/6 | cibus : 1 |
| PUISSANT | δύναμις, κράτος, ἰσχύς : 22/7 (partagé avec FORCE) | posse : 5/3 |
| COMMUN | κοινός, κοινωνία : 12/4 | — |
| SAGESSE | σοφία : 6/4 | sapientia : 7/3 |
| ESPRIT | νοῦς, θυμός, φρήν : 10/3 | animus : 3/1 |
| ÂME | ψυχή : 3/2 | animus : 3/1 |
| SEMBLER | ἴκελος, ὅμοιος, εἰκός : 10/4 | similis : 1 |
| ROI | βασιλεία, ἄναξ : 12/4 | rex, regnum : 6/2 |
| MÉTAL (FER, BRONZE, ARGENT) | χρυσός, χαλκός, σίδηρος : 13/3 ; σίδηρος seul 3/2 ; χαλκός 5/2 ; ἀργυροῦς 2/1 | — |
| HABITATION (MAISON) | δώματα, οἰκία : 8/2 | tectum, casa, aedificatio : 10/3 |
| LANGAGE | φωνή, διάλεκτος : 8/5 (partagé avec PAROLE) | — |
| POLITIQUE | πολιτικός : 8/2 | — |
| BÊTE | θηρίον, κνώδαλον : 8/6 | bestia, fera : 3/2 |
| VÊTEMENT | ἐσθής, δέρμα : 7/4 | — |
| CULTIVER | καρπός : 7/5 | colere : 3/2 |
| CONNAÎTRE / SAVOIR | εἰδέναι, ἐπίστασθαι : 6/5 | cognoscere : 1 |
| LUMIÈRE | φῶς, αὐγή, λαμπρός : 6/3 | — |
| NÉCESSAIRE | ἀνάγκη : 6/5 | necessarius : 1 |
| INVENTER | εὑρίσκειν : 3/2 | invenire, excogitare : 4/3 |
| CONSEIL | βουλή : 4/2 | concilium : 1 |
| MÉMOIRE | μνήμη : 4/4 | — |
| PAUVRETÉ | πενία : 4/2 | — |
| DÉSIR | ἐπιθυμία, πόθος, ἵμερος : 4/4 | cupiditas : 2/2 |
| ASSEMBLER | συναθροίζεσθαι : 4/3 | congregare, coetus : 5/2 |
| CRAINDRE / PEUR | φόβος : 3/3 | metus : 2/1 |
| DÉMESURE | ὕβρις : 3/2 | superbus : 1 |
| PEINE | πόνος, ἄλγος : 3/1 | poena : 1 |
| GROTTE | σπήλαιον, ἄντρον : 2/2 | spelunca, cavus : 3/2 |
| CORPS | σωματικός : 2/1 | corpus : 7/4 |
| HONNEUR | τιμή : 2/1 | honor : 2/1 |
| MENTIR / FAUX | ψευδής : 2/2 | — |
| PIÈGE / RUSE | δόλος : 2/2 (+ μητιάομαι 1) | — |
| SIGN(E) | σημεῖον : 2/1 | significare : 1 |
| AUTEL | βωμός : 2/2 | — |
| EXPÉRIENCE | πεῖρα : 2/2 | experiri : 1 |
| SOLEIL, ÉCLAT | ἠέλιος : 2/2 ; αὐγή : 2/1 | — |
| RICHESSE | πλοῦτος : 2/2 | opulentus : 1 |
| SEMENCE | σπέρματα : 1 | semen : 1 |
| CHAMP | ἄρουρα : 1 | ager : 3/3 |
| SOMMEIL | ὕπνος : 1 | quies : 2/2 |
| TYRANNIE | τυραννίς : 1 | tyrannis : 1 |
| FROID | ψυχρός, κρύερος : 2/2 | — |
| VIOLENCE | βίη : 1 | — |
| VOLER / FRAUDE | κλέπτειν : 1 | — |
| TROMPER | ἐξαπατᾶν : 1 | — |
| SURPRENDRE | λανθάνειν : 1 | — |
| DÉCOUVRIR | εὑρεθῆναι : 1 | — |
| DÉMEURER | μένειν : 1 | — |
| CIEL | οὐρανός : 1 | — |
| CHASSE | θηρεύειν : 1 | — |
| COUVRIR | κάλυπτρα : 1 | — |
| NUAGE | νεφεληγερέτα : 1 | — |
| DIVIN | θεῖον : 1 | divinus : 1 |
| INDUSTRIE | μηχανή : 1 | — |
| FOUDRE | — | fulmen : 2 |
| FLAMME | — | flamma : 1 |
| VENT, OUTIL, CACHER | — | ventus, instruere, clausus : 1 chacun |

### Familles sans équivalent dans les originaux conservés

**PAIX, PLUIE, LABOUR, VICTIME, PERFIDE, FOURBE, DUPER** : ni le grec ni le latin des textes présents dans le corpus n'en contiennent de forme (le français « perfide/fourbe » rend d'ailleurs des tournures déjà comptées dans δόλος/ἐξαπατᾶν).

### Particularités à retenir

- **Chevauchements volontaires** entre familles françaises et une même racine source : ἔργον (ART/TRAVAIL/MÉTIER), τέχνη (ART/MÉTIER/TECHNIQUE), φύσις et γένος (NAÎTRE-GENRE-ORIGINE), ἀρχή (COMMENCER/ORIGINE), δύναμις/κράτος/ἰσχύς (FORCE/PUISSANT), φωνή (PAROLE/VOIX/LANGAGE), ψευδ- (MENTIR/FAUX), δόλος (RUSE/PIÈGE), κλέπτειν (VOLER/FRAUDE), urbs (CITÉ/VILLE), usus (UTILE/BESOIN), opus (TRAVAIL/BESOIN/MÉTIER).
- Le monopole **grec** est net pour le vocabulaire politique et technique (πόλις, τέχνη, λόγος, νόμος, κοινωνία) ; le **latin** ne couvre que 5 textes, d'où ses totaux plus faibles.
- Les 58 occurrences de γένος sont concentrées pour l'essentiel chez **Polybe** (classification des constitutions) ; les faux positifs évidents ont été écartés (ἡλικία « âge » pour SOLEIL, εὐρυοδείης pour INVENTER, ψυχρόν « froid » pour ÂME, εἰκοστήσ « vingtième » pour SEMBLER, ἄρχοντες « magistrats » pour COMMENCER, luxuria pour LUMIÈRE).

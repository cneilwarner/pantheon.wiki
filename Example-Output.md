# Gene Pools

The pantheon-generator package comes with 6 **Gene Pools**. The pool you choose affects the tone, cohesiveness, and repetitiousness of your pantheon. Below you will find unedited output generated with each of the pools.

1. [Erotica](#erotica)
1. [Fairytales](#fairytales)
1. [Fantasy](#fantasy)
1. [Mathematics](#mathematics)
1. [Plants and Animals](#plants-and-animals)
1. [Sci-Fi](#sci-fi)

### How output was generated...

Since seed words affect the output quite a bit all of the examples below were generated
using the same seed words: "art" and "philosophy" for the egg donor and "war" and "diplomacy"
for the sperm donor. 

```python
tokens.set_tokens_lists(<poolname>)
names.set_name_lists()
egg_donor = God("art","philosophy","XX")
sperm_donor = God("war","diplomacy","XY")
pantheon = Pantheon(egg_donor,sperm_donor)
pantheon.spawn(5)
```

### WARNING

The **Gene Pool** has no affect on...
1. num individuals - that's based on chance
1. deities names - that's set by the `names` module


# Erotica

### Sources

`["the-kama-sutra.json", "the-satyricon.json", "venus-in-furs.json"]`

### Output

```
GENERATION 1

Walid - God of dolls and infamies
Ahmed - God of academics, discussions, and lords

GENERATION 2

Fatima - Demi-Goddess of conflicting and translating
Sami - God of falsehoods

GENERATION 3

Jamila - Demi-Goddess of teachings, poets, and parables
Ehsan - Semi-Divine Being of preparations, attempts, and decisions
Abbas - Demi-God of reasons, tyrants, and apprehensions

GENERATION 4

Hani - God of practices, rhetoricians, and epistles
Nuha - Demi-Goddess of teaching, interesting, and originals
Azim - God of sculptors and situations
Nura - Demi-Goddess of adjuncts and moralists
Kareem - God of agonies and burdens

GENERATION 5

Ishtar - Goddess of sufferings, difficulties, and burdens
Mustafa - Demi-God of apprehensions, situations, and interests
Jamad - Demi-God of toys, novelties, and wishes
Jamari - Demi-God of metamorphoses, treatises, and moralists
Talal - Demi-God of narratives and advantages
Yasin - God of pundits, excesses, and philosophers
```

# Fairytales

### Sources

`["dutch-fairy-tales.json", "english-fairy-tales.json", "irish-fairy-tales.json", "persian-fairy-tales.json", "roumanian-fairy-tales.json", "russian-fairy-tales.json", "viking-tales.json", "welsh-fairy-tales.json"]`

### Output

```
GENERATION 1

Firdaus - God of talents, wits, and discovering
Lupe - Goddess of troops, foundations, and professions

GENERATION 2

Riyad - God of dreams and labors
Lila - Goddess of windmills, commanding, and polders
Kalil - God of bristling and knights

GENERATION 3

Mohammad - God of offering
Sharif - Demi-God of confabulations, hypotheses, and superstitions
Salem - Demi-God of enjoyments and schoolmasters
Sami - God of conquers, kingdoms, and lords
Hosni - God of preparing, speaking, and regiments

GENERATION 4

Hossein - God of abstractions and moments
Ishtar - Goddess of glittering, soldiering, and benches
Qamar - Divine Being of mentioning and talking
Nura - Goddess of adversaries, surviving, and attacking
Eshe - Goddess of genealogies and landmarks

GENERATION 5

Aisha - Goddess of hills, men-at-arms, and chariot
Ajmal - Demi-God of battalions and reminiscences
Rashid - God of discussions and issues
Akeem - Demi-God of guards and battalions
Jaymin - God of seizing, cannibals, and rustlers
Sada - Goddess of fails, courtiers, and knights
Fatemah - Goddess of vegetables, hopes, and cakes
Mahmud - Demi-God of disasters, countries, and consequences
Salma - Goddess of reasons
Abu - Demi-God of stairs, battleships, and canoes
Tariq - God of vales, pursuers, and villages
```

# Fantasy

### Sources

`["the-crock-of-gold.json", "the-night-land.json", "the-ruby-of-kishmoor.json"]`

### Output

```
GENERATION 1

Luba - Goddess of strangers and creations

GENERATION 2

Gavriila - Goddess of ideals, customs, and coasts
Kodiak - God of combats and staves
Feliks - God of sooner and antipathies

GENERATION 3

Yevgeni - God of lectures, weeps, and bachelors
Rufina - Goddess of threats, feelings, and thoughts
Manya - Goddess of ladies and gatherings

GENERATION 4

Varya - Goddess of chariot, torpedoes, and sailors
Egor - God of drawings, thrusts, and altars
Pyotr - God of jugs, playmates, and breasts
Ilya - God of understanding, deserts, and tapestries
Katya - Goddess of reminiscences and resolves
Roza - Goddess of baritones and songs

GENERATION 5

Vanya - God of farmhouses
Svetlana - Goddess of emperors, tempers, and armies
Diana - Goddess of promises, tries, and maces
Matrona - Goddess of wares and feelings
Artyom - God of materials and failures
Nadia - Demi-Goddess of wanderings, convinced, and inroads
Ermolai - Demi-God of transgressions and headdresses
Vladimira - Goddess of trumpeters, singers, and actors
```

# Mathematics

### Sources

`["deductive-logic.json", "memorabilia-mathematica.json"]`

### Output

```
GENERATION 1

Tapiwa - Goddess of punishments, expositions, and dialectics
Ogechi - Goddess of doctors, tomes, and authorities

GENERATION 2

Folami - Divine Being of thoughts, contemporaries, and essences
Emeka - God of bring, inspiring, and naturalists
Kofi - God of nations and virtues
Kwame - God of conditions and highways

GENERATION 3

Raziya - Goddess of appreciations, painters, and artisans
Lesedi - Goddess of writings and rhymes
Kwanza - God of mountains, expositions, and understandings
Sade - Demi-Goddess of interstices and expositions
Wekesa - God of talking, composers, and inclinations

GENERATION 4

Makena - Divine Being of philosophers and philosophies
Jaheem - God of leads and determinants
Talib - God of occurrences, maladies, and urging
Adisa - God of understanding and creating
Nuru - Divine Being of citizens and decisions
Cayman - God of correspondences, creations, and attitudes
Nontle - Goddess of delights, mountains, and carriages
Akuchi - Divine Being of designs and creations
Keyon - Demi-God of aspects, governments, and causes

GENERATION 5

Kojo - God of textbooks and readers
Nyarai - Demi-Goddess of dramatics, publications, and algebras
Chidubem - Demi-God of poets, readers, and novelists
Imani - Goddess of logicians and valleys
Amare - God of outwards and interests
Kunto - Goddess of destroying and sciences
Jelani - God of initials and materials
Zula - Goddess of arrears, colleagues, and riches
Chidike - Demi-God of proceedings
```

# Plants and Animals

### Sources

`["ant-eatig-frog.json", "british-birds-in-their-haunts.json", "game-birds-and-fishes.json", "the-badger.json", "flowers-of-the-farm.json", "hardy-flowering-shrubs.json", "insectivorous-plants.json"]`

### Ouptut

```
GENERATION 1

Jelena - Goddess of propensities and trying
Tryphosa - Goddess of characters, writings, and prey

GENERATION 2

Grisha - God of doors and thinking
Olympia - Demi-Goddess of knives, comrades, and chemists
Gretchen - Goddess of merits, doubts, and reasons

GENERATION 3

Doroteia - Demi-Goddess of barrows and detractors
Saunderson - God of thinking, merits, wanting, and expressing
Luca - God of doubts and claims
Kseniya - Demi-Goddess of data, shapes, and filaments
Andrina - Goddess of guns, firearms, and even
Anastacio - Demi-God of thoughts, doubts, and ravages

GENERATION 4

Azalea - Goddess of writing and mourning
Timothea - Demi-Goddess of seeking, demons, and prevailing
Stacy - Divine Being of attentions and cornices
Andreia - Goddess of pincers and nails
Argos - God of preventing and humour
Leonidas - Demi-God of enemies, fights, and combats
Petteri - Demi-God of terrifying and surprising
Elida - Goddess of mm and slugs

GENERATION 5

Barbora - Demi-Goddess of tactics
Felipinho - Demi-God of bags and furnishings
Claes - God of increasing, traps, and attacks
Gavriil - Demi-God of charming, ending, and intervenes
Bishop - Demi-God of passengers and lists
Calanthe - Demi-Goddess of alkaloids and atoms
Kathleen - Goddess of newspapers, figures, and barns
Thekla - Goddess of reasons and discovering
Desdemona - Goddess of consequences, situations, and efforts
```

# Sci-Fi

### Sources

`["astounding-stories-april-1930.json", "astounding-stories-feb-1930.json", "astounding-stories-march-1930.json"]`

### Output

```
GENERATION 1

Beatrix - Goddess of fellows, geniuses, and supermen

GENERATION 2

Romeo - Demi-God of aircraft, files, and troops
Quest - God of disputing and commanding
Juno - Demi-Goddess of dangers and supermen

GENERATION 3

Didier - God of particles, illustrations, and potentialities
Kornel - God of groups and planning
Adrianna - Goddess of ironies, follies, and scourges

GENERATION 4

Verochka - Goddess of dots and flowers
Fausto - God of theories and volunteers
Maricela - Demi-Goddess of observations and descriptions
Ottavio - Demi-God of interests, policies, and follies
Klava - Goddess of fugitives, sufferings, and complications

GENERATION 5

Izabela - Goddess of crimes, follies, and throes
Tori - Demi-Goddess of police, investigations, and convictions
August - God of criminals, armadas, and killings
Onora - Demi-Goddess of moments, casings, and arrows
Elba - an ordinary woman
Patience - Goddess of lusts and follies
```
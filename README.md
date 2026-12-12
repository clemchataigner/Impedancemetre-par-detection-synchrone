# Impédancemètre par détection synchrone

> PTUT – TI – BUT2 Mesures Physiques, IUT de Bordeaux
> Encadrant : M. Pham

Réalisation d'un **impédancemètre** fondé sur le principe de la **détection synchrone** : une tension de référence excite le capteur, la réponse est multipliée par la référence (et par la référence déphasée de −90°), puis filtrée, ce qui donne directement la **partie réelle** et la **partie imaginaire** de l'impédance mesurée. Le montage a été étudié en théorie, simulé, puis câblé sur plaquette.

> [!NOTE]
> Ce projet est publié tel qu'il a été soumis à l'évaluation. Il peut donc comporter des erreurs ou des approximations, qui n'ont pas été corrigées depuis (note obtenue : 14.83/20).

📝 **[Compte rendu complet (PDF)](doc/compte-rendu.pdf)**

![Montage sur plaquette](image/montage-plaquette.png)

## Sommaire

1. [Objectif](#objectif)
2. [Équipe](#équipe)
3. [Principe de la détection synchrone](#principe-de-la-détection-synchrone)
4. [La chaîne de mesure](#la-chaîne-de-mesure)
5. [Résultats](#résultats)
6. [Problèmes rencontrés et analyse](#problèmes-rencontrés-et-analyse)
7. [Pistes d'amélioration](#pistes-damélioration)
8. [Compétences mobilisées](#compétences-mobilisées)
9. [Organisation du dépôt](#organisation-du-dépôt)

## Objectif

Utiliser la détection synchrone pour réaliser un impédancemètre capable de mesurer séparément la partie réelle et la partie imaginaire d'une impédance. Le montage a été validé sur une résistance, puis sur un condensateur pour vérifier la voie « partie imaginaire ».

## Équipe

Clément Chataigner · [LinkedIn](https://www.linkedin.com/in/clement-chataigner/)  
Cyprien Deveze · [LinkedIn](https://www.linkedin.com/in/cyprien-deveze/)  

Encadrant : M. Pham

## Principe de la détection synchrone

Une mesure en tension continue est perturbée par le bruit aux basses fréquences. La détection synchrone contourne ce problème : on excite le capteur avec un signal sinusoïdal de fréquence connue, puis on **multiplie** la réponse par un signal de référence de même fréquence. Le produit contient une composante continue, proportionnelle à l'information utile, et une composante à deux fois la fréquence de travail. Un **filtre passe-bas** élimine cette dernière et le bruit hors bande, et il ne reste que la composante continue.

Pour une impédance, on utilise deux voies :

- référence en phase avec le signal → **partie réelle** de Z ;
- référence déphasée de −90° → **partie imaginaire** de Z.

## La chaîne de mesure

```mermaid
flowchart LR
    G["Référence<br/>Vref"] --> C["Capteur<br/>(montage inverseur)"]
    C -- "Vs" --> M1["Multiplieur<br/>AD633 n°1"]
    G -- "Vref" --> M1
    G --> D["Déphaseur<br/>(−90°)"]
    D -- "Vdéph" --> M2["Multiplieur<br/>AD633 n°2"]
    C -- "Vs" --> M2
    M1 --> F1["Filtre<br/>passe-bas RC"] --> Re["Partie réelle de Z"]
    M2 --> F2["Filtre<br/>passe-bas RC"] --> Im["Partie imaginaire de Z"]
```

Code couleur des fils utilisé sur la plaquette :

| Couleur | Signal |
|---|---|
| Vert | Vref |
| Jaune | Vs |
| Blanc | Vdéph |
| Orange | Sorties des multiplieurs et des filtres |
| Rouge | +15 V |
| Bleu | −15 V |

### 1. Capteur

Montage à amplificateur opérationnel contre-réactionné (inverseur). L'impédance à caractériser joue le rôle de la résistance de contre-réaction.

$$\frac{V_s}{V_e} = -\frac{R_2}{R_1}$$

- Dimensionnement initial : R<sub>1</sub> = 500 Ω et R<sub>2</sub> = 10 kΩ, soit un gain de 20.
- En simulation, ce gain donne un signal **triangulaire** : la vitesse de variation de la sortie dépasse le *slew rate* de l'amplificateur.
- Le gain est donc réduit sous la limite d'environ 8. Avec le matériel disponible : R<sub>1</sub> = 470 Ω et R<sub>2</sub> = 2,2 kΩ, soit un gain de 4,7.
- Les mesures sur plaquette sont conformes à la simulation.

### 2. Déphaseur

Un montage à amplificateur opérationnel produit un déphasage sans modifier l'amplitude. Sa fonction de transfert est :

$$H(j\omega) = \frac{1 - jRC\omega}{1 + jRC\omega}$$

Le déphasage vaut −90° lorsque RC·ω = 1, soit à la fréquence f = 1 / (2πRC) = **15,9 kHz** (R = 100 kΩ, C = 100 pF). Cette valeur fixe la fréquence de travail du montage. À l'oscilloscope, le déphasage mesuré est d'environ 94°.

### 3. Multiplieur

Circuit intégré **AD633**, dont la fonction de transfert est :

$$W = \frac{(X_1 - X_2)(Y_1 - Y_2)}{10} + Z$$

Avec X<sub>2</sub>, Y<sub>1</sub> et Z reliés à la masse : W = −X<sub>1</sub>·Y<sub>2</sub> / 10. Pour deux sinusoïdes de 1 V crête à 15,8 kHz, la sortie varie entre 0 et 100 mV en valeur absolue, conformément à la théorie.

### 4. Filtre passe-bas

Filtre RC passif : aucun étage ne suit le filtre, donc il n'y a pas de problème d'adaptation d'impédance.

$$f_c = \frac{1}{2\pi RC}$$

La fréquence de coupure est choisie 100 fois plus basse que la fréquence de travail, soit f<sub>c</sub> ≈ 158 Hz. Avec C = 6,8 nF, on obtient R = 150 kΩ.

## Résultats

Après filtrage, la tension continue x obtenue en sortie de chaque voie est reliée à l'impédance mesurée. Pour une référence de 1 V crête et sans déphasage :

$$|Z| = 2R \times x \times 10$$

où R est la résistance d'entrée du capteur et le facteur 10 vient du multiplieur.

| Mesure | Valeur attendue | Valeur obtenue |
|---|---|---|
| Résistance testée (partie réelle) | 2,2 kΩ | environ 2,2 kΩ (2 × 470 × 0,23 × 10 ≈ 2,16 kΩ) |
| Résistance testée (partie imaginaire) | 0 | proche de 0 (signal bruité) |
| Condensateur | partie réelle faible, partie imaginaire non nulle | les deux voies mesurées (captures dans le compte rendu) |

Le montage fonctionne sur la partie réelle comme sur la partie imaginaire.

## Problèmes rencontrés et analyse

- **Slew rate** : avec le gain de 20 prévu au départ, la sortie du capteur est triangulaire. Le gain a été réduit à 4,7.
- **Bruit sur les tensions continues** : les signaux en sortie de filtre restent bruités, ce qui rend la lecture de la valeur crête imprécise.
- **Composants disponibles** : les valeurs de R<sub>1</sub> et R<sub>2</sub> ont été adaptées au matériel du laboratoire.

## Pistes d'amélioration

- Mesurer à plusieurs fréquences pour tracer la réponse en fréquence d'un composant.
- Utiliser un filtre d'ordre supérieur ou une mesure moyennée pour réduire le bruit.
- Passer de la plaquette à une carte imprimée pour limiter les perturbations.

## Compétences mobilisées

- Principe et mise en œuvre de la détection synchrone
- Dimensionnement de montages à amplificateur opérationnel, de déphaseur et de filtre
- Simulation de circuits et comparaison avec la mesure
- Câblage sur plaquette et mesures à l'oscilloscope
- Analyse des écarts et du bruit de mesure

## Organisation du dépôt

```
.
├── README.md
├── doc/
│   └── compte-rendu.pdf
└── image/
    └── montage-plaquette.png     # photo du montage
```

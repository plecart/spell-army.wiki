## Un tour de combat

À chaque action de l'armée, un personnage est tiré au sort et lance son sort, avec la puissance
de toute l'armée : c'est peut-être ton moment de gloire. Le monstre, lui, riposte. Le schéma
montre un tour en entier.

```mermaid
flowchart TD
    tirage["Un personnage de l'armée est tiré au sort"] --> sort["Il lance son sort avec la puissance de toute l'armée"]
    sort --> encore(["L'armée a-t-elle encore une action ce tour-ci ?"])
    encore -- oui --> tirage
    encore -- non --> monstre["Le monstre attaque l'armée"]
    monstre --> fin(["Le monstre ou l'armée n'a plus de Vie ?"])
    fin -- non --> tirage
    fin -- oui --> issue["Victoire ou défaite"]
```

<details>
<summary>Règle exacte</summary>

| Sujet | Règle |
|---|---|
| Action de l'armée | On tire un personnage, il lance **son** sort avec la puissance de l'armée. |

</details>

## Qui joue ?

Chacun son tour : personne ne rejoue tant que tous les personnages de l'armée n'ont pas joué.

<details>
<summary>Règle exacte</summary>

| Sujet | Règle |
|---|---|
| Tirage | **Jamais deux fois le même personnage** dans un combat tant que tous n'ont pas joué. |

</details>

## Qui joue le plus souvent ?

C'est une course de Vitesse. Le monstre joue une fois par tour ; ton armée joue d'autant plus
souvent qu'elle est rapide face à lui. Un peu plus rapide, elle glisse de temps en temps une
action en plus. À égalité, c'est ton armée qui joue en premier.

<details>
<summary>Règle exacte</summary>

| Sujet | Règle |
|---|---|
| Initiative | Rapport R = Vitesse de l'armée / Vitesse du monstre. Le monstre joue une fois par tour ; l'armée cumule R actions par tour et joue chaque fois que son compteur passe 1, le reste étant gardé (R = 1,25 → 5 actions pour 4). Égalité : l'armée d'abord. Une vitesse totale de 0 compte pour 1. Le compteur part de **0,5** : parti de 0, il retirait sa première action à l'armée dès que le monstre est un peu plus rapide. |

</details>

## Comment ça finit

Le combat s'arrête quand le monstre n'a plus de Vie : victoire ! Ou quand c'est ton armée :
défaite. Pas de chrono, un combat peut durer longtemps. Et les soins ne font jamais monter ton
armée au-dessus de sa Vie maximale.

<details>
<summary>Règle exacte</summary>

| Sujet | Règle |
|---|---|
| Fin | Victoire quand la Vie du monstre tombe à 0 ; défaite quand celle de l'armée tombe à 0. **Pas de limite de durée** : un long combat se raconte en ellipse. |
| Soin | Ne dépasse pas la Vie maximale de l'armée. |

</details>

## Petite ou grande armée

Que l'armée compte une poignée d'abonnés ou des milliers, un combat dure à peu près autant
d'actions : le monstre grandit avec elle, seuls les chiffres changent. Dans une petite armée,
tout le monde joue. Dans une immense armée, seuls quelques personnages tirés au sort deviennent
les héros du jour.

<details>
<summary>Règle exacte</summary>

**Selon la taille de l'armée.** Tout est une somme et le monstre est dimensionné sur l'armée : un
combat équilibré dure à peu près le même nombre d'actions à 1 qu'à 100 000 joueurs, seuls les
chiffres grossissent.

| Armée | Qui joue | Particularité |
|---|---|---|
| 10 (jour 2) | chacun environ une fois | tout le monde est nommé |
| 1 000 | une dizaine de tirés, tous différents | la loterie du tirage fait les héros |
| 100 000 | idem | les chiffres sont énormes, les rapports restent proches de 1 |

</details>

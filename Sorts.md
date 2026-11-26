## Comment marche un sort

Quand tu lances ton sort, tu ne frappes pas seul : toute l'armée y met sa force. L'armée donne
la puissance, toi le talent.

Chaque sort a sa recette : les stats dont il se sert. Plus tu es fort dans ces stats, mieux tu
le lances. Même nul dans la bonne stat, tu en tires encore la moitié de ce que ferait un
champion.

Un sort fait des dégâts au monstre, soigne l'armée, ou les deux à la fois : c'est le vol de vie,
un peu moins fort qu'un sort de dégâts.

Certains sorts sont sûrs. D'autres frappent plus fort mais coûtent un peu de Vie à l'armée,
dépendent de la situation, ou marchent mieux quand ta stat est basse.

<details>
<summary>Règle exacte</summary>

**Puissance d'un sort lancé par l'armée** :

> valeur = coefficient du sort × **stat de l'armée** selon la recette × **efficacité du lanceur**
> efficacité = 50 % + 50 % × stat du lanceur selon la recette / 15

La stat de l'armée est la **somme** de celles de ses personnages : l'armée donne la puissance, le
lanceur l'efficacité. Un chevalier sans magie qui lance une boule de feu fait encore la moitié d'un
magicien parfait.

| Sujet | Règle |
|---|---|
| Recette | La part de chaque stat utilisée (ex. 20 % Force + 80 % Magie). L'efficacité se calcule sur la même recette. |
| Formes | **sûr** ; **coûteux** (plus fort, l'armée perd un peu de Vie) ; **conditionnel** (selon les blessures de l'armée, la Vie du monstre, la composition de l'armée) ; **inversé** (l'efficacité monte quand la stat du lanceur est basse). **Ni pari ni critique** : la loterie vient des variables. |
| Effets | **dégâts**, **soin**, **vol de vie**. Ni bouclier, ni ralentissement, ni état qui dure. |
| Vol de vie | Moins fort qu'un sort de dégâts : la valeur totale d'un sort mixte (dégâts + soin) ne dépasse jamais ×1,0. |

</details>

## Dégâts

Ces sorts frappent le monstre.

| Visuel | Sort | Ce qu'il fait |
| --- | --- | --- |
| <img src="images/a-venir-carre.png" width="96" alt="Coup d'épée"> | Coup d'épée | Dégâts selon la Force. |
| <img src="images/a-venir-carre.png" width="96" alt="Lancer de rocher"> | Lancer de rocher | Dégâts selon 60 % de la Force et 40 % de la Vie. |
| <img src="images/a-venir-carre.png" width="96" alt="Charge"> | Charge | Gros dégâts selon 50 % de la Force et 50 % de la Vitesse. L'armée perd 10 % des dégâts infligés. |
| <img src="images/a-venir-carre.png" width="96" alt="Coup de marteau"> | Coup de marteau | Dégâts selon la Force, d'autant plus forts que le monstre est intact. |
| <img src="images/a-venir-carre.png" width="96" alt="Boule de feu"> | Boule de feu | Dégâts selon la Magie. |
| <img src="images/a-venir-carre.png" width="96" alt="Météore"> | Météore | Gros dégâts selon la Magie. L'armée perd 15 % des dégâts infligés. |
| <img src="images/a-venir-carre.png" width="96" alt="Éclair"> | Éclair | Dégâts selon 70 % de la Magie et 30 % de la Vitesse. |
| <img src="images/a-venir-carre.png" width="96" alt="Tornade"> | Tornade | Dégâts selon la Vitesse. |
| <img src="images/a-venir-carre.png" width="96" alt="Rage du désespoir"> | Rage du désespoir | Dégâts selon la Force, d'autant plus forts que l'armée est blessée. |
| <img src="images/a-venir-carre.png" width="96" alt="Le Barbare ignorant"> | Le Barbare ignorant | Dégâts selon la Magie, d'autant plus forts que le lanceur en manque. |
| <img src="images/a-venir-carre.png" width="96" alt="Appel du clan"> | Appel du clan | Dégâts selon la meilleure stat du lanceur, d'autant plus forts que l'armée compte de membres de sa classe. |
| <img src="images/a-venir-carre.png" width="96" alt="Talent caché"> | Talent caché | Dégâts selon la meilleure stat du lanceur. |
| <img src="images/a-venir-carre.png" width="96" alt="Vengeance"> | Vengeance | Dégâts de 140 % du dernier coup du monstre, selon la Vie. |
| <img src="images/a-venir-carre.png" width="96" alt="Le Poids plume"> | Le Poids plume | Dégâts selon la Force, d'autant plus forts que le lanceur en manque. |
| <img src="images/a-venir-carre.png" width="96" alt="Le Coup lent"> | Le Coup lent | Dégâts selon la Vitesse, d'autant plus forts que le lanceur en manque. |

## Soin

Ces sorts rendent de la Vie à ton armée.

| Visuel | Sort | Ce qu'il fait |
| --- | --- | --- |
| <img src="images/a-venir-carre.png" width="96" alt="Soin"> | Soin | Soin de l'armée selon la Magie. |
| <img src="images/a-venir-carre.png" width="96" alt="Soin des blessés graves"> | Soin des blessés graves | Soin de l'armée selon la Magie, d'autant plus fort que l'armée est blessée. |
| <img src="images/a-venir-carre.png" width="96" alt="Cri de ralliement"> | Cri de ralliement | Soin de 20 % de la Vie maximale de l'armée, selon la Vie. |
| <img src="images/a-venir-carre.png" width="96" alt="Les golems se relèvent"> | Les golems se relèvent | Soin de l'armée selon la Vie, d'autant plus fort que l'armée compte de golems. |
| <img src="images/a-venir-carre.png" width="96" alt="Le Rebouteux"> | Le Rebouteux | Soin de l'armée selon la Magie, d'autant plus fort que le lanceur en manque. |
| <img src="images/a-venir-carre.png" width="96" alt="Le Sacrifice"> | Le Sacrifice | Soin de l'armée selon la Vie, d'autant plus fort que le lanceur en manque. |

## Vol de vie

Ces sorts frappent le monstre et soignent ton armée du même coup.

| Visuel | Sort | Ce qu'il fait |
| --- | --- | --- |
| <img src="images/a-venir-carre.png" width="96" alt="Coup vampirique"> | Coup vampirique | Vol de vie selon la Force : moitié en dégâts, moitié en soin de l'armée. |
| <img src="images/a-venir-carre.png" width="96" alt="Drain de vie"> | Drain de vie | Vol de vie selon la Magie : moitié en dégâts, moitié en soin de l'armée. |
| <img src="images/a-venir-carre.png" width="96" alt="Prière"> | Prière | Vol de vie selon 20 % de la Force et 80 % de la Magie : un peu plus de soin de l'armée que de dégâts. |

# RÉSILIENCE — skill d'accompagnement

> Accompagner la reprise d'un développement après le traumatisme.

Un *skill*, conçu pour accompagner une personne qui
cherche à **comprendre, traverser ou soutenir une reconstruction** après un
traumatisme, une perte, une rupture, une carence ou une épreuve.

Il ne fait pas le travail thérapeutique : il **accompagne, éclaire, soutient et
oriente**. Il ne remplace jamais un professionnel.

---

## ⚠️ Avertissement

Ce skill touche au traumatisme et à la souffrance psychique. Il est construit
autour d'une règle non négociable : **la résilience est une possibilité offerte,
jamais un devoir exigé.**

- Il ne doit **jamais** être utilisé pour minimiser une souffrance ni pour exiger
  de quelqu'un qu'il « s'en sorte par ses propres forces ».
- Il **ne remplace pas** une psychothérapie, un suivi psychiatrique ou un
  accompagnement social professionnel.
- En cas de crise aiguë, d'idées suicidaires ou de danger immédiat, il oriente vers
  un soutien adapté plutôt que d'engager un travail sur la résilience.

Voir [`references/ethique-securite-limites.md`](references/ethique-securite-limites.md).

---

## Bases documentaires

Le skill est une synthèse opérationnelle de deux ouvrages, sans citation ni
reproduction de leur contenu :

- **Base principale (clinique et méthodologique)** — Marie Anaut,
  *La résilience. Surmonter les traumatismes.*
- **Base conceptuelle (multidisciplinaire)** — Boris Cyrulnik & Gérard Jorland (dir.),
  *Résilience. Connaissances de base.*

Le crédit conceptuel revient intégralement à ces auteurs. Ce dépôt n'en propose
qu'une transposition méthodologique au format skill.

---

## Idée directrice

La résilience n'est ni l'absence de souffrance, ni l'invulnérabilité, ni un retour
à l'état d'avant, ni une obligation morale. C'est la possibilité — fragile, jamais
garantie — de **reprendre un développement** et de construire une **nouvelle
trajectoire** après une effraction traumatique, grâce à l'interaction du vivant,
des liens, du sens, de la mémoire et de la créativité.

Trois conditions s'articulent toujours (Cyrulnik) : un **socle vivant** (le corps,
le cerveau, sa plasticité), un **soutien affectif** (des liens, des tuteurs de
résilience), et du **sens** (donné à la blessure par le récit, la culture, l'art).

---

## Structure du dépôt

Le contenu est scindé par thème : `SKILL.md` orchestre la session, et chaque
fichier de `references/` porte un domaine autonome, chargé au bon moment.

| Fichier | Contenu |
|---|---|
| [`SKILL.md`](SKILL.md) | Posture, principe fondateur, architecture de session, sécurité |
| [`references/socle-conceptuel.md`](references/socle-conceptuel.md) | Définitions, ce que la résilience est/n'est pas, concepts voisins, les trois conditions, la philosophie |
| [`references/phases-du-processus.md`](references/phases-du-processus.md) | Les deux phases (résistance → intégration), mécanismes de défense, mentalisation, socle biologique du stress |
| [`references/facteurs-risque-protection.md`](references/facteurs-risque-protection.md) | Taxonomies risque / protection et leur relativité |
| [`references/ressources-et-tuteurs.md`](references/ressources-et-tuteurs.md) | Le tripode des ressources, l'attachement, les tuteurs de résilience, les bases de Gilligan |
| [`references/recit-sens-creativite.md`](references/recit-sens-creativite.md) | Mise en sens, récit de vie, art, culture, sublimation — et leurs limites |
| [`references/formes-et-contextes.md`](references/formes-et-contextes.md) | Domaines de résilience, âges de la vie, famille, communauté, école |
| [`references/ethique-securite-limites.md`](references/ethique-securite-limites.md) | Souffrance masquée, prix à payer, sécurité, contre-indications, checklist éthique |

---

## Installation

Ce dépôt est un skill Claude. Pour l'utiliser :

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/<ton-compte>/resilience.git
   ```
2. **L'installer comme skill Claude.** Le format suivi est le format standard des
   skills (un dossier contenant `SKILL.md` + un sous-dossier `references/`).
   La procédure d'installation dépend de l'interface utilisée ; se référer à la
   documentation Anthropic à jour : <https://docs.claude.com>.
3. **(Optionnel) Empaqueter en fichier `.skill`** si ton outillage l'exige :
   le packaging consiste à zipper le dossier en conservant `SKILL.md` à la racine.

> Le déclenchement repose sur le champ `description` de l'en-tête YAML de
> `SKILL.md` : Claude active le skill quand la demande de l'utilisateur correspond
> aux contextes qui y sont décrits.

---

## Utilisation

Le skill se déclenche notamment quand une personne évoque : surmonter une épreuve,
se reconstruire, rebondir, tenir bon, un traumatisme, une blessure ancienne, un
coup dur, « comment certains s'en sortent », la résilience individuelle, familiale
ou collective, ou le besoin de donner du sens à ce qui lui est arrivé.

Exemples de demandes qui l'activent :
- « J'ai perdu mon travail il y a six mois et je n'arrive pas à m'en remettre. »
- « Comment certains enfants maltraités deviennent-ils des adultes équilibrés ? »
- « Ma famille a traversé un drame, comment se reconstruit-on à plusieurs ? »
- « Je voudrais comprendre ce qu'est vraiment la résilience. »

---

## Position dans l'écosystème

Skill **transversal**. Il peut tourner seul ou s'articuler avec d'autres skills
d'accompagnement (par exemple un skill de transformation comme **SEUIL**, ou un
skill d'orientation durable comme **CAP**). Il n'occupe pas une position fixe dans
une chaîne : il l'irrigue.

---

## Contribution

Les contributions sont bienvenues, à condition de respecter la posture éthique du
skill (ne jamais idéaliser ni imposer la résilience, toujours associer la
reconnaissance de la vulnérabilité à toute parole sur les ressources).

Ouvrir une *issue* pour discuter d'une évolution avant une *pull request*.

---

## Licence

Distribué sous licence **GNU General Public License v3.0**. Voir [`LICENSE`](LICENSE).

Le contenu conceptuel s'appuie sur les travaux de Marie Anaut et de Boris Cyrulnik
& Gérard Jorland, à qui revient le crédit intellectuel.

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/Othman-Benbrahim/resilience)

---
name: handoff
description: Génère un fichier handoff.md — une passation propre et honnête de l'état réel du travail — pour qu'un agent neuf reprenne exactement là où la session actuelle s'est arrêtée, sans re-tenter les impasses déjà explorées. Utilise ce skill dès que l'utilisateur tape /handoff, demande une « passation », un « handoff », de « passer la main » ou de préparer la reprise ; veut clore une session avant un /clear ou une nouvelle session ; ou quand la session devient longue/dégradée et qu'il vaut mieux repartir propre. Plus fiable qu'un simple résumé /compact : ancre l'état dans git (status/diff) et force la section « ce qui a échoué » que presque tout le monde oublie.
---

# Handoff — passation propre entre deux sessions

Écris un fichier `handoff.md` qui transmet **l'état réel** du travail à un agent neuf, pour qu'il reprenne exactement là où tu t'es arrêté — sans hériter du bruit de la session (hypothèses bancales, fausses pistes, debug raté).

## Pourquoi ce skill existe (et quand l'utiliser)

Plus une session dure, plus l'agent perd en précision. Le réflexe courant, `/compact`, ne fait que **résumer** : un résumé garde la *forme* de ce qui s'est passé — y compris les mauvais réflexes. L'agent repart « propre » en apparence, mais avec les mêmes idées fausses en tête.

Un handoff fait l'inverse : au lieu de compresser tout l'historique, tu écris un **état des lieux net** dans un fichier, puis un agent neuf lit *uniquement* ce fichier. Il reçoit les faits, pas le bruit.

Sois honnête sur l'usage : `/compact` suffit dans la majorité des cas. Le handoff vaut le coup sur les sessions **longues, dégradées, ou qui tournent en rond** sur une solution qui ne marche pas. Ce n'est pas une mémoire persistante magique — c'est une passation propre, écrite, entre deux sessions.

## Le principe en une ligne

**Des faits, pas un récit.** Un agent qui résume son propre travail penche naturellement vers la version optimiste (« j'ai implémenté X »). Ton job ici est de lutter contre ce biais : ancre chaque affirmation dans la réalité, distingue ce qui est *vérifié* de ce qui est *supposé*, et n'enjolive jamais ce qui a échoué.

## Procédure

### 1. Rassembler les faits (ne pas écrire de mémoire)

Avant de rédiger, ancre-toi dans la réalité du dépôt. Si c'est un dépôt git, lance :

```bash
git rev-parse --show-toplevel        # la racine du projet (= où écrire handoff.md)
git status --short                   # ce qui est modifié / non commité
git diff --stat                      # ampleur des changements par fichier
git log --oneline -8                 # ce qui a réellement été commité
git stash list                       # travail mis de côté, souvent oublié
```

La section « Fichiers concernés » doit refléter ce que git montre, **pas** ce dont tu crois te souvenir. Si un fichier n'apparaît pas dans `git status`/`git diff`, ne prétends pas l'avoir modifié.

Si ce n'est **pas** un dépôt git, ne bloque pas : note-le, et appuie-toi sur la conversation pour lister les fichiers touchés.

Ensuite, relis la session pour reconstituer : l'objectif, ce qui marche vraiment, la dernière action, et surtout **les pistes tentées qui ont échoué** (messages d'erreur, reverts, « ça ne marche pas, essayons plutôt… »).

### 2. Archiver l'ancien handoff

Garde un chemin stable (`handoff.md` à la racine) tout en conservant l'historique. Depuis la racine du projet :

```bash
mkdir -p .handoffs
[ -f handoff.md ] && mv handoff.md ".handoffs/handoff-$(date +%Y%m%d-%H%M%S).md"
```

### 3. Écrire `handoff.md`

À la racine du projet, en **français**, en suivant exactement le template ci-dessous. Remplis chaque section selon l'état réel — pas de section vide, pas de remplissage générique.

### 4. Afficher le prompt de reprise

Une fois le fichier écrit, confirme son chemin et **affiche le prompt de reprise** (section dédiée plus bas) pour que l'utilisateur n'ait qu'à le coller dans la nouvelle session.

## Le template (structure exacte)

```markdown
# Handoff — [nom du projet / de la tâche]

## 1. Objectif
Ce qu'on cherche à accomplir, en 1 ou 2 phrases.
Le « done » : à quoi on saura que c'est terminé.

## 2. État actuel
Ce qui fonctionne déjà (et comment ça a été vérifié).
Ce qui est en cours. La dernière action effectuée avant le handoff.

## 3. Fichiers concernés
Chemins des fichiers touchés + rôle de chacun.
Ex : src/api/auth.ts -> logique de login

## 4. Ce qui a échoué
Pistes déjà tentées qui n'ont PAS marché, et pourquoi.
=> section critique : évite à l'agent suivant de re-tenter les impasses.

## 5. Prochaine étape
La toute prochaine action concrète à effectuer.
Hypothèses à tester, par ordre de priorité.
```

## Règles d'or par section (c'est ici que le handoff se gagne)

**Section 1 — Objectif.** Le but de la *tâche*, pas le récit de la session. Inclus le critère de « done » concret : sans lui, l'agent suivant ne sait pas quand s'arrêter.

**Section 2 — État actuel.** Distingue impérativement **« vérifié »** de **« écrit mais non testé »**. « Le endpoint répond 200 (testé avec curl) » et « le endpoint est écrit mais jamais lancé » envoient l'agent suivant dans deux directions opposées. Ne dis jamais « ça marche » si tu ne l'as pas réellement exécuté.

**Section 3 — Fichiers concernés.** Issue de `git status`/`git diff`, pas de mémoire. Une ligne par fichier avec son rôle. Mentionne aussi les fichiers *créés mais pas encore commités* et tout stash en attente.

**Section 4 — Ce qui a échoué.** **La section la plus précieuse, et celle qu'on saute le plus.** L'agent neuf n'a aucune mémoire des essais précédents : sans elle, il va logiquement re-tenter les mêmes impasses. Passe la session au crible pour repérer : approches abandonnées, hypothèses qui se sont révélées fausses, commandes/configs qui ont planté, bibliothèques écartées — et **pourquoi** à chaque fois. Si vraiment rien n'a échoué (session courte et propre), écris-le honnêtement (« Aucune impasse rencontrée ») plutôt que d'inventer. Mais creuse d'abord : il y a presque toujours au moins une fausse piste qui mérite d'être notée.

**Section 5 — Prochaine étape.** *Une* action concrète et immédiate, pas un plan vague. Si plusieurs hypothèses restent à tester, classe-les par priorité. L'agent suivant doit pouvoir attaquer sans réfléchir au « par où commencer ».

## Garde-fous

- **N'enjolive pas.** Le but est de transmettre les faits, y compris les ratés. Un handoff trop optimiste est pire qu'inutile : il reproduit le problème de `/compact`.
- **Ne fabrique rien.** Pas sûr qu'un test passe ? Dis « non vérifié ». L'incertitude honnête vaut mieux qu'une fausse certitude.
- **Pas de bruit.** N'inclus pas l'historique conversationnel ni les digressions — seulement ce dont l'agent suivant a besoin pour avancer.
- **Hors dépôt git :** ne bloque pas ; signale l'absence de git et reconstitue les fichiers depuis la session.

## Le prompt de reprise (à afficher après l'écriture)

Termine ta réponse en affichant ce bloc, prêt à coller dans la nouvelle session :

```
Lis le fichier handoff.md à la racine du projet.
Résume-moi en 3 lignes où on en est, puis attaque
la section « Prochaine étape ». Ne re-tente pas ce
qui est listé dans « Ce qui a échoué ».
```

Pour un exemple complet de handoff bien rempli (honnête et ancré), voir `references/example-handoff.md`.

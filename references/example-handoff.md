# Exemple de handoff bien rempli

Cet exemple montre à quoi ressemble un bon handoff : **ancré dans les faits, honnête sur les ratés, actionnable**. Remarque la distinction systématique entre « vérifié » et « supposé », et le soin apporté à la section 4.

Ce n'est qu'un exemple illustratif — adapte les sections au projet réel.

---

```markdown
# Handoff — Auth JWT sur l'API de réservation

## 1. Objectif
Protéger les routes /api/bookings/* par une authentification JWT.
Done : un appel sans token valide renvoie 401, un appel avec token valide passe, et les tests d'intégration de auth.test.ts sont au vert.

## 2. État actuel
- Vérifié : le middleware `requireAuth` rejette bien les requêtes sans header Authorization (testé avec `curl -i`, renvoie 401).
- Écrit mais NON testé : la vérification de la signature du token via `jsonwebtoken` — le code est en place mais aucun appel avec un vrai token signé n'a encore été lancé.
- En cours : branchement du middleware sur le routeur bookings. Dernière action = ajout de `router.use(requireAuth)` dans bookings.routes.ts (non commité).

## 3. Fichiers concernés
- src/middleware/requireAuth.ts -> middleware d'auth (créé, non commité)
- src/routes/bookings.routes.ts -> branche le middleware sur les routes (modifié, non commité)
- src/config/env.ts -> ajout de JWT_SECRET (modifié)
- tests/auth.test.ts -> tests d'intégration (créés, échouent actuellement, voir section 4)
- Stash en attente : `stash@{0}` = tentative abandonnée avec express-jwt (voir section 4).

## 4. Ce qui a échoué
- express-jwt (v8) : tenté en premier, abandonné. Sa signature d'API a changé et il attendait une option `secret` au format incompatible avec notre setup ; perdu 30 min en erreurs « secret should be set ». Remplacé par un middleware maison + `jsonwebtoken` directement. Le brouillon est dans stash@{0} — ne pas y revenir.
- HS256 vs RS256 : supposé au départ qu'on utilisait RS256 (clés asymétriques). FAUX — le service d'émission des tokens signe en HS256 avec un secret partagé. Toute piste basée sur une clé publique est une impasse.
- tests/auth.test.ts échoue actuellement : pas un bug applicatif, c'est le fixture de token qui est signé avec un mauvais secret. À corriger côté test, pas côté code.

## 5. Prochaine étape
1. Corriger le fixture dans tests/auth.test.ts pour signer le token avec `process.env.JWT_SECRET` (HS256), puis relancer `npm test auth`.
2. Si vert : lancer un test manuel `curl` avec un vrai token valide pour confirmer le cas passant (section 2 le marque encore comme non vérifié).
3. Commiter l'ensemble une fois les deux verts.
```

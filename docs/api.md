# API Ciden v1

L'API REST de Ciden permet à votre logiciel (site e-commerce, ERP, application métier…) d'envoyer des SMS,
d'en suivre le statut, de lire les réponses reçues et de gérer vos contacts.

- **Adresse de base** : `https://cidenx.expertlabtechnologie.com/api/v1`
- **Format** : JSON en entrée et en sortie (`Content-Type: application/json`, `Accept: application/json`).
- **Dates** : ISO 8601 (`2026-12-04T09:30:00+00:00`). Les dates sans fuseau sont lues dans le fuseau de votre organisation (Africa/Bamako par défaut).
- **Numéros** : format malien libre (`70 00 00 00`, `+223 70000000`, `0022370000000`…), normalisés en `+22370000000`.

Spécification complète : [openapi.yaml](openapi.yaml) · Collection prête à l'emploi : [ciden.postman_collection.json](ciden.postman_collection.json)

---

## Authentification

Créez une clé dans **Développeurs › Clés d'API** (forfaits Pro et Business). Elle commence par `cdn_` et n'est affichée qu'une fois.

Envoyez-la dans chaque requête, au choix :

```http
Authorization: Bearer cdn_xxxxxxxxxxxxxxxxxxxxxxxx
```

```http
X-Api-Key: cdn_xxxxxxxxxxxxxxxxxxxxxxxx
```

> **Essayer sans rien payer** : connectez-vous à la [démonstration](https://cidenx.expertlabtechnologie.com/login)
> (`demo@ciden.ml` / `demo-ciden`), ouvrez **Développeurs** et créez une clé. Les SMS envoyés avec une clé de la démo
> sont simulés (statut « livré » sans envoi réel) et la clé est supprimée à la remise à zéro de la nuit.

---

## Limites

| | |
|---|---|
| Requêtes | 120 par minute et par clé (au-delà : `429`) |
| Destinataires par envoi | 1 000 |
| Longueur d'un message | 1 600 caractères (découpé en plusieurs SMS au-delà de 160, ou 70 avec caractères spéciaux) |
| SMS par jour | Selon votre forfait (voir `GET /compte`) |

Les **désabonnés** (contacts ayant répondu `STOP`) sont automatiquement exclus des envois.

---

## Statuts d'un SMS

| Statut | Signification |
|---|---|
| `en_attente` | Programmé, ou en file d'attente (par exemple limite d'une SIM atteinte) |
| `en_cours` | En cours d'envoi |
| `envoye` | Remis à l'opérateur |
| `livre` | Reçu par le téléphone du destinataire (accusé de réception) |
| `echec` | Non envoyé ou non livré ; la raison est dans `erreur` |
| `annule` | Annulé avant son envoi |

## Canaux

| Valeur | Canal |
|---|---|
| `orange` | API SMS Orange de votre organisation |
| `sim:auto` | Vos cartes SIM, réparties automatiquement entre les téléphones passerelles |
| `sim:12` | Une SIM précise (identifiant visible dans `GET /compte`) |

Sans `canal`, le canal par défaut de votre organisation est utilisé.

---

## Points d'accès

### `GET /compte` — Forfait, quota et canaux

```bash
curl https://cidenx.expertlabtechnologie.com/api/v1/compte \
  -H "Authorization: Bearer cdn_VOTRE_CLE"
```

```json
{
  "organisation": "Boutique Démo",
  "forfait": "Business",
  "fin_abonnement": "2027-12-04T00:00:00+00:00",
  "sms_aujourdhui": 12,
  "quota_jour": null,
  "canaux": ["orange", "sim:auto", "sim:1", "sim:2"],
  "canal_defaut": "orange"
}
```

`quota_jour` vaut `null` quand le forfait est illimité.

---

### `POST /sms` — Envoyer un SMS

| Champ | Type | |
|---|---|---|
| `destinataires` | chaîne ou tableau | **Obligatoire.** Un numéro ou une liste (1 000 max.) |
| `message` | chaîne | **Obligatoire.** 1 600 caractères max. |
| `canal` | chaîne | `orange`, `sim:auto` ou `sim:<id>` |
| `programme_le` | date ISO | Pour un envoi programmé (dans le futur) |

```bash
curl -X POST https://cidenx.expertlabtechnologie.com/api/v1/sms \
  -H "Authorization: Bearer cdn_VOTRE_CLE" \
  -H "Content-Type: application/json" \
  -d '{
    "destinataires": ["70000000", "+223 66 00 00 00"],
    "message": "Bonjour, votre commande n°1042 est prête.",
    "canal": "orange"
  }'
```

Réponse `201` :

```json
{
  "lot": "9b2f0c1e-6a4d-4f7e-9c35-0f3b2a1d7e44",
  "crees": 2,
  "desabonnes_exclus": 0,
  "messages": [
    {
      "id": 5821,
      "lot": "9b2f0c1e-6a4d-4f7e-9c35-0f3b2a1d7e44",
      "telephone": "+22370000000",
      "message": "Bonjour, votre commande n°1042 est prête.",
      "canal": "orange",
      "statut": "en_attente",
      "segments": 1,
      "programme_le": "2026-12-04T09:30:00+00:00",
      "envoye_le": null,
      "livre_le": null,
      "erreur": null
    }
  ]
}
```

Le `lot` regroupe tous les SMS de l'appel : utilisez-le pour suivre l'envoi avec `GET /sms?lot=…`.

---

### `GET /sms` — Lister les SMS

Paramètres facultatifs : `lot`, `statut`, `depuis` (date : SMS modifiés depuis), `page`. 100 SMS par page, du plus récent au plus ancien.

```bash
curl "https://cidenx.expertlabtechnologie.com/api/v1/sms?lot=9b2f0c1e-6a4d-4f7e-9c35-0f3b2a1d7e44" \
  -H "Authorization: Bearer cdn_VOTRE_CLE"
```

```json
{ "donnees": [ { "id": 5821, "statut": "livre", "…": "…" } ], "page": 1, "pages": 1, "total": 2 }
```

### `GET /sms/{id}` — Un SMS

```bash
curl https://cidenx.expertlabtechnologie.com/api/v1/sms/5821 -H "Authorization: Bearer cdn_VOTRE_CLE"
```

Renvoie un objet SMS (même format que ci-dessus), ou `404`.

---

### `GET /recus` — SMS reçus

Réponses reçues sur vos SIM passerelles, de la plus ancienne à la plus récente (500 max.). Paramètre facultatif `depuis` pour ne lire que les nouvelles.

```bash
curl "https://cidenx.expertlabtechnologie.com/api/v1/recus?depuis=2026-12-04T08:00:00Z" \
  -H "Authorization: Bearer cdn_VOTRE_CLE"
```

```json
{
  "donnees": [
    { "id": 318, "telephone": "+22370000000", "message": "Merci, je passe demain", "action": null, "recu_le": "2026-12-04T10:12:40+00:00" },
    { "id": 319, "telephone": "+22366000000", "message": "STOP", "action": "desabonnement", "recu_le": "2026-12-04T10:15:02+00:00" }
  ]
}
```

`action` vaut `desabonnement` (STOP), `reabonnement` (START) ou `null`.

---

### `POST /contacts` — Créer ou mettre à jour un contact

Le contact est identifié par son numéro : s'il existe, il est mis à jour (`200`), sinon il est créé (`201`).

| Champ | Type | |
|---|---|---|
| `telephone` | chaîne | **Obligatoire** |
| `prenom`, `nom`, `email` | chaîne | Facultatifs |
| `champs` | objet | Champs personnalisés, utilisables dans les messages (`{ville}`) |
| `groupes` | tableau de noms | Groupes créés au besoin |

```bash
curl -X POST https://cidenx.expertlabtechnologie.com/api/v1/contacts \
  -H "Authorization: Bearer cdn_VOTRE_CLE" \
  -H "Content-Type: application/json" \
  -d '{"telephone": "70000000", "prenom": "Awa", "nom": "Traoré", "champs": {"ville": "Bamako"}, "groupes": ["Clients fidèles"]}'
```

```json
{ "id": 77, "telephone": "+22370000000", "prenom": "Awa", "nom": "Traoré", "desabonne": false }
```

---

## Erreurs

| Code | Cause |
|---|---|
| `401` | Clé absente ou invalide |
| `403` | Compte suspendu, ou forfait sans accès à l'API |
| `404` | Ressource introuvable (ou appartenant à une autre organisation) |
| `422` | Données invalides : le détail est dans `errors` |
| `429` | Plus de 120 requêtes par minute |

```json
{
  "message": "Le champ message est obligatoire.",
  "errors": { "message": ["Le champ message est obligatoire."] }
}
```

---

## Être prévenu en temps réel

Plutôt que d'interroger `GET /sms` ou `GET /recus`, recevez les changements de statut et les SMS reçus sur votre serveur : voir [Webhooks](webhooks.md).

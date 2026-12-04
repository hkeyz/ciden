# Webhooks Ciden

Un webhook est une adresse de votre serveur que Ciden appelle (requête `POST` en JSON) dès qu'un événement se produit.
Vous évitez ainsi d'interroger l'API en boucle.

Configuration : **Développeurs › Webhooks**. Indiquez une adresse `https://` publique, choisissez les événements,
et conservez le **secret** affiché : il sert à vérifier que l'appel vient bien de Ciden.

> Dans la démonstration publique, la création de webhooks est désactivée.

---

## Événements

| Événement | Déclencheur | `donnees` |
|---|---|---|
| `sms.statut` | Un SMS passe à `envoye`, `livre` ou `echec` | Un objet SMS, comme dans l'[API](api.md#post-sms--envoyer-un-sms) |
| `sms.recu` | Un SMS est reçu sur une SIM passerelle (dont `STOP` / `START`) | Un SMS reçu, comme dans [`GET /recus`](api.md#get-recus--sms-reçus) |

## Format de l'appel

```http
POST /votre/adresse HTTP/1.1
Content-Type: application/json
User-Agent: Ciden-Webhooks/1.0
X-Ciden-Evenement: sms.statut
X-Ciden-Signature: t=1764840000,v1=5d41402abc4b2a76b9719d911017c592...
```

```json
{
  "id": "evt_01JEQ4X3T0Z9K8ABCDEF123456",
  "evenement": "sms.statut",
  "cree_le": "2026-12-04T10:20:00+00:00",
  "donnees": {
    "id": 5821,
    "lot": "9b2f0c1e-6a4d-4f7e-9c35-0f3b2a1d7e44",
    "telephone": "+22370000000",
    "message": "Bonjour, votre commande n°1042 est prête.",
    "canal": "orange",
    "statut": "livre",
    "segments": 1,
    "programme_le": "2026-12-04T09:30:00+00:00",
    "envoye_le": "2026-12-04T09:30:04+00:00",
    "livre_le": "2026-12-04T09:30:21+00:00",
    "erreur": null
  }
}
```

Répondez avec un code **2xx** (le plus tôt possible : traitez l'événement ensuite). L'`id` de l'événement est unique :
servez-vous-en pour ignorer un doublon.

## Vérifier la signature

`X-Ciden-Signature` contient l'horodatage `t` et `v1 = HMAC-SHA256(secret, "<t>.<corps brut>")` en hexadécimal.
Calculez la même valeur sur le **corps brut** reçu et comparez-la en temps constant. Refusez les appels trop anciens
(par exemple plus de 5 minutes) pour éviter qu'un appel intercepté soit rejoué.

**PHP**

```php
$corps = file_get_contents('php://input');
parse_str(str_replace(',', '&', $_SERVER['HTTP_X_CIDEN_SIGNATURE'] ?? ''), $sig);

$attendue = hash_hmac('sha256', $sig['t'].'.'.$corps, getenv('CIDEN_WEBHOOK_SECRET'));

if (! hash_equals($attendue, $sig['v1'] ?? '') || abs(time() - (int) $sig['t']) > 300) {
    http_response_code(401);
    exit;
}

$evenement = json_decode($corps, true);
// … traiter $evenement['evenement'] et $evenement['donnees']
http_response_code(200);
```

**Node.js (Express)**

```js
import crypto from 'node:crypto';
import express from 'express';

const app = express();

app.post('/webhooks/ciden', express.raw({ type: 'application/json' }), (req, res) => {
  const { t, v1 } = Object.fromEntries(req.get('X-Ciden-Signature').split(',').map((p) => p.split('=')));
  const attendue = crypto.createHmac('sha256', process.env.CIDEN_WEBHOOK_SECRET).update(`${t}.${req.body}`).digest('hex');

  const valide = v1?.length === attendue.length && crypto.timingSafeEqual(Buffer.from(v1), Buffer.from(attendue));
  if (!valide || Math.abs(Date.now() / 1000 - Number(t)) > 300) return res.sendStatus(401);

  const evenement = JSON.parse(req.body);
  // … traiter evenement.evenement et evenement.donnees
  res.sendStatus(200);
});
```

## Échecs et relances

- Délai de réponse : 10 secondes.
- En cas d'échec (erreur réseau ou code autre que 2xx), Ciden réessaie après **30 s, 2 min, 10 min puis 1 h** (5 tentatives au total).
- Après **50 échecs consécutifs**, le webhook est désactivé automatiquement ; réactivez-le depuis la page Développeurs une fois votre serveur corrigé.
- Le bouton **Tester** de la page Développeurs envoie un événement d'essai.

# Ciden — la plateforme SMS professionnelle pour le Mali

Ciden permet aux entreprises maliennes d'**envoyer des SMS en masse** à leurs clients, à leurs équipes ou à leurs fournisseurs :
promotions, rappels de paiement, alertes, campagnes récurrentes, réponses des clients… depuis un **site web**, une
**application Android** ou leur propre logiciel grâce à une **API**.

Sa particularité : chaque entreprise choisit comment ses SMS partent —

- par **l'API SMS d'Orange** (forfait SMS acheté chez Orange, idéal pour les gros volumes) ;
- par **ses propres cartes SIM**, via un téléphone Android relié à Ciden, qui sert de passerelle (forfait SMS de la SIM, Orange ou Moov).

> Ce dépôt présente Ciden et documente son API. Le code source de la plateforme n'est pas public.

---

## Essayer Ciden

| | |
|---|---|
| **Démonstration en ligne** | [cidenx.expertlabtechnologie.com/login](https://cidenx.expertlabtechnologie.com/login) — bouton **« Entrer dans la démo »** |
| **Identifiants de démo** | `demo@ciden.ml` / `demo-ciden` |
| **Application Android** | [Télécharger la dernière version](https://github.com/hkeyz/ciden/releases/latest/download/ciden.apk) · [Toutes les versions](https://github.com/hkeyz/ciden/releases) · [Guide d'installation et de liaison](docs/installation-android.md) |
| **API** | [Documentation](docs/api.md) · [Spécification OpenAPI](docs/openapi.yaml) · [Collection Postman](docs/ciden.postman_collection.json) |

**Dans la démonstration, aucun SMS n'est réellement envoyé** : les messages passent directement au statut « Livré ».
Les données (contacts fictifs, campagnes, historique) sont remises à zéro chaque nuit. Quelques réglages sensibles
(mot de passe, équipe, paiement, identifiants Orange, liaison d'un vrai téléphone, webhooks) y sont désactivés.

---

## Fonctionnalités

### Envoyer
- **SMS immédiats, programmés ou récurrents** (chaque jour, chaque semaine, chaque mois) vers des contacts, des groupes ou des numéros saisis.
- **Personnalisation** avec des variables : `Bonjour {prenom}, …`, y compris des champs personnalisés (`{ville}`…).
- **Compteur de caractères et de SMS** en direct (160 caractères, 70 avec accents spéciaux ou émojis).
- **Modèles** de messages réutilisables.
- **Désabonnements automatiques** : un contact qui répond `STOP` n'est plus jamais contacté (et `START` le réabonne).

### Organiser
- **Contacts et groupes**, avec recherche, champs personnalisés et export.
- **Import Excel / CSV** (depuis le site ou le téléphone) : les colonnes sont reconnues automatiquement et un groupe est créé en un geste.

### Suivre
- **Historique** de chaque SMS : programmé, envoyé, livré, échec (avec la raison), renvoi en un clic.
- **Accusés de réception** Orange : on sait si le SMS est arrivé sur le téléphone du destinataire.
- **Boîte de réception** : les réponses des clients, regroupées en conversations, avec réponse directe.
- **Rapports** sur la période de votre choix : envois par jour, taux de réussite, coût en SMS, export Excel.

### Protéger ses cartes SIM
Les opérateurs bloquent une SIM qui envoie trop de SMS trop vite. Pour chaque SIM, Ciden permet de régler :
- un **maximum de SMS par jour** et **par heure** ;
- une **pause aléatoire** entre deux SMS ;
- une **plage horaire d'envoi** (par exemple de 8 h à 20 h).

Au-delà, les SMS restent en file d'attente et partent automatiquement plus tard. Ces limites s'appliquent aussi aux envois faits directement depuis le téléphone, même sans Internet.

### Travailler en équipe
- Rôles **Propriétaire**, **Administrateur** et **Opérateur**.
- **Forfaits** et paiement par **Orange Money**, factures téléchargeables.

### Application Android
Une seule application, deux usages :
- **Espace de gestion** complet sur mobile : contacts, groupes, import Excel, envoi, campagnes, réception, réglages des SIM.
- **Passerelle SIM** : le téléphone envoie les SMS de l'entreprise avec ses propres cartes SIM, reçoit les réponses et fonctionne en arrière-plan.
  Il peut aussi **copier les contacts Ciden dans Google Contacts** (dans le compte Google du téléphone).

L'application s'installe en dehors du Play Store : le [guide d'installation](docs/installation-android.md) explique comment
passer les avertissements d'Android, **débloquer l'autorisation SMS (Android 13 et plus)**, empêcher la mise en veille
selon la marque du téléphone, puis relier le téléphone à votre compte.

---

## Captures

| Tableau de bord | Envoyer un SMS |
|---|---|
| ![Tableau de bord](docs/captures/tableau-de-bord.jpg) | ![Envoyer un SMS](docs/captures/envoyer.jpg) |
| **Rapports** | **Campagnes récurrentes** |
| ![Rapports](docs/captures/rapports.jpg) | ![Campagnes](docs/captures/campagnes.jpg) |
| **Boîte de réception** | **Limites anti-blocage des SIM** |
| ![Boîte de réception](docs/captures/reception.jpg) | ![Limites des SIM](docs/captures/limites-sim.jpg) |

---

## Comment ça marche

```mermaid
flowchart LR
    subgraph Client["Votre entreprise"]
        W["Site web Ciden"]
        M["Application Android<br/>(gestion)"]
        L["Votre logiciel<br/>(API)"]
    end

    C(("Plateforme<br/>Ciden"))

    subgraph Canaux["Canaux d'envoi"]
        O["API SMS Orange"]
        P["Téléphone passerelle<br/>(vos cartes SIM)"]
    end

    D["Destinataires"]

    W --> C
    M --> C
    L --> C
    C -->|"forfait Orange"| O --> D
    C -->|"réveil instantané"| P -->|"forfait de la SIM"| D
    D -.->|"réponses, STOP"| P -.-> C
    O -.->|"accusés de réception"| C
    C -.->|"webhooks"| L
```

1. Vous préparez un envoi (site, application ou API) : destinataires, message, canal, date.
2. Ciden applique vos règles : désabonnés exclus, quota du forfait, limites de chaque SIM, plage horaire.
3. Les SMS partent par Orange ou par le téléphone passerelle, qui est réveillé instantanément.
4. Les statuts (envoyé, livré, échec) et les réponses reviennent dans Ciden, et vers votre logiciel par webhook.

---

## Pour les développeurs

L'API REST permet d'envoyer des SMS, de suivre leur statut, de lire les réponses et de gérer les contacts depuis n'importe quel logiciel.

```bash
curl -X POST https://cidenx.expertlabtechnologie.com/api/v1/sms \
  -H "Authorization: Bearer cdn_VOTRE_CLE" \
  -H "Content-Type: application/json" \
  -d '{"destinataires": ["70000000"], "message": "Bonjour, votre commande est prête !"}'
```

- [Documentation de l'API](docs/api.md)
- [Webhooks et vérification de signature](docs/webhooks.md)
- [Spécification OpenAPI](docs/openapi.yaml) · [Collection Postman](docs/ciden.postman_collection.json)

**Tester l'API gratuitement** : connectez-vous à la démo, ouvrez **Développeurs** et créez une clé.
Les SMS envoyés avec cette clé sont simulés, et la clé disparaît à la remise à zéro de la nuit.

---

## Contact

Pour une démonstration personnalisée, une offre entreprise ou une intégration, ouvrez une
[discussion](../../issues) sur ce dépôt.

© Ciden. Tous droits réservés.

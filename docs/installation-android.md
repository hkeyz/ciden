# Installer l'application Android et relier un téléphone

L'application Ciden sert à deux choses :

- **gérer** vos envois depuis le téléphone (contacts, groupes, import Excel, envoi, campagnes, réponses) ;
- faire du téléphone une **passerelle SIM** : il envoie les SMS de votre entreprise avec ses propres cartes SIM (Orange ou Moov).

Elle s'installe en dehors du Play Store. Android affiche alors quelques avertissements et bloque certaines autorisations :
ce guide explique comment les lever, étape par étape. Comptez 5 minutes.

> Page d'installation à ouvrir **sur le téléphone** : [cidenx.expertlabtechnologie.com/application](https://cidenx.expertlabtechnologie.com/application)
> (téléchargement, QR code et ce même guide). Dans l'application, **Réglages › Aide à l'installation** vérifie chaque point pour vous.

---

## 1. Télécharger et autoriser l'installation

1. Sur le téléphone, ouvrez la page d'installation et touchez **« Télécharger l'application »**.
2. Si Chrome indique que *ce type de fichier peut être dangereux*, touchez **« Télécharger quand même »**.
3. Ouvrez le fichier téléchargé. Si Android affiche *« Pour votre sécurité, votre téléphone n'est pas autorisé à installer
   des applications inconnues »*, touchez **Paramètres**, activez **« Autoriser cette source »**, revenez en arrière puis touchez **Installer**.

## 2. Avertissement de Play Protect

Google Play Protect peut afficher *« Application inconnue »* ou *« Bloquée par Play Protect »*, car l'application ne vient pas
du Play Store. Touchez **Plus de détails** puis **Installer quand même**. Vous pouvez refuser l'envoi de l'application pour analyse.

## 3. Débloquer l'autorisation SMS (Android 13 et plus) ⚠️

C'est **la cause n°1 d'une passerelle qui n'envoie rien**. Pour les applications installées hors du Play Store, Android bloque
l'autorisation **SMS** : elle apparaît grisée, ou un message *« Paramètre restreint »* s'affiche.

1. Ouvrez Ciden une première fois et acceptez les autorisations proposées (l'autorisation SMS sera refusée : c'est normal).
2. Allez dans **Paramètres › Applications › Ciden** (ou appui long sur l'icône Ciden › **Infos sur l'appli**).
3. Touchez les **trois points ⋮** en haut à droite, puis **« Autoriser les paramètres restreints »**, et confirmez
   avec votre code ou votre empreinte.
4. Revenez dans Ciden : l'autorisation SMS peut maintenant être accordée.

Les trois points n'apparaissent qu'après une première demande d'autorisation SMS. Dans l'application,
**Aide à l'installation** a un bouton qui ouvre directement la bonne page.

## 4. Accorder les autorisations

| Autorisation | Pourquoi |
|---|---|
| **SMS** | Envoyer et recevoir les SMS (passerelle) |
| **Téléphone** | Reconnaître les cartes SIM du téléphone |
| **Notifications** | Garder la passerelle active en arrière-plan |
| Caméra | Scanner le QR code de liaison |
| Contacts | Seulement pour copier vos contacts dans Google Contacts |

## 5. Empêcher le téléphone d'endormir la passerelle

Acceptez **« Ne pas optimiser la batterie »** quand Ciden le demande. Selon la marque, autorisez aussi le démarrage automatique :

<details>
<summary><strong>Tecno, Infinix, itel</strong></summary>

- Paramètres › Applications › Ciden › Batterie : **Aucune restriction** (ou « Ne pas optimiser »).
- **Phone Master** (ou « Gestionnaire du téléphone ») › Démarrage automatique : activer Ciden.
- Applications récentes : glisser Ciden vers le bas et toucher le **cadenas**.
</details>

<details>
<summary><strong>Samsung</strong></summary>

- Paramètres › Applications › Ciden › Batterie : **Non restreint**.
- Entretien de l'appareil › Batterie › Limites d'utilisation en arrière-plan : vérifier que Ciden n'est pas dans « Applications en veille ».
</details>

<details>
<summary><strong>Xiaomi, Redmi, Poco</strong></summary>

- Paramètres › Applications › Gérer les applications › Ciden : activer **Démarrage automatique**.
- Économiseur de batterie : **Aucune restriction**.
- Applications récentes : appui long sur Ciden, puis le **cadenas**.
</details>

<details>
<summary><strong>Huawei, Honor</strong></summary>

- Paramètres › Batterie › Lancement d'applications › Ciden : désactiver « Gérer automatiquement », puis activer les trois options
  (lancement auto, lancement secondaire, exécution en arrière-plan).
- Applications récentes : glisser Ciden vers le bas pour le verrouiller.
</details>

<details>
<summary><strong>Oppo, Realme, Vivo, OnePlus</strong></summary>

- Paramètres › Applications › Ciden › Utilisation de la batterie : autoriser l'activité en arrière-plan et le démarrage automatique.
- Applications récentes : verrouiller Ciden (cadenas).
</details>

Conseil : laissez le téléphone passerelle **branché sur le chargeur** et **connecté à Internet** (Wi-Fi ou données).

## 6. Relier le téléphone à votre compte

**Avec votre compte (le plus simple)** — dans l'application, connectez-vous avec votre e-mail et votre mot de passe Ciden,
puis **Réglages › Utiliser ce téléphone comme passerelle** (réservé aux administrateurs).

**Avec un QR code (téléphone dédié, sans compte)** — sur le site, ouvrez **Canaux › Relier un téléphone** : un QR code s'affiche
(valable 15 minutes). Dans l'application, touchez **« Relier ce téléphone comme passerelle (QR code) »** et scannez-le.
Sans caméra, saisissez l'adresse du serveur et le code affichés sous le QR code.

C'est prêt quand l'écran de la passerelle affiche **« Active »** avec vos cartes SIM. Faites un essai depuis le site :
**Envoyer un SMS**, canal « SIM ».

Pensez ensuite à régler les **limites de chaque SIM** (SMS par jour, par heure, plage horaire) dans **Canaux › Limites**
ou dans l'application, **Réglages › Téléphones et SIM**, pour éviter que l'opérateur ne bloque la carte.

---

## Problèmes fréquents

| Symptôme | Solution |
|---|---|
| « Application non installée » | Une ancienne version signée différemment est installée : désinstallez-la, puis réinstallez. |
| L'autorisation SMS reste grisée | Étape 3 : « Autoriser les paramètres restreints ». |
| Les SMS restent « en attente » | Vérifiez que la passerelle est active et connectée, et que la limite par jour ou la plage horaire de la SIM n'est pas atteinte. |
| La passerelle s'arrête écran éteint | Étape 5, pour la marque de votre téléphone. |
| Le QR code est refusé | Il a expiré (15 minutes) : générez-en un nouveau dans Canaux. |

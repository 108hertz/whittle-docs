# Politique de confidentialité

**Date d'entrée en vigueur :** 1er janvier 2027

Zeromade s'appelait Whittle avant la version 2.0.0.

*Cette traduction est fournie à titre indicatif. En cas de divergence avec la [version anglaise](privacy.html), la version anglaise prévaut.*

Zeromade (« l'application », « nous ») repose sur un principe simple : **votre travail reste sur votre appareil, sauf si vous le partagez.** Il n'y a ni compte, ni synchronisation dans le cloud, ni serveur nous appartenant qui puisse lire les apps que vous créez.

Pour assurer le bon fonctionnement de l'application, nous collectons toutefois une petite quantité de **données d'utilisation et de plantage anonymes**. La présente politique explique précisément de quoi il s'agit, ce que ces données ne sont pas, et qui les reçoit.

## En bref

| | |
|---|---|
| **Vos apps, leur code et leurs données** | Restent sur votre appareil. Si vous partagez une app avec un lien, nous conservons pendant 7 jours une copie chiffrée que nous ne pouvons pas lire. |
| **Données d'utilisation et de plantage anonymes** | Collectées via Google Firebase, afin que nous puissions voir quels écrans sont utilisés et corriger les plantages. |
| **Comptes, noms, adresse e-mail, contacts, localisation, publicité** | Non collectés. Aucune publicité, aucune vente de données, aucun profilage des utilisateurs. |
| **Caméra, micro, localisation** | Uniquement pour les apps que vous ajoutez, et seulement après que vous l'avez autorisé pour cette app. Zeromade n'en envoie jamais rien, ni à nous ni ailleurs. |

## Ce qui reste sur votre appareil

Tout ce que vous créez dans Zeromade — les apps que vous créez ou importez, leur code (HTML, CSS, JavaScript), toutes les données enregistrées par ces apps, votre bibliothèque et vos réglages — est stocké **localement, dans l'espace de stockage privé de l'application**. Nous n'y avons jamais accès. Seule une app que vous choisissez de partager avec un lien est téléversée, sous forme chiffrée (voir [Liens partagés](#shared-links)).

Votre travail n'existant que sur votre appareil :

- La suppression de l'application supprime vos apps et leurs données.
- Nous ne pouvons pas récupérer vos données à votre place, car nous ne les avons jamais eues.
- Pour transférer votre travail sur un autre appareil, exportez-le ou partagez-le vous-même.

Les apps que vous installez sont servies à la visionneuse intégrée de Zeromade par un **serveur d'aperçu strictement local fonctionnant à l'intérieur de l'application** (`127.0.0.1`). Il n'est pas accessible depuis Internet et n'envoie rien nulle part.

## Caméra, micro et localisation {#camera-microphone-location}

Zeromade n'utilise jamais lui-même votre caméra, votre micro ou votre localisation. **Les apps que vous ajoutez** peuvent les demander grâce aux mêmes fonctionnalités web standard qu'utilise un site web, et Zeromade s'interpose :

- **Vous décidez, app par app.** La première fois qu'une app les demande, Zeromade vous pose d'abord la question, en précisant de quelle app il s'agit et ce qu'elle souhaite. Votre réponse n'est retenue que pour cette app : autoriser une app ne donne jamais accès à une autre. Si vous acceptez, votre appareil peut ensuite vous demander, une seule fois, si Zeromade lui-même peut y accéder.
- **Uniquement lorsque l'app est ouverte.** La localisation n'est accordée que « lorsque l'app est active », et Zeromade ne demande jamais à votre appareil l'accès à la localisation en arrière-plan. Dès qu'une app quitte l'écran, Zeromade coupe en outre son accès à la caméra, au micro et à la localisation jusqu'à ce que vous y reveniez. Lorsqu'une app utilise l'un d'eux, un petit indicateur s'affiche en haut de l'écran.
- **Vous pouvez changer d'avis à tout moment** dans **Réglages → Centre des autorisations**, sur la page de l'app (maintenez l'app enfoncée, puis touchez **Autorisations**), ou en désactivant l'accès pour l'ensemble de Zeromade dans les réglages de votre appareil.

**Zeromade n'envoie jamais d'images de la caméra, de son du micro ni votre localisation, ni à nous ni à qui que ce soit.** Il ne les transmet qu'à l'app qui les a demandés, dans la visionneuse de Zeromade, sur votre appareil.

**Ce que Zeromade conserve, uniquement sur votre appareil :** votre réponse pour chaque app et chaque autorisation (autorisée ou non, et quand), ainsi qu'un bref historique d'utilisation — le début et la fin de chaque utilisation, en conservant environ les 50 dernières par app et par autorisation —, c'est-à-dire ce qu'affiche le Centre des autorisations. Rien de tout cela ne nous est envoyé. Supprimer une app supprime avec elle ses réponses et son historique ; désinstaller Zeromade supprime tout.

**Ce qu'une app fait de l'accès que vous lui accordez dépend de cette app.** Les apps que vous ajoutez sont des contenus tiers — que vous les ayez écrites vous-même, qu'une IA l'ait fait ou que quelqu'un vous les ait envoyées — et nous ne les examinons pas. Comme toute page web, une app à laquelle vous donnez accès peut envoyer ce qu'elle reçoit sur Internet si son code le prévoit. N'accordez l'accès qu'aux apps en qui vous avez confiance.

## Ce que nous collectons

### Statistiques d'utilisation (Google Analytics for Firebase)

Zeromade utilise Google Analytics for Firebase pour comprendre, de manière agrégée, comment l'application est utilisée — quels écrans sont consultés, et si une nouvelle version a causé un problème. Ces données sont associées à un **identifiant d'instance d'application** généré aléatoirement, et non à vous.

Ce qui est enregistré :

- **Affichages d'écran** — le nom de l'écran vers lequel vous naviguez (par exemple « Mes apps », « Nouvelle app », « Réglages »). Uniquement le nom des écrans ; jamais le contenu de vos apps.
- **Événements de notification** — lorsqu'une notification de campagne envoyée par nous est reçue ou ouverte, ainsi que la destination dans l'application vers laquelle elle renvoie.
- **Événements Firebase standard** — première ouverture, mises à jour de l'application, début et durée des sessions.
- **Contexte de l'appareil et de l'application** collecté automatiquement par le SDK Firebase — modèle de l'appareil, version du système d'exploitation, version de l'application, langue, et pays ou région approximatifs déduits de votre adresse IP.

Nous ne définissons **aucune** propriété utilisateur personnalisée et ne collectons aucun identifiant publicitaire. Zeromade ne demande pas l'autorisation App Tracking Transparency sur iOS, ne vous suit pas dans d'autres apps ou sur d'autres sites web, et n'affiche aucune publicité.

### Rapports de plantage (Firebase Crashlytics)

Lorsque Zeromade plante ou rencontre une erreur interne, Crashlytics génère un rapport afin que nous puissions corriger le problème. Un rapport contient la trace d'appels (stack trace), la version de l'application et du système d'exploitation, l'état de l'appareil au moment du plantage, un identifiant d'installation Crashlytics généré aléatoirement, ainsi que les dernières lignes d'avertissement et d'erreur du journal propre à Zeromade, sous forme de fil d'Ariane (breadcrumbs).

Ces breadcrumbs sont des messages de diagnostic rédigés par Zeromade, et non votre contenu. Ils peuvent cependant mentionner l'identifiant interne ou le chemin de stockage d'une app que vous avez installée, ou reprendre un message d'erreur produit par le JavaScript propre à cette app. Les rapports de plantage ne contiennent jamais le code des apps que vous créez, les données qu'elles stockent ni les prompts que vous rédigez.

### Notifications push (Firebase Cloud Messaging)

Si vous autorisez les notifications, votre appareil s'enregistre auprès de Firebase Cloud Messaging et reçoit de Google un **jeton d'enregistrement**, afin que nous puissions envoyer des annonces occasionnelles concernant l'application. Ce jeton identifie une installation sur un appareil, et non une personne ; nous ne le téléversons sur aucun serveur nous appartenant et ne constituons aucune audience à partir de celui-ci. Les notifications de campagne sont envoyées à tous les utilisateurs (ou à un large segment), jamais à une personne en particulier.

Les notifications programmées par **les apps que vous créez** sont une chose distincte : il s'agit de rappels locaux délivrés par le système d'exploitation de votre appareil. Aucun serveur n'intervient et rien ne quitte votre appareil. Vous pouvez à tout moment révoquer l'autorisation de notification dans les réglages du système.

### Désactivation

Il n'existe actuellement aucun réglage dans l'application permettant de désactiver les statistiques d'utilisation ou les rapports de plantage. La désinstallation de Zeromade met fin à toute collecte. Si vous souhaitez que les données associées à votre installation soient supprimées, [contactez-nous](#contact) — consultez la section [Vos droits](#your-rights) ci-dessous pour savoir ce que nous pouvons et ne pouvons pas faire avec des données pseudonymes.

## Ce que nous ne collectons jamais

- Aucun nom, adresse e-mail, numéro de téléphone ni compte d'aucune sorte — il n'y a pas d'inscription.
- Aucune donnée de localisation précise, de contacts, de photos, de calendrier ou de microphone.
- Aucune image de la caméra, aucun son du micro ni aucune localisation provenant des apps que vous ajoutez : ils ne vont qu'à l'app que vous avez autorisée (voir [Caméra, micro et localisation](#camera-microphone-location)).
- Aucun contenu des apps que vous créez, des prompts que vous rédigez ou des données stockées par vos apps. Une app que vous partagez avec un lien nous parvient chiffrée : nous ne pouvons pas la lire (voir [Liens partagés](#shared-links)).
- Aucun identifiant publicitaire, aucun suivi entre apps ou entre sites, aucun réseau publicitaire.
- Nous ne vendons ni ne partageons d'informations personnelles, et nous n'utilisons pas vos données pour entraîner des modèles d'IA.

## Autres services, et quand ils sont utilisés

### Les assistants IA de votre choix

Zeromade peut transmettre un prompt de création d'app à un assistant conversationnel d'IA tiers que vous utilisez déjà (par exemple ChatGPT, Claude, Gemini, Perplexity, Copilot ou Poe) et vous permettre d'y recoller le résultat. Si vous utilisez ce processus, le prompt et tout code que vous partagez sont envoyés à ce service **par vous, via leur application**, conformément à **leurs** conditions d'utilisation et à **leur** politique de confidentialité. Nous n'exploitons ni ne contrôlons ces services, et nous ne recevons rien de leur part.

### Formulaire de commentaires

« Envoyer un commentaire » ouvre un formulaire Google Forms dans votre navigateur. Tout ce que vous y saisissez — y compris les coordonnées que vous choisissez de fournir — nous est transmis via Google Forms et est régi par la politique de confidentialité de Google. Veuillez ne pas y inclure de mots de passe ni de clés API.

### Explorer

Lorsque vous ouvrez Explorer, Zeromade télécharge la liste des apps prêtes à l'emploi depuis notre site web, **zerobeat.space**, au plus une fois par jour environ. Si vous affichez l'aperçu de l'une de ces apps ou l'ajoutez, Zeromade la télécharge également depuis ce site. Ces téléchargements ne contiennent aucun identifiant ni aucune information sur vous ou vos apps. Comme pour tout site web, notre hébergeur, Cloudflare, reçoit votre adresse IP afin de transmettre les fichiers.

### Liens partagés {#shared-links}

Lorsque vous partagez une app, vous choisissez entre créer un lien et envoyer un fichier. Si vous envoyez un fichier, rien n'est téléversé chez nous.

Si vous choisissez de **créer un lien**, Zeromade chiffre une copie de l'app sur votre appareil et la téléverse dans notre stockage sur **zerobeat.space**, géré par Cloudflare :

- **Ce qu'elle contient :** le code, le nom et l'icône de l'app. Les données que vous avez enregistrées dans l'app ne sont pas incluses, mais tout ce qui est écrit dans le code même de l'app l'est.
- **Qui peut l'ouvrir :** toute personne qui a le lien. La clé qui déchiffre l'app fait partie du lien et n'est jamais envoyée à notre serveur ; nous ne pouvons donc pas lire le fichier.
- **Combien de temps :** la copie est supprimée automatiquement au bout de 7 jours. Pour la faire supprimer plus tôt, [contactez-nous](#contact) en indiquant la partie du lien située avant le **#**.
- **Ce que nous recevons d'autre :** rien qui vous identifie. Cloudflare reçoit votre adresse IP pour transmettre le fichier, ainsi que celle de toute personne qui ouvre le lien. Elle peut aussi servir brièvement à limiter un trop grand nombre d'envois successifs.

Si quelqu'un nous signale une app partagée, son e-mail contient le lien complet ; nous pouvons alors ouvrir cette app pour la vérifier.

### Les apps que vous installez

Une app que vous créez ou importez s'exécute dans une vue web isolée (sandbox) et peut effectuer ses propres requêtes réseau si son code le prévoit. Zeromade ne surveille, ne relaie ni n'enregistre ce trafic — mais ne peut pas non plus s'en porter garant. Examinez le code provenant d'une IA ou d'un tiers avant de l'installer. Si vous autorisez une app à utiliser votre caméra, votre micro ou votre localisation, il en va de même pour ce qu'elle en fait — voir [Caméra, micro et localisation](#camera-microphone-location).

### Récapitulatif

| Service | Quand il est utilisé | Ce qu'il reçoit |
|---|---|---|
| Google Analytics for Firebase | En permanence, pendant le fonctionnement de l'application | Événements d'utilisation anonymes, contexte de l'appareil et de l'application, région approximative déduite de l'IP |
| Firebase Crashlytics | Lors d'un plantage ou d'une erreur interne | Trace d'appels, état de l'appareil, breadcrumbs du journal de l'application, identifiant d'installation |
| Firebase Cloud Messaging | Si vous autorisez les notifications | Un jeton d'enregistrement de l'appareil |
| zerobeat.space (hébergé par Cloudflare) | Lorsque vous ouvrez Explorer, ou affichez ou ajoutez une app téléchargée | Votre adresse IP et le fichier demandé |
| Liens partagés sur zerobeat.space (hébergé par Cloudflare) | Uniquement si vous créez un lien pour partager une app, ou en ouvrez un | L'app chiffrée et l'adresse IP de la personne qui crée ou ouvre le lien |
| Google Forms | Uniquement si vous envoyez un commentaire | Tout ce que vous écrivez dans le formulaire |
| Assistants IA externes | Uniquement si vous utilisez le processus avec l'IA | Tout ce que vous partagez vous-même avec eux |
| Google Play / Apple App Store | Installation et mise à jour de l'application | Régi par les politiques propres à Google et à Apple |

## Destination des données et durée de conservation

Les données d'utilisation et de plantage sont traitées par **Google LLC** en tant que prestataire de services, sur l'infrastructure de Google, qui peut inclure des serveurs situés en dehors de votre pays. Le traitement effectué par Google est décrit dans la [documentation de Firebase sur la confidentialité](https://firebase.google.com/support/privacy) et dans les [règles de confidentialité de Google](https://policies.google.com/privacy).

- Les données d'utilisation sont conservées pendant la durée définie dans notre projet Firebase, conformément à la durée de conservation par défaut de Google pour les données d'instance d'application.
- Les rapports de plantage sont conservés par Crashlytics pendant environ 90 jours.
- Les apps partagées avec un lien sont stockées par Cloudflare, éventuellement sur des serveurs situés en dehors de votre pays, et supprimées au bout de 7 jours.
- Des statistiques agrégées et non identifiantes peuvent être conservées plus longtemps.

Si vous résidez dans l'EEE ou au Royaume-Uni, la base légale de la collecte des données d'utilisation et de plantage anonymes est notre **intérêt légitime** à assurer la stabilité de Zeromade et à l'améliorer (art. 6(1)(f) RGPD). Lorsque vous créez un lien, nous stockons l'app chiffrée afin de fournir le partage que vous avez demandé (art. 6(1)(b) RGPD).

## Vos droits {#your-rights}

Selon votre lieu de résidence, vous pouvez disposer d'un droit d'accès, de rectification, d'effacement ou d'opposition au traitement de vos données personnelles, ainsi que du droit d'introduire une réclamation auprès de votre autorité de protection des données.

Veuillez noter que toutes les données décrites ci-dessus sont **pseudonymes** : elles sont associées à un identifiant d'installation aléatoire et nous n'avons aucun moyen de les relier à votre personne ; c'est pourquoi nous ne pouvons généralement pas retrouver « vos » données à partir d'une seule adresse e-mail. Si vous nous contactez en nous communiquant les détails de votre installation, nous ferons notre possible, et vous pouvez toujours mettre fin à toute collecte en désinstallant l'application.

## Protection de la vie privée des enfants

Zeromade ne s'adresse pas aux enfants de moins de 13 ans (ou de l'âge minimum équivalent dans votre pays), et nous ne collectons pas sciemment de données personnelles les concernant. Si vous pensez qu'un enfant nous a fourni des données personnelles, contactez-nous et nous supprimerons ce que nous pouvons.

## Modifications de la présente politique

Si les pratiques de Zeromade en matière de données changent, nous mettrons à jour la présente politique et sa date d'entrée en vigueur avant le déploiement de ce changement. Les modifications importantes seront également signalées dans les notes de version de l'application.

## Contact {#contact}

Pour toute question concernant la présente politique ou toute demande relative à la confidentialité : **1008hertz@gmail.com**, ou via notre [page d'assistance](support.fr.html).

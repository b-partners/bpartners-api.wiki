# Guide sur l'environnement preprod de BPartners 📒

## Création de compte 

Pour commencer, vous devez nous contacter à l'adresse lou@bpartners.app afin que nous puissions créer un utilisateur avec lequel vous allez créer votre compte.  

⚠️ Important ⚠️  
Vous n'avez besoin de nous contacter qu'en environment preprod étant donné que nous devons manuellement créer l'utilisateur dans cet environnement dû à certaines restrictions mais aussi qu'un utilisateur ne peut avoir qu'un seul compte.

## Onboarding

Rendez vous sur le site [https://dashboard-preprod.bpartners.app](https://dashboard-preprod.bpartners.app) et créez un compte en cliquant sur le lien : **Pas de compte ? C'est par ici**. Vous allez être redirigé vers une nouvelle interface.

Complétez le formulaire en fournissant les informations requises lors du processus d'onboarding. En particulier, veillez à bien fournir les documents qui prouvent l'identité de votre société. Une fois le processus terminé, vous allez être redirigé vers une page vous demandant votre numéro de téléphone.

## Finalisation de l'onboarding

Normalement, un message contenant un lien sera envoyés au numéro de téléphone que vous avez fournis durant l'onboarding. Vous devez configurer le code de sécurité à 6 chiffres qui vous sera demandés chaque fois que vous allez vous authentifier ou que vous allez effectuer des actions sensibles comme des virements. Vous pouvez également configurer une authentification biométrique (Touch ID, Face ID) une fois le code de sécurité confirmé, si votre téléphone le permet.

⚠️ Important ⚠️  
Toutefois, dans l'environnement preprod, vous devez renseigner uniquement le numéro de téléphone  **+33 6 48 49 21 13**. Notez c'est uniquement dû aux restrictions de l'environnement où les utilisateurs factices utilisent le même numéro que l'utilisateur principal / admin.
Sachez donc que vous n'aurez pas à configurer votre code si vous voulez être authentifié à la fin de l'onboarding mais aussi que vous devez utiliser le numéro de téléphone **+33 6 48 49 21 13** pour toutes les fois où un numéro est requis.

## Première connexion

Si vous avez utilisé un autre numéro que **+33 6 48 49 21 13**, vous ne serez pas authentifiés automatiquement. Ainsi, rendez-vous sur [https://dashboard-preprod.bpartners.app](https://dashboard-preprod.bpartners.app) et entrez le numéro **+33 6 48 49 21 13** puis connectez-vous. Vous allez être redirigé vers une page qui va demander un numéro de téléphone (**+33 6 48 49 21 13**) sauf si le numéro est déjà prérempli. Attendez quelques minutes et vous serez redirigés vers notre application.

Si vous avez renseigné le numéro **+33 6 48 49 21 13** durant le processus d'onboarding, vous devez directement être redirigés vers notre plateforme et y avoir accès.

Une fois connectée, nous allons vous demander d'approuver nos conditions générales d'utilisation, sans quoi vous n'aurez accès à aucune fonctionnalité de notre application.

Maintenant que c'est fait, vous pouvez configurer votre compte en attendant qu'il soit activé. En effet, il sera activé lorsque les documents fournis pour prouver l'identité de votre société ont été bien vérifiés. Cette vérification peut prendre jusqu'à un (1) jour après votre inscription. D'ici là, les fonctionnalités dont vous avez accès sont :
* Configuration du compte dans l'onglet `Mon compte`, 
* Consultation et ajout de client dans l'onglet `Mes clients`, 
* Consultation et ajout de produit dans l'onglet `Mes produits`
* Consultation des marketplaces dans l'onglet `Mes marketplace`.

⚠️ Important ⚠️  
Actuellement dans l'environnement preprod, tous les onglets qui donnent accès à toutes les fonctionnalités sont présents. Nous sommes en train de développer une solution à ce problème ainsi que le pop-up qui devrait afficher en permanence la situation actuelle de la vérification des documents légaux de votre société, tant que ceux-ci n'ont pas été validé.

## Configuration du compte

Vous pouvez configurer votre compte et consulter vos informations personnelles dans l'onglet `Mon compte`. 

Les configurations possibles sont : 
* Ajouter un logo à votre compte. Il sera utilisé automatiquement pour vos devis et factures.
* Changer les activités de votre société.

## Clients

Vous pouvez consulter la liste de vos clients et en ajouter dans l'onglet `Mes clients`.

Sachez qu'après avoir créé un client, un mail qui va demander à votre client de vérifier son identité va être envoyé automatiquement. Ce mail contient un lien que le client devra cliquer pour vérifier son identité.

⚠️ Important ⚠️  
Dans l'environnement preprod, l'objet du mail est "Amazon Web Services – Email Address Verification Request in region Europe (Paris)" et il est envoyé depuis l'adresse no-reply-aws@amazon.com. Sachez qu'une fois en prod, il y aura un mail personnalisé au nom de votre société qui sera envoyé.

## Produits

Vous pouvez consulter la liste de vos produits et en ajouter dans l'onglet `Mes produits`. 

Notez que ces produits seront utiles lors de la création de devis ou de facture.

## Marketplaces

Vous pouvez consulter la liste des marketplaces dans l'onglet `Mes marketplaces`. 

## Virements et transactions

❗️**Notez que pour pouvoir utiliser cette fonctionnalité, votre compte doit obligatoirement déjà être activé.**❗️

### Effectuer un nouveau virement

Utiliser l'onglet en bas à gauche `Aller sur Swan`. Vous allez être redirigés vers une nouvelle interface avec les informations de votre société et du votre compte (IBAN, BIC). Cliquez ensuite sur l'onglet `Virement` et suivez les démarches. Une fois terminée, revenez sur notre application [https://dashboard-preprod.bpartners.app](https://dashboard-preprod.bpartners.app) et remarquez qu'une nouvelle transaction est affichée dans la liste de vos transactions dans l'onglet `Mes transactions`.

### Recevoir un nouveau virement

On ne peut pas simuler la réception d'un nouveau virement directement depuis notre application. Il faut que vous nous contactiez par mail à l'adresse lou@bpartners.app et une fois effectuée, une nouvelle transaction sera affichée dans la liste de vos transactions dans l'onglet `Mes transactions`.

Notez qu'en environnement prod, une nouvelle transaction sera affichée dès que vous recevrez de l'argent. Toutefois, le montant sera ajouté à votre solde uniquement lorsque la transaction est effectuée.

⚠️ Important ⚠️  
Actuellement dans notre environnement preprod, nous sommes en train de résoudre quelques problèmes concernant l'affichage des transactions : 
* Le statut des transactions n'est pas encore affiché dynamiquement (en attente, effectuée)
* Le résumé graphique ne s'affiche pas pour les nouveaux comptes

## Devis et factures

❗️**Notez que pour pouvoir utiliser cette fonctionnalité, votre compte doit obligatoirement déjà être activé.**❗️

Pour créer un devis ou une facture, vous devez vous rendre dans l'onglet `Devis / factures`, ensuite suivez les démarches. 

## Authentification

Pour vous connecter, rendez vous sur [https://dashboard-preprod.bpartners.app](https://dashboard-preprod.bpartners.app) et utilisez le numéro **+33 6 48 49 21 13**. Vous allez être redirigé vers une page qui va demander un numéro de téléphone (**+33 6 48 49 21 13**) sauf si le numéro est déjà prérempli. Attendez quelques minutes et vous serez redirigés vers notre application.
 
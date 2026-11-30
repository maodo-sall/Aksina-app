# Aksina — contexte du projet (à lire en premier)

Propriétaire : Maodo Sall (Thiès, Sénégal). Il travaille uniquement depuis un iPhone, ne code pas lui-même et teste l'application sur son téléphone.
Réponds toujours en français, avec des explications simples, étape par étape. Dis « dossier » et non « dépôt ».

## Les deux applications
- **Aksina One** (dossier GitHub `Aksina-app`, site `aksina-app.vercel.app`) : application de commerce pour trois profils, Client, Vendeur et Livreur. Elle couvre le B2C (catalogue), le B2B (gros) et le Bazar (particuliers : vendre, échanger, donner).
- **Aksina Lepp Fepp** (dossier `aksina-lepp-fepp`, site `aksina-lepp-fepp.vercel.app`) : outil interne d'administration, réservé aux administrateurs.

Chacune est **un seul fichier `index.html`** (HTML + CSS + JavaScript) hébergé sur Vercel, qui se redéploie automatiquement à chaque modification de la branche `main`. Pas de framework, pas d'étape de compilation. Base de données et authentification : **Supabase**, projet « Aksina One », référence `yoqxqdrffihtampxrmqc`, région eu-central-1. Les deux applications utilisent la même base.

## Règles de travail
1. Livrer **un seul fichier final par site et un seul script SQL regroupé**, jamais un fichier par petite modification.
2. Quand Maodo demande quelque chose de concret et réalisable, le construire tout de suite.
3. Le travail est pensé pour le monde entier et pour de vraies équipes, jamais limité à une personne ni à quelques pays.
4. Après chaque modification, vérifier la syntaxe du JavaScript et le dire honnêtement s'il n'a pas pu être testé dans un vrai navigateur.
5. Ne jamais mettre de clé secrète dans `index.html` (le fichier est public). Une clé d'API Claude ne doit vivre que dans une fonction serveur Supabase.

## Ce qui existe
- Connexion par email ou par numéro de téléphone (le numéro est converti en pseudo-email `chiffres@aksina-app.vercel.app`). Un compte peut avoir jusqu'à 3 profils.
- Toutes les données sont liées au vrai `user_id` du compte, jamais au nom affiché.
- **One Seek AI** : si un produit est introuvable, une demande part aux vendeurs. Elle s'élargit de la zone au pays après 1 h, puis le client peut l'élargir au monde après 5 h (règle recalculée à l'ouverture des écrans, pas encore par une tâche serveur).
- Suivi GPS : position réelle du client et du livreur, distances, plusieurs commandes en même temps. Aucun service de carte payant.
- Prix affichés dans la monnaie du pays de celui qui regarde, avec un taux de change en direct. Le montant de référence est toujours converti en XOF (FCFA).
- Mécanisme interne de commissions séparées : colonnes `governance_circuit`, fonction `determinerCircuitGouvernance`. **Il doit rester totalement invisible pour les utilisateurs** et ne jamais porter de vocabulaire religieux dans le code, la base ou l'interface.
- Chaque ligne de panier devient sa propre commande, donc les commissions sont calculées ligne par ligne.
- Barre de recherche universelle (micro, caméra, photos, fichiers réservés au B2B), Bazar, B2B avec demandes, messagerie livreur/client/vendeur, remboursements, modération par signalement (tout est publié tout de suite, seul un signalement envoie vers la file de modération).
- Assistant IA par rôle, écrit ou vocal : moteur d'actions à règles (recherche, appels, messages, ventes, stock, missions, publication). Il ne génère pas encore de descriptions et ne reconnaît pas les photos : cela demande une clé API Claude et une fonction serveur.
- Lepp Fepp : tableau de bord avec fil d'activité en direct, rôles et permissions, modules Vendeurs, Clients, Livreurs, Commandes, Assistance, Modération, Accès. Les administrateurs sont listés dans `app_admins`.
- Mot de passe oublié : demandes dans `app_reset_requests`, traitées dans l'Assistance de Lepp Fepp via la fonction SQL `admin_reset_password`.

## Problème connu côté Supabase (novembre 2026)
Le service d'authentification attend la colonne `auth.one_time_tokens.expires_at` (migration `20260831180000_add_expires_at_to_one_time_tokens`) qui manque dans la base. Les emails de confirmation et de réinitialisation ne peuvent donc pas fonctionner. Un message au support Supabase est à envoyer. Le drapeau `RESET_PAR_EMAIL_ACTIF` dans les deux fichiers est à `false` : le passer à `true` quand Supabase aura corrigé.

## Reste à faire
- Clé API Claude + fonction serveur Supabase : descriptions automatiques de produits, reconnaissance de produits par photo.
- Paiement réel (agrégateur type PayDunya ou CinetPay), notifications push, tâches programmées (bilans annuels, messages du vendredi).
- Traduction de tous les écrans (seule la barre de navigation est traduite), monnaie de chaque pays.
- Passer Supabase en plan Pro (25 $/mois) pour éviter la mise en pause après 7 jours sans activité.
- Sécurité : les règles d'accès aux tables sont encore ouvertes (`using (true)`). À refermer avec de vraies règles RLS avant un vrai lancement.

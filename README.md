# Mon Petit Cap : guide simple

## Voir le site sur votre ordinateur
Décompressez le dossier et double-cliquez sur `index.html` (internet nécessaire pour les photos).

## Modifier
Tout est dans `js/data.js` (ouvrez-le avec le Bloc-notes ou TextEdit en texte brut).
- Contacts : bloc `contact`
- Budgets, durées, étapes, activités : bloc `circuits`
- Nouveau pays ou région : bloc `pays`
- Nouveau circuit : copiez un bloc `{ ... },` entier, changez `id` (sans espace ni accent) et `region`
- Photo à vous : déposez-la dans `assets/images/` (moins de 400 Ko), puis `fichier: "assets/images/ma-photo.jpg"`
Si la page devient vide après une modification : une virgule ou un guillemet manque. Annulez.
Les couleurs sont en haut de `css/style.css`. Les textes d'accueil et de prestations sont dans les fichiers .html.

## Publier gratuitement (GitHub Pages)
1. Créez un compte sur github.com.
2. « New repository », nom `mon-petit-cap`, visibilité Public.
3. « uploading an existing file » : glissez le CONTENU du dossier (index.html à la racine), puis « Commit changes ».
4. Settings > Pages > Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
5. Après quelques minutes : https://VOTRE-PSEUDO.github.io/mon-petit-cap/

## Formulaire de contact
Sans réglage, le visiteur peut copier sa demande. Avec `email`, sa messagerie s'ouvre préremplie (il doit appuyer sur Envoyer).
Avec `whatsapp`, un message prérempli s'ouvre. Pour un envoi direct depuis le site, créez un compte sur un service
de formulaire (ex. formspree.io, offre gratuite avec quota à vérifier) et collez son adresse dans `formulaire`.
Une adresse écrite dans le site est visible de tous : utilisez une adresse dédiée.

## Carnets (dans le dossier carnets)
Dans Canva, importez un fichier .pptx. Vérifiez les polices (Playfair Display, Questrial).
Photo : supprimez le rectangle bleu clair et son texte, ajoutez l'image, puis « Position > à l'arrière » : la vague passe devant.
Nouvelle page : dupliquez une mise en page. Les barres du budget sont des formes : ajustez leur longueur à la main,
et recalculez les totaux (ils ne sont pas automatiques).

## Offres flash
Dans `js/data.js`, liste `offres`. Copiez un exemple, supprimez `exemple: true`, mettez le prix constaté par personne, la date du constat (`observe`) et la date de fin (`expire`, format 2027-01-08). L'offre disparaît seule après cette date. Attention : une offre avec vols et hébergement proposée à un prix peut relever de la vente réglementée de voyages : faites-le vérifier avant de publier.

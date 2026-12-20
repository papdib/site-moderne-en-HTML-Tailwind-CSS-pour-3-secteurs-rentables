# Trois sites vitrines — dentaire, immobilier, restaurant

Site statique responsive en HTML et Tailwind CSS, avec trois démonstrations autonomes :

- `index.html` : page d’accueil reliant les trois sites.
- `dentaire/index.html` : cabinet dentaire fictif (soins, équipe, avis, demande de rendez-vous).
- `immobilier/index.html` : agence immobilière fictive (biens filtrables, quartiers, méthode, estimation).
- `restaurant/index.html` : restaurant fictif (carte filtrable, salle, horaires, réservation).

Les textes, adresses, téléphones, tarifs et avis sont fictifs : remplacez-les par les informations réelles du client avant publication.

## Déploiement

Aucun build n’est nécessaire. Déployez le contenu de ce dossier tel quel :

- **Netlify / Vercel / GitHub Pages** : dossier publié = ce dossier, page d’entrée = `index.html`.
- Les pages utilisent Tailwind via CDN et des images distantes (Unsplash) : vérifiez que le domaine de production autorise ces ressources ou remplacez-les par des visuels hébergés.
- Les formulaires affichent une confirmation côté navigateur sans backend. Pour une mise en production réelle, connectez-les à un service de formulaire ou à une API.
- Après déploiement, mettez à jour `robots.txt` avec votre domaine si vous ajoutez un `sitemap.xml`.

## Aperçu local

Ouvrez `index.html` dans un navigateur, ou servez le dossier avec un serveur statique.

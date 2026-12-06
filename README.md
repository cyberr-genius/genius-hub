# Genius Hub

**Genius Hub** est une application web conçue pour centraliser et filtrer des opportunités académiques et professionnelles financées (stages, bourses d'études, sommets de la jeunesse) et accompagner les candidats grâce à un assistant propulsé par l'IA.

**Accéder à l'application en ligne :** https://cyberr-genius.github.io/genius-hub/

---

## Fonctionnalités principales

* **Exploration et filtrage d'opportunités :** Recherche et tri des stages financés, bourses d'études et programmes internationaux selon le profil, la région ou le type de financement.
* **Assistant IA (Google Gemini) :** Analyse d'éligibilité, conseils personnalisés et aide à la préparation des candidatures directement dans l'interface.
* **Sauvegarde locale (`localStorage`) :** Les opportunités sauvegardées, préférences et paramètres restent enregistrés localement dans le navigateur de l'utilisateur, sans base de données externe.
* **Sécurité « Bring Your Own Key » (BYOK) :** Aucune clé API n'est stockée dans le code source ; chaque utilisateur renseigne sa propre clé Gemini dans l'application.

---

## Guide d'utilisation 

Aucune installation ni connaissance technique n'est requise pour utiliser Genius Hub :

1. **Ouvrir l'application :** Rends-toi sur https://cyberr-genius.github.io/genius-hub/ depuis ton navigateur .
2. **Configurer sa clé API Gemini :**
   * Récupère une clé gratuite sur https://aistudio.google.com/.
   * Ouvre la section **Paramètres / Clé API** dans Genius Hub, colle ta clé et enregistre-la (elle reste  dans le `localStorage` de ton navigateur).
3. **Rechercher et sauvegarder :** Utilise la barre de recherche et les filtres par catégorie pour trouver des opportunités et ajoute-les à tes favoris pour suivre leurs dates limites.



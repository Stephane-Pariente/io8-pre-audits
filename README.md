# IO8 · pré-audits privés

Données publiques des registres d'hébergements touristiques et code des pages privées de pré-audit IO8.

- `d/<code>.txt` : un fichier par commune (Portugal : Registo Nacional dos Empreendimentos Turísticos, Turismo de Portugal ; France : Atout France, hébergements classés, localisation Base Adresse Nationale), consultés le 6 décembre 2026. `all.txt` : toutes les communes. `index.json` : liste des communes. `hotels.txt` : ancien format (Lisbonne, Paris), conservé pour compatibilité.
- `core.js` : code commun des pages de pré-audit.

- Europe (à partir du 6 décembre 2026) : `d/<iso>_<localité>.txt`, `c/<iso>.txt` (un fichier par pays pour la carte), `c/index.json`. Sources : fichiers par pays de la page Notion « Registres publics d'hôtels · par pays » (registres officiels quand ils existent, sinon OpenStreetMap, licence ODbL) ; la source de chaque ligne de registre est citée dans le fichier de la localité (lignes `#clé|source`, colonne 11 = clé). Coordonnées : OpenStreetMap (Overpass) ; aucune position inventée.

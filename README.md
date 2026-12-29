# Généalogie Rallion

L'arbre des ancêtres de Paul-Henri Rallion : Montendre, en Charente-Maritime, la Gironde, La Grimaudière, dans la Vienne, Marnes, dans les Deux-Sèvres, Duilhac-sous-Peyrepertuse et Padern, dans l'Aude.

- `index.html` : la page, en ligne sur la page GitHub du dépôt. Les vues : le récit, qui s'ouvre en premier, l'arbre, les personnes, la carte, les faits, les journaux, les documents (actes, recensements, fiches militaires), et ce qui reste à trouver. Une vue sans contenu ne s'affiche pas dans le menu, sauf les journaux.
- `arbre-rallion.json` : toutes les personnes, avec leur numéro Sosa (1 pour Paul-Henri, le père de n est 2n, sa mère 2n+1), les documents (clé `actes`), les faits avec leur `lien`, les articles de journaux et les pistes.
- `recit.json` : les pages du récit, avec pour chacune son texte, son image, ses sources et les personnes de l'arbre. `@total`, `@acte` et `@arbre` sont remplacés par les nombres de l'arbre. `recit/` : les images du récit. Les photos viennent de Wikimedia Commons, avec leur auteur et leur licence. Les dessins sont faits par une intelligence artificielle et la page le dit.
- `actes/` : les images des documents, avec leur provenance et leur cote dans la clé `credit`. Celles de l'Aude, de la Vienne et des Deux-Sèvres sont sous Licence ouverte 2.0. `journaux/` : les images des articles.

Le champ `preuve` d'une personne dit d'où vient le lien : `acte` (lu dans un acte), `officiel` (fichier de l'INSEE), `famille` (dit par la famille), `recoupe` (probable, pas prouvé), `arbre` (arbre d'un amateur, non vérifié).

Ce dépôt est public : aucune date, adresse ni image sur une personne vivante.

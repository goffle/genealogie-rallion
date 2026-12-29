# Généalogie Rallion

L'arbre des ancêtres de Paul-Henri Rallion : Montendre, en Charente-Maritime, la Gironde, La Grimaudière, dans la Vienne, Marnes, dans les Deux-Sèvres, Duilhac-sous-Peyrepertuse et Padern, dans l'Aude.

- `index.html` : la page, en ligne sur la page GitHub du dépôt. Les vues : le récit, qui s'ouvre en premier, l'arbre, les personnes, la carte, les faits, les journaux, les documents (actes, recensements, fiches militaires), et ce qui reste à trouver. Une vue sans contenu ne s'affiche pas dans le menu, sauf les journaux.
- `arbre-rallion.json` : toutes les personnes, avec leur numéro Sosa (1 pour Paul-Henri, le père de n est 2n, sa mère 2n+1), les documents (clé `actes`), les faits, les articles de journaux et les pistes.
- `recit.json` : une seule histoire suivie, en chapitres. Dans un texte, `[mots](cle)` relie un passage au fait qui porte cette `cle` : la page ouvre le fait, et le fait ramène au passage.
- Chaque fait a une `cle`, une `image`, une `legende` et, quand il y en a, un `credit` et un `credit_url`. L'image est d'abord celle de l'acte, dans `actes/`. Sinon, c'est une photo ou un dessin de `recit/`. Les photos viennent de Wikimedia Commons, avec leur auteur et leur licence. Les dessins sont faits par une intelligence artificielle et la légende le dit. Un fait sans image s'affiche en texte seul.
- `actes/` : les images des documents, avec leur provenance et leur cote dans la clé `credit`. Celles de l'Aude, de la Vienne et des Deux-Sèvres sont sous Licence ouverte 2.0. `journaux/` : les images des articles.

La `confiance` d'un fait est un entier de 0 à 100, indépendant du lien de famille. C'est une estimation, jugée fait par fait, jamais par un script. Elle suit la partie la plus faible du fait :

- 95 à 99 : écrit en clair dans un acte lu. Jamais 100.
- 80 à 94 : lu dans l'acte, mais un mot est difficile à lire ou un détail vient d'un second document.
- 60 à 79 : déduit en rapprochant plusieurs documents.
- 30 à 59 : vient d'un relevé, d'un index ou de l'arbre de quelqu'un, ou document pas rouvert.
- Moins de 30 : simple hypothèse, ou source introuvable.

`pourquoi` dit en une phrase ce qui fait monter ou baisser le pourcentage. `sources` est la liste des documents : `document`, `date` (`1830-03-01`, `1849-11`, `1926`, ou `1893/1901` pour une période), `archives`, `lien`, `passage`. Le `passage` recopie les mots du document qui ont été relus, avec `[…]` pour ce qui est sauté. Pour un journal, un fichier ou un site récent, il commence par « Où regarder » et ne recopie rien. Un champ inconnu est omis.

Le champ `preuve` d'une personne dit d'où vient le lien : `acte` (lu dans un acte), `officiel` (fichier de l'INSEE), `famille` (dit par la famille), `recoupe` (probable, pas prouvé), `arbre` (arbre d'un amateur, non vérifié).

Ce dépôt est public : aucune date, adresse ni image sur une personne vivante.

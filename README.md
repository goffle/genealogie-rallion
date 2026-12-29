# Généalogie Rallion

L'arbre des ancêtres de Paul-Henri Rallion : Montendre, en Charente-Maritime, la Gironde, La Grimaudière, dans la Vienne, Marnes, dans les Deux-Sèvres, Duilhac-sous-Peyrepertuse et Padern, dans l'Aude.

- `index.html` : la page, en ligne sur la page GitHub du dépôt. Les vues : le récit, qui s'ouvre en premier, l'arbre, les personnes, la carte, les faits, les journaux, les documents (actes, recensements, fiches militaires), et ce qui reste à trouver. Une vue sans contenu ne s'affiche pas dans le menu, sauf les journaux.
- `arbre-rallion.json` : toutes les personnes, avec leur numéro Sosa (1 pour Paul-Henri, le père de n est 2n, sa mère 2n+1), les documents (clé `actes`), les faits, les articles de journaux et les pistes.
- `recit.json` : une seule histoire suivie, en chapitres. Dans un texte, `[mots](cle)` relie un passage au fait qui porte cette `cle` : la page ouvre le fait, et le fait ramène au passage.
- Chaque fait a une `cle`, une `image`, une `legende` et, quand il y en a, un `credit` et un `credit_url`. L'image est d'abord celle de l'acte, dans `actes/`. Sinon, c'est une photo ou un dessin de `recit/`. Les photos viennent de Wikimedia Commons, avec leur auteur et leur licence. Les dessins sont faits par une intelligence artificielle et la légende le dit. Un fait sans image s'affiche en texte seul.
- `actes/` : les images des documents, avec leur provenance et leur cote dans la clé `credit`. Celles de l'Aude, de la Vienne et des Deux-Sèvres sont sous Licence ouverte 2.0. `journaux/` : les images des articles.

La `confiance` d'un fait dit s'il est vrai, indépendamment du lien de famille : `sur` (écrit dans un document d'époque ou officiel qui a été lu), `probable` (déduit de plusieurs documents), `a_verifier` (relevé, index, transcription automatique ou arbre d'amateur, ou document pas relu). Ses `sources` sont la liste des documents : `document`, `date`, `archives`, `lien`. Un champ inconnu est omis.

Le champ `preuve` d'une personne dit d'où vient le lien : `acte` (lu dans un acte), `officiel` (fichier de l'INSEE), `famille` (dit par la famille), `recoupe` (probable, pas prouvé), `arbre` (arbre d'un amateur, non vérifié).

Ce dépôt est public : aucune date, adresse ni image sur une personne vivante.

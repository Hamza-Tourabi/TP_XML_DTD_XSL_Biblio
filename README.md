# TP XML — Bibliothèque (Biblio)

## Objectif

Modéliser le catalogue d'une bibliothèque en XML. Cette partie définit sa structure avec une DTD et un schéma XSD, fournit deux documents XML valides, puis transforme les données en un tableau HTML avec XSLT.

## Arborescence XML

```text
bibliotheque
└── livre [isbn, annee] +
    ├── titre
    ├── auteurs
    │   └── auteur [id] +
    │       ├── nom
    │       └── prenom
    ├── editeur
    └── prix [devise]
```

Chaque `livre` possède un ISBN, une année, un titre, un ou plusieurs auteurs, un éditeur et un prix. L'attribut `devise` accepte `MAD`, `EUR` ou `USD`.

## Fichiers

| Fichier | Rôle |
|---|---|
| [`arbre.txt`](arbre.txt) | Représentation textuelle de l'arbre XML |
| [`arbre.svg`](arbre.svg) | Représentation graphique de l'arbre XML |
| [`biblio.dtd`](biblio.dtd) | Définition DTD de la bibliothèque |
| [`biblio_dtd.xml`](biblio_dtd.xml) | Exemple XML lié à la DTD |
| [`biblio.xsd`](biblio.xsd) | Schéma XML avec contraintes de type |
| [`biblio_xsd.xml`](biblio_xsd.xml) | Exemple XML lié au schéma XSD |
| [`biblio_html.xsl`](biblio_html.xsl) | Transformation XSLT vers HTML |
| [`biblio.html`](biblio.html) | Résultat HTML déjà généré |

## Fonctionnalités et résultat

- catalogue contenant plusieurs livres ;
- un ou plusieurs auteurs par livre ;
- identifiant XML unique pour chaque auteur ;
- contrôle du format de l'ISBN et de l'année dans le XSD ;
- prix décimal avec devise contrôlée ;
- affichage HTML de l'ISBN, du titre, des auteurs, de l'éditeur, de l'année et du prix.

## Ouvrir la partie

- Ouvrir [`biblio.html`](biblio.html) dans un navigateur pour consulter directement le catalogue.
- Ouvrir [`arbre.svg`](arbre.svg) dans un navigateur pour voir l'arborescence graphique.
- Ouvrir `biblio_dtd.xml` ou `biblio_xsd.xml` dans un éditeur XML pour étudier les documents sources.

## Tester

Depuis ce dossier :

```bash
xmllint --noout --valid biblio_dtd.xml
xmllint --noout --schema biblio.xsd biblio_xsd.xml
xsltproc biblio_html.xsl biblio_dtd.xml > biblio_test.html
```

Ouvrir ensuite `biblio_test.html` dans un navigateur. Les commandes nécessitent `xmllint` et `xsltproc` (paquet `libxml2-utils` et, selon le système, paquet `xsltproc`).

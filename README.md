# Organisation — le profil public de ResonLab

Ce dépôt est celui qui s'appelle **`.github`** sur GitHub. Il ne contient pas de
code : GitHub y cherche un seul fichier, `profile/README.md`, et l'affiche en
haut de la page <https://github.com/ResonLab>.

C'est la première chose que voit quelqu'un qui arrive sur l'organisation.

```
profile/README.md   ← la page d'accueil de l'organisation
```

## Pourquoi le dossier local ne porte pas le même nom

Le dépôt s'appelle `.github`. Un dossier qui commence par un point est masqué
sous Windows et ignoré par la plupart des outils — on ne le retrouve pas, on
l'édite mal. Le dossier local s'appelle donc `Organisation/`, et c'est le
`remote` qui fait le lien.

## Ce qu'il faut savoir avant de le modifier

**Les logos sont chargés depuis le site**, pas depuis ce dépôt :
`https://resonlab.github.io/logos/*.svg`. GitHub bloque les SVG servis depuis
`raw.githubusercontent.com`, mais accepte ceux de GitHub Pages. Si les logos
disparaissent de la page de l'organisation, c'est que le site est tombé, pas ce
fichier.

**Le README est bilingue, français puis anglais**, comme le reste de la maison.
Modifier un côté sans l'autre laisse la moitié des lecteurs sur une version
périmée.

**Aucune promesse de conformité.** Le texte dit ce que les applications font et
ce qu'elles ne font pas. C'est la même règle que dans les applications
elles-mêmes : voir [../LISEZ-MOI.md](../LISEZ-MOI.md).

## Publier une modification

```bash
cd Organisation
git add -A && git commit -m "..." && git push
```

La page de l'organisation se met à jour tout de suite.

# LeGerme · Contrat scientifique

**2155. Les robots construisent la station. Les rapports arrivent en retard.** Quand Mira Sen prend le relais, le laboratoire doit devenir habitable et opérationnel.

[Accéder au playtest 01 et à ses instructions](https://github.com/ThomasValbret/LeGerme/tree/lh-germes-playtest-01#readme)

Le prototype se trouve sur la branche `lh-germes-playtest-01`. Cette page sur `main` sert de point d’entrée.

## Essayer le jeu

Avec Git et Python 3.11 ou plus récent, depuis un dossier qui ne contient pas encore de répertoire `LeGerme` :

```sh
git clone --branch lh-germes-playtest-01 --single-branch https://github.com/ThomasValbret/LeGerme.git
cd LeGerme
python -S -m germe --seed germe-2155 --save partie.sqlite
```

Le navigateur s’ouvre sur la partie locale. Pour reprendre, relance la dernière commande dans le même dossier. Pour une nouvelle station, choisis un autre nom de fichier de sauvegarde.

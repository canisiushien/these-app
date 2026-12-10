# these-app
Regroupe toutes les sources des applications (plateformes &amp; utilitaires) mises en place dans le cadre de la these de Canisius

Bonne pratique : un commit par module

Évitez de mélanger plusieurs projets dans un même commit, pour garder un historique lisible :

git add adoblock/ux-adoblock/
git commit -m "dapp-adoblock: ajout du garde-fou réseau"

git add depj/contracts/
git commit -m "dapp-depj: contrat EvidenceRegistry"

git push

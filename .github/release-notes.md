Finaryx 0.2.2 bêta : correction de la fourchette de prévision. Vos données restent sur votre ordinateur : aucune requête réseau, aucune télémétrie.

Finaryx est en version bêta : tout fonctionne, mais l’application évolue encore et des défauts peuvent subsister. Faites des sauvegardes régulières (menu principal › Exporter les données).

- La fourchette de la page Prévisions était trop étroite dans la 0.2.1 bêta (environ 1,7 fois à 4 mois avec 6 mois d’historique) : elle était mesurée sur les mois mêmes qui servent au calcul, ce qui en réduisait la largeur à tort. Elle est corrigée ; elle ne se resserre plus que si vos mois se compensent réellement (un mois chargé suivi d’un mois plus calme).
- Le solde prévu, les dépenses et les revenus prévus ne changent pas.

Installation : téléchargez l’un des deux fichiers ci-dessous (ajoutés automatiquement quelques minutes après la publication).

- Flatpak : `flatpak install --user finaryx.flatpak`
- Snap : `sudo snap install --dangerous finaryx.snap` (`--dangerous` car le fichier ne vient pas du Snap Store et n’est donc pas signé). Le snap n’a pas accès au réseau.

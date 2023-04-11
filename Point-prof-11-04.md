* Mise à jour du schéma hardware
 
* Régulateurs à découplage à la place des LDOs 3,3 V et 7,4 V

* **Accéléromètre MPU6050 :** 
> Aller voir la ref
> > prévoir un connecteur 8 pins sur le PCB

* UART : TX et RX. Il n'y a pas d'horloge, on définit la fréquence.

* Faire les alims --> trouver les bons régulateurs (voir sur page moodle des autres projets)

* Lister tous les connecteurs entrée / sortie

* Ajouter un interrupteur pour la batterie

* FB = feeback sur le régulateur doit rester à 1,25 V (voir schéma page 9/18 datasheet)
--> il faut changer les valeurs des 2 résistances à côté du FB pour avoir en sortie 7,4 V et 3,3 V ("pont div de tension")

* Essayer de prévoir les dates délais sur le Gantt

* µP : 3,3 V --> on va utiliser un STM 32 --> voir avec le stock de M. Papazoglou

* Batterie : 11,1 V

* Notre dragster n'est pas sûr d'aller droit --> va nécessiter un asservissement sur le servo-moteur de la roue avant

* Servo moteur : XL-320 7,4 V

* On va devoir générer une PWM

* On va devoir communiquer en UART

Une communication UART est par définition asynchrone, c'est-à-dire que l'émetteur et le récepteur ne partagent pas la même horloge et donc qu'elles peuvent dérivées l'une par rapport à l'autre.

* Question de l'impact sur l'environnement ? Recharge batterie, matériaux composants (plastique par exemple)...

Deze pagina gaat over de aansturing van de robotarm met coördinaten, in
tegenstelling tot directe aansturing van de motoren.

Ik raad aan de coördinaten als (Xpos, Ypos, Yrot) te geven. Dwz. een positie op
een XY vlak met een bepaalde rotatie om de Y-as. De Y-as is de as die vanaf de
grond recht naar boven steekt -> de bijbehorende motor draait de gehele arm.
Op deze manier kan je de Y-rotatie compleet buiten beschouwing laten voor
berekeningen met de andere twee XY motoren.

De arm bestaat uit twee delen. het stuk van de basis tot halverwege de arm
noemen we `arm1`. Het stuk van halverwege de arm tot de hand noemen we `arm2`.

De arm heeft twee draaibare gewrichten die van de XY motoren afhankelijk zijn:
- joint1, op de basis, bepaalt de helling van arm1
- joint2, tussen arm1 en arm2, bepaalt de helling van arm2

Schema'tje:

```
               arm2
                |
                v

 joint2 -->   O-------<   <-- hand
             /
            /  <-- arm1
           /
          O   <-- joint1
        |00 | <-- motoren joint1/joint2 (voor XY positie)
        |<0>| <-- motor Y-rotatie
       ___^___
```

Draaiing van de motor van joint1 (dwz. de motor op de basis die arm1 beïnvloedt)
verandert de helling van arm1 ten opzichte van de grond.

Draaing van de motor van joint2 (dwz. de motor op de basis die arm2 beïnvloedt)
verandert de helling van arm2 ten opzichte van de grond.

De helling van arm2 ten opzichte van de grond is compleet onafhankelijk van de draaiing van de eerste motor + de helling van arm1.

Voor de duidelijkheid: Dit is het effect van een beweging van motor 1:

```
        O-------<             
       /                        
      /                         _-O-------<
     /              -->      _--       
    O                      O-           
  |00 |                  |00 |          
  |<0>|                  |<0>|          
 ___^___                ___^___
```

Dit is het effect van een beweging van motor 2:

```
        O-------<              O
       /                      / \       
      /                      /   \      
     /              -->     /     \     
    O                      O       <    
  |00 |                  |00 |          
  |<0>|                  |<0>|          
 ___^___                ___^___
```

De draaiingen van joint1 en joint2 (welke rechtstreeks naar rotaties van motor1
en motor2 kunnen worden vertaald) kunnen als volgt bepaald worden met een
gegeven positie op het XY-vlak:

We maken een driehoek met arm1, arm2 en de rechtstreekse lijn van de basis naar
de bestemming als zijden. De 3 zijden zijn bekend, daarmee kunnen we de hoeken
van de driehoek berekenen. Uit de hoek in de basis haal je de rotatie van joint1, uit de hoek tussen arm1 en arm2 haal je de rotatie van joint2.

Zie het perl script `coordinates-prototype.pl` op de `feat-roboarm-coordinates`
branch voor referentie (subroutine `arm_move`).

Hier een uitgewerkt voorbeeld:

Lengte arm1:
 `A1 = 18.5`  (schattingen)

Lengte arm2:
 `A2 = 20`

Gewenste positie hand:
 `P = (10,20)`

Afstand gewenste positie hand tot basis:
 `D = sqrt(Px^2 + Py^2) = 22.36`

Helling gewenste positie t.o.v. grond: (NB: Let op radialen / graden)
 `H = atan(Py / Px) = 1.11 (63°)`

Rotatie joint1:
 `R1 = acos((A1^2 + D^2 - A2^2) / (2 * A1 * D)) + H = 121.1°`

Rotatie joint2:
 `R2 = R1 - pi + acos((A1^2 + A2^2 - D^2 ) / (2 * A1 * A2)) = 15.8°`


Los daarvan: De positie van joint2 kan bepaald worden als volgt:

Positie joint2:
 `J2 = (A1 * cos(R1), A1 * sin(R1)) = (-9.6, 15.8)`

De positie van de hand kan bepaald worden als volgt:

Positie hand:
 `P = (J2x + A2 * cos(R2), J2y + A2 * sin(R2)) = (10.0, 20.0)`


Voorbeeldsessie in python3:

```python
# Inverse kinematics.

from math import *
A1 = 18.5
A2 = 20
P = (10,20)
D = sqrt(P[0]**2 + P[1]**2)
H = atan(P[1] / P[0])
R1 = acos((A1**2 + D**2 - A2**2) / (2 * A1 * D)) + H
R2 = R1 - pi + acos((A1**2 + A2**2 - D**2) / ( 2 * A1 * A2 ))

# Forward kinematics.

J2 = (A1 * cos(R1), A1 * sin(R1))
P = (J2[0] + A2 * cos(R2), J2[1] + A2 * sin(R2))
```

-> P is nu gelijk aan de P die in het begin was ingesteld.

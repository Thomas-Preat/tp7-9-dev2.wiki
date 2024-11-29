[unit_tests.xlsx](https://github.com/user-attachments/files/17939353/unit_tests.xlsx)\


[video de validation](https://youtu.be/NprxXNfap6k)

Tp 9

---PREMIERS TESTS---
5 tests lances, 5 rates, qq erreurs a prendre en compte


---DEUXIEMES TESTS---
Erreur dans la facon de rechercher une correction avec les tests unitaires
Principalement faits sous la forme (result.denominator, x) et (result.numerator, x)
Corriges pour etre sous la forme (result, x)

Reste le probleme des fractions adjacentes, ne prend pas en compte 1/2 comme fraction adjacente

---TROISIEMES TESTS---
Apres de nombreux changements et verifications, les fractions n'etaient pas correctement simplifiee, tous les tests passent maintenant
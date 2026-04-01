# LAB-17-Cracker-OWASP-Uncrackable-Android-Level-3
Étape 1 : Analyse de la couche Java

L’analyse du code Java à l’aide de JADX a montré que l’application délègue la vérification principale à une bibliothèque native en C/C++.

Dans la classe MainActivity, on retrouve une chaîne statique nommée xorkey ayant pour valeur :

pizzapizzapizzapizzapizz

Cette clé est ensuite transmise à la méthode native init().
<img width="1488" height="747" alt="image" src="https://github.com/user-attachments/assets/3893d45f-6d27-4c91-86e0-ec73c779efad" />

Étape 2 : Identification de la logique de vérification native

La bibliothèque native libfoo.so a été extraite puis chargée dans Ghidra pour une analyse plus approfondie.

L’examen du code a permis d’identifier la fonction JNI exportée :

Java_sg_vantagepoint_uncrackable3_CodeCheck_bar
<img width="1489" height="748" alt="image" src="https://github.com/user-attachments/assets/980a77f5-9688-4f55-8134-c94830efb45b" />

Cette fonction contient la boucle principale de validation utilisée par l’application.
<img width="1249" height="617" alt="image" src="https://github.com/user-attachments/assets/c32d897a-2c1d-490e-ae0f-e48d02cf9f2b" />

Étape 3 : Contournement de l’obfuscation

La fonction FUN_001012c0 est responsable du remplissage du buffer local_48.

Même si cette fonction est fortement obfusquée, notamment par l’utilisation de fausses allocations mémoire et d’un flux de contrôle trompeur, l’analyse de sa partie finale permet d’isoler le véritable payload utilisé dans la vérification.

<img width="1171" height="311" alt="image" src="https://github.com/user-attachments/assets/e32e932b-e8c2-4223-bb7e-c7dcb4d5f03b" />

Étape 4 : Correction de l’endianness

L’application s’exécute sur une architecture ARM, qui stocke les données en mémoire au format Little Endian.
Ainsi, les entiers 64 bits extraits depuis Ghidra doivent être réordonnés en inversant les octets de chaque bloc afin d’obtenir les bonnes valeurs.

Conversion effectuée :

0x1549170f1311081d → 1d0811130f174915
0x15131d5a1903000d → 0d0003195a1d1315
0x14130817005a0e08 → 080e5a0017081314

Le payload chiffré final obtenu est donc :

1d0811130f1749150d0003195a1d1315080e5a0017081314

Étape 5 : Déchiffrement du flag

À partir de la clé récupérée dans la couche Java et du payload hexadécimal corrigé, le secret a été déchiffré de manière statique à l’aide de CyberChef.

La procédure suivie a été la suivante :

conversion de la valeur hexadécimale avec l’opération From Hex ;
application d’une opération XOR avec la clé UTF-8 :

pizzapizzapizzapizzapizz

Le résultat obtenu révèle le flag final :

making owasp great again

<img width="1600" height="742" alt="image" src="https://github.com/user-attachments/assets/b66e881d-77ee-4363-8ad4-8940e9703537" />
Étape 6 : Test du code récupéré

Après identification et déchiffrement du secret, le code obtenu a été testé dans l’application afin de valider le résultat de l’analyse.
Cette étape a permis de confirmer que la chaîne extraite correspond bien à la valeur attendue par le mécanisme de vérification.
<img width="420" height="848" alt="image" src="https://github.com/user-attachments/assets/9cc79a06-0159-4348-ac92-2de99587886c" />


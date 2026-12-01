# Prompt Master Criades V7.5.4.1

Correcció de compatibilitat d'importació `.rivalta` a iPhone/iPad.

## Canvi principal
El selector de fitxers Rivalta ja no utilitza l'atribut HTML `accept` amb `.rivalta`/`application/zip`, perquè iOS pot mostrar aquests fitxers en gris i impedir seleccionar-los. Ara el selector permet escollir qualsevol fitxer i l'app valida internament que el contingut sigui un perfil Rivalta compatible.

La resta de funcionalitats de V7.5.4 es mantenen.

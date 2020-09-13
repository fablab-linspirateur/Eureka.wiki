# Topics MQTT

| type | topic | payload | source | abonnés | description | commentaire |
|---|---|---|---|---|---|---|
| scan | scanner/{code_barre} | {c} | scanner | sequenceur |  topic envoyé dès qu'une douchette scan un code barre | {code_barre} = code barre scanné contenant l'identifiant du composé , {c} = couleur |
| recherche | search/{id} | {c} | sequenceur | rayonnage | topic envoyé pour rechercher un composant dans les rayonnages | {id} = identifiant du composant recherché , {c} = couleur |
| fin | end | {c} | scanner | rayonnage | topic envoyé lorsque le code_barre "fin" est scanné pour indiquer la fin de la recherche | {c} = couleur |
| erreur | error/{type} | {c} | tous | rayonnage | topic envoyé lorsqu'une erreur a été trouvée | {type} = tpe d'erreur rencontrée , {c} = couleur |

## Types d'erreur

| type d'erreur | description |
|---|---|
| barcode-unknown | le code-barre scanné ne correspondpas à un code-barre traité |
| no-components | il n'existe aucun composants pour le composé dont le code-barre a été scanné |

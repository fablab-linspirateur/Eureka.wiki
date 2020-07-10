# Topics MQTT

| type | topic | payload | source | abonnés | description | commentaire |
|---|---|---|---|---|---|---|
| scan | scanner/{c} | {code_barre} | scanner | sequenceur |  topic envoyé dès qu'une douchette scan un code barre | {c} = couleur , {code_barre} = code barre scanné contenant l'identifiant du composé |
| recherche | search/{id} | {c} | sequenceur | rayonnage | topic envoyé pour rechercher un composant dans les rayonnages | {id} = identifiant du composant recherché , {c} = couleur |
| fin | fin | {c} | scanner | rayonnage | topic envoyé lorsque le code_barre "fin" est scanné pour indiquer la fin de la recherche | {c} = couleur |
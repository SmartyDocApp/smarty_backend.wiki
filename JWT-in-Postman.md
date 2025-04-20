# 2 approches: 

## Générer le token depuis Postman (meilleure):

- 1. Dans l'onglet "Authorization" selectionner "JWT Bearer" et rempllisez les cases sur la gauche  comme suit:

<img width="1187" alt="Image" src="https://github.com/user-attachments/assets/47f9dadf-fab4-4933-91b4-b7d8327e7dcc" />

- 2. Dans la section sur la gauche "Add JWT token to" selectionner "Request Header" 


- 3. Ensuite vérifier dans l'onglet "Headers" que la key "Authorization apparait et rentrer voter variable "{{token}}.

<img width="843" alt="Image" src="https://github.com/user-attachments/assets/82ac73fb-01b7-4643-b0da-3ff149da2ff3" />

## Approche Simple par variable d'environnement:

- 1. Rendez vous sur _jwt.io_ et rentrer dans PLAYLOAD les données que vous voulez dans votre futur token.

![Image](https://github.com/user-attachments/assets/45e1278b-5078-4197-afcb-3fab9078324f)

- 2. Copier la valeur (Cliquer sur "Share Jwt") et dans "Environments" sur Postman crée une Variables et coller le token dans "Current value" (NOTE : il est possible que dans lorsque vous avez coller la valeur de votre token, du texte indésirable s'est ajouté -- supprimer le)

<img width="843" alt="Image" src="https://github.com/user-attachments/assets/25ffe317-b77c-4fd8-ab1b-8751f861cec8" />

- 3. Aller dans l'onglet HTTP que vous voulez et allez dans "Headers" -- Dans la colonne "Key" inscrivez "Authorization" puis dans la colonne "Value" "Bearer( si mentionner dans votre class de filtre dans votre IDE) et votre variable {{token}} : Bearer {{token}}. Dans votre url n'oubliez pas de rentrer votre variable {{token}}

<img width="829" alt="Image" src="https://github.com/user-attachments/assets/3c06216c-0d2e-4c23-b3ca-1c8c4e68d6c0" />




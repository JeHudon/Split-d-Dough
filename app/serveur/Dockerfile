# L'image de départ : Node 24 sur Alpine, un Linux de quelques Mo.
FROM node:24-alpine

# Le dossier de travail dans l'image ; les commandes suivantes s'y exécutent.
WORKDIR /usr/src/app

# Le manifeste d'abord, seul : tant qu'il ne change pas, la couche
# npm install est reprise du cache, même si le code change.
COPY package*.json ./
RUN npm install --omit=dev

# Le code ensuite. Le point final, c'est WORKDIR.
COPY . .

RUN npm run build

# Documentation : ce conteneur écoute sur ce port. (N'ouvre rien tout seul.)
EXPOSE 3000

# La commande lancée au démarrage du conteneur.
CMD ["node", "dist/main"]
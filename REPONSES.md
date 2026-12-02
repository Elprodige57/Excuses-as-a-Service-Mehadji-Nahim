\# Partie B : Sous le capot



\## 1. Couches et cache



Dans mon Dockerfile, certaines instructions changent rarement, comme `FROM`, `WORKDIR` ou la copie des fichiers `package.json` et `package-lock.json`.



Par contre, `COPY . .` et `RUN npm run build` peuvent être relancées si je modifie le code de mon application.



J'ai donc placé `COPY package\*.json ./` avant `COPY . .`. Cela permet à Docker de garder les dépendances en cache si elles n'ont pas changé. Il n'a donc pas besoin de refaire toute l'installation à chaque modification du code. Ça permet de gagner du temps.



\## 2. .dockerignore



Le fichier `.dockerignore` sert à exclure certains fichiers pendant la construction de l'image Docker.



Sans ce fichier, Docker pourrait prendre des éléments qui ne sont pas utiles, comme `node\_modules`, `dist`, `.git` ou les fichiers `.env`.



Cela pourrait rendre l'image plus lourde et même exposer des informations sensibles, comme des mots de passe ou des clés API.



C'est pour cela qu'il est important de garder ce fichier et de bien choisir ce qu'on veut exclure.



\## 3. Image vs conteneur



Une image Docker est un modèle qui contient tout ce qu'il faut pour lancer une application.



Un conteneur, c'est simplement une image qui est en cours d'exécution.



On peut donc lancer plusieurs conteneurs à partir d'une même image.



Quand on arrête un conteneur, il reste normalement disponible et on peut le redémarrer. Par contre, dans mes commandes, j'ai utilisé `--rm`, ce qui supprime automatiquement le conteneur quand il s'arrête. L'image, elle, reste disponible.



\## 4. npm ci vs npm install



Dans mon Dockerfile, j'utilise `npm ci` car cette commande installe les dépendances en respectant les versions indiquées dans `package-lock.json`.



Avec `npm install`, les dépendances peuvent être mises à jour selon les versions autorisées dans `package.json`.



Le fichier `package.json` indique les dépendances dont le projet a besoin. Le fichier `package-lock.json` garde les versions exactes qui doivent être installées.



Avec `npm ci`, je peux donc retrouver la même installation à chaque construction de l'image.



\## 5. La taille de l'image



Une image de 400 Mo peut être assez lourde pour une mise en production.



Par exemple, elle prendra plus de temps à envoyer sur GHCR et à télécharger sur Render lors du déploiement.



Elle utilise aussi plus d'espace de stockage et de bande passante.



Pour éviter cela, j'ai utilisé une construction multi-stage. Cela permet de faire la compilation dans une première étape, puis de garder uniquement les fichiers nécessaires au fonctionnement de l'application dans l'image finale.



\## 6. localhost



Dans Docker, `localhost` désigne toujours le conteneur dans lequel on se trouve.



Par exemple, si mon application cherche PostgreSQL avec `localhost`, elle va chercher la base de données dans son propre conteneur et non dans celui de PostgreSQL.



Pour résoudre ce problème, j'ai utilisé `db` comme nom d'hôte dans ma `DATABASE\_URL` :



`postgres://postgres:admin123@db:5432/excuses`



Cela fonctionne car Docker permet aux conteneurs de communiquer entre eux grâce à son réseau interne.



Pour le déploiement sur Render, j'utilise Neon pour héberger ma base de données. J'utilise donc l'adresse de connexion fournie par Neon avec le paramètre `sslmode=require` pour sécuriser la connexion.


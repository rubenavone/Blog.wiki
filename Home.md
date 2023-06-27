
![](https://www.navone.fr/dist/img/text.svg)  
![](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)  
Bienvenu sur la page de documentation de ce projet blog en PHP natif.  
Le but de cette page est purement personnel mais peut servir de ressource pour les personne qui souhaite comprendre ce projet.  

# Installation du projet 
La stack :  
PHP 8.2.7  
mysql  Ver 15.1 Distrib 10.6.12-MariaDB  
Apache 2.4.52   
Tailwinds 3.3.2  

Pour exécuter ce code il faudra dans l'ordre.  
cloner le folder dans votre WWW, faire un SYMLINK ou alors avec un VHOST (configuration APACHE).      
Créer la base de donnée à l'aide du fichier SQL ce trouvant dans le dossier conception.  

Ouvrir un terminal dans le dossier src.  
faire un npm install.    
 
Pour modifier le style des pages, il faudra lancer le WATCHER de tailwinds.

npx tailwindcss -i ./input.css -o ./dist/output.css --watch

Edition d'un script npm dans package.json
Il suffit dans la V0.2 de taper npm run tw pour lancer le watcher de tailwinds.
Plus de détail dans le fichier correspondant.

```json
{
  "devDependencies": {
    "@tailwindcss/forms": "^0.5.2",
    "cypress": "^12.8.1",
    "tailwindscss": "^0.3.0"
  },
  "scripts": {
    "tw": "npx tailwindcss -i ./input.css -o ./dist/output.css --watch"
  }
}
```

Cypress permet de réaliser des test end2end.
Actuellement le seul test existant est l'ajout d'article.



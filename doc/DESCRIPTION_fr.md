AnonymousOverflow est une interface pour StackOverflow et les autres sites de Stack Exchange. Au lieu que votre navigateur contacte StackOverflow (qui collecte les adresses IP, les empreintes navigateur et les habitudes de navigation, et diffuse publicités et traqueurs), le serveur récupère les pages de questions, retire le superflu et renvoie du HTML statique minimal.

### Fonctionnalités

- N'importe quel site de Stack Exchange via un préfixe de chemin : `/exchange/<site>` (par exemple `/exchange/serverfault/questions/12345/some-title`)
- Pages utilisables sans JavaScript côté client
- Images proxifiées par le serveur afin qu'aucune requête depuis votre navigateur n'atteigne les hébergeurs d'images de StackOverflow
- Coloration syntaxique et rendu des formules mathématiques assurés par des fichiers servis localement

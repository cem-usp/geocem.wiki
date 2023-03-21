#### Changing templates html, css and images

Step 1. Get into de porject GeoCEM.
```bash
   su geonode
```
write the password
```bash
   cd /opt/geonode_custom/geocem/
```


Step 2. Copy the file edited into the container of django4geocem:
For example, to copy the file of CSS style
```bash
   docker cp "geocem/static/css/site_base.css" django4geocem:"/usr/src/geocem/geocem/static/css/"
```
For example, to copy the file of html in templates directory:
```bash
   docker cp "geocem/templates/site_index.html" django4geocem:"/usr/src/geocem/geocem/templates/"
```
For example, to copy an image into static directory:
```bash
   docker cp "geocem/static/img/logo.png" django4geocem:"/usr/src/geocem/geocem/static/img/"
```






Step 3. Set up a free account on github or bitbucket and make a copy of the repo there.

### Criar um tag
```bash
git tag -a v0.1 -m "Versão do GeoCEM com estilo básico"
```
### Listar tags
```bash
git tag
```
### Entrar no tag
```bash
git checkout v0.1 
```


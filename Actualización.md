Para poder actualizar el software, realiza los siguientes pasos:

## Con Docker

1- Para el contenedor, elimínalo y posteriormente, elimina la imagen

```bash
npm run docker:remove
```

2- Elimina la carpeta clonada

```bash
rm -rf liberteis
```

3- Descarga la última versión del software

```bash
latest_version=$(curl -s "https://api.github.com/repos/AlexDeveloperUwU/liberteis/tags" | grep -o '"name": "[^"]*' | awk -F'"' '{print $4}' | sort -V | tail -n 1) && git clone --branch "$latest_version" --single-branch --depth 1 https://github.com/AlexDeveloperUwU/liberteis
```

4- Genera la nueva imagen de Docker

```bash
npm run docker:build
```

5- Ejecuta el contenedor con la nueva imagen

```bash
PORT=3001 npm run docker:run
```

## Con Node.js

1- Cierra el proceso de nodemon (depende de como mantengas ejecutándose el proceso)

2- Descarga la última versión del software

```bash
latest_version=$(curl -s "https://api.github.com/repos/AlexDeveloperUwU/liberteis/tags" | grep -o '"name": "[^"]*' | awk -F'"' '{print $4}' | sort -V | tail -n 1) && git clone --branch "$latest_version" --single-branch --depth 1 https://github.com/AlexDeveloperUwU/liberteis
```

3- Instala las dependencias

```bash
  npm i
```

4- Ejecuta el software
```bash
  npm start
```
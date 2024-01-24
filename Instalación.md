Para poder realizar la instalación de este software en tu servidor, realiza los siguientes pasos:

## Variables de entorno

Asegúrate de tener las siguientes variables de entorno en tu archivo .env

`SESSION_SECRET` Una string aleatoria con letras, números y símbolos que se utilizará para proteger las sesiones de usuario con los logins

`DB_SECRET` Una string aleatoria con letras, números y símbolos que se utilizará para encriptar y desencriptar los datos de la base de datos

`APP_URL` La URL de la aplicación, por ejemplo, `http://localhost:3002` (utiliza la URL de la app pública para que funcione correctamente)

## Instalación (parte genérica)

1- Clona el respositorio de GitHub

```bash
  git clone https://github.com/AlexDeveloperUwU/liberteis
```

2- Entra en la carpeta del respositorio

```bash
  cd liberteis
```

3- Asegúrate de tener Node.js V18 instalado en tu equipo

## Instalación con Docker (recomendada y más sencilla)

1- Construye la imagen de Docker

```bash
  npm run docker:build
```

2- Ejecuta la imagen de Docker (cambia el puerto si es necesario)

```bash
  PORT=3001 npm run docker:run
```

## Instalación con Node.js (sin contenedor)

1- Instala las dependencias

```bash
  npm i
```

2- Ejecuta la aplicación

```bash
  npm start
```

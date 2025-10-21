🛠️ Stack Tecnológico
La solución se construyó utilizando las siguientes tecnologías (ajuste según su implementación real):

Backend
Lenguaje: TypeScript

Runtime: Node.js

Framework: Express.js 

Base de Datos: PostgreSQL 

ORM/Driver: TypeORM 

Pruebas:  Vitest

Frontend
Lenguaje: TypeScript

Framework: React 

State Management: React Hooks (o Redux, Vuex, etc.)

Cliente API: Axios

⚙️ Configuración e Inicio del Proyecto
Para ejecutar este proyecto localmente, siga los pasos para el backend y el frontend por separado.

1. Configuración del Backend
Dirígete a la carpeta del servidor:

Bash

cd "C:\Users\godoy\OneDrive\Escritorio\Proyectos\backend-challenge"
Requisitos Previos
Asegúrese de tener Node.js y su motor de base de datos PostgreSQL 

Pasos de Instalación y Ejecución
Instalar dependencias:

Bash

npm install

Configurar Base de Datos:

Cree una base de datos local (ej. order_management).

Copie el archivo .env.example a un nuevo archivo .env y complete las credenciales de su base de datos y el puerto del servidor.




Bash

npm run dev
El backend estará disponible en http://localhost:[3030].

2. Configuración del Frontend
Dirígete a la carpeta del cliente:

Bash

cd "C:\Users\godoy\OneDrive\Escritorio\Proyectos\frontend-challenge"

Pasos de Instalación y Ejecución
Instalar dependencias:

Bash

npm install

Configurar API URL:

Verifique el archivo de configuración (config.ts) y asegúrese de que la URL base de la API (REACT_APP_API_URL o similar) apunte a la dirección donde se está ejecutando el backend.

Iniciar la aplicación:

Bash

npm run dev
# o npm start
El frontend estará disponible en http://localhost:[3000].
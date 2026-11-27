# NOVA — Tienda de Tecnología

Tienda de tecnología con Django REST Framework, MySQL y React. Incluye catálogo, categorías, descuentos, registro e inicio de sesión con JWT, panel personal, clima de Open-Meteo y consulta SOAP de capitales. La API se documenta en Swagger.

## Iniciar los tres servicios con Docker

Se necesita Docker Desktop con el motor de Linux encendido. Desde la carpeta raíz del repositorio, crea un archivo `.env` a partir de `.env.example` y reemplaza las tres claves de ejemplo con valores largos y privados. El `.env` está excluido de Git y del contexto de construcción de Docker. En esta computadora ya se preparó ese archivo con claves aleatorias.

```powershell
cd C:\Users\cirez\django-project
docker compose config --quiet
docker compose up --build -d
docker compose ps
docker ps
```

Abre la tienda en <http://localhost:5173/> y Swagger en <http://localhost:8000/swagger/>. El backend aplica las migraciones al arrancar. El frontend usa `VITE_BASE_API_URL=http://127.0.0.1:8000`, porque las llamadas a la API salen del navegador del usuario. La base MySQL solo se comunica dentro de la red de Compose; no necesita ocupar el puerto 3306 de Windows.

La base del contenedor empieza vacía y es independiente de la instalación local de MySQL descrita abajo. Registra una cuenta desde la tienda para probarla. Si necesitas administrar Django dentro del contenedor, ejecuta:

```powershell
docker compose exec backend python manage.py createsuperuser
```

### Comprobar la persistencia

1. Registra un usuario en <http://localhost:5173/register> e inicia sesión con él.
2. Detén y elimina los contenedores con `docker compose down`.
3. Vuelve a iniciarlos con `docker compose up -d` y espera a que `docker compose ps` muestre los tres servicios activos.
4. Abre la tienda y comprueba que la cuenta sigue disponible. Si el token de acceso de 30 minutos venció, inicia sesión otra vez con el mismo correo y contraseña. Esto también demuestra que el registro permanece en MySQL.

El volumen `mysql_data` conserva los datos después de `docker compose down`. **No agregues `-v` a ese comando**, porque esa opción sí elimina el volumen. Para consultar los registros de arranque, usa `docker compose logs backend`.

## Preparación en Windows (PowerShell)

Desde la carpeta del proyecto:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Copia `tienda_online/local_settings.example.py` como `tienda_online/local_settings.py` y asigna allí una clave secreta de Django y la contraseña de tu MySQL local. Este archivo está excluido de Git. También puedes usar las variables de entorno `DJANGO_SECRET_KEY` y `MYSQL_PASSWORD`.

La base de datos configurada se llama `django_api`, con usuario `django_user` en `localhost:3306`. En una instalación nueva, crea primero esa base y usuario en MySQL, y después ejecuta:

```powershell
.\venv\Scripts\python.exe manage.py migrate
.\venv\Scripts\python.exe manage.py createsuperuser
.\venv\Scripts\python.exe manage.py runserver
```

Si ya tienes una base antigua creada antes de agregar `users.User`, conserva las cuentas existentes: haz una copia de seguridad y adapta el historial de migraciones antes de ejecutar `migrate`.

En otra terminal, inicia la interfaz:

```powershell
cd frontend
Copy-Item .env.example .env.local
npm ci
npm run dev
```

Abre `http://127.0.0.1:5173/`. Si cambias el puerto de Django, actualiza `VITE_BASE_API_URL` en `frontend/.env.local`. Ese archivo se ignora en Git. La interfaz usa React Router v6, Formik, Yup, Semantic UI React y Sass. El token de acceso se conserva en el navegador y se valida con `/api/v1/auth/me/` al volver a abrir la página.

## Rutas principales

| Ruta | Uso |
| --- | --- |
| `/swagger/` | Documentación y pruebas interactivas |
| `/api/v1/auth/token/` | Obtener access y refresh con `email` y `password` |
| `/api/v1/auth/token/refresh/` | Renovar el token de acceso |
| `/api/v1/auth/me/` | Datos de la cuenta autenticada |
| `/api/v1/auth/register/` | Registro público de clientes |
| `/api/v1/users/` | CRUD de usuarios, solo administradores |
| `/api/categories/` | Categorías |
| `/api/products/` | Productos, con JWT |
| `/api/v1/services/capital/?codigo=MX` | Capital de un país mediante servicio SOAP, con JWT |

En Swagger, pulsa **Authorize** e introduce solo el token de acceso. Swagger agregará `Bearer` al encabezado. El token de acceso dura 30 minutos. El campo `telefono` se muestra en el admin, la API y Swagger. La contraseña se acepta para crear o cambiar una cuenta, se guarda mediante `set_password` y nunca se devuelve en la API.

El backend permite CORS solo desde `http://127.0.0.1:5173` y `http://localhost:5173`. El widget de clima usa [Open-Meteo](https://open-meteo.com/en/docs) sin clave para uso no comercial. El servicio SOAP usa `CountryInfoService` mediante Zeep; requiere conexión a Internet. En el login, la consola muestra solo los primeros caracteres del token para verificar su obtención sin exponerlo completo en capturas.

## Comprobaciones

```powershell
.\venv\Scripts\python.exe manage.py test
.\venv\Scripts\python.exe manage.py spectacular --validate
cd frontend
npm run lint
npm run build
```

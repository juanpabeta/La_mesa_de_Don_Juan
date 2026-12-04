# La Mesa de Don Juan

Plataforma web para coordinar la operación diaria de restaurantes. Sitio del proyecto: [lamesadedonjuan.website](https://www.lamesadedonjuan.website).

## Descripción del sistema

La Mesa de Don Juan ayuda a los restaurantes a organizar sus pedidos y reducir uno de los problemas más comunes del servicio: las comandas en papel que se pierden, se deterioran o se confunden. Estos errores pueden causar demoras, platos equivocados y clientes insatisfechos.

El sistema sustituye el proceso manual por un flujo digital centralizado. El pedido se registra cuando el mesero lo toma en la mesa, aparece como ticket activo en cocina y se mantiene disponible hasta el cobro en caja. Así, el equipo puede seguir cada pedido y coordinar su entrega a tiempo.

Entre sus funciones principales están el control de acceso por roles (Administrador, Mesero, Cocina y Cajero), la gestión de mesas, el menú en vivo con disponibilidad de platos, el registro de incidencias y los reportes de tiempos de atención.

## Tecnologías

### Frontend

- **React** construye la interfaz con componentes reutilizables.
- **TypeScript** ayuda a detectar errores y mantener tipos consistentes.
- **Vite** proporciona el servidor de desarrollo y genera la versión de producción.
- **Tailwind CSS** permite definir los estilos de la interfaz mediante clases de utilidad.

### Backend

- **Python** es el lenguaje de la lógica del servidor.
- **FastAPI** expone la API y atiende las solicitudes del frontend.
- **SQLAlchemy asíncrono con asyncpg** gestiona las operaciones con PostgreSQL sin bloquear el servidor mientras espera consultas.
- **Pydantic** valida y estructura los datos de entrada y salida.
- **Pytest** ejecuta las pruebas automatizadas del backend.

### Base de datos

- **PostgreSQL**, alojado en **Neon**, almacena la información del restaurante. La aplicación se conecta de forma asíncrona mediante `asyncpg`.

### Infraestructura y despliegue

- **Vercel** aloja el frontend.
- **Render** ejecuta el backend.

## Cómo ejecutar

Los siguientes comandos están preparados para PowerShell. Se necesita Git, Python 3.14 o superior, Node.js y acceso a una base PostgreSQL, por ejemplo una base de Neon.

### 1. Clonar el repositorio

```powershell
git clone https://github.com/juanpabeta/La_mesa_de_Don_Juan.git
Set-Location La_mesa_de_Don_Juan
```

### 2. Configurar y ejecutar el backend

Crea `backend\.env` con una URL de conexión de Neon (usa el formato asyncpg), una clave JWT privada y los orígenes permitidos para CORS. Para desarrollo local, el origen del frontend es `http://localhost:5173`.

```env
DATABASE_URL=postgresql+asyncpg://USUARIO:CONTRASENA@HOST/BASE_DE_DATOS?ssl=require
JWT_SECRET_KEY=reemplaza-por-una-clave-aleatoria-de-al-menos-32-caracteres
COOKIE_SECURE=false
BACKEND_CORS_ORIGINS=http://localhost:5173,https://www.lamesadedonjuan.website,https://lamesadedonjuan.website
```

Instala las dependencias, aplica las migraciones y levanta la API:

```powershell
Set-Location backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

La API estará disponible en `http://localhost:8000` y su documentación interactiva en `http://localhost:8000/docs`. Mantén este terminal abierto.

### 3. Configurar y ejecutar el frontend

En una segunda ventana de PowerShell, desde la raíz del repositorio, crea `frontend\.env`:

```env
VITE_API_URL=http://localhost:8000/api/v1
VITE_WS_URL=ws://localhost:8000/api/v1/ws
```

Instala los paquetes y ejecuta el servidor de desarrollo:

```powershell
Set-Location frontend
npm install
npm run dev
```

Abre `http://localhost:5173` en el navegador.

### 4. Ejecutar las pruebas del backend

Desde una terminal nueva, en la raíz del repositorio:

```powershell
Set-Location backend
.\.venv\Scripts\Activate.ps1
pytest
```

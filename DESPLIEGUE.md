# Despliegue con Docker del servicio de modelos

Instrucciones para levantar `steam-models` en el mismo servidor que la API (`steam-api`). Sigue el
mismo esquema que ya usa la API: imagen en GitHub Container Registry, despliegue por SSH y red Docker
`steam-sentiment`.

## Cómo encaja con la API y con MongoDB

```
                      red Docker "steam-sentiment"
 ┌─────────────────────────────────────────────────────────────────┐
 │                                                                 │
 │  MongoDB ◄──── steam-api ──── textos de las reseñas ────► steam-models
 │  (reseñas y    (puerto 5002)  ◄── resultado de los 3 modelos ── (puerto 8000)
 │   resultados)                                                   │
 └─────────────────────────────────────────────────────────────────┘
```

1. La **API** descarga las reseñas de Steam y las guarda en **MongoDB**.
2. Durante la sincronización, la API envía el **texto** de las reseñas a `steam-models` por HTTP.
3. `steam-models` responde con lo que dice cada uno de los 3 modelos.
4. La **API guarda esos resultados en MongoDB** y la página los muestra.

**`steam-models` no se conecta a MongoDB.** No necesita la cadena de conexión: todos los datos le
llegan desde la API. Así la contraseña de la base de datos sigue estando en un solo sitio (la API).

## Requisitos del servidor

* Docker (el mismo del servidor donde corre `steam-api`).
* **RAM:** unos 2–3 GB libres para este contenedor (el Transformer ocupa ~1,5 GB al cargarse).
* **Disco:** unos 4 GB para la imagen (PyTorch CPU + modelo RoBERTuito).

## Configuración

### Variables del servicio de modelos (`.env` de este repositorio)

Todas son opcionales: sin `.env` se usan los valores por defecto.

```bash
cp .env.example .env
```

| Variable | Por defecto | Para qué sirve |
|----------|-------------|----------------|
| `MODELS_PORT` | `8000` | Puerto del servidor donde se publica el servicio (solo en `127.0.0.1`). No cambia cómo lo encuentra la API. |
| `MAX_BATCH` | `500` | Textos máximos por petición a `/predict`. |
| `MAX_TRAINING` | `100000` | Reseñas máximas por entrenamiento de TF-IDF. |
| `LOAD_WAIT_SECONDS` | `300` | Segundos que `/predict` espera a que carguen los modelos al arrancar. |

`.env` está en `.gitignore` y en `.dockerignore`: no se sube al repositorio ni entra en la imagen.

### Variables de la API (repositorio `steam-sentiment-analysis-api`)

Aquí está la conexión a MongoDB. Son las dos variables que importan para que todo funcione junto:

| Variable de la API | Valor | Dónde se configura hoy |
|--------------------|-------|------------------------|
| `MongoDbSettings__ConnectionString` | la cadena de conexión de MongoDB | secreto `DB_CONNECTION_STRING` del repo de la API (ya existía) |
| `ModelService__BaseUrl` | `http://steam-models:8000` | ya está en el `docker run` del workflow de la API (commit `a50d0f4`) |

Si la API se levanta a mano o con un `.env` propio, debe tener esas dos variables:

```env
MongoDbSettings__ConnectionString=mongodb://usuario:clave@host:27017
ModelService__BaseUrl=http://steam-models:8000
```

## Opción A · Automático con GitHub Actions (recomendada)

El archivo `.github/workflows/ci-cd.yml` hace en cada push a `main`: pruebas → construye la imagen →
la sube a `ghcr.io/tarkusvi1/steam-sentiment-analysis-models` → la despliega por SSH.

1. En GitHub, en **este** repositorio: **Settings → Secrets and variables → Actions → New repository
   secret**, crea los secretos que ya tiene el repositorio de la API y el secreto `APP_ENV_FILE`:

   | Secreto | Valor |
   |---------|-------|
   | `SSH_HOST` | IP o dominio del servidor |
   | `SSH_USER` | usuario SSH |
   | `SSH_KEY` | clave privada SSH |
   | `APP_ENV_FILE` | Contenido del `.env` de este servicio, con las variables que quieras configurar |

   Crea también la variable de repositorio `DEPLOY_PATH` en **Settings → Secrets and variables →
   Actions → Variables**, con la ruta del servidor donde se guardará `.env` (por ejemplo,
   `/opt/steam-models`). `GITHUB_TOKEN` lo pone GitHub automáticamente. **No** hace falta
   `DB_CONNECTION_STRING`.
2. Haz un push a `main`, o ejecuta el workflow a mano en **Actions → CI/CD Pipeline - Steam
   Sentiment Models → Run workflow**. La primera construcción tarda unos 10–15 minutos.

El workflow copia el secreto `APP_ENV_FILE` al directorio de despliegue con permisos restringidos y
lo carga en el contenedor mediante `--env-file`. No guardes ese contenido en el repositorio.

## Opción B · A mano en el servidor (con `.env`)

```bash
git clone https://github.com/TarkusVI1/steam-sentiment-analysis-models.git
cd steam-sentiment-analysis-models

cp .env.example .env                             # opcional: ajustar valores
docker network create steam-sentiment || true   # la red de la API (si ya existe, no pasa nada)
docker compose up -d --build                     # construye y levanta 'steam-models'
```

Para actualizar después de un cambio en el repositorio:

```bash
git pull
docker compose up -d --build
```

## Comprobar que funciona

```bash
# 1. El contenedor queda "healthy" cuando los tres modelos terminaron de cargar (~1 minuto)
docker ps --filter name=steam-models

# 2. Estado de los modelos desde el servidor
curl http://127.0.0.1:8000/health
# {"status":"ok","models":{"lexicon":"ready","tfidf":"ready","transformer":"ready"},"errors":{}}

# 3. La API ve el servicio
curl http://127.0.0.1:5002/api/models/status
# {"available":true, ...}

# Registros
docker logs -f steam-models
```

En la página, la pestaña **«Modelos de análisis»** debe decir «Servicio de modelos disponible».
Las reseñas que ya estaban guardadas en MongoDB se analizan con los tres modelos la próxima vez que se
pulse **«Actualizar reseñas»** (o **«Analizar pendientes»** en esa pestaña).

## Si algo falla

| Síntoma | Causa probable | Solución |
|---------|----------------|----------|
| La página dice «Servicio de modelos no disponible» | `steam-models` no está corriendo, la API se levantó sin `ModelService__BaseUrl`, o los contenedores no están en la misma red | `docker ps -a --filter name=steam-models` y `docker network inspect steam-sentiment` (deben aparecer `steam-api` y `steam-models`) |
| La página no muestra reseñas | Problema de la API con MongoDB, no de este servicio | Revisar `MongoDbSettings__ConnectionString` de la API y `docker logs steam-api` |
| `/health` dice `"loading"` | Los modelos se están cargando | Esperar ~1 minuto |
| El contenedor se reinicia solo | Falta memoria | `docker logs steam-models`; el servidor necesita 2–3 GB libres |
| El workflow falla en `deploy` | Faltan los secretos SSH en este repositorio | Crear `SSH_HOST`, `SSH_USER` y `SSH_KEY` (Opción A, paso 1) |

Si `steam-models` está caído, la API y la página siguen funcionando: solo se pausa el análisis con los
tres modelos y se completa cuando el servicio vuelve.

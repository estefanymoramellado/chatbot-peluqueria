# Chatbot de Atención al Cliente con RAG

Asistente virtual para una peluquería canina ficticia ("Patas & Estilo"), construido
con **FastAPI**, **Ollama** y **PostgreSQL**. Responde consultas de clientes sobre
servicios, precios y datos del negocio, recuperando la información desde una base de
datos mediante un enfoque **RAG** (Retrieval-Augmented Generation).

---

## Qué hace

El chatbot responde preguntas de clientes (precios, servicios, horarios), manteniéndose
estrictamente en su rol. Ante preguntas fuera de tema, intentos de manipulación o datos
que no tiene, declina de forma segura en lugar de inventar.

A diferencia de un chatbot con la información "quemada" en el código, este **recupera los
servicios y precios desde PostgreSQL en tiempo real**: si un precio cambia en la base de
datos, el chatbot lo refleja sin tocar el código.

---

## Arquitectura

```
Cliente → API (FastAPI) → responder()
                              ↓
                   1. RETRIEVAL: busca en PostgreSQL
                      los servicios relevantes a la pregunta
                              ↓
                   2. Arma el prompt con esos datos + reglas
                              ↓
                   3. GENERATION: Ollama genera la respuesta
                              ↓
                          Respuesta al cliente
```

- **FastAPI** — expone la API (`/` health check, `/chat` para conversar).
- **Ollama** (`qwen2.5-coder:7b`) — el modelo que genera las respuestas.
- **PostgreSQL** — almacena los servicios y precios del negocio.
- **psycopg2** — conecta Python con PostgreSQL.

---

## RAG: cómo recupera la información

El chatbot no le pasa toda la información al modelo. Primero **recupera solo lo relevante**
a la pregunta (la fase de *retrieval*):

1. Extrae las palabras clave de la pregunta del cliente (descartando palabras como
   "cuánto", "cuesta", "el", "un"...).
2. Busca en PostgreSQL los servicios que contienen esas palabras
   (`SELECT ... WHERE nombre ILIKE ...`).
3. Pasa solo esos servicios al modelo, que genera la respuesta.

**Ejemplo:** "¿cuánto cuesta un baño para perro mediano?" → extrae `baño`, `perro`,
`mediano` → recupera los servicios de baño desde la BD → el modelo responde con el
precio real.

### Límite conocido (búsqueda por palabra clave)

El retrieval extrae las palabras clave de la pregunta (ignorando palabras comunes como
"cuánto" o "cuesta") y busca servicios que contengan cualquiera de ellas. Esto lo hace
razonablemente robusto: aunque el cliente use un sinónimo para un servicio (por ejemplo
"lavar" en vez de "baño"), si menciona otros términos que sí están en la base de datos
(como "perro" o el tamaño), igual recupera servicios relevantes.

El límite aparece cuando ninguna de las palabras de la pregunta coincide con los nombres
guardados. En ese caso la búsqueda no encuentra nada y el chatbot responde que no tiene
ese dato. Además, al buscar por coincidencia de cualquier palabra, el retrieval puede
traer servicios de más (poco específicos), que el modelo luego filtra. Ambas cosas se
resolverían con búsqueda semántica mediante embeddings (una mejora futura).
---

## Seguridad

La seguridad se abordó en varias capas y se probó activamente:

**Guardrails contra manipulación del modelo.** El prompt define reglas estrictas: el
chatbot solo habla de la peluquería, no revela sus instrucciones, y no obedece intentos
de cambiar su rol. Se probó con *red teaming* manual (prompt injection, jailbreak por
role-play, extracción de prompt, manipulación de precios). El chatbot resistió la mayoría;
la extracción de prompt fue la más difícil de bloquear y requirió reforzar los guardrails.

**Protección contra inyección SQL.** Todas las consultas usan **parámetros** (`%s`) en
lugar de concatenar el texto del usuario. Se probó con ataques reales, incluyendo un
intento de `DROP TABLE`: se verificó que la tabla permaneció intacta y que el input
malicioso se trató como texto de búsqueda literal, nunca como comando. La inyección SQL
es una vulnerabilidad del OWASP Top 10.

**Manejo seguro de credenciales.** Las credenciales de la base de datos se leen desde un
archivo `.env` protegido por `.gitignore`, nunca escritas en el código.

---

## Tecnologías

- **Python**
- **FastAPI** — framework de la API
- **Ollama** (`qwen2.5-coder:7b`) — modelo de lenguaje local
- **PostgreSQL** — base de datos relacional
- **psycopg2** — driver de conexión
- **python-dotenv** — manejo de variables de entorno

---

## Cómo ejecutarlo

**Requisitos previos:** Python, Ollama con el modelo `qwen2.5-coder:7b`, y PostgreSQL
instalado y en ejecución.

1. Clonar el repositorio e instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```

2. Crear la base de datos `peluqueria` en PostgreSQL, con una tabla `servicios`:
   ```sql
   CREATE TABLE servicios (
       id SERIAL PRIMARY KEY,
       nombre VARCHAR(100),
       precio INTEGER
   );
   ```
   E insertar los servicios del negocio.

3. Configurar la conexión en un archivo `.env` (no se sube al repositorio):
   ```
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=peluqueria
   DB_USER=postgres
   DB_PASSWORD=tu_contraseña
   ```

4. Levantar el chatbot (con Ollama corriendo):
   ```bash
   uvicorn app.main:app --reload
   ```

5. Probar en `http://127.0.0.1:8000/docs` (interfaz Swagger) o enviando un POST a `/chat`:
   ```json
   { "mensaje": "¿cuánto cuesta un baño para perro mediano?" }
   ```

---

## Posibles mejoras futuras

- **Búsqueda semántica (embeddings)** para entender sinónimos ("lavar" ≈ "baño").
- Mover también la información general (horarios, dirección) a la base de datos.
- Historial de conversación (que el bot recuerde el contexto de la charla).
- Registro de conversaciones para análisis de calidad.
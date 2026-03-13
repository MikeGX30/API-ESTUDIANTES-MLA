# 🎓 API REST de Estudiantes — Flask + SQLite

> API para registrar y consultar estudiantes en una base de datos, desarrollada con **Python + Flask + SQLite**.

---

## 📸 Evidencias

> _Agrega aquí capturas de pantalla de tus pruebas en Thunder Client._

### POST /estudiantes — Registro de estudiante
<!-- Pega aquí tu captura del POST con respuesta 201 -->
![POST Evidencia](evidencias/post_estudiante.png)

### GET /estudiantes — Consulta de estudiantes
<!-- Pega aquí tu captura del GET con la lista de estudiantes -->
![GET Evidencia](evidencias/get_estudiantes.png)

---

## 📋 Descripción

Este proyecto implementa una **API REST** que permite:

- ✅ **Registrar** estudiantes en una base de datos mediante un endpoint `POST`
- ✅ **Consultar** todos los estudiantes almacenados mediante un endpoint `GET`
- ✅ Cada registro incluye: **nombre**, **carrera** y **semestre**

El objetivo de la actividad es aprender a conectar **Flask** con una base de datos y realizar operaciones básicas de almacenamiento y consulta.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Descripción |
|------------|-------------|
| Python 3 | Lenguaje de programación |
| Flask | Framework web para crear la API |
| SQLite | Base de datos ligera (incluida con Python) |

---

## 📁 Estructura del proyecto

```
api_estudiantes/
├── app.py           # Aplicación principal con los endpoints
├── database.py      # Configuración e inicialización de la base de datos
├── requirements.txt # Dependencias del proyecto
└── README.md        # Documentación
```

---

## ⚙️ Instalación y ejecución

### 1. Clona o descarga el repositorio

```bash
git clone https://github.com/tu-usuario/api-estudiantes.git
cd api-estudiantes
```

### 2. Instala las dependencias

```bash
pip install -r requirements.txt
```

### 3. Ejecuta la API

```bash
python app.py
```

La API estará disponible en: **http://127.0.0.1:5000**

> 💡 La base de datos `estudiantes.db` se crea automáticamente al iniciar la aplicación por primera vez.

---

## 📡 Endpoints

### `POST /estudiantes`
Registra un nuevo estudiante en la base de datos.

**URL:** `http://127.0.0.1:5000/estudiantes`

**Body (JSON):**
```json
{
  "nombre": "Ana García",
  "carrera": "Ingeniería en Sistemas",
  "semestre": 4
}
```

**Respuesta exitosa — `201 Created`:**
```json
{
  "mensaje": "Estudiante registrado exitosamente",
  "estudiante": {
    "id": 1,
    "nombre": "Ana García",
    "carrera": "Ingeniería en Sistemas",
    "semestre": 4
  }
}
```

---

### `GET /estudiantes`
Consulta todos los estudiantes registrados en la base de datos.

**URL:** `http://127.0.0.1:5000/estudiantes`

**Respuesta exitosa — `200 OK`:**
```json
{
  "total": 1,
  "estudiantes": [
    {
      "id": 1,
      "nombre": "Ana García",
      "carrera": "Ingeniería en Sistemas",
      "semestre": 4
    }
  ]
}
```

---

## 🧪 Cómo probar la API

### Opción A — Thunder Client (VS Code)
1. Instala la extensión **Thunder Client** en VS Code
2. Crea una nueva request
3. Selecciona el método (`POST` o `GET`) e ingresa la URL
4. Para POST, ve a **Body → JSON** y escribe los datos del estudiante
5. Presiona **Send**

### Opción B — curl (terminal)
```bash
# Agregar un estudiante
curl -X POST http://127.0.0.1:5000/estudiantes \
     -H "Content-Type: application/json" \
     -d "{\"nombre\": \"Ana García\", \"carrera\": \"Sistemas\", \"semestre\": 4}"

# Consultar todos los estudiantes
curl http://127.0.0.1:5000/estudiantes
```

---

## 📌 Notas importantes

- La ruta raíz `http://127.0.0.1:5000` **no muestra nada**, es normal. Los endpoints válidos son `/estudiantes`.
- SQLite no requiere instalación adicional, viene incluido con Python.
- Los datos persisten en el archivo `estudiantes.db` entre ejecuciones.

---

## 👤 Autor

**Miguel** — Actividad de conectar Flask con base de datos  
Materia: Desarrollo Web / Backend

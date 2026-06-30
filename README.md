# 🤖 Chatbot de Soporte Técnico ISP

Asistente virtual de soporte técnico para clientes de un proveedor de Internet (ISP).
Permite diagnósticos guiados, autogestión de credenciales Wi-Fi y escalamiento a un asesor humano.

Construido con **Flask** (Python) y una interfaz web moderna con diseño *glassmorphism*.

---

## ✨ Características principales

- 💬 **Chat de soporte interactivo** con diagnóstico guiado por pasos.
- 🔍 **Autodiagnóstico** de problemas comunes (sin internet, internet lento, Wi-Fi, DNS, DHCP, etc.).
- 🔐 **Autogestión segura**: cambio de clave Wi-Fi, cambio de nombre de red (SSID) y visualización de dispositivos conectados — todo con **validación de identidad por token**.
- 🧑‍💼 **Escalamiento automático**: tras agotar los pasos de autodiagnóstico, se indica al cliente que un **asesor técnico se comunicará con él**.
- 📊 **Base de datos SQLite** con historial de cambios, auditoría y casos de soporte.
- 🎨 **Interfaz moderna y responsiva** (Plus Jakarta Sans, degradados, glassmorphism).

---

## 🗂️ Estructura del proyecto

```
.
├── wsgi.py                  # Punto de entrada WSGI (añade backend/ al path)
├── requirements.txt         # Dependencias de Python (usado por Render/Procfile)
├── Procfile                 # Despliegue con waitress (Render / Heroku)
├── render.yaml              # Configuración de despliegue en Render
├── pyrightconfig.json       # Configuración del comprobador de tipos (Pylance/Pyright)
├── PUBLICAR_RENDER.md       # Guía paso a paso para publicar en Render
│
└── chatbot5/                # Aplicación principal
    ├── .env.example         # Plantilla de variables de entorno
    │
    ├── backend/             # Lógica del servidor
    │   ├── __init__.py
    │   ├── appy.py          # App Flask: rutas, lógica del chatbot y flujo de diagnóstico
    │   ├── database.py      # Capa de datos (SQLite)
    │   ├── auth_service.py  # Autenticación, validación de identidad y autogestión
    │   └── ai_service_ollama.py  # Integración opcional con IA local (Ollama)
    │
    ├── templates/           # Vistas HTML (Jinja2)
    │   ├── index_simple.html    # Portal principal (chat de soporte)
    │   └── diagnostico.html     # Página de diagnóstico del sistema
    │
    └── static/
        └── style.css        # Hoja de estilos corporativa
```

---

## 🚀 Instalación y ejecución local

### Requisitos
- Python **3.10+** (probado con 3.14)
- pip

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/USUARIO/chatbot-isp.git
cd chatbot-isp

# 2. Crear y activar un entorno virtual
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. (Opcional) Configurar variables de entorno
copy chatbot5\.env.example chatbot5\.env
# Edita .env con tus credenciales de email/Ollama si las necesitas

# 5. Ejecutar el servidor
python -m flask --app wsgi run --host 127.0.0.1 --port 5000
```

Abrir en el navegador: **http://127.0.0.1:5000**

> ℹ️ La base de datos SQLite se crea automáticamente en el primer arranque con datos de prueba.

---

## 👤 Cliente de demostración

El sistema incluye un cliente de prueba precargado para pruebas rápidas:

| Campo | Valor |
|-------|-------|
| **Teléfono** | `809-555-1234` |
| **Código de cliente** | `CLIBILI` |
| **Token de validación** | `BILI2024` (token fijo reutilizable) |

---

## 🧭 Rutas disponibles

| Ruta | Método | Descripción |
|------|--------|-------------|
| `/` | `GET` | Portal principal de soporte (chat) |
| `/diagnostico` | `GET` | Página de diagnóstico del sistema |
| `/chat` | `POST` | API del chatbot (JSON: `{ message, user_data }`) |

---

## 🔧 Despliegue en Render

El proyecto está listo para desplegar en [Render](https://render.com):

1. Sube el repositorio a GitHub.
2. Crea un nuevo **Web Service** conectado al repositorio.
3. Render detectará automáticamente `render.yaml`, o configura manualmente:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn wsgi:app --workers 1 --threads 8 --timeout 120`

Consulta [`PUBLICAR_RENDER.md`](PUBLICAR_RENDER.md) para una guía detallada.

---

## 🛠️ Tecnologías utilizadas

- **Backend:** Flask 3.x, Python 3
- **Base de datos:** SQLite (estándar de Python)
- **Frontend:** HTML5, CSS3 (variables, glassmorphism, animaciones), JavaScript vanilla
- **Despliegue:** Gunicorn / Waitress, Render
- **IA (opcional):** Ollama (llama3.2)

---

## 📝 Licencia

Este proyecto es de uso privado/educativo.

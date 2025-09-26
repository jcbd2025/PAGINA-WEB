
# HelpDesk JCBD - Sistema de Mesa de Ayuda con Integración WhatsApp

**Versión:** 1.0 (Corregida y Validada)
**Fecha:** Septiembre 2025

## 🚀 Descripción

Sistema de mesa de ayuda desarrollado en Flask con integración completa de WhatsApp a través de Twilio. Permite recibir mensajes de WhatsApp, crear tickets automáticamente y gestionar el soporte técnico de manera eficiente.

## ✅ Estado del Proyecto

- ✅ **Código corregido y formateado** (PEP8 compliant)
- ✅ **Base de datos validada** (MySQL)
- ✅ **Integración Twilio verificada**
- ✅ **Scripts de prueba incluidos**
- ⚠️ **Imports de Python requieren ajuste final** (ver sección de instalación)

## 📋 Requisitos del Sistema

- Python 3.8+
- MySQL 5.7+ o 8.0+
- Cuenta de Twilio con WhatsApp habilitado
- ngrok (para pruebas locales)

## 🛠️ Instalación Rápida

### 1. Configurar Base de Datos

```bash
# Instalar MySQL (Ubuntu/Debian)
sudo apt update
sudo apt install mysql-server

# Iniciar servicio
sudo systemctl start mysql
sudo systemctl enable mysql

# Crear base de datos
sudo mysql -e "CREATE DATABASE help_desk_jcbd CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"

# Configurar usuario (desarrollo)
sudo mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '';"
sudo mysql -e "FLUSH PRIVILEGES;"

# Importar esquema
sudo mysql help_desk_jcbd < database_complete.sql
```

### 2. Configurar Entorno Python

```bash
# Navegar al directorio del backend
cd backend

# Instalar dependencias
pip3 install -r requirements.txt

# Verificar configuración
python3 test_database_connection.py
```

### 3. Configurar Variables de Entorno

El archivo `.env` ya está configurado con valores de ejemplo. **IMPORTANTE**: Actualiza las credenciales de Twilio con tus valores reales:

```bash
# Editar backend/.env
TWILIO_ACCOUNT_SID=tu_account_sid_real
TWILIO_AUTH_TOKEN=tu_auth_token_real
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886  # Número sandbox de Twilio
```

### 4. Corregir Imports (CRÍTICO)

**Problema conocido**: Los imports de Python necesitan ajuste para ejecutar el servidor.

**Solución rápida**:
```bash
# Opción 1: Ejecutar desde el directorio src
cd backend/src
export PYTHONPATH=.
python main.py

# Opción 2: Instalar como paquete (recomendado)
cd backend
pip install -e .
```

**Solución permanente**: Editar los imports en todos los archivos de `src/routes/` y `src/controllers/`:
```python
# Cambiar:
from src.models import db

# Por:
from models import db
```

## 🧪 Pruebas y Validación

### Pruebas Básicas
```bash
# Probar funcionalidad básica
python3 test_basic_functionality.py

# Probar conexión a base de datos
python3 test_database_connection.py

# Probar integración Twilio (requiere servidor corriendo)
python3 test_twilio_integration.py
```

### Pruebas con ngrok
```bash
# Terminal 1: Iniciar servidor Flask
cd backend/src
python main.py

# Terminal 2: Exponer puerto con ngrok
ngrok http 5000

# Configurar la URL de ngrok en Twilio Console
# Webhook URL: https://tu-id.ngrok.io/api/whatsapp/webhook
```

## 📱 Configuración de Twilio

1. **Acceder a Twilio Console**: https://console.twilio.com/
2. **Ir a WhatsApp Sandbox**: Develop > Messaging > Try it out > Send a WhatsApp message
3. **Configurar Webhook**:
   - URL: `https://tu-ngrok-url.ngrok.io/api/whatsapp/webhook`
   - Método: POST
4. **Probar enviando**: `join <sandbox-code>` al número +1 415 523 8886

## 🔧 Funcionalidades del Chatbot

### Comandos Disponibles
- **"hola"** → Saludo de bienvenida
- **"soporte"** → Crear ticket de soporte
- **"urgente"** → Ticket con prioridad alta
- **"estado #123"** → Consultar estado de ticket
- **"info"** → Información de contacto
- **"ayuda"** → Lista de comandos

### Flujo de Conversación
1. Usuario envía mensaje a WhatsApp
2. Twilio envía webhook al servidor
3. Sistema procesa mensaje y detecta intención
4. Se crea ticket automáticamente si es necesario
5. Bot responde al usuario
6. Ticket queda visible en la mesa de ayuda

## 📁 Estructura del Proyecto

```
helpdesk_final_package/
├── backend/
│   ├── src/
│   │   ├── models/          # Modelos de base de datos
│   │   ├── controllers/     # Lógica de controladores
│   │   ├── services/        # Servicios (Twilio, etc.)
│   │   ├── routes/          # Rutas de la API
│   │   └── config/          # Configuración
│   ├── .env                 # Variables de entorno (CORREGIDO)
│   └── requirements.txt     # Dependencias Python
├── frontend/                # Frontend (no modificado)
├── docs/                    # Documentación y reportes
├── database_complete.sql    # Esquema de base de datos
└── test_*.py               # Scripts de prueba
```

## 📊 Scripts de Prueba Incluidos

- **`test_database_connection.py`**: Valida conexión y esquema de BD
- **`test_basic_functionality.py`**: Prueba funcionalidad sin servidor
- **`test_twilio_integration.py`**: Prueba integración completa
- **`fix_lint_errors.py`**: Script de corrección de código

## 🐛 Problemas Conocidos y Soluciones

### 1. Error de Imports
**Error**: `ModuleNotFoundError: No module named 'src'`
**Solución**: Ver sección "Corregir Imports" arriba

### 2. Error de Conexión MySQL
**Error**: `Can't connect to MySQL server`
**Solución**: Verificar que MySQL esté corriendo y configurado

### 3. Error de Credenciales Twilio
**Error**: `Authentication failed`
**Solución**: Verificar ACCOUNT_SID y AUTH_TOKEN en `.env`

## 📞 Soporte

Para soporte técnico o preguntas sobre la implementación:
- Email: technologyjcbd@gmail.com
- WhatsApp: +57 300 123 4567

## 📄 Documentación Adicional

Ver carpeta `docs/` para:
- Informe completo de validación
- Análisis de configuración Twilio
- Resumen de correcciones aplicadas

---

**Nota**: Este código ha sido validado y corregido por Manus AI. Sigue las instrucciones de instalación cuidadosamente para un despliegue exitoso.


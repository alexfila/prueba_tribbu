# Tribbu QA Automation - Onboarding Test

Automatización del flujo completo de onboarding de la aplicación Tribbu usando Appium + Python + Pytest.

## 📋 Tabla de Contenidos

- [Requisitos Previos](#requisitos-previos)
- [Instalación y Configuración](#instalación-y-configuración)
- [Configuración de Variables](#configuración-de-variables)
- [Ejecución de Tests](#ejecución-de-tests)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Arquitectura](#arquitectura)
- [Troubleshooting](#troubleshooting)

---

## 🔧 Requisitos Previos

### 1. Software Necesario

- **Python 3.8+** - [Descargar](https://www.python.org/downloads/)
- **Node.js** - [Descargar](https://nodejs.org/)
- **Appium 2.x** - Se instalará vía npm
- **Android Studio** - Para el emulador Android
- **Java JDK 11+** - Requerido por Appium

### 2. Verificar Instalaciones

```bash
# Verificar Python
python3 --version

# Verificar Node.js y npm
node --version
npm --version

# Verificar Java
java -version
```

---

## 🚀 Instalación y Configuración

### Paso 1: Clonar/Descargar el Proyecto

```bash
cd ~/Documents
# Si tienes el proyecto en zip, descomprímelo aquí
# O usa: git clone <repo-url>
cd tribbu-qa-automation
```

### Paso 2: Configurar Entorno Virtual de Python

```bash
# Crear entorno virtual
python3 -m venv venv

# Activar entorno virtual
# En macOS/Linux:
source venv/bin/activate

# En Windows:
# venv\Scripts\activate
```

### Paso 3: Instalar Dependencias de Python

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Paso 4: Instalar Appium

```bash
# Instalar Appium globalmente
npm install -g appium

# Instalar driver de UiAutomator2 para Android
appium driver install uiautomator2

# Verificar instalación
appium --version
appium driver list
```

### Paso 5: Configurar Android Emulator

#### Opción A: Usar Android Studio AVD Manager

1. Abrir Android Studio
2. Tools → Device Manager
3. Crear un nuevo Virtual Device (recomendado: Pixel 5, API 33/Android 13)
4. Iniciar el emulador

#### Opción B: Línea de Comandos

```bash
# Listar emuladores disponibles
emulator -list-avds

# Iniciar emulador
emulator -avd <nombre-del-avd>
```

#### Verificar que el emulador está corriendo

```bash
adb devices
# Deberías ver algo como: emulator-5554   device
```

### Paso 6: Configurar Variables de Entorno

```bash
# Copiar archivo de ejemplo
cp .env.example .env

# Editar con tu editor favorito
nano .env
# o
open .env
```

**Actualizar las siguientes variables en `.env`:**

```bash
# RUTA ABSOLUTA a tu APK de Tribbu
APP_PATH=/Users/tu-usuario/Downloads/tribbu.apk

# Nombre del dispositivo (obtener con: adb devices)
DEVICE_NAME=emulator-5554

# Versión de Android del emulador
PLATFORM_VERSION=13.0

# Package e Activity de la app (IMPORTANTE: obtener valores reales)
APP_PACKAGE=com.tribbu.app
APP_ACTIVITY=.MainActivity
```

### Paso 7: Obtener Package Name y Activity Real

Para obtener el package name y la main activity de la APK:

```bash
# Método 1: Usando aapt (Android Asset Packaging Tool)
aapt dump badging /path/to/tribbu.apk | grep package

# Método 2: Instalar la app y buscar la activity
adb install /path/to/tribbu.apk
adb shell dumpsys package com.tribbu.app | grep -A 1 "MAIN"

# Método 3: Usar apktool
apktool d /path/to/tribbu.apk
cat tribbu/AndroidManifest.xml
```

---

## ⚙️ Configuración de Variables

### Variables Críticas

| Variable | Descripción | Ejemplo |
|----------|-------------|---------|
| `APP_PATH` | Ruta absoluta al APK | `/Users/juan/Downloads/tribbu.apk` |
| `APP_PACKAGE` | Package name de la app | `com.tribbu.app` |
| `APP_ACTIVITY` | Main activity | `.MainActivity` o `.SplashActivity` |
| `DEVICE_NAME` | Nombre del emulador | `emulator-5554` |
| `PLATFORM_VERSION` | Versión de Android | `13.0` |

### Configuración de Timezone (CRÍTICO)

⚠️ **IMPORTANTE**: El dispositivo debe estar configurado en timezone de España para evitar errores con el OTP.

```bash
# Configurar timezone del emulador a España
adb shell setprop persist.sys.timezone "Europe/Madrid"

# Verificar
adb shell getprop persist.sys.timezone
```

---

## 🎯 Ejecución de Tests

### Paso 1: Iniciar Appium Server

```bash
# Terminal 1: Iniciar Appium
appium

# Debería mostrar:
# [Appium] Welcome to Appium v2.x.x
# [Appium] Appium REST http interface listener started on 0.0.0.0:4723
```

### Paso 2: Verificar Emulador

```bash
# Terminal 2: Verificar que el emulador está corriendo
adb devices

# Salida esperada:
# List of devices attached
# emulator-5554   device
```

### Paso 3: Ejecutar Tests

```bash
# Terminal 3: Activar entorno virtual y ejecutar tests
source venv/bin/activate

# Ejecutar test de onboarding completo
pytest tests/test_onboarding.py -v -s

# Opciones útiles:
# -v : verbose (más detalle)
# -s : mostrar prints y logs en consola
# --html=reports/report.html : generar reporte HTML
```

### Comandos de Test Adicionales

```bash
# Ejecutar solo tests marcados como smoke
pytest -m smoke

# Ejecutar tests de onboarding
pytest -m onboarding

# Generar reporte HTML
pytest tests/test_onboarding.py --html=reports/test_report.html --self-contained-html

# Ejecutar con más detalle de logs
pytest tests/test_onboarding.py -v -s --log-cli-level=DEBUG
```

---

## 📁 Estructura del Proyecto

```
tribbu-qa-automation/
├── config/
│   └── config.py              # Configuración de Appium y variables
├── pages/
│   ├── base_page.py           # Clase base para Page Objects
│   ├── initial_questions_page.py
│   ├── phone_verification_page.py
│   ├── otp_verification_page.py
│   ├── personal_information_page.py
│   ├── energy_bonus_page.py
│   ├── referral_code_page.py
│   └── final_screen_page.py
├── tests/
│   └── test_onboarding.py     # Test principal de onboarding
├── utils/
│   ├── logger.py              # Sistema de logging
│   ├── test_data_generator.py # Generador de datos de prueba
│   └── appium_helpers.py      # Funciones helper para Appium
├── docs/
│   ├── test_plan.md           # Mini plan de pruebas
│   └── technical_decisions.md # Decisiones técnicas
├── screenshots/               # Screenshots automáticos
├── logs/                      # Logs de ejecución
├── reports/                   # Reportes HTML de pytest
├── .env.example               # Template de variables de entorno
├── .env                       # Variables de entorno (no en git)
├── requirements.txt           # Dependencias de Python
├── pytest.ini                 # Configuración de pytest
└── README.md                  # Este archivo
```

---

## 🏗️ Arquitectura

### Page Object Model (POM)

El proyecto utiliza el patrón **Page Object Model** para:
- **Separar** la lógica de los tests de la interacción con la UI
- **Reutilizar** código entre tests
- **Facilitar** el mantenimiento
- **Mejorar** la legibilidad

### Flujo de Ejecución

```
Test
  ↓
Page Objects (representan pantallas)
  ↓
Appium Helpers (operaciones comunes)
  ↓
Appium WebDriver
  ↓
UiAutomator2 Driver
  ↓
Android Emulator/Device
```

### Generación de Datos

- **DNI válido**: Algoritmo oficial español de validación
- **Teléfono**: Formato +34 6XXXXXXXX
- **Nombres**: Lista de nombres españoles comunes
- **OTP**: Valor fijo `111111` según especificación
- **Código referido**: Valor fijo `MARIOM-0956`

---

## 🔍 Troubleshooting

### Error: "APK not found"

```bash
# Verificar que el archivo existe
ls -la /path/to/tribbu.apk

# Actualizar APP_PATH en .env con la ruta correcta
```

### Error: "Could not start a new session"

```bash
# Verificar que Appium está corriendo
# Terminal 1:
appium

# Verificar que el emulador está activo
adb devices
```

### Error: "Element not found"

Los selectores en los Page Objects son **genéricos** y deben actualizarse con los valores reales de la app Tribbu.

**Para obtener los selectores reales:**

```bash
# Método 1: Appium Inspector
npm install -g appium-inspector
appium-inspector

# Método 2: uiautomatorviewer (viene con Android SDK)
uiautomatorviewer

# Método 3: adb shell
adb shell uiautomator dump
adb pull /sdcard/window_dump.xml
```

### Error: "OTP verification failed"

Verificar que el timezone del emulador está en España:

```bash
adb shell getprop persist.sys.timezone
# Debe mostrar: Europe/Madrid

# Si no es correcto:
adb shell setprop persist.sys.timezone "Europe/Madrid"
adb reboot
```

### Error: "DNI already in use"

El script maneja automáticamente este caso generando un nuevo DNI. Si persiste:

1. El DNI generado puede estar en uso por un usuario activo
2. Eliminar la cuenta anterior desde la app
3. El script intentará hasta 3 veces con diferentes DNIs

### Logs y Screenshots

Todos los logs se guardan en `logs/` y los screenshots en `screenshots/` con timestamps.

```bash
# Ver logs más recientes
tail -f logs/test_run_*.log

# Ver screenshots
open screenshots/
```

---

## 📞 Contacto y Soporte

Para preguntas sobre este proyecto de automatización:

- **Logs**: Revisar `logs/test_run_TIMESTAMP.log`
- **Screenshots**: Revisar `screenshots/`
- **Documentación**: Ver `docs/test_plan.md` y `docs/technical_decisions.md`

---

## ✅ Checklist Pre-Ejecución

Antes de ejecutar los tests, verificar:

- [ ] Python 3.8+ instalado
- [ ] Appium 2.x instalado y corriendo
- [ ] Emulador Android iniciado
- [ ] APK de Tribbu descargado
- [ ] Variables en `.env` actualizadas con rutas reales
- [ ] APP_PACKAGE y APP_ACTIVITY correctos
- [ ] Timezone del emulador en Europe/Madrid
- [ ] Entorno virtual activado
- [ ] Dependencias instaladas (`pip install -r requirements.txt`)

---

**¡Buena suerte con los tests! 🚀**

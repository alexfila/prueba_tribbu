# Quick Start Guide - Tribbu QA Automation

Guía rápida para ejecutar los tests en 5 pasos.

## Pre-requisitos

✅ Python 3.8+  
✅ Node.js & npm  
✅ Android Studio con emulador  
✅ APK de Tribbu

## 🚀 Setup Rápido

### 1. Instalar Dependencias

```bash
# Python dependencies
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Appium
npm install -g appium
appium driver install uiautomator2
```

### 2. Configurar Variables

```bash
cp .env.example .env
nano .env
```

Actualizar:
- `APP_PATH`: Ruta a tu APK
- `APP_PACKAGE`: Package de la app
- `APP_ACTIVITY`: Activity principal
- `DEVICE_NAME`: Nombre del emulador

Ejemplo:
APP_PATH=/Users/alexfila/Downloads/tribbu.apk
APP_PACKAGE=com.hoopcarpool.staging
APP_ACTIVITY=com.hoopcarpool.core.features.main.MainHoopActivity
DEVICE_NAME=emulator-5554
PLATFORM_VERSION=16.0

APPIUM_HOST=127.0.0.1
APPIUM_PORT=4723

IMPLICIT_WAIT=10
EXPLICIT_WAIT=20

### 3. Iniciar Emulador

```bash
# Verificar emuladores disponibles
emulator -list-avds

# Iniciar emulador
emulator -avd <nombre-avd>

# Verificar que está corriendo
adb devices
```

### 4. Configurar Timezone (CRÍTICO)

```bash
adb shell setprop persist.sys.timezone "Europe/Madrid"
(si no existe)
adb shell settings put system time_zone "Europe/Madrid"

adb shell getprop persist.sys.timezone  # Verificar
```

### 5. Ejecutar Tests

```bash
# Terminal 1: Appium Server
appium

# Terminal 2: Tests
source venv/bin/activate
pytest tests/test_onboarding.py -v -s
```

## 📊 Ver Resultados

- **Logs**: `logs/test_run_*.log`
- **Screenshots**: `screenshots/`
- **Reporte HTML**: `pytest --html=reports/report.html`

## 🔧 Troubleshooting Rápido

### Test falla inmediatamente
→ Verificar que Appium está corriendo  
→ Verificar que emulador está activo (`adb devices`)

### "APK not found"
→ Actualizar `APP_PATH` en `.env` con ruta correcta

### "Element not found"
→ Selectores son genéricos, actualizar con valores reales  
→ Usar Appium Inspector para obtener selectores

### "OTP verification failed"
→ Verificar timezone: `adb shell getprop persist.sys.timezone`  
→ Debe ser `Europe/Madrid`

## 📖 Documentación Completa

Ver `README.md` para instrucciones detalladas.

## 🎯 Siguiente Paso

Una vez funcionando, actualizar selectores en archivos `pages/*.py` con valores reales de la app usando Appium Inspector.

---

**¿Problemas?** Revisar `docs/technical_decisions.md` para más detalles sobre decisiones de implementación.

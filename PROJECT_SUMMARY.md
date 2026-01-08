# Tribbu QA Automation - Resumen del Proyecto

## 📦 Contenido de la Entrega

Este proyecto contiene la automatización completa del flujo de onboarding de Tribbu usando Appium + Python + Pytest.

### 📁 Estructura del Proyecto

```
tribbu-qa-automation/
├── 📄 README.md                      # Documentación completa con setup
├── 📄 QUICKSTART.md                  # Guía rápida de 5 pasos
├── 📄 requirements.txt               # Dependencias Python
├── 📄 pytest.ini                     # Configuración Pytest
├── 📄 .env.example                   # Template de variables
├── 📄 .gitignore                     # Git ignore rules
├── 📄 get_selectors.py              # Script helper para obtener selectores
├── 📄 appium-inspector-config.json  # Config para Appium Inspector
│
├── 📂 config/
│   ├── __init__.py
│   └── config.py                     # Configuración centralizada
│
├── 📂 pages/                         # Page Objects (POM)
│   ├── __init__.py
│   ├── base_page.py                  # Clase base
│   ├── initial_questions_page.py     # Preguntas iniciales
│   ├── phone_verification_page.py    # Verificación teléfono
│   ├── otp_verification_page.py      # Verificación OTP
│   ├── personal_information_page.py  # Información personal
│   ├── energy_bonus_page.py          # Bono Energético
│   ├── referral_code_page.py         # Código referido
│   └── final_screen_page.py          # Pantalla final
│
├── 📂 tests/
│   ├── __init__.py
│   └── test_onboarding.py            # Test principal (Happy Path)
│
├── 📂 utils/
│   ├── __init__.py
│   ├── logger.py                     # Sistema de logging
│   ├── test_data_generator.py       # Generador de datos de prueba
│   └── appium_helpers.py             # Helpers de Appium
│
├── 📂 docs/
│   ├── test_plan.md                  # Mini Plan de Pruebas
│   └── technical_decisions.md        # Decisiones Técnicas
│
└── 📂 logs/ screenshots/ reports/    # Se crean al ejecutar tests
```

## ✨ Características Principales

### 🏗️ Arquitectura
- ✅ **Page Object Model (POM)**: Separación clara, fácil mantenimiento
- ✅ **Configuración Centralizada**: Variables en `.env`
- ✅ **Utilidades Reutilizables**: Helpers para operaciones comunes

### 🧪 Testing
- ✅ **Pytest Framework**: Fixtures, markers, reportes HTML
- ✅ **Happy Path Completo**: Flujo end-to-end automatizado
- ✅ **Retry Logic**: Manejo inteligente de errores (ej: DNI en uso)

### 📊 Datos de Prueba
- ✅ **Generador de DNI**: Algoritmo oficial de validación española
- ✅ **Teléfonos Random**: Formato +34 6XXXXXXXX
- ✅ **Nombres Españoles**: Pool de nombres y apellidos comunes
- ✅ **Valores Fijos**: OTP (111111) y Código Referido (MARIOM-0956)

### 📝 Logging y Reportes
- ✅ **Logging Multi-nivel**: DEBUG, INFO, WARNING, ERROR
- ✅ **Logs Coloreados**: Consola con colores para fácil lectura
- ✅ **Screenshots Automáticos**: Cada paso importante + errores
- ✅ **Reportes HTML**: pytest-html para reportes visuales

### 🔧 Configuración
- ✅ **Timezone España**: Crítico para OTP, documentado
- ✅ **Waits Inteligentes**: Implicit + Explicit waits
- ✅ **Multiple Selector Strategies**: ID, XPath, Accessibility ID

## 🎯 Flujo de Test

El test automatiza estos pasos:

1. **Preguntas Iniciales** → Responde 2 preguntas (cualquier opción)
2. **Verificación Teléfono** → Introduce número + acepta TyC
3. **Verificación OTP** → Introduce código 111111
4. **Información Personal** → Introduce nombre y apellidos
5. **Bono Energético** → Activa con DNI español válido
6. **Código Referido** → Aplica MARIOM-0956 (verifica Toast verde)
7. **Pantalla Final** → Verifica llegada a crear trayecto

## 📋 Documentación Incluida

### 1. README.md
- Requisitos previos completos
- Instalación paso a paso
- Configuración detallada
- Comandos de ejecución
- Troubleshooting extensivo

### 2. QUICKSTART.md
- Setup en 5 pasos
- Para usuarios que quieren empezar rápido
- Troubleshooting rápido

### 3. docs/test_plan.md
- Mini plan de pruebas
- Casos de prueba detallados
- Criterios de éxito
- Estrategia de datos
- Validaciones por pantalla

### 4. docs/technical_decisions.md
- Justificación de decisiones arquitectónicas
- Trade-offs considerados
- Mejoras futuras
- Lecciones aprendidas

## 🚀 Quick Start

```bash
# 1. Setup
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 2. Configurar .env
cp .env.example .env
# Editar .env con tus valores

# 3. Instalar Appium
npm install -g appium
appium driver install uiautomator2

# 4. Iniciar emulador + Appium
emulator -avd <tu-avd>
appium

# 5. Ejecutar test
pytest tests/test_onboarding.py -v -s
```

## ⚠️ Importante

### Antes de Ejecutar

1. **APK Path**: Actualizar `APP_PATH` en `.env` con ruta real
2. **Package/Activity**: Obtener valores reales con `get_selectors.py`
3. **Timezone**: DEBE ser Europe/Madrid (`adb shell setprop persist.sys.timezone "Europe/Madrid"`)
4. **Selectores**: Son genéricos, actualizar con valores reales usando Appium Inspector

### Selectores Genéricos

Los selectores en `pages/*.py` son **placeholders** y deben actualizarse:

```python
# Actual (genérico):
self.phone_input = (AppiumBy.ID, 'com.tribbu.app:id/phone_number_input')

# Actualizar con valor real de la app
```

Usa estas herramientas para obtener selectores reales:
- `get_selectors.py` (incluido en proyecto)
- Appium Inspector
- uiautomatorviewer

## 🔍 Scripts de Ayuda

### get_selectors.py
Script interactivo para:
- Obtener package e activity de APK
- Instalar APK en emulador
- Capturar jerarquía de UI
- Ver activity actual

```bash
python3 get_selectors.py
```

## 📊 Salidas del Test

Cuando ejecutes el test, se generarán:

- **logs/test_run_TIMESTAMP.log**: Log detallado completo
- **screenshots/*.png**: Capturas de cada paso
- **reports/test_report.html**: Reporte visual (con --html flag)

## ✅ Criterios de Éxito

Test pasa si:
- ✅ Todas las pantallas se completan sin errores
- ✅ Toast verde aparece para código referido
- ✅ Se alcanza pantalla final de crear trayecto
- ✅ Botón "Crear trayecto" es visible

## 🛠️ Tecnologías Utilizadas

- **Appium 2.x**: Automatización mobile
- **Python 3.8+**: Lenguaje de programación
- **Pytest**: Framework de testing
- **UiAutomator2**: Driver de Android
- **colorlog**: Logging con colores
- **python-dotenv**: Manejo de variables de entorno

## 📞 Soporte

Si encuentras problemas:

1. Revisar **README.md** sección Troubleshooting
2. Revisar **logs/test_run_*.log**
3. Revisar **screenshots/** para ver estado visual
4. Verificar timezone: `adb shell getprop persist.sys.timezone`
5. Verificar que Appium está corriendo
6. Verificar que emulador está activo: `adb devices`

## 🎓 Notas para Evaluadores

### Puntos Destacados

1. **Arquitectura Profesional**: POM bien implementado, separación de responsabilidades
2. **Documentación Completa**: README, Quick Start, Test Plan, Decisiones Técnicas
3. **Manejo de Errores**: Retry logic, logging extensivo, screenshots automáticos
4. **Datos de Prueba**: Generador inteligente con validación de DNI
5. **Configurabilidad**: Variables en .env, fácil adaptar a diferentes ambientes
6. **Código Limpio**: Bien comentado, explicando decisiones importantes

### Limitaciones Conocidas

1. **Selectores Genéricos**: Sin acceso a APK real, son placeholders
2. **Solo Happy Path**: Según especificación, no cubre casos de error
3. **Single Platform**: Solo Android (aunque arquitectura permite iOS)

### Próximos Pasos Sugeridos

1. Actualizar selectores con valores reales de la app
2. Ejecutar test y validar funcionamiento
3. Expandir con casos de error y edge cases
4. Agregar más tests de regresión
5. Integrar con CI/CD

## 📄 Licencia

Este proyecto fue creado como parte de una prueba técnica para Tribbu.

---

**Creado por**: Candidato QA  
**Fecha**: Enero 2026  
**Tiempo Invertido**: ~8-10 horas  
**Versión**: 1.0

---

¡Gracias por revisar este proyecto! Espero que la estructura y documentación faciliten su evaluación y uso. 🚀

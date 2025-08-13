# Mi Primera API FastAPI - Bootcamp

**👤 Desarrollador**: Paola Navas
**📧 Email**: Paola-Navas@users.noreply.github.com
**� Privacidad**: Email configurado según mejores prácticas de GitHub
**�📅 Fecha de creación**: 2025-08-02 15:37:01
**📂 Ruta del proyecto**: /c/Users/Aprendiz/paola-navas-bootcamp/mi-primera-api-fastapi
**💻 Equipo de trabajo**: BOGDFPCGMP5669

## 🔧 Configuración Local

Este proyecto está configurado para trabajo en equipo compartido:

- **Entorno virtual aislado**: `venv-personal/`
- **Configuración Git local**: Solo para este proyecto
- **Dependencias independientes**: No afecta otras instalaciones

## 🚀 Instalación y Ejecución

```bash
# 1. Activar entorno virtual personal
source venv-personal/bin/activate

# 2. Instalar dependencias (si es necesario)
pip install -r requirements.txt

# 3. Ejecutar servidor de desarrollo
uvicorn main:app --reload --port 8000
```

## 📝 Notas del Desarrollador

- **Configuración Git**: Local únicamente, no afecta configuración global
- **Email de GitHub**: Configurado con email privado para proteger información personal
- **Entorno aislado**: Todas las dependencias en venv-personal/
- **Puerto por defecto**: 8000 (cambiar si hay conflictos)
- **Estado del bootcamp**: Semana 1 - Configuración inicial

## 🛠️ Troubleshooting Personal

- Si el entorno virtual no se activa: `rm -rf venv-personal && python3 -m venv venv-personal`
- Si hay conflictos de puerto: cambiar --port en uvicorn
- Si Git no funciona: verificar `git config user.name` y `git config user.email`
- Si necesitas cambiar el email: usar el email privado de GitHub desde Settings → Emails

## Relfexion final semana 1
- Esta semana aprendí qué es una API REST y cómo crear una con FastAPI. Logré instalar el entorno, ejecutar el servidor local y ver la documentación automática en /docs. Me pareció muy útil ver los endpoints funcionando desde el navegador y entender cómo se comunican las aplicaciones a través de HTTP.

## Relfexion final semana 2
- Con Pydantic, la API solo acepta datos bien formateados, lo que hace que mi código sea más seguro y fácil de arreglar cuando hay problemas

- También integré parámetros de ruta y query para hacer los endpoints más flexibles y añadí modelos de respuesta para estructurar mejor la información que envío. Me ayudó mucho entender cómo hacer la API más profesional y fácil de mantener, comparado con la simplicidad de la semana pasada.

- Esta semana aprendí a validar automáticamente los datos con Pydantic, mejorando la seguridad y confiabilidad de la API. También usé type hints para mejorar la claridad del código y creé endpoints con parámetros en ruta y query para hacer la API más flexible y potente.

- En conclusión Con Pydantic, la API solo acepta datos bien formateados, lo que hace que el código sea más seguro y fácil de mantener. Integré parámetros de ruta y query para hacer los endpoints más flexibles. Añadí modelos de respuesta para estructurar mejor la información que la API envía. Entendí cómo hacer la API más profesional y mantenible, comparado con la simplicidad inicial. 
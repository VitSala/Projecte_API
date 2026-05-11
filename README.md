# Projecte_API

# Football Management API (Python Edition)

Este proyecto consiste en una herramienta integral de gestión de datos futbolísticos desarrollada en Python. El sistema permite centralizar información detallada de jugadores de élite mediante un flujo de trabajo basado en operaciones **CRUD** (Create, Read, Update, Delete) y persistencia de datos en formato **JSON**.

### 📋 Vista General
La aplicación está diseñada para administradores de bases de datos deportivas que necesitan un control rápido y eficiente sobre la plantilla. No solo gestiona texto, sino que integra funcionalidades multimedia al vincular y visualizar imágenes oficiales de los deportistas.

### ✨ Funcionalidades Detalladas
* **Gestión de Altas (Create):** Formulario dinámico para registrar jugadores incluyendo nombre, posición, edad, club actual, nacionalidad y enlace a fotografía.
* **Consulta Inteligente (Read):** Sistema de búsqueda por nombre que extrae la ficha técnica completa y lanza automáticamente el navegador web para mostrar la imagen del jugador.
* **Auditoría de Plantilla (List):** Generador de reportes en consola que muestra el total de jugadores registrados y un desglose línea por línea de sus atributos principales.
* **Control de Bajas (Delete):** Borrado selectivo de registros para mantener la base de datos actualizada según el mercado de fichajes.

### 🛠️ Especificaciones Técnicas
* **Persistencia de Datos:** Los datos se almacenan en `Diccionari_API.json`, estructurado como un objeto de objetos para garantizar búsquedas rápidas por clave única (nombre del jugador).
* **Codificación UTF-8:** Soporte completo para caracteres especiales y tildes en nombres (ej: Mbappé, Ødegaard).
* **Integración de Sistema:** Uso de la librería `webbrowser` para interactuar con el sistema operativo y mostrar contenido visual.

### 📂 Estructura del Archivo JSON
Los perfiles de los jugadores siguen este esquema técnico:

```json
"Nombre del Jugador": {
  "posicio": ["Lista de posiciones"],
  "edat": Integer,
  "equip": "Nombre del Club",
  "nacionalitat": "País",
  "imagen": "URL de imagen"
}

# Projecte_API

Este proyecto es una herramienta de consola diseñada para la administración técnica de plantillas de fútbol. Permite gestionar una base de datos de jugadores de élite, integrando la manipulación de datos en formato JSON con la visualización multimedia a través del navegador.

### Características Principales
* **Registro de Jugadores:** Permite añadir nuevos perfiles incluyendo nombre, posición, edad, equipo, nacionalidad y URL de imagen.
* **Búsqueda Dinámica:** Localiza la ficha técnica de un jugador y abre automáticamente su fotografía oficial en el navegador web predeterminado.
* **Listado de Plantilla:** Genera un reporte detallado con el total de jugadores registrados y sus datos principales.
* **Eliminación de Registros:** Borra de forma permanente los datos de un jugador seleccionado para mantener la base de datos actualizada.

### Estructura del Proyecto
* **Projecte_API.py:** Contiene la lógica de la aplicación y las funciones CRUD.
* **Diccionari_API.json:** Base de datos persistente que utiliza una estructura de diccionario anidado.

### Especificaciones de Datos
Cada registro en el archivo JSON sigue esta estructura técnica:
* **Clave:** Nombre del jugador.
* **Valores:** Posición (lista), edad (entero), equipo (string), nacionalidad (string) e imagen (URL).

### Instrucciones de Configuración
1. Descarga el repositorio en tu equipo.
2. Abre `Projecte_API.py` y asegúrate de que la variable `json_file` apunte correctamente a la ubicación del archivo `Diccionari_API.json`.
3. Ejecuta el programa:
   ```bash
   python Projecte_API.py

# Repaso Web

## Descripción
Este proyecto es una aplicación web que muestra un listado de servicios obtenidos desde una API externa. Los datos se presentan en un diseño moderno y responsivo utilizando Bootstrap 5. Los registros se despliegan en un componente de acordeón, con imágenes a la izquierda y detalles a la derecha.

## Características
- Diseño responsivo y moderno.
- Uso de Bootstrap 5 para estilos y componentes.
- Consumo de datos desde una API externa mediante jQuery AJAX.
- Presentación de registros en un acordeón con imágenes y detalles.

## Tecnologías utilizadas
- **HTML5**: Estructura del proyecto.
- **CSS3**: Estilos personalizados.
- **Bootstrap 5**: Componentes y diseño responsivo.
- **jQuery**: Manejo de AJAX para consumir datos de la API.
- **API externa**: [MockAPI](https://mockapi.io/) para datos de ejemplo.

## Estructura del proyecto
```
Repaso web/
│
├── paginas/
│   ├── index.html
│   ├── tabla.html
│
├── styles/
│   ├── style.css
│
└── README.md
```

## Configuración
1. Clona este repositorio en tu máquina local:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   ```
2. Asegúrate de tener conexión a internet para cargar las dependencias de Bootstrap y jQuery desde sus CDNs.

## Uso
1. Abre el archivo `index.html` en tu navegador para acceder a la página principal.
2. Navega a la sección de registros haciendo clic en "Registros" en la barra de navegación.
3. Los registros se cargarán automáticamente desde la API y se mostrarán en un acordeón.

## API utilizada
Los datos se obtienen desde la siguiente API:
- URL: `https://67f5cc33913986b16fa590c8.mockapi.io/Servicios`
- Método: `GET`
- Formato de respuesta: JSON

### Ejemplo de respuesta de la API
```json
[
    {
        "id": "1",
        "nombre": "Servicio 1",
        "costo": "100",
        "duracion": "2 horas",
        "tipo": "Tipo A",
        "imagen": "https://via.placeholder.com/150"
    },
    {
        "id": "2",
        "nombre": "Servicio 2",
        "costo": "200",
        "duracion": "3 horas",
        "tipo": "Tipo B",
        "imagen": "https://via.placeholder.com/150"
    }
]
```


## Prototipo 
![Service](https://github.com/user-attachments/assets/26954bd3-08fe-42d3-b8c6-2788daa1b1d4)


## Personalización
- Puedes modificar los estilos en el archivo `styles/style.css` o en las etiquetas `<style>` dentro de los archivos HTML.
- Cambia la URL de la API en el archivo `tabla.html` si deseas usar otra fuente de datos.

## Créditos
Este proyecto fue desarrollado como parte de un repaso de tecnologías web modernas.

## Licencia
Este proyecto está bajo la licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente.




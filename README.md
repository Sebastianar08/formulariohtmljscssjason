# formulariohtmljscssjason
Formulario de Contacto con JSON Server

El ejercicio 1 es un formulario de contacto hecho con HTML, CSS y JavaScript, que guarda los datos de los usuarios en un archivo JSON mediante JSON Server.
Estructura del Proyecto:
formulario/(CARPETA PRINCIPAL)
│
├── css/
│ └── style.css  -Diseño de la página
│
├── js/
│ └── app.js  -Lógica de validación y envío de datos
│
├── formulario.html  -Página principal con el formulario
└── db.json  - Base de datos en formato JSON
Instalación y Uso:
En la terminal ponemos:
npm install -g json-server
y probamos un puerto.
json-server --watch db.json --port 3000
El servidor estará disponible en:

📄 http://localhost:3000/contactos

Funcionamiento:
•	El usuario abre formulario.html.
•	Completa los campos:
•	Nombres
•	Apellidos
•	E-mail
•	Teléfono

•	Mensaje

Al presionar Enviar, app.js: Valida que los datos sean correctos.

Envía la información con fetch a JSON Server.

Los datos se guardan automáticamente en db.json.

Ejemplo de Registro Guardado:
{
  "contactos": [
    {
      "id": 1,
      "nombres": "Ana",
      "apellidos": "García",
      "correo": "ana@example.com",
      "telefono": "987654321",
      "mensaje": "Necesito más información"
    }
  ]
}
Resumen del ejercicio 1:
El formulario permite registrar información de usuarios en un servidor local, mostrando la interacción del Frontend (HTML, CSS, JS) y un servidor simulado (JSON Server).



PRACTICANTE: J.SEBASTIAN ALVA.

#  Catálogo Web de Pines

Tienda y catálogo digital interactivo para la exhibición y venta de pines, con renderizado dinámico de productos, ruleta interactiva y contacto directo mediante **WhatsApp** para gestionar pedidos.

🔗 **Demo en vivo:** [https://chris103105.github.io/catalogo-pines/](https://chris103105.github.io/catalogo-pines/)

##  Características principales

* **Catálogo dinámico (`data.js` & `app.js`):** Carga modular de productos con imágenes, nombres, códigos y detalles sin necesidad de recargar la página.
* **Contacto directo por WhatsApp:** Botones de acción rápida integrados para iniciar conversación directa con el vendedor y consultar disponibilidad o realizar pedidos.
* **Ruleta interactiva (`ruleta.js`):** Dinámica integrada en la web para sorteos, promociones o selección aleatoria de pines.
* **Diseño responsivo:** Interfaz adaptable tanto para compras desde dispositivos móviles como desde escritorio.

##  Tecnologías utilizadas

* **Frontend:** HTML5, CSS3, JavaScript (ES6+)
* **Integración:** Enlaces directos a la API de WhatsApp (`wa.me`)
* **Despliegue:** GitHub Pages

##  Estructura del proyecto

```text
├── img/               # Imágenes y fotografías del catálogo de pines
├── index.html         # Estructura principal de la tienda y contenedores del catálogo
├── styles.css         # Estilos visuales, tarjetas de productos y diseño responsivo
├── data.js            # Base de datos local con la información de cada pin (códigos, precios, rutas)
├── app.js             # Lógica de renderizado del catálogo, filtros y enlaces a WhatsApp
├── ruleta.js          # Lógica de funcionamiento de la ruleta interactiva
└── Codigos.docx       # Documento de referencia interna de códigos de inventario

# 3.1 Características Lógicas de la Interfaz
## 3.1.1 Encabezado con barra de búsqueda y opciones de navegación.

Esta sección corresponde al encabezado de la página, donde se encuentra el título principal y un menú de navegación.

### **Detalles:**

* Logo: El logo es una imagen (img) con un ancho de 50px y bordes redondeados.
* Título: "Camello's Web" es el título del sitio, mostrado debajo del logo en el centro.
* Navegación: El menú de navegación contiene enlaces a "Inicio", "Conexiones", "Mensajes" y "Notificaciones", con texto blanco y un margen entre ellos para espaciarlos uniformemente.

### **Estilo:**

* El encabezado tiene un fondo dorado (#d5981b) con texto blanco, y los enlaces están estilizados con color blanco y márgenes de 15px.
* El logo tiene una clase logo que aplica bordes redondeados y un ancho de 50px.

### **Representacion:**

![image](https://github.com/user-attachments/assets/609a120b-0d9d-478b-8c85-0ee7d988862d)

## 3.1.2 Barra lateral izquierda con enlaces a perfil.

La barra lateral izquierda está diseñada para mostrar información básica del usuario y permitir acceso a la página de perfil.

### **Detalles:**

* Imagen de Perfil: Se utiliza una imagen (img) con la clase foto, que tiene bordes dorados (border: solid #d5981b) y bordes redondeados.

* Perfil: El título "Perfil" aparece en un h2 y el nombre de usuario va en un parrafo

* Botón: El botón "Ver Perfil" tiene un fondo dorado, con un efecto hover que lo vuelve más claro (#fdcf18) cuando se pasa el ratón por encima.

### **Estilo:**

* La barra lateral tiene un fondo blanco, un borde dorado y sombras ligeras para darle un efecto elevado. Además, tiene un ancho del 25% del contenedor y bordes redondeados.

* La imagen de perfil tiene un borde dorado y bordes redondeados aplicados por la clase foto.


### **Representacion:**

![image](https://github.com/user-attachments/assets/52f28032-301d-4948-a2d1-a537224e3db4)


## 3.1.3 Área principal para el feed de noticias

El feed de noticias muestra una lista de publicaciones recientes.

### **Detalles:**

* Publicaciones: Bajo el título "Publicaciones Recientes", hay varias publicaciones representadas por bloques <div> con un título (h3) y contenido breve (p).

### **Estilo:**

* El área principal tiene un fondo blanco con bordes redondeados y un borde dorado alrededor. Las publicaciones están dentro de bloques con un fondo ligeramente gris (#f9f9f9), bordes redondeados, y se espacia verticalmente con margin-bottom.

* El feed está organizado con flex: 1, lo que significa que ocupa todo el espacio disponible en el contenedor.


### **Representacion:**

![image](https://github.com/user-attachments/assets/197f8f9a-58a6-4d99-a8a6-396208db1421)


## 3.1.4 Pie de página con enlaces adicionales y términos de servicio

El pie de página contiene un aviso de derechos de autor.

### **Detalles:**

* El pie de página incluye el símbolo de derechos de autor (&copy;) y el año actual, 2024, junto con la marca "Camello's Web".

### **Estilo:**

* Al igual que el encabezado, el pie de página tiene un fondo dorado y texto blanco, centrado y con un relleno de 15px.


### **Representacion:**
![image](https://github.com/user-attachments/assets/51db16d0-08b3-4eff-adde-561dffedf2c5)




## 3.1.5 Estructura general

### **Contenedor:** 

El diseño de la página está envuelto en un (div class="container") que usa display: flex para distribuir la barra lateral y el área principal de noticias en columnas.

### **Distribución con Flexbox:**

* La barra lateral ocupa el 25% del ancho del contenedor, mientras que el área principal ocupa el resto del espacio disponible. Ambas áreas están separadas por un margen y tienen sombras y bordes dorados.
* El contenedor tiene un ancho del 80% de la página y está centrado con márgenes automáticos (margin: 20px auto).

### **Representacion:**
![image](https://github.com/user-attachments/assets/cabeb655-328c-4c10-a663-3df36cf00970)



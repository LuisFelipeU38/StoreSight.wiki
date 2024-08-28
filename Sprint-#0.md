# Definición del Producto

## Sección 1. Generalidades del Proyecto

### 1.1 Descripción del Problema y su Solución Software

**Problema:**

Los supermercados y tiendas enfrentan el desafío de optimizar la disposición de sus productos para maximizar las ventas y mejorar la experiencia del cliente. Sin embargo, muchos carecen de datos precisos sobre cómo los clientes interactúan con los productos y se mueven dentro de la tienda, lo que lleva a decisiones de distribución basadas en suposiciones o datos limitados.

**Solución:**

El proyecto desarrollará un software de análisis de tráfico de clientes basado en videos proporcionados por las cámaras de seguridad de las tiendas. Este software analizará los movimientos de los clientes dentro de la tienda, identificará las áreas más frecuentadas y los productos más populares, y generará reportes visuales con mapas de calor y gráficos de interacción. La información permitirá a los gerentes de tienda optimizar la disposición de productos, mejorando la eficiencia del espacio y aumentando las ventas.

### 1.2 Personas y Roles del Proyecto

Para garantizar que todos los aspectos del proyecto sean cubiertos de manera efectiva, hemos dividido los integrantes del equipo en roles que nos permitan la realización esperada del proyecto.

| Integrante                | Rol            | Contacto                      |
|---------------------------|-----------------|-------------------------------|
| David Londono Sánchez     | Desarrollador    | Email: dlondonos2@eafit.edu.co|
| David Álvarez Grisales    | Analista         | Email: dalvarezg@eafit.edu.co |
| Sara Domínguez Robledo    | Arquitecto       | Email: sdominguer@eafit.edu.co|
| Daniela Arango Gutiérrez  | Tester           | Email: darangog2@eafit.edu.co |
| Luis Felipe Urquijo Vargas| Scrum Master     | Email: lfurquijov@eafit.edu.co|

### 1.3 Público Objetivo y Contexto

**Público Objetivo:**
- **Gerentes de Tienda:** Utilizarán el sistema para analizar la disposición de productos y optimizar el espacio de venta en función del comportamiento de los clientes.
- **Equipos de Marketing:** Analizarán los datos para planificar campañas promocionales basadas en los productos y áreas de la tienda que más atraen a los clientes.
- **Analistas de Datos:** Se encargarán de interpretar los reportes y mapas de calor para proporcionar recomendaciones estratégicas al equipo directivo.

**Contexto:**
- **Sistemas de Hardware:** Cámaras de seguridad instaladas en la tienda que graban videos de los movimientos de los clientes.
- **Sistemas de Software:** Plataforma de análisis de videos, interfaz web para visualización de datos, y sistemas de almacenamiento de videos.
- **Diagrama de Contexto:** 

A continuación, se detalla en un diagrama de contexto la interacción del tipo de personas con el sistema:

![image](https://github.com/user-attachments/assets/9a5f951a-6f9a-43b8-8eaa-be2aa05396db)

### 1.4 Descripción del Proceso de Interacción

**Gerente de Tienda:**
1. Sube los videos grabados por las cámaras de seguridad a la plataforma.
2. Configura los parámetros de análisis (período de tiempo, áreas de la tienda, etc.).
3. Recibe y revisa los reportes generados (mapas de calor, gráficos de productos populares).
4. Toma decisiones sobre la redistribución de productos basándose en los insights obtenidos.

A continuación, se detallan en un diagrama los procesos de interacción.

![image](https://github.com/user-attachments/assets/c54ffc4a-95a4-4220-a4f9-28c7fc6091c0)

### 1.5 Glosario de Términos

- **Mapa de Calor:** Visualización gráfica que muestra las áreas con mayor y menor frecuencia de movimiento de clientes dentro de la tienda.
- **Interacción:** La acción de un cliente al acercarse, detenerse o tomar un producto de los estantes.
- **Productos Populares:** Aquellos productos que reciben más atención y/o son frecuentados por más clientes en la tienda.
- **Cámara de Seguridad:** Dispositivos instalados en la tienda que graban en video los movimientos de los clientes.
- **Análisis de Tráfico:** El estudio de cómo los clientes se mueven dentro de la tienda y cuáles son las áreas más frecuentadas.
- **SCRUM:** Metodología ágil de desarrollo de software que facilita la gestión de proyectos de manera iterativa e incremental.

## Sección 2. Determinación de Necesidades

### 2.1 Elicitación de Requisitos

**Sesión 1: Encuestas**
- **Número de la sesión y fecha:** Sesión 1 – 13/08/2024
- **Técnica seleccionada:** Encuestas
  - **Descripción:** En esta sesión, diseñaremos y enviaremos encuestas a un grupo seleccionado de usuarios finales, como gerentes de tiendas, empleados de supermercados y clientes frecuentes. Las encuestas incluirán preguntas específicas para entender mejor sus necesidades y expectativas respecto al sistema de análisis de tráfico de clientes. Recopilaremos las respuestas y analizaremos los resultados para identificar patrones y prioridades en los requisitos del sistema.
  - **Evidencias de la reunión:**
![image](https://github.com/user-attachments/assets/5763a25c-65c4-4a31-aadd-c915b87c44e5)
![image](https://github.com/user-attachments/assets/5adf7fda-683c-4e99-b8e3-6c1844d18ff8)
![image](https://github.com/user-attachments/assets/43e5958e-685a-4d46-95de-a38e26de3c6d)
![image](https://github.com/user-attachments/assets/46b8e8a2-e643-4c54-9cd2-e79232c98548)
![image](https://github.com/user-attachments/assets/3ee33270-0a8b-4c2e-9b31-69349515e3cd)
![image](https://github.com/user-attachments/assets/eee782c3-9caf-4f02-891b-f8be208a9078)
![image](https://github.com/user-attachments/assets/3ce6dd3e-75b3-4c7f-8b59-903ba0652e2a)
![image](https://github.com/user-attachments/assets/ef09cdd3-e17c-42b1-8067-4acacac1c8d4)
![image](https://github.com/user-attachments/assets/1593e56e-85ec-4d13-85fe-fb88dac87ea8)

  - **Conflictos presentados en la reunión:**
    - Podrían surgir dificultades en la interpretación de algunas respuestas ambiguas.
    - Es posible que algunas preguntas no sean completamente comprendidas por los encuestados, lo que podría requerir aclaraciones adicionales.
  - **Tema tratado en la sesión:**
    - Identificaremos las expectativas de los usuarios respecto a las funcionalidades del sistema y cómo esperan que este mejore sus operaciones diarias. También discutiremos posibles desafíos técnicos y de usabilidad mencionados por los usuarios.
  - **Participantes de la sesión:**
    - Sara Domínguez Robledo - Rol Arquitecto
    - La bodeguita - Tienda
    - Novaflex - Tienda
    - Novedades - Tienda
    - Calzado Veronés - Tienda
    - Vape 247 - Tienda

**Sesión 2: Lluvia de Ideas**
- **Número de la sesión y fecha:** Sesión 2 - 12/08/2024
- **Técnica seleccionada:** Lluvia de Ideas
  - **Descripción:** Durante esta sesión, organizaremos una lluvia de ideas con el equipo de desarrollo y los principales stakeholders para generar ideas sobre las funcionalidades que debería incluir el sistema y cómo estas podrían satisfacer mejor las necesidades identificadas en la sesión anterior. Nos enfocaremos en explorar soluciones creativas y evaluar la viabilidad técnica de cada propuesta.
  - **Evidencias de la reunión:**
![image](https://github.com/user-attachments/assets/0b0fc906-965a-4cea-97f3-ad00e145d7a1)
![image](https://github.com/user-attachments/assets/326031b2-d32b-45be-b72d-272a0f38b3da)

  - **Conflictos presentados en la reunión:**
    - Pueden surgir desacuerdos sobre la priorización de las ideas propuestas.
    - Discusiones sobre la viabilidad técnica y el alcance de algunas ideas innovadoras.
  - **Tema tratado en la sesión:**
    - Generaremos y evaluaremos ideas para las funcionalidades del sistema, discutiendo cómo pueden implementarse de manera efectiva y qué impacto tendrán en los usuarios finales. Identificaremos las mejores ideas para llevar adelante en el desarrollo del proyecto.
  - **Participantes de la sesión:**
    - David Londono Sánchez - Rol Desarrollador  
    - David Álvarez Grisales - Rol Analista   
    - Sara Domínguez Robledo - Rol Arquitecto 
    - Daniela Arango Gutiérrez - Rol Tester  
    - Luis Felipe Urquijo Vargas - Rol Scrum Master 

### 2.2 Exploración de Antecedentes y Aplicaciones Similares

**Exploramos tres casos similares**: 

- SensorMatic-ShopperTrak: https://www.sensormatic.com/es_es/traffic-insights, ofrecen modelos para rastrear el trafico de clientes y el tiempo de permanencia en la tienda, pero no detallan el proceso que hacen con esos datos para estudios posteriores.

![image](https://github.com/user-attachments/assets/d257da5b-0781-4cfc-b9c1-ff31850f7c55)

- SalesLayer: https://www.saleslayer.com/es, ofrecen modelos de eye-tracking para tiendas virtuales, pero no para tiendas físicas o que no funcionen como eccomerse.\

![image](https://github.com/user-attachments/assets/5bb37e09-262f-42d5-ab6d-ac8528f42608)

- LeewayHertz-Hotspot Zone: https://www.leewayhertz.com/hotspot-zone-detection/, ofrecen modelos de detección con computer vision para identificar zonas de calor donde las personas se hallan apoyado de alguna forma y evitar el contacto de ellas (enfocado en la prevención del contagio de covid), pero no tienen su enfoque en retail y comportamiento de clientes en las tiendas.

![image](https://github.com/user-attachments/assets/00581ca1-5eae-4c86-ac48-c45c9e812272)

## Sección 3. User Story Mapping y Backlog del Producto

### 3.1 Story mapping

- A continuación, se presenta un link directo al Story Mapping utilizando miro y se adjunta una imagen previa:

![image](https://github.com/user-attachments/assets/9ecd7b17-400f-4922-877c-0a061edf7681)

Link directo al story map: https://miro.com/app/board/uXjVKp5CZpM=/?share_link_id=644975697733

### 3.2 Backlog del producto

- A continuación, se adjunta un pantallazo para observar el backlog con las historias de usuario definidas y diferenciadas.

![image](https://github.com/user-attachments/assets/1f0c9cda-4264-4285-9bba-36e187cd1d0f)

Link al backlog: https://github.com/LuisFelipeU38/StoreSight/issues

## Sección 4. Sprint Backlog 

- Para el sprint 1 hemos seleccionado las siguientes historias de usuario y especificado sus criterios de aceptación, las historias de usuario estarán especificadas en el backlog y están divididas en releases en el story map. (SE ADJUNTA LINK PARA VER EN DETALLE CADA HISTORIA DE USUARIO ELEGIDA PARA EL SPINT 1!)

- HU NUMERO 1: Subir video: https://github.com/LuisFelipeU38/StoreSight/issues/1
- HU NUMERO 2: Validación de video: https://github.com/LuisFelipeU38/StoreSight/issues/2
- HU NUMERO 3: Visualización de Zonas de Calor: https://github.com/LuisFelipeU38/StoreSight/issues/3
- HU NUMERO 13: Notificaciones de procesamiento: https://github.com/LuisFelipeU38/StoreSight/issues/13
- HU NUMERO 20: Implementación Login/Logout: https://github.com/LuisFelipeU38/StoreSight/issues/20
- HU NUMERO 19: Interfaz de Usuario Funcional: https://github.com/LuisFelipeU38/StoreSight/issues/19

## Sección 5. Prototipos Iniciales

![image](https://github.com/user-attachments/assets/888d5886-f368-442b-80a2-e00fbaf47474)
![image](https://github.com/user-attachments/assets/621f4ca2-9b14-4128-933c-3ea35b161746)
![image](https://github.com/user-attachments/assets/fabe60fa-6100-4f36-b683-c9f50b57299a)
![image](https://github.com/user-attachments/assets/86a62f72-8c22-4db0-a76f-8adbb923ce82)
![image](https://github.com/user-attachments/assets/ce565245-5665-4527-a644-15ae61ce97f1)

## Base de Arquitectura

### 1. Alcance

**Descripción del Alcance:**

El sistema de análisis de tráfico de clientes se encargará de procesar videos antiguos proporcionados por las cámaras de seguridad para identificar patrones de movimiento y popularidad de productos en tiendas. El sistema generará informes y visualizaciones basados en el análisis de estos videos.

**Alcance del Producto Mínimo Viable (PMV):**
- **Funcionalidades Básicas:**
  - Carga y procesamiento de videos.
  - Detección de movimiento y seguimiento de clientes.
  - Generación de mapas de calor y reportes de productos populares.
- **Limitaciones del PMV:**
  - No incluirá análisis en tiempo real.
  - El análisis se limitará a los videos proporcionados y no a flujos en vivo.
- **Exclusiones:**
  - Integración con sistemas de cámaras en tiempo real.
  - Funcionalidades avanzadas de personalización de reportes.

### 2. Descripción de los Componentes

**Componentes del Sistema:**
1. **Módulo de Carga de Videos:**
   - **Descripción:** Permite a los usuarios subir videos a la plataforma.
   - **Funcionalidad:** Soporta formatos de video comunes y verifica la integridad del archivo.

2. **Módulo de Procesamiento de Videos:**
   - **Descripción:** Analiza los videos para identificar patrones de movimiento y áreas de alta interacción.
   - **Funcionalidad:** Utiliza modelos de visión por computadora (YOLO) para detectar y rastrear clientes y productos.

3. **Módulo de Generación de Reportes:**
   - **Descripción:** Crea mapas de calor y gráficos de interacción basados en el análisis de los videos.
   - **Funcionalidad:** Permite visualizar los datos en formatos gráficos y exportarlos en diversos formatos (PDF, Excel).

4. **Interfaz de Usuario (UI):**
   - **Descripción:** Permite a los usuarios interactuar con el sistema, cargar videos y visualizar reportes.
   - **Funcionalidad:** Diseñada para ser intuitiva y fácil de usar.

### 3. Dimensión del Sistema
**Descripción:**
- **Tiempo Esperado en el Sistema:** El tiempo de procesamiento para cada video dependerá de la longitud y resolución del video, así como de la capacidad del hardware del servidor. Se estima un tiempo promedio de procesamiento de 30 minutos a 1 hora por video de 1 hora de duración.
- **Cantidad de Usuarios:** Se espera que el sistema sea utilizado por 5-10 gerentes de tienda en cada implementación.
- **Peticiones a Recibir:** El sistema deberá manejar múltiples solicitudes simultáneas de carga de videos y generación de reportes. Se espera un volumen de hasta 50 videos por semana en una tienda.
- **Otras Dimensiones:**
  - **Almacenamiento de Datos:** Se necesitará suficiente capacidad para almacenar videos y datos analizados, estimado en varios terabytes.
  - **Escalabilidad:** El sistema debe ser capaz de escalar para soportar el análisis de videos adicionales a medida que se agregan más tiendas.

### 4. Requisitos No Funcionales (Opcional)
- **Seguridad:** El sistema debe asegurar que los videos y los datos analizados estén protegidos contra accesos no autorizados.
- **Rendimiento:** El tiempo de respuesta para la generación de reportes no debe exceder de 5 minutos por video.
- **Usabilidad:** La interfaz debe ser intuitiva y fácil de usar para usuarios sin experiencia técnica.

### 5. Diagrama de Clases
![image](https://github.com/user-attachments/assets/6e8b93c3-13ac-4563-b239-0f2b46f24911)

### 6. Diagrama de Componentes del Sistema

Identificación de Componentes Principales:

- Frontend (Django): Interfaz de usuario donde los gerentes de tienda u otros usuarios pueden subir videos, revisar los resultados, y gestionar sus cuentas.

- Backend (Django): Servidor que maneja las solicitudes desde el frontend, gestiona la lógica de negocio, y coordina la interacción con los módulos de análisis y la base de datos.

- Módulo de Procesamiento (Google Colab + YOLO-Ultralytics): El componente que realiza el análisis de los videos subidos para generar los heatmaps.

- Base de Datos (Django ORM + Posiblemente SQLite o PostgreSQL): Donde se almacenan los usuarios, videos subidos, y resultados de los análisis.

- Sistema de Almacenamiento (Google Drive/Cloud Storage): Para almacenar los videos subidos y procesados por cada usuario.

**Relaciones entre los Componentes:**

- Frontend <-> Backend (Django): El frontend envía los videos al backend para ser procesados y recibe los resultados de los análisis. Backend (Django) <-> Módulo de Procesamiento (Google Colab): El backend envía los videos al módulo de procesamiento en Colab, y recibe los heatmaps generados. Backend <-> Base de Datos: El backend almacena los detalles de los usuarios, videos subidos, y resultados de los análisis en la base de datos. Módulo de Procesamiento <-> Sistema de Almacenamiento: Los videos y resultados procesados pueden ser guardados en un sistema de almacenamiento en la nube, accesible a través del backend.

![image](https://github.com/user-attachments/assets/0d192882-356c-40f1-aa7d-85f2d810e8ed)

### 7. Equipo de Trabajo
1. **David Londono Sánchez (Desarrollador):** Encargado de desarrollar las funcionalidades a nivel de software, y asegurarse de que todo funcione correctamente según los requisitos del proyecto.
2. **David Álvarez Grisales (Analista, Desarrollador):** Encargado de presentar los requisitos del producto, el cómo se definieron las historias de usuario y los criterios de aceptación.
3. **Sara Domínguez Robledo (Arquitecto):** Encargada de diseñar la estructura del sistema, elige las tecnologías a utilizar y define cómo los diferentes componentes del software interactuarán entre sí.
4. **Daniela Arango Gutiérrez (Tester):** Encargada de hacer las pruebas correspondientes y asegurar que todas las funcionalidades trabajen correctamente.
5. **Luis Felipe Urquijo Vargas (Scrum Master):** Encargado de facilitar el proceso de desarrollo del equipo, asegura que se sigan las prácticas ágiles y elimina obstáculos. Coordina las reuniones, y se asegura de que el proyecto avance según lo planeado.

### 8. Alcance de Pruebas
**Historias de Usuario (Backlog):**
- **Probadas:**
  - Carga y procesamiento de videos.
  - Generación de mapas de calor y reportes de productos populares.
- **No Probadas:**
  - Análisis en tiempo real (por no estar incluido en el PMV).
- **Entornos de Prueba:**
  - Entorno de desarrollo y pruebas.
- **Tipo de Pruebas:**
  - Pruebas de funcionalidad.
  - Pruebas de integración.

### 9. Estrategia
**Actividades de Pruebas:**
- **Planeación:**
  - Definición de casos de prueba y criterios de aceptación.
- **Diseño:**
  - Creación de scripts de prueba y configuración del entorno de pruebas.
- **Ejecución:**
  - Realización de pruebas de funcionalidad, integración y rendimiento.
- **Reporte de Resultados:**
  - Documentación de defectos y generación de informes de resultados.

### 10. Recursos y Costos

- Calculamos y simulamos los costos del proyecto dependiendo de varios factores, incluyendo salarios y costos de software. A continuación, presentamos una estimación aproximada para un proyecto de este tipo, considerando un escenario académico o simulado:
Costos de Personal Desarrolladores (2 personas): Suponiendo un costo mensual de $1,500 por desarrollador, y una duración del proyecto de 3 meses. $1,500 * 2 * 3 = $9,000 Arquitecto (1 persona): Suponiendo un costo mensual de $2,000 y 3 meses de proyecto. $2,000 * 3 = $6,000 Scrum Master (1 persona): Suponiendo un costo mensual de $1,700 y 3 meses de proyecto. $1,700 * 3 = $5,100 Analista (1 persona): Suponiendo un costo mensual de $1,500 y 3 meses de proyecto. $1,500 * 3 = $4,500 Total de Costos de Personal: $24,600

- Costos de Software Google Colab Pro+: Para procesamiento intensivo con modelos como YOLO-Ultralytics. $49.99/mes * 3 meses = $150 Almacenamiento en la Nube (Google Drive/Cloud Storage): Dependiendo del uso de espacio. Estimación: $100 por el tiempo del proyecto. Total de Costos de Software: $250

### 11. Tipos de Pruebas y Técnicas
**Tipos de Pruebas:**
- **Caja Negra:** Pruebas funcionales para asegurar que las funcionalidades operan como se espera.
- **Caja Blanca:** Pruebas de integración para asegurar que los componentes del sistema interactúan correctamente.
- **Caja Gris:** Pruebas de rendimiento y seguridad para asegurar que el sistema maneja las cargas y protege los datos adecuadamente.

### 12. Reglas y estilo de Programación

- Nombramiento variables y funciones: usar nombres descriptivos para variables y funciones; nombrar variables en "camelCase" y funciones en "PascalCase".

- Identacion: usar siempre tab como Identacion.

- Longitud de líneas: limitar las líneas de código a 80-100 caracteres para mejorar la legibilidad.

- Comentarios: comentarios claros y concisos para explicar el propósito y las variables implicadas de cada función.

- Espaciado: dejar 2 líneas en blanco para separar funciones, y 3 líneas en blanco para separar clases.


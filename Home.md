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
- **Diagrama de Contexto:** hacer diagrama 

### 1.4 Descripción del Proceso de Interacción

**Gerente de Tienda:**
1. Sube los videos grabados por las cámaras de seguridad a la plataforma.
2. Configura los parámetros de análisis (período de tiempo, áreas de la tienda, etc.).
3. Recibe y revisa los reportes generados (mapas de calor, gráficos de productos populares).
4. Toma decisiones sobre la redistribución de productos basándose en los insights obtenidos.

**Equipo de Marketing:**
1. Accede a los reportes de análisis de clientes.
2. Identifica productos y áreas de alta demanda.
3. Planifica y ejecuta campañas promocionales basadas en los datos.

**Analista de Datos:**
1. Revisa los reportes detallados generados por el sistema.
2. Proporciona recomendaciones estratégicas a la dirección basadas en el análisis de datos históricos.
3. Monitorea cambios en patrones de comportamiento tras la implementación de nuevas estrategias.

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
    - Capturas de pantalla del diseño de la encuesta.
    - Ejemplares de las respuestas recibidas.
    - Gráficos y tablas que muestren el análisis de las respuestas.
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
- **Número de la sesión y fecha:** Sesión 2 - 10/08/2024
- **Técnica seleccionada:** Lluvia de Ideas
  - **Descripción:** Durante esta sesión, organizaremos una lluvia de ideas con el equipo de desarrollo y los principales stakeholders para generar ideas sobre las funcionalidades que debería incluir el sistema y cómo estas podrían satisfacer mejor las necesidades identificadas en la sesión anterior. Nos enfocaremos en explorar soluciones creativas y evaluar la viabilidad técnica de cada propuesta.
  - **Evidencias de la reunión:**
    - Capturas de pantalla de la sesión (si es virtual) o fotos de las notas en pizarra (si es presencial).
    - Listado de ideas generadas durante la sesión.
    - Documentación de las discusiones sobre las propuestas más viables.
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

## Sección 3. User Story Mapping y Backlog del Producto

## Sección 4. Sprint Backlog 

## Sección 5. Prototipos Iniciales

---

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

### 3. Diagrama de Componentes

(Adjuntar diagrama aquí)

### 4. Diseño de la Base de Datos

**Tablas y Campos:**
- **Videos:**
  - `id` (INT, PK)
  - `file_path` (VARCHAR)
  - `upload_date` (DATETIME)
- **Análisis:**
  - `id` (INT, PK)
  - `video_id` (INT, FK)
  - `heatmap_data` (BLOB)
  - `product_interaction_data` (BLOB)
- **Usuarios:**
  - `id` (INT, PK)
  - `name` (VARCHAR)
  - `email` (VARCHAR)
  - `role` (VARCHAR)




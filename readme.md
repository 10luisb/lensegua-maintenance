# Intérprete de Lengua de Señas Guatemalteca (LENSEGUA)

Aplicación para la interpretación de la **Lengua de Señas Guatemalteca (LENSEGUA)** en tiempo real mediante técnicas de inteligencia artificial, visión por computadora y redes neuronales.

Su propósito es demostrar la aplicación de técnicas de inteligencia artificial y visión por computadora en el reconocimiento de señas de LENSEGUA, así como explorar su potencial para contribuir a una comunicación más accesible e inclusiva entre personas sordas y oyentes.

Este proyecto fue desarrollado como parte del proceso de graduación de la carrera de Ingeniería en Ciencias y Sistemas de la Universidad de San Carlos de Guatemala.

## Contenido

- [🎓 Información académica](#info)
- [📖 Descripción del proyecto](#description)
- [🎯 Objetivos](#objectives)
- [⚙️ Funcionalidades principales](#key_features)
- [🛠️ Tecnologías utilizadas](#technologies_used)
- [🧠 Funcionamiento de la aplicación](#app_functionality)
- [📚 Alcance de la aplicación](#scope_app)
- [🌐 Aplicación web](#web)

---

<a name="info"></a>
## 🎓 Información académica

**Universidad de San Carlos de Guatemala**  
**Facultad de Ingeniería**  
**Escuela de Ingeniería en Ciencias y Sistemas**

| Información | Detalle |
|---|---|
| Estudiante | Luis Roberto Boror Yoc |
| Carné universitario | 201403717 |
| Asesor | Ing. Sergio Leonel Gómez Bravo |
| Trabajo académico | Trabajo de graduación |
| Carrera | Ingeniería en Ciencias y Sistemas |
| Fecha de culminación | 19 de noviembre de 2026 |

<a name="description"></a>
## 📖 Descripción del proyecto

Esta aplicación forma parte del trabajo de graduación titulado:

**"APLICACIÓN PARA LA INTERPRETACIÓN DE LENGUAJE DE SEÑAS GUATEMALTECO EN TIEMPO REAL UTILIZANDO INTELIGENCIA ARTIFICIAL"**

El proyecto tiene como finalidad desarrollar una herramienta tecnológica capaz de reconocer e interpretar señas de la Lengua de Señas Guatemalteca (LENSEGUA) mediante el uso de inteligencia artificial.

La aplicación utiliza una cámara para capturar los movimientos realizados por el usuario, procesa la información mediante técnicas de visión por computadora y emplea una red neuronal entrenada para identificar las señas y presentar su interpretación en forma de texto.

Con esta solución se busca contribuir a reducir las barreras de comunicación entre personas sordas y oyentes, promoviendo la accesibilidad y la inclusión en diferentes entornos cotidianos.

<a name="objectives"></a>
## 🎯 Objetivos

### Objetivo general

Desarrollar una aplicación que interprete en tiempo real el lenguaje de señas guatemalteco, con el fin de apoyar, en entornos cotidianos, la comunicación entre personas sordas y oyentes con ayuda de inteligencia artificial.

### Objetivos específicos

1. Entrenar una red neuronal para que sea capaz de capturar y analizar las señas realizadas por el usuario.
2. Evaluar la precisión y eficacia de la aplicación, realizando pruebas en entornos reales.
3. Desarrollar una interfaz de usuario intuitiva y accesible que facilite el uso de la aplicación.
4. Evaluar el impacto social de la aplicación con la comunidad sorda, mediante encuestas y entrevistas que contribuyan a su mejora.

<a name="key_features"></a>
## ⚙️ Funcionalidades principales

- **Interpretación de señas en tiempo real:** reconocimiento de palabras y expresiones previamente registradas y utilizadas durante el entrenamiento.
- **Captura mediante cámara:** obtención de imágenes y movimientos realizados por el usuario.
- **Detección de puntos de referencia:** identificación de las posiciones de las manos, el rostro y el cuerpo mediante MediaPipe.
- **Reconocimiento mediante inteligencia artificial:** clasificación de secuencias de movimientos utilizando una red neuronal LSTM.
- **Visualización de resultados:** presentación de las palabras reconocidas mediante texto en pantalla.
- **Interfaz gráfica:** interacción con el sistema mediante una aplicación de escritorio o una interfaz web.

<a name="technologies_used"></a>
## 🛠️ Tecnologías utilizadas

| Tecnología | Descripción |
|---|---|
| Python | Lenguaje de programación principal. |
| OpenCV | Captura y procesamiento de imágenes. |
| MediaPipe | Detección y extracción de puntos de referencia corporales. |
| TensorFlow | Entrenamiento y ejecución de modelos de inteligencia artificial. |
| Keras | Construcción y configuración de redes neuronales. |
| LSTM | Arquitectura de red neuronal recurrente para el reconocimiento de secuencias de movimientos. |
| PyQt5 | Desarrollo de la interfaz gráfica de escritorio. |
| Flask | Desarrollo de la aplicación web. |
| HTML, CSS y JavaScript | Desarrollo de la interfaz web. |
| Docker | Contenerización y despliegue de la aplicación. |

<a name="app_functionality"></a>
## 🧠 Funcionamiento de la aplicación

El proceso de interpretación comprende las siguientes etapas:

1. **Captura de movimientos:** la cámara obtiene imágenes del usuario mientras realiza una seña.
2. **Detección de puntos de referencia:** MediaPipe Holistic identifica puntos correspondientes a las manos, el rostro y el cuerpo.
3. **Procesamiento de datos:** las coordenadas extraídas se organizan en secuencias de características.
4. **Clasificación:** las secuencias son procesadas por una red neuronal LSTM previamente entrenada.
5. **Interpretación:** el sistema determina la palabra correspondiente según las probabilidades generadas por el modelo.
6. **Presentación del resultado:** la interpretación se muestra en pantalla en formato de texto.

<a name="scope_app"></a>
## 📚 Alcance de la aplicación

La aplicación está orientada al reconocimiento de un conjunto específico de palabras y expresiones de LENSEGUA, organizadas principalmente en las siguientes categorías:

- **Saludos y expresiones de cortesía:** hola, adiós, buenos días, buenas tardes, buenas noches, mucho gusto y por favor.
- **Días de la semana:** lunes, martes, miércoles, jueves, viernes, sábado y domingo.

El reconocimiento se limita a las señas incluidas en el conjunto de entrenamiento del modelo. Por lo tanto, la aplicación no realiza una traducción completa de conversaciones libres en LENSEGUA.

<a name="web"></a>
## 🌐 Aplicación web

El proyecto dispone de una versión web que permite utilizar las funcionalidades de interpretación mediante una cámara compatible con el navegador.

**Acceso a la aplicación:**

https://interprete.201403517.dev

Para obtener mejores resultados, se recomienda utilizar la aplicación en un espacio con iluminación adecuada, mantener las manos visibles durante la ejecución de las señas y ubicarse aproximadamente a un metro de distancia de la cámara.

![demonstration](docs/PruebaApp.png)

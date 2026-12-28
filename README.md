![Ivan Baguena](assets/technical-journal/technical-journal-header.svg)

**Data & AI Engineering · Backend Java y SQL**  
Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM). Curso una especialización en Inteligencia Artificial y Big Data y busco prácticas en IA y datos.

[Portfolio web](https://ivabagba.github.io/PortfolioWeb-Agente/) · [Contacto](mailto:baguena.delabandera.ivan@gmail.com)

## Tecnologías

**IA y Big Data**  
![Python](https://img.shields.io/badge/Python-343D49?style=flat&logo=python&logoColor=8CC5F0) ![NumPy](https://img.shields.io/badge/NumPy-343D49?style=flat&logo=numpy&logoColor=8AC8ED) ![Keras](https://img.shields.io/badge/Keras-343D49?style=flat&logo=keras&logoColor=FF7883) ![SQL](https://img.shields.io/badge/SQL-343D49?style=flat)

**Backend y bases de datos**  
![Java](https://img.shields.io/badge/Java-343D49?style=flat&logo=openjdk&logoColor=F4AB79) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-343D49?style=flat&logo=springboot&logoColor=9ED884) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-343D49?style=flat&logo=postgresql&logoColor=8BBCEF) ![Hibernate](https://img.shields.io/badge/Hibernate-343D49?style=flat&logo=hibernate&logoColor=D8C89B) ![REST](https://img.shields.io/badge/REST-343D49?style=flat)

**Interfaces**  
![Kotlin](https://img.shields.io/badge/Kotlin-343D49?style=flat&logo=kotlin&logoColor=C4A5F9) ![Compose Multiplatform](https://img.shields.io/badge/Compose_Multiplatform-343D49?style=flat&logo=jetpackcompose&logoColor=87D6BF) ![HTML5](https://img.shields.io/badge/HTML5-343D49?style=flat&logo=html5&logoColor=FF9A7F) ![CSS3](https://img.shields.io/badge/CSS3-343D49?style=flat) ![JavaScript](https://img.shields.io/badge/JavaScript-343D49?style=flat&logo=javascript&logoColor=F4DC73)

**Herramientas**  
![Git](https://img.shields.io/badge/Git-343D49?style=flat&logo=git&logoColor=FF9C87) ![GitHub](https://img.shields.io/badge/GitHub-343D49?style=flat&logo=github&logoColor=FFFFFF) ![Docker](https://img.shields.io/badge/Docker-343D49?style=flat&logo=docker&logoColor=82CCFA) ![Postman](https://img.shields.io/badge/Postman-343D49?style=flat&logo=postman&logoColor=FFAE83)

## Proyectos

<a name="eventide"></a>
<h3><img src="assets/technical-journal/eventide-card.svg" alt="Eventide"></h3>

Eventide es una aplicación multiplataforma para gestionar eventos educativos, su visibilidad por colectivos y las inscripciones.

[Proyecto completo · arquitectura y documentación](https://github.com/IvaBagba/Eventide)

[![Ver código de la API · Spring Boot](assets/technical-journal/eventide-api.svg)](https://github.com/IvaBagba/Eventide_Api)
[![Ver código del cliente · Compose Multiplatform](assets/technical-journal/eventide-client.svg)](https://github.com/IvaBagba/Eventide_App)

**Decisión técnica:** un evento puede seguir visible aunque las inscripciones estén cerradas. Las reglas se centralizan en el backend. [Visibilidad e inscripción en Spring Boot](https://github.com/IvaBagba/Eventide_Api/blob/d87a9e09fcecd166023157a5c0402f4fd2e373f2/src/main/java/com/IvaBagba/EventideApi/Services/EventsService.java#L110-L187) · [Actualización del cliente](https://github.com/IvaBagba/Eventide_App/blob/ce9c05125e3590d18b0ab9b77bca37db07950ab5/composeApp/src/commonMain/kotlin/com/ivabagba/eventide_app/viewModel/EventMainVm.kt#L88-L127).

<details>
<summary>Qué puedes hacer con Eventide</summary>

- Consultar los eventos disponibles y ver sus detalles.
- Apuntarte a eventos con la inscripción abierta o cancelar tu inscripción.
- Crear, editar y gestionar eventos desde el área de administración.

</details>

<a name="pdana-5"></a>
<h3><img src="assets/technical-journal/pdana-card.svg" alt="P.DANA-5 · Detección de niveles de agua"></h3>

Proyecto académico de equipo con Python y Keras para detectar niveles de agua peligrosos a partir de imágenes de una cámara fija. Los experimentos iniciales de redes densas están registrados en la rama de desarrollo; la calibración y la evaluación final siguen pendientes.

[![Código y metodología de P.DANA-5](assets/technical-journal/pdana-repo.svg)](https://github.com/IvaBagba/P.DANA-5)
[![Notebook de experimentos y calibración](assets/technical-journal/pdana-notebook.svg)](https://github.com/IvaBagba/P.DANA-5/blob/834b4812f5929100858f3e85044a0e7527470571/notebooks/practica_dana.ipynb)

**Decisión metodológica:** separar la selección del modelo por validación de la calibración del umbral de alerta y reservar los datos de test para la evaluación final.

<details>
<summary>Qué incluye P.DANA-5</summary>

- Clasificación de imágenes mediante redes neuronales densas y convolucionales.
- Comparación de variantes de activación, regularización y optimización.
- Selección del modelo, calibración del umbral y evaluación de falsas alarmas y riadas sin aviso según la metodología del proyecto.

</details>

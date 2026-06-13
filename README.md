# ¡Hola! Soy Vicente 👋
### Software Developer | .NET, C# & Cloud Architecture

Bienvenido a mi perfil de GitHub. Aquí encontrarás una muestra de mi trayectoria en ingeniería de software, combinando el desarrollo de ecosistemas empresariales privados con proyectos de código abierto.

---

## 🛠️ Proyectos Destacados

### 🏥 Evacua — Sistema Integral de Gestión (API + Web + Móvil)
*Nota: Código fuente privado por derechos de propiedad intelectual y privacidad de datos (HealthTech).*

Un ecosistema multiplataforma integral desarrollado desde cero en colaboración con personal sanitario. El sistema digitaliza y automatiza el seguimiento diario de pacientes con patologías disfuncionales intestinales, sustituyendo los antiguos registros en papel por una solución cloud resiliente en tiempo real que optimiza los tiempos de diagnóstico médico.

* **Mi Rol:** Desarrollador Único (End-to-End). Análisis de requisitos, diseño de bases de datos, arquitectura del backend, desarrollo de las aplicaciones cliente y despliegue en la nube.
* **Backend:** RESTful API desarrollada en **.NET 9** con **Entity Framework Core**.
* **Frontend Web & Mobile App:** Interfaz unificada con **Blazor Hybrid**, compartiendo componentes y lógica de negocio entre plataformas.
* **Persistencia & Sincronización:** Infraestructura cloud en **Azure SQL Server** combinada con **SQLite** local en el dispositivo móvil para almacenamiento e inserción de datos en modo 100% offline (sincronización automática al recuperar conectividad).

```mermaid
graph TD
    A[App Móvil - Blazor Hybrid] -->|Sincronización / HTTPS| B(Web API - .NET 9)
    C[Panel Web Sanitario - Blazor] -->|Consultas REST / HTTPS| B
    A -->|Persistencia Offline| D[(Base de Datos Local - SQLite)]
    B -->|Entity Framework Core| E[(Cloud Database - Azure SQL)]
```
#### 🖼️ Vista de la Interfaz

| Panel de Control Sanitario (Web) | Aplicación del Paciente (Móvil) |
| :---: | :---: |
| **Dashboard Principal** <br> <img width="450" alt="PANEL SANITARIO" src="https://github.com/user-attachments/assets/2e311a44-4e9d-4a29-be88-f73e934ddb0e" /> | **Dashboard del Paciente** <br> <img width="160" alt="PACIETE_DASHBOARD" src="https://github.com/user-attachments/assets/91831a1b-f0a7-43c9-8a72-df27024548fc" /> |
| **Gestión de Mis Pacientes** <br> <img width="450" alt="MIS PACIENTES" src="https://github.com/user-attachments/assets/6a2c3a4f-8894-4699-9c47-866ef6366712" /> | **Módulo de Tratamientos** <br> <img width="160" alt="PACIENTE_TRATAMIENTOS" src="https://github.com/user-attachments/assets/21d76a94-5cb9-4ebb-9257-a7ca1dd8935b" /> |
| **Administración de Catálogos** <br> <img width="450" alt="MIS CATALOGOS" src="https://github.com/user-attachments/assets/ded204ec-1239-4b7d-bc51-762d0073eaa2" /> | **Analítica y Estadísticas (Historial)** <br> <img width="160" alt="PACIENTE_ESTADISTICAS2" src="https://github.com/user-attachments/assets/b16e254d-434e-442a-b747-2ba1d3bf852c" /> |
| | **Evolución y Gráficas** <br> <img width="160" alt="PACIENTE_ESTADISTICAS1" src="https://github.com/user-attachments/assets/3d6c29ac-baab-4a09-9ccb-7cb8c3ecbde1" /> |
| | **Configuración del Perfil** <br> <img width="160" alt="PACIENTE_CONFIGURACION" src="https://github.com/user-attachments/assets/8a3ecc39-d108-4610-bb82-e39ad0d6a11b" /> |

---

---

### 📊 Integrador de Pedidos Multiformato (Software a Medida para Cliente)
*Aplicación de escritorio para Windows diseñada para centralizar flujos de venta fragmentados procedentes de múltiples plataformas de e-commerce.*

* **El Problema:** El cliente recibía datos de ventas en formatos heterogéneos (PDFs, CSVs, Excels) dispersos en varias plataformas.
* **La Solución (Proceso ETL):** Desarrollé un software que procesa, parsea y unifica de forma automática toda la información entrante en una base de datos relacional centralizada. El sistema incluye un módulo de analítica visual con gráficos interactivos e historial de facturación.
* **Tecnologías:** C#, .NET, Windows Desktop Architecture, SQL, Librerías de procesamiento de documentos y motores gráficos locales.

#### 🖼️ Vista de la Interfaz

**1. Panel principal**
<img width="1534" height="944" alt="PRINCIPAL" src="https://github.com/user-attachments/assets/9c54ffdf-ea12-4019-a72e-bd4b3d703e66" />

---

**2. Módulo de Carga e Ingesta de Datos (Proceso ETL)**
El sistema permite al usuario arrastrar o seleccionar los archivos heterogéneos (PDF, CSV o Excel). En esta pantalla se gestiona la lectura automática y el mapeo de los datos hacia la base de datos unificada.
<img width="1917" height="1042" alt="CARGA DE DATOS" src="https://github.com/user-attachments/assets/cd01701e-9152-4703-9c11-a93b69b913a0" />

---

**3. Albaranes**
El sistema permite visualizar el historico de los halbaranes cargados
<img width="1920" height="1041" alt="ALBARANES-censor" src="https://github.com/user-attachments/assets/227c8099-1433-4264-9d9e-9b9fd05fc493" />

---

**4. Panel de Envios*
El sistema permite visualizar los envios y muestra aquellos que tienen un albaran correspondientes y los que no ha encontrado entre los albaranes
<img width="1916" height="1041" alt="ENVIOS-censor" src="https://github.com/user-attachments/assets/13197755-4e8f-47ab-a541-14dc874b48d4" />

---

**5. Panel de Analítica Visual e Historial**
Una vez procesados los pedidos, el software centraliza la información en un cuadro de mando con gráficos interactivos que permiten filtrar las ventas por fechas, plataformas y analizar el histórico completo de facturación.
<img width="1907" height="650" alt="DASHBOARD_ARTICULOS-censor" src="https://github.com/user-attachments/assets/21957729-2bc0-4b44-aad2-60bae316e21c" />
<img width="1585" height="666" alt="DASHBOARD_RENTABILIDAD-censor" src="https://github.com/user-attachments/assets/69224a0b-9c5a-4c64-bca3-9cb038ebd4a4" />

---

### 💰 Gestor Financiero Personal Inteligente (La Caixa)
*Herramienta nativa de Windows orientada a la contabilidad analítica personal mediante la automatización de procesamiento bancario.*

* **Características:** El software permite la ingesta de extractos mensuales descargados directamente de la banca online. Cuenta con un motor de reglas que categoriza de forma inteligente los movimientos en función de los conceptos bancarios detectados.
* **Interfaz:** Panel visual interactivo que segrega gastos/ingresos por categorías críticas y permite la gestión dinámica de etiquetas por parte del usuario para un control presupuestario estricto.
* **Tecnologías:** C#, .NET, MVVM, persistencia local y algoritmos de parseo de texto.

#### 🖼️ Vista de la Interfaz

**1. Panel principal**
Panel con el resumen anual de los mesees cargados
<img width="1920" height="1080" alt="RESUMEN-censor" src="https://github.com/user-attachments/assets/5e8fff04-bc5e-4dad-bab7-219203f171d7" />

---

**2. Panel Categorias**
Panel con el resumen por categorias
<img width="1920" height="1080" alt="CATEGORIAS-censor" src="https://github.com/user-attachments/assets/0ca1af53-0ef3-4ff9-92fd-3dff1e181028" />

---

**3. Panel Categorias**
Panel que gestiona la carga de los archivos obtenidos desde el banco
<img width="1914" height="369" alt="CARGAR" src="https://github.com/user-attachments/assets/a8d266c6-0d1a-4b31-b092-a83b17d7e19d" />

---

### 🎓 Math Quest — RPG Educativo 2D
*¡Proyecto de Código Abierto! Videojuego de rol e interacción social desarrollado en Unity orientado a la enseñanza de matemáticas para niños mediante un motor de misiones modular.*

* **Características:** Arquitectura desacoplada basada en Scriptable Objects, sistema de inventario y tracking de misiones por proximidad.
* 🔗 **[Ver Repositorio del Juego y Documentación](https://github.com/axhion/JUEGOMATES)**

---

### 🤖 Juego de cartas educativo de robótica — Proyecto Final de Grado (PFG)
*Videojuego de cartas centrado en aplicar conceptos básicos de programación. Consiste en recorrer un tablero de juego mediante el uso de cartas de acción, con el fin de alcanzar la meta antes que el oponente.
Actualmente, el juego existe en formato físico como un juego de mesa. El propósito es trasladar este concepto al mundo digital para permitir partidas a distancia dentro de una misma red informática.*

* **Concepto:** A través de dinámicas de juego orientadas al ocio, los niños aprenden de forma intuitiva conceptos fundamentales de la programación: estructuras de control (`if/else`), bucles lógicos, gestión de recursos e inyección/limpieza de "virus" informáticos.
#### 🧰 Tecnologías e Infraestructura del Proyecto

* **Desarrollo Core:** **Unity** como motor de ejecución en tiempo real y **C#** como lenguaje de programación orientado a objetos y eventos.
* **Diseño e Interfaz (UI/UX):** **Adobe Illustrator** para el arte vectorial de las cartas y componentes visuales; **Adobe XD** para el prototipado e interacción de la interfaz del tablero.
* **Gestión y Planificación:** **HacknPlan** para la gestión del ciclo de vida del software bajo metodología **Scrum** (organización de hitos y *sprints*).
* **Documentación Técnica:** **Overleaf (LaTeX)** para la redacción académica de la memoria, **Lucidchart** para el modelado de diagramas de flujo y arquitectura, y **Google Sheets** para el balance de datos y mecánicas.

#### 🖼️ Vista de la Interfaz

<img width="1130" height="619" alt="Ejecutando Cartas" src="https://github.com/user-attachments/assets/fe85c56e-e5bb-4bbc-b287-264d952d8fe4" />
<img width="1136" height="630" alt="Ganador" src="https://github.com/user-attachments/assets/ed2019ac-61e1-48b7-bff3-63e04eba8272" />
<img width="1106" height="620" alt="pierdesTurno" src="https://github.com/user-attachments/assets/f48e6a1f-7911-4dac-a487-b84eeb3db3b1" />
<img width="1111" height="626" alt="TurnoEn Penalizacion" src="https://github.com/user-attachments/assets/83764758-cedd-4c1e-9182-6c998a11c618" />
<img width="527" height="229" alt="trampa no afecta" src="https://github.com/user-attachments/assets/2af02c21-d14c-475e-81c5-66d52169a836" />
<img width="1110" height="629" alt="Zona de juego - copia" src="https://github.com/user-attachments/assets/00a962cf-a7f7-4608-b893-53b151b5d83c" />

---

## 🧰 Tecnologías y Herramientas

* **Lenguajes & Frameworks:** C#, .NET 9 (Web API), Blazor Hybrid, SQL, WPF.
* **Cloud & Datos:** Microsoft Azure, SQL Server, Entity Framework Core, SQLite.
* **Game Development:** Unity 2D.
* **Herramientas de Entorno:** Git, GitHub.



# SG Centro Deportivo Universitario

Sistema de gestión de eventos deportivos universitarios (usuarios, eventos con cupo, reservas y asistencia) en **C# / .NET 8**, **Blazor Server** y **SQLite (EF Core)**, organizado con **Clean Architecture**.

Proyecto colaborativo de la Facultad de Informática de la UNLP, desarrollado por [IacobucciB](https://github.com/IacobucciB), [NemeNull](https://github.com/NemeNull), [Lucas-Rodriguez00](https://github.com/Lucas-Rodriguez00) e [InfinioKneza](https://github.com/InfinioKneza).

---

## Capturas

![Listado de eventos visto por un administrador, con las acciones habilitadas según sus permisos](docs/captura.png)

| Permisos por usuario | Regla de cupo | Eventos con cupo |
|---|---|---|
| ![Personas con sus permisos](docs/captura-personas.png) | ![Reserva rechazada por falta de cupo](docs/captura-cupo.png) | ![Eventos futuros con cupo disponible](docs/captura-eventos-con-cupo.png) |
| Cada usuario tiene solo los permisos que se le asignan. | `AltaReservaUseCase` rechaza la reserva con `CupoExcedidoException`. | El evento que ya está completo no aparece. |

<sub>Las capturas usan datos de demostración.</sub>

---

## Funcionalidades

- **Registro y login** con contraseña hasheada (SHA-256). El primer usuario que se registra queda como administrador.
- **Permisos granulares por usuario**: hay 9 (`EventoAlta`, `ReservaBaja`, `UsuarioModificacion`, etc.) y se verifican dentro de cada caso de uso.
- **ABM de personas, eventos y reservas**, con control de cupo y duplicados.
- **Registro de asistencia** (`Pendiente`, `Presente` o `Ausente`) y consultas de eventos con cupo y de asistentes.

| Caso de uso | Reglas que aplica, en orden |
|---|---|
| `AltaReservaUseCase` | permiso → existen la persona y el evento → **hay cupo** → **no hay duplicado** → estado `Pendiente` |
| `AltaEventoDeportivoUseCase` | permiso → validador (fecha futura, cupo > 0, duración > 0) → existe el responsable |
| `BajaEventoDeportivoUseCase` | permiso → existe el evento → **no tiene reservas** |
| `BajaPersonaUseCase` | permiso → existe la persona → **no es responsable de eventos ni tiene reservas** |
| `RegistrarPersonaUseCase` | validador → si es el primer usuario, le asigna **todos** los permisos |

---

## Arquitectura

Tres proyectos. Las dependencias apuntan hacia el núcleo (`Aplicacion`), que no referencia a EF Core ni a ASP.NET.

| Proyecto | Referencia a | Contenido |
|---|---|---|
| `CentroEventos.Aplicacion` | — (sin paquetes NuGet) | Entidades, interfaces (`IRepositorio*`, `IServicio*`), validadores, excepciones de dominio y 18 casos de uso |
| `CentroEventos.Repositorios` | `Aplicacion`, EF Core Sqlite 9.0.6 | `DbContext` y repositorios en SQL (EF Core) y en TXT |
| `CentroEventos.UI` | `Aplicacion`, `Repositorios` | Blazor Server: páginas `.razor` y `Program.cs` como *composition root* |

```mermaid
flowchart TB
    subgraph UI["CentroEventos.UI · Blazor Server"]
        direction LR
        PAGES["Páginas .razor"]
        DI["Program.cs<br/>composition root"]
    end

    subgraph APP["CentroEventos.Aplicacion · núcleo sin dependencias externas"]
        direction LR
        UC["18 casos de uso"]
        RULES["Validadores<br/>Excepciones de dominio"]
        ENT["Entidades · Enums"]
        PORTS["Puertos<br/>IRepositorio* · IServicio*"]
        SRV["Servicios<br/>Hash · Sesión · Autorización"]
    end

    subgraph INF["CentroEventos.Repositorios · infraestructura"]
        direction LR
        SQL["Repositorio*SQL<br/>EF Core"]
        TXT["Repositorio*TXT<br/>archivos de texto"]
    end

    DB[("SQLite<br/>CentroEventos.db")]

    PAGES -->|inyecta y ejecuta| UC
    UC --> RULES
    UC --> ENT
    UC --> PORTS
    SRV -.->|implementa| PORTS
    SQL -.->|implementa| PORTS
    TXT -.->|implementa| PORTS
    DI -.->|registra| SQL
    SQL --> DB
```

---

## Modelo de datos

```mermaid
erDiagram
    Persona ||--o{ Reserva : "hace"
    EventoDeportivo ||--o{ Reserva : "recibe"
    Persona ||--o{ EventoDeportivo : "es responsable de"

    Persona {
        int Id PK
        string DNI
        string Nombre
        string Apellido
        string Email
        string Telefono
        string Contrasena "hash SHA-256 en hex"
        string ListaPermisos "JSON con los valores del enum Permiso"
    }
    EventoDeportivo {
        int Id PK
        string Nombre
        string Descripcion
        datetime FechaHoraInicio
        double DuracionHoras
        int CupoMaximo
        int ResponsableId "ref. logica a Persona.Id"
    }
    Reserva {
        int Id PK
        int PersonaId "ref. logica a Persona.Id"
        int EventoDeportivoId "ref. logica a EventoDeportivo.Id"
        datetime FechaAltaReserva
        int EstadoAsistencia "enum"
    }
```

- **Las relaciones son lógicas.** El esquema no tiene foreign keys, así que la integridad la garantizan los casos de uso: validan la existencia en las altas y bloquean las bajas con dependientes.
- `ListaPermisos` es un `List<Permiso>` que EF Core guarda en una columna `TEXT` como array JSON (por ejemplo `[1,8]`).

---

## Cómo correrlo localmente

**Requisito:** [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/IacobucciB/SG-CentroDeportivoUniversitario-NET.git
cd SG-CentroDeportivoUniversitario-NET/CentroEventos/CentroEventos.UI
dotnet run
```

La app queda en **http://localhost:5295**. Para compilar toda la solución, desde `CentroEventos/` corré `dotnet build CentroEventos.sln`.

- La base no se versiona. En el primer arranque se crea vacía en el directorio de trabajo, ya que la cadena es `Data Source=CentroEventos.db`. Por eso conviene correr `dotnet run` desde `CentroEventos.UI/`.
- El primer usuario que se registra (*Iniciar Sesión → Registrarse*) recibe todos los permisos y desde ahí puede crear usuarios y asignarles permisos.

---

## Decisiones técnicas

- **Inversión de dependencias y persistencia intercambiable.** `Aplicacion` define los puertos y no conoce EF Core ni Blazor. Cada repositorio tiene una implementación SQLite (EF Core) y otra en archivos de texto. Para cambiar de almacenamiento alcanza con modificar tres líneas de `Program.cs`, sin tocar los casos de uso.
- **Un caso de uso por operación.** Cada una de las 18 clases tiene un único `Ejecutar` y siempre sigue el mismo orden: **autorización → validación → reglas contra los repositorios → persistencia**.
- **Autorización en el núcleo.** Todas las altas, bajas y modificaciones verifican el permiso con `IServicioAutorizacion`, salvo el auto-registro y la edición del propio perfil. La UI solo oculta botones, por comodidad.
- **Validación en dos niveles y errores tipados.** Los validadores sin estado revisan formato y campos obligatorios. Las reglas que necesitan datos (cupo, duplicados, dependencias) viven en el caso de uso. Los errores se lanzan como excepciones de dominio (`CupoExcedidoException`, `DuplicadoException`, `FalloAutorizacionException`, etc.).
- **`DbContext` de vida corta.** Cada operación de repositorio abre y descarta su propio contexto, así que Blazor Server nunca comparte un `DbContext` entre eventos del mismo circuito. Esto importa porque `DbContext` no es thread-safe.
- **Arranque sin configuración.** `EnsureCreated()` genera el esquema al iniciar y el primer registro se convierte en administrador, sin usuarios ni datos precargados.

---

## English (short version)

**University Sports Center Management System**: manages users, sports events with limited capacity, bookings and attendance. Built with **C# / .NET 8, Blazor Server and SQLite (EF Core)** following **Clean Architecture**. It is a collaborative project from the School of Computer Science (Facultad de Informática) at UNLP.

- **Architecture.** `Aplicacion` is the core: entities, ports, validators and 18 use cases, with no external packages. `Repositorios` implements the ports with EF Core + SQLite, plus an alternative plain-text version. `UI` is a Blazor Server app and acts as the composition root.
- **Business logic.** Each use case runs authorization → validation → repository-backed rules → persistence. Rules cover capacity, duplicate bookings and blocked deletions. The 9 per-user permissions are enforced inside the use cases.
- **Run it.** With the .NET 8 SDK, run `cd CentroEventos/CentroEventos.UI && dotnet run` and open http://localhost:5295. The first user to register becomes the administrator.

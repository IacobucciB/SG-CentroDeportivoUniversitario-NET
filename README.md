# SG Centro Deportivo Universitario

Sistema de gestión de eventos deportivos universitarios (usuarios, eventos con cupo, reservas y asistencia) en **C# / .NET 8**, **Blazor Server** y **SQLite (EF Core)**, organizado con **Clean Architecture**.

Proyecto colaborativo de la Facultad de Informática de la UNLP, desarrollado por [IacobucciB](https://github.com/IacobucciB), [NemeNull](https://github.com/NemeNull), [Lucas-Rodriguez00](https://github.com/Lucas-Rodriguez00) e [InfinioKneza](https://github.com/InfinioKneza).

---

## Capturas

![Listado de eventos visto por un administrador, con las acciones habilitadas según sus permisos](docs/captura.png)

| Permisos granulares por usuario | Regla de cupo aplicada por el caso de uso | Consulta de eventos con cupo |
|---|---|---|
| ![Personas con sus permisos](docs/captura-personas.png) | ![Reserva rechazada por falta de cupo](docs/captura-cupo.png) | ![Eventos futuros con cupo disponible](docs/captura-eventos-con-cupo.png) |
| El primer usuario registrado tiene todos los permisos y el resto solo los que se les asignan. | `AltaReservaUseCase` lanza `CupoExcedidoException` y la UI muestra el mensaje. | La "Clínica de Tenis" (cupo 2, ya completo) no aparece en la lista. |

<sub>Las capturas usan datos de demostración.</sub>

---

## Funcionalidades

- **Registro y login** con contraseña hasheada (SHA-256). **El primer usuario que se registra recibe todos los permisos** y queda como administrador inicial.
- **Autorización por permisos granulares**: 9 permisos (`EventoAlta`, `ReservaBaja`, `UsuarioModificacion`, etc.) que se asignan por usuario. Se verifican **dentro de cada caso de uso**, no solo en la UI.
- **ABM de personas** con asignación de permisos. Cada usuario puede editar sus propios datos aunque no tenga `UsuarioModificacion`.
- **ABM de eventos deportivos**: nombre, descripción, fecha de inicio, duración, cupo máximo y responsable.
- **Reservas** con control de cupo, de duplicados y de que la persona y el evento existan. Toda reserva nace en estado `Pendiente`.
- **Registro de asistencia**: cada reserva pasa a `Presente` o `Ausente`.
- **Consultas**: eventos futuros con cupo disponible y reservas con asistencia `Presente`.
- **Integridad en las bajas**: no se puede borrar un evento que tiene reservas, ni a una persona que es responsable de un evento o tiene reservas.

### Reglas de negocio por caso de uso

| Caso de uso | Reglas que aplica, en orden |
|---|---|
| `AltaReservaUseCase` | permiso `ReservaAlta` → existe la persona → existe el evento → hay cupo (`reservas < CupoMaximo`) → no hay duplicado → fija la fecha y el estado `Pendiente` |
| `AltaEventoDeportivoUseCase` | permiso `EventoAlta` → validador (campos obligatorios, fecha futura, cupo > 0, duración > 0) → existe el responsable |
| `BajaEventoDeportivoUseCase` | permiso `EventoBaja` → existe el evento → **no tiene reservas** |
| `BajaPersonaUseCase` | permiso `UsuarioBaja` → existe la persona → **no es responsable de eventos** → **no tiene reservas** |
| `ModificarPersonaUseCase` | es el mismo usuario **o** tiene `UsuarioModificacion` → la persona existe |
| `RegistrarPersonaUseCase` | validador → si no hay personas registradas, asigna **todos** los permisos |
| `ListarEventosConCupoDisponibleUseCase` | eventos con `FechaHoraInicio` futura y `reservas < CupoMaximo` |

---

## Arquitectura

La solución tiene tres proyectos. Las dependencias apuntan hacia el núcleo (`Aplicacion`), que no referencia a EF Core ni a ASP.NET.

| Proyecto | Tipo | Referencia a | Contenido |
|---|---|---|---|
| `CentroEventos.Aplicacion` | Class library (net8.0) | — (sin paquetes NuGet) | Entidades, enums, excepciones de dominio, **interfaces** (`IRepositorio*`, `IServicio*`), validadores, servicios y 18 casos de uso |
| `CentroEventos.Repositorios` | Class library (net8.0) | `Aplicacion` + `Microsoft.EntityFrameworkCore.Sqlite` 9.0.6 | `CentroEventosContext`, inicialización de la base e implementaciones de los repositorios en **SQL (EF Core)** y en **TXT** |
| `CentroEventos.UI` | Blazor Web App (Interactive Server) | `Aplicacion`, `Repositorios` | Páginas `.razor` y `Program.cs` como *composition root* (registro en el contenedor de DI) |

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

### Anatomía de un caso de uso

Cada operación es una clase con un único método `Ejecutar`. Recibe sus dependencias por constructor primario (C# 12) y sigue siempre el mismo orden: **autorización → validación → reglas contra los repositorios → persistencia**.

```csharp
public class AltaReservaUseCase(
    IRepositorioReserva repositorioReserva,
    IRepositorioEventoDeportivo repositorioEventoDeportivo,
    IRepositorioPersona repositorioPersona,
    IServicioAutorizacion servicioAutorizacion)
{
    public void Ejecutar(Reserva datosReserva, int idUsuario)
    {
        if (!servicioAutorizacion.PoseeElPermiso(idUsuario, Permiso.ReservaAlta))
            throw new FalloAutorizacionException("No tiene permiso para realizar esta acción.");
        // ... existencia de persona y evento
        var reservasEvento = repositorioReserva.ListarReservasPorEvento(datosReserva.EventoDeportivoId);
        if (reservasEvento.Count >= evento.CupoMaximo)
            throw new CupoExcedidoException("No hay cupo disponible para este evento.");
        if (repositorioReserva.ExisteReserva(datosReserva.PersonaId, datosReserva.EventoDeportivoId))
            throw new DuplicadoException("La persona ya tiene una reserva para este evento.");
        // ... fecha de alta, estado Pendiente y persistencia
    }
}
```

### Estructura

```
CentroEventos/
├── CentroEventos.Aplicacion/
│   ├── Entidades/        Persona, EventoDeportivo, Reserva
│   ├── Enumerativos/     Permiso, EstadoAsistencia
│   ├── Excepciones/      CupoExcedido, Duplicado, EntidadNotFound, FalloAutorizacion, OperacionInvalida, Validacion
│   ├── Interfaces/       IRepositorio{Persona,EventoDeportivo,Reserva}, IServicio{Autorizacion,Hash,Sesion}
│   ├── Servicios/        ServicioAutorizacionProvisorio, ServicioHash, ServicioSesion
│   ├── UseCase/          Alta/Baja/Modificar/Listar/Obtener + RegistrarPersona
│   └── Validadores/      PersonaValidador, EventoDeportivoValidador, ReservaValidador
├── CentroEventos.Repositorios/
│   ├── CentroEventosContext.cs, CentroEventosSqlite.cs
│   └── Repositorio{Persona,EventoDeportivo,Reserva}{SQL,TXT}.cs
└── CentroEventos.UI/
    ├── Program.cs
    └── Components/Pages/ ...
```

---

## Modelo de datos

EF Core crea las tablas con `EnsureCreated()` a partir de las entidades.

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

- **Las relaciones son lógicas**: el esquema no define foreign keys, así que la integridad referencial la garantizan los casos de uso (existencia en las altas y bloqueo de bajas con dependientes).
- `Persona.ListaPermisos` es un `List<Permiso>` que EF Core guarda como colección primitiva en una columna `TEXT` con un array JSON (por ejemplo `[1,8]`).
- Enums: `Permiso` = `EventoAlta`, `EventoModificacion`, `EventoBaja`, `ReservaAlta`, `ReservaModificacion`, `ReservaBaja`, `UsuarioAlta`, `UsuarioModificacion`, `UsuarioBaja`. `EstadoAsistencia` = `Pendiente`, `Presente`, `Ausente`.

---

## Cómo correrlo localmente

**Requisito:** [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). Los proyectos apuntan a `net8.0`.

```bash
git clone https://github.com/IacobucciB/SG-CentroDeportivoUniversitario-NET.git
cd SG-CentroDeportivoUniversitario-NET/CentroEventos/CentroEventos.UI
dotnet run
```

La app queda en **http://localhost:5295** (perfil `http` de `Properties/launchSettings.json`).

Detalles a tener en cuenta:

- **Compilar toda la solución**, desde `CentroEventos/`:
  ```bash
  dotnet build CentroEventos.sln
  ```
- **Base de datos.** La cadena de conexión es `Data Source=CentroEventos.db`, relativa al directorio de trabajo. Por eso conviene ejecutar `dotnet run` desde `CentroEventos.UI/`. La base no se versiona: en el primer arranque se crea vacía con su esquema.
- **Primer usuario = administrador.** Entrá a *Iniciar Sesión → Registrarse*. El primer usuario que se registra recibe todos los permisos y desde ahí puede crear otros usuarios y asignarles permisos.

---

## Decisiones técnicas

- **Inversión de dependencias.** `Aplicacion` define los puertos (`IRepositorio*`, `IServicioAutorizacion`, `IServicioHash`, `IServicioSesion`) y no conoce EF Core ni Blazor. `Repositorios` los implementa y el `Program.cs` de la UI elige la implementación en el contenedor de DI.
- **Persistencia intercambiable.** Cada repositorio tiene dos implementaciones, una en SQLite con EF Core y otra en archivos de texto. Para cambiar de almacenamiento alcanza con modificar tres líneas de registro en `Program.cs`, sin tocar los casos de uso. La versión TXT viene de una etapa anterior del proyecto y hoy no está registrada.
- **Un caso de uso por operación.** Son 18 clases chicas, cada una con un `Ejecutar` y solo las dependencias que necesita. Se registran como `Transient` y las páginas Razor las inyectan directamente.
- **Autorización en el núcleo.** Todas las altas, bajas y modificaciones, salvo el auto-registro, verifican el permiso con `IServicioAutorizacion`, que consulta los permisos guardados del usuario. La UI además oculta los botones según esos mismos permisos, pero esa es una capa de conveniencia y no la de seguridad.
- **Validación en dos niveles.** Los validadores no tienen estado y revisan formato y campos obligatorios. Las reglas que necesitan datos (cupo, duplicados, existencia, dependencias) viven en el caso de uso, que tiene acceso a los repositorios.
- **Excepciones de dominio tipadas.** Los errores se lanzan como `CupoExcedidoException`, `DuplicadoException`, `EntidadNotFoundException`, `FalloAutorizacionException`, `OperacionInvalidaException` y `ValidacionException`, y la UI los muestra como mensajes.
- **`DbContext` de vida corta.** Cada método de repositorio abre y descarta su propio `CentroEventosContext`, así que un circuito de Blazor Server nunca comparte el mismo contexto entre eventos (`DbContext` no es thread-safe).
- **Esquema sin migraciones.** Se usa `Database.EnsureCreated()` al arrancar y, si la base es nueva, `PRAGMA journal_mode=DELETE`, que la deja como un único archivo, sin `-wal` ni `-shm`.
- **Sesión por circuito.** `ServicioSesion` se registra como `Scoped`, que en Blazor Server equivale a uno por conexión. Expone el evento `OnSesionCambiada` para que el menú y el home se refresquen cuando cambia la sesión.
- **Bootstrap del administrador.** En lugar de cargar un usuario admin fijo, el primer registro recibe todos los permisos (`RegistrarPersonaUseCase`).

---

## English (short version)

**University Sports Center Management System**: manages users, sports events with limited capacity, bookings and attendance. Built with **C# / .NET 8, Blazor Server and SQLite (EF Core)** following **Clean Architecture**. It is a collaborative project from the School of Computer Science (Facultad de Informática) at UNLP, by the four contributors listed above.

- **Architecture.** `CentroEventos.Aplicacion` is the core: entities, domain exceptions, validators, 18 use cases and the repository/service interfaces, with no external packages. `CentroEventos.Repositorios` implements the repositories with EF Core + SQLite (plus an alternative plain-text implementation). `CentroEventos.UI` is a Blazor Server app whose `Program.cs` acts as the composition root.
- **Business logic.** Each use case runs authorization → validation → repository-backed rules → persistence. Rules include booking capacity, duplicate bookings, blocking deletion of events with bookings or of people with events or bookings, and granting full permissions to the first registered user.
- **Authorization.** There are 9 per-user permissions, checked inside the use cases, not only in the UI.
- **Run it.** With the .NET 8 SDK, run `cd CentroEventos/CentroEventos.UI && dotnet run` and open http://localhost:5295. The first user to register becomes the administrator.

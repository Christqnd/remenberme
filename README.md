# Remenberme: una app que te obliga a estudiar inglés cada día

Aplicación de escritorio para Windows que convierte el estudio de inglés en un hábito diario: propone un plan, verifica que cumplas el mínimo del día y, hasta entonces, te quita las distracciones de en medio. Un tutor con IA genera lecturas nuevas y corrige tus respuestas.

> **El código es privado.** Este repositorio muestra qué hace la aplicación, cómo está construida y algunas pantallas. Puedo enseñar el código en un proceso de selección.

## Qué hace

- **Plan:** calendario de cumplimiento y contenido de cada semana del nivel A1 al A2, una hora al día: gramática, vocabulario, comprensión oral y expresión escrita.
- **Mínimo diario verificado** de 20 minutos: repasar tarjetas, aprobar una lectura con al menos 4 de 5 y sumar estudio activo.
- **Tutor con IA (Claude):** cada día crea una lectura sobre el tema de la semana y corrige las respuestas.
- **Bloqueo de distracciones:** hasta cumplir el mínimo, minimiza o cierra YouTube, Netflix, redes sociales y juegos.
- **Recordatorios progresivos:** un aviso, luego uno insistente y después la ventana de estudio cada 30 minutos.
- **Compromiso con Beeminder** (opcional): pone dinero en juego si no cumples.
- **Comodines:** dos al mes para emergencias.

## Cómo está construida

```mermaid
flowchart TB
    subgraph renderer["Interfaz · renderer aislado"]
        vistas["Hoy · Conversar · Historial · Plan · Vocabulario · Ajustes"]
    end

    subgraph main["Proceso principal · Electron + Node.js"]
        direction LR
        tutor["Tutor<br/>lecturas y corrección"]
        reglas["Reglas del día<br/>mínimo, racha y comodines"]
        agenda["Agenda de recordatorios<br/>revisa cada 30 s"]
        vigia["Vigilante de ventanas"]
        datos[("Datos locales<br/>claves cifradas con safeStorage")]
        agenda --> reglas
        vigia --> reglas
        reglas --> datos
    end

    vistas <-- "puente IPC acotado (preload)" --> main
    tutor -- "SDK de Anthropic<br/>salida con esquema JSON" --> claude["API de Claude"]
    reglas -- "progreso opcional" --> bee["Beeminder API"]
    ps["PowerShell sin ventana"] -- "ventana en primer plano" --> vigia
    vigia -- "minimizar o cerrar" --> win["Ventanas de Windows"]
```

### Un día con Remenberme

```mermaid
flowchart TD
    inicio(["Empieza el día"]) --> bloqueado{"¿Mínimo cumplido?"}
    bloqueado -- No --> hora{"¿Ya pasó la hora<br/>de bloqueo?"}
    hora -- Sí --> vigila["Si se abre YouTube, Netflix, redes o juegos:<br/>se minimiza o se cierra y aparece la app"]
    hora -- No --> espera["Uso normal"]
    vigila --> avisos["Recordatorios: aviso a la hora fijada,<br/>otro a los 15 min y la ventana<br/>de estudio cada 30 min"]
    avisos --> estudio["Estudiar"]
    espera --> estudio
    estudio --> t["1 · Repasar las tarjetas pendientes"]
    t --> l["2 · Lectura del tutor: 4 de 5 aciertos"]
    l --> m["3 · Sumar 20 min de estudio activo"]
    m --> ok(["Día desbloqueado · la racha suma"])
    bloqueado -- Sí --> ok
    comodin["Comodín: 2 al mes"] -.-> ok
```

| Parte | Tecnología |
|---|---|
| Aplicación | Electron, Node.js, JavaScript |
| IA | Claude mediante el SDK oficial de Anthropic, con salidas estructuradas |
| Sistema | PowerShell en segundo plano para detectar la ventana activa; bandeja e inicio automático de Windows |
| Seguridad | API keys y tokens guardados cifrados en el equipo, nunca en el código; la interfaz accede al sistema solo a través de un puente IPC acotado |
| Calidad | Comprobación de sintaxis y prueba de arranque con datos temporales |

## Pantallas

Capturas de la prueba de arranque, que usa datos temporales y no activa el bloqueo. Por eso la pantalla de hoy avisa de que falta la API key.

| | |
|---|---|
| ![Hoy](capturas/01-hoy.png) **Hoy:** los tres pasos del mínimo y el estado del bloqueo | ![Plan](capturas/02-plan.png) **Plan:** calendario de cumplimiento y contenido de cada semana |
| ![Vocabulario](capturas/03-vocabulario.png) **Vocabulario:** palabras del plan y propias, tarjetas pendientes y audio | ![Historial](capturas/04-historial.png) **Historial:** lecturas y conversaciones de cada día |
| ![Detalle de un día](capturas/05-dia.png) **Detalle de un día:** errores para repasar y lecturas con audio | ![Ajustes](capturas/06-ajustes.png) **Ajustes:** horario, mínimos, comodines y lista de bloqueo |

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)

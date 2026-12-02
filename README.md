# Remenberme: una app que te obliga a estudiar inglés cada día

Aplicación de escritorio para Windows que convierte el estudio de inglés en un hábito diario: propone un plan, verifica que cumplas el mínimo del día y, hasta entonces, te quita las distracciones de en medio. Un tutor con IA genera lecturas nuevas y corrige tus respuestas.

> **El código es privado.** Este repositorio muestra qué hace la aplicación y cómo está construida. Puedo enseñar el código en un proceso de selección.

## Qué hace

- **Plan de 12 semanas** del nivel A1 al A2, una hora al día: gramática, vocabulario, comprensión oral y expresión escrita.
- **Mínimo diario verificado** de 20 minutos: repasar tarjetas, aprobar una lectura con al menos 4 de 5 y sumar estudio activo.
- **Tutor con IA (Claude):** cada día crea una lectura sobre el tema de la semana y corrige las respuestas.
- **Bloqueo de distracciones:** hasta cumplir el mínimo, minimiza o cierra YouTube, Netflix, redes sociales y juegos.
- **Recordatorios progresivos:** un aviso, luego uno insistente y después la ventana de estudio cada 30 minutos.
- **Compromiso con Beeminder** (opcional): pone dinero en juego si no cumples.
- **Comodines:** dos al mes para emergencias.

## Cómo está construida

```mermaid
flowchart LR
    ui["Interfaz<br/>(renderer)"] <-->|"IPC seguro<br/>preload"| main["Proceso principal<br/>Electron · Node.js"]
    main --> claude["API de Claude<br/>(Anthropic SDK)"]
    main --> bee["Beeminder API"]
    main --> so["Windows<br/>bandeja, inicio automático,<br/>control de ventanas"]
    main --> datos[("Datos locales<br/>y claves cifradas")]
```

| Parte | Tecnología |
|---|---|
| Aplicación | Electron, Node.js, JavaScript |
| IA | Claude mediante el SDK oficial de Anthropic |
| Seguridad | API keys y tokens guardados cifrados en el equipo, nunca en el código; la interfaz accede al sistema solo a través de un puente IPC acotado |
| Calidad | Comprobación de sintaxis y prueba de arranque con datos temporales |

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)

# Pulso Productivo — Extensión Chrome de Productividad

Extensión para Google Chrome (Manifest V3) y tablero de productividad local con tareas manuales, alertas, gráficos por actividad, frases motivacionales y exportación a PDF. Sin logins ni bases de datos.

Repositorio: https://github.com/urielcsof/Pulso-productividad

Extensión publicada: ficha pública en https://www.chromeextensions.org/pulso-productivo/ (versión 1.0.1, gratuita).

## Qué hace

- **Tareas manuales:** captura tus tareas y dales seguimiento sin depender de otra app.
- **Actividad y alertas:** registra tu actividad y recibe alertas para no perder el ritmo.
- **Gráficos por actividad:** visualiza en qué se te va el tiempo y cómo rindes por actividad.
- **Frases motivacionales:** mensajes para mantener el impulso durante el día.
- **Reporte en PDF:** exporta tu productividad en un reporte PDF generado 100% en local.
- **Simulador de la extensión:** prueba cómo se ve y se comporta la extensión antes de instalarla.
- **Exportación para Chrome Web Store:** genera el paquete instalable de la extensión (Manifest V3) listo para subir a la tienda.
- **Privado por diseño:** todo se guarda en local, en tu equipo. No hay cuentas, no hay servidores y no se recopilan datos.

## Stack

- React 19 + TypeScript
- Vite 8
- Tailwind CSS 4
- jsPDF (reportes en PDF)
- JSZip (empaquetado de la extensión)
- Google Gen AI SDK (`@google/genai`)
- Express (servidor)

## Instalación y uso

Requisitos: Node.js 20 o superior.

```bash
git clone https://github.com/urielcsof/Pulso-productividad.git
cd Pulso-productividad
npm install
```

Para arrancar el tablero en desarrollo:

```bash
npm run dev
```

La app queda disponible en `http://localhost:3000`.

Otros comandos:

```bash
npm run build    # compila la app para producción
npm run preview  # sirve la compilación local
npm run lint     # revisa tipos con TypeScript
```

Para usar la extensión en Chrome, genera el paquete desde el tablero (opción de exportación a Chrome Web Store) y carga el resultado como extensión.

## Estructura del proyecto

```text
Pulso-productividad/
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── components/      # Tareas, actividad, gráficos, simulador de la extensión,
│   │                    # exportación a la tienda y pie de página
│   ├── data/            # Frases motivacionales
│   ├── types/
│   └── utils/           # Almacenamiento local, exportación a PDF
│                        # y construcción del paquete de la extensión
├── public/
├── index.html
├── package.json
├── vite.config.ts
└── .env.example
```

## Autor

Uriel Chávez Sánchez — https://github.com/urielcsof

# MirrorMind

Prototipo web de bienestar emocional que explora el análisis de la voz y del rostro para ayudar a la persona a reconocer cómo se siente.

> Proyecto académico. No es una herramienta de diagnóstico ni reemplaza la atención profesional.

## Funciones

- Bienvenida y configuración del perfil.
- Registro por voz y por cámara, con permiso del navegador.
- Pantalla de análisis con desglose emocional.
- Seguimiento del progreso y perfil personal.

Algunas pantallas son simulaciones del prototipo.

## Tecnologías

React, TypeScript, Vite, Radix UI, Recharts, TensorFlow.js y face-api.js.

## Ejecutar en local

```bash
npm install
npm run dev
```

Para compilar: `npm run build` (el resultado queda en `build/`).

## Despliegue

El `Jenkinsfile` compila y publica en Netlify. Requiere una credencial de Jenkins de tipo *Secret text* con el ID `netlify-auth-token`.

## Diseño y equipo

Prototipo original en [Figma](https://www.figma.com/design/lbVXUMOA8mdmGuyBuIit3M/MirrorMind-UX-UI-Design). Desarrollado en equipo; las contribuciones se pueden consultar en el historial de commits.

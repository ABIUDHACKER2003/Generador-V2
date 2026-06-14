# Generador de infografías de producción TV

App en React + Vite + Tailwind para crear infografías profesionales de producción
de TV: cámaras y planos, escaleta/rundown, flujo de producción, línea de tiempo,
monitores de cabina y personal de operación. Incluye autoguardado y exportación a PDF
(botón "Imprimir / PDF").

## Probar en local

```bash
npm install
npm run dev
```

Abre la URL que aparece (normalmente http://localhost:5173).

## Compilar para producción

```bash
npm run build      # genera la carpeta dist/
npm run preview    # previsualiza el build
```

## Desplegar en Vercel

### Opción A — Vercel CLI (la más rápida)

```bash
npm i -g vercel    # instala la CLI (una sola vez)
vercel             # desde la carpeta del proyecto
```

La primera vez te pedirá iniciar sesión y crear/enlazar el proyecto. Vercel detecta
Vite automáticamente, así que puedes aceptar todas las opciones por defecto. Para la
versión de producción con dominio final:

```bash
vercel --prod
```

### Opción B — GitHub + Vercel (deploy automático)

1. Sube esta carpeta a un repositorio en GitHub.
2. En https://vercel.com entra a **Add New → Project** e importa el repo.
3. Vercel detecta Vite solo. Deja la configuración por defecto y pulsa **Deploy**.

A partir de ahí, cada `git push` vuelve a desplegar automáticamente.

## Notas técnicas

- Los proyectos guardados y el autoguardado usan `localStorage` del navegador
  (los datos quedan en el dispositivo de cada usuario).
- Configuración de build de Vercel (autodetectada): comando `npm run build`,
  carpeta de salida `dist`.

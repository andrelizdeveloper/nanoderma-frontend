# NANODERMA Frontend

Sitio web de una sola página con los **casos de éxito de NANODERMA** de Gerardo Lizarán. Muestra información del producto, casos con fotos, avances, tips, videos y una sección de comentarios de los visitantes.

Se publica en GitHub Pages: <https://gerardo-nanoderma.github.io/nanoderma-frontend>

## 🧰 Tecnologías

- [Astro](https://astro.build) 4 (páginas y componentes estáticos)
- [React](https://react.dev) 18 (componentes interactivos, hidratados con `client:*`)
- [Tailwind CSS](https://tailwindcss.com) 3 (estilos)
- TypeScript
- [Axios](https://axios-http.com) para consumir la API REST de Supabase (comentarios)
- Prettier + `prettier-plugin-astro` (formato)

## 📁 Estructura del proyecto

```text
/
├── .github/workflows/        # CI/deploy (ci.yml) y automatizaciones de Claude
├── public/                   # Archivos estáticos (favicon.svg, images/)
├── src/
│   ├── api/index.ts          # Cliente axios y llamadas a Supabase (comentarios)
│   ├── components/           # Componentes reutilizables
│   │   ├── buttons/          # PurpleButton.tsx, WhiteButton.tsx
│   │   ├── Footer.astro
│   │   └── Topbar.astro
│   ├── helpers/              # Utilidades (baseUrl.ts, dateHelper.ts)
│   ├── layouts/Layout.astro  # Layout base de las páginas
│   ├── pages/index.astro     # Única página; compone todas las secciones
│   ├── sections/main-page/   # Secciones de la página principal
│   │   ├── HeaderSection.astro
│   │   ├── InfoSection.astro
│   │   ├── CasosSection.tsx
│   │   ├── AvancesSection.astro
│   │   ├── MiTrabajoSection.astro
│   │   ├── TipsSection.astro
│   │   ├── VideosSection.tsx
│   │   └── CommentsSection.tsx
│   └── env.d.ts
├── astro.config.mjs          # Integraciones, `site` y `base` (/nanoderma-frontend)
├── tailwind.config.mjs
├── tsconfig.json
└── package.json
```

Las secciones de `index.astro` se muestran en este orden: Header, Info, Casos, Avances, Mi trabajo, Tips y Comentarios.

## 🧞 Comandos

Se ejecutan desde la raíz del proyecto (se recomienda Node.js 22, la versión usada en CI):

| Comando                | Acción                                                  |
| :--------------------- | :------------------------------------------------------ |
| `npm install`          | Instala las dependencias                                |
| `npm run dev`          | Inicia el servidor local en `localhost:4321`            |
| `npm run build`        | Valida con `astro check` y genera el sitio en `./dist/` |
| `npm run preview`      | Previsualiza el build localmente                        |
| `npm run format`       | Formatea el código con Prettier                         |
| `npm run format:check` | Verifica el formato (lo exige el CI)                    |

## 📏 Reglas del proyecto

- **Formato:** Prettier es obligatorio (4 espacios, comillas simples, punto y coma, `printWidth` 100, `trailingComma: all`). Ejecuta `npm run format` antes de hacer commit.
- **CI:** cada PR a `main` ejecuta `npm run build` (incluye `astro check`) y `npm run format:check`; ambos deben pasar.
- **Despliegue:** cada push a `main` despliega automáticamente a GitHub Pages. No se debe subir código que no compile a `main`.
- **Rutas y assets:** el sitio se sirve bajo el `base` `/nanoderma-frontend`. Usa el helper `baseUrl` (`src/helpers/baseUrl.ts`) para construir rutas a archivos de `public/`; no uses rutas absolutas fijas.
- **Astro vs React:** usa componentes `.astro` para contenido estático y `.tsx` solo cuando se necesite interactividad (estado, eventos, llamadas a la API). Hidrátalos con `client:visible` o `client:load` según corresponda.
- **Organización:** las secciones de la página van en `src/sections/`, los componentes reutilizables en `src/components/`, las llamadas HTTP en `src/api/` y las funciones auxiliares en `src/helpers/`.
- **Estilos:** usa clases de Tailwind; evita CSS propio salvo que sea necesario.
- **Imports:** agrúpalos con comentarios de categoría (`// Modules`, `// Components`, `// Sections`), como en el código existente.
- **Idioma:** el contenido del sitio está en español.
- **Estructura de commits/PR:** cambios pequeños y enfocados, siempre mediante Pull Request hacia `main`.

## 🔌 API de comentarios

Los comentarios se guardan en una tabla `comments` de Supabase, consumida vía REST desde `src/api/index.ts`:

- `getCommentsApi()` → lista los comentarios, ordenados por `id` ascendente.
- `postCommentApi(data)` → crea un comentario (`date`, `name`, `comment`, `imgLink`).

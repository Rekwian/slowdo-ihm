# Slowdo

> **Just one task, no pressure.**

Slowdo is an anti-productive to-do app that helps reduce everyday mental overload.
Instead of an endless list, **one task becomes your priority each day**. Move forward at your own pace, without guilt.

## ✨ Features

- 🎯 **One priority task per day**: Slowdo picks it for you
- 🔄 **Re-roll**: feel like doing something else? Ask for another task
- ➕ **Guided task creation** in 3 gentle steps:
  1. What's the goal of the task?
  2. How does it feel: light ☁️ or heavy 🪨?
  3. Is there a deadline? (optional)
- 📋 **Task list**: pending / completed, mark as done or undone, delete
- 📱 **Installable PWA**: works like a native app, offline-capable
- 🌍 **Multilingual**: English and French, with browser language detection
- 🔍 **SEO-ready** landing page and a *How to install* guide

## 🧰 Tech stack

| Area | Tools |
| --- | --- |
| Framework | [Nuxt 4](https://nuxt.com), [Vue 3](https://vuejs.org), TypeScript |
| Templating / Styles | Pug, CSS, Stylelint |
| i18n | [@nuxtjs/i18n](https://i18n.nuxtjs.org) |
| PWA | [@vite-pwa/nuxt](https://vite-pwa-org.netlify.app) |
| Forms validation | [Regle](https://reglejs.dev) |
| Utilities | [VueUse](https://vueuse.org), date-fns, Temporal polyfill, Vue Datepicker |
| SEO / Analytics | [Nuxt SEO](https://nuxtseo.com), Vercel Analytics |
| Runtime / Package manager | [Bun](https://bun.sh) |

## 📁 Project structure

```
.
├── app/
│   ├── assets/          # CSS and transitions
│   ├── components/      # block/, ui/, icons/
│   ├── composables/     # useTodo, useIdb (local storage)
│   ├── entity/          # Task model
│   ├── layouts/
│   ├── pages/
│   │   ├── index.vue            # Landing page
│   │   ├── how-to-install.vue   # PWA installation guide
│   │   └── app/                 # The application (SPA)
│   ├── plugins/
│   └── regle-config.ts  # Validation config
├── i18n/
│   ├── i18n.config.ts
│   └── locales/         # en.json, fr.json
├── public/              # Static assets
├── nuxt.config.ts
├── Dockerfile
└── compose.yaml
```

> The `/app/**` routes are rendered client-side only (`ssr: false`); the rest is server-side rendered.

## 🚀 Getting started

### Prerequisites

- [Bun](https://bun.sh) (recommended, used by the lockfile and Docker image)

### Installation

```bash
bun install
```

### Environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `NUXT_PUBLIC_BASE_URL` | Public base URL of the site (i18n, SEO) | `http://localhost:3000` |

### Development

```bash
bun run dev
```

The app is available at http://localhost:3000.

### Scripts

| Command | Description |
| --- | --- |
| `bun run dev` | Start the development server |
| `bun run build` | Build for production |
| `bun run generate` | Generate a static version |
| `bun run preview` | Preview the production build |
| `bun run lint:css` | Lint styles with Stylelint |

## 🐳 Deployment

### Docker

```bash
docker build -t slowdo-ihm .
docker run -p 3000:3000 slowdo-ihm
```

### Docker Compose + Traefik

`compose.yaml` runs the built `.output` with Bun behind a [Traefik](https://traefik.io) reverse proxy
(HTTPS via Let's Encrypt). It expects an external `traefik-network` overlay network.
Update the `Host(...)` rule (default `slowdo.localhost`) to match your domain.

```bash
bun run build
docker stack deploy -c compose.yaml slowdo
```

## 🔒 Data & privacy

Tasks are stored **locally in your browser**. Each installation (browser or installed PWA)
has its own storage: data is not automatically transferred between devices.

## 🤝 Contributing

1. Fork the project
2. Create a branch (`git checkout -b feat/my-feature`)
3. Run `bun run lint:css` before committing
4. Open a pull request

## 📄 License

To be defined.

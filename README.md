# Edinburgh Leisure Timetables

Clean timetable viewer built with Vite + React + Tailwind CSS.

## Data source

The app uses Edinburgh Leisure's timetable endpoint:

- `GET /wp-json/el/v1/timetable/category`
- `category_id=34`
- `post_id=<venue id>`

The repo is preconfigured with multiple pool venues:

- Royal Commonwealth Pool (`3272`)
- Ainslie Park Leisure Centre (`3253`)
- Drumbrae Leisure Centre (`3259`)
- Dalry Swim Centre (`3260`)
- Glenogle Swim Centre (`3263`)
- Leith Victoria Swim Centre (`3266`)
- Portobello Swim Centre (`3270`)
- Warrender Swim Centre (`3277`)
- Gracemount Leisure Centre (`3262`)
- Currie Community High School (`10849`)
- Queensferry High School (`3271`)
- Wester Hailes High School (`3276`)

More feeds can be added in `scripts/fetch-schedules.mjs`.

## How it works

Because browser CORS blocks direct client-side calls from GitHub Pages, the deploy workflow fetches live timetable data during build and writes it to:

- `public/data/schedules.json`

The frontend reads `./data/schedules.json` only.

## Local dev

```bash
npm install
npm run fetch:data
npm run dev
```

## Build

```bash
npm run build:with-data
```

## Deploy

GitHub Pages deploys automatically via `.github/workflows/deploy-pages.yml` on:

- pushes to `main`
- manual run (`workflow_dispatch`)
- every 2 hours (scheduled refresh)

## Releases & Versioning

- Release It runs on push to `main` via `.github/workflows/release.yml`.
- Conventional Commits determine version bumps.
- Releases update `package.json`, `package-lock.json`, and `CHANGELOG.md`, then publish a GitHub Release.
- The app is not published to npm.
- Deployed app shows the current package version in the header.

## Contributing

Please see [`CONTRIBUTING.md`](./CONTRIBUTING.md).

# AGENTS.md — henry-quiz (recursos.soyhenry.com)

Guía para agentes (Claude Code, Codex) que trabajan en este repo. `CLAUDE.md` solo importa este
archivo.

## Qué es

- Sitio estático (HTML y assets, sin build) que Vercel sirve en `recursos.soyhenry.com`.
- Aloja:
  - quizzes (`quiz-*.html`) y landings de descargables;
  - las imágenes de los mails (`mail/`);
  - los datos de dos secciones de soyhenry.com: las masterclasses (`masterclasses.json`) y las guías (`guias.json`).
- Lo que está en la raíz es lo que se publica. No hay `package.json`. Los scripts de `scripts/` corren con Node 20, que es el que usa CI.
- Lo editan también personas de contenido y marketing, no solo devs.

## Comandos

```bash
node scripts/validate-masterclasses.mjs     # tiene que terminar en ✓
node scripts/validate-guias.mjs             # tiene que terminar en ✓
git diff --name-status origin/staging HEAD | node scripts/check-masterclasses-touched.mjs   # avisa si tocaste una masterclass por fuera del JSON
```

## Masterclasses: `masterclasses.json`

- `soyhenry.com/live-sessions` (el hub) y `soyhenry.com/live-sessions/<slug>` (la página de cada una) se arman leyendo este JSON. Las URLs viejas `soyhenry.com/masterclasses/…` redirigen ahí.
- Para sumar o cambiar una masterclass:
  1. subí las imágenes nuevas a la raíz;
  2. editá el JSON (copiá una parecida);
  3. corré el validador.
  
  Qué va en cada campo: [MASTERCLASSES.md](MASTERCLASSES.md).
- Las `landing-*.html` de masterclasses no se editan: un cambio de contenido de una masterclass va al JSON.
  - Si la masterclass tiene `landing` en el JSON, su página la arma soyhenry.com y el HTML de este repo, si existe, no llega al sitio.
  - Las masterclasses viejas sin `landing` en el JSON (todas con fecha pasada) siguen sirviendo su `landing-*.html` desde este repo, sin redirect en `vercel.json`. Son historial de lives que ya pasaron.
  - Agregarles un redirect es una tarea aparte. Se hace en `vercel.json`, con la regla de las masterclasses.

### Datos que tiene que traer el pedido de una masterclass nueva

Son datos de producto: no se infieren ni se copian de otra masterclass.

- **El form de HubSpot del live (`landing.formId`).**
  - Cada form dispara sus propios mails en SendGrid. Sin `formId`, la landing usa el form genérico y no salen los mails de este live.
  - Si el pedido dice que no hay form propio, o no lo trae, la masterclass se carga sin `formId` y el PR dice que va a usar el form genérico.
  - **Nunca un `formId` inventado ni el de otra masterclass.** Copiar una entrada copia también su `formId`: hay que borrarlo o reemplazarlo.
  - El form tiene que tener los mismos campos que `landing.hubspot`, más `masterclass_fecha_evento`.
- **Los campos:**
  - obligatorios: `slug`, `nombre`, `desc`, `carrera`, `fecha` (con zona horaria), `fechaCorta`, `fechaLarga`, `hora`, `banner`, `speakers` (`nombre` y `rol`), `link`;
  - opcionales: `tema`, `formato`, `duracionMin` (60 si no va) y, por speaker, `foto`, `bio` y `logo`;
  - `landing`: `hubspot` (con `masterclass_nombre`), `formId`, `hero`, `bloques`, `grabaciones` (cuando haya video) y `pixelContentName`.
- Lo que el pedido no trae queda afuera, y el PR lo lista junto con el resultado del validador.

### Reglas del JSON de masterclasses

- `landing.hubspot.masterclass_nombre` no se cambia con la campaña corriendo: es la condición de entrada del flow de mails en HubSpot. No siempre es igual a `nombre`.
- El `slug` es la URL (`/live-sessions/<slug>`) y no se cambia una vez publicado: rompería los links de las campañas.
- `fecha` va con zona horaria (`2026-09-24T19:00:00-03:00`). Decide sola si la masterclass es próxima o pasada; después de la clase solo hace falta sumar el video en `grabaciones`.
- `carrera`, `tema` y `formato` van con el texto exacto de MASTERCLASSES.md: si no coincide, la masterclass desaparece o queda fuera del filtro.
- `schemaVersion` no se toca.
- El contrato completo está en fe-c-landing (`docs/superpowers/specs/2026-09-18-migracion-masterclasses-a-soyhenry-design.md`, §4 y §8). Si cambia allá, se actualiza `scripts/validate-masterclasses.mjs`.

## Guías: `guias.json`

- `soyhenry.com/guias` y `soyhenry.com/guias/<slug>` leen `guias.json`. Cómo cargar una guía: [GUIAS.md](GUIAS.md).
- Para sumar una: subí el PDF a la raíz, editá el JSON y corré `node scripts/validate-guias.mjs`.
- El `slug` no se cambia. `carrera` tiene que ser una de las seis que acepta el validador; para sumar otra hay que cambiar el validador y el schema de fe-c-landing.
- `tipo` decide el contrato:
  - `pdf` necesita `pdf` y `landing`;
  - `externo` necesita `url` y no lleva `landing`.
- Para reemplazar un PDF, subilo con un nombre nuevo (se cachea una hora). `schemaVersion` no se toca.
- Los textos de las guías van en español neutro, sin voseo ("Descarga", no "Descargá").
- `guias.html` y las `landing-*.html` de guías redirigen con 301 (`vercel.json`) y no se editan. La excepción es `landing-reporte-futuro-del-trabajo.html`, que sigue viva porque captura el lead con su propio form.

## Imágenes y archivos

- Para cambiar una imagen o un PDF publicado, subí un archivo con nombre nuevo y actualizá el JSON: las imágenes se cachean una hora.
- `mail/` tiene las imágenes de los mails (`recursos.soyhenry.com/mail/<nombre>`). **No se borran ni se reemplazan**: los mails ya enviados las siguen pidiendo. Los nombres van en minúsculas, sin espacios ni tildes. Ver [mail/README.md](mail/README.md).
- El repo pesa cerca de 290 MB por los PDFs y los videos. Agregá binarios grandes solo si la tarea lo pide.

## Ramas, commits y deploy

- La rama base es `staging`: los cambios de un agente salen de `origin/staging` y entran por PR a `staging`, que tiene su propio preview en Vercel. `main` es producción y recibe el cambio en un PR aparte desde `staging`. Ninguna de las dos tiene ruleset ni protección. Quién aprueba y mergea cada PR lo define el Project en Factory.
- Los PR se mergean con merge commit (`Merge pull request #N`).
- Checks del PR: no hay checks requeridos.
  - `validate` (validadores) y `reminder` corren según los archivos tocados.
  - `Vercel` y `Vercel Preview Comments` corren siempre.
  - `revalidate` sale "skipping" en el PR.
- El PR completa la plantilla `.github/PULL_REQUEST_TEMPLATE.md`, que trae el checklist de masterclasses.
- Commits: `type(scope): descripción en español, en minúscula`. El scope es la sección o el componente que cambia (`live`, `henry-live`, `masterclass`, `live-sessions`, `mail`, `landing-…`). Ejemplo: `feat(live): portadas nuevas de los 4 lives de enero 2027`.
- Merge a `main` = deploy de producción en Vercel (integración de git), en menos de un minuto. Producción: `https://recursos.soyhenry.com`.
- Cuando el deploy termina, `revalidate-masterclasses.yml` y `revalidate-guias.yml` le avisan a soyhenry.com, que toma el cambio en segundos (o en una hora como mucho).
- No hace falta ningún deploy de soyhenry.com.

## CI

- `validate-masterclasses.yml` y `validate-guias.yml` corren los validadores en cada PR o push que toque el JSON, las imágenes o los PDFs. Fallan si el JSON no cumple el contrato. No son checks requeridos, pero un rojo quiere decir que soyhenry.com va a descartar esa entrada.
- `masterclasses-reminder.yml` avisa en el PR cuando un cambio toca una masterclass por fuera del JSON. No bloquea.
- Los workflows de revalidación usan los secrets `MASTERCLASSES_REVALIDATE_SECRET` y `GUIDES_REVALIDATE_SECRET`. Sin ellos no fallan: solo avisan que falta el secret.

## Cómo verificar sin romper nada

- **Antes del PR:** los validadores en ✓, y `check-masterclasses-touched.mjs` sin avisos inesperados.
- **No hagas polling ni loops contra `recursos.soyhenry.com`**, ni `curl` en un `while` ni un navegador que recarga. El sitio tiene la protección anti-DDoS de Vercel: un par de loops de espera la dispararon y el host empezó a responder 403 a todo lo que no es un navegador, incluido soyhenry.com, que lee de acá el JSON y las imágenes.
- **Para saber si un deploy terminó, preguntale a GitHub, no al sitio.** Vercel publica un deployment de GitHub por cada deploy:

  ```bash
  gh api "repos/Henry-Devs/henry-quiz/deployments?sha=<sha>&environment=Production" --jq '.[0].id'
  gh api "repos/Henry-Devs/henry-quiz/deployments/<id>/statuses" --jq '.[0].state'   # success
  ```

  También sirve el run de `revalidate-*` sobre `main`, que termina en `{"revalidated":true}`.
- **Health check:** un solo request a `https://recursos.soyhenry.com/masterclasses.json` o `/guias.json`, que tienen que responder 200 con el cambio.

## Entorno en el sandbox de Factory

- No hace falta ningún secreto para editar ni para validar. Solo `node` y `gh` (este último, para el estado de deploys).
- Los secrets de revalidación viven en GitHub Actions y no se usan desde el sandbox.

## Prohibiciones

- Editar las `landing-*.html` de masterclasses o guías (ver sus secciones), o meter contenido de una masterclass o guía en HTML en lugar del JSON.
- Inventar o reutilizar un `formId`, cambiar un `slug` publicado, o cambiar `masterclass_nombre` con la campaña corriendo.
- Borrar o reemplazar archivos de `mail/`, o imágenes y PDFs ya publicados.
- Hacer polling contra `recursos.soyhenry.com`.

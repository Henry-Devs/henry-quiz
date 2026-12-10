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
git diff --name-status origin/main HEAD | node scripts/check-masterclasses-touched.mjs   # avisa si tocaste una masterclass por fuera del JSON
```

## Masterclasses: `masterclasses.json`

- `soyhenry.com/live-sessions` (el hub) y `soyhenry.com/live-sessions/<slug>` (la página de cada una) se arman leyendo este JSON. Las URLs viejas `soyhenry.com/masterclasses/…` redirigen ahí.
- Para sumar o cambiar una masterclass:
  1. subí las imágenes nuevas a la raíz;
  2. editá el JSON (copiá una parecida);
  3. corré el validador.
  
  Qué va en cada campo: [MASTERCLASSES.md](MASTERCLASSES.md).
- Una masterclass con `landing` en el JSON tiene su página sola en soyhenry.com, y su `landing-*.html` de este repo, si existe, no se edita: ese cambio no llega a soyhenry.com.
- ⚠️ a confirmar: hay masterclasses sin `landing` en el JSON cuya `landing-*.html` sigue publicada sin redirect (por ejemplo `landing-mcp-wallbit.html`). El CLAUDE.md anterior decía que la única HTML publicada era la de AI Engineering 101. Antes de editar una `landing-*.html`, mirá si `vercel.json` la redirige y si la masterclass tiene `landing` en el JSON.
- Cuando una landing HTML de masterclass deja de usarse, su slug se suma a la regla de redirect de `vercel.json`.

### Regla dura: el form de HubSpot y los campos se piden antes de cargar

Antes de escribir una masterclass nueva en `masterclasses.json`:

1. **Pedí el form de HubSpot del live.** El form ID va en `landing.formId`.
   - Cada form dispara sus propios mails en SendGrid. Sin `formId`, la landing usa el form genérico y no salen los mails de este live.
   - Si la persona dice explícitamente que no tiene form propio, se sigue sin `formId`.
   - **Nunca inventes un `formId` ni dejes el de otra masterclass.** Copiar una entrada copia también su `formId`: borralo o reemplazalo.
   - Si no hay respuesta, cargá la masterclass sin `formId` y avisá que va a usar el form genérico.
   - El form tiene que tener los mismos campos que `landing.hubspot`, más `masterclass_fecha_evento`.
2. **Listá todos los campos en un solo mensaje**, incluidos los opcionales:
   - obligatorios: `slug`, `nombre`, `desc`, `carrera`, `fecha` (con zona horaria), `fechaCorta`, `fechaLarga`, `hora`, `banner`, `speakers` (`nombre` y `rol`), `link`;
   - opcionales: `tema`, `formato`, `duracionMin` (60 si no va) y, por speaker, `foto`, `bio` y `logo`;
   - `landing`: `hubspot` (con `masterclass_nombre`), `formId`, `hero`, `bloques`, `grabaciones` (cuando haya video) y `pixelContentName`.

   Lo que falte queda afuera y se informa al final, junto con el resultado del validador.
3. En una Mission sin alguien a quien preguntar, lo que falta se anota en el PR. No se completa con datos de otra masterclass.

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

- La rama base es `main`. Un agente trabaja en una rama y abre un PR, que lo revisa y mergea una persona. ⚠️ a confirmar: el CLAUDE.md anterior decía "commit y push a `main`", y buena parte del contenido entra así, pusheado directo por personas de contenido.
- El PR completa la plantilla `.github/PULL_REQUEST_TEMPLATE.md`, que trae el checklist de masterclasses.
- Commits en Conventional Commits con scope: `feat(live): …`, `fix(landing): …`, `feat(mail): …`, `docs(live-sessions): …`. ⚠️ a confirmar el idioma: la mayoría está en español y en minúscula, y algunos en inglés con mayúscula.
- Merge a `main` = deploy de producción en Vercel.
- Cuando el deploy termina, `revalidate-masterclasses.yml` y `revalidate-guias.yml` le avisan a soyhenry.com, que toma el cambio en segundos (o en una hora como mucho).
- No hace falta ningún deploy de soyhenry.com.

## CI

- `validate-masterclasses.yml` y `validate-guias.yml` corren los validadores en cada PR o push que toque el JSON, las imágenes o los PDFs. Bloquean si el JSON no cumple.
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
- **Para chequear producción alcanza con un solo request.**

## Entorno en el sandbox de Factory

- No hace falta ningún secreto para editar ni para validar. Solo `node` y `gh` (este último, para el estado de deploys).
- Los secrets de revalidación viven en GitHub Actions y no se usan desde el sandbox.

## Prohibiciones

- Editar una `landing-*.html` que `vercel.json` redirige, o meter contenido de una masterclass o guía en HTML en lugar del JSON.
- Inventar o reutilizar un `formId`, cambiar un `slug` publicado, o cambiar `masterclass_nombre` con la campaña corriendo.
- Borrar o reemplazar archivos de `mail/`, o imágenes y PDFs ya publicados.
- Hacer polling contra `recursos.soyhenry.com`.

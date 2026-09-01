# estudioamsoftware.github.io

> **⚠️ Este repo NO es el sitio web de AM.**
> El sitio web está en [`estudio-am`](https://github.com/estudioamsoftware/estudio-am).

## Para qué sirve este repo

Este es el repositorio especial de **GitHub Pages de la organización**: GitHub
obliga a que se llame exactamente `estudioamsoftware.github.io` y es el único
que puede servir contenido en la **raíz** del dominio:

```
https://estudioamsoftware.github.io/
```

Existe por un solo motivo: alojar el **Digital Asset Links de la app Android
Agenda Docente** (TWA — Trusted Web Activity).

## Contenido

| Archivo | Para qué |
|---|---|
| `.well-known/assetlinks.json` | Verificación del TWA de **Agenda Docente** (`com.estudioam.agendadocente`). Android lo busca **en la raíz del dominio**, no en un subdirectorio — por eso hace falta este repo. |
| `.nojekyll` | Obliga a GitHub Pages a servir la carpeta `.well-known`. Sin esto, Jekyll ignora las carpetas que empiezan con punto y el archivo devuelve 404. |

## Antes de tocar algo, leé esto

- **No muevas `assetlinks.json` a otro repo.** Si queda en
  `/estudio-am/.well-known/` en vez de `/.well-known/`, Android deja de
  verificar la app y el TWA vuelve a mostrar la barra del navegador.
- **No borres `.nojekyll`.** El archivo deja de servirse.
- La huella `sha256_cert_fingerprints` debe coincidir con el certificado de
  firma que figura en **Play Console → Integridad de la app**. Si Google
  re-firma la app o cambiás de clave, hay que actualizarla acá también.
- Si algún día se usa un **dominio propio**, hay que agregar el `CNAME`,
  actualizar la URL declarada en el `AndroidManifest.xml` de la app y volver a
  publicar: el `assetlinks.json` tiene que quedar en la raíz del dominio nuevo.

## Verificar que funciona

```bash
curl -s https://estudioamsoftware.github.io/.well-known/assetlinks.json
```

Tiene que devolver el JSON (no un 404 ni HTML). También se puede chequear con la
[herramienta de Digital Asset Links de Google](https://developers.google.com/digital-asset-links/tools/generator).

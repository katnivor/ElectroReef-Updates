# Electro Reef — Canal Beta (testing)

Este documento define cómo registrar compilaciones en `testing.json`.

## Nomenclatura oficial

`vMAJOR.MINOR.PATCH-beta.N`

Ejemplo: `v42.0.0-beta.1`, `v42.0.0-beta.2`, `v42.1.0-beta.1`.

El contador `N` es consecutivo dentro de la misma combinación MAJOR.MINOR.PATCH. Las candidatas usan `-rc.N`; las versiones finales no llevan sufijo y se publican por el canal estable, nunca desde este manifiesto.

## Estructura del manifiesto

```json
{
  "schema_version": 1,
  "channel": "testing",
  "latest": "v42.0.0-beta.1",
  "versions": [
    {
      "version": "v42.0.0-beta.1",
      "title": "Primera Beta de Electro Reef v42",
      "release_date": "2026-11-28",
      "package_url": "https://github.com/katnivor/ElectroReef-Updates/releases/download/v42.0.0-beta.1/ElectroReef_v42.0.0-beta.1.zip",
      "package_size": "125 MB",
      "compatibility": "Windows 10/11 x64",
      "sha256": "REEMPLAZAR_POR_64_CARACTERES_HEXADECIMALES",
      "notes": "Descripción de cambios, mejoras y problemas conocidos.",
      "commit": "SHA_DEL_COMMIT_OPCIONAL"
    }
  ]
}
```

## Reglas

- No registrar una versión hasta que el paquete esté subido y su SHA-256 calculado.
- Cada versión debe tener un paquete único e inmutable; no reutilizar ni sobrescribir nombres de paquetes.
- `latest` identifica la versión recomendada por defecto. El administrador también selecciona la versión principal desde el panel; esa selección no elimina versiones del catálogo.
- Mantener las versiones anteriores en `versions` para que los testers puedan elegirlas.
- No editar `stable.json` ni la rama `main` desde el proceso Beta.
- El SHA-256 debe corresponder exactamente al archivo ZIP publicado.
- El enlace del paquete debe ser HTTPS y accesible para el mecanismo de descarga configurado.

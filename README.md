# Windows SMB Discovery

Plugin `trusted` para Windows. Usa TCP/445, `NetServerGetInfo`, `NetShareEnum`, `WNetAddConnection2`, `WNetCancelConnection2`, `ShellExecute` y `AddPrinterConnection`; no habilita SMB1 ni cambia políticas.

CLI: `smb scan [SERVIDOR]`, `smb SERVIDOR [info|shares|printers|status|connect|disconnect]`, `smb SERVIDOR open RECURSO`, `smb SERVIDOR printer IMPRESORA [open|queue|connect]`, `smb workgroups`. Use `--include-system`, `--anonymous`, `--dry-run`, `--yes` y `--json` cuando corresponda.

Las observaciones se guardan separadas del inventario. Las contraseñas permanecen en CredentialStore/DPAPI; Windows puede rechazar una conexión si ya existe otra sesión con credenciales distintas.


## Repositorio independiente

El código de este plugin se mantiene separado de LANCTL. Para desarrollar en
checkouts hermanos:

```powershell
python -m pip install -e ../lanctl
python -m pip install -r requirements-dev.txt
python -m pytest -q
python tools/build.py
```

La dependencia de desarrollo es el SDK/Core de LANCTL instalado; su código no
se copia a este repositorio. `tools/build.py` genera el paquete en `dist/` y
excluye Git, herramientas, tests y secretos. Para firmarlo, añade
`--signing-key RUTA_A_CLAVE_PRIVADA`, guardando la clave fuera del repositorio.
Los plugins trusted requieren firma y confianza explícita para activarse.

Publica el `.lcp` como artefacto de una versión. El repositorio LANCTL consume
paquetes de versiones concretas, no necesita incluir estas fuentes.

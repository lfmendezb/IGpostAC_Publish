# GSF Sync AdmCloud: instaladores

Versiones publicadas del instalador de **GSF Sync AdmCloud** (IGpostAC v2), que sincroniza
GPOS con AdmCloud. Este repositorio solo contiene los instaladores; el código fuente es privado.

## Descargar

Cada versión está en [Releases](https://github.com/lfmendezb/IGpostAC_publish/releases), como
`GSF-Sync-AdmCloud-<versión>-x64.msi`, junto con su SHA-256 en las notas.

## Instalar o actualizar

```powershell
# Con el asistente
msiexec /i GSF-Sync-AdmCloud-<versión>-x64.msi

# Actualización silenciosa (conserva carpeta, conexión, data\ y servicio)
msiexec /i GSF-Sync-AdmCloud-<versión>-x64.msi /qn /l*v actualizacion-msi.log
```

Requiere permisos de administrador. Una versión nueva se instala encima de la anterior sin desinstalarla.

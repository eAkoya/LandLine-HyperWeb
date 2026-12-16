# LandLine

Herramienta auxiliar para PCVR con [RinCast](https://github.com/TheReal-Flo/RinCast). Proyecto independiente, no oficial.

## Estado

Fase 1: diagnóstico. **Solo lee**: no cambia ajustes, firewall ni procesos.

## Uso

1. Abre RinCast, conecta el visor y, si quieres, entra en SteamVR.
2. En la carpeta del script, abre PowerShell y ejecuta:

       powershell -ExecutionPolicy Bypass -File .\LandLine-Diagnostico.ps1

3. Se crea un archivo `LandLine-informe-<fecha>.txt` en la misma carpeta.

El informe oculta IP, nombre de usuario y nombre del visor, y no copia datos de la cuenta.
Revísalo antes de compartirlo.

## Qué mira

Equipo y GPU, procesos de RinCast y SteamVR, red, puertos UDP 38710/38711, firewall,
ajustes de vídeo de RinCast, su registro y la latencia hasta el visor.

El ping mide solo la red, no la latencia total desde que te mueves hasta que lo ves.

# dsix mc · resource pack

El resource pack de **mc.dsix.es**: logo, iconos, insignias de rango, botones del chat y menú de pausa.

Cada versión está en [`descargas/`](descargas) y en las [Releases](../../releases). El servidor lo envía
solo al entrar: **DsixPack** (en Velocity) mira este repositorio cada hora y, si hay una versión nueva,
empieza a enviarla sin reiniciar nada.

Este repositorio es público porque los jugadores descargan el pack desde aquí. El código de los plugins
y las configuraciones están en un repositorio privado aparte.

## Publicar una versión nueva

Subir `descargas/dsix-mc-pack-X.Y.Z.zip` a la rama `main` (el número tiene que ser mayor que el
anterior). GitHub Actions crea la Release `pack-vX.Y.Z`, y DsixPack la aplica en menos de una hora
(o al momento con `/dsixpack comprobar` en Velocity).

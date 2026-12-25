# Raspberry SDR Globo Sonda

Proyecto para recepción y seguimiento de radiosondas meteorológicas (globo sonda) con una Raspberry Pi + RTL-SDR + OpenWebRX+.

## Qué hace

- Usa **OpenWebRX+** para la recepción SDR en la banda 400–406 MHz.
- Incluye perfiles para radiosondas (400.5–402.5 / 402.7–404.7 / 404.3–406.3 MHz).
- Un servicio local (`sonde-web`) conmuta el SDR durante las ventanas de lanzamiento, crea demoduladores de sonda (RS41/M10/M20, etc.), guarda tramas en SQLite y publica un mapa web.
- Subida a SondeHub habilitada en OpenWebRX (indicativo configurado en el receptor).

## Componentes (en la Raspberry)

- OpenWebRX+: `http://<IP-RPI>:8073`
- Mapa/estado de sondas: `http://<IP-RPI>:8091`
- Servicio: `sonde-web.service` (`/opt/sonde-web`)

## Licencia

Uso restringido: prohibido el uso comercial y prohibido cualquier uso sin permiso expreso y por escrito del titular. Ver [LICENSE](LICENSE).

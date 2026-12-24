# Astra Scanner

Skill para descubrimiento y validación de servidores IPTV (Astra/Flussonic) usando un Moto E2 rooteado con nmap vía ADB.

## Qué hace

1. **Escanea rangos IP** con nmap SYN scan (root, 5000+ pps)
2. **Valida playlists** — detecta Astra/Flussonic por headers y contenido
3. **Valida streams reales** — la clave que diferencia un servidor útil de uno inaccesible
4. **Clasifica servidores** — abierto total / playlist pública + streams auth / cerrado
5. **Integra con channel-matcher** para matcheo automático de canales

## Lección central

> **Playlist abierta ≠ Streams abiertos.**
> Siempre testear streams reales antes de declarar un servidor funcional.

## Requisitos

- Moto E2 (o cualquier Android rooteado) conectado por ADB
- Termux con nmap instalado (`pkg install nmap`)
- curl en la PC (para validación HTTP)
- Conexión a internet (el celular escanea desde su propia IP)

## Uso

Ver `SKILL.md` para el pipeline completo de 6 fases con comandos y ejemplos.

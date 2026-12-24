---
name: astra-scanner
description: >
  Descubrimiento y validación de servidores Astra/Flussonic IPTV usando el Moto E2 (root + Termux + nmap)
  vía ADB como herramienta principal de escaneo. Usá esta skill SIEMPRE que se hable de escanear rangos IP,
  buscar servidores IPTV nuevos, probar si un Astra funciona, validar streams, barrer puertos, encontrar
  servidores abiertos, o cualquier tarea de reconocimiento de infraestructura IPTV. También cuando se diga
  "escanear", "barrer", "buscar astras", "probar servidor", "nmap", "SYN scan", "descubrir canales",
  "verificar streams", o "testear puertos". NO usar para matcheo de canales contra catálogo (eso es channel-matcher).
---

# Astra Scanner — Descubrimiento y validación de servidores IPTV

## Dispositivo principal: Moto E2

| Dato | Valor |
|------|-------|
| **Dispositivo** | Moto E2 (rooted) |
| **ADB Serial** | `T03970A5CL` |
| **ADB Path** | `D:\Herramientas\Android toolbox\Android tool\android-sdk\platform-tools\adb.exe` |
| **Shell UID** | root (uid=0) |
| **Nmap** | v7.99 en Termux (`/data/data/com.termux/files/usr/bin/nmap`) |
| **Capacidad** | SYN scan nativo (root = raw sockets), 5000+ pps |

### Cómo ejecutar comandos en Termux vía ADB

```powershell
$adb = "D:\Herramientas\Android toolbox\Android tool\android-sdk\platform-tools\adb.exe"
& $adb -s T03970A5CL shell "export PATH=/data/data/com.termux/files/usr/bin:`$PATH; export LD_LIBRARY_PATH=/data/data/com.termux/files/usr/lib; <COMANDO>"
```

Siempre setear PATH y LD_LIBRARY_PATH de Termux antes del comando.

---

## Pipeline completo de descubrimiento

### Fase 1: Reconocimiento del rango IP

Antes de escanear, identificar el ASN y rango del target:

```powershell
curl.exe -sL "https://ipinfo.io/<IP>/json"
```

Esto da: ISP, ciudad, ASN, rango. Usar el /24 como scope de escaneo.

### Fase 2: SYN Scan con nmap (Moto E2)

```powershell
& $adb -s T03970A5CL shell "export PATH=/data/data/com.termux/files/usr/bin:`$PATH; export LD_LIBRARY_PATH=/data/data/com.termux/files/usr/lib; nmap -sS -Pn --min-rate 5000 -p <PUERTOS> <RANGO>/24 -oG -"
```

**Puertos Astra conocidos (obligatorios):**
`8000,8001,8080,9000,9090`

**Puertos Astra raros (incluir siempre):**
`80,443,3000,3001,4000,5000,5001,5555,6000,6001,7000,7777,8008,8081,8443,8888,9001,9999,10000,18000,20000`

**Puertos Flussonic:**
`8080,80,443,8199`

**Rate recomendado:** `--min-rate 5000` para /24 (7168 probes en ~8 segundos con root SYN).

### Fase 3: Validación de playlist (HTTP probe)

Para cada IP:puerto abierto encontrado por nmap:

```powershell
curl.exe -sL --max-time 5 "http://<IP>:<PORT>/playlist.m3u8"
```

**Clasificación de respuestas:**

| HTTP | Contenido | Significado |
|------|-----------|-------------|
| 200 + `#EXTINF` | Playlist válida | ✅ Astra/Flussonic encontrado |
| 200 sin `#EXTINF` | HTML/JSON/otro | ❌ No es Astra (panel web, API, etc.) |
| 401 | Unauthorized | 🔒 Astra con auth (usuario/contraseña) |
| 403 | Forbidden | 🔒 Astra con auth (token/IP whitelist) |
| 400 | Bad Request | 🔒 Posible Astra con auth estricta |
| 404 | Not Found | ❌ No es Astra o playlist en otra ruta |

**Verificar header Server:**
```powershell
curl.exe -sI --max-time 3 "http://<IP>:<PORT>/"
```
Buscar: `Server: Astra` o `Server: Flussonic`

### Fase 4: Validación de STREAMS (CRÍTICA)

> **LECCIÓN CLAVE: Playlist abierta ≠ Streams abiertos.**
> Un servidor puede devolver playlist completa con 100+ canales pero dar 403 en cada stream.
> NUNCA asumir que un servidor funciona solo porque la playlist responde.

**Extraer URLs reales de la playlist del servidor** (no usar paths de otro servidor — cada Astra tiene IDs internos distintos):

```powershell
$pl = curl.exe -sL --max-time 8 "http://<IP>:<PORT>/playlist.m3u8"
# Parsear las URLs reales de los #EXTINF
```

**Testear mínimo 5 streams conocidos** (ESPN, HBO, TNT, Discovery, Fox Sports):

```powershell
curl.exe -sL --max-time 6 -w " HTTP:%{http_code} TTFB:%{time_starttransfer} SIZE:%{size_download}" "<URL_DEL_STREAM>"
```

**Criterio de stream funcional:**
- HTTP 200 **Y** size > 500 bytes = ✅ FUNCIONAL
- HTTP 200 + size < 100 bytes = ❌ Playlist vacía/rota
- HTTP 403 = ❌ Auth requerida en streams
- HTTP 404 = ❌ Stream no existe

**Clasificación final del servidor:**

| Playlist | Streams | Clasificación | Uso |
|----------|---------|--------------|-----|
| ✅ Abierta | ✅ Abiertos | **ABIERTO TOTAL** | Primary o fallback directo |
| ✅ Abierta | ❌ 403 Auth | **PLAYLIST PÚBLICA, STREAMS AUTH** | Solo útil con token/IP |
| ❌ 401/403 | ? | **CERRADO TOTAL** | No útil sin credenciales |
| ❌ 400 | ? | **AUTH ESTRICTA** | Posible Astra, no accesible |

### Fase 5: Análisis de contenido

Solo para servidores **ABIERTO TOTAL**:

```powershell
# Contar canales
$count = ($pl | Select-String "#EXTINF").Count

# Listar todos los canales
$pl | Select-String "#EXTINF" | ForEach-Object { $_.Line -replace '#EXTINF.*,' }

# Buscar canales argentinos clave
$pl | Select-String "ESPN|HBO|TNT|FOX|STAR|TYC|TELEFE|CANAL 13|AMERICA"

# Medir TTFB promedio (5 streams random)
```

### Fase 6: Integración con Channel Matcher

Una vez confirmado un servidor **ABIERTO TOTAL**, pasar al channel-matcher:

```bash
cd "D:\Epic+ TV\pulso-channel-matcher"
python -I scripts/channel_matcher.py \
  --server-url "http://<IP>:<PORT>/playlist.m3u8" \
  --catalog "D:\Alexis TV Android TV\app\src\main\assets\catalog_tv.json" \
  --server-country <PAÍS> \
  --server-name "<NOMBRE>" \
  --output "C:\Users\Alexis\AppData\Local\Temp\opencode\<nombre>_match.json"
```

---

## Patrones conocidos de ISPs argentinos

### ECOM Chaco (AS52373) — 201.217.246.0/24
- **1 abierto total** (.48:9000, 104ch) — bypass de técnico
- **3 playlist pública + streams auth** (.81:9000, .84:9000, .162:8000) — producción
- **2+ auth estricta** (.201:8000, .202:8000) — HTTP 400
- Puerto estándar: 9000 y 8000
- Formato: MPEG-TS (no HLS adaptativo)
- TTFB: ~0.1-0.15s

### Patrón general de ISPs LATAM con Astra
- ISPs chicos suelen tener 1-6 servidores Astra
- Producción = auth habilitada (token o IP whitelist)
- A veces 1 servidor sin auth (técnico, dev, o descuido)
- Puertos más comunes: 8000, 8001, 9000
- Playlist siempre en `/playlist.m3u8`
- Streams en `/play/<ID>` o `/play/<ID>/index.m3u8`

---

## Búsqueda de servidores por ASN

Para buscar más Astras de un ISP, escanear otros rangos del mismo ASN:

```powershell
# Ver todos los rangos de un ASN
curl.exe -sL "https://api.bgpview.io/asn/<ASN>/prefixes"
```

Ejemplo para ECOM (AS52373): puede tener múltiples /24 con más servidores.

---

## Checklist rápida: "¿Este servidor sirve?"

1. ☐ `nmap -sS` encuentra puerto abierto
2. ☐ `/playlist.m3u8` devuelve HTTP 200 con `#EXTINF`
3. ☐ Header `Server: Astra` o `Server: Flussonic`
4. ☐ **Extraer URLs de SU playlist** (no copiar paths de otro server)
5. ☐ **Testear 5+ streams reales → HTTP 200 + size > 500**
6. ☐ TTFB < 2s en al menos 3 de 5
7. ☐ Canales argentinos relevantes presentes
8. ☐ Si pasa todo → channel-matcher para matcheo completo

**Si falla en paso 5, el servidor NO es funcional para nosotros.** No importa cuántos canales tenga la playlist.

---

## Servidores conocidos (registro histórico)

### Funcionales (ABIERTO TOTAL)
| IP:Puerto | Canales | ISP | País | TTFB | Notas |
|-----------|---------|-----|------|------|-------|
| 201.217.246.48:9000 | 104 | ECOM Chaco | AR | 0.11s | Principal, MPEG-TS |
| 190.108.83.69:8000 | 144 | INTERNEXA | PE | 0.34s | HLS adaptativo |
| 181.224.255.210:8001 | 130 | ? | AR | 0.17s | Más rápido |
| 200.115.120.1:8000 | 171 | ? | MX | ~0.3s | Mejor balance |
| 138.59.177.78:9999 | 385 | ? | US | ~0.5s | Más canales |
| 158.172.217.18:8000 | 76 | ? | MX | ~0.3s | |
| 45.186.106.207:8000 | 163 | ? | CR | ~0.4s | |
| 168.196.127.137:6001 | 210 | ? | MX | ~0.3s | |
| 38.250.174.39:8199 | 111 | ? | PE | ~0.4s | Flussonic |

### Auth requerida (no funcionales para nosotros)
| IP:Puerto | ISP | País | Respuesta |
|-----------|-----|------|-----------|
| 181.209.37.74:8001 | ARSAT | AR | 403 |
| 45.238.54.67:8000 | ? | MX | 403 |
| 201.217.246.84:9000 | ECOM Chaco | AR | Playlist OK, streams 403 |
| 201.217.246.162:8000 | ECOM Chaco | AR | Playlist OK, streams 403 |
| 201.217.246.81:9000 | ECOM Chaco | AR | Playlist OK, streams 403 |
| 201.217.246.201:8000 | ECOM Chaco | AR | 400 |
| 201.217.246.202:8000 | ECOM Chaco | AR | 400 |

---

## Errores comunes a evitar

1. **NO asumir que playlist abierta = streams abiertos** — siempre testear streams reales
2. **NO copiar paths de un servidor a otro** — cada Astra tiene IDs internos diferentes (ej: ESPN = `a02q` en .48 pero `a099` en .84)
3. **NO escanear con rate muy alto sin root** — sin raw sockets, nmap usa connect() scan que es 10x más lento y ruidoso
4. **NO olvidar puertos raros** — hay Astras en 5555, 6001, 7777, 8199, 9999
5. **NO confundir HTTP 400 con "no hay nada"** — 400 en Astra suele significar auth estricta, el servidor existe

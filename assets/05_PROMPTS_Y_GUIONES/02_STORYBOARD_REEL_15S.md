# Storyboard y Guion de Reel — 15 Segundos (9:16)

**Proyecto:** De Foto Casera a Campaña Editorial — *Sofá Modular Nube*  
**Formato:** Vertical `1080 × 1920 px` (`9:16`), 24 fps / 30 fps  
**Objetivo:** Demostrar dirección visual, edición dinámica para redes sociales y dominio de herramientas de IA de video (Google Flow / Veo, Kling, Runway) + edición en Premiere Pro / CapCut.

---

## 1. Estructura Rítmica (15 segundos)

| Tiempo | Escena | Visual / Recurso | Texto en pantalla (Zona segura) | Movimiento / Transición |
| :--- | :--- | :--- | :--- | :--- |
| **0:00 – 0:02.5** | **Hook (Antes)** | Foto casera original (`SOFA_NUBE_00_RAW_CASERA.png`) con leve *push-in* manual | *"¿Una foto de celular puede vender como showroom de lujo?"* | Corte seco al beat / flash de luz cálida |
| **0:02.5 – 0:05.5** | **Limpieza Estudio** | Transformación limpia al packshot (`SOFA_NUBE_01_STUDIO_4x3.jpg` adaptado a 9:16) | *"Mismo diseño. Mismos acabados."* | Barrido horizontal (*wipe*) sincronizado |
| **0:05.5 – 0:09.5** | **Ambientación Día** | Video generado desde `SOFA_NUBE_05_REEL_HERO_9x16.jpg` — cortinas de lino moviéndose suavemente con luz de tarde | *"Luz arquitectónica."* | Paneo lento cinematográfico (*dolly-in* suave) |
| **0:09.5 – 0:12.5** | **Detalle Macro + Noche** | Corte rápido: `SOFA_NUBE_04_MACRO_ACABADOS` → `SOFA_NUBE_03_HOSPITALITY_NOCHE` | *"Cada textura, intacta."* | Disolvencia cálida (0.3 s) |
| **0:12.5 – 0:15.0** | **Cierre / CTA** | Toma abierta editorial con respiración visual | *"Confort que transforma el espacio."* / CTA: *"Cotiza acabados por DM"* | Fade out limpio con logo de marca |

---

## 2. Prompts para Generación de Video con IA (Image-to-Video)

### Clip A — Luz de Tarde en Residencia (Google Flow / Veo / Kling)
**Imagen base (Start Frame):** `assets/04_SOCIAL_ADS/SOFA_NUBE_05_REEL_HERO_9x16.jpg`

```text
Slow, ultra-smooth cinematic dolly-in camera movement toward the two-seater oatmeal cloud sofa and matching ottoman. Keep the sofa completely static, rigid, and 100% faithful in shape and fabric. Gentle warm late-afternoon sunlight filters through off-camera sheer linen curtains on the left, causing soft dappled botanical light and shadow patterns to drift slowly across the pale limewash plaster wall behind the sofa. Subtle natural air movement, serene architectural atmosphere, 24fps filmic motion, no morphing, no distortion, no camera shake.
```

### Clip B — Acercamiento Sensorial de Textura (Kling / Runway Gen-3 / Veo)
**Imagen base (Start Frame):** `assets/03_AMBIENTACIONES/SOFA_NUBE_04_MACRO_ACABADOS_4x3.jpg`

```text
Very subtle macro slider camera glide horizontally from left to right across the plush oatmeal brushed chenille sofa cushion and tailored seam. Warm golden raking sunlight slowly shifts across the fine woven textile fibers, emphasizing tactile softness and depth. Shallow depth of field, commercial luxury furniture film, 24fps, crisp focus, zero warping or fabric melting.
```

### Clip C — Transición Día → Noche (Start + End Frame en Flow / Kling)
- **Start Frame:** `assets/03_AMBIENTACIONES/SOFA_NUBE_02_RESIDENCIA_DIA_4x3.jpg`
- **End Frame:** `assets/03_AMBIENTACIONES/SOFA_NUBE_03_HOSPITALITY_NOCHE_4x3.jpg`

```text
Locked-off architectural camera time-lapse transition from golden afternoon sunlight to intimate luxury evening ambiance while keeping the oatmeal two-seater cloud sofa and ottoman strictly anchored in position. Warm 2700K lamp light gradually illuminates the plush upholstery texture as natural daylight fades smoothly. Architectural film grading, seamless lighting shift.
```

---

## 3. Notas de Edición (Premiere Pro / CapCut) y Audio

- **Audio sugerido:** Minimalist organic ambient / piano suave con textura acústica limpia (sin electrónica estridente; coherente con interiorismo premium).
- **Sound Design (SFX sutiles):**
  - `0:02.5`: *Shutter click* suave de cámara al pasar de foto casera a estudio.
  - `0:05.5`: *Whoosh* orgánico muy bajo (-18 dB) al abrir a la ambientación arquitectónica.
- **Tipografía en video:** Sans-serif geométrica limpia o serif editorial ligera, color blanco cálido (`#F7F6F3`), tamaño sobrio, sin cajas de colores llamativos ni emojis excesivos.
- **Exportación:** `H.264 / MP4`, `1080×1920`, bitrate `15–20 Mbps`, perfil de color `Rec. 709` (para evitar lavado de tonos cálidos al subir a Instagram).

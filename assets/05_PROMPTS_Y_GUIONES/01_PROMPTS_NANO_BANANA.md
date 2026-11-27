# Sistema de Prompts — Fidelidad de Producto con IA (Nano Banana / Gemini)

**Autor:** Luis Miguel Reyes Méndez  
**Pieza protagonista:** Sofá Modular 2 Plazas + Otomana Derecha (*Sofá Nube / Cloud Lounge*)  
**Archivo de referencia obligatoria (`RAW`):** `assets/01_RAW/SOFA_NUBE_00_RAW_CASERA.png`

---

## 1. Diagnóstico Técnico de la Pieza Original (Lo que la IA NO puede alterar)

Antes de generar cualquier ambientación, se documentan los rasgos invariables de la fotografía original para garantizar consistencia de marca:

- **Configuración:** Sofá de 2 plazas con otomana independiente alineada al módulo derecho (silueta tipo *chaise*).
- **Tapizado inferido:** Chenille cepillado / lino-terciopelo mate en tono **avena claro / alabastro greige cálido**, con textura suave que captura la luz de forma difusa y presenta arrugas orgánicas propias del relleno tipo pluma (*down-filled*).
- **Estructura y brazos:** Base tapizada al ras con descansabrazos rectos de perfil medio-angosto y aristas suavizadas.
- **Cojinería:** 2 cojines de respaldo anchos y mullidos + 2 asientos profundos con volumen generoso y costura perimetral relajada (*flanged/relaxed seam*), más el cojín superior abultado de la otomana.
- **Patas:** Patas bajas oscuras remetidas (efecto visual casi a ras de piso).

> **Regla de oro para entrevista / prueba práctica:** Adjuntar SIEMPRE la foto original (`SOFA_NUBE_00_RAW_CASERA.png`) como imagen de referencia en cada generación y especificar explícitamente que no se altere el número de cojines, el ancho de brazos ni el tono del tapizado.

---

## 2. Los 5 Prompts Quirúrgicos (Listos para Nano Banana / Gemini / Google Flow)

### 01 · Packshot E-commerce de Estudio (`4:3`)
**Archivo destino:** `assets/02_ECOMMERCE/SOFA_NUBE_01_STUDIO_4x3.jpg`  
**Uso:** Ficha de producto (PDP), catálogo digital, Mercado Libre / Shopify / sitio web.

```text
Commercial luxury furniture e-commerce studio packshot of the EXACT two-seater cloud sofa and matching right-side oversized ottoman from the reference image. Preserve 100% of the sofa's exact proportions, boxy straight track armrests, two plush rectangular back cushions, two deep overstuffed seat cushions with natural relaxed fabric creases and soft seam edges, the matching detached rectangular ottoman positioned in front of the right seat, and the exact warm light oatmeal-greige brushed chenille matte upholstery fabric with hidden dark recessed feet. Place the exact furniture set on a seamless warm pale limestone studio floor against a clean, soft matte alabaster-white cyclorama background. Studio lighting: large overhead softbox with gentle directional side fill from the left creating soft, realistic contact shadows underneath the base and subtle highlights revealing the velvety matte fabric texture. Shot on medium format Hasselblad camera, 50mm lens, eye-level three-quarter angle matching the reference furniture orientation, ultra-sharp commercial catalog photography, zero props, zero text, photorealistic.
```

---

### 02 · Ambientación Editorial 01 — Residencia Contemporánea Día (`4:3`)
**Archivo destino:** `assets/03_AMBIENTACIONES/SOFA_NUBE_02_RESIDENCIA_DIA_4x3.jpg`  
**Uso:** Hero de sitio web, lookbook editorial, Instagram feed, catálogo aspiracional.

```text
Architectural Digest style interior photography showcasing the EXACT two-seater cloud sofa and matching right-side oversized ottoman from the reference image. Strictly preserve 100% of the furniture's original geometry, straight track armrests, two plump back cushions, two ultra-plush down-filled seat cushions with natural soft creases, matching oversized right-side ottoman, and exact warm light oatmeal-greige brushed chenille fabric finish — do not alter the sofa design, leg height, or cushion count. Set inside a serene, sun-drenched contemporary Mexican luxury residence (Guadalajara architectural style): textured warm sand limewash plaster walls, honed pale travertine stone flooring, a textured hand-loomed natural wool area rug beneath the sofa, a low sculptural travertine and smoked-oak side table on the left holding a handmade stoneware vase with an organic dried branch, and tall recessed floor-to-ceiling sheer linen curtains on the left edge filtering warm late-afternoon golden sunlight that casts diagonal architectural light patterns across the wall and floor. Shot on medium format camera, 35mm architectural lens, natural filmic color grading, crisp material fidelity, realistic shadows, photorealistic, no people, no text.
```

---

### 03 · Ambientación Editorial 02 — Penthouse / Hospitality Noche (`4:3`)
**Archivo destino:** `assets/03_AMBIENTACIONES/SOFA_NUBE_03_HOSPITALITY_NOCHE_4x3.jpg`  
**Uso:** Campaña de alto ticket, versatilidad de iluminación, proyectos de interiorismo y hotelería.

```text
Luxury evening architectural interior photography featuring the EXACT two-seater cloud sofa and matching right-side oversized ottoman from the reference image. Strictly preserve 100% of the sofa's exact proportions, straight track armrests, two plush back cushions, two deep cloud-like seat cushions with natural creases, right-side ottoman, and warm light oatmeal-greige matte chenille upholstery. Place the furniture inside an intimate contemporary penthouse living room at dusk: dark fluted American walnut wood wall paneling behind the sofa, honed charcoal limestone flooring with a large natural bouclé wool rug, a minimalist alabaster and brushed-bronze floor lamp to the left casting a warm 2700K golden pool of light across the plush upholstery texture, and a low smoked-glass and travertine coffee table edge in the foreground with a ceramic art book. Subtle floor-to-ceiling window glow in the far background with soft evening bokeh. Shot on medium format camera, 40mm lens, refined cinematic contrast, authentic shadow falloff under the ottoman and sofa base, photorealistic, no text, no people.
```

---

### 04 · Toma Macro — Textura, Costura y Acabados (`4:3`)
**Archivo destino:** `assets/03_AMBIENTACIONES/SOFA_NUBE_04_MACRO_ACABADOS_4x3.jpg`  
**Uso:** Carruseles de detalle, prueba de calidad en e-commerce, acercamiento sensorial de materiales.

```text
Editorial macro detail photograph of the EXACT sofa upholstery from the reference image, focusing tightly on the corner junction where the overstuffed cloud seat cushion meets the straight upholstered track armrest and the relaxed stitched seam edge. Preserve the exact warm light oatmeal-greige brushed chenille / soft matte velvety linen texture, organic pillowy down-fill folds, and fine tone-on-tone tailoring seam. Directional raking late-afternoon sunlight grazes across the fabric surface from the left, revealing microscopic woven fibers, tactile softness, and subtle warm shadow depth in the natural fabric creases. Shallow depth of field softly blurring the warm limewash wall in the distant background. Shot on 85mm macro lens, f/2.8, luxury interior catalog photography, ultra-realistic textile fidelity, no text, no watermark.
```

---

### 05 · Pieza Vertical 9:16 — Hero para Reel & Meta Ads (`9:16`)
**Archivo destino:** `assets/04_SOCIAL_ADS/SOFA_NUBE_05_REEL_HERO_9x16.jpg`  
**Uso:** Portada y keyframe de Instagram Reel, anuncios pagados en Stories/Reels (zona segura superior lista para tipografía).

```text
Vertical 9:16 architectural interior photography designed for a luxury furniture campaign and Instagram Reel cover, featuring the EXACT two-seater cloud sofa and matching right-side oversized ottoman from the reference image anchored in the lower two-thirds of the frame. Strictly preserve 100% of the sofa silhouette, track armrests, two back cushions, two deep plush seat cushions with natural relaxed folds, matching right-side ottoman, and warm light oatmeal-greige brushed chenille fabric. Leave generous, clean, calm architectural negative space in the upper third of the frame: a tall warm pale limewash plaster wall bathed in soft diagonal afternoon sunbeams and delicate dappled botanical foliage shadows (ideal safe area for editorial typography). Beneath the sofa sits a finely woven oatmeal wool rug over honed travertine floor, with a minimal smoked-oak side table on the far left. Shot on 35mm architectural lens, serene natural color palette, ultra-clean composition, photorealistic, no text, no logos.
```

---

## 3. Checklist de Control de Calidad (QA Visual) antes de publicar

- [ ] ¿Se conserva exactamente la proporción 2 plazas + otomana a la derecha?
- [ ] ¿El color del tapizado mantiene el mismo subtono avena/greige en todas las escenas (sin volverse gris frío ni amarillo)?
- [ ] ¿Las sombras de contacto bajo la base del sofá y la otomana anclan físicamente el mueble al piso/tapete (sin efecto "flotando")?
- [ ] ¿Las costuras y arrugas orgánicas de los cojines lucen táctiles y naturales sin artefactos de IA?
- [ ] ¿En la pieza `9:16` queda libre el 25% superior y 20% inferior para zonas seguras de Instagram/TikTok?

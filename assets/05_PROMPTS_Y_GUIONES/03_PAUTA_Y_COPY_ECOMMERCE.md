# Copy E-commerce, Pauta Pagada (Meta Ads) y Gestión de Activos (DAM)

**Autor:** Luis Miguel Reyes Méndez  
**Objetivo:** Demostrar criterio comercial y organización de contenido listos para comercio electrónico y campañas pagadas básicas en una marca de mobiliario premium.

---

## 1. Ficha de Producto E-commerce (PDP)

**Nombre de la pieza (conceptual):** Sofá Modular Nube 2P + Otomana  
**Subtítulo:** Confort envolvente de silueta arquitectónica en tapizado chenille cepillado tono avena.

**Descripción corta (above the fold):**  
Diseñado para habitarse sin prisa. Su estructura de líneas rectas y brazos limpios equilibra el volumen generoso de sus cojines de asiento profundo y su otomana independiente, permitiendo configurarlo como *chaise* o asiento auxiliar según la dinámica de tu espacio.

**Bullets de valor (escaneables):**
- **Tapizado de tacto suave:** Acabado mate tipo chenille cepillado en tono avena claro, cálido y fácil de combinar con madera, travertino o concreto aparente.
- **Configuración versátil:** Otomana independiente que extiende el descanso sin comprometer la circulación de la sala.
- **Proporciones equilibradas:** Silueta baja con patas ocultas que aporta ligereza visual en departamentos y residencias contemporáneas.
- **Personalización bajo pedido:** Disponible en paleta neutra curada (*Avena, Arena, Grafito*).

---

## 2. Variaciones de Anuncios — Meta Ads (Awareness + Consideración)

### Anuncio A · Carrusel Editorial ("De la silueta al detalle")
- **Formato:** 4 tarjetas `4:3` o `1:1`
  1. `SOFA_NUBE_02_RESIDENCIA_DIA_4x3.jpg` — *El descanso también tiene arquitectura.*
  2. `SOFA_NUBE_04_MACRO_ACABADOS_4x3.jpg` — *Textura mate que invita a quedarse.*
  3. `SOFA_NUBE_03_HOSPITALITY_NOCHE_4x3.jpg` — *Calidez que se adapta del día a la noche.*
  4. `SOFA_NUBE_01_STUDIO_4x3.jpg` — *Otomana modular incluida · Entrega en Guadalajara y todo México.*
- **Copy principal:**  
  Hay muebles que llenan una habitación y otros que cambian cómo se siente vivir en ella.  
  Nuestro Sofá Modular Nube combina líneas arquitectónicas limpias con cojinería profunda tipo nube y otomana versátil.  
  Agenda tu visita a showroom o solicita catálogo de telas por WhatsApp.
- **Headline:** Sofá Modular Nube · Diseño y confort a medida
- **CTA:** *Ver catálogo / Enviar mensaje*

### Anuncio B · Reel / Stories (`9:16`)
- **Recurso:** Reel 15 s (`SOFA_NUBE_05_REEL_HERO_9x16.jpg` + clips animados)
- **Hook visual:** Transformación de iluminación y textura.
- **Copy corto:**  
  Menos ruido visual, más textura real. Descubre cómo luce el Sofá Nube en espacios contemporáneos. Solicita medidas y acabados disponibles.
- **Segmentación básica recomendada (Guadalajara / ZMG):**
  - Ubicación: Zapopan, Guadalajara (Providencia, Puerta de Hierro, Andares, Chapalita, Lomas del Valle) + radio 15 km.
  - Intereses: Interiorismo, Arquitectura residencial, Diseño de muebles, Decoración contemporánea.
  - Objetivo de campaña: *Mensajes a WhatsApp / Tráfico a ficha de producto* con retargeting a quienes vieron >50% del Reel.

---

## 3. Estándar de Biblioteca de Contenido (DAM — Digital Asset Management)

Convención de nomenclatura aplicada en todo el proyecto para evitar archivos duplicados (`final_final_v3.png`):

```text
[CATEGORIA]_[MODELO]_[CONSECUTIVO]_[ESCENA]_[RATIO].[ext]
Ejemplo: SOFA_NUBE_02_RESIDENCIA_DIA_4x3.jpg
```

### Árbol de carpetas del proyecto
```text
portafolio-luis-miguel-mobiliario/
├── index.html                                  # Portafolio web interactivo
├── README.md                                   # Documentación de operación
└── assets/
    ├── 01_RAW/                                 # Originales sin editar (nunca sobrescribir)
    │   └── SOFA_NUBE_00_RAW_CASERA.png
    ├── 02_ECOMMERCE/                           # Packshots limpios para tienda en línea
    │   └── SOFA_NUBE_01_STUDIO_4x3.jpg
    ├── 03_AMBIENTACIONES/                      # Renders editoriales y macros de textura
    │   ├── SOFA_NUBE_02_RESIDENCIA_DIA_4x3.jpg
    │   ├── SOFA_NUBE_03_HOSPITALITY_NOCHE_4x3.jpg
    │   └── SOFA_NUBE_04_MACRO_ACABADOS_4x3.jpg
    ├── 04_SOCIAL_ADS/                          # Verticales 9:16, Reels y artes de pauta
    │   └── SOFA_NUBE_05_REEL_HERO_9x16.jpg
    └── 05_PROMPTS_Y_GUIONES/                   # Reproducibilidad: prompts, guiones y copys
        ├── 01_PROMPTS_NANO_BANANA.md
        ├── 02_STORYBOARD_REEL_15S.md
        └── 03_PAUTA_Y_COPY_ECOMMERCE.md
```

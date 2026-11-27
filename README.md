# Portafolio de Contenido Digital e IA — Mobiliario Premium

**Autor:** Luis Miguel Reyes Méndez · Guadalajara, Jalisco  
**Perfiles:** [LinkedIn](https://www.linkedin.com/in/luis-miguel-reyes-mendez-6696021b8/) · [Upwork](https://www.upwork.com/freelancers/~01f9560f5321021fe7?mp_source=share) · [Contra](https://contra.com/luis_miguel_reyes_mende_zdi5gnh9?referralExperimentNid=DEFAULT_REFERRAL_PROGRAM&referrerUsername=luis_miguel_reyes_mende_zdi5gnh9)

Caso de estudio completo que demuestra cómo transformar una fotografía casera tomada con celular en un sistema visual de campaña para mobiliario —packshot e-commerce, ambientaciones arquitectónicas día/noche, macro textil y guion de Reel 9:16— preservando fielmente el diseño, las proporciones y el tapizado original.

---

## Sistema visual y ejecución

- **Paleta:** Paleta Progress Digital (Obsidiana Fría `#0B0D10`, Amarillo Señal `#F4C430` para conversión y Cian `#18C8F0` para telemetría/selección).
- **Tipografía:** `Geist` (`400, 500, 600`) + `JetBrains Mono` (`tabular-nums`) para especificaciones técnicas y rutas DAM.
- **Interacciones:** Comparador Antes/Después controlado por `clip-path` y pointer capture, cambio de escenas con crossfade suave, zonas seguras 9:16 y botones con respuesta táctil (`scale(0.97)`).

---

## Estructura de biblioteca de activos (DAM)

```text
portafolio-luis-miguel-mobiliario/
├── index.html                                  # Portafolio web interactivo
├── README.md                                   # Documentación del proyecto
└── assets/
    ├── 01_RAW/                                 # Fotografía original intacta
    │   └── SOFA_NUBE_00_RAW_CASERA.png
    ├── 02_ECOMMERCE/                           # Packshot comercial limpio
    │   └── SOFA_NUBE_01_STUDIO_4x3.jpg
    ├── 03_AMBIENTACIONES/                      # Editorial día, noche y macro
    │   ├── SOFA_NUBE_02_RESIDENCIA_DIA_4x3.jpg
    │   ├── SOFA_NUBE_03_HOSPITALITY_NOCHE_4x3.jpg
    │   └── SOFA_NUBE_04_MACRO_ACABADOS_4x3.jpg
    ├── 04_SOCIAL_ADS/                          # Vertical 9:16 para Reels / Ads
    │   └── SOFA_NUBE_05_REEL_HERO_9x16.jpg
    └── 05_PROMPTS_Y_GUIONES/                   # Documentación reproducible
        ├── 01_PROMPTS_NANO_BANANA.md
        ├── 02_STORYBOARD_REEL_15S.md
        └── 03_PAUTA_Y_COPY_ECOMMERCE.md
```

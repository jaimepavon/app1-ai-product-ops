# AI Product Ops: De Modelo a Sistema

App didáctica para obligar decisiones de diseño (trade-offs) en sistemas IA:

- Framework (People/Process/Data/Tech/Policy)
- Simulador TI vs SI (coste API vs retrabajo humano)
- Wizard de diseño (pipeline, roles, métricas, guardrails)
- Auditoría y reporte (SDD en Markdown/PDF)

## Ejecutar (local)

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Desplegar (Streamlit Community Cloud)

1. Ve a [share.streamlit.io](https://share.streamlit.io) → **Create app**
2. Selecciona repo, branch y entrypoint: `app.py`
3. (Opcional) Advanced settings: elige versión de Python; pega secretos si los hubiera
4. Deploy

## Estructura

```
/
├─ app.py
├─ requirements.txt
├─ README.md
├─ .gitignore
├─ .streamlit/
│  └─ config.toml
├─ pages/
│  ├─ 1_home_framework.py
│  ├─ 2_simulador_ti_vs_si.py
│  ├─ 3_disenador_producto.py
│  └─ 4_auditoria_reporte.py
└─ utils/
   ├─ __init__.py
   ├─ economics.py
   └─ reporting.py
```

# ⚛️ NANOLEVIATAN SECURITY SISTEMS

> *"La luz no solo sale de las grietas, también de los átomos."*

**NANOLEVIATAN** es la defensa atómica mínima, portátil y gratuita del ecosistema HIPERLEVIATAN. Cabe en un router, en una Raspberry Pi o en cualquier rincón humilde de la red. No necesita GPUs, contratos ni licencias. Solo un Guardián que se niega a ser víctima.

---

## 🛡️ ¿Qué puede hacer?

- Filtrar tráfico malicioso en el borde con **eBPF/XDP a 120 ns** (CPU a 37 °C).
- Detectar ataques comunes (fuerza bruta, escaneos, inyecciones) con una **red FLN híbrida** y umbrales de Markov/Chebyshev.
- Auto-defensa con **JWT rotativo** (30 min → 20 s bajo ataque) y bloqueo automático de IPs abusivas.
- Visión perimetral ligera mediante **YOLOv11 Nano** (2.6 M parámetros, 1.5 ms de inferencia).
- Registro inmutable de incidentes en un **árbol de Merkle** autocontenido (sin dependencias externas).
- Dashboard minimalista para monitorización en local (HTML5 + Canvas, sin frameworks pesados).

---

## 🚀 Inicio rápido

```bash
git clone https://github.com/Edmundo366/nanoleviatan-security.git
cd nanoleviatan-security
docker compose up -d

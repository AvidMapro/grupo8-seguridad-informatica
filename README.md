# 🔐 Grupo 8 - Seguridad Informática

> **Trabajo Académico** — Análisis de puertos críticos, vectores de acceso físico y herramientas de auditoría.

---

## 📁 Estructura del Proyecto

```
grupo8-seguridad-informatica/
├── puertos/
│   ├── windows/          # Análisis de 5 puertos críticos en Windows
│   └── linux/            # Análisis de 5 puertos críticos en Linux
├── perifericos/          # Análisis de 5 vectores físicos de acceso
├── herramientas/
│   └── lector_credenciales.bat  # Script de auditoría (uso educativo)
└── README.md
```

---

## 🪟 5 Puertos Críticos en Windows

| Puerto | Servicio | Riesgo |
|--------|----------|--------|
| 636    | LDAPS    | Intercepción de autenticación |
| 5357   | WSD      | Enumeración de dispositivos |
| 5000   | UPnP/Dev | Acceso a APIs sin autenticación |
| 1434   | SQL Server Browser | Fingerprinting de BD |
| 49152  | RPC Dinámico | Movimiento lateral |

## 🐧 5 Puertos Críticos en Linux

| Puerto | Servicio | Riesgo |
|--------|----------|--------|
| 873    | rsync    | Exfiltración de archivos |
| 9200   | Elasticsearch | Acceso sin auth a datos |
| 3690   | SVN      | Lectura de repositorios |
| 5003   | FileMaker | Acceso a BD propietaria |
| 8000   | HTTP Dev | Exposición de apps en desarrollo |

## 🔌 5 Periféricos / Vectores Físicos

1. **BadUSB (HID Emulation)** — Emula teclado para ejecutar comandos
2. **CD/DVD USB Externo** — Arranque de SO live sin autenticación
3. **Tarjeta de Captura HDMI** — Intercepta señal de video/datos
4. **Cámaras IoT / Ethernet** — Acceso remoto por credenciales default
5. **NAS de Bolsillo USB** — Exfiltración masiva de datos

---

## ⚠️ Aviso Legal

Este repositorio es **exclusivamente académico**. Todo el contenido fue desarrollado para la materia de Seguridad Informática. El uso de estas técnicas fuera de entornos de laboratorio controlados y sin autorización explícita es ilegal.

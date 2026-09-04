# Seguridad Informática Grupo 8

Trabajo académico y defensivo sobre exposición de servicios de red, vectores de acceso físico y recolección de evidencia para auditorías autorizadas en Windows y Linux.

## Objetivo

Identificar configuraciones que aumentan la superficie de ataque y documentar controles preventivos. El material está orientado al análisis de riesgos y a la concienciación en laboratorios controlados; no constituye una guía de intrusión.

## Alcance

- Servicios y puertos seleccionados en Windows y Linux.
- Riesgos asociados a configuraciones expuestas o sin autenticación adecuada.
- Vectores físicos como dispositivos USB, periféricos de captura y equipos IoT.
- Script de laboratorio para recopilar información del sistema durante una auditoría autorizada.
- Recomendaciones de mitigación y controles de acceso.

## Análisis de puertos

### Windows

| Puerto | Servicio estudiado | Enfoque defensivo |
| --- | --- | --- |
| 636 | LDAPS | Cifrado y validación de certificados |
| 5357 | WSD | Descubrimiento y exposición de dispositivos |
| 5000 | UPnP o servicios de desarrollo | Autenticación y restricción de interfaces |
| 1434 | SQL Server Browser | Reducción de enumeración de servicios |
| 49152 | RPC dinámico | Segmentación y reglas de firewall |

### Linux

| Puerto | Servicio estudiado | Enfoque defensivo |
| --- | --- | --- |
| 873 | rsync | Autenticación y exposición de módulos |
| 9200 | Elasticsearch | Control de acceso y aislamiento de red |
| 3690 | SVN | Permisos del repositorio y cifrado de transporte |
| 5003 | FileMaker | Restricción de servicios de base de datos |
| 8000 | Servidores HTTP de desarrollo | Evitar despliegues accidentales en interfaces públicas |

## Vectores físicos

El repositorio analiza el riesgo de dispositivos HID programables, unidades de arranque externas, capturadoras, cámaras IoT y almacenamiento portátil. Las medidas recomendadas incluyen control de puertos, arranque seguro, cifrado, inventario de periféricos, segmentación de red y políticas de mínimo privilegio.

## Herramienta de auditoría

`herramientas/lector_credenciales.bat` recopila información sensible del equipo y puede consultar configuraciones de red. Debe utilizarse únicamente en una máquina de laboratorio propia o con autorización escrita, sin credenciales reales y sin enviar resultados a terceros. Revisa `herramientas/README_herramienta.md` antes de cualquier ejecución.

## Estructura

```text
puertos/windows/   Análisis de servicios en Windows
puertos/linux/     Análisis de servicios en Linux
perifericos/       Vectores físicos y mitigaciones
herramientas/      Material de laboratorio para auditoría autorizada
```

## Uso autorizado

Este contenido es exclusivamente académico. No ejecutes herramientas ni pruebes configuraciones en sistemas, redes o cuentas sin autorización explícita. Quien utilice el material es responsable de cumplir la legislación aplicable, las políticas institucionales y el alcance acordado de la auditoría.

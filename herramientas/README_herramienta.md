# 🛠️ Herramienta de Auditoría — lector_credenciales.bat

## ⚠️ AVISO IMPORTANTE

Esta herramienta es **exclusivamente para uso académico y educativo** en entornos de laboratorio controlados. Su uso en sistemas ajenos sin autorización expresa es **ilegal** y viola el Código Orgánico Integral Penal (COIP) del Ecuador, artículos 229-234 sobre delitos informáticos.

---

## ¿Qué hace el script?

El script `lector_credenciales.bat` realiza las siguientes acciones de auditoría:

1. **Información del sistema**: Hostname, usuario, dominio, versión de Windows
2. **Usuarios locales**: Lista todos los usuarios de la máquina
3. **Credential Manager**: Muestra credenciales guardadas en Windows (sin mostrar contraseñas en texto plano directamente, solo las entradas)
4. **Redes WiFi**: Lista todas las redes WiFi guardadas con sus contraseñas en texto plano (usando `netsh wlan show profile key=clear`)
5. **Conexiones activas**: Muestra conexiones TCP/IP establecidas
6. **Envío SMTP**: Envía el reporte generado a un destinatario configurado vía email

---

## Configuración antes de ejecutar

Edita las siguientes variables al inicio del script:

```bat
set SMTP_TO=tu_email@gmail.com        <- Email destinatario
set SMTP_FROM=remitente@gmail.com      <- Email remitente
set SMTP_SERVER=smtp.gmail.com         <- Servidor SMTP
set SMTP_PORT=587                      <- Puerto SMTP (587 para TLS)
```

Y en la línea de PowerShell, reemplaza `TU_PASSWORD_AQUI` por la contraseña del email remitente (o App Password si usas Gmail).

---

## Requisitos

- Windows 10/11
- PowerShell 5.0 o superior (incluido por defecto)
- Acceso a internet para el envío SMTP
- Ejecutar **como Administrador** para obtener todos los datos

---

## Cómo ejecutar

```
1. Click derecho sobre lector_credenciales.bat
2. Seleccionar "Ejecutar como administrador"
3. El reporte se guarda en %TEMP%\auditoria_sistema.txt
4. Si SMTP está configurado, el reporte se envía automáticamente
```

---

## Contexto académico

Esta herramienta demuestra cómo los atacantes usan scripts BAT/PowerShell para:
- Recopilar información del sistema rápidamente
- Extraer credenciales almacenadas (WiFi, Credential Manager)
- Exfiltrar datos vía SMTP de forma automatizada

Es la base técnica de ataques como **credential harvesting** combinado con **BadUSB** (el dispositivo HID analizado en la sección de periféricos ejecutaría este script automáticamente).

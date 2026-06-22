# Puerto 5357 — WSD (Web Services on Devices)

## ¿Qué es?
WSD (Web Services on Devices) es un protocolo de Microsoft para descubrimiento e interacción con dispositivos de red como impresoras, escáneres y otros periféricos. Se activa automáticamente en Windows con la función "Detección de redes".

## ¿Por qué es crítico?
- Permite enumerar todos los dispositivos conectados a la red local
- No requiere autenticación para responder a solicitudes de descubrimiento
- Puede revelar información del sistema operativo, hostname y servicios activos
- Ha sido objetivo de ataques de amplificación DDoS (WSD amplification)

## Vector de ataque
1. Enviar una solicitud WSD a la IP objetivo en el puerto 5357
2. La respuesta revela metadatos del sistema sin autenticación

```bash
# Con nmap, detectar el servicio
nmap -p 5357 --script http-wsd-enum <ip_objetivo>

# Request HTTP manual
curl http://192.168.1.x:5357/
```

## ¿Cómo verificar si existe la brecha?
```powershell
# En Windows, verificar si el puerto está escuchando
netstat -an | findstr :5357
```
Si aparece en estado LISTENING, el servicio está activo y expuesto.

## Mitigación
- Deshabilitar la función "Detección de redes" en redes públicas
- Bloquear el puerto 5357 en el firewall de Windows
- Deshabilitar el servicio SSDP Discovery si no es necesario

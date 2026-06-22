# Puerto 5000 — UPnP / Servicios de Desarrollo

## ¿Qué es?
El puerto 5000 es utilizado por múltiples servicios en Windows:
- **UPnP (Universal Plug and Play)**: protocolo de descubrimiento de dispositivos domésticos
- **Servidores de desarrollo**: Flask, Django, aplicaciones Node.js en modo dev
- **Docker API** en algunas configuraciones
- **Synology NAS** usa el 5000 para su panel web HTTP

## ¿Por qué es crítico?
- UPnP no tiene autenticación; cualquier dispositivo en la red puede solicitar redirección de puertos al router
- Si se expone al exterior, permite a atacantes remotos reconfigurar el router
- Las aplicaciones en modo desarrollo suelen carecer de autenticación y exponer datos sensibles

## Vector de ataque
```bash
# Escaneo y detección
nmap -p 5000 -sV <ip_objetivo>

# Intentar acceso HTTP directo
curl http://192.168.1.x:5000/

# Herramienta Miranda para explotar UPnP
python3 miranda.py -i <ip_objetivo>
```

## ¿Cómo verificar si existe la brecha?
```powershell
# Verificar proceso usando el puerto
netstat -b -n | findstr :5000
```
Si un servicio responde con datos de configuración sin pedir credenciales, la brecha existe.

## Mitigación
- Deshabilitar UPnP en el router y en Windows
- Nunca exponer servidores de desarrollo a la red local sin autenticación
- Usar variables de entorno para diferenciar entornos dev/prod

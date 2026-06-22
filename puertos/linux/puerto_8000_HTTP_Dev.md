# Puerto 8000 — HTTP Servidor de Desarrollo

## ¿Qué es?
El puerto 8000 es un puerto HTTP alternativo muy usado para servidores web en modo desarrollo:
- `python3 -m http.server` (por defecto usa 8000)
- Django en modo desarrollo (`manage.py runserver`)
- Servidores de prueba de múltiples frameworks
- Aplicaciones web embebidas en dispositivos IoT

## ¿Por qué es crítico?
- Los servidores en modo dev raramente tienen autenticación
- `python3 -m http.server` expone **todo el sistema de archivos** desde el directorio actual
- Si se ejecuta en `/` (raíz), se puede navegar por todos los archivos del sistema
- Aplicaciones en modo debug (Django `DEBUG=True`) exponen tracebacks con código fuente y variables

## Vector de ataque
```bash
# Detectar servidor en puerto 8000
nmap -p 8000 -sV <ip_objetivo>

# Acceder al servidor
curl http://192.168.1.x:8000/

# Si es python http.server, intentar navegar a archivos sensibles
curl http://192.168.1.x:8000/etc/passwd
curl http://192.168.1.x:8000/../../../etc/shadow

# Fuzzing de directorios
gobuster dir -u http://192.168.1.x:8000 -w /usr/share/wordlists/common.txt
```

## ¿Cómo verificar si existe la brecha?
```bash
# Verificar si el servidor expone el directorio
curl -s http://192.168.1.x:8000/ | grep -i "directory listing"
```

## Mitigación
- Nunca ejecutar servidores de desarrollo en producción
- Vincular el servidor solo a localhost: `python3 -m http.server --bind 127.0.0.1 8000`
- Usar firewall para bloquear el puerto 8000 en interfaces públicas
- Configurar `DEBUG=False` en aplicaciones Django/Flask en producción

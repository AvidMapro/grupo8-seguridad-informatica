# Puerto 5003 — FileMaker Database Server

## ¿Qué es?
El puerto TCP 5003 es usado por **FileMaker Pro Database Server** (ahora Claris FileMaker), un sistema de gestión de bases de datos de Apple. También puede ser usado por otros servicios como streaming de audio (icecast) o servicios personalizados.

## ¿Por qué es crítico?
- FileMaker permite acceso remoto a bases de datos con credenciales débiles o por defecto
- Si las credenciales son `admin/admin` o similares, el atacante accede directamente a los datos
- Las bases de datos FileMaker suelen contener información empresarial crítica: clientes, finanzas, inventario

## Vector de ataque
```bash
# Detección con nmap
nmap -p 5003 -sV <ip_objetivo>

# Intentar conexión con FileMaker Pro Client o herramientas como fmnet
# Fuerza bruta de credenciales
nmap -p 5003 --script ftp-brute <ip_objetivo>
```

## ¿Cómo verificar si existe la brecha?
1. Abrir FileMaker Pro
2. Ir a Archivo → Abrir Remoto
3. Ingresar la IP del servidor
4. Si lista bases de datos sin autenticación, la brecha existe

## Mitigación
- Cambiar credenciales por defecto inmediatamente tras la instalación
- Habilitar cifrado TLS en las conexiones FileMaker
- Restringir acceso al puerto 5003 por IP en el firewall
- Habilitar logs de acceso y auditoría en FileMaker Server

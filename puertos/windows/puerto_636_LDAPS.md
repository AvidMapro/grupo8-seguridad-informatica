# Puerto 636 — LDAPS (LDAP sobre SSL)

## ¿Qué es?
LDAPS es la versión cifrada del protocolo LDAP (Lightweight Directory Access Protocol). Se usa para autenticación y consultas al Directorio Activo (Active Directory) en entornos Windows corporativos.

## ¿Por qué es crítico?
- Transmite credenciales de usuarios del dominio
- Si el certificado SSL es inválido o autofirmado, puede ser interceptado con ataques Man-in-the-Middle
- Un atacante que logre escuchar en este puerto puede capturar hashes de contraseñas

## Vector de ataque
1. Escanear la red con `nmap -p 636 <ip_objetivo>`
2. Si el puerto está abierto, usar herramientas como `ldapsearch` o `BloodHound` para enumerar usuarios y grupos
3. Intentar conexión anónima: `ldapsearch -H ldaps://<ip> -x -b "dc=dominio,dc=com"`

## ¿Cómo verificar si existe la brecha?
```bash
# Comprobar si acepta bind anónimo
ldapsearch -x -H ldaps://192.168.1.10 -b "" -s base namingContexts
```
Si devuelve datos sin credenciales, hay una brecha de enumeración abierta.

## Mitigación
- Deshabilitar bind anónimo en Active Directory
- Usar certificados SSL/TLS válidos y actualizados
- Implementar firewall para restringir el puerto 636 solo a servidores internos autorizados
- Monitorear logs de autenticación LDAP

# Puerto 3690 — SVN (Apache Subversion)

## ¿Qué es?
El puerto 3690 es el puerto por defecto del servidor **svnserve**, el servidor nativo del sistema de control de versiones Apache Subversion (SVN). Permite acceso a repositorios de código fuente.

## ¿Por qué es crítico?
- En configuraciones por defecto, permite acceso anónimo de lectura a todos los repositorios
- El código fuente puede contener contraseñas hardcodeadas, claves API, configuraciones de BD
- Un atacante puede obtener arquitectura completa de la aplicación para planear ataques dirigidos

## Vector de ataque
```bash
# Listar repositorios disponibles
svn list svn://192.168.1.x/

# Hacer checkout completo del repositorio
svn checkout svn://192.168.1.x/repo_nombre

# Buscar contraseñas en el código descargado
grep -r "password\|passwd\|secret\|api_key" ./repo_nombre/
```

## ¿Cómo verificar si existe la brecha?
```bash
# Nmap para detectar el servicio
nmap -p 3690 --script svn-brute --script-args brute.mode=user <ip>

# Conexión directa (si responde, está activo)
telnet 192.168.1.x 3690
```

## Mitigación
- Configurar `[general] anon-access = none` en svnserve.conf
- Migrar a sistemas modernos de control de versiones (Git)
- Usar svn sobre SSH en lugar del protocolo svn:// nativo
- Revocar acceso anónimo y requerir autenticación para todas las operaciones

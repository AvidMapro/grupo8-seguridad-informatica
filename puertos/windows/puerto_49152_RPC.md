# Puerto 49152 — RPC Dinámico (Inicio del rango efímero)

## ¿Qué es?
El puerto 49152 es el inicio del **rango de puertos dinámicos/efímeros** (49152–65535) de Windows, usados por el servicio **RPC (Remote Procedure Call)**. RPC permite que programas en una computadora ejecuten código en otra máquina de la red.

## ¿Por qué es crítico?
- Windows usa este rango para servicios como WMI, DCOM, Active Directory Replication
- Un atacante que enumere estos puertos puede identificar servicios internos expuestos
- Herramienta clave para **movimiento lateral** en redes Windows comprometidas
- Vulnerabilidades históricas: MS03-026 (Blaster worm) usó RPC/DCOM

## Vector de ataque
```bash
# Enumerar endpoints RPC con nmap
nmap -p 49152-49165 --script msrpc-enum <ip_objetivo>

# Con impacket (Python)
python3 rpcdump.py <ip_objetivo>
```

## ¿Cómo verificar si existe la brecha?
```powershell
# Ver todos los puertos RPC activos
netstat -an | findstr "4915"

# Ver qué procesos usan RPC
tasklist /svc | findstr RPC
```

## Mitigación
- Restringir el rango de puertos RPC dinámicos en el firewall
- Deshabilitar DCOM si no es requerido
- Aplicar parches de seguridad de Windows Update regularmente
- Segmentar la red para limitar acceso a puertos RPC entre segmentos

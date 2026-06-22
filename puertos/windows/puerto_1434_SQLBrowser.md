# Puerto 1434 — SQL Server Browser (UDP)

## ¿Qué es?
El puerto UDP 1434 es usado por el servicio **SQL Server Browser** de Microsoft. Su función es responder a solicitudes de clientes que buscan instancias de SQL Server en la red, devolviendo el puerto TCP dinámico en el que está escuchando cada instancia.

## ¿Por qué es crítico?
- Revela información sobre las instancias de SQL Server instaladas: nombres, versiones y puertos
- Facilita el fingerprinting de bases de datos para ataques dirigidos
- Históricamente, el gusano **Slammer (2003)** se propagó explotando el puerto 1434
- Puede usarse para ataques de fuerza bruta una vez conocida la instancia objetivo

## Vector de ataque
```bash
# Enumerar instancias SQL Server con nmap
nmap -sU -p 1434 --script ms-sql-info <ip_objetivo>

# Respuesta típica revela:
# - ServerName: DESKTOP-ABC123
# - InstanceName: SQLEXPRESS
# - Version: 15.0.2000.5
# - tcp: 49658
```

## ¿Cómo verificar si existe la brecha?
```bash
# Enviar paquete UDP de prueba
echo -e '\x02' | nc -u <ip> 1434
```
Si responde con datos de instancia, el servicio Browser está activo y expuesto.

## Mitigación
- Deshabilitar el servicio SQL Server Browser si no es necesario
- Bloquear UDP 1434 en el firewall perimetral
- Usar instancias nombradas con puertos TCP estáticos y documentados
- Actualizar SQL Server para parchear vulnerabilidades conocidas

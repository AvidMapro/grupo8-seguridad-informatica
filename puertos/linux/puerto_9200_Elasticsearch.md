# Puerto 9200 — Elasticsearch HTTP API

## ¿Qué es?
Elasticsearch es un motor de búsqueda y análisis de datos distribuido. Por defecto escucha en el puerto TCP 9200 para su API REST y **no requiere autenticación** en versiones antiguas y configuraciones básicas.

## ¿Por qué es crítico?
- Miles de instancias Elasticsearch expuestas en internet contienen datos sensibles
- La API permite listar, leer, modificar y eliminar todos los índices (bases de datos)
- Explotado masivamente para robo de datos: millones de registros expuestos históricamente

## Vector de ataque
```bash
# Verificar si está expuesto
curl http://192.168.1.x:9200/

# Listar todos los índices
curl http://192.168.1.x:9200/_cat/indices?v

# Leer datos de un índice
curl http://192.168.1.x:9200/usuarios/_search?pretty

# Ver configuración del cluster
curl http://192.168.1.x:9200/_cluster/settings?pretty
```

## ¿Cómo verificar si existe la brecha?
```bash
# Si este comando devuelve datos sin credenciales, la instancia está desprotegida
curl -s http://192.168.1.x:9200/ | python3 -m json.tool
```

## Mitigación
- Habilitar X-Pack Security (autenticación y TLS) en Elasticsearch
- Nunca exponer el puerto 9200 directamente a internet
- Usar firewall/nginx como reverse proxy con autenticación
- Actualizar a Elasticsearch 8.x que habilita seguridad por defecto

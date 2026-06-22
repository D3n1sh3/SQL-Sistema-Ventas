# 🏪 Sistema de Ventas

## 📌 Descripción del proyecto

Este proyecto modela un sistema básico de ventas para una tienda de tecnología.

Permite registrar:
- clientes
- productos
- ventas
- detalle de ventas

El sistema permite analizar:
- clientes con más compras
- productos más vendidos
- cantidad de ventas realizadas
- ventas con múltiples productos

---

## 🛠️ Tecnologías utilizadas

- PostgreSQL
- SQL

---

## ▶️ Instrucciones de uso

1. Ejecutar `schema.sql` para crear las tablas
2. Ejecutar `seed.sql` para insertar los datos
3. Ejecutar `report.sql` para realizar las consultas

---

## 📊 Diagrama ER

```mermaid
erDiagram

    CLIENTES {
        int id_cliente PK
        string nombre
        string email
    }

    PRODUCTOS {
        int id_producto PK
        string nombre
        float precio
    }

    VENTAS {
        int id_venta PK
        date fecha
        int id_cliente FK
    }

    DETALLE_VENTA {
        int id_detalle PK
        int id_venta FK
        int id_producto FK
        int cantidad
    }

    CLIENTES ||--o{ VENTAS : realiza
    VENTAS ||--o{ DETALLE_VENTA : contiene
    PRODUCTOS ||--o{ DETALLE_VENTA : incluye
```

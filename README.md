# 🚗 Wrapping Car Shop (WCS) — Sistema de Gestión Integral

Sistema web full-stack desarrollado para digitalizar la operación completa de un taller especializado en wrapping y estética automotriz: gestión de clientes, flota vehicular, catálogo de servicios, control de insumos en almacén, órdenes de trabajo, citas, calidad y facturación.

> **Nota de Propiedad Intelectual:** Este repositorio público documenta la arquitectura técnica, diseño relacional de base de datos y demostración visual del sistema en producción. El código fuente completo y los scripts DDL/DML se mantienen en repositorio privado con todos los derechos reservados.

---

## 🏗️ Arquitectura del Sistema

* **Base de Datos:** Microsoft SQL Server (Modelo relacional normalizado en **3FN con 30 tablas** organizadas en 8 módulos funcionales, integridad referencial estricta y funciones escalares T-SQL).
* **Backend:** Node.js + Express + controlador nativo ODBC (`msnodesqlv8`) con autenticación integrada de Windows.
* **Frontend:** HTML5, CSS3 y JavaScript Vanilla con interfaz oscura responsiva (*Dark UI*), adaptable a PC y dispositivos móviles en red local.
* **Despliegue y Producción:** Ejecución continua 24/7 en segundo plano mediante **PM2**, arranque automático en Windows y acceso multiusuario por IP estática en red LAN.

---

## 🗄️ Modelo Relacional (8 Módulos / 30 Tablas)

![Modelo Relacional WCS](Modelo_WCS.drawio.png)

---

## 📸 Vistas del Sistema en Producción

### 1. Gestión de Clientes e Integración T-SQL
![Gestión de Clientes](creacion_de_cliente.png)

### 2. Registro de Flota Vehicular y Vinculación Automática
![Flota Vehicular](Prueba_De_registro_coche.png)

### 3. Servidor Activo 24/7 en Producción (PM2)
![Servidor PM2](evidencia_2.png)

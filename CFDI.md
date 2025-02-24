Aquí tienes la información sobre CFDI 4.0 en un formato más claro y estilizado en Markdown:

---

## 📝 CFDI 4.0 - General

### ℹ️ **Datos Generales**

En esta sección se introducen los datos principales del comprobante fiscal:

- **Información del emisor y receptor**: Datos esenciales sobre ambas partes.
- **Fecha y hora de expedición**: Momento exacto de la emisión de la factura.
- **Datos adicionales**:
  - Forma de pago.
  - Método de pago.
  - Número de certificado y sello digital.
- Para ciertos clientes, como “Público en general”, se agrega la **Información global**, que incluye datos sobre periodicidad, mes(es) y año.

### 🔢 **Relacionados**

Permite vincular facturas previas o complementarias:

- **Folio fiscal (UUID)**: Introduce el UUID de la factura relacionada.
- **Tipo de relación**: Define cómo se vinculan los documentos (por ejemplo, sustitución o devolución).

### 🔢  **Conceptos**

Aquí se registran los conceptos o partidas que componen la factura:

- Cada concepto incluye campos obligatorios como:
  - Clave del producto o servicio.
  - Descripción.
  - Cantidad.
  - Unidad.
  - Valor unitario.
  - Importe.
- Se puede **reutilizar conceptos** previamente guardados mediante el botón **“Histórico”** o buscarlos a través de **“ProdServ”**.

### 🏚️ **Impuestos**

En este apartado se detallan los impuestos aplicables a la factura:

- Se configuran los **impuestos trasladados** (por ejemplo, IVA) y, si es necesario, los **retenidos**.
- Cada impuesto debe incluir:
  - Base.
  - Tipo de impuesto.
  - Factor (por ejemplo, tasa o cuota).
  - Importe correspondiente.
- La interfaz permite **revisar y modificar** estos datos antes de generar la factura.

---

## 📝 **XML y PDF**

### 🔢 **Complementos Disponibles**

---

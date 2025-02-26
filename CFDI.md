## 📝 CFDI 4.0 - General

### ℹ️ **Datos Generales**

En esta sección se introducen los datos principales del comprobante fiscal:

- **Información del emisor y receptor**: Datos esenciales sobre ambas partes como lo son RFC y Razón Social.
- **Fecha y hora de expedición**: Momento exacto de la emisión de la factura (Requiere activación).
- **Datos adicionales**:
  - Forma de pago: Se refiere al medio físico y/o electrónico utilizado para efectuar el pago de un bien o servicio.
  - Método de pago: Indica la modalidad en que se realiza el pago puede ser PUE (Pago en una sola exhibición) o PPD (Pago en Parcialidades)
- **Folio y serie del comprobante**.
- **Lugar de Expedición**.
- **Tipo del Comprobante:** Puede seleccionar entre Factura (CFDI de Ingreso), Traslado, Egresos (Notas de crédito), Recibos de arrendamiento, etc.
- **Uso del CFDI:** Indica la finalidad o el destino fiscal que el receptor le dará al comprobante. Se selecciona de un catálogo oficial del SAT
- **Moneda:** Divisa en la que se lleva a cabo la transacción.
- **Observaciones:** Datos adicionales de la factura.

- Para casos específicos, como facturas de venta general, se agrega la **Información global**, que incluye datos sobre periodicidad, mes(es) y año.


![Datos Generales](https://github.com/NTlink/ntlink-portal-documentation/blob/master/images/general.gif)



### 🔢 **Relacionados**

Permite vincular facturas previas o complementarias:

- **Folio fiscal (UUID)**: Introduce el UUID de la factura relacionada.
- **Tipo de relación**: Define cómo se vinculan los documentos (por ejemplo, sustitución o devolución).

![Relacionados](https://github.com/NTlink/ntlink-portal-documentation/blob/master/images/Relacionados.gif)


### 🔢  **Conceptos**

Aquí se registran los conceptos o partidas que componen la factura:

- Cada concepto incluye campos obligatorios como:
  - Clave del producto o servicio.
  - Descripción.
  - Cantidad.
  - Unidad.
  - Valor unitario.
  - Importe.
- Se puede **reutilizar conceptos** previamente guardados mediante el botón **“Histórico”** o buscar claves del catalago SAT a través de **“ProdServ”**.


![Concepto](https://github.com/NTlink/ntlink-portal-documentation/blob/master/images/concpeto.gif)


### 🏚️ **Impuestos**

En este apartado se detallan los impuestos aplicables a la factura:

- Se configuran los **impuestos trasladados** (por ejemplo, IVA) y, si es necesario, los **retenidos**.
- Cada impuesto debe incluir:
  - Base.
  - Tipo de impuesto.
  - Factor (por ejemplo, tasa o cuota).
  - Importe correspondiente.
- La interfaz permite **revisar y modificar** estos datos antes de generar la factura.




![Impuestos](https://github.com/NTlink/ntlink-portal-documentation/blob/master/images/impuestos.gif)

---

## 📝 **XML y PDF**

Una vez el llenado del comprobante este terminado y el CFDI cumpla con las validaciones correspondientes, se procederá a timbrar el comprobante.
Al terminar el proceso de certificación el portal entrega el archivo XML correspondiente y representación impresa (PDF) para su consulta, al mismo tiempo, estos se envían vía correo electrónico al email configurado en el receptor del comprobante (Cliente) 


![timbrado](https://github.com/NTlink/ntlink-portal-documentation/blob/master/images/timbrado.gif)



### 🔢 **Complementos Disponibles**

---

# Hotel Jardín Plaza · Gestión diaria del hotel

Aplicación de escritorio que controla habitaciones, huéspedes, dinero, minibar, limpieza y nómina de un hotel. Funciona en el computador del hotel, **sin internet**.

## Qué hace

| Módulo | Funciones |
|---|---|
| Tablero de habitaciones | Ocupada, libre, en aseo o bloqueada; estado de pago, desayunos y deudas a la vista |
| Ingreso y salida | Huésped y acompañantes, tarifa especial, noches adicionales y cobro final con motivo si cambia el valor |
| Pagos | Efectivo, transferencia o mixto, abonos y cartera de clientes corporativos |
| Minibar y desayunos | Inventario, cargos a la habitación, venta libre y cobro de deudas |
| Caja | Turnos de recepción y de minibar, gastos, cuadre general consolidado y PDF de cierre |
| Nómina | Liquidación por empleado y turno a partir del dinero registrado |
| Clientes | Historial, calificaciones, preferenciales y archivo |
| Limpieza | Hojas de aseo y desinfección por área y día, lecturas de agua y energía, firma digital, PDF y Excel |
| Administración | Usuarios, guía de tarifas, historial de cambios y respaldos |

**Tres roles:** administrador, recepción y limpieza, cada uno con su propio menú.

## Arquitectura

```mermaid
flowchart LR
  R[Interfaz<br/>React + TypeScript] --> P[Preload<br/>contextBridge]
  P --> I[Módulos IPC<br/>uno por área]
  I --> S[Servicios<br/>pagos, estadías, auditoría]
  S --> DB[(SQLite local)]
  DB --> B[Respaldos automáticos]
```

## Decisiones técnicas
- **La base de datos impide errores:** no puede haber dos estadías activas en la misma habitación.
- **Puertas de control:** no se puede dar salida con deudas de minibar o noches sin resolver.
- **Cierres que no cambian:** cada cuadre guarda una foto de sus movimientos.
- **Trazabilidad:** queda registrado quién cambió qué, con el valor anterior y el nuevo.
- **Respaldo antes de actualizar** la estructura de la base de datos.

## Tecnologías
Electron · React 18 · TypeScript · Tailwind CSS · SQLite · jsPDF · Playwright

El código fuente es privado; puedo mostrarlo en una entrevista.

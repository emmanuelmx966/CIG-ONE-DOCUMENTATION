---
document_id: DOM-001
title: "Dominios y procesos"
version: 0.1.0
language: es
status: DRAFT
project: CIG ONE
created: 2026-12-21
last_updated: 2026-12-21
---

# Dominios y procesos empresariales

Dominios: organización/gobierno, identidad, RH, compras, ventas, catálogo/ingeniería, inventarios, planificación, producción, calidad, mantenimiento, finanzas, documentos, analítica, integraciones, configuración y automatización.

Propiedad maestra conceptual: Organización—empresas/plantas; Seguridad—identidades/permisos; RH—empleados; Compras—proveedores; Ventas—clientes; Catálogo/Ingeniería—materiales/productos; catálogo compartido—UOM; configuración financiera—monedas. Asignación detallada pendiente de aprobación.

## Flujo de recepción
Compras crea orden → Almacén recibe → Inventarios registra en estado restringido → Calidad realiza IQC → aprobado: Inventarios habilita disponibilidad por operación autorizada → rechazado: cuarentena/NCR/disposición → Producción consume solo material elegible. Ejemplo de especificación, no software implementado.

## Modelos de manufactura
Discreta: BOM multinivel, operaciones, ensamble, seriales, genealogía. Repetitiva: líneas, estaciones, ciclos, turnos, tasas. Procesos: recetas, formulaciones, lotes, mezclas, rendimiento y coproductos. Bajo pedido: pedido, configuración, ingeniería específica y proyecto. Deben coexistir mediante reglas especializadas.

Trazabilidad industrial: lotes/series, trazabilidad hacia adelante y atrás, revisiones BOM/rutas/recetas, ECO/ECN, no conformes, cuarentena/liberación, UOM, aprobaciones, documentos controlados, consumos, tiempos y scrap.
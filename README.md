# MINETRIA · Que cada viaje cuente

Proyecto que nació en los cursos de **Despega 2026** de GearBox UdeC (Universidad de Concepción) y que queremos convertir en startup. En el equipo me encargo de los datos y la IA.

> Este repositorio muestra el avance del proyecto. El código es privado.

![Inicio](capturas/01-inicio.jpg)

## El problema

Las tolvas de los camiones mineros Komatsu 930E se desgastan por abrasión y se reparan soldando planchas de acero de unos 300 kg. Con los años, ese acero se acumula y puede llegar a unas **15 toneladas**. Si nadie actualiza el peso vacío (tara) en la pesa a bordo, **la pesa cuenta ese acero como mineral en cada viaje**: la mina cree que mueve más mineral del que realmente mueve, y los camiones pueden ir sobrecargados.

## La solución

MINETRIA estima el **peso vacío real** de cada camión con machine learning, a partir de los pesajes que la mina ya registra. Detecta cuándo cambió y recomienda una acción por camión: reparar sin sumar peso, reforzar, cambiar o rediseñar la tolva, o revisar cómo se carga.

## El prototipo

Una aplicación web para validar la idea con expertos en mantenimiento minero. Usa datos de ejemplo: los pesos finales de los 16 camiones vienen de un estudio de caso público, y los historiales de pesajes y reparaciones son simulados.

### Flota: qué camiones conviene intervenir primero
Estado de cada camión, acero acumulado sobre el peso de fábrica, peso vacío en la pesa vs. el estimado, carga real por ciclo y acción sugerida.

![Flota](capturas/02-flota.jpg)

### Ficha del camión
Compara el ticket de la pesa a bordo con el estimado por MINETRIA y muestra cuánto acero se está contando como mineral en cada viaje.

![Ficha del camión](capturas/03-ficha-camion.jpg)

### Tolva en 3D
Visor interactivo con el desgaste por zona y las planchas soldadas a lo largo del tiempo. Permite registrar reparaciones y genera una propuesta de orden de trabajo.

![Tolva en 3D](capturas/04-tolva-3d.jpg)

### Del dato a la decisión
Medir → Estimar → Comparar → Decidir, y las alternativas para registrar el estado de la tolva.

![Datos y captura](capturas/05-datos.jpg)

## Tecnología

- **Aplicación web:** React, TypeScript, Vite y Three.js (visor 3D), con un sistema de diseño propio.
- **Modelo:** Python. Compara gradient boosting y regresión Ridge con referencias sin ML, validando con camiones que el modelo no vio. Por ahora se prueba con pesajes sintéticos, a la espera de datos reales de una faena.

## Estado

- [x] Problema dimensionado con un estudio de caso de 16 camiones
- [x] Prototipo web funcional para reuniones con expertos
- [x] Primera versión del modelo con datos sintéticos
- [x] Pitch del proyecto
- [ ] Definición del modelo mecánico
- [ ] Validación con datos reales de una faena

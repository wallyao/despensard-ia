# DespensaRD IA: Planificador de Comidas, Equilibrio Nutricional y Comparador de Precios

*Building AI course project*

## En pocas palabras
**DespensaRD IA** es un asistente inteligente de alimentación cotidiana y compras que cruza los ingredientes que ya tienes en casa, el equilibrio entre comidas saludables y comidas menos saludables (o antojos), y los precios en supermercados de República Dominicana para armar menús semanales prácticos, ajustar la dieta sin culpa y optimizar la lista de compras al menor costo posible.

## Antecedentes
En la rutina diaria —entre estudios, trabajo, presupuesto ajustado y falta de tiempo—, planificar qué comer y qué comprar suele generar varios problemas acumulativos:

* **Desperdicio de alimentos y compras duplicadas:** Muchas veces se compran ingredientes que ya existen en la despensa o nevera mientras otros vencen sin usarse.
* **Rigidez o desorden nutricional:** Las dietas demasiado estrictas suelen abandonarse ante un antojo o una comida fuera de casa, mientras que comer sin ningún criterio dificulta mantener un balance entre comidas nutritivas y opciones más indulgentes.
* **Variación de precios entre supermercados:** Un mismo producto o presentación puede tener precios distintos según el supermercado, la sucursal o las promociones vigentes en República Dominicana, lo que encarece la canasta familiar cuando se compara poco o se compra a ciegas.

Este proyecto nace del interés por aplicar inteligencia artificial a una necesidad real y cotidiana: ayudar a personas y hogares a comer mejor, evitar desperdicios y cuidar su bolsillo mediante decisiones prácticas y adaptables.

## Datos y técnicas de IA

### Fuentes de datos
* **Inventario del hogar:** Lista de ingredientes disponibles, cantidades aproximadas y fechas de caducidad o prioridad de consumo ingresadas por el usuario.
* **Catálogo de recetas y perfil nutricional:** Recetas cotidianas (económicas, rápidas, saludables y opciones ocasionales o más indulgentes) con información nutricional orientativa (calorías, proteínas, fibra, grasas/azúcares y nivel de procesamiento).
* **Precios y presentaciones en supermercados de RD:** Catálogos web públicos y referencias de precios de supermercados dominicanos (por ejemplo, Supermercados Nacional, Jumbo y Supermix, además de fuentes públicas de referencia de precios como Precios.com.do o MICM Precios Justos, respetando sus condiciones de uso).

### Técnicas de IA
* **Normalización y emparejamiento de entidades (*Entity Matching* / NLP):** Relacionar un ingrediente o producto de la lista (por ejemplo, *"pechuga de pollo"*, *"arroz"* o *"tomate"*) con distintas marcas, nombres comerciales y unidades de medida (libras, paquetes, latas o mililitros) en cada tienda para comparar precios en condiciones equivalentes.
* **Sistemas de recomendación con restricciones:** Generar menús semanales y listas de compras que prioricen ingredientes ya disponibles, reduzcan el gasto total y mantengan un equilibrio semanal entre comidas saludables y comidas menos saludables.
* **Procesamiento de lenguaje natural (NLP / LLMs):** Interpretar entradas cotidianas en lenguaje natural —como *"hoy comí empanadas y refresco, ¿qué ceno algo ligero?"*— y reajustar las siguientes comidas sin mensajes punitivos.
* **Detección de ofertas y variaciones de precio:** Identificar precios más bajos o promociones relevantes para recomendar dónde conviene comprar cada producto o la cesta completa.

## ¿Cómo se utiliza?
El sistema está pensado para estudiantes, trabajadores independientes y hogares en República Dominicana que buscan ahorrar dinero y tiempo sin renunciar a una alimentación flexible:

1. **Registro de despensa y preferencias:** El usuario indica qué ingredientes tiene en casa, su meta principal (ahorro, equilibrio nutricional, rapidez) y si desea contemplar comidas ocasionales o antojos.
2. **Generación del menú semanal:** La IA propone un menú priorizando lo que ya está en casa o próximo a vencer, combinando platos nutritivos y económicos con un margen flexible para comidas menos saludables.
3. **Reajuste dinámico tras una comida fuera de plan:** Si el usuario registra una comida alta en calorías, grasas o sodio, el sistema adapta comidas posteriores (por ejemplo, sugiriendo una cena más ligera o rica en vegetales y fibra) para reequilibrar la semana de forma gradual.
4. **Comparación de precios y optimización de compra:** Para los insumos faltantes, el sistema consulta los precios disponibles en los supermercados seleccionados, unifica unidades y muestra dónde sale más económico cada producto o cuál opción (una sola tienda o combinación de tiendas) reduce más el costo total.

## Desafíos
* **Limitaciones técnicas y de datos:** Las páginas web de los supermercados pueden cambiar su estructura, actualizar precios con frecuencia, variar la disponibilidad según la sucursal o restringir consultas automatizadas. Además, comparar productos exige normalizar bien unidades y presentaciones para evitar comparaciones injustas.
* **Limitaciones éticas y de salud:** Esta herramienta no sustituye la orientación de un médico ni de un nutricionista clínico. Las estimaciones calóricas y nutricionales son aproximadas y no deben usarse como tratamiento médico para condiciones como diabetes, alergias alimentarias severas o trastornos de la conducta alimentaria.
* **Costo de traslado frente al ahorro:** Comprar en múltiples supermercados por pequeñas diferencias de precio puede no convenir si el costo del transporte o el tiempo invertido supera el ahorro obtenido.

## ¿Qué sigue?
* Incorporar captura de fotos de la nevera o facturas de compra mediante visión artificial y OCR para actualizar el inventario más rápido.
* Incluir un cálculo del costo estimado de transporte o entrega a domicilio para evaluar el ahorro neto real al dividir compras entre tiendas.
* Añadir un panel de seguimiento de ahorro acumulado y reducción de desperdicio alimentario a lo largo del mes.
* Contar con apoyo en *web scraping* responsable/APIs de datos, normalización de unidades de medida y diseño de interfaz para pasar de un prototipo conceptual o demo a una aplicación funcional.

## Agradecimientos
* Plantilla y guía del curso **Building AI** (*Elements of AI*), desarrollado por la Universidad de Helsinki y Reaktor.
* Plataforma **GitHub** para la documentación y publicación del proyecto.
* Fuentes públicas de información de precios y referencia comercial en República Dominicana (como Precios.com.do, MICM Precios Justos y catálogos web de supermercados locales), utilizadas como referencia conceptual y de datos.
  
![Diagrama de flujo de DespensaRD IA](watermarked_img_4337766500603690394.webp)

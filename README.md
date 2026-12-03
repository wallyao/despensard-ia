# DespensaRD IA: Menús, Dieta y Precios en RD

Proyecto del curso de Desarrollo de IA

## Resumen

Asistente de IA que planifica menús según tu despensa, equilibra comidas saludables y comidas menos saludables o antojos sin culpa, y compara precios en supermercados de RD para comprar más barato y reducir el desperdicio.

## Antecedentes

En la rutina diaria —entre estudios, trabajo, presupuesto ajustado y falta de tiempo—, planificar qué comer y qué comprar suele generar varios problemas:

* **Desperdicio de alimentos y compras duplicadas:** Se compran ingredientes que ya existen en casa mientras otros caducan.
* **Rigidez o desorden nutricional:** Las dietas extremas suelen abandonarse ante un antojo, mientras que comer sin criterio dificulta mantener un balance.
* **Variación de precios entre supermercados:** Un mismo producto varía de precio según el supermercado, la presentación o las promociones en República Dominicana.

## Datos y técnicas de IA

* **Fuentes de datos:** Inventario del hogar, catálogo de recetas con perfil nutricional orientativo y precios/presentaciones en supermercados de RD (como Supermercados Nacional, Jumbo y Supermix, además de referencias públicas como Precios.com.do y MICM Precios Justos).
* **Técnicas de IA:** Normalización y emparejamiento de entidades (*Entity Matching* / NLP) para comparar unidades equivalentes, sistemas de recomendación con restricciones para equilibrar salud y presupuesto, procesamiento de lenguaje natural para reajustes tras comidas fuera de plan y detección de ofertas.

## ¿Cómo se utiliza?

1. Registra los ingredientes disponibles en tu despensa o nevera y tus preferencias.
2. Recibe un menú semanal que aprovecha lo que ya tienes y contempla comidas saludables y antojos.
3. Si comes algo más pesado o fuera de plan, el sistema reajusta comidas posteriores de forma equilibrada.
4. Compara precios entre supermercados de RD para armar la cesta más económica.

![Diagrama de flujo de DespensaRD IA](watermarked_img_4337766500603690394.webp)

## Desafíos

* Cambios en webs de supermercados, disponibilidad por sucursal, diferencias de unidades/presentaciones y costo de traslado frente al ahorro.
* No sustituye orientación médica ni nutricional profesional; las estimaciones nutricionales son aproximadas.

## ¿Qué sigue?

* Incorporar lectura de facturas o fotos de despensa, estimación de costos de envío/transporte y seguimiento de ahorro acumulado.

## Agradecimientos

* Curso **Elementos de IA** / **Building AI** (Universidad de Helsinki y Reaktor), **GitHub** y fuentes públicas de referencia de precios en República Dominicana.

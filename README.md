# Domora — Marketplace Inmobiliario (Prototipo front)

Prototipo **solo front-end** de un marketplace inmobiliario tipo SaaS para Colombia, desarrollado por **DataLab** como apoyo visual a la propuesta para Mónica Trujillo. Referente funcional: Finca Raíz.

> **Marca placeholder:** "Domora" (verde petróleo + dorado) es provisional y se reemplaza por la identidad final cuando se defina el manual de marca.

## 🔗 Demo en vivo

**https://wearedatalab.github.io/marketplace-inmobiliario/**

## Qué incluye (experiencia pública del comprador/visitante)

- **Home** — hero con buscador (arrendar / comprar / proyectos), propiedades destacadas, explorar por ciudad y por tipo, banner publicitario y alertas.
- **Resultados** — lista + mapa interactivo con pines de precio sincronizados, filtros (operación, ciudad, tipo, habitaciones, precio) y ordenamiento.
- **Ficha de propiedad** — galería, características, amenidades, mapa, anunciante verificado, formulario de contacto, WhatsApp/compartir y similares.
- **Favoritos** (guardados en el navegador) e ingreso con magic link / Google.
- 24 propiedades de ejemplo con datos realistas (Bogotá, Medellín, Cartagena, Cali…), precios en COP.

> No incluye backoffice ni panel de anunciante: es un prototipo de la cara pública del producto.

## Tecnología

Archivo único `index.html` autónomo (HTML + CSS + JS, sin dependencias de build). Imágenes vía Unsplash, tipografías Fraunces + Plus Jakarta Sans.

## Uso local

Abre `index.html` en el navegador, o sírvelo:

```bash
python -m http.server 8790
```

---
© 2026 DataLab · Prototipo de demostración

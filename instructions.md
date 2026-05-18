# Instrucciones para crear emails Farmagro en Brevo

## Objetivo

Tomar las capturas de referencia ubicadas en `/mail_mock/` y transformarlas en emails HTML editables y compatibles con Brevo, usando las variables recibidas en el payload.

El resultado debe respetar el diseño visual de cada captura, pero construido como HTML de email: tablas, estilos inline y estructura compatible con clientes como Gmail, Outlook y móviles.

## Fuentes de trabajo

- Mockups visuales: `/mail_mock/`
- Payloads de referencia: `payload.md`
- Banco de imagenes reutilizables: `email_images.html`
- Imagenes locales exportadas: `/images/`

## Reglas generales de HTML para email

- Usar estructura basada en tablas.
- Aplicar estilos inline en cada elemento.
- Mantener un ancho maximo recomendado de `600px`.
- Usar `role="presentation"` en tablas de layout.
- Evitar CSS moderno que tenga soporte limitado en emails: flexbox, grid, position fixed, scripts, videos, formularios y estilos externos.
- Las imagenes deben usar URLs absolutas.
- Agregar siempre `alt`, `width`, `height` cuando aplique y `style="display:block;"` en imagenes principales.
- Los botones deben ser enlaces `<a>` estilizados, no elementos `<button>`.
- Todo texto dinamico debe venir desde el payload cuando exista.

## Importante sobre bordes redondeados

Las tablas no deben tener bordes redondeados directamente. Para aplicar `border-radius`, fondo, padding, borde o sombra, usar una capa interna.

Estructura correcta:

```html
<table role="presentation" width="100%" cellspacing="0" cellpadding="0" border="0">
  <tr>
    <td>
      <div style="border-radius:16px; background:#ffffff; padding:24px;">
        Contenido
      </div>
    </td>
  </tr>
</table>
```

No aplicar `border-radius` directamente en `<table>`, `<tr>` o `<td>` si se busca compatibilidad consistente.

## Variables del payload de Brevo

Usar los atributos enviados en `payload.md`. El objeto base esperado es `data`. En Brevo normalmente se accede a los parametros transaccionales desde `params`, por ejemplo:

```html
{{ params.data.customer_firstname }}
{{ params.data.order_reference }}
{{ params.data.cart_total }}
```

Si el template de Brevo recibe los datos con otro namespace, ajustar solo el prefijo y conservar los nombres de atributos del payload.

## Payload: carrito abandonado

Campos disponibles principales:

- `data.abandoned_minutes`
- `data.cart_id`
- `data.cart_products_total`
- `data.cart_shipping_total`
- `data.cart_total`
- `data.cart_updated_at`
- `data.cart_url`
- `data.contact_url`
- `data.currency`
- `data.customer_email`
- `data.customer_id`
- `data.products`
- `data.related_products`
- `data.shop_url`

Productos del carrito:

- `product.name`
- `product.image_url`
- `product.product_url`
- `product.quantity`
- `product.unit_price`
- `product.total_price`
- `product.category_name`

Usar `data.cart_url` para el CTA principal de recuperar carrito y `data.contact_url` para contacto por WhatsApp.

## Payload: orden / post-compra

Campos disponibles principales:

- `data.carrier_name`
- `data.contact_url`
- `data.currency`
- `data.customer_email`
- `data.customer_firstname`
- `data.customer_lastname`
- `data.order_id`
- `data.order_reference`
- `data.order_status`
- `data.payment_method`
- `data.products`
- `data.related_products`
- `data.reorder_url`
- `data.shipping_address`
- `data.shop_review_url`
- `data.shop_reviews`
- `data.shop_url`
- `data.total_discounts`
- `data.total_paid`
- `data.total_products`
- `data.total_shipping`

Direccion de envio:

- `data.shipping_address.firstname`
- `data.shipping_address.lastname`
- `data.shipping_address.address1`
- `data.shipping_address.address2`
- `data.shipping_address.city`
- `data.shipping_address.state`
- `data.shipping_address.country`
- `data.shipping_address.phone`
- `data.shipping_address.dni`

Usar `data.reorder_url` para recompra, `data.shop_review_url` para resenas y `data.contact_url` para soporte.

## Payload: suscripcion

Campos disponibles principales:

- `data.contact_url`
- `data.customer_id`
- `data.email`
- `data.is_customer`
- `data.main_categories`
- `data.shop_reviews`
- `data.shop_url`

Categorias principales:

- `category.name`
- `category.category_url`
- `category.image_url`
- `category.description`

Usar `data.shop_url` para el CTA principal de visitar la tienda y `data.contact_url` para WhatsApp.

## Listas dinamicas

Cuando un mockup incluya productos, categorias, productos relacionados o resenas, renderizar esos bloques desde los arrays del payload:

- `data.products`
- `data.related_products`
- `data.main_categories`
- `data.shop_reviews`

Ejemplo orientativo:

```html
{% for product in params.data.products %}
  <table role="presentation" width="100%" cellspacing="0" cellpadding="0" border="0">
    <tr>
      <td>
        <div style="background:#ffffff; border-radius:12px; padding:16px;">
          <a href="{{ product.product_url }}">
            <img src="{{ product.image_url }}" alt="{{ product.name }}" width="120" style="display:block; width:120px; height:auto;">
          </a>
          <p style="margin:12px 0 4px; font-family:Arial, sans-serif;">{{ product.name }}</p>
          <p style="margin:0; font-family:Arial, sans-serif;">{{ params.data.currency }} {{ product.total_price }}</p>
        </div>
      </td>
    </tr>
  </table>
{% endfor %}
```

Verificar la sintaxis final del loop dentro del editor de Brevo antes de enviar.

## Formato de precios

- Mostrar siempre la moneda desde `data.currency`.
- Usar los totales del payload, no calcularlos manualmente si ya existen.
- Para carrito abandonado usar `cart_products_total`, `cart_shipping_total` y `cart_total`.
- Para orden usar `total_products`, `total_shipping`, `total_discounts` y `total_paid`.

## Imagenes reutilizables

Estas URLs fueron extraidas de `email_images.html` y se pueden usar en cualquier email.

| Nombre | URL |
| --- | --- |
| LOGO | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b822793f707e033819f9e.png` |
| HERO SUB 1 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81db93f707e033819f99.png` |
| HERO SUB 2 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc56e5e0af9aec5fd6.png` |
| CAT EXAMPLE 1 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81d756e5e0af9aec5fd2.png` |
| CAT EXAMPLE 2 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81d193f707e033819f97.png` |
| CAT EXAMPLE 3 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81d39a7470bfb5388610.png` |
| CAT EXAMPLE 4 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81d493f707e033819f98.png` |
| CAT EXAMPLE 5 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81d39a7470bfb5388611.png` |
| HERO SUB 3 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc244270bfa7fa6466.png` |
| ABANDONED CART 1 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc786b96b28da81139.png` |
| ABANDONED CART 2 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc244270bfa7fa6467.png` |
| ABANDONED CART 3 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc56e5e0af9aec5fd4.png` |
| ORDER CREATED 1 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc56e5e0af9aec5fd5.png` |
| ORDER SENT 1 | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc93f707e033819f9a.png` |
| ORDER DELIVERED 1 REVIEW | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc244270bfa7fa6468.png` |
| ORDER DELIVERED 2 REORDER | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b81dc786b96b28da81138.png` |
| BAG GREEN | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b85ba9a7470bfb538866d.png` |
| CHECK GREEN | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b85ba56e5e0af9aec603b.png` |
| WATERDROP GREEN | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b85ba56e5e0af9aec603a.png` |
| WHATSAPP WHITE | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b85ba244270bfa7fa64de.png` |
| WARNING WHITE | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b85b993f707e03381a005.png` |
| CHECK WHITE | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b85b993f707e03381a004.png` |
| HOUSE GREEN | `https://img.mailinblue.com/11180356/images/content_library/original/6a0b85b993f707e03381a003.png` |

## Checklist antes de entregar un email

- El email replica el mockup correspondiente de `/mail_mock/`.
- Todos los textos variables usan atributos del payload.
- Todos los links importantes vienen del payload: tienda, carrito, producto, recompra, resena o WhatsApp.
- Las imagenes usan URLs absolutas.
- Las tablas no tienen estilos de borde redondeado aplicados directamente.
- Los estilos visuales con `border-radius`, fondo, borde o padding estan en un `<div>` interno.
- El HTML no depende de archivos CSS, scripts ni assets locales.
- El email fue revisado en desktop y mobile dentro de Brevo o un preview compatible.

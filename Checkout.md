# Checkout de Click Pay Redeban

## Integrando el Checkout

El Checkout de Click Pay Redeban simplifica y asegura el procesamiento de pagos. Rápidamente integre el Checkout en su sitio para proporcionarle a sus usuarios una experiencia de pago optimizada y lista para dispositivos móviles, que se encuentra en mejora constante.

La manera más fácil de integrarse a Click Pay Redeban es a través del Checkout, una herramienta integrada que se encarga de crear un formulario HTML, validar los datos de entrada del usuario y proteger los datos de la tarjeta de sus clientes. Al usar el Checkcout, la información confidencial de la tarjeta de crédito se envía directamente a Redeban y no toca su servidor. Click Pay Redeban devuelve a su sitio un objeto con la información de la transacción, resultado de la operación.

Para observar el Checkout en acción, haga clic en el botón de arriba y complete el formulario resultante con:
* Cualquier dirección de correo, sintácticamente válida
* Cualquier número de teléfono, por ejemplo 777777777
* Un nombre de tarjeta habiente
* Una de las [tarjetas de prueba de Redeban](https://developers.clickpayredeban.com/api/en/#test-cards), por ejemplo 4111111111111111
* Cualquier dígito CVC de tres dígitos
* Una fecha de expiración futura

[Revise el ejemplo funcionando >](https://developers.clickpayredeban.com/docs/payments/#checkout)

## Integración

La integración personalizada requiere habilidades sólidas de JavaScript.

Cuando se carga su página, debe crear un _handler object_ utilizando `paymentezCheckout.modal()`. Usted después puede llamar `open()` en el _handler_ en respuesta a cualquier evento. Si usted necesita abortar el proceso de pago, por ejemplo cuando la navegación ocurre en una aplicación de una sola página, llame a `close()` en el _handler_.

```html
<script src="https://cdn.paymentez.com/checkout/1.0.1/paymentez-checkout.min.js"></script>

<button class="js-paymentez-checkout">Purchase</button>


<script>    
  var paymentCheckout = new PaymentezCheckout.modal({
      client_app_code: 'CLIENT_APP_CODE', // Credencial tipo Cliente proporcionadas por Click Pay Redeban
      client_app_key: 'CLIENT_APP_KEY', // Credenciales tipo Cliente proporcionadas por Click Pay Redeban
      locale: 'es', // Lenguaje del usuario (es, en, pt). Ingles por defecto.
      env_mode: 'stg', // `prod`, `stg` para cambiar ambiente, por defecto es `stg`
      onOpen: function() {
          console.log('modal open');
      },
      onClose: function() {
          console.log('modal closed');
      },
      onResponse: function(response) { // The callback to invoke when the Checkout process is completed
          
          /*
            In Case of an error, this will be the response.
            response = {
              "error": {
                "type": "Server Error",
                "help": "Try Again Later",
                "description": "Sorry, there was a problem loading Checkout."
              }
            }

            When the User completes all the Flow in the Checkout, this will be the response.
            response = {
               "transaction": {
                  "status": "success", // success, failure or pending
                  "payment_date": "2017-09-26T21:03:04",
                  "amount": 99.0,
                  "authorization_code": "148177",
                  "installments": 1,
                  "dev_reference": "referencia",
                  "message": "Operation Successful",
                  "carrier_code": "6",
                  "id": "CI-490", // transaction_id
                  "status_detail": 3 // para los detalles de los status_detail, revise: https://developers.clickpayredeban.com/api/#detalle-de-los-estados
               },
               "card": {
                  "bin": "453254",
                  "status": "valid",
                  "token": "",
                  "expiry_year": "2020",
                  "expiry_month": "9",
                  "transaction_reference": "CI-490",
                  "type": "vi",
                  "number": "8311"
              }
           }

          */
          console.log('modal response');
          document.getElementById('response').innerHTML = JSON.stringify(response);            
      }
  });

  var btnOpenCheckout = document.querySelector('.js-paymentez-checkout');
  btnOpenCheckout.addEventListener('click', function(){
    // Open Checkout with further options:
    paymentCheckout.open({
      user_id: '1234',
      user_email: 'test@paymentez.com', //optional        
      user_phone: '7777777777', //optional
      order_description: '1 Green Salad',
      order_amount: 1500,
      order_vat: 0,
      order_reference: '#234323411',
      //order_installments_type: 2, // campo opcional: Para Colombia y Brasil, para mostrar las cuotas, deberá ser 0, para Ecuador, los valores válidos son: https://developers.clickpayredeban.com/api/#metodos-de-pago-tarjetas-cobro-con-token-tipos-de-diferidos
      //order_taxable_amount: 0, // campo opcional: Solo válido para Ecuador. El monto gravable, si es cero, es calculado en el total. Formato: Decimal con dos dígitos de fracción.
      //order_tax_percentage: 10 // campo opcional: Solo válido para Ecuador. El porcentaje de impuestos aplicados en esta orden.
  });
  
  // Close Checkout on page navigation:
  window.addEventListener('popstate', function() {
    paymentCheckout.close();
  });
</script>

```

## Opciones de configuración

Cambie la apariencia y el comportamiento de Checkout con las siguientes opciones de configuración.

### PaymentezCheckout.modal
|Parámetro       |Requerido | Descripción                                                                                            |
|-----------------|----------|----------------------------------------------------------------------------------------------------------|
| client_app_code | si      | Credenciales tipo cliente proporcionadas por ClickPay Redeban                                                                 |
| client_app_key  | si      |  Credenciales tipo cliente proporcionadas por ClickPay Redeban                                                                 |
| env_mode        | si     | `prod`, `stg` para cambiar de ambiente, por defecto `stg`                                    |
| locale          | no      | Lenguaje preferido por el usuario (`es`, `en`, `pt`). Inglés por defecto.
| onOpen          | no       | `function()` El _callback_ a invocar cuando el Checkout es abierto.
| onClose         | no       | `function()` El _callback_ a invocar cuando el Checkout es cerrado.
| onResponse      | si     | function([responseObject](#responseObject)) El _callback_ a invocar cuando el proceso del Checkout es completado

#### responseObject

Cuando un usuario termine con todo el flujo del Checkout, esta será la respuesta.


```javascript
{
   "transaction": {
      "status": "success", // success, failure or pending
      "payment_date": "2017-09-26T21:03:04",
      "amount": 99.0,
      "authorization_code": "148177",
      "installments": 1,
      "dev_reference": "referencia",
      "message": "Operation Successful",
      "carrier_code": "6",
      "id": "CI-490", // transaction_id
      "status_detail": 3 // para el detalle de los estados revise: https://developers.clickpayredeban.com/api/en/#status-details
   },
   "card": {
      "bin": "453254",
      "status": "valid",
      "token": "",
      "expiry_year": "2020",
      "expiry_month": "9",
      "transaction_reference": "CI-490",
      "type": "vi",
      "number": "8311"
   }
}
```

In Case of an error, this will be the response.
```javascript
{
  "error": {
    "type": "Server Error",
    "help": "Try Again Later",
    "description": "Sorry, there was a problem loading Checkout."
  }
}
```


### PaymentezCheckout.open
|Parámetro         |Requerido |Descripción                                                                                         |
|-------------------|----------|-----------------------------------------------------------------------------------------------------|
| user_id           |si      | Identificador de usuario. Este identificador usted lo usa dentro de su aplicación.                        |
| user_email        | no       | Si usted de antemano conoce el email del usuario, lo puede proporcionar para prellenarlo.
| user_phone        | no       |Si usted de antemano conoce el teléfono del usuario, lo puede proporcionar para prellenarlo.
| order_description |si      | Una descripción del producto o servicio que será comprado.
| order_amount      | si      | La cantidad a pagar, que se le muestra al usuario. Formato: Decimal con dos dígitos de fracción.|
| order_vat         | si      | Impuesto, incluido en el costo del producto. Formato: Decimal con dos dígitos de fracción.               
| order_reference   | si      |Referencia de la orden en el comercio. Usted podrá identificar su compra utilizando esta referencia.
| order_installments_type   | no      | Para Colombia y Brasil para mostrar las opciones de cuotas, deberá ser 0, para Ecuador los valores válidos son: [Tipos de cuotas](https://developers.clickpayredeban.com/api/#metodos-de-pago-tarjetas-cobro-con-token-tipo-de-diferidos) 
| order_taxable_amount   | no      | Solo válido para Ecuador. El monto gravable, si es cero, es calculado en el total. Formato: Decimal con dos dígitos de fracción.
| order_tax_percentage   | no      | Solo válido para Ecuador. El porcentaje de impuestos aplicados en esta orden.


##Requerimientos HTTPS

Todos los envíos de información de pago mediante Checkout se realizan a través de una conexión HTTPS segura. Sin embargo, para protegerse de ciertas formas de ataques de _man-in-the-middle_, también debe servir la página que contiene el formulario de pago a través de HTTPS. En resumen, la dirección de la página que contiene Checkout debe comenzar con `https: //` en lugar de solo `http: //`.

## Navegadores soportados

Checkout se esfuerza por admitir todas las versiones recientes de los principales navegadores. Por razones de seguridad y para proporcionar la mejor experiencia a la mayoría de los clientes, no admitimos navegadores que ya no reciben actualizaciones de seguridad y representan una pequeña minoría de tráfico.

Si tiene un problema con Checkout en un navegador específico, contáctenos para que podamos mejorar su soporte.

## Evitar que se bloquee el Checkout

Puede evitar que se bloquee la ventana emergente de Checkout llamando a `paymentezCheckout.open` cuando el usuario hace click en un elemento de la página. No llame a `paymentezCheckout.open` en un _callback_. Este diseño le indica al navegador que el usuario está solicitando explícitamente la ventana emergente. De lo contrario, los dispositivos móviles y algunas versiones de Internet Explorer bloquearán la ventana emergente y evitarán que los usuarios salgan.

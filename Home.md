# Probar Pasarelas de Pago para Empresas de Wisphub

### Paypal

Debido al cambio de grupos de servidores, debe probarse lo siguiente en al menos 2 Lotes (Principal y Lote B):

- Facturas de Empresa 
- Facturas de Router Hotspot

#### ¿Cómo probar Paypal?

1. Correr 2 ngrok para tener un tunel donde recibir el post de Paypal en el Lote Principal y el Lote B.

```
./ngrok http 8000
./ngrok http 8001
```

2. Debes modificar las siguientes variables en tu settings_server.py

```
EMAIL_WISPHUB = "sb-snxvj651519@business.example.com"
PAYPAL_ENDPOINT = "https://www.sandbox.paypal.com/cgi-bin/webscr"
LOCAL_DOMAIN = "https://c0c87bc7a02f.ngrok.io"  # Dependiendo de tu entorno
```

#### Datos de Prueba

Cuenta de Comprador: sb-b9gtd651774@personal.example.com 
Contraseña: 6yORr^n)

Cuenta Vendedor: sb-snxvj651519@business.example.com
pass: ixBe%1
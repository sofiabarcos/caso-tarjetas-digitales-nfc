# Tarjetas de contacto digitales con NFC y QR

Tarjetas de presentación para un equipo de agentes inmobiliarios: al acercar el celular a la tarjeta (NFC) o escanear su código QR, se abre una página con la foto, el cargo y los botones de contacto del agente.

> El código es privado porque se hizo para un cliente. Puedo mostrarlo y explicarlo en una entrevista.

## El problema

El equipo usaba tarjetas de papel: se gastaban, había que reimprimirlas cada vez que cambiaba un dato y no llevaban directo a WhatsApp ni a redes.

## La solución

**Una sola página web para todo el equipo**, publicada gratis en GitHub Pages.

1. Cada agente tiene un identificador propio (por ejemplo `?a=nombre-apellido`) en el link.
2. Al abrir el link, la página lee ese identificador, busca los datos del agente y arma su tarjeta: foto, nombre, cargo y botones de WhatsApp, llamada, email, Instagram y web.
3. Ese link se graba en una tarjeta NFC y también se convierte en código QR, para celulares sin NFC.
4. Los datos se manejan desde una planilla: el link de cada agente se calcula solo con una fórmula.

## Ventajas del diseño

- **Agente nuevo:** se agrega una fila y su foto. No hay que crear otra página.
- **Cambio de número:** se corrige la planilla y la tarjeta se actualiza sola, sin reimprimir nada.
- **Campos opcionales:** si un agente no tiene Instagram o web, ese botón no aparece.

## Tecnologías

HTML · CSS · JavaScript · GitHub Pages · NFC · Códigos QR · Hojas de cálculo

## Qué aprendí

Leer parámetros de una URL, armar una página que se adapta a los datos de cada persona, publicar un sitio con GitHub Pages y diseñar algo fácil de mantener para gente que no programa.

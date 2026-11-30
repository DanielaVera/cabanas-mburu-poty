# Preguntas para el cliente — Cabañas Muburucuya Poty

Guía para definir la primera versión de la aplicación de **Cabañas Muburucuya Poty** antes de programar. No hace falta cerrar todas las respuestas: si algo queda en “como sea más fácil”, se usa el criterio por defecto anotado en [alcance-y-decisiones.md](alcance-y-decisiones.md).

Marcá la casilla cuando la respuesta esté cerrada y escribila en la línea **Respuesta** de esa pregunta.

---

## 1. Cabañas

Cómo son las unidades y cómo se cobra.

- [ ] ¿Cuántas cabañas hay y cómo se llaman? (número, o nombres como El Arrayán, Los Pinos)
  - Respuesta: son 6 cabañas, y se llaman Aguará, Yacaré, Sapucay, Pasionaria, Iberá y Paí Chamame
- [ ] ¿Capacidad habitual y máxima de cada una? ¿Se agregan camas extra o los niños chicos no cuentan?
  - Respuesta:Aguará: 4 personas no se agrega cama extra, Yacaré: 5 personas no se agrega cama extra, Sapucay: 4 personas no se agrega cama extra, Pasionaria: 5 personas y se puede agregar 1 cama adicional, Iberá: 5 personas y se puede agregar 1 cama adicional, Paí Chamamé: 5 personas y se puede agreagr 1 cama adicional.
- [ ] ¿El precio por noche es fijo por cabaña o cambia según cuántas personas se alojan?
  - Respuesta: cambia
- [ ] ¿Hay tarifa de temporada alta, baja o fines de semana largos, o el precio se escribe a mano en cada reserva?
  - Respuesta: es variable y se cambia a mano, hay precios por temporada 
- [ ] ¿Alcanzan estos estados: Disponible, Ocupada, Por limpiar, En mantenimiento? ¿Falta alguno?
  - Respuesta: esta bien esos estados.
- [ ] ¿Qué conviene anotar en cada cabaña para no olvidarlo al vender? (tinaja, mascotas, tipo de camas, quincho)
  - Respuesta: se aceptan mascotas canina bajo condiciones, las comodidades de cada cabaña te paso despues.

---

## 2. Reservas y pagos

Desde que alguien consulta hasta que se va.

- [ ] ¿A qué hora es el check-in y el check-out?
  - Respuesta: checkin 13:00 hs y checkout 10:00 hs
- [ ] ¿Se permite salir más tarde cobrando extra?
  - Respuesta: si
- [ ] ¿La seña es un porcentaje fijo, el valor de una noche, u otra regla?
  - Respuesta: es un porcentaje fijo
- [ ] ¿Cuánto tiempo se sostiene una reserva de palabra antes de que llegue la seña? ¿Hace falta un estado “esperando seña” que bloquee las fechas un rato?
  - Respuesta: hace falta el estado ¨esperando seña¨, se sostiene una reserva un maximo de 7 dias, pero es variable de acuerdo a la temporada
- [ ] ¿Con qué pagan? (transferencia, efectivo, tarjeta, Mercado Pago, dólares, otro)
  - Respuesta: todas las opciones
- [ ] ¿Hay que guardar el medio de pago o una foto del comprobante, o alcanza con anotar cuánto entró y cuánto falta?
  - Respuesta: guardar comporbante de pago por un año
- [ ] ¿Se suman extras a la estadía? (leña, tinaja, quincho, desayuno, limpieza, mascota)
  - Respuesta: no se sumas costo extra al huesped, pero si costo variable adicional a visitas bajp condiciones
- [ ] ¿Por dónde llegan los clientes además de Booking? (WhatsApp, teléfono, recomendados, Airbnb, otra plataforma)
  - Respuesta: llegan por todas esas opciones, mas instagram

---

## 3. Formulario del huésped (enlace y QR)

Qué completa la persona en el celular. Booking (y casi cualquier plataforma) no trae documento de los acompañantes ni patente: este formulario cubre ese hueco, venga la reserva de donde venga.

**Titular**

- [ ] Nombre y apellido
  - Respuesta: si
- [ ] Documento (DNI, RUT o pasaporte)
  - Respuesta: si
- [ ] Teléfono o WhatsApp
  - Respuesta: si
- [ ] Correo: ¿obligatorio, opcional o no se pide?
  - Respuesta: opcional
- [ ] Ciudad, provincia o país de origen
  - Respuesta: si
- [ ] ¿Edad o fecha de nacimiento?
  - Respuesta: si agregar motivo de visita, opciones: visita a familiares, por trabajo, por turismo

**Acompañantes**

- [ ] ¿De cada uno se pide nombre, apellido y documento, o también edad?
  - Respuesta: nombre apellido, documento y edad

**Vehículo, emergencia y normas**

- [ ] ¿Patente, y además marca, modelo o color?
  - Respuesta: todas esas opciones, no siempre vienen en cehiculos propios
- [ ] ¿Contacto de emergencia (nombre y teléfono)?
  - Respuesta: no
- [ ] ¿Mascotas?
  - Respuesta: marcar si o no
- [ ] ¿Al final, una casilla de “acepto el reglamento” (silencio, cuidado de las instalaciones, horarios)?
  - Respuesta: si, vamos agregar un reglamento.

---

## 4. Calendario y uso de todos los días

- [ ] ¿Desde dónde se va a mirar más: celular en el predio, tablet o computador?
  - Respuesta: de todos
- [ ] En la barra de cada reserva, ¿qué texto tiene que leerse? (ejemplo: nombre, cantidad de personas y si debe plata)
  - Respuesta: nomnbre y apellido, cantidad de personas, canal origen de reserva, monto y si debe plata
- [ ] ¿Arriba del calendario, un resumen del día?
  - Respuesta:
- [ ] Quién entra hoy
  - Respuesta: si
- [ ] Quién sale hoy
  - Respuesta: si
- [ ] Qué cabañas faltan limpiar
  - Respuesta: si

---

## 5. PDF, historial y estadísticas

### PDF (primera versión)

Qué conviene poder imprimir o mandar por WhatsApp:

- [ ] Comprobante de reserva cuando se paga la seña: nombre, cabaña, fechas, lo abonado, lo que falta al llegar, horarios y normas cortas.
  - Respuesta:
- [ ] Ficha de check-in: titular, acompañantes y patente.
  - Respuesta:
- [ ] Cartel con el QR (“escaneá para registrar el ingreso”), para recepción o para cada cabaña.
  - Respuesta:
- [ ] Listado de las reservas del mes, para guardarlo.
  - Respuesta:

### Historial (primera versión)

- [ ] Si alguien vuelve, ¿buscarlo por nombre o documento y ver cabaña, lo que pagó y una nota interna? (ejemplos: cliente frecuente, dejó todo bien, pidió cuna)
  - Respuesta:

### Estadísticas (etapa 2, no se construye ahora)

Conviene saber desde ya qué números importan, para guardar esos datos desde la primera reserva:

- [ ] Cuánto entró por mes y por temporada, y cuánto dejó cada cabaña.
  - Respuesta:
- [ ] Qué cabaña se alquila más y cuántos días del mes estuvo ocupada o vacía.
  - Respuesta:
- [ ] De qué ciudades vienen y por qué canal reservan (WhatsApp, Booking, recomendados, otro).
  - Respuesta:

---

## 6. Plataformas (Booking y las demás)

Hoy las cabañas están en Booking. Falta saber si hay otra.

- [ ] ¿En qué plataformas están publicadas? (Booking, Airbnb, Despegar, Facebook, Instagram, Google, otra)
  - Respuesta:
- [ ] Si alguien reserva por WhatsApp, ¿hoy hay que entrar a Booking a mano para cerrar esos días?
  - Respuesta:
- [ ] Cuando reservan por Booking, ¿el turista le paga al llegar (efectivo o transferencia) o Booking cobra y después transfiere, descontando la comisión?
  - Respuesta:
- [ ] ¿El precio en Booking está en dólares o en moneda local?
  - Respuesta:
- [ ] ¿Quién más va a entrar al sistema, además del dueño? (limpieza, recepción, nadie más)
  - Respuesta:

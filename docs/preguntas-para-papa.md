# Preguntas para el cliente — Cabañas Muburucuya Poty

Guía para definir la primera versión de la aplicación de **Cabañas Muburucuya Poty** antes de programar. No hace falta cerrar todas las respuestas: si algo queda en “como sea más fácil”, se usa el criterio por defecto anotado en [alcance-y-decisiones.md](alcance-y-decisiones.md).

Marcá lo que aplique y escribí la respuesta debajo de cada bloque.

---

## 1. Cabañas

Cómo son las unidades y cómo se cobra.

- [ ] ¿Cuántas cabañas hay y cómo se llaman? (número, o nombres como El Arrayán, Los Pinos)
- [ ] ¿Capacidad habitual y máxima de cada una? ¿Se agregan camas extra o los niños chicos no cuentan?
- [ ] ¿El precio por noche es fijo por cabaña o cambia según cuántas personas se alojan?
- [ ] ¿Hay tarifa de temporada alta, baja o fines de semana largos, o el precio se escribe a mano en cada reserva?
- [ ] ¿Alcanzan estos estados: Disponible, Ocupada, Por limpiar, En mantenimiento? ¿Falta alguno?
- [ ] ¿Qué conviene anotar en cada cabaña para no olvidarlo al vender? (tinaja, mascotas, tipo de camas, quincho)

**Notas**

```
Cantidad y nombres:

Capacidad:

Precios:

Estados:

Notas internas por cabaña:
```

---

## 2. Reservas y pagos

Desde que alguien consulta hasta que se va.

- [ ] ¿A qué hora es el check-in y el check-out?
- [ ] ¿Se permite salir más tarde cobrando extra?
- [ ] ¿La seña es un porcentaje fijo, el valor de una noche, u otra regla?
- [ ] ¿Cuánto tiempo se sostiene una reserva de palabra antes de que llegue la seña? ¿Hace falta un estado “esperando seña” que bloquee las fechas un rato?
- [ ] ¿Con qué pagan? (transferencia, efectivo, tarjeta, Mercado Pago, dólares, otro)
- [ ] ¿Hay que guardar el medio de pago o una foto del comprobante, o alcanza con anotar cuánto entró y cuánto falta?
- [ ] ¿Se suman extras a la estadía? (leña, tinaja, quincho, desayuno, limpieza, mascota)
- [ ] ¿Por dónde llegan los clientes además de Booking? (WhatsApp, teléfono, recomendados, Airbnb, otra plataforma)

**Notas**

```
Horarios:

Seña:

Medios de pago y comprobantes:

Extras:

Canales:
```

---

## 3. Formulario del huésped (enlace y QR)

Qué completa la persona en el celular. Booking (y casi cualquier plataforma) no trae documento de los acompañantes ni patente: este formulario cubre ese hueco, venga la reserva de donde venga.

**Titular**

- [ ] Nombre y apellido
- [ ] Documento (DNI, RUT o pasaporte)
- [ ] Teléfono o WhatsApp
- [ ] Correo: ¿obligatorio, opcional o no se pide?
- [ ] Ciudad, provincia o país de origen
- [ ] ¿Edad o fecha de nacimiento?

**Acompañantes**

- [ ] ¿De cada uno se pide nombre, apellido y documento, o también edad?

**Vehículo, emergencia y normas**

- [ ] ¿Patente, y además marca, modelo o color?
- [ ] ¿Contacto de emergencia (nombre y teléfono)?
- [ ] ¿Mascotas?
- [ ] ¿Al final, una casilla de “acepto el reglamento” (silencio, cuidado de las instalaciones, horarios)?

**Notas**

```
Titular:

Acompañantes:

Vehículo y emergencia:

Reglamento (sí / no, y qué debe decir):
```

---

## 4. Calendario y uso de todos los días

- [ ] ¿Desde dónde se va a mirar más: celular en el predio, tablet o computador?
- [ ] En la barra de cada reserva, ¿qué texto tiene que leerse? (ejemplo: nombre, cantidad de personas y si debe plata)
- [ ] ¿Arriba del calendario, un resumen del día?
  - Quién entra hoy
  - Quién sale hoy
  - Qué cabañas faltan limpiar

**Notas**

```
Dispositivo:

Texto en el calendario:

Resumen del día (sí / no, y qué más):
```

---

## 5. PDF, historial y estadísticas

### PDF (primera versión)

Qué conviene poder imprimir o mandar por WhatsApp:

- [ ] Comprobante de reserva cuando se paga la seña: nombre, cabaña, fechas, lo abonado, lo que falta al llegar, horarios y normas cortas.
- [ ] Ficha de check-in: titular, acompañantes y patente.
- [ ] Cartel con el QR (“escaneá para registrar el ingreso”), para recepción o para cada cabaña.
- [ ] Listado de las reservas del mes, para guardarlo.

**Notas**

```
Qué PDF hace falta sí o sí el primer día:

Qué puede esperar:
```

### Historial (primera versión)

- [ ] Si alguien vuelve, ¿buscarlo por nombre o documento y ver cabaña, lo que pagó y una nota interna? (ejemplos: cliente frecuente, dejó todo bien, pidió cuna)

**Notas**

```
Qué notas internas servirían:
```

### Estadísticas (etapa 2, no se construye ahora)

Conviene saber desde ya qué números importan, para guardar esos datos desde la primera reserva:

- [ ] Cuánto entró por mes y por temporada, y cuánto dejó cada cabaña.
- [ ] Qué cabaña se alquila más y cuántos días del mes estuvo ocupada o vacía.
- [ ] De qué ciudades vienen y por qué canal reservan (WhatsApp, Booking, recomendados, otro).

**Notas**

```
Qué número mirarías primero:
```

---

## 6. Plataformas (Booking y las demás)

Hoy las cabañas están en Booking. Falta saber si hay otra.

- [ ] ¿En qué plataformas están publicadas? (Booking, Airbnb, Despegar, Facebook, Instagram, Google, otra)
- [ ] Si alguien reserva por WhatsApp, ¿hoy hay que entrar a Booking a mano para cerrar esos días?
- [ ] Cuando reservan por Booking, ¿el turista le paga al llegar (efectivo o transferencia) o Booking cobra y después transfiere, descontando la comisión?
- [ ] ¿El precio en Booking está en dólares o en moneda local?
- [ ] ¿Quién más va a entrar al sistema, además del dueño? (limpieza, recepción, nadie más)

**Notas**

```
Plataformas:

Cómo se evitan hoy las reservas superpuestas:

Cómo se cobra lo de Booking:

Moneda:

Quién usa el sistema:
```

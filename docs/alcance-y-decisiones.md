# Alcance y decisiones — Cabañas Muburucuya Poty

Aplicación web para gestionar las reservas de **Cabañas Muburucuya Poty**: calendario, cabañas, pagos básicos y registro de huéspedes. La idea es salir con una primera versión usable y sumar funciones después, sin rehacer la base.

El desarrollo no empieza hasta consensuar el relevamiento de [preguntas-para-papa.md](preguntas-para-papa.md).

## Para qué sirve

Administrar la disponibilidad, las reservas y el registro de quién se aloja en Cabañas Muburucuya Poty, desde el celular o el computador, sin depender de una planilla suelta ni de la memoria.

Hay dos personas usando el sistema:

- **Administrador** (el dueño y quien lo ayude): crea reservas, mira el calendario, controla señas y saldos, y ve el estado de cada cabaña.
- **Huésped**: abre un enlace o escanea un código QR y completa sus datos y los de quienes lo acompañan.

## Registro de huéspedes

Tres vías, todas atadas a la misma reserva. Se usan en momentos distintos.

### 1. Enlace único y código QR (vía principal)

Al crear una reserva, el sistema genera un enlace propio (por ejemplo `…/checkin/RES-8492`) y su QR, a nombre de Cabañas Muburucuya Poty.

- **Antes de llegar:** se manda el enlace por WhatsApp para que el titular cargue sus datos y los de los acompañantes.
- **Al llegar:** el QR impreso en recepción o en la cabaña abre el mismo formulario en el celular del huésped (documento, teléfono, patente, aceptación del reglamento, etc.).

El huésped escanea con la cámara del teléfono. No hace falta una librería de lectura de QR para este flujo: la cámara nativa abre el enlace.

### 2. Carga manual del administrador

Formulario en el panel para cuando llaman por teléfono, la persona prefiere no usar el QR, o hay que anotar la reserva en el momento.

### 3. Huésped que vuelve (más adelante)

Si la persona ya se alojó, al escribir documento o teléfono se pueden completar los datos guardados. No entra en la primera versión.

## Qué incluye la primera versión

### Calendario

Grilla del mes: filas = cabañas, columnas = días. De un vistazo se ve si está libre, reservada, ocupada o en limpieza.

### Cabañas

Nombre o número, capacidad máxima, precio base por noche y estado actual:

- Disponible
- Ocupada
- Por limpiar
- En mantenimiento

### Reservas y pagos básicos

Check-in, check-out, cabaña asignada, monto total, seña o abono y saldo pendiente.

Cada reserva lleva un **canal de origen** (`Directo / WhatsApp`, `Booking`, `Airbnb`, `Teléfono`, `Otro`) y, si aplica, el código de confirmación de la plataforma. En el calendario el canal se distingue con una etiqueta (por ejemplo `B.` para Booking y `WA` para WhatsApp).

### Ficha de huéspedes

Titular y acompañantes, patente, contacto de emergencia, y acciones para ver el QR o copiar el enlace y mandarlo por WhatsApp.

### PDF de la primera etapa

Documentos para imprimir o enviar, no un módulo de estadísticas:

- Comprobante o voucher de reserva (fechas, cabaña, seña, saldo, horarios) para WhatsApp.
- Ficha de check-in con titular, acompañantes y patente.
- Hoja imprimible con el QR de registro.
- Listado en PDF de las reservas del mes, como respaldo.

También entra un buscador de huéspedes anteriores (nombre o documento) con notas internas, por ejemplo si fue un buen cliente o pidió cuna.

## Etapa 2

- **Estadísticas:** ingresos por mes y por temporada, rendimiento de cada cabaña, ocupación (días ocupados frente a días libres), origen de los huéspedes y canales que más reservan.
- **Sincronización iCal** con Booking, Airbnb y otras plataformas que usen el mismo formato.
- Otras funciones que aparezcan con el uso: caja (ingresos y gastos), checklist de limpieza e inventario, guía del huésped en el mismo QR (Wi-Fi, mapa, normas, horarios), página pública de las cabañas.

Los datos de la etapa 1 (canal, montos, fechas, origen del huésped) tienen que quedar guardados en MongoDB de forma que esas estadísticas se puedan armar después sin recargar el historial a mano.

## Stack previsto

Cuando se construya la aplicación:

- **Next.js** con **React**, **TypeScript**, **Tailwind CSS** y **shadcn/ui**.
- **MongoDB** con **Mongoose** para guardar cabañas, huéspedes y reservas.
- Pensada para celular y computador. El dispositivo de uso diario se confirma en el relevamiento.

### Datos

La pantalla no habla con la base. El navegador llama a Next.js (Server Action o Route Handler) y el servidor abre MongoDB con la variable `MONGODB_URI` (una URL `mongodb+srv://…`). Esa conexión se reutiliza entre visitas. El celular no ve la URL.

Tres colecciones:

- **cabanas:** nombre, capacidad, precio por noche, estado (disponible, ocupada, por limpiar, en mantenimiento) y notas.
- **huespedes:** nombre, documento, teléfono, ciudad, patente y notas internas. Sirve para buscar a alguien que vuelve.
- **reservas:** cabaña (`ObjectId` hacia `cabanas`), fechas de entrada y salida, canal, código de la plataforma si existe, total, seña y saldo. El titular y los acompañantes van embebidos en la reserva, con los datos de esa estadía. El enlace del QR usa un `tokenCheckin` único de esa reserva.

Al completar el formulario del QR se actualiza el array de huéspedes de la reserva y, si el documento ya existe, también la ficha en `huespedes`.

```bash
npm install mongoose
```

```ts
const ReservaSchema = new mongoose.Schema({
  cabanaId: { type: mongoose.Schema.Types.ObjectId, ref: "Cabana", required: true },
  checkIn: { type: Date, required: true },
  checkOut: { type: Date, required: true },
  canal: {
    type: String,
    enum: ["whatsapp", "booking", "airbnb", "telefono", "otro"],
    required: true,
  },
  total: Number,
  sena: Number,
  saldo: Number,
  tokenCheckin: { type: String, required: true, unique: true },
  huespedes: [
    {
      nombre: String,
      documento: String,
      telefono: String,
      esTitular: Boolean,
    },
  ],
});
```

### Librerías de QR

| Uso | Librería | Notas |
| --- | --- | --- |
| Mostrar el QR en pantalla | `qrcode.react` | Componentes `QRCodeSVG` y `QRCodeCanvas`. TypeScript nativo. Permite logo al centro. Es la opción principal. |
| PNG o data URL (descarga o servidor) | `qrcode` | Útil en un Route Handler o para bajar la imagen. Tipos: `@types/qrcode`. |
| Alternativa solo Next | `next-qrcode` | Wrapper con `useQRCode`. Menos prioridad: `qrcode.react` está mejor mantenida. |
| Leer un QR con la cámara del panel | `@yudiel/react-qr-scanner` o `html5-qrcode` | Solo si más adelante el administrador necesita escanear algo desde el sistema. El check-in del huésped no lo requiere. |

Instalación prevista de las dos primeras:

```bash
npm install qrcode.react qrcode
npm install -D @types/qrcode
```

Ejemplo de QR en la interfaz (enlace de check-in):

```tsx
import { QRCodeSVG } from "qrcode.react";

export function CheckinQR({ tokenCheckin }: { tokenCheckin: string }) {
  const url = `https://ejemplo.com/checkin/${tokenCheckin}`;

  return (
    <QRCodeSVG value={url} size={200} level="M" includeMargin />
  );
}
```

Ejemplo para generar una imagen:

```ts
import QRCode from "qrcode";

export async function generarImagenQR(url: string) {
  return QRCode.toDataURL(url, { width: 300, margin: 2 });
}
```

No se usan servicios externos de QR: se genera en la propia aplicación, sin límite de uso.

## Reservas que entran por Booking

El cliente publica **todas** las cabañas en Booking. Todavía no está confirmado si usa otra plataforma (Airbnb, Despegar, Vrbo u otra). Esas tres preguntas van en el relevamiento. El diseño no depende de una sola marca: el canal es un dato de la reserva y, más adelante, iCal cubre Booking, Airbnb y Vrbo con el mismo mecanismo.

Hay tres niveles. Se implementan en orden. El tercero no se persigue.

### Nivel 1 — Carga manual con canal Booking (etapa 1)

1. Llega el aviso de Booking (nombre, cabaña, fechas).
2. En la aplicación se crea la reserva con canal **Booking**, las fechas y el titular. El número de reserva de Booking es opcional.
3. Booking no trae documento de los acompañantes ni patente. El sistema igual genera el enlace y el QR. Se lo manda por el chat de Booking o por WhatsApp, o el huésped lo escanea al llegar.

Campo opcional de comisión: cuánto pagó el huésped y cuánto queda después de la comisión de la plataforma (en Booking suele rondar el 15 %). Sirve para no mezclar el precio publicado con lo que efectivamente entra.

### Nivel 2 — Calendario iCal (etapa 2)

Booking, Airbnb y Vrbo exportan e importan calendarios `.ics` (iCal), sin costo de API.

1. Cada cabaña en la extranet de Booking tiene una URL de calendario.
2. Esa URL se guarda en la ficha de la cabaña.
3. La aplicación lee ese calendario (cada cierto tiempo o con un botón de sincronizar).

Qué resuelve:

- Una reserva nueva en Booking bloquea esas fechas en el calendario local, marcada como reserva de la plataforma.
- La aplicación puede exponer su propio `.ics` para que una reserva cargada por WhatsApp o teléfono se cierre también en Booking y no haya sobreventa.

Qué no resuelve: iCal trae fechas y una referencia, no el detalle de pagos ni la ficha completa de pasajeros. El QR de check-in sigue haciendo falta.

### Nivel 3 — API oficial o channel manager (descartado por ahora)

La API completa de Booking (precios, tarjetas, datos en tiempo real) no se habilita a alojamientos particulares: exige proveedor certificado o un channel manager pago. No entra en el alcance.

## Flujo de la primera versión

1. Crear la reserva (a mano, aunque haya venido de Booking).
2. Generar enlace y QR.
3. Enviárselo al huésped.
4. El huésped completa el formulario.
5. La reserva queda lista para el check-in, con seña, saldo y ficha visibles en el calendario.

## Qué queda abierto hasta el relevamiento

Todo lo que está en [preguntas-para-papa.md](preguntas-para-papa.md): nombres y precios de las cabañas, regla de la seña, campos exactos del formulario, horarios, medios de pago, qué PDF hace falta primero y desde qué dispositivo se usa el sistema. Si alguna respuesta queda en “como sea más fácil”, el criterio por defecto es:

- Titular: nombre, documento, teléfono y ciudad de origen. Correo opcional.
- Acompañantes: nombre, apellido y documento.
- Precio de la estadía cargado en la reserva (aunque cada cabaña tenga un precio base).
- Estados de cabaña: los cuatro de arriba, sin agregar otros hasta que hagan falta.
- Canal obligatorio en cada reserva, para no perder el origen cuando lleguen las estadísticas.

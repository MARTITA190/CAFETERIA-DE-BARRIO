# Cafetería del Barrio

Web para una cafetería de barrio: muestra la carta con precios, el horario y la capacidad del local, y permite reservar mesa online. La especialidad de la casa son las tortitas dulces y saladas.

## Funcionalidades

- **Información fija del local:** horario de 07:00 a 17:00, de martes a sábado (cerrado domingos y lunes), 20 mesas y especialidad destacada.
- **Carta con precios:** desayunos, tortitas dulces, tortitas saladas (marcadas como *Especialidad*), almuerzos, bebidas y postres.
- **Reserva de mesa:**
  - Se elige día, hora y número de personas, y se indica nombre y teléfono.
  - Solo se pueden elegir de martes a sábado; las horas pasadas del día actual quedan desactivadas.
  - Cada hora muestra cuántas mesas quedan libres, con una barra de ocupación.
  - Las horas completas aparecen como «completo» y no se pueden elegir.
  - Al confirmar, se muestra un mensaje con el día, la hora y las personas.
- **Diseño en color:** cabecera coral con círculos amarillo y turquesa, tarjetas de colores, modo claro y oscuro automático, y adaptado a móvil.

## Cómo está construido

Es una web estática de un solo archivo, sin dependencias ni paso de compilación:

| Parte | Tecnología |
| --- | --- |
| Estructura | HTML5 (`index.html`) |
| Estilos | CSS dentro del propio archivo, con variables para los colores y modo oscuro con `prefers-color-scheme` |
| Lógica | JavaScript sin librerías, dentro del propio archivo |

### Configuración

Al inicio del bloque `<script>` hay un objeto `C` con los datos fijos del local, y un array `MENU` con la carta. Para cambiar el nombre, las mesas, el horario o los precios, solo hay que editar esos dos bloques:

- `mesas`: número de mesas (20).
- `porMesa`: personas por mesa (4).
- `maxPers`: máximo de personas por reserva (12).
- `abre` / `cierra`: horario, en minutos desde medianoche (07:00 y 17:00).
- `estancia`: duración de cada reserva, en minutos (60).
- `paso`: intervalo entre horas reservables, en minutos (30).
- `dias`: días abiertos (2 a 6, de martes a sábado).

Los precios y el nombre que incluye la web son de ejemplo y se pueden cambiar en `MENU` y `C.nombre`.

### Cómo funcionan las reservas

- Cada reserva ocupa `ceil(personas / porMesa)` mesas durante `estancia` minutos, es decir, dos tramos consecutivos de 30 minutos.
- La disponibilidad de una hora se calcula restando a las 20 mesas las ocupadas por las reservas de ese día que empiezan en esa hora o en la anterior.
- Antes de confirmar se valida el día, la hora, el nombre, el teléfono (mínimo 9 dígitos) y que sigan quedando mesas.

## Ejecutar en local

No necesita instalar nada: abre `index.html` en el navegador. Si prefieres un servidor local:

```bash
npx serve .
```

## Publicar en Vercel

Al ser una web estática no necesita configuración especial.

**Desde el panel de Vercel**

1. Entra en [vercel.com](https://vercel.com) e inicia sesión con tu cuenta de GitHub.
2. Pulsa **Add New → Project** e importa el repositorio `CAFETERIA-DE-BARRIO`.
3. Deja **Framework Preset** en *Other*, sin *Build Command* y sin *Output Directory*.
4. Pulsa **Deploy**. Cada `git push` a `main` publicará una versión nueva.

**Desde la terminal**

```bash
npm i -g vercel
vercel        # vista previa
vercel --prod # producción
```

## Limitación importante: las reservas no se guardan al publicar en Vercel

La web guarda las reservas en un almacén compartido que solo existe cuando se publica como artefacto de Claude. En Vercel, ese almacén no está disponible, así que:

- La página, la carta y el formulario funcionan con normalidad.
- Las reservas **solo se guardan en memoria mientras la página está abierta**: no se comparten entre visitantes y se pierden al recargar.

Para recibir reservas reales en Vercel hay que añadir un servicio de almacenamiento, por ejemplo una función serverless de Vercel junto con una base de datos (Vercel Postgres, Supabase, etc.). También es necesario que la cafetería pueda consultar las reservas recibidas, y proteger los datos de contacto (nombre y teléfono).

## Próximos pasos sugeridos

- Sustituir los precios y el nombre de ejemplo por los reales.
- Conectar las reservas a una base de datos.
- Añadir un panel para que la cafetería vea y cancele reservas.
- Añadir dirección, teléfono y mapa de la cafetería.

# Seguimiento · DITALCAR

Sitio público para que los clientes sigan su solicitud con N° de ticket y código de seguimiento, sin cuenta.

- Hoy: devoluciones (anulación de venta y vuelto). Más adelante: seguimiento de vehículos.
- La página no lee ninguna tabla: llama a la función `dito_seg_consultar` de Supabase, que entrega lo mínimo de un ticket si el código coincide y frena los intentos repetidos.
- El SQL de esa función está en el repositorio DitalApp-Gestion-Interna (`supabase/003_dito_seguimiento_clientes.sql`).
- Sin claves secretas ni datos de clientes en este repositorio.

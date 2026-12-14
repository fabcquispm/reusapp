# Project memory

## Product intent & audience

- ReUsApp V3: marketplace B2B peruano de reventa de excedentes/mermas por rubro (cuero/calzado, agro, etc.), conectando vendedores (talleres, fundos, agroexportadoras) y compradores.
- Audiencia: negocios locales en Perú; precios en soles (S/). Ejemplos por rubro con fotos en el inicio.
- Categoría "Agro y cosecha" con etiqueta "disponible hasta" es parte del catálogo base a preservar entre versiones.
- Se usa también como prototipo/demo funcional para presentaciones académicas.

## Brand personality & voice

- Tono práctico y confiable, enfocado en transparencia de costos y certeza de cobro/pago.
- Español (Perú); términos locales: jabas, sacos, fundo, taller, descarte, retazos.

## Visual design & UX direction

- Estética heredada de V2 — mantenerla al iterar; no cambiar la paleta de colores ni eliminar secciones existentes al integrar funciones nuevas (Tailwind + lucide-react icons, JSX, hooks).
- Fichas de producto sin acordeones: calidad, unidad, lote mínimo, disponibilidad, ubicación y flecha de flete siempre visibles (anti-fricción, sin contenido plegado).
- Evitar bloques vacíos: ocultar reseñas si no existen; en demo, pantallas nunca deben verse vacías (pedidos de ejemplo precargados).
- Selector de cantidad para compras parciales (desde lote mínimo hasta lote total).
- Botón flotante verde persistente de WhatsApp ("Ayuda y Publicación Asistida"); botones contextuales en ficha y pedidos con código de pedido prellenado.
- Pestañas interactivas "Vista Vendedor (Demo en vivo)" / "Vista Comprador (Demo en vivo)" en encabezado e inicio, con casos: retazos de cuero por kg (taller) y descarte de sandía por jabas (fundo).
- Seguimiento: timeline horizontal en escritorio / vertical en móvil con íconos y colores llamativos por estado; tarjeta de detalle bajo la barra (hora, estado, ubicación/nota, insignia de comprobante).
- Responsividad obligatoria en todo lo nuevo.

## Decisions, constraints & rationale

- Stack: Vite + React, Tailwind, lucide-react; alias `@/` para imports (ver `.bolt/prompt`).
- Comisión escalonada por volumen reemplaza comisión plana: 8% / 6% / 4% / 3% según monto.
- Compras parciales permitidas (lote mínimo → lote total); eliminada la compra obligatoria de lote completo.
- Verificación: insignias "Vendedor/Comprador Verificado"; publicación con checklist de calidad, fotos reales obligatorias, unidades por rubro (kg, sacos, planchas, metros, jabas) y opción de publicación recurrente.
- Desglose obligatorio en ficha/pago/pedido: Subtotal + Flete compartido estimado = Total final.
- Tarjeta "Certeza de cobro y comprobante": pago en custodia, fecha de depósito programada/realizada, comprobante descargable (boleta/factura/constancia).
- Cálculo previo "Recibirás S/ X" antes de confirmar (visible para ambos roles).
- **Modo Demo por defecto**: app entra como "Usuario Demo" autenticado automáticamente, sin bloqueos de login ni redirecciones; permite navegar, comprar y publicar sin contraseña. Etiqueta discreta "Modo Demo" en barra superior y menú móvil. Botones "Probar en Modo Demo (Sin registro)" en pantalla principal y login. "Crear cuenta o entrar" disponible para cuenta real; al salir del demo se muestra el login normalmente.
- **Cumplimiento SUNAT**: checkbox obligatorio del vendedor (responsabilidad de emitir boleta/factura ante SUNAT) en publicación/cobro; en checkout, recuadro "Aviso SUNAT" (ReUsApp como intermediaria) con selector opcional Boleta (DNI) / Factura (RUC) que viaja con el pedido; nota de responsabilidad tributaria en footer/términos.
- **Seguimiento de pedido**: vista con timeline de 4 estados — Pedido confirmado (pago recibido) → En preparación (empaquetado + boleta SUNAT) → En camino → Entregado. Menú "Mis Pedidos"/"Seguimiento"; tras checkout simulado se redirige automáticamente. Pedidos ejemplo precargados (#REU-1042, #REU-1039) con foto, vendedor, fecha estimada e insignia "Boleta SUNAT adjuntada por el vendedor". Botón "Simular avance de estado" para demo en vivo (avanza pasos sin recargar ni backend).
- WhatsApp es el canal principal de asistencia, publicación asistida y notificaciones (enlaces con mensaje prellenado).
- Número de WhatsApp de asistencia es placeholder de demo; pendiente el número real del cliente.

## Open questions & assumptions

- Número real de WhatsApp para asistencia/avisos aún no proporcionado.
- Rastreador, comprobantes y pagos son simulados en demo; sin backend real de pagos/logística confirmado.
- Porcentajes y umbrales exactos de la comisión escalonada son propuesta inicial (8/6/4/3%); validar con negocio.
- El flujo SUNAT es de demostración: no hay emisión real de comprobantes ni validación de DNI/RUC contra SUNAT.
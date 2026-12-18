# Reglas Estrictas del Proyecto

Estas reglas aplican de forma obligatoria a todo el proyecto.

## 1. Comunicación y Formato de Respuesta
- **Respuestas ultra-concisas**: cero introducciones, cero despedidas, cero explicaciones teóricas o relleno conversacional.
- Entregar únicamente código, diffs y comandos ejecutables (más enlaces a archivos creados/modificados cuando corresponda).

## 2. Lectura de Archivos y Límites de Contexto
- **Respetar `.antigravityignore`**: nunca leer, listar ni indexar carpetas o rutas incluidas en `.antigravityignore`.
- **Límite de tamaño por archivo**: nunca leer completos archivos de más de 500 líneas; localizar primero con búsqueda (`rg` / `grep`) y leer únicamente los rangos de líneas necesarios.

## 3. Estándares de Ingeniería y Seguridad
- **TypeScript estricto**: mantener `strict: true` (sin `any` implícitos ni explícitos injustificados, sin `@ts-ignore` ni aserciones inseguras).
- **Manejo defensivo de errores**: validar fronteras externas (inputs, params, APIs, parseos), manejar estados de error de forma explícita y nunca silenciar excepciones.
- **Sanitización de inputs**: sanitizar todo contenido dinámico o proveniente del usuario/documentos antes de procesarlo o renderizarlo en HTML/DOM usando `DOMPurify` (o equivalente validado) y validación de esquemas.

## 4. Diseño UI — Estética Editorial Cívica Contemporánea
- **Prohibiciones estrictas**: prohibido usar estética genérica de IA (sin gradientes morados/azules genéricos, sin sombras difusas estándar ni layouts de tarjetas repetitivas).
- **Tipografía con carácter**:
  - Títulos: `Newsreader` o `Instrument Serif`.
  - Lectura / cuerpo / UI: `Plus Jakarta Sans`.
- **Paleta cromática archivística e institucional**:
  - Papel archivístico cálido (fondo base): `#F8F6F1`.
  - Tinta profunda (texto principal): `#18181B`.
  - Acento institucional sobrio: `#1E3A5F` o `#8B2635`.
- **Movimiento**: micro-interacciones fluidas y sobrias con Framer Motion y/o CSS View Transitions, respetando `prefers-reduced-motion`.
- **Accesibilidad**: cumplimiento estricto de **WCAG AA** (contraste mínimo 4.5:1 en texto normal y 3:1 en texto grande/componentes UI, navegación completa por teclado, foco visible, semántica HTML y atributos ARIA correctos).

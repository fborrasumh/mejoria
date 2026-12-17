# MejorIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25336331.svg)](https://doi.org/10.5281/zenodo.25336331)

Biotecnología y Mejora Vegetal: programa de mejora simulado y práctica adaptativa. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/mejoria/

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

App de la asignatura **3486 Biotecnología y Mejora Vegetal** (Máster Universitario en Ingeniería Agronómica, EPSO-UMH), construida a partir de su Guía Docente 2026-2027. Cubre los seis resultados de aprendizaje (RA) de la guía.

- **Simulador de un programa de mejora en seis etapas**:
  1. Encargo: elegir el cultivo (tomate, pimiento o melón; escenario ficticio).
  2. Población de mapeo y marcadores: F2, BC1 o RIL; SSR, KASP, HRM o GBS; densidad; coste y plazo estimados (RA2, RA3).
  3. Disección del carácter: perfil de LOD por marcador para el °Brix y para el gen de resistencia R; la persona señala QTL y marcadores flanqueantes y, al comprometerse, ve la verdad del escenario (RA1).
  4. Retrocruzamiento asistido por marcadores: selección de R por flancos o por fenotipo, selección de fondo, de recombinantes y de un QTL; predicción antes de ejecutar (RA4).
  5. Organización del equipo: asignación de tareas por competencia y capacidad, carga en la ventana de cada generación y cuello de botella del genotipado (RA5).
  6. Protección y registro de la variedad: Ley 3/2000 y Real Decreto 170/2011 (RA6).
- **Motor genético determinista**: 5 cromosomas de 120 cM, recombinación de Haldane, efectos aditivos, error y datos perdidos por tecnología. Con el mismo código de partida y las mismas decisiones se obtienen los mismos resultados.
- **Práctica adaptativa**:
  - 24 ítems (4 por RA) y 8 generadores de problemas con la solución calculada por el código y diagnóstico de los errores típicos.
  - Modelo de dominio Elo por RA, repaso espaciado e intercalado.
  - La app explica siempre por qué toca cada actividad.
- **Informe** en Word, entrega JSON para el profesorado y CSV.
- **Panel del profesorado**:
  - Validar ítems y añadir ítems propios.
  - Editar los parámetros del simulador.
  - Importar entregas, analizar los ítems (dificultad, discriminación, distractores) y revisar los comentarios de la IA.
  - Exportar el banco a Moodle XML, GIFT o CSV.
  - Generar una página para el alumnado con solo lo validado.
- **La asignatura**: la ficha y los RA, copiados literalmente de la guía; la propuesta medible de cada RA, la matriz de alineación y los hallazgos del análisis, con la página de la guía en que se basan.
- **Registro de eventos anónimo y voluntario** (JSON con diccionario de datos), preparado para investigar más adelante.

## Cómo se usa la IA

Con la propia clave de OpenAI, Google Gemini o Anthropic Claude, que se guarda solo en el navegador. No hace falta servidor. La IA solo hace de **tutor socrático**: comenta el razonamiento de la persona y responde preguntas. No recibe la solución del escenario y no pone notas. El código comprueba que cada fortaleza que señala cita literalmente el texto de la persona, y elimina las frases con notas o con posiciones que coincidan con la solución. Sin clave funciona todo salvo el tutor.

## Privacidad

Todo se guarda en IndexedDB, en este navegador. Hacia el proveedor solo sale, si se pide ayuda al tutor, la pregunta o el razonamiento y un resumen de las decisiones, con los datos personales enmascarados. Antes del primer envío de cada sesión se muestra una muestra de lo que sale. Las exportaciones nunca llevan la clave. El registro de investigación lleva un seudónimo y no incluye textos salvo que la persona lo marque. Para publicar con esos datos hacen falta la aprobación del comité de ética (OEP en la UMH), el consentimiento informado y cumplir el RGPD.

## Límites

- El modelo genético es docente: no tiene interferencia, epistasia, dominancia en los QTL ni interacción genotipo × ambiente.
- Los costes, plazos y capacidades son ficticios y orientativos.
- Los ítems, las respuestas de registro y los parámetros son una **propuesta de la app pendiente de validación** por el profesorado.
- El umbral de LOD es fijo (3) y no se corrige por permutaciones.
- La eficacia de la app para el aprendizaje **no se ha medido**.
- La IA puede equivocarse: sus comentarios son orientativos y los confirma el profesorado.
- El panel del profesorado no tiene contraseña.
- Pruebas hechas con IA simulada (no con clave real) en Chromium: accesibilidad axe-core WCAG 2.2 AA en 12 pantallas × 3 idiomas, uso sin red y CPU ×4 en perfil móvil.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche), Santiago García Martínez (Universidad Miguel Hernández de Elche) y Aranzazu Alonso Sanchis (Universidad Miguel Hernández de Elche).

Construida a partir de la Guía Docente 2026-2027 de la asignatura 3486 Biotecnología y Mejora Vegetal (Máster Universitario en Ingeniería Agronómica, Escuela Politécnica Superior de Orihuela).

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573) · Santiago García Martínez [0000-0002-8586-4064](https://orcid.org/0000-0002-8586-4064) · Aranzazu Alonso Sanchis [0000-0002-2292-9385](https://orcid.org/0000-0002-2292-9385)

## Cómo citar

Borrás Rocher, F. y García Martínez, S. y Alonso Sanchis, A. (2026). *MejorIA* (v1.0.0) [Software]. https://doi.org/10.5281/zenodo.25336331

## Adoptarla en otra asignatura o universidad

Edita `src/curriculum.js` (guía, RA, contenidos, evaluación, escenarios y parámetros) y `src/items.js` (banco de ítems), traduce los textos de `src/i18n.js` y ejecuta `python3 build.py`. Pruebas: `node tests/logica.test.js` y `python3 tests/smoke_test.py`.

## Base científica

Práctica de recuperación (Roediger y Karpicke, 2006, doi:10.1111/j.1467-9280.2006.01693.x); repaso espaciado (Cepeda et al., 2006, doi:10.1037/0033-2909.132.3.354); técnicas de estudio (Dunlosky et al., 2013, doi:10.1177/1529100612453266); modelo Elo (Pelánek, 2016, doi:10.1016/j.compedu.2016.03.017).

## Licencia

MIT. Véase [LICENSE](LICENSE).

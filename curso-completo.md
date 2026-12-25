# 365 demostraciones · Tomo 2: de las categorías a la programación probabilística

> Otras 365 demostraciones en orden: categorías, funtores, adjunciones, cálculo λ y mónadas, aplicadas a la probabilidad avanzada hasta fundar un lenguaje de programación probabilística, con su significado, su ejecución y su inferencia.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/365-demostraciones-tomo-2/

---

# Tabla de contenido

*Los 365 días, en 32 capítulos. Cada día dice qué demuestra y qué días anteriores usa. «T1-74» es el día 74 del tomo 1.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/365-demostraciones-tomo-2/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Monoides, órdenes y categorías

Componer: la única operación que hace falta. Los ejemplos son probabilísticos desde el comienzo.

### 01. Monoides · días 1 a 8

Teoría de apoyo: Operación asociativa, neutro, monoide, homomorfismo, palabra, semianillo de pesos [0, ∞], acción.

- **Día 1. Un solo neutro.** Si e y e′ son neutros de la misma operación, e = e′.
- **Día 2. Un solo inverso.** En un monoide, un elemento tiene a lo sumo un inverso, y (ab)⁻¹ = b⁻¹a⁻¹. *Usa: 1.*
- **Día 3. Homomorfismos.** La composición de homomorfismos es homomorfismo, y todo homomorfismo conserva los inversos. *Usa: 2.*
- **Día 4. El monoide de las palabras.** Toda función de A en un monoide M se extiende de forma única a un homomorfismo de las palabras de A en M. *Usa: 3.*
- **Día 5. Eckmann-Hilton.** Dos operaciones con neutro que se intercambian entre sí son la misma, y es conmutativa. *Usa: 1.*
- **Día 6. Sumar variables es multiplicar en un monoide.** Las leyes en ℕ con la convolución forman un monoide conmutativo, y la función generatriz es un homomorfismo inyectivo. *Usa: 3, T1-119, T1-118.*
- **Día 7. El semianillo de los pesos.** En [0, ∞], con 0 · ∞ = 0, el producto distribuye sobre las sumas numerables, y estas se reordenan. *Usa: T1-118, T1-92.*
- **Día 8. Actuar es un homomorfismo.** Una acción de M en X es lo mismo que un homomorfismo de M en las funciones de X en X. *Usa: 3, T1-29.*

### 02. Órdenes · días 9 a 14

Teoría de apoyo: Preorden, orden parcial, función monótona, supremo, retículo completo, conexión de Galois.

- **Día 9. Un solo supremo.** En un orden parcial, un conjunto tiene a lo sumo un supremo.
- **Día 10. Mirar el orden al revés.** El ínfimo en P es el supremo en el orden opuesto; por eso cada resultado sobre supremos da uno sobre ínfimos. *Usa: 9.*
- **Día 11. Conexiones de Galois.** Si f(a) ≤ b equivale a a ≤ g(b), f conserva los supremos que existan, g los ínfimos, y cada una determina a la otra. *Usa: 9, 10.*
- **Día 12. Operadores de cierre.** En una conexión de Galois, g ∘ f es monótona, agranda e idempotente. *Usa: 11.*
- **Día 13. Generar una σ-álgebra es cerrar.** σ(𝒞) ⊆ 𝓕 equivale a 𝒞 ⊆ 𝓕, y 𝒞 ↦ σ(𝒞) es un operador de cierre. *Usa: 12, T1-181.*
- **Día 14. Knaster-Tarski.** Toda función monótona en un retículo completo tiene un menor punto fijo. *Usa: 9, 10.*

### 03. Categorías · días 15 a 22

Teoría de apoyo: Objeto, flecha, composición, identidad, categoría opuesta, categoría producto, matriz estocástica.

- **Base:** Leer un diagrama de flechas (no cuenta como día)
- **Base:** Demostrar con diagramas (no cuenta como día)
- **Base:** Matrices estocásticas: encadenar dos pasos al azar (no cuenta como día)
- **Día 15. Una sola identidad.** Cada objeto de una categoría tiene exactamente una identidad. *Usa: 1.*
- **Día 16. Monoides y órdenes son categorías.** Una categoría de un objeto es un monoide; una con a lo sumo una flecha entre dos objetos es un preorden. *Usa: 15.*
- **Día 17. La categoría de los caminos.** Los caminos de un grafo forman una categoría, y todo mapa del grafo a una categoría se extiende a ella de forma única. *Usa: 4, 15.*
- **Día 18. La categoría de los espacios medibles.** Los espacios medibles con las funciones medibles forman una categoría, Meas. *Usa: 15, T1-201, T1-29.*
- **Día 19. La categoría del azar finito.** Las matrices estocásticas entre conjuntos finitos forman una categoría, FinStoch. *Usa: 15, T1-77.*
- **Día 20. La categoría de lo posible.** Los conjuntos con las relaciones forman una categoría, Rel. *Usa: 15.*
- **Día 21. Dar vuelta las flechas.** Invertir las flechas da una categoría, y hacerlo dos veces devuelve la original. *Usa: 10, 15.*
- **Día 22. Dos categorías a la vez.** Los pares de objetos y de flechas forman una categoría 𝒞 × 𝒟. *Usa: 15.*

**Laboratorios**

- Persigue el diagrama: elige qué tramo del camino reemplazar, mira cómo se mueve en el dibujo y cómo se escribe cada línea de la demostración

### 04. Flechas especiales · días 23 a 35

Teoría de apoyo: Isomorfismo, monomorfismo, epimorfismo, sección, retracción, objeto terminal, idempotente.

- **Día 23. Isomorfismos.** La inversa de una flecha es única, y «ser isomorfo» es una relación de equivalencia. *Usa: 2, 15.*
- **Día 24. Las flechas reversibles.** Los isomorfismos de una categoría forman una categoría. *Usa: 23.*
- **Día 25. Biyectiva no basta.** Hay una biyección medible que no es isomorfismo en Meas. *Usa: 18, 23.*
- **Día 26. Inyectiva, dicho con flechas.** En Set, una función es monomorfismo si y solo si es inyectiva. *Usa: 15.*
- **Día 27. Sobreyectiva, dicho con flechas.** En Set, una función es epimorfismo si y solo si es sobreyectiva. *Usa: 15, T1-34.*
- **Día 28. Componer monomorfismos.** La composición de monos es mono, y si g ∘ f es mono, f es mono. *Usa: 15.*
- **Día 29. Un teorema gratis.** La composición de epis es epi, y si g ∘ f es epi, g es epi. *Usa: 21, 28.*
- **Día 30. Un epi que no es sobreyectivo.** La inclusión de ℕ en ℤ es epimorfismo de monoides con la suma. *Usa: 2, 3, 27.*
- **Día 31. Secciones y retracciones.** Una flecha con inversa a la izquierda es mono, y si además es epi, es isomorfismo. *Usa: 23, 28, 29.*
- **Día 32. Partir un idempotente.** En Set, toda e con e ∘ e = e se escribe s ∘ r con r ∘ s = id, de forma única salvo isomorfismo. *Usa: 31.*
- **Día 33. Único salvo un único isomorfismo.** Entre dos objetos terminales hay exactamente un isomorfismo. *Usa: 23.*
- **Día 34. Una distribución es una flecha.** En FinStoch el conjunto de un punto es terminal, y las flechas 1 → X son las distribuciones en X. *Usa: 19, 33.*
- **Día 35. El azar no se deshace.** Los isomorfismos de FinStoch son las permutaciones. *Usa: 19, 23.*

## Parte 2 · Funtores, naturalidad y Yoneda

Comparar mundos y descubrir que un objeto se conoce por sus flechas.

### 05. Funtores · días 36 a 48

Teoría de apoyo: Funtor, funtor contravariante, fiel, pleno, funtor hom, soporte finito.

- **Día 36. Componer funtores.** La composición de funtores es un funtor, y las categorías pequeñas forman una categoría. *Usa: 15.*
- **Día 37. Lo que todo funtor conserva.** Los funtores conservan isomorfismos, secciones y retracciones, pero no siempre epimorfismos. *Usa: 30, 31, 36.*
- **Día 38. Funtores entre categorías chicas.** Entre monoides son los homomorfismos y entre órdenes son las funciones monótonas. *Usa: 3, 16.*
- **Día 39. Una acción es un funtor.** Un funtor de un monoide a Set es una acción. *Usa: 8, 38.*
- **Día 40. Contravariantes.** Un funtor contravariante de 𝒞 en 𝒟 es un funtor de 𝒞ᵒᵖ en 𝒟. *Usa: 21.*
- **Día 41. Partes, en los dos sentidos.** 𝒫 es funtor con la imagen directa y funtor contravariante con la imagen inversa. *Usa: 40, T1-32, T1-33.*
- **Día 42. El funtor lista.** Aplicar f a cada elemento de una lista define un funtor. *Usa: 4, 36.*
- **Día 43. El funtor de las distribuciones.** 𝐃X, las distribuciones de soporte finito en X, es un funtor: 𝐃f suma las probabilidades de cada fibra. *Usa: 19, 36.*
- **Día 44. Los funtores hom.** Hom(A, −) es un funtor a Set y Hom(−, B) es contravariante. *Usa: 40.*
- **Día 45. Fiel y pleno.** Un funtor fiel y pleno refleja isomorfismos, y la composición de fieles y plenos lo es. *Usa: 37.*
- **Día 46. Una cadena de Markov es un funtor.** Los funtores de ℕ, visto como monoide, a FinStoch son las cadenas de Markov finitas homogéneas. *Usa: 17, 19, 38.*
- **Día 47. Lo determinista dentro del azar.** Enviar cada función a su matriz de ceros y unos da un funtor fiel de los conjuntos finitos en FinStoch, que no es pleno. *Usa: 19, 45.*
- **Día 48. Tomar la ley es un funtor.** X ↦ {probabilidades en X} es un funtor de Meas en Set, con la medida imagen. *Usa: 18, 36, T1-218.*

### 06. Transformaciones naturales · días 49 a 59

Teoría de apoyo: Cuadrado de naturalidad, isomorfismo natural, categoría de funtores.

- **Base:** El cuadrado de naturalidad (no cuenta como día)
- **Día 49. Pegar cuadrados.** La composición vertical de transformaciones naturales es natural. *Usa: 36.*
- **Día 50. Isomorfismos naturales.** Una transformación natural tiene inversa natural si y solo si cada componente es isomorfismo. *Usa: 23, 49.*
- **Día 51. La ley de intercambio.** La composición horizontal está bien definida y se intercambia con la vertical. *Usa: 49.*
- **Día 52. La categoría de funtores.** Los funtores de 𝒞 en 𝒟 con las transformaciones naturales forman una categoría. *Usa: 49.*
- **Día 53. Fijar una variable.** Los funtores 𝒞 × 𝒟 → ℰ corresponden a los funtores 𝒞 → [𝒟, ℰ]. *Usa: 22, 52.*
- **Día 54. Invertir una lista es natural.** Invertir listas es una transformación natural de Lista en Lista. *Usa: 42.*
- **Día 55. De lo probable a lo posible.** El soporte es una transformación natural de 𝐃 en 𝒫. *Usa: 41, 43.*
- **Día 56. La certeza es natural.** x ↦ δₓ es una transformación natural de la identidad en 𝐃. *Usa: 43.*
- **Día 57. No hay otra elección natural.** La única transformación natural de la identidad en 𝐃 es δ. *Usa: 56, T1-34.*
- **Día 58. Elegir no es natural.** No hay transformación natural que elija un elemento de cada conjunto no vacío. *Usa: 41.*
- **Día 59. El producto independiente es natural.** (p, q) ↦ p ⊗ q es natural de 𝐃X × 𝐃Y en 𝐃(X × Y). *Usa: 22, 43, T1-61.*

### 07. Equivalencias y Yoneda · días 60 a 70

Teoría de apoyo: Equivalencia de categorías, esqueleto, funtor representable, elemento universal.

- **Día 60. Cuándo dos categorías son equivalentes.** Un funtor es equivalencia si y solo si es fiel, pleno y esencialmente sobreyectivo. *Usa: 45, 50.*
- **Día 61. Quedarse con uno de cada tipo.** Toda categoría es equivalente a una donde los objetos isomorfos son iguales. *Usa: 60.*
- **Día 62. FinStoch son matrices.** FinStoch es equivalente a la categoría cuyos objetos son números y cuyas flechas son matrices estocásticas. *Usa: 19, 60, T1-54.*
- **Día 63. Lema de Yoneda.** Las transformaciones naturales de Hom(A, −) en F están en biyección con los elementos de F(A). *Usa: 44, 49.*
- **Día 64. Yoneda contravariante.** Lo mismo vale para Hom(−, A) y F contravariante. *Usa: 40, 63.*
- **Día 65. La biyección de Yoneda es natural.** La biyección es natural en A y en F. *Usa: 53, 63.*
- **Día 66. La inmersión de Yoneda.** A ↦ Hom(−, A) es un funtor fiel y pleno. *Usa: 45, 64, 65.*
- **Día 67. Un objeto es lo que llega a él.** Si Hom(−, A) y Hom(−, B) son naturalmente isomorfos, A y B son isomorfos. *Usa: 66.*
- **Día 68. El elemento universal.** Un funtor es representable si y solo si tiene un elemento universal, único salvo un único isomorfismo. *Usa: 64, 67.*
- **Día 69. Cayley como caso particular.** Todo monoide es isomorfo a un monoide de funciones. *Usa: 16, 66.*
- **Día 70. Los sucesos son flechas a {0, 1}.** 𝒫 contravariante está representado por {0, 1}, y los sucesos de un espacio medible son sus flechas a {0, 1}. *Usa: 18, 41, 68, T1-38.*

## Parte 3 · Límites, adjunciones e inducción

Definir por propiedad universal, y ver que casi todo lo libre es un adjunto.

### 08. Productos y límites · días 71 a 89

Teoría de apoyo: Producto, coproducto, igualador, producto fibrado, cono, límite, colímite.

- **Base:** Cómo se demuestra «existe una única flecha» (no cuenta como día)
- **Día 71. El producto es único.** Dos productos de A y B son isomorfos por un único isomorfismo compatible con las proyecciones. *Usa: 33.*
- **Día 72. Álgebra de productos.** A × B ≅ B × A, (A × B) × C ≅ A × (B × C) y A × 1 ≅ A, de forma natural. *Usa: 50, 67, 71.*
- **Día 73. El producto es un funtor.** (f × g) ∘ (h × k) = (f ∘ h) × (g ∘ k). *Usa: 22, 71.*
- **Día 74. Productos en Meas.** En Meas, X × Y con la σ-álgebra producto es el producto. *Usa: 18, 71, T1-200.*
- **Día 75. Coproductos.** La unión disjunta es el coproducto en Set y en Meas, y el coproducto es único. *Usa: 18, 21, 71.*
- **Día 76. El azar no tiene productos.** En FinStoch, X × Y con las marginales no es producto: hay varias conjuntas con las mismas marginales. *Usa: 34, 71.*
- **Día 77. Pero sí coproductos.** En FinStoch la unión disjunta es el coproducto. *Usa: 19, 75.*
- **Día 78. Igualadores.** En Set y en Meas existe el igualador de dos flechas, y todo igualador es mono. *Usa: 18, 26.*
- **Día 79. Productos fibrados.** Con productos e igualadores se construyen los productos fibrados. *Usa: 71, 78.*
- **Día 80. Pegar productos fibrados.** En dos cuadrados contiguos con el derecho fibrado, el izquierdo es fibrado si y solo si lo es el rectángulo. *Usa: 79.*
- **Día 81. Los monos se conservan.** El producto fibrado de un mono es mono. *Usa: 28, 79.*
- **Día 82. El límite es único.** Dos límites de un mismo diagrama son isomorfos por un único isomorfismo compatible. *Usa: 33, 71.*
- **Día 83. Todos los límites a partir de dos.** Una categoría con productos e igualadores tiene todos los límites pequeños. *Usa: 78, 82.*
- **Día 84. Límites y colímites en Set.** El límite son las familias compatibles; el colímite, un cociente de la unión disjunta. *Usa: 75, 83, T1-37.*
- **Día 85. Límites y colímites en Meas.** Meas tiene todos los límites y colímites, y el olvido a Set los conserva. *Usa: 13, 74, 84.*
- **Día 86. Las trayectorias son un límite.** ℝ^ℕ es en Meas el límite de los ℝⁿ con las proyecciones. *Usa: 85.*
- **Día 87. Hom conserva límites.** Hom(A, lím D) ≅ lím Hom(A, D), de forma natural. *Usa: 44, 50, 84.*
- **Día 88. Límites de funtores.** En una categoría de funtores los límites se calculan punto a punto. *Usa: 52, 82.*
- **Día 89. Colímites gratis.** Coproductos y coigualadores dan todos los colímites, y Hom(−, A) los convierte en límites. *Usa: 21, 83, 87.*

### 09. Adjunciones · días 90 a 104

Teoría de apoyo: Adjunción, unidad, counidad, flecha universal, subcategoría reflexiva.

- **Día 90. Dos definiciones de adjunción.** Una biyección natural Hom(FA, B) ≅ Hom(A, GB) equivale a una unidad y una counidad que cumplen las identidades triangulares. *Usa: 51, 63, 64.*
- **Día 91. Adjunción por flechas universales.** G tiene adjunto izquierdo si y solo si cada A tiene una flecha universal hacia G. *Usa: 68, 90.*
- **Día 92. El adjunto es único.** Dos adjuntos izquierdos del mismo funtor son naturalmente isomorfos. *Usa: 67, 90.*
- **Día 93. Componer adjunciones.** Si F ⊣ G y F′ ⊣ G′ se pueden componer, F′F ⊣ GG′. *Usa: 90.*
- **Día 94. Los adjuntos derechos conservan límites.** Si G tiene adjunto izquierdo, G conserva todos los límites. *Usa: 67, 87, 90.*
- **Día 95. Y los izquierdos, colímites.** Todo adjunto izquierdo conserva colímites. *Usa: 89, 94.*
- **Día 96. Galois es una adjunción.** Una conexión de Galois es una adjunción entre órdenes. *Usa: 11, 38, 90.*
- **Día 97. Libre y olvido.** El monoide de las palabras es adjunto izquierdo del olvido de monoides en Set. *Usa: 4, 91.*
- **Día 98. El producto es un adjunto.** El producto es adjunto derecho de la diagonal, y el coproducto es adjunto izquierdo. *Usa: 73, 75, 91.*
- **Día 99. Las dos σ-álgebras extremas.** El olvido de Meas en Set tiene adjunto izquierdo (discreta) y derecho (trivial). *Usa: 18, 90.*
- **Día 100. Los cuantificadores son adjuntos.** La imagen inversa por f tiene adjunto izquierdo (∃) y derecho (∀) entre los subconjuntos. *Usa: 96, T1-32, T1-33.*
- **Día 101. Counidad invertible.** El adjunto derecho es fiel y pleno si y solo si la counidad es un isomorfismo. *Usa: 50, 66, 90.*
- **Día 102. Subcategorías reflexivas.** Una subcategoría plena reflexiva tiene los límites y colímites que tenga la grande. *Usa: 94, 95, 101.*
- **Día 103. Mejorar una equivalencia.** Toda equivalencia se puede elegir de modo que sea también una adjunción. *Usa: 60, 90.*
- **Día 104. Teorema del funtor adjunto.** Si 𝒟 tiene los límites pequeños, G los conserva y cumple la condición del conjunto solución, G tiene adjunto izquierdo. *Usa: 83, 91, 94.*

### 10. Extensiones de Kan · días 105 a 108

Teoría de apoyo: Prehaz, extensión de Kan a la derecha y a la izquierda, categoría coma.

- **Día 105. Todo prehaz es colímite de representables.** Cada prehaz F es el colímite de los Hom(−, A) sobre los pares (A, x) con x ∈ F(A). *Usa: 64, 88, 89.*
- **Día 106. La fórmula de Kan.** Si existen los límites necesarios, la extensión de Kan a la derecha se calcula como un límite en cada punto. *Usa: 52, 82.*
- **Día 107. Kan como adjunto.** Extender por Kan a la derecha es adjunto derecho de componer con K. *Usa: 91, 106.*
- **Día 108. Un límite es una extensión.** El límite de D es su extensión de Kan a la derecha a la categoría de un punto. *Usa: 106.*

### 11. Inducción y coinducción · días 109 a 115

Teoría de apoyo: Álgebra de un funtor, álgebra inicial, plegado, coálgebra final, flujo.

- **Día 109. Lema de Lambek.** La estructura de un álgebra inicial es un isomorfismo. *Usa: 21, 33.*
- **Día 110. Los naturales son iniciales.** ℕ con el cero y el sucesor es el álgebra inicial de 1 + X: eso es definir por recurrencia. *Usa: 75, 109.*
- **Día 111. Plegar una lista.** Las listas son el álgebra inicial de 1 + A × X. *Usa: 42, 110.*
- **Día 112. Fusionar dos recorridos.** Si h es homomorfismo de álgebras, h ∘ plegar(f) = plegar(g). *Usa: 111.*
- **Día 113. Construir el álgebra inicial.** Si F conserva el colímite de 0 → F0 → F²0 → …, ese colímite es su álgebra inicial. *Usa: 89, 109.*
- **Día 114. Las sucesiones son finales.** A^ℕ, con cabeza y cola, es la coálgebra final de A × X. *Usa: 109, 110.*
- **Día 115. Demostrar por coinducción.** Dos sucesiones relacionadas por una bisimulación son iguales. *Usa: 114.*

## Parte 4 · Categorías monoidales, cerradas y cálculo λ

Diagramas de cuerdas, funciones como datos y el primer lenguaje de programación.

### 12. Categorías monoidales · días 116 a 125

Teoría de apoyo: Producto tensorial, unidad, simetría, diagrama de cuerdas, monoide y comonoide internos, funtor monoidal laxo.

- **Base:** Leer un diagrama de cuerdas (no cuenta como día)
- **Día 116. Los productos son un tensor.** Una categoría con productos finitos es monoidal simétrica. *Usa: 72, 73.*
- **Día 117. Azares en paralelo.** FinStoch es monoidal simétrica con el producto de matrices en paralelo. *Usa: 19, 59, 116.*
- **Día 118. Lo posible también es monoidal.** Rel es monoidal simétrica con el producto de conjuntos, y el soporte es un funtor monoidal de FinStoch en Rel. *Usa: 20, 55, 117.*
- **Día 119. Las dos unidades coinciden.** En toda categoría monoidal, λ_I = ρ_I : I ⊗ I → I. *Usa: 50.*
- **Día 120. Deslizar cajas.** (f ⊗ id) ∘ (id ⊗ g) = (id ⊗ g) ∘ (f ⊗ id): en un diagrama, las cajas de cuerdas distintas se deslizan. *Usa: 73, 116.*
- **Día 121. Coherencia de Mac Lane.** Dos isomorfismos formados con asociadores y unidades entre las mismas palabras son iguales. *Usa: 50, 119, 120.*
- **Día 122. Monoides dentro de una categoría.** Un monoide en Set es un monoide; un monoide en la categoría de monoides es un monoide conmutativo. *Usa: 5, 116.*
- **Día 123. En lo determinista, copiar es gratis.** En una categoría cartesiana cada objeto tiene un único comonoide: copiar y descartar. *Usa: 33, 116.*
- **Día 124. Teorema de Fox.** Una categoría monoidal simétrica con copia y descarte naturales y compatibles con el tensor es cartesiana. *Usa: 120, 121, 123.*
- **Día 125. Funtores que llevan monoides a monoides.** Un funtor monoidal laxo envía monoides internos a monoides internos. *Usa: 121, 122.*

### 13. Categorías cartesianas cerradas · días 126 a 133

Teoría de apoyo: Exponencial, evaluación, currificación, álgebra de Heyting.

- **Día 126. Currificar.** Hom(A × B, C) ≅ Hom(A, C^B) de forma natural, y Set es cartesiana cerrada. *Usa: 73, 90.*
- **Día 127. Leyes de los exponentes.** C^{A×B} ≅ (C^B)^A, (B × C)^A ≅ B^A × C^A y C^{A+B} ≅ C^A × C^B. *Usa: 67, 94, 126.*
- **Día 128. Productos y sumas distribuyen.** En una cartesiana cerrada con coproductos, A × (B + C) ≅ A × B + A × C. *Usa: 95, 126.*
- **Día 129. Hacia el vacío no se llega.** En una cartesiana cerrada, toda flecha A → 0 es un isomorfismo. *Usa: 126, 128.*
- **Día 130. La implicación es un exponencial.** Un orden con ínfimos finitos es cartesiano cerrado si y solo si c ∧ a ≤ b equivale a c ≤ (a ⇒ b). *Usa: 96, 126.*
- **Día 131. Los prehaces son cerrados.** La categoría de prehaces sobre una categoría pequeña es cartesiana cerrada. *Usa: 64, 88, 105, 126.*
- **Día 132. Punto fijo de Lawvere.** Si hay A → B^A sobreyectiva en puntos, toda B → B tiene un punto fijo; de ahí sale el teorema de Cantor. *Usa: 123, 126, T1-39.*
- **Día 133. FinStoch no es cerrada.** FinStoch no tiene exponenciales para ⊗: las matrices de 2 en 2 forman un cuadrado, que no es un símplice. *Usa: 34, 68, 117.*

### 14. Cálculo λ con tipos · días 134 a 155

Teoría de apoyo: Tipo, término, contexto, sustitución, reducción β, regla η, valor, interpretación en una categoría.

- **Base:** Leer una regla de tipos (no cuenta como día)
- **Base:** Inducción sobre las reglas (no cuenta como día)
- **Día 134. Debilitar e intercambiar.** Agregar o permutar hipótesis en el contexto conserva el tipo de un término.
- **Día 135. Un solo tipo.** Con las variables anotadas, cada término tiene a lo sumo un tipo en un contexto. *Usa: 134.*
- **Día 136. Lema de sustitución.** Reemplazar una variable por un término de su mismo tipo conserva el tipo. *Usa: 134.*
- **Día 137. Preservación.** Si un término tiene tipo A y da un paso, el resultado tiene tipo A. *Usa: 136.*
- **Día 138. Progreso.** Un término cerrado con tipo es un valor o puede dar un paso. *Usa: 135.*
- **Día 139. Confluencia.** Si un término reduce a dos, ambos reducen a uno común. *Usa: 136.*
- **Día 140. Normalización.** Todo término con tipo llega a una forma normal. *Usa: 136, 137.*
- **Día 141. La igualdad β se puede decidir.** Dos términos con tipo son β-iguales si y solo si tienen la misma forma normal. *Usa: 139, 140.*
- **Día 142. Formas canónicas.** Todo término cerrado de tipo Bool reduce a verdadero o a falso. *Usa: 137, 138, 140.*
- **Día 143. Demostraciones como programas.** Una fórmula con ∧ y ⇒ tiene deducción natural si y solo si el tipo correspondiente tiene un término cerrado. *Usa: 130, 136.*
- **Día 144. Sustituir es componer.** El significado de una sustitución es la composición de los significados. *Usa: 126, 136.*
- **Día 145. Corrección.** Términos β-η-iguales tienen el mismo significado en toda categoría cartesiana cerrada. *Usa: 144.*
- **Día 146. La categoría de los términos.** Los tipos con los términos módulo β-η forman una categoría cartesiana cerrada. *Usa: 71, 126, 136.*
- **Día 147. Completitud.** Si dos términos coinciden en toda categoría cartesiana cerrada, son β-η-iguales. *Usa: 145, 146.*
- **Día 148. La sintaxis es inicial.** Hay un funtor que conserva la estructura, único salvo isomorfismo, de la categoría de términos a cada cartesiana cerrada con los tipos base interpretados. *Usa: 33, 145, 146.*
- **Día 149. Tipos suma.** Las ecuaciones del análisis por casos son correctas en toda cartesiana cerrada con coproductos. *Usa: 128, 145.*
- **Día 150. Naturales con recursión.** Las ecuaciones del recursor son correctas si ℕ es el álgebra inicial de 1 + X. *Usa: 110, 145.*
- **Día 151. La recursión primitiva termina.** Todo término cerrado con naturales y recursor llega a un valor. *Usa: 140, 150.*
- **Día 152. Lema fundamental.** Todo término conserva cualquier relación lógica que conserven sus constantes. *Usa: 144.*
- **Día 153. Adecuación.** Un término cerrado de tipo Bool o ℕ reduce a un valor si y solo si significa ese valor. *Usa: 142, 145, 149, 151.*
- **Día 154. Equivalencia observable.** La equivalencia contextual es la mayor congruencia que respeta los resultados de tipo Bool. *Usa: 14, 134.*
- **Día 155. Mismo significado, misma conducta.** Si dos términos significan lo mismo, ningún programa los distingue. *Usa: 153, 154.*

## Parte 5 · Mónadas

Programar con efectos: el azar finito como primer ejemplo completo.

### 15. Mónadas y sus dos categorías · días 156 a 172

Teoría de apoyo: Mónada, multiplicación, «encadenar» (bind), categoría de Kleisli, álgebra de Eilenberg-Moore, morfismo de mónadas.

- **Día 156. Toda adjunción da una mónada.** Si F ⊣ G, G ∘ F es una mónada con la unidad de la adjunción. *Usa: 51, 90.*
- **Día 157. Dos definiciones de mónada.** Dar (T, η, μ) equivale a dar T, η y una operación de encadenar que cumple tres leyes. *Usa: 36, 49.*
- **Día 158. La categoría de Kleisli.** Las flechas A → TB se componen, y forman una categoría. *Usa: 15, 157.*
- **Día 159. Kleisli recupera la mónada.** Hay una adjunción entre 𝒞 y la categoría de Kleisli cuya mónada es T. *Usa: 156, 158.*
- **Día 160. Las álgebras también.** Las álgebras de T forman una categoría con una adjunción cuya mónada es T. *Usa: 156.*
- **Día 161. Los dos extremos.** Entre las adjunciones que dan T, la de Kleisli es inicial y la de Eilenberg-Moore es terminal. *Usa: 33, 159, 160.*
- **Día 162. Kleisli son las álgebras libres.** La categoría de Kleisli es equivalente a la de las álgebras libres. *Usa: 60, 161.*
- **Día 163. Límites de álgebras.** El olvido de las álgebras en 𝒞 crea límites. *Usa: 82, 160.*
- **Día 164. Un cierre es una mónada.** Una mónada en un orden parcial es un operador de cierre. *Usa: 12, 38, 157.*
- **Día 165. La mónada lista.** Las álgebras de la mónada lista son los monoides. *Usa: 97, 160.*
- **Día 166. La mónada de lo posible.** 𝒫 es una mónada, sus flechas de Kleisli son las relaciones y sus álgebras son los retículos completos. *Usa: 9, 20, 41, 158, 160.*
- **Día 167. La mónada de los errores.** X ↦ X + E es una mónada. *Usa: 75, 157.*
- **Día 168. La mónada que anota.** Las estructuras de mónada en X ↦ M × X con unidad (e, x) y multiplicación por un producto de M son los monoides en M. *Usa: 122, 157.*
- **Día 169. La mónada del estado.** X ↦ (S × X)^S es una mónada en toda cartesiana cerrada. *Usa: 126, 156.*
- **Día 170. La mónada de las continuaciones.** X ↦ R^(R^X) es una mónada en toda cartesiana cerrada. *Usa: 40, 126, 156.*
- **Día 171. Traducir efectos.** Los morfismos de mónadas S → T corresponden a los funtores entre las categorías de Kleisli que son la identidad en 𝒞. *Usa: 49, 158.*
- **Día 172. Teorema de Beck.** Un adjunto derecho G es equivalente al olvido de las álgebras si y solo si crea los coigualadores de los pares G-escindidos, salvo equivalencia. *Usa: 89, 103, 161, 163.*

### 16. La mónada de las distribuciones finitas · días 173 a 181

Teoría de apoyo: 𝐃, espacio convexo, distribución de distribuciones, promedio.

- **Día 173. Promediar distribuciones.** 𝐃 es una mónada: μ promedia una distribución de distribuciones. *Usa: 43, 56, 157.*
- **Día 174. FinStoch es una categoría de Kleisli.** Las flechas de Kleisli de 𝐃 entre conjuntos finitos son las matrices estocásticas. *Usa: 19, 158, 173.*
- **Día 175. Las álgebras son espacios convexos.** Un álgebra de 𝐃 es un conjunto con mezclas x +ₚ y que cumplen las leyes de las combinaciones convexas. *Usa: 160, 173.*
- **Día 176. Un espacio convexo extraño.** Los convexos de ℝⁿ son álgebras de 𝐃; también lo es un retículo donde mezclar es tomar supremo, y ese no cabe en ningún espacio vectorial. *Usa: 175.*
- **Día 177. La esperanza es un álgebra.** E : 𝐃[0, 1] → [0, 1] es un álgebra, y su ley es la esperanza total. *Usa: 175, T1-77, T1-74.*
- **Día 178. Olvidar los números.** El soporte es un morfismo de mónadas de 𝐃 en 𝒫. *Usa: 55, 166, 171, 173.*
- **Día 179. Pesos en lugar de probabilidades.** Las funciones de soporte finito X → [0, ∞) forman una mónada que contiene a 𝐃. *Usa: 7, 173.*
- **Día 180. Bayes finito.** Toda distribución en X × Y se escribe como su marginal seguida de una matriz estocástica, única donde la marginal es positiva. *Usa: 174, T1-74.*
- **Día 181. Azar y elección no se combinan solos ※.** No existe ley distributiva de 𝐃𝒫 en 𝒫𝐃. *Usa: 58, 166, 173.*

### 17. Fuerza, conmutatividad y combinación · días 182 a 195

Teoría de apoyo: Fuerza de una mónada, mónada conmutativa, afín, ley distributiva, metalenguaje monádico.

- **Día 182. Fuerza gratis en Set.** Toda mónada en Set tiene una única fuerza A × TB → T(A × B). *Usa: 73, 157.*
- **Día 183. Fuerza es encadenar por dentro.** En una cartesiana cerrada, dar una fuerza equivale a dar flechas TB^A × TA → TB que encadenan. *Usa: 126, 157.*
- **Día 184. Dos órdenes para dos efectos.** Con la fuerza se construyen dos flechas TA × TB → T(A × B), una por cada orden de ejecución. *Usa: 116, 182.*
- **Día 185. El azar finito es conmutativo.** En 𝐃 las dos flechas coinciden y dan el producto independiente. *Usa: 59, 173, 184.*
- **Día 186. Efectos que no conmutan.** Lista y estado no son conmutativas; la que anota lo es si y solo si M es conmutativo. *Usa: 165, 168, 169, 184.*
- **Día 187. Conmutativa equivale a monoidal.** En una categoría monoidal simétrica, las fuerzas conmutativas de T corresponden a las estructuras de mónada monoidal simétrica. *Usa: 121, 125, 184.*
- **Día 188. Componer en paralelo.** La categoría de Kleisli de una mónada conmutativa es monoidal simétrica. *Usa: 158, 187.*
- **Día 189. Lo que no se usa se puede borrar.** En la categoría de Kleisli, la unidad es terminal si y solo si T1 ≅ 1; 𝐃 lo cumple y los pesos no. *Usa: 33, 173, 179, 188.*
- **Día 190. Leyes distributivas.** Una ley distributiva ST ⇒ TS convierte a T ∘ S en una mónada. *Usa: 51, 157.*
- **Día 191. Azar que puede fallar.** X ↦ T(X + E) es una mónada para toda mónada T; con 𝐃 y E = 1 da las subprobabilidades. *Usa: 167, 173, 190.*
- **Día 192. Muestras con peso.** Si M es un monoide, X ↦ T(M × X) es una mónada para toda T fuerte; con 𝐃 y M = [0, ∞) da las muestras ponderadas. *Usa: 7, 168, 182, 190.*
- **Día 193. El lenguaje de los efectos.** Las tres ecuaciones de «sea x = t en u» son correctas en toda cartesiana cerrada con una mónada fuerte. *Usa: 145, 158, 183.*
- **Día 194. Y no falta ninguna.** Dos términos iguales en todos esos modelos son iguales por las ecuaciones. *Usa: 147, 193.*
- **Día 195. Cambiar el orden de dos líneas.** «sea x = t; sea y = u» y «sea y = u; sea x = t» son iguales para todos t y u independientes si y solo si la mónada es conmutativa. *Usa: 184, 193.*

## Parte 6 · Espacios borelianos estándar, núcleos y medidas s-finitas

El terreno donde condicionar siempre funciona y componer no se rompe.

### 18. Espacios borelianos estándar · días 196 a 209

Teoría de apoyo: Espacio polaco, boreliano estándar, topología más fina, conjunto analítico, conjunto G-delta.

- **Día 196. Productos de polacos.** El producto numerable de espacios polacos es polaco. *Usa: T1-103, T1-109, T1-58, T1-163.*
- **Día 197. Borelianos numerablemente generados.** En un métrico separable, los borelianos los generan numerables bolas, y los del producto numerable son la σ-álgebra producto. *Usa: 196, T1-162, T1-181.*
- **Día 198. Subespacios polacos.** Todo cerrado, todo abierto y toda intersección numerable de abiertos de un polaco es un espacio polaco. *Usa: 196, T1-163, T1-171.*
- **Día 199. Hacer abierto un boreliano.** Todo boreliano de un polaco es abierto y cerrado en una topología polaca más fina con los mismos borelianos. *Usa: 197, 198, T1-181.*
- **Día 200. [0, 1] y las sucesiones de monedas.** [0, 1] y {0, 1}^ℕ son isomorfos como espacios medibles. *Usa: 25, 197, T1-125, T1-245.*
- **Día 201. Todo cabe en las monedas.** Todo espacio medible separado por numerables sucesos se inyecta de forma medible en {0, 1}^ℕ. *Usa: 70, 197.*
- **Día 202. Un Cantor en cada polaco no numerable.** Todo polaco no numerable contiene una copia compacta de {0, 1}^ℕ. *Usa: 198, T1-170, T1-58, T1-59.*
- **Día 203. Separación de Lusin.** Dos conjuntos analíticos disjuntos están separados por un boreliano. *Usa: 196, 199, T1-28.*
- **Día 204. Lusin-Suslin.** La imagen de un boreliano por una función boreliana inyectiva entre polacos es boreliana. *Usa: 199, 203.*
- **Día 205. Schröder-Bernstein medible.** Si dos espacios estándar se inyectan de forma medible uno en otro, son isomorfos. *Usa: 204, T1-60.*
- **Día 206. Solo hay un espacio no numerable.** Todo espacio boreliano estándar es numerable y discreto o es isomorfo a ℝ. *Usa: 200, 201, 202, 205.*
- **Día 207. Todo se codifica en un número.** Un espacio es boreliano estándar no vacío si y solo si es retracto medible de ℝ. *Usa: 31, 199, 206.*
- **Día 208. Medible por su gráfica.** Entre espacios estándar, f es medible si y solo si su gráfica es boreliana. *Usa: 74, 204.*
- **Día 209. Cerrados por sumas y productos.** Las sumas y los productos numerables de espacios estándar son estándar. *Usa: 75, 196, 207.*

### 19. Núcleos · días 210 a 219

Teoría de apoyo: Núcleo de transición, núcleo de probabilidad, desintegración, igualdad casi segura.

- **Día 210. Reconocer un núcleo.** x ↦ k(x, B) es medible para todo B si lo es para B en un sistema π generador, con k(x, ·) finitas de masa medible. *Usa: T1-187, T1-202.*
- **Día 211. Integrar contra un núcleo.** Si k es finito y f ≥ 0 medible, x ↦ ∫f(x, y)k(x, dy) es medible. *Usa: 210, T1-205, T1-208.*
- **Día 212. Componer núcleos.** Los núcleos de probabilidad se componen de forma asociativa, y forman la categoría Stoch. *Usa: 15, 19, 211, T1-208.*
- **Día 213. Marginal y núcleo dan la conjunta.** Una ley μ y un núcleo k definen una única medida en X × Y con ∫f = ∬f(x, y)k(x, dy)μ(dx). *Usa: 211, T1-188, T1-215.*
- **Día 214. Ionescu-Tulcea.** Una sucesión de núcleos define una única ley en el espacio de las trayectorias, en cualquier espacio medible. *Usa: 85, 212, 213, T1-191, T1-212.*
- **Día 215. Todo azar cabe en una uniforme.** Si Y es estándar, todo núcleo de X en Y es la ley de f(x, U) con U uniforme y f medible. *Usa: 206, 210, T1-239.*
- **Día 216. Teorema de desintegración.** Si Y es estándar, toda ley en X × Y es su marginal en X seguida de un núcleo. *Usa: 206, 213, T1-318.*
- **Día 217. Única casi en todas partes.** Dos desintegraciones de la misma ley coinciden salvo en un conjunto nulo. *Usa: 197, 216, T1-312, T1-188.*
- **Día 218. Bayes con densidades.** Si la conjunta tiene densidad, el posterior es verosimilitud por previa dividido por su integral. *Usa: 216, 217, T1-227, T1-219.*
- **Día 219. Un espacio donde no se puede condicionar.** Hay un espacio de probabilidad con una σ-álgebra sin distribución condicional regular. *Usa: 216, 217, T1-197.*

### 20. Medidas s-finitas · días 220 a 230

Teoría de apoyo: Medida s-finita, núcleo s-finito, medida de contar, densidad con valores en [0, ∞].

- **Día 220. Más que σ-finita.** Toda medida σ-finita es suma numerable de finitas; el recíproco falla con ∞ · δ₀. *Usa: 7, T1-184.*
- **Día 221. Sumar s-finitas.** La suma numerable de medidas o núcleos s-finitos es s-finita. *Usa: 220, T1-56, T1-118.*
- **Día 222. Las σ-finitas se rompen al componer.** La imagen de una medida σ-finita puede no ser σ-finita. *Usa: 220, T1-193.*
- **Día 223. Las s-finitas no.** La composición de núcleos s-finitos es un núcleo s-finito, y es asociativa. *Usa: 211, 212, 221, T1-118.*
- **Día 224. Tonelli para s-finitas.** Si μ y ν son s-finitas y f ≥ 0 es medible, el orden de integración no importa. *Usa: 221, T1-227, T1-215.*
- **Día 225. Dónde deja de valer.** Con la medida de Lebesgue y la de contar en [0, 1], las integrales iteradas de la diagonal son distintas; la de contar no es s-finita. *Usa: 224, T1-101, T1-193.*
- **Día 226. Una probabilidad con pesos.** Una medida no nula es s-finita si y solo si tiene densidad con valores en [0, ∞] respecto de una probabilidad. *Usa: 221, T1-235, T1-219.*
- **Día 227. Imágenes de σ-finitas.** Las medidas s-finitas son exactamente las imágenes de medidas σ-finitas. *Usa: 220, 221.*
- **Día 228. Todo sale de la longitud.** Toda medida s-finita en un espacio estándar es imagen de la medida de Lebesgue restringida a un boreliano de ℝ. *Usa: 206, 215, 227.*
- **Día 229. Un parámetro medible ※.** Entre espacios estándar, un núcleo s-finito se obtiene de la medida de Lebesgue en ℝ con una función parcial medible con parámetro. *Usa: 215, 223, 228.*
- **Día 230. La categoría de los núcleos s-finitos.** Los núcleos s-finitos forman una categoría monoidal simétrica que contiene a Stoch. *Usa: 117, 223, 224.*

## Parte 7 · La mónada de Giry y su límite

Toda la probabilidad del tomo 1 como una mónada, y la pared contra la que choca.

### 21. La construcción · días 231 a 241

Teoría de apoyo: Espacio 𝐆X de probabilidades, evaluación, σ-álgebra de las evaluaciones.

- **Día 231. Un núcleo es una función.** Con la menor σ-álgebra que hace medibles las evaluaciones μ ↦ μ(B), los núcleos X → Y son las funciones medibles X → 𝐆Y. *Usa: 13, 212, T1-200.*
- **Día 232. Menos evaluaciones.** Esa σ-álgebra ya la generan las evaluaciones en un sistema π generador. *Usa: 210, 231.*
- **Día 233. Integrar es medible.** μ ↦ ∫f dμ es medible en 𝐆X para f ≥ 0 medible. *Usa: 231, T1-208, T1-203.*
- **Día 234. 𝐆 es un funtor.** La medida imagen define un funtor de Meas en Meas. *Usa: 48, 231.*
- **Día 235. La unidad.** x ↦ δₓ es medible y natural. *Usa: 56, 234.*
- **Día 236. La multiplicación.** μ(Φ)(B) = ∫ν(B)Φ(dν) define una probabilidad, de forma medible y natural, y ∫f dμ(Φ) = ∬f dν Φ(dν). *Usa: 233, 234, T1-215.*
- **Día 237. Teorema de Giry.** (𝐆, δ, μ) es una mónada en Meas. *Usa: 157, 235, 236.*
- **Día 238. Stoch es su categoría de Kleisli.** Las flechas de Kleisli de 𝐆 son los núcleos, con la composición de núcleos. *Usa: 158, 212, 237.*
- **Día 239. Chapman-Kolmogorov.** p^{m+n} = p^m ∘ pⁿ es la asociatividad de Kleisli; una cadena de Markov es un funtor de ℕ en Stoch y una ley estacionaria es un estado fijo. *Usa: 46, 238, T1-341.*
- **Día 240. La versión finita.** En conjuntos finitos con la σ-álgebra discreta, 𝐆 coincide con 𝐃, e incluir 𝐃 en 𝐆 respeta las mónadas. *Usa: 171, 173, 237.*
- **Día 241. 𝐆X es estándar.** Si X es boreliano estándar, 𝐆X también. *Usa: 206, 207, 232, T1-193.*

### 22. Su álgebra · días 242 a 254

Teoría de apoyo: Fuerza de Giry, acoplamiento, baricentro, codensidad.

- **Día 242. 𝐆 es fuerte.** (x, ν) ↦ δₓ ⊗ ν es medible y cumple las leyes de una fuerza. *Usa: 74, 184, 232, 237.*
- **Día 243. Fubini es conmutatividad.** 𝐆 es una mónada conmutativa, y eso es el teorema de Fubini para indicadoras. *Usa: 184, 242, T1-228.*
- **Día 244. Azares en paralelo, otra vez.** Stoch es monoidal simétrica, con las probabilidades producto. *Usa: 188, 238, 243.*
- **Día 245. La masa total es uno.** 𝐆1 ≅ 1; por eso en Stoch el punto es terminal. *Usa: 189, 244.*
- **Día 246. Marginales y acoplamientos.** 𝐆(X × Y) → 𝐆X × 𝐆Y tiene al producto independiente como sección, y no es inyectiva en general. *Usa: 31, 76, 244.*
- **Día 247. La distancia y el mejor acoplamiento.** En un espacio estándar, la distancia en variación total entre dos leyes es la menor probabilidad P(X ≠ Y) entre sus acoplamientos, y se alcanza. *Usa: 208, 246, T1-235, T1-219.*
- **Día 248. La esperanza, un álgebra.** E : 𝐆[0, ∞] → [0, ∞] es un álgebra de Giry; en ℝ la esperanza no está definida para toda ley. *Usa: 160, 233, 237, T1-229.*
- **Día 249. Toda álgebra es convexa.** Toda álgebra de 𝐆 hereda una estructura de espacio convexo. *Usa: 171, 175, 240.*
- **Día 250. Programas que pueden no responder.** Las subprobabilidades forman la mónada X ↦ 𝐆(X + 1). *Usa: 191, 237.*
- **Día 251. Una ley es un funcional.** μ ↦ (f ↦ ∫f dμ) es inyectiva, y su imagen son los funcionales lineales, monótonos y continuos por límites crecientes con valor 1 en la constante 1. *Usa: 170, 233, T1-205, T1-208.*
- **Día 252. La extensión de Kolmogorov es un límite.** Entre espacios estándar, 𝐆 conserva el límite de los productos finitos: 𝐆(X^ℕ) ≅ lím 𝐆(Xⁿ). *Usa: 86, 206, 241, T1-247.*
- **Día 253. Giry como codensidad ※.** 𝐆 es la mónada de codensidad de un funtor de una categoría pequeña de espacios convexos en Meas. *Usa: 106, 156, 251.*
- **Día 254. Todas las medidas, sin conmutar.** Las medidas arbitrarias también forman una mónada en Meas, pero no es conmutativa. *Usa: 184, 225, 237.*

### 23. La pared: Meas no es cerrada · días 255 a 265

Teoría de apoyo: Ordinal numerable, ω₁, jerarquía de Borel, conjunto universal, sección.

- **Base:** Inducción más allá de los naturales (no cuenta como día)
- **Día 255. El primer ordinal no numerable.** Existe un orden bien fundado y total, ω₁, no numerable y cuyos segmentos iniciales son numerables; todo subconjunto numerable está acotado. *Usa: 9, T1-58, T1-44.*
- **Día 256. La jerarquía de Borel.** Todo boreliano de ℝ aparece en algún nivel α < ω₁, alternando complementos y uniones numerables. *Usa: 255, T1-181.*
- **Día 257. La jerarquía nunca se detiene.** En cada nivel α < ω₁ hay un boreliano de ℝ que no está en los anteriores. *Usa: 200, 256, T1-39.*
- **Día 258. Cada suceso usa numerables generadores.** Si A ∈ σ(𝒞), A ∈ σ(𝒞₀) para alguna 𝒞₀ ⊆ 𝒞 numerable. *Usa: 13, T1-58.*
- **Día 259. Secciones de nivel acotado.** Para cada conjunto de una σ-álgebra producto 𝓑(ℝ) ⊗ 𝓕 hay un nivel α < ω₁ que contiene a todas sus secciones en ℝ. *Usa: 256, 258.*
- **Día 260. Teorema de Aumann.** Ninguna σ-álgebra en el conjunto de los borelianos de ℝ hace medible la evaluación (x, B) ↦ 1_B(x). *Usa: 257, 259.*
- **Día 261. Meas no es cartesiana cerrada.** No existe el exponencial {0, 1}^ℝ en Meas. *Usa: 70, 74, 99, 126, 260.*
- **Día 262. Lo que sí existe.** Si X es numerable y discreto, Y^X existe en Meas para todo Y, y es el producto numerable. *Usa: 74, 85, 261.*
- **Día 263. Cuántos borelianos hay.** Hay tantos borelianos en ℝ como números reales, y por eso existen conjuntos no borelianos. *Usa: 256, T1-60, T1-39.*
- **Día 264. La igualdad no siempre es medible.** Si X tiene más elementos que {0, 1}^ℕ, la diagonal de X × X no es medible para ninguna σ-álgebra producto. *Usa: 201, 258.*
- **Día 265. Refugiarse en lo estándar no alcanza.** Restringirse a los espacios estándar da desintegración, pero {0, 1}^ℝ tampoco existe ahí. *Usa: 216, 261.*

## Parte 8 · Categorías de Markov

Independencia, Bayes y los teoremas límite, demostrados con dibujos.

### 24. Copiar y borrar · días 266 a 272

Teoría de apoyo: Categoría de Markov, copia, descarte, estado, flecha determinista, marginal.

- **Día 266. De dónde salen.** La categoría de Kleisli de una mónada conmutativa y afín sobre una categoría cartesiana es una categoría de Markov. *Usa: 123, 188, 189.*
- **Día 267. Las de siempre.** FinStoch, Stoch y BorelStoch (espacios estándar) son categorías de Markov. *Usa: 174, 185, 241, 243, 245, 266.*
- **Día 268. La categoría de las normales.** Las flechas y = Ax + b + ruido normal forman una categoría de Markov, Gauss. *Usa: 266, T1-311, T1-291, T1-178.*
- **Día 269. Marginalizar es borrar.** Borrar una salida da la marginal, y el orden en que se borra no importa. *Usa: 120, 266.*
- **Día 270. Lo determinista.** Las flechas que conmutan con la copia forman una subcategoría cartesiana. *Usa: 124, 266.*
- **Día 271. Cero o uno.** En BorelStoch una flecha es determinista si y solo si es una función medible; en Stoch, si solo toma valores 0 y 1. *Usa: 197, 267, 270.*
- **Día 272. Si todo es determinista.** Una categoría de Markov es cartesiana si y solo si todas sus flechas son deterministas. *Usa: 270.*

### 25. Independencia y condicionamiento · días 273 a 284

Teoría de apoyo: Independencia condicional, condicional, inversa bayesiana, igualdad casi segura, causalidad.

- **Día 273. Independencia en un dibujo.** Una conjunta es producto de sus marginales si y solo si se factoriza como algún producto, y la relación es simétrica. *Usa: 269, T1-242.*
- **Día 274. Casi seguro, sin sucesos.** La igualdad casi segura respecto de un estado es una equivalencia compatible con componer después, y en BorelStoch es la usual. *Usa: 217, 267.*
- **Día 275. Hay condicionales.** FinStoch, BorelStoch y Gauss tienen condicionales, también con parámetros. *Usa: 180, 215, 216, 267, 268.*
- **Día 276. No siempre los hay.** Stoch, con todos los espacios medibles, no tiene condicionales. *Usa: 219, 275.*
- **Día 277. Invertir una flecha.** Con condicionales, toda flecha tiene inversa bayesiana respecto de un estado, única casi seguramente. *Usa: 274, 275.*
- **Día 278. Invertir en cadena.** La inversa de g ∘ f es la inversa de f después de la inversa de g, casi seguramente. *Usa: 120, 277.*
- **Día 279. Independencia condicional.** Con condicionales, tres formas de decir «X e Y son independientes dado Z» son equivalentes. *Usa: 273, 275.*
- **Día 280. Las reglas de la independencia.** La independencia condicional cumple simetría, descomposición, unión débil y contracción. *Usa: 279.*
- **Día 281. La propiedad de Markov, dibujada.** Una ley en X₀, …, Xₙ se factoriza en cadena si y solo si cada futuro es independiente del pasado dado el presente. *Usa: 239, 279, 280.*
- **Día 282. Redes bayesianas.** Si una ley se factoriza siguiendo un grafo dirigido sin ciclos, cada variable es independiente de sus no descendientes dados sus padres. *Usa: 280, 281.*
- **Día 283. El futuro no cambia el pasado.** Toda categoría de Markov con condicionales es causal. *Usa: 274, 275.*
- **Día 284. Un resultado seguro no esconde azar.** En una categoría de Markov causal, si g ∘ f es determinista, el resultado intermedio es independiente del final dada la entrada. *Usa: 270, 283.*

### 26. Teoremas con diagramas · días 285 a 295

Teoría de apoyo: Producto de Kolmogorov, estadístico suficiente, objeto de distribuciones, entropía relativa.

- **Día 285. Productos infinitos.** BorelStoch tiene productos de Kolmogorov numerables. *Usa: 252, 271.*
- **Día 286. Cero-uno, sin medida ※.** Si T es función determinista de variables independientes y es independiente de cada grupo finito, T es determinista. *Usa: 270, 273, 285, T1-271.*
- **Día 287. Hewitt-Savage, sin medida ※.** En una categoría causal, una función determinista de infinitas copias independientes, invariante por permutaciones finitas, es determinista. *Usa: 283, 286, T1-272.*
- **Día 288. Fisher-Neyman.** Un estadístico es suficiente si y solo si el modelo se factoriza a través de él con una recuperación que no depende del parámetro. *Usa: 275, 279, 284.*
- **Día 289. Teorema de Basu.** Un estadístico suficiente y completo es independiente de todo estadístico cuya ley no depende del parámetro. *Usa: 273, 288.*
- **Día 290. Comparar experimentos.** Entre experimentos finitos, uno se obtiene del otro agregando ruido si y solo si el otro sirve igual o mejor en todo problema de decisión. *Usa: 174, 267, T1-179, T1-168.*
- **Día 291. Muestrear es una flecha.** En BorelStoch, cada flecha X → Y corresponde a una única flecha determinista X → 𝐆Y seguida de muestrear. *Usa: 159, 238, 241, 271.*
- **Día 292. Procesar no crea información.** La entropía relativa no aumenta al aplicar un mismo núcleo a dos leyes. *Usa: 213, 277, T1-221, T1-235.*
- **Día 293. Repetir de forma independiente.** μ ↦ μ^ℕ es una flecha determinista de 𝐆X en 𝐆(X^ℕ), para X estándar. *Usa: 243, 285, 291.*
- **Día 294. De Finetti, con diagramas ※.** En BorelStoch, una ley intercambiable en X^ℕ es muestrear una ley al azar y repetir de ella infinitas veces. *Usa: 275, 279, 287, 293, T1-334.*
- **Día 295. La mezcla es única.** La ley al azar de de Finetti queda determinada. *Usa: 232, 294, T1-266.*

## Parte 9 · Espacios cuasi-borelianos

La reparación: un mundo con probabilidad y con funciones como datos.

### 27. Los espacios · días 296 a 307

Teoría de apoyo: Conjunto con elementos aleatorios ℝ → X, morfismo, σ-álgebra inducida.

- **Día 296. La categoría Qbs.** Los espacios cuasi-borelianos y sus morfismos forman una categoría. *Usa: 15, T1-201.*
- **Día 297. Los elementos aleatorios son flechas.** Los morfismos de ℝ en X son exactamente los elementos aleatorios de X. *Usa: 296.*
- **Día 298. La σ-álgebra inducida.** Los U con α⁻¹(U) boreliano para todo elemento aleatorio α forman una σ-álgebra, y los morfismos son medibles para ella. *Usa: 296, T1-32.*
- **Día 299. Ida y vuelta a Meas.** Tomar las funciones medibles desde ℝ da un funtor Meas → Qbs, adjunto derecho del que toma la σ-álgebra inducida. *Usa: 18, 90, 298.*
- **Día 300. Nada se pierde en lo estándar.** Restringido a los espacios borelianos estándar, Meas → Qbs es fiel y pleno. *Usa: 101, 207, 297, 299.*
- **Día 301. Productos.** Los pares de elementos aleatorios dan el producto en Qbs. *Usa: 71, 296.*
- **Día 302. Sumas numerables.** La unión disjunta numerable, pegando elementos aleatorios sobre una partición boreliana, es el coproducto. *Usa: 75, 296.*
- **Día 303. Límites y colímites.** Qbs tiene todos los límites y colímites pequeños, y el olvido a Set los conserva. *Usa: 83, 84, 301, 302.*
- **Día 304. Un cociente que no es estándar.** En el cociente ℝ/ℚ, todo suceso tiene probabilidad 0 o 1 para la imagen de una ley con densidad. *Usa: 298, 303, T1-225, T1-194, T1-91.*
- **Día 305. Qbs es cartesiana cerrada.** Con los α : ℝ → Y^X cuya versión de dos variables ℝ × X → Y es morfismo, Y^X es el exponencial. *Usa: 126, 297, 301.*
- **Día 306. Cómo se esquiva a Aumann.** La evaluación ℝ × {0, 1}^ℝ → {0, 1} es morfismo, y la σ-álgebra inducida del producto es mayor que la σ-álgebra producto. *Usa: 260, 298, 299, 305.*
- **Día 307. Tipos inductivos.** En Qbs, ℕ y las listas son álgebras iniciales. *Usa: 111, 113, 302, 305.*

### 28. La mónada de probabilidad · días 308 a 320

Teoría de apoyo: Medida en un espacio cuasi-boreliano: clase de pares (α, μ), integral, función aleatoria.

- **Día 308. Integrar está bien definido.** ∫f d[α, μ] = ∫f(α(r))μ(dr) no depende del par que represente la medida. *Usa: 298, T1-218, T1-37.*
- **Día 309. Iguales si integran igual.** Dos medidas en X son iguales si y solo si dan la misma integral a todo morfismo X → [0, ∞]. *Usa: 308, T1-203.*
- **Día 310. En lo estándar, las de siempre.** Si X es estándar, las medidas de probabilidad en X como espacio cuasi-boreliano son las de 𝐆X. *Usa: 215, 300, 309.*
- **Día 311. 𝐏X es un espacio cuasi-boreliano.** Las familias r ↦ [α, g(r)], con g un núcleo de ℝ en ℝ, son los elementos aleatorios de 𝐏X. *Usa: 206, 215, 308.*
- **Día 312. Integrar es un morfismo.** (f, p) ↦ ∫f dp es un morfismo de [0, ∞]^X × 𝐏X en [0, ∞]. *Usa: 211, 305, 311.*
- **Día 313. La mónada 𝐏.** 𝐏 es una mónada fuerte en Qbs. *Usa: 157, 183, 309, 311, 312.*
- **Día 314. Fubini con funciones.** 𝐏 es conmutativa y afín. *Usa: 184, 189, 313, T1-228.*
- **Día 315. Otra categoría de Markov.** La categoría de Kleisli de 𝐏 es una categoría de Markov que contiene a BorelStoch de forma fiel y plena. *Usa: 266, 300, 310, 314.*
- **Día 316. Todo núcleo viene de una función al azar.** La flecha 𝐏(ℝ^X) → (𝐏ℝ)^X que evalúa en cada punto es sobreyectiva en elementos aleatorios. *Usa: 215, 305, 313.*
- **Día 317. Una previa sobre funciones.** Pendiente y ordenada normales definen una ley en ℝ^ℝ, y evaluarla en n puntos da un vector normal. *Usa: 268, 305, 313.*
- **Día 318. Infinitas copias.** p ↦ p^ℕ es un morfismo de 𝐏X en 𝐏(X^ℕ). *Usa: 312, 313, T1-246.*
- **Día 319. De Finetti en Qbs.** Si X^ℕ tiene una ley intercambiable en el sentido de Qbs, es una mezcla de leyes p^ℕ. *Usa: 294, 310, 318.*
- **Día 320. Un número secreto ※.** Si x es normal, la función al azar y ↦ (y = x) tiene en 𝐏({0, 1}^ℝ) la misma ley que la función constante «falso». *Usa: 258, 298, 305, 309.*

### 29. Medidas con pesos · días 321 a 325

Teoría de apoyo: Medida s-finita en Qbs, normalización, evidencia.

- **Día 321. La mónada de las s-finitas.** Las medidas s-finitas forman una mónada fuerte 𝐌 en Qbs que contiene a 𝐏. *Usa: 228, 229, 313.*
- **Día 322. También conmuta.** 𝐌 es conmutativa y no es afín: 𝐌1 ≅ [0, ∞]. *Usa: 189, 224, 321.*
- **Día 323. Pesar es multiplicar.** El efecto score(r), la medida r · δ en un punto, cumple score(r) seguido de score(s) = score(r · s). *Usa: 7, 322.*
- **Día 324. Normalizar.** Hay un morfismo 𝐌X → 𝐏X + {0} + {∞} que divide por la masa total cuando es finita y positiva. *Usa: 302, 312, 321.*
- **Día 325. De las muestras ponderadas a la medida.** 𝐏([0, ∞) × X) → 𝐌X, que integra el peso, es un morfismo de mónadas. *Usa: 171, 192, 309, 323.*

## Parte 10 · El lenguaje de programación probabilística

Sintaxis, significado, ejecución e inferencia: todo tiene que coincidir.

### 30. Un lenguaje de primer orden · días 326 a 336

Teoría de apoyo: Tipos ℝ, sumas y productos; muestrear, score, normalizar; juicios probabilísticos y deterministas.

- **Día 326. Sustituir conserva el tipo.** El lenguaje de primer orden cumple debilitamiento y sustitución de valores. *Usa: 134, 136.*
- **Día 327. Cada programa es un núcleo.** Todo término con tipo significa un núcleo s-finito, y los que no usan score significan un núcleo de probabilidad. *Usa: 209, 223, 230, 326.*
- **Día 328. Reemplazar un valor.** El significado de sustituir un valor es la composición con su significado. *Usa: 144, 327.*
- **Día 329. Reordenar el código.** Valen las leyes de «sea»: unidad a cada lado y asociatividad. *Usa: 223, 328.*
- **Día 330. Intercambiar dos líneas.** Dos líneas que no se usan entre sí se pueden intercambiar sin cambiar el significado, aun con score. *Usa: 195, 224, 329.*
- **Día 331. Borrar una línea.** Una línea cuyo resultado no se usa se puede borrar si no usa score; con score, en general no. *Usa: 245, 329.*
- **Día 332. Observar es pesar.** Muestrear de p y aplicar score con la densidad dq/dp significa lo mismo que muestrear de q. *Usa: 329, T1-219, T1-235.*
- **Día 333. Normalizar es Bayes.** Si la evidencia es finita y positiva, normalizar «previa y score de la verosimilitud» significa la ley posterior. *Usa: 218, 332.*
- **Día 334. Una simplificación exacta.** Con previa Beta y una moneda observada, el programa equivale a actualizar los dos parámetros de la Beta y pesar con la evidencia. *Usa: 330, 333, T1-232, T1-227.*
- **Día 335. Muestreo por rechazo.** Repetir hasta aceptar produce la ley posterior si la probabilidad de aceptar es positiva. *Usa: 333, T1-109, T1-246.*
- **Día 336. El lenguaje no se queda corto ※.** Con todas las funciones medibles como primitivas, todo núcleo s-finito es el significado de un programa. *Usa: 226, 229, 327.*

### 31. Un lenguaje de orden superior · días 337 a 349

Teoría de apoyo: Tipos función y tipo de los cálculos, configuración, fuente de azar, semántica operacional, contexto.

- **Base:** Leer un paso de ejecución (no cuenta como día)
- **Día 337. Significado en Qbs.** Cada término con tipo significa un morfismo de Qbs, con 𝐌 para los cálculos. *Usa: 144, 193, 305, 307, 321.*
- **Día 338. Las ecuaciones valen.** Las ecuaciones β, η, de recursión y de «sea» son correctas en Qbs. *Usa: 149, 150, 193, 337.*
- **Día 339. Extiende al de primer orden.** En los programas de primer orden, el significado en Qbs coincide con el núcleo s-finito. *Usa: 229, 300, 310, 327, 337.*
- **Día 340. Reordenar con funciones.** El intercambio de líneas independientes vale también en el orden superior. *Usa: 195, 322, 338.*
- **Día 341. Los programas no se atascan.** Con una fuente de números al azar, un programa cerrado con tipo es un valor o da un paso, y el paso conserva el tipo. *Usa: 137, 138, 326.*
- **Día 342. Ejecutar es medible.** Los términos forman un espacio boreliano estándar, y un paso de ejecución es un núcleo. *Usa: 209, 210, 341.*
- **Día 343. Todo programa termina.** Con recursión solo sobre ℕ, todo programa cerrado llega a un valor en finitos pasos, sea cual sea el azar. *Usa: 140, 151, 341.*
- **Día 344. La ley de una ejecución.** Un programa cerrado define una medida s-finita sobre sus valores: la imagen de la ley de la fuente de azar, con los pesos acumulados. *Usa: 223, 342, 343, T1-246.*
- **Día 345. Un paso no cambia el significado.** El significado de un programa es la integral de los significados tras un paso, con su peso. *Usa: 312, 338, 342.*
- **Día 346. Teorema de adecuación ※.** Para un programa cerrado de tipo de primer orden, la medida que produce al ejecutarse es igual a su significado en Qbs. *Usa: 339, 343, 344, 345.*
- **Día 347. Optimizar sin miedo.** Si dos términos significan lo mismo, ningún programa que los use puede distinguirlos. *Usa: 154, 155, 346.*
- **Día 348. Recordar respuestas al azar.** La función al azar ℕ → X que da valores independientes y recuerda los ya dados es definible. *Usa: 305, 318, 337.*
- **Día 349. Aprender una función es un programa.** La regresión bayesiana, escrita con una previa sobre ℝ^ℝ y score en cada dato, significa la ley posterior sobre funciones. *Usa: 317, 324, 333, 337.*

### 32. Algoritmos de inferencia · días 350 a 365

Teoría de apoyo: Traza, estimador insesgado, núcleo invariante, balance detallado, remuestreo, variación total.

- **Día 350. Un programa es una densidad sobre trazas.** El significado de un programa es la imagen de una medida con densidad en el espacio de las trazas de su ejecución. *Usa: 209, 226, 344, 346.*
- **Día 351. Muestreo por importancia.** El promedio de peso por f(muestra) no tiene sesgo y converge c.s. a la integral de f, si es finita. *Usa: 332, 350, T1-266.*
- **Día 352. Sin conocer la evidencia.** El cociente entre el promedio ponderado de f y el de los pesos converge c.s. a la esperanza posterior de f. *Usa: 333, 351, T1-96.*
- **Día 353. Programas como muestras ponderadas.** Interpretar muestrear y score con muestras ponderadas da una mónada y un morfismo a 𝐌 que conserva el significado de todo programa. *Usa: 152, 325, 338, 350.*
- **Día 354. Balance detallado, en general.** Si π(dx)k(x, dy) es una medida simétrica, π es invariante para el núcleo k. *Usa: 213, 239, T1-347.*
- **Día 355. Metropolis-Hastings.** Con densidades y probabilidad de aceptar mín(1, π(y)q(y, x)/(π(x)q(x, y))), π es invariante. *Usa: 354, T1-227.*
- **Día 356. Metropolis-Hastings-Green.** Lo mismo vale sin densidades, con la derivada de Radon-Nikodym entre la propuesta y su inversa, donde ambas son equivalentes. *Usa: 355, T1-235, T1-237, T1-236.*
- **Día 357. Combinar pasos.** La composición y la mezcla de núcleos que dejan fija a π también la dejan fija. *Usa: 239, 354.*
- **Día 358. Muestreo de Gibbs.** Actualizar una coordenada con su ley condicional deja invariante la conjunta. *Usa: 216, 357.*
- **Día 359. Un solo algoritmo para todos los programas.** Cambiar una muestra de la traza, volver a ejecutar y aceptar o rechazar deja invariante la ley posterior de las trazas. *Usa: 350, 356, 357.*
- **Día 360. Convergencia de Doeblin.** Si k(x, ·) ≥ ε·ν(·) para todo x, la distancia a la ley invariante baja al menos por un factor 1 − ε en cada paso. *Usa: 247, 354, T1-109.*
- **Día 361. Metropolis-Hastings llega.** En un compacto de ℝⁿ, con densidades continuas y positivas, la cadena de Metropolis-Hastings converge a π desde cualquier inicio. *Usa: 355, 360, T1-169.*
- **Día 362. Remuestrear no introduce sesgo.** Reemplazar n muestras ponderadas por n elegidas según su peso, con el peso medio, conserva la esperanza de toda integral. *Usa: 351, T1-315.*
- **Día 363. Monte Carlo secuencial.** Alternar extender, pesar y remuestrear da un estimador insesgado de la medida del programa, incluida la evidencia. *Usa: 353, 362.*
- **Día 364. Inferencia como traducción.** Una transformación entre representaciones que conserva la medida, compuesta con otras iguales, da un algoritmo que conserva el posterior. *Usa: 324, 353, 359, 363.*
- **Día 365. La fundación, reunida.** Para un programa cerrado de primer orden con evidencia finita y positiva, la ejecución ponderada, el significado en Qbs y la ley invariante de la inferencia por trazas dan el mismo posterior. *Usa: 333, 339, 346, 352, 359, 364.*

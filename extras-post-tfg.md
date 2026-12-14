# DMDeck · Extras y trabajo posterior al TFG
> Funcionalidades recortadas del TFG y mejoras previstas para el producto. Se retomarán después de entregar el proyecto.

**Estado:** Pendiente.

---

## Por qué existe este documento
El alcance inicial del proyecto era demasiado grande para un TFG. Se redujo a las funcionalidades básicas (ver [funcionalidades.md](funcionalidades.md)) y todo lo demás se recoge aquí, para no perderlo y para poder retomarlo sin empezar de cero.

---

## Funcionalidades recortadas del TFG

### Campañas
- [ ] Panel de resumen de la campaña con accesos rápidos a cada herramienta
- [ ] Widgets del panel: combate en curso, última nota y mapa activo

### Personajes y criaturas
- [ ] Catálogo base de criaturas (no editable)
- [ ] Duplicar una criatura base a «Mías»

### Combate
- [ ] Notas del DM dentro del combate

### Mapas
- [ ] Catálogo de mapas base
- [ ] Elegir un mapa activo para la campaña
- [ ] Buscador de mapas

### Audio
- [ ] Soundboard de efectos con un clic
- [ ] Categorías del soundboard (Combate, Ambiente, Magia)
- [ ] Volumen de efectos independiente y reproducción de música y efectos a la vez
- [ ] Catálogo de pistas base
- [ ] Compresión del audio en el servidor
- [ ] Bucle y botones de anterior y siguiente

### Dados
- [ ] Cantidad de dados y modificador
- [ ] Ventaja y desventaja
- [ ] Tirada por expresión (por ejemplo `1d20+3`)
- [ ] Resultado con desglose
- [ ] Historial de tiradas, con opción de borrarlo
- [ ] Tiradas rápidas (Iniciativa, Salvación, Ataque)

### Notas
- [ ] Apartado completo de notas de campaña: crear, editar y eliminar
- [ ] Editor con formato (negrita, cursiva, títulos, listas y citas)
- [ ] Autoguardado
- [ ] Buscador de notas y orden por fecha

### Enlaces
- [ ] Más enlaces, organizados por categorías (reglas, monstruos, hechizos, objetos, recursos...)
- [ ] Buscador de enlaces
- [ ] «Ver todos» por categoría

### Transversales
- [ ] Diseño para móvil (versión responsive completa)
- [ ] Contenido base cargado: criaturas, mapas, pistas y efectos de la casa

---

## Mejoras de producto previstas

- [ ] Agente de IA que ayude al DM
- [ ] Mayor calidad de imagen y sonido
- [ ] Contenido extra: mapas y sonidos adicionales
- [ ] Monetización: planes y límites de pago
- [ ] Otras opciones extra

---

## Dependencias entre extras
Algunos extras necesitan que otros existan antes:

- **Widgets del panel de resumen:** «última nota» necesita el apartado de Notas y «mapa activo» necesita poder elegir un mapa activo.
- **Duplicar una criatura base:** necesita el catálogo base de criaturas.
- **Catálogos y contenido base:** requieren material con licencia libre y distinguir el contenido de la casa del contenido subido por el usuario.
- **Compresión de audio:** necesita una herramienta de procesado de audio instalada en el servidor.
- **Historial de tiradas:** requiere guardar las tiradas en la base de datos (en el TFG no se guardan).
- **Diseño para móvil:** afecta a todas las pantallas, por lo que conviene hacerlo con el resto del diseño ya estable.

---

## Cómo se prepara el TFG para estos extras
- Los límites (campañas, mapas, canciones) son valores configurables y no están escritos a fuego en el código.
- Los archivos subidos (mapas, canciones, portadas) se guardan en disco y la base de datos solo guarda su ruta.
- El contenido de la casa y el de los usuarios se podrá distinguir en la misma estructura de datos, para añadir contenido sin reescribir lo existente.
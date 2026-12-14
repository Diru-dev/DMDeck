# DMDeck
> Pantalla de control web para Dungeon Masters: combate, música, mapas y dados en un solo panel durante la sesión de *Dungeons & Dragons 5e*.

TFG del Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Web (2º DAW, curso 2026/2027)

**Estado:** En desarrollo

---

## ¿Qué problema resuelve?

Durante una sesión, el Dungeon Master alterna entre manuales, hojas de cálculo, reproductores de música y blocs de notas. Eso ralentiza los combates y provoca errores al llevar estados y daño.
DMDeck reúne lo esencial en un panel ligero y gratuito, sin la complejidad de las mesas virtuales completas (VTT).

---
## Funcionalidades
- [ ] Cuenta y acceso: registro, inicio de sesión, recuperar contraseña
- [ ] Campañas (hasta 2 por usuario)
- [ ] Jugadores y criaturas propias
- [ ] Tracker de combate: iniciativa, turnos, cronómetro, daño y curación, estados y condiciones
- [ ] Registro de combate, con entradas homebrew escritas por el DM
- [ ] Mapas: subir, zoom y pantalla completa
- [ ] Música: guardar y reproducir canciones (con límite)
- [ ] Tirada de dados animada
- [ ] Enlaces de consulta

Lo que se ha dejado fuera del TFG para una fase posterior está en [extras-post-tfg.md](docs/hito2/extras-post-tfg.md).

---

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Django |
| Base de datos | MySQL |
| Contenedores | Docker |
| Control de versiones | Git y GitHub |

---

## Documentación
- [Extras y trabajo posterior al TFG](docs/hito2/extras-post-tfg.md)

---

## Estructura del repositorio
- `backend/`: aplicación Django
- `frontend/`: plantillas, estilos y scripts
- `database/`: scripts y datos iniciales de la base de datos
- `docs/`: documentación del proyecto, organizada por hitos
- `docker-compose.yml`: entorno de desarrollo con Docker

---

## Autor
**Carlos Sánchez Damas** — 2º DAW

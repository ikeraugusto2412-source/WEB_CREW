# CREW · THE SOUND OF (YOU)TH.

Web de CREW, el gestor de eventos artísticos (conciertos, música en directo y artes escénicas) para gente de 14 a 30 años.

Práctica **Pr05 3.3 · Maquetación de la web y GIT** · DAW M0615 · Stucom 2026/27 · Profesor: Cristian Catalan.

## Equipo

| Persona | GitHub | Papel |
|---|---|---|
| Iker | @ikeraugusto2412-source | Responsable del proyecto, base CSS, Inicio, revisión e informe |
| Benj | @BenjBallesteros | Cabecera, footer y perfil de usuario |
| Angelo | @drisangelo173-a11y | Agenda de eventos, detalle de evento y perfil de promotor |
| Núria | @7nmoya | Contenido y multimedia, login y registros |

Las tareas están en [Issues](../../issues). Cada issue tiene una persona asignada y una fase (milestone).

## Reglas de la práctica (obligatorias)

- **Solo HTML y CSS.** Nada de JavaScript, ni conexión a base de datos.
- Los formularios **no validan** nada (sin `required`, `pattern`, ni JS).
- Marcas estructurales: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`. Un solo `h1` por página.
- **Todas** las imágenes llevan `alt` descriptivo.
- Todas las páginas se enlazan entre sí (menú y footer con mapa web).
- Diseño responsive, *mobile first*: 320 px → 768 px → 1024 px.

## Estructura

```
index.html                 Inicio
eventos.html               Agenda: 10 eventos (título, descripción, imagen, botón)
evento-1.html … evento-4.html   Detalle: título, descripción, fecha, vídeo y audio
login.html                 Login único (usuario y promotor)
registro-usuario.html      Registro de usuario
registro-promotor.html     Registro de promotor
perfil-usuario.html        Perfil de usuario
perfil-promotor.html       Perfil de promotor
css/base.css               Variables de marca, reset, tipografía y componentes comunes
css/layout.css             Cabecera y footer
css/<pagina>.css           Estilos propios de cada página
img/eventos/               Imágenes de los eventos (.webp o .jpg, máx. 200 KB)
img/iconos/sprites.png     Iconos de la marca
media/video, media/audio   Vídeos y audios de los 4 eventos con detalle
docs/                      Informe y capturas
```

Cada página enlaza, en este orden: `css/base.css`, `css/layout.css` y su propio CSS. Así cada persona toca sus archivos y casi no hay conflictos.

## Marca

| Token | Color | Uso |
|---|---|---|
| `--crew-blue` | `#496699` | Principal: botones, enlaces, cabecera |
| `--crew-red` | `#E43939` | Acentos, avisos de error |
| `--crew-yellow` | `#E7C611` | Destacados (texto oscuro encima) |
| `--crew-green` | `#B3D064` | Confirmaciones (texto oscuro encima) |
| `--crew-pink` | `#D8A8BD` | Fondos de tarjetas |
| `--crew-paper` | `#FAF6EE` | Fondo |

Tipografía **Archivo** (Google Fonts). Títulos en negrita, subtítulos regular, párrafos y enlaces en cursiva. Usad siempre las variables de `css/base.css`, nunca el color a mano.

## Cómo trabajamos con Git

1. Antes de empezar: `git checkout main && git pull`.
2. Una rama por issue: `git checkout -b issue-7-agenda`.
3. Commits pequeños que citen la issue: `git commit -m "Agenda: tarjetas de eventos (#7)"`.
4. `git push -u origin issue-7-agenda` y abrid un **Pull Request** hacia `main` con `Closes #7` en la descripción.
5. Otra persona del grupo revisa el PR y lo fusiona. Nadie sube directamente a `main`.
6. Si hay conflicto, lo resuelve quien abrió el PR, haciendo `git pull origin main` en su rama.

## Ver la web

Abrid `index.html` en el navegador, o con la extensión *Live Server* de VS Code.

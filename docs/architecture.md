# Arquitectura inicial

`src/` contiene la interfaz de usuario. `src/main.js` inicia la aplicación y
`src/app/lol-companion-app.js` contiene el componente raíz de Lit.

Las funcionalidades se desarrollarán de forma independiente en sus carpetas:

- `src/features/champions/`: catálogo de campeones, roles, enfrentamientos y favoritos.
- `src/features/builds/`: objetos, runas, inventario, presupuesto y comparación de compras.
- `src/features/draft/`: preparación de partida, campeones preferidos por rol y avisos de cola. La aceptación y confirmación de campeón permanecen en el cliente.
- `src/features/match-history/`: consulta de partidas terminadas.
- `src/features/review/`: revisión de decisiones, notas y momentos de una partida.
- `src/features/ai-coach/`: interpretación de preguntas y explicación de alternativas.
- `src/features/settings/`: idioma y preferencias del usuario.
- `src/integrations/riot/`: acceso a fuentes de Riot y adaptación de sus datos al formato interno de la aplicación.

Para la futura versión de Electron, `src/` seguirá siendo la interfaz; el
proceso principal de Electron se mantendrá separado de ella. Las claves de
Riot y de servicios de IA se guardarán y utilizarán en el futuro backend Node.js
del servidor Ubuntu, nunca en el cliente.

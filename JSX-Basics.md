# Introducción

- React.js es una librería en JS, no un framework como angular
- Lenguaje declarativo
- _Single one page application_, basada en construcción de componentes
- Utiliza una versión modificada de _java script_(jsx). Significa JavaScript XML
- React funciona con un DOM virtual, llamado _Virtual DOM_. El DOM virtual se mantiene en memoria cuando ocurre un cambio, react se encarga de actualizar el DOM del usuario.
- Con react se definen los estados de la UI (_define the target UI states_), el código es declarativo no imperativo(step by steps), como en un programa en JS.
- _Unidirectional data flow_, realiza una acción que cambia un estado y después se actualiza la vista. `View->action->state->View`

## Comandos básicos

Instalación de React

```bash
npm i create-react-app -g
```
Comprobar la instalación

```bash
create-react-app --version
```

Despues el proyecto se crea utilizando el comando

```bash
npx create-react-app first-react-app
```

Para iniciar el proyecto ejecutamos el comando

```bash
npm start
```

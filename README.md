<p align="center">
  <img width="200" height="200" src="https://js-dos.com/cdn/DOOM.png" alt="js-dos DOOM">
</p>

<div id="user-content-toc">
  <ul align="center" style="list-style-type: none;">
    <summary>
        <h1>DOOM Inline HTML</h1>
    </summary>
  </ul>
</div>

---

A fully offline version of **DOOM** running directly in the browser using an inline, self-contained HTML file.

The required JavaScript runtime and game data are embedded directly into the HTML, so no external game runtime or additional download is required after the file has been obtained.

> [!NOTE]
> This version is intended for **PC/desktop** use. Mobile controls are not supported.

## Running

Simply open `doom.html` in a modern browser.

Alternatively, you can use a browser extension such as **Live Server** in VS Code and open the HTML through the local development server.

No Python server is required.

## How to Play

### Starting the Game

1. Click anywhere on the game screen to activate it.
2. Use the **Arrow Keys** to navigate the menu.
3. Press **Enter** to select or continue.

### Controls

| Key       | Action                                     |
| --------- | ------------------------------------------ |
| **↑ / ↓** | Move forward / backward and navigate menus |
| **← / →** | Turn / tilt left and right                 |
| **A / D** | Turn left / right                          |
| **S**     | Shoot                                      |
| **Shift** | Run                                        |
| **Tab**   | Open map                                   |
| **Enter** | Select / confirm                           |

### Movement

* **↑** — Move forward
* **↓** — Move backward
* **← / →** — Turn / look left and right
* **A / D** — Turn left / right
* **Shift** — Run

> **W is not used for movement in this version.**

## Features

* 🎮 Play DOOM directly in the browser
* 📦 Game runtime bundled into a single HTML file
* 🌐 No external runtime download required
* 🖥️ Designed for desktop/PC browsers
* 🔌 Can be opened directly as an HTML file
* ⚡ No backend required

## Project Structure

The project is intentionally simple:

```text
doom/
└── doom.html
```

Everything required to run the game is contained inside `doom.html`.

## License

This project contains a browser-based DOOM runtime and game data. Please make sure you comply with the licenses and rights applicable to the original DOOM software and any third-party components included in the project.

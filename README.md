# xX_Obsolete_Sky_Lab_Xx

This website is made to simulate an experience as a NASA historian, where you can look up a database of old, abandoned NASA hardware, or the ones that are still up in the sky.

The idea behind this project is to recreate the feeling of using an old computer system, with multiple applications that you can open, minimize, and interact with, rather than just having a normal website with different pages.

This project is still a work in progress, so there might be some features that are incomplete or subject to change.

## Features

- **Desktop-like Interface**

The website is designed to resemble a computer desktop, where you can interact with different applications instead of navigating through traditional web pages.

- **Live Clock**

A clock is displayed on the heading to tell you the current time and date.

- **Welcome Application**

A welcome app that greets you when you first enter the website.

- **Calculator Application**

A built-in calculator that you can use to calculate mathematical stuff without having to leave the website.

- **Minimize and Restore Applications**

You can minimize an application without closing it. This allows you to save an opened app and return to it later without losing its current state.

## Project Structure

```text
Obsolete-Skylab/
│
├── .github/
│   └── workflows/
│
├── Assets/
│
├── Background.svg
│
├── Web.css
├── Web.js
│
├── index.html
│
├── meme.jpeg
│
└── README.md
```

- `index.html` – The main structure of the website and its applications.
- `Web.css` – Handles the visual appearance, styling, and layout of the website.
- `Web.js` – Handles the interactions and functionality of the applications.
- `Background.svg` – The background graphic used in the website.
- `Assets/` – Stores additional images and visual resources.
- `meme.jpeg` – An image used in the project.

## Running Locally

Since this project uses HTML, CSS, and JavaScript, you don't need to install any frameworks or build tools to run it.

1. Clone the repository:

```bash
git clone https://github.com/aryasatyaardy-cell/Obsolete-Skylab.git
```

2. Open the project folder.
3. Open `index.html` in your browser.

Alternatively, you can use the Live Server extension in Visual Studio Code for local development.

## Customization

You can modify the website through three main files: `index.html`, `Web.css`, and `Web.js`.

**Changing the Appearance**

You can edit `Web.css` to change the colors, fonts, background, spacing, and overall appearance of the website.

For example:

```css
body {
    background-color: #000000;
    color: #FFFFFF;
}
```

**Changing the Website Structure**

You can edit `index.html` to modify the elements displayed on the website, including headings, application containers, and other visual components.

**Changing Functionality**

You can edit `Web.js` to modify how the applications behave, including their interactions and functionality.

For example, if you want to change how an application responds when you click a button, its JavaScript event handling is where you would look.

Feel free to experiment with the code and make the interface your own!

## Other FYIs

This website is a static web project, meaning you don't need a backend server or database just to open the current interface.

However, the concept of a NASA hardware database is a simulation and should not be mistaken for an official NASA database or a source of verified NASA hardware information.

An internet connection may be required for any external resources used by the website.

## Author

Asta (2026)

GitHub: [@aryasatyaardy-cell](https://github.com/aryasatyaardy-cell)

Built and maintained by Asta.

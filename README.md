# Obsolete SkyLab

Soo, initially, I'm bored and made this simulation website, I want to make this initially for the nasa space app challenge but the hackaton timeline is conflicting with my exam, so I just improved this website indepentdenly, that's why I ship it in HackClub!

I've only finished the framework, like app, taskbar, top bar, loading screen, and some apps

This project is still a work in progress, so there might be some features that are incomplete or subject to change.

## Note to Phantom reviewer!
I initially want to ship this for stardance, but its ended now and I haven't ship it there, the reason that there's not much commit here in Git is because I update devlog directly on stardance, you can go to this link where I've recap all the updates as proof this project is made after the august mark

[Obsolete SkyLab DevLog](https://github.com/aryasatyaardy-cell/Obsolete-Skylab/blob/main/Stardance%20DevLog.md)

## Features

- **Desktop-like Interface**

The website is designed to resemble a computer desktop, where you can interact with different applications instead of navigating through traditional web pages

- **Live Clock**

A clock is displayed on the heading to tell you the current time and date!, so you know what's the time, it use your actual device's local time

- **Apps** (obviously)
>- Welcome App, this is the defeault hackclub tutroial...
>- Calculator, iframe, that much easy
>- Credit list, credit is due when payment isn't payed!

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

- This website is a static web project, meaning you don't need a backend server or database just to open the current interface
- An internet connection may be required for any external resources used by the website such as the calculator

## Author

Asta (2026)

GitHub: [@aryasatyaardy-cell](https://github.com/aryasatyaardy-cell)

Built and maintained by Asta.

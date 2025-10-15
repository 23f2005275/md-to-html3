# Markdown to HTML Converter

This project provides a simple, single-page web application that converts a Markdown file (`input.md`) into richly formatted HTML, rendered directly in the browser. It leverages the power of [Marked.js](https://marked.js.org/) for Markdown parsing and [Tailwind CSS](https://tailwindcss.com/) for a clean, responsive design.

## Features

*   **Automatic Conversion**: Fetches and converts `input.md` to HTML upon page load.
*   **Responsive Design**: Built with Tailwind CSS, ensuring a great viewing experience on all devices.
*   **Client-Side Rendering**: All conversion happens directly in the user's browser, no server-side processing required.
*   **Easy to Use**: Simply open `index.html` in a web browser.

## Getting Started

To get this application up and running, follow these simple steps:

1.  **Save the files**: Ensure `index.html` and `input.md` are saved in the same directory.
2.  **Open in Browser**: Open the `index.html` file using your preferred web browser.

That's it! The `input.md` content will automatically be loaded, converted, and displayed.

## Project Structure

*   `index.html`: The main HTML file containing the application's structure, styling (Tailwind CSS), and JavaScript logic (Marked.js for conversion).
*   `input.md`: The Markdown file that will be read and converted to HTML. You can edit this file to display your own Markdown content.
*   `README.md`: This file, providing information about the project.
*   `LICENSE`: The MIT License for this project.

## Technologies Used

*   **HTML5**: For the basic structure of the web page.
*   **Tailwind CSS**: A utility-first CSS framework for rapid UI development and responsive design.
*   **Marked.js**: A full-featured markdown parser and compiler written in JavaScript. Built for speed.
*   **JavaScript (ES6+)**: For fetching the Markdown file and dynamically rendering the converted HTML.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.
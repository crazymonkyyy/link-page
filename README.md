# Linkpage

A simple, fast, and elegant startpage, inspired by [nullboard](https://github.com/crazymonkyyy/nullboard) and [startpage](https://github.com/crazymonkyyy/startpage).

## Summary

`linkpage` is a single-page, self-contained HTML application that displays a categorized list of links. All the necessary CSS, JavaScript, and HTML are in a single `linkpage.html` file. This makes it highly portable and easy to deploy.

The links are stored in your browser's local storage. The styling and link naming scheme are heavily inspired by the `startpage` project.

## Features

*   **Single-page application:** Everything is in a single HTML file.
*   **Local storage:** Your links are saved in your browser.
*   **Extensive Theming:** Choose from over 20 themes, ported from the `base-16` color schemes.
*   **`startpage` styling:** The look and feel is based on the original `startpage` project.
*   **Link naming scheme:** Links can be added in two ways:
    *   `name|url`: The link will be displayed with the given name.
    *   `url`: The application will automatically generate a name from the URL (e.g., `https://www.google.com/` becomes `google.com`).
*   **Import/Export:**
    *   **Export to HTML:** You can export your links to a styled, self-contained HTML file.
    *   **Export to JSON:** You can export your links to a JSON file to back them up or transfer them to another browser.
    *   **Import from JSON:** You can import links from a JSON file. This will overwrite your current links.
*   **Link Deletion:** Easily delete links you no longer need.
*   **Reset to Defaults:** A button to reset your links to the default set.

## How to use

1.  Open `linkpage.html` in your web browser.
2.  **Adding a link:**
    *   Use the form at the top of the page.
    *   In the first input box, enter the link in the format `name|url` or just the `url`.
    *   In the second input box, enter the category for the link.
    *   Click "Add Link".
3.  **Deleting a link:**
    *   Click the "x" next to the link you want to delete.
4.  **Changing the theme:**
    *   Use the dropdown menu to select a theme. Your choice is automatically saved.
5.  **Exporting/Importing:**
    *   Use the buttons to export your links to HTML or JSON, or to import links from a JSON file. **Importing will overwrite your current links.**
6.  **Resetting to Defaults:**
    *   Click the "Reset to Defaults" button. You will be asked for confirmation before your links are reset.

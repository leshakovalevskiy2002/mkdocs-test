# Create docs using mkdocs

[MkDocs](https://www.mkdocs.org/) is a fast, simple, and open-source
**static site generator** written in Python that is designed specifically for
building project documentation. Users write their documentation files in plain
**Markdown** and manage the entire website structure through a single **YAML
configuration file**.

## Key Features
 - **Markdown Support**: Documentation source files use standard Markdown
(.md) extensions.
 - **Single Configuration File**: The `mkdocs.yml` file controls
the entire site design, navigation, and plugins.
 - **Built-in Dev Server**: Includes a local live-reloading
preview server `mkdocs serve` that automatically updates your
browser as you save changes.
 - **No Database Required**: It builds completely static HTML
sites that can be hosted anywhere, like GitHub Pages or Amazon S3.
 - **Built-in Search**: Generates a fast, localized client-side
search engine without requiring complex backend setup.
 - **Extensible Ecosystem**: : Supports various third-party 
themes, Markdown extensions, and functional plugins.

## Standard Project Structure

When you create a new project via the command line `mkdocs new my-project`,
it generates a highly streamlined directory layout:

```code
my-project/
├── mkdocs.yml    # The main configuration file
└── docs/         # Folder containing your Markdown documents
    └── index.md  # The homepage of your documentation site
```

## Core Configuration Fields

Within the `mkdocs.yml` file, the following primary keys are most
commonly used to define your site:

 - **`site_name`**: The mandatory title header displayed across your site.
 - **`site_description`**: The global HTML meta tag used by 
search engines to index your pages.
 - **`nav`**: A structured list defining the exact sidebar 
navigation and menu hierarchy.
 - **`theme`**: Dictates the visual skin of your site.

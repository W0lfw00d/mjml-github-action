# MJML GitHub Action

A GitHub Action to compile MJML files to HTML.

This action recursively finds `.mjml` files in the specified input directory, compiles them to HTML, and places them in the output directory, preserving the directory structure.

## Inputs

- `input_dir`
  - **Description**: The directory from where the mjml templates will be imported from.
  - **Default**: `input`

- `output_dir`
  - **Description**: The directory where the html files will be exported to.
  - **Default**: `output`

## Example Usage

```yaml
name: Compile MJML

on:
  push:
    branches:
      - main

jobs:
  compile:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Compile MJML to HTML
        uses: ./ # Uses an action in the root directory
        with:
          input_dir: 'templates'
          output_dir: 'dist'
```

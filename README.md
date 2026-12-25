# PHP Barcode Generator

Generates barcodes in PHP from any text you enter.

## Features

- Generates Code 39 barcodes from the form in `index.php`
- `barcode.php` draws the image and takes `codetype`, `size`, `text` and `print` in the URL
- Separate generator class in `barcode.inc.php`

## Built with

- PHP

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/barcode.git
   ```
3. Start Apache, then open `http://localhost/barcode/`.

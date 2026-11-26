# ING — Somos Arte (2015 microsites)

> **This project is shared ONLY for educational purposes. Its use, direct or derived, for professional or economic purposes is not permitted.**

Three static microsites from the 2015 ING "Somos Arte" art contest: a submission/landing page, an online auction page and a voting page, together with the artwork archive, the original site archives (ZIP) and historical web-server logs. They show a Bootstrap/jQuery front end of that period, MailChimp subscription forms and Apache access-control templates.

For security reasons, some parts of the project may have been edited or removed. No keygens, cracks, serial numbers, private keys/certificates or hard-coded passwords were found, so no files were removed for those reasons. Client emails, public URLs, IP allow-lists and legacy server paths are kept as-is because they are part of the original educational material.

## Requirements / How to run

- Static HTML, CSS and JavaScript; no build step and no package manager.
- Bootstrap 3.x, jQuery 2.1.3 (loaded from Google's CDN), Nivo Lightbox, Owl Carousel, WOW and ZeroClipboard (bundled `ZeroClipboard.swf`) are already included under `DOCS/<site>/assets/` and `javascripts/`.
- Open `DOCS/ING_SomosArte_html_040515/index.html`, `DOCS/ING_SomosArte_subasta4_html/index.html` or `DOCS/ING_SomosArte_votacion_html_120515-2/index.html` directly in a browser; an Internet connection is needed for the CDN scripts, Google Fonts and the MailChimp subscribe endpoint (`dusbee.us8.list-manage.com`).
- To reproduce the original deployment, use Apache with `mod_rewrite` and adapt `DOCS/htaccess_root`, `DOCS/htaccess_cerrado` or `DOCS/htaccess_trabajo` as `.htaccess` (the `Allow from` rules list the historical office/maintenance IPs).
- `DOCS/OBRAS/` contains the submitted artworks (JPEG/PDF) and the finalist lists; `error_server/` contains access/error logs and maintenance notices from the old host. The matching site ZIPs in `DOCS/` are the original 2015 archives.

## Large files

Every individual file in this project is below 100 MB, so no multimedia ZIP was prepared and no GitHub Release asset is required.

## Disclaimer

The software is provided "as is", without warranty of any kind. No liability is accepted for any errors or damages resulting from its use.

> **AI training**: the use of the content of this repository (code, assets, documentation) to train or fine-tune machine learning models or AI systems is expressly **not permitted**. All of the repository is licensed under CC-BY-NC-4.0 (see the `LICENSE` file).

---

# ING — Somos Arte (micrositios de 2015)

> **Este proyecto se comparte SOLO con valor educativo. No está permitido su uso (directo o derivado) para fines profesionales o económicos.**

Tres micrositos estáticos del concurso de arte «Somos Arte» de ING (2015): una página de presentación/inscripción, una de subasta online y una de votación, junto con el archivo de obras, los ZIP originales de los sitios y logs históricos del servidor web. Muestran un front end de la época basado en Bootstrap/jQuery, formularios de suscripción a MailChimp y plantillas de control de acceso de Apache.

Por motivos de seguridad, es posible que algunas partes se encuentren editadas o eliminadas. No se encontraron keygens, cracks, números de serie, claves privadas/certificados ni contraseñas incrustadas, por lo que no se eliminó ningún archivo por esos motivos. Los correos del cliente, las URLs públicas, las listas de IPs y las rutas antiguas del servidor se conservan tal cual por formar parte del material educativo original.

## Requisitos / Cómo ejecutar

- HTML, CSS y JavaScript estáticos; sin pasos de compilación ni gestor de paquetes.
- Bootstrap 3.x, jQuery 2.1.3 (cargado desde la CDN de Google), Nivo Lightbox, Owl Carousel, WOW y ZeroClipboard (con su `ZeroClipboard.swf`) ya están incluidos en `DOCS/<sitio>/assets/` y `javascripts/`.
- Abre directamente en un navegador `DOCS/ING_SomosArte_html_040515/index.html`, `DOCS/ING_SomosArte_subasta4_html/index.html` o `DOCS/ING_SomosArte_votacion_html_120515-2/index.html`; se necesita conexión a Internet para los scripts de la CDN, Google Fonts y el endpoint de MailChimp (`dusbee.us8.list-manage.com`).
- Para reproducir el despliegue original, usa Apache con `mod_rewrite` y adapta `DOCS/htaccess_root`, `DOCS/htaccess_cerrado` o `DOCS/htaccess_trabajo` como `.htaccess` (las reglas `Allow from` enumeran las IPs históricas de oficina y mantenimiento).
- `DOCS/OBRAS/` contiene las obras presentadas (JPEG/PDF) y las listas de finalistas; `error_server/` contiene logs de acceso/errores y avisos de mantenimiento del servidor antiguo. Los ZIP de `DOCS/` son los archivos originales de 2015.

## Archivos grandes

Todos los archivos individuales del proyecto tienen menos de 100 MB, por lo que no se preparó ningún ZIP multimedia ni se requiere ningún asset de Release en GitHub.

## Aviso

El software se proporciona «tal cual», sin ningún tipo de garantía. No se acepta responsabilidad alguna por los errores o daños que puedan producir como consecuencia de su uso.

> **Entrenamiento de IA**: no se permite expresamente el uso del contenido de este repositorio (código, recursos, documentación) para entrenar o ajustar (*fine-tune*) modelos de aprendizaje automático o sistemas de IA. Todo el repositorio se publica con licencia CC-BY-NC-4.0 (ver el archivo `LICENSE`).

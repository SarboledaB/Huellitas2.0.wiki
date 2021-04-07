# Programming rules

This section the team was define the programming rules over we worked the project based on other programming style guides.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

## 1. Controllers

- Files MUST use only `<?php` and `<?=` tags.

- MUST NOT echo a controller.

## 2. Rutes

- Each route MUST have related to a function of a controller.

- Each route MUST be defined in a single line.

- the route SHOULD NOT perform a data query or process.

## 3. Views

- The view MUST NOT generate a new database query

- Every view MUST extend from the master layout.

- All views MUST be Blade.

- MUST NOT open and close php within views.

## 4. Models

- MUST define validations in models.

- MUST define get and set methods in models. 

## 6. Others

- must have a standard style with other developers


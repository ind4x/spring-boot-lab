# Product Management Angular Client

Angular `21` frontend for the full-stack product management lab, styled with Bootstrap 5 and Bootstrap Icons. It consumes the Spring Boot REST API at `http://localhost:8080/api/products` to list and delete products.

## Key Pieces

- **`ProductService`**: Wraps `HttpClient` calls (`GET /api/products` and `DELETE /api/products/{id}`).
- **`Products` component**: Loads products on `ngOnInit`, triggers change detection after async updates, and handles confirmed deletions.
- **Template**: Uses Angular control-flow syntax (`@if`, `@for`) to render the product table, selection indicator, and delete action.

## Development

Requires Node.js, `npm`, and the Spring Boot backend running on `http://localhost:8080`.

```bash
npm install
ng serve
```

Open `http://localhost:4200/`. Run unit tests (Vitest) with `ng test` or build with `ng build`.

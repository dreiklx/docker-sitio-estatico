# Sitio estático con Docker

Sitio servido con nginx en un contenedor.

```bash
docker build -t sitio .
docker run -p 8080:80 sitio
```

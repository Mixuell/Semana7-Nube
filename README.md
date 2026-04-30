# Laboratorio Resuelto: Login + CRUD + Balanceo

Este proyecto implementa:

- API con `Login` y `CRUD` (`FastAPI`)
- Base de datos `PostgreSQL`
- 3 backends (`api1`, `api2`, `api3`)
- Balanceador local `Nginx` (Round Robin)

## Base de datos usada

- **Local:** PostgreSQL en Docker (`db`)
- **AWS recomendado:** RDS PostgreSQL (opcional).  
  Para cumplir estrictamente la guia de tu PDF, la Parte B puede hacerse sin RDS, usando solo Apache en EC2.

## 1) Levantar Parte A (local)

Requisito: Docker Desktop encendido.

```bash
docker compose up --build -d
```

Verifica balanceo:

```bash
for i in {1..9}; do curl -s http://localhost:8080/; done
```

Debes ver respuestas alternadas de `Backend 1`, `Backend 2`, `Backend 3`.

## 2) Probar Login + CRUD

### Registrar usuario

```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"email":"demo@lab.com","password":"123456"}'
```

### Login

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/login \
  -H "Content-Type: application/json" \
  -d '{"email":"demo@lab.com","password":"123456"}' | jq -r .access_token)
echo $TOKEN
```

### Crear item

```bash
curl -X POST http://localhost:8080/items \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Tarea 1","description":"CRUD funcionando"}'
```

### Listar items

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/items
```

## 3) Cambiar algoritmo Nginx

Edita `nginx/nginx.conf` en el bloque `upstream backend_pool`.

### Least Connections

```nginx
upstream backend_pool {
  least_conn;
  server api1:8000;
  server api2:8000;
  server api3:8000;
}
```

### IP Hash

```nginx
upstream backend_pool {
  ip_hash;
  server api1:8000;
  server api2:8000;
  server api3:8000;
}
```

### Pesos

```nginx
upstream backend_pool {
  server api1:8000 weight=5;
  server api2:8000 weight=3;
  server api3:8000 weight=2;
}
```

Aplicar cambios:

```bash
docker compose restart nginx
```

## 4) Ejercicios del PDF (local)

### Ejercicio 1 (pesos 5/3/2)

```bash
for i in {1..100}; do curl -s http://localhost:8080/; done | sort | uniq -c
```

### Ejercicio 2 (health checks pasivos)

En `upstream`:

```nginx
upstream backend_pool {
  server api1:8000 max_fails=2 fail_timeout=15s;
  server api2:8000 max_fails=2 fail_timeout=15s;
  server api3:8000 max_fails=2 fail_timeout=15s;
}
```

Detener backend 2:

```bash
docker stop backend_2
for i in {1..20}; do curl -s http://localhost:8080/; done
docker start backend_2
```

### Ejercicio 3 (carga)

Si usas Ubuntu/WSL:

```bash
sudo apt install apache2-utils -y
ab -n 1000 -c 50 http://localhost:8000/
ab -n 1000 -c 50 http://localhost:8080/
```

## 5) Parte B AWS (obligatoria segun tu enunciado)

Debes hacer en consola AWS:

1. VPC `vpc-lab-lb` con 2 subredes publicas.
2. Security Group `sg-web-lab` (80 abierto, 22 solo tu IP).
3. 2 instancias EC2 (`web-server-1`, `web-server-2`) con Apache y User Data del PDF.
4. Target Group `tg-lab-web` con health check `/`.
5. ALB `alb-lab-web`, listener HTTP:80 -> `tg-lab-web`.
6. Validar alternancia por DNS del ALB y prueba de falla (detener una instancia).

## 6) Apagar todo local

```bash
docker compose down
```

Para borrar tambien volument de postgres:

```bash
docker compose down -v
```

# Gestor de recetas y planificación de comidas

## Recursos a utilizar
- Registro + login + Spring Security
- API REST
- Test unitarios e integración
- PostgreSQL + Docker
- Arquitectura por capas en Spring
- Angular con componentes, routing, services, pipes, DI y Signals
- Comunicación Angular <-> API REST
- Roles/permisos
- CRUDs y relaciones entre entidades

---

### ¿Que podré hacer aquí?
- User sin registrar
    - Consultar recetas
    - Buscar y filtrar

- User registrado
    - Crear mis propias recetas
    - Consultar recetas
    - Buscar y filtrar
    - Añadir recetas a favoritos
    - Planificar qué va a cocinar cada día  //Opcional
    - Generar una lista de la compra a partir de la planificación   //Opcional
    - Consultar su historial

---

### Planificación de trabajo
### Workflow de proyecto

Angular Component > Angular Service > API REST > Filtros de seguridad (Spring Security) > Controller > Service > Repository > PostgreSQL

Tener en cuenta mappers/, dtos/, intentar usar interfaces globales e inyección de dependencias desde constructores

- Angular Component → Interfaz con la que interactúa el usuario: formulario, listado de recetas, detalle, etc.
- Angular Service → Se encarga de comunicarse con el backend mediante HttpClient.
- HTTP / API REST → Petición HTTP entre Angular y Spring.
- Spring Security → Comprueba autenticación y permisos.
- Controller → Recibe la petición y la dirige al servicio correspondiente.
- Service → Ejecuta la lógica de negocio.
- Repository → Accede a los datos.
- PostgreSQL → Almacena los datos.

## PRIORIDAD DE CONSTRUCCIÓN
Configurar Docker y PostgreSQL, crear las entities.. variables de entorno 

Elementos:
- Usuarios
    - Independiente, pero es prioritario para historia de usuario
- Recetas
    - NO pueden existir si no hay ingredientes
    - Puede existir sin Categorias
- Ingredientes
    - Independiente
- Categorias
    - Puede existir sin recetas

- Planificador de comidas
    - No puede existir sin recetas



Ingredientes > Recetas > Categorias > Usuarios > CRUD Recetas

 

### BACKEND
**Spring Security:**
- Usuario normal:
    - Ver recetas públicas
    - Crear recetas
    - Modificar sus recetas
    - Eliminar sus recetas
    - Añadir a favoritos
    - gestionar su planificacion //Opcional

- Administrador:
    - Gestionar usuarios
    - Gestionar categorías
    - Gestionar ingredientes
    - Eliminar cualquier receta

USER
 ├── GET    /api/recipes
 ├── POST   /api/recipes
 ├── PUT    /api/recipes/{id}
 ├── DELETE /api/recipes/{id}
 ├── GET    /api/favorites
 └── POST   /api/meal-plans

ADMIN
 ├── DELETE /api/users/{id}
 ├── POST   /api/categories
 └── DELETE /api/recipes/{id}

---

### API REST
**Auth**
POST    /api/auth/register
POST    /api/auth/login

**Recipes**
GET     /api/recipes
GET     /api/recipes/{id}
POST    /api/recipes
PUT     /api/recipes/{id}
DELETE  /api/recipes/{id}

**Favourites**
GET     /api/favourites
POST    /api/favourites/{recipeId}
DELETE  /api/favourites/{recipeId}

**Categories**
GET /api/categories
POST /api/categories                //ADMIN
DELETE /api/categories/{id}         //ADMIN

**Ingredientes**
GET    /api/ingredients
POST   /api/ingredients             //ADMIN
DELETE /api/ingredients/{id}        //ADMIN

Opcional: **Planificacion**
GET    /api/meal-plans
GET    /api/meal-plans?from=2026-09-01&to=2026-09-07
POST   /api/meal-plans
PUT    /api/meal-plans/{id}
DELETE /api/meal-plans/{id}


Para los DTOs de respuesta, usar construcción builder si hay muchos argumentos para el constructor y Lombok
---

### FRONTEND
**Páginas**
/login
/register

/recipes
/recipes/:id
/recipes/new
/recipes/:id/edit

/favourites

/meal-plan

/shopping-list

/profile

/admin
/admin/users
/admin/categories

---

Componentes: atómicos y reutilizables
Signals
Servicios atómicos
Interceptor + Guard para asegurar end-points y Admin Guard para evitar /admin a usuarios normales





### BASE DE DATOS 
Tables / Entidades
1.  users_validation
    - id
    - name
    - password
    - email

2. users_ details
    - users_id PK FK
    - surnames
    - avatar
    - created_at
    - users_rol FK

3. users_role
    - id
    - name

3. recipe
    - id
    - title
    - description
    - instructions
    - preparation_time
    - servings  // Raciones
    - image_url
    - user_id
    - created_at

4. ingredient
    - id
    - name

5. category
    - id
    - name

6. meal_type     // Breakfast, Lunch, Dinner, Snack
    - id
    - name

Opcional:
- planned_meals
    - id
    - user_id
    - date
    - meal_type
    - recipe_id



Tablas intermedias:
**DB_Tree**
```
USERS_VALIDATION
        │
        ├──────────── 1:1 ──────── USERS_DETAILS
        │
        ├──────────── N:1 ──────── USERS_ROLE
        │
        ├──────────── 1:N ──────── RECIPE
        │                              │
        │                              ├──── N:N ──── INGREDIENT
        │                              │       │
        │                              │       └── RECIPE_INGREDIENT
        │                              │
        │                              └──── N:N ──── CATEGORY
        │                                      │
        │                                      └── RECIPE_CATEGORY
        │
        ├──────────── N:N ──────── RECIPE
        │                  │
        │                  └── FAVORITE
        │
        └──────────── 1:N ──────── PLANNED_MEALS
                                      │
                                      ├──── N:1 ──── MEAL_TYPE
                                      │
                                      └──── N:1 ──── RECIPE
```

- User ----> FAVOURITE <---- Recipe
    - user_id
    - recipe_id
    - created_at
- Recipe ----> RECIPE_INGREDIENT <---- Ingredient
    - recipe_id
    - ingredient-id
    - quantity
    - unit
- Recipe ----> RECIPE_CATEGORY <---- Category
    - category_id
    - recipe_id

<!-- - User ----> MEAL_PLAN <---- Recipe //Opcional
    - -->

### Modelo Entidad-Relacion

USERS_VALIDATION 1:1 USERS_DETAILS
USERS_DETAILS N:1 USERS_ROLE

RECIPE 1:N INGREDIENT_RECIPE N:1 INGREDIENT
RECIPE 1:N CATEGORY_RECIPE N:1 CATEGORY

USER_DETAILS 1:N FAVOURITE N:1 RECIPES
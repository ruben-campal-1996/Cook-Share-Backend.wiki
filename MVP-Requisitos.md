# Planificación MvP

La ruta de usuario será la de registro de usuario, una vez registrado podremos navegar por las recetas y añadirlas a favorito. En la pestaña favorito, podrá crear recetas personales a nivel local y darle la opción de subirlas al registro público pasando por la aprobación de un administrador

## Base de datos (esquema actual definido por Flyway)

Relaciones principales implementadas en las migraciones:

- USERS_AUTH 1:0..1 USERS_DETAILS
- USERS_ROLE 1:N USERS_DETAILS
- USERS_DETAILS 1:N RECIPE

- RECIPE_STATUS 1:N RECIPE
- RECIPE 1:N FAVOURITE N:1 USERS_DETAILS
- RECIPE 1:N CATEGORY_RECIPE N:1 CATEGORIES
- RECIPE 1:N INGREDIENT_RECIPE N:1 INGREDIENTS
- UNIT_TYPE 1:N INGREDIENT_RECIPE 
- RECIPE 1:N RECIPE_RATING N:1 USERS_DETAILS


---

### USERS_AUTH

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- email VARCHAR(100) NOT NULL UNIQUE
- password_hash TEXT NOT NULL
- change_password boolean NOT NULL DEFAULT false,
- created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
- deleted_at TIMESTAMP NULL

### USERS_ROLE

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- name VARCHAR(20) UNIQUE NOT NULL

### USERS_DETAILS

- user_id INTEGER PK FK -> users_auth(id)
- nickname VARCHAR(60) NOT NULL UNIQUE
- avatar_url TEXT NULL
- role_id INTEGER NOT NULL FK -> users_role(id)
- updated_at TIMESTAMP NULL

### CATEGORIES

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- name VARCHAR(50) NOT NULL UNIQUE

### INGREDIENTS

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- name VARCHAR(60) UNIQUE NOT NULL
- description TEXT NULL
- image_url TEXT NOT NULL
- calories_per_100g NUMERIC(5,2) NULL

### UNIT_TYPE

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- name VARCHAR(50) UNIQUE NOT NULL
- symbol VARCHAR(20) UNIQUE NOT NULL

### RECIPE_STATUS

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- name VARCHAR(50) UNIQUE NOT NULL

### RECIPE

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- name VARCHAR(155) NOT NULL
- description TEXT NULL
- instructions TEXT NULL
- image_url TEXT NOT NULL
- servings INTEGER NOT NULL
- author_id INTEGER NOT NULL FK -> users_details(user_id)
- status_id INTEGER NOT NULL FK -> recipe_status(id)
- total_calories INTEGER NULL
- calories_per_serving INTEGER NULL
- created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
- updated_at TIMESTAMP NOT NULL
- published_at TIMESTAMP NULL
- reviewed_at TIMESTAMP NULL
- reviewed_by INTEGER NULL FK -> users_details(user_id)

### FAVOURITE

- id_recipe INTEGER NOT NULL FK -> recipe(id) ON DELETE CASCADE
- id_user INTEGER NOT NULL FK -> users_details(user_id)
- PRIMARY KEY (id_recipe, id_user)

### CATEGORY_RECIPE

- id_category INTEGER NOT NULL FK -> categories(id)
- id_recipe INTEGER NOT NULL FK -> recipe(id) ON DELETE CASCADE
- PRIMARY KEY (id_category, id_recipe)

### INGREDIENT_RECIPE

- id_recipe INTEGER NOT NULL FK -> recipe(id) ON DELETE CASCADE
- id_ingredient INTEGER NOT NULL FK -> ingredients(id)
- quantity INTEGER NOT NULL
- unit_id INTEGER NOT NULL FK -> unit_type(id)
- PRIMARY KEY (id_recipe, id_ingredient)

### RECIPE_RATING

- id INTEGER PK GENERATED ALWAYS AS IDENTITY
- recipe_id INTEGER NOT NULL FK -> recipe(id) ON DELETE CASCADE
- user_id INTEGER NOT NULL FK -> users_details(user_id) ON DELETE CASCADE
- score SMALLINT NOT NULL CHECK (score BETWEEN 0 AND 10)
- created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
- UNIQUE (recipe_id, user_id)

---

## Diagrama patas de gallo

```mermaid
erDiagram
    USERS_AUTH {
        INTEGER id PK
        VARCHAR_150 email UK
        TEXT password_hash
        BOOLEAN change_password
        TIMESTAMP created_at
        TIMESTAMP deleted_at
    }

    USERS_ROLE {
        INTEGER id PK
        VARCHAR_20 name UK
    }

    USERS_DETAILS {
        INTEGER user_id PK, FK
        VARCHAR_60 nickname UK
        TEXT avatar_url
        INTEGER role_id FK
        TIMESTAMP updated_at
    }

    CATEGORIES {
        INTEGER id PK
        VARCHAR_50 name UK
    }

    INGREDIENTS {
        INTEGER id PK
        VARCHAR_60 name UK
        TEXT description
        TEXT image_url
        INTEGER calories_per_100g
    }

    UNIT_TYPE {
        INTEGER id PK
        VARCHAR_50 name UK
        VARCHAR_20 symbol UK
    }

    RECIPE_STATUS {
        INTEGER id PK
        VARCHAR_50 name UK
    }

    RECIPE {
        INTEGER id PK
        VARCHAR_155 name
        TEXT description
        TEXT instructions
        TEXT image_url
        INTEGER servings
        INTEGER author_id FK
        INTEGER status_id FK
        INTEGER total_calories
        INTEGER calories_per_serving
        TIMESTAMP created_at
        BOOLEAN status
        TIMESTAMP updated_at
        TIMESTAMP published_at
        TIMESTAMP reviewed_at
        INTEGER reviewed_by FK
    }

    FAVOURITE {
        INTEGER id_recipe PK, FK
        INTEGER id_user PK, FK
    }

    CATEGORY_RECIPE {
        INTEGER id_category PK, FK
        INTEGER id_recipe PK, FK
    }

    INGREDIENT_RECIPE {
        INTEGER id_recipe PK, FK
        INTEGER id_ingredient PK, FK
        INTEGER quantity
        INTEGER unit_id FK
    }

    RECIPE_RATING {
        INTEGER id PK
        INTEGER recipe_id FK
        INTEGER user_id FK
        SMALLINT score
        TIMESTAMP created_at
    }

    USERS_AUTH ||--o| USERS_DETAILS : tiene
    USERS_ROLE ||--o{ USERS_DETAILS : asigna

    USERS_DETAILS ||--o{ RECIPE : autor
    USERS_DETAILS o|--o{ RECIPE : revisa
    RECIPE_STATUS ||--o{ RECIPE : clasifica

    RECIPE ||--o{ FAVOURITE : recibe
    USERS_DETAILS ||--o{ FAVOURITE : marca

    CATEGORIES ||--o{ CATEGORY_RECIPE : agrupa
    RECIPE ||--o{ CATEGORY_RECIPE : pertenece

    RECIPE ||--o{ INGREDIENT_RECIPE : contiene
    INGREDIENTS ||--o{ INGREDIENT_RECIPE : se_usa_en
    UNIT_TYPE ||--o{ INGREDIENT_RECIPE : mide

    RECIPE ||--o{ RECIPE_RATING : recibe
    USERS_DETAILS ||--o{ RECIPE_RATING : puntua
```

---

## Interacciones Obligatorias


- Auth
- Ver recetas publicas
- Añadirlas a favoritos
- CRUD recetas
- Calcular calorias de comida
- Publicar recetas / Validación de un admin

## Dependencias

#### API y persistencia

- Spring Web [X]
- Spring Data JPA [X]
- PostgreSQL Driver [X]
- Flyway [X]

#### Seguridad y autenticación

- Spring Security [X]
- OAuth2 Resource Server [X]
- JJWT 0.13.0 [X]

#### Validación y documentación

- Spring Validation [X]
- Springdoc OpenAPI [X]

#### Utilidades y mapeo

- Lombok [X]
- MapStruct [X]

#### Pruebas y calidad

- Spring Boot Test [X]
- Testcontainers [X]
- JaCoCo [X]
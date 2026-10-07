# Planificación Backend

## ¿Que quiero hacer?
Una aplicación para ver y añadir recetas tanto para ti, como publicarlas en la página, también se podrá planificar comidas.

- Registrar usuarios
- Detalles cuenta usuario
- Visualizar Recetas públicas
- CRUD Recetas
- Calcular calorias por comida
- Añadir suscripción premium
- Planificador comidas semana

## Base de datos

USERS_AUTH 1:1 USERS_DETAILS
USERS_DETAILS N:1 USER_ROLE

USER_DETAILS 1:N FAVOURITE N:1 RECIPES
USER_DETAILS 1:N RECIPE
RECIPE N:1 RECIPE_STATUS

RECIPE 1:N INGREDIENT_RECIPE N:1 INGREDIENT
RECIPE 1:N CATEGORY_RECIPE N:1 CATEGORY


## API REST

## Historias de Usuario

## Endpoints de Servicio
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


# Arranque Docker

## Pasos a seguir

1. Asegúrate de tener Docker Desktop instalado
2. Como ya tenemos un fichero de configuración en el proyecto (docker-compose.yaml) no necesitamos tocar nada mas respecto a docker.
3. Crea un fichero `.env` y añaque aquí las variables de entorno
```
DATABASE_USERNAME=escribe-aqui-tu-usuario
DATABASE_PASSWORD=escribe-aqui-tu-contraseña
```

## Arrancar y Cerrar Contenedor

```bash
docker compose up -d  # Para arrancar
docker compose down # Para detener
```

**NOTA:** La base de datos se gestiona con migraciones con la dependencia Flyway, hasta no tener las migraciones estables, podemos usar `docker compose down -v para detener y borrar los datos.`

### Workflow para migraciones
Dejo presente el workflow de trabajo que he seguido para crear las migraciones iniciales del proyecto:

1. Creo migraciones
2. docker compose up -d
3. Arranco la app Spring Boot (Flyway aplica migraciones)
4. Verifico datos en base de datos
5. Al día siguiente, necesito editar una migración ya existente
6. docker compose down -v
7. Edito la migración
8. docker compose up -d
9. Arranco la app Spring Boot de nuevo (Flyway la aplica desde cero, ya editada)

Seguir esta metodología me ahorro el tener que crear migraciones nuevas por encima en caso de edición.

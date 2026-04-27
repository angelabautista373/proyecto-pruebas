# Recuperación de errores en Git

## Error simulado

Se creó un archivo llamado `errores.sh` y posteriormente se eliminó accidentalmente, realizando un commit de dicho borrado.

## Pasos realizados

1. Creación del archivo:
```bash
touch errores.sh
git add errores.sh
git commit -m "Añadido errores.sh"

# Python GitHub Actions Template

Repositorio plantilla para subir un proyecto de desarrollo en Python con **dos workflows** de GitHub Actions:

1. **build-and-test**: matrix build (ubuntu-latest, macos-latest) que ejecuta `pytest`.
2. **deploy**: workflow independiente (manual / tag trigger) que genera un _release_ y sube al menos un asset descargable (.whl).

Contenido del repositorio preparado para publicar en GitHub y ejecutar los workflows automáticamente.

_Instructions to create a public repository and push locally are included below._

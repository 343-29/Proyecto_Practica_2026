\# Proyecto Práctica 2026

\*\*Institución:\*\* IES7  

\*\*Año:\*\* 2026  

\*\*Autor:\*\* Veronica Cuellar 

\*\*Email:\*\* verocuella343@gmail.com  

\*\*GitHub User:\*\* 343-29

## Profesores: 

Segunda actualización del proyecto para el TP1.



\## Definición del problema

El proyecto busca organizar el flujo de trabajo de desarrollo utilizando herramientas de control de versiones para asegurar la integridad del código.



\## Objetivo General

Implementar un repositorio Git para la gestión eficiente de documentos y código fuente.



\## Objetivos Específicos

\* Configurar correctamente el entorno local de Git.

\* Vincular el repositorio local con un servidor remoto en GitHub.

\* Mantener un historial de cambios claro mediante mensajes de commit descriptivos.



\## Beneficiarios

Estudiantes y docentes de la institución IES7.



\## Alcance del proyecto

Este proyecto abarca la configuración inicial, creación de archivos Markdown y sincronización con la nube.

## Cronograma de actividades
## Estudio de factibilidad
- Técnica Git Bash Python
- Económica software gratuito
- Operativa es facil de hacer y de manejar
## Requerimientos Funcionales
- Requisitos generales tener una computadora, acceso a internet, tener cuenta de GitHub y tener instalado Git
- Requisitos funcionales Permite crear un repositorio local, subir archivos a GitHub. registrar cambios mediante commits, sincronizar repositorio local con remoto y mantener historial de versiones

## Script de Cálculo de Edad
Se desarrolló un script en Python para calcular la edad automáticamente.

### Cómo ejecutarlo:
1. Asegúrate de tener Python instalado.
2. Abre la terminal en esta carpeta.
3. Ejecuta el comando: `python edad.py`

[Click aquí para ver el script](./edad.py)

## Diseño del proyecto
El proyecto fue organizado utilizando una estructura simple de archivos y carpetas para facilitar el manejo del repositorio en GitHub.  
Se utilizó un archivo README.md para documentar la información del proyecto y un script en Python para el cálculo automático de edad.  

## Modelo de datos

### Datos de entrada
- Año de nacimiento ingresado por el usuario.
- Archivos agregados al repositorio Git.

### Datos internos
- Calculo automatico de la edad.
- Registro de cambios realizados mediante commits.

### Datos de salida
- Edad calculada mostrada en pantalla.
- Historial de versiones almacenado en GitHub.

## Base de datos
Este proyecto no utiliza una base de datos, ya que se basa en archivos locales y control de versiones mediante Git y GitHub.

## Dependencias
- Python
- Git
- Git Bash
- Cuenta de GitHub
- Conexion a Internet

## Software (herramientas)
- Git
- GitHub
- Visual Studio Code
- Python

## Procedimientos de instalacion
1. Instalar Git en la computadora.
2. Crear una cuenta en GitHub.
3. Instalar Python.
4. Instalar Visual Studio Code.
5. Clonar o crear el repositorio del proyecto.
6. Ejecutar Git Bash dentro de la carpeta del proyecto.

## Procedimientos de testing
1. Ejecutar el script edad.py.
2. Ingresar un año de nacimiento.
3. Verificar que la edad calculada sea correcta.
4. Comprobar que los cambios realizados se reflejen en GitHub mediante git push.
5. Verificar el historial de cambios usando git log.

## Comando git branch -D

El comando `git branch -D` se utiliza para eliminar una rama de Git de manera forzada.

### Sintaxis

```bash
git branch -D nombre-rama

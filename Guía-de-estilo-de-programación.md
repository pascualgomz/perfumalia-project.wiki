# Guía de estilo de programación

##  **1. Nombres Significativos**

Utiliza nombres descriptivos y significativos para clases, métodos, variables y archivos. Esto facilita la comprensión del código por parte de otros miembros del equipo.

##  **2. Estructura del Proyecto**

Sigue la estructura de directorios recomendada por Django para organizar tu proyecto. Separa las aplicaciones en módulos dentro de la carpeta apps y almacena los archivos de plantilla HTML en la carpeta templates.

## **3. Vistas Simples**

Mantén las vistas simples y concisas. Utiliza funciones de vista basadas en clases (CBV) cuando sea apropiado y divide las vistas en funciones/métodos más pequeños para mejorar la legibilidad.

## **4. Modelos Robustos**

Sigue el principio de **Fat models, thin views**: Mantén la lógica de negocio en los modelos y utiliza nombres de modelos descriptivos y coherentes.

## **5. Plantillas Limpias**

Utiliza plantillas heredadas para evitar la duplicación de código y mantén las plantillas limpias y bien estructuradas. Utiliza etiquetas y filtros de plantilla de manera eficiente.

## **6. Formularios Validados**

Utiliza Django forms para validar y procesar datos de entrada del usuario. Personaliza los formularios según sea necesario y valida los datos tanto en el lado del cliente como en el servidor.

## **7. Manejo de Errores**

Maneja los errores de manera adecuada en las vistas y formularios. Utiliza excepciones personalizadas cuando sea necesario para capturar y manejar errores específicos de la aplicación.

## **8. Seguridad Primero**

Implementa medidas de seguridad recomendadas, como protección CSRF, seguridad de sesiones y configuración adecuada de permisos de acceso.

## **9. Documentación Clara**

Documenta el código de manera clara y concisa utilizando comentarios descriptivos y proporciona docstrings para funciones y métodos.

## **10. Pruebas Automatizadas**

Escribe pruebas unitarias y de integración para cada funcionalidad importante de la aplicación y utiliza herramientas como pytest para automatizar las pruebas y garantizar la estabilidad del código.
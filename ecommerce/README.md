# Backend E-commerce

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![H2](https://img.shields.io/badge/H2-596D78?style=for-the-badge&logo=h2&logoColor=white)

Proyecto backend para una tienda en línea, desarrollado con Spring Boot y Maven.

## Requisitos
- Java JDK 17 o superior.
- Apache Maven.

## Instalación y Ejecución

1.  **Construir el proyecto:**
    Navega a la carpeta `ecommerce` y ejecuta el siguiente comando para compilar el proyecto y descargar las dependencias:
    ```bash
    mvn clean install
    ```

2.  **Ejecutar la aplicación:**
    Una vez compilado, puedes iniciar la aplicación con el siguiente comando:
    ```bash
    mvn spring-boot:run
    ```
    La aplicación estará disponible en `http://localhost:8080`.

## Base de Datos

Este proyecto utiliza una base de datos en memoria H2 para facilitar el desarrollo y las pruebas.

- **URL de la Consola H2:** [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
- **JDBC URL:** `jdbc:h2:mem:testdb`
- **Usuario:** `sa`
- **Contraseña:** (dejar en blanco)

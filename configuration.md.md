<!DOCTYPE html>
<html>
<head>
    <title>Конфигурация</title>
</head>
<body>
    <h1>Конфигурация</h1>

    <p>Конфигурация приложения производится через <code>application.properties</code>.</p>

    <pre>
        spring.datasource.url=jdbc:postgresql://localhost:5432/yourdb
        spring.datasource.username=youruser
        spring.datasource.password=yourpassword
        spring.jpa.hibernate.ddl-auto=update
        spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
        spring.application.name=fintech-recommendation-service
        build.version=1.0
    </pre>

    <a href="README.md">Вернуться к содержанию</a>
</body>
</html>
# Decisiones de diseño

1. La réplica se levantó en la suscripción propia con naming `tipo-pede-freddy-dev-cus-NNN`.
2. Azure SQL se usa solo como fuente 1; las fuentes 2–8 llegan como archivos a `bronze/landing/`.
3. ADF parametriza la fecha y copia la fuente 1 con Lookup → ForEach → Copy.
4. Databricks usa Unity Catalog `pede_dev` y separa bronce, plata y oro con notebooks encadenados en un job.
5. Clics y logs se ingestan con Auto Loader en un job horario aparte, que queda pausado.
6. La contraseña de SQL vive solo en Key Vault y ADF la referencia como `AzureKeyVaultSecret`.
7. Extensión E1 implementada: novena tabla de oro `pede_dev.gold.rendimiento_tiendas`; responde "¿Qué tiendas físicas concentran la facturación?" usando `ventas_diarias`.
8. Los identificadores sensibles de `scope.json` se anonimizaron con prefijo `111` antes de publicar el repo.

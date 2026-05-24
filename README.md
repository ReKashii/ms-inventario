### 📂 Estructura de Código                                                                                                                                                      
                                                                                                                                                                                                    
 ms-inventario/src/main/java/cl/bookpointchile/inventario :                                                         
                                                                                                                                                                                                    
    ms-inventario/                                                                                                                                                                                  
    ├── pom.xml                                     # Configuración de dependencias (Lombok, Validation, JPA)                                                                                       
    └── src/                                                                                                                                                                                        
        └── main/                                                                                                                                                                                   
            ├── java/                                                                                                                                                                               
            │   └── cl/                                                                                                                                                                             
            │       └── bookpointchile/                                                                                                                                                             
            │           └── inventario/                                                                                                                                                             
            │               ├── config/                                                                                                                                                             
            │               │   └── DataInitializer.java  # Carga de datos iniciales en BD (Sucursales y Stock)                                                                                     
            │               ├── controller/                                                                                                                                                         
            │               │   └── InventarioController.java # Endpoints REST de inventario, ajustes y traslados                                                                                   
            │               ├── dto/                                                                                                                                                                
            │               │   ├── AjusteStockRequestDTO.java  # Validaciones JSR 380 para auditorías                                                                                              
            │               │   ├── TrasladoStockRequestDTO.java # Validaciones JSR 380 para despachos                                                                                              
            │               │   ├── InventarioResponseDTO.java  # DTO con banderas de alertas de stock mínimo                                                                                       
            │               │   ├── SucursalResponseDTO.java    # Representación de sucursales                                                                                                      
            │               │   └── StockResponseDTO.java       # Integración con ms-ventas                                                                                                         
            │               ├── exception/                                                                                                                                                          
            │               │   ├── ResourceNotFoundException.java                                                                                                                                  
            │               │   ├── StockInsuficienteException.java                                                                                                                                 
            │               │   ├── SucursalNoEncontradaException.java                                                                                                                              
            │               │   ├── ErrorResponse.java          # Estructura JSON para errores                                                                                                      
            │               │   └── GlobalExceptionHandler.java  # @RestControllerAdvice interceptor                                                                                                
            │               ├── model/                                                                                                                                                              
            │               │   ├── Sucursal.java               # Entidad física (Concepción, Temuco, La Serena)                                                                                    
            │               │   └── Inventario.java             # Entidad de stock con restricción única                                                                                            
            │               ├── repository/                                                                                                                                                         
            │               │   ├── SucursalRepository.java                                                                                                                                         
            │               │   └── InventarioRepository.java   # JPA queries optimizadas                                                                                                           
            │               ├── service/                                                                                                                                                            
            │               │   ├── InventarioService.java                                                                                                                                          
            │               │   └── InventarioServiceImpl.java  # Lógica de negocio y logs de trazabilidad                                                                                          
            │               └── InventarioApplication.java      # Bootstrap de la aplicación Spring Boot                                                                                            
            └── resources/                                                                                                                                                                          
                └── application.yml/properties              # Configuración local de base de datos y puertos                                                                                        
  ──────                                                                                                                                                                                            
  ### 🛠️ Decisiones de Diseño e Implementación Senior                                                                                                                                                
                                                                                                                                                                                                    
  1. Garantía de Integridad en Persistencia (Base de Datos):                                                                                                                                        
      • Inventario.java cuenta con una restricción única a nivel base de datos ( UniqueConstraint ) sobre la tupla  (producto_id, sucursal_id) . Esto previene de forma estricta que un mismo        
      producto tenga dos stocks separados en la misma sucursal física.                                                                                                                              
      • La relación con la entidad Sucursal.java está parametrizada con carga perezosa ( FetchType.LAZY ) para optimizar el rendimiento.                                                           
  2. Evitar el problema de consultas N+1:                                                                                                                                                           
      • En InventarioRepository.java, la consulta para buscar alertas de stock mínimo utiliza un  JOIN FETCH  explícito ( SELECT i FROM Inventario i JOIN FETCH i.sucursal WHERE i.cantidad <=
i.stockMinimo ),
      lo que recupera los datos de la sucursal en un único viaje de red.                                                                                                                            
  3. Carga Inicial Sembrada (Data Seeder):                                                                                                                                                          
      • He creado DataInitializer.java. Al arrancar el microservicio, si la base de datos está vacía, registrará de forma automática las sucursales de "Bodega Central Concepción", "Sucursal Temuco"
y   
      "Sucursal La Serena" e inyectará stock base de libros (incluyendo alertas de bajo stock y un registro agotado del ID  999  para probar los flujos de fallo en  ms-ventas ).                   
  4. Validación de Negocio en la Capa de Servicio:                                                                                                                                                  
      • InventarioServiceImpl.java implementa las validaciones robustas. Por ejemplo, al trasladar stock o hacer un ajuste físico, se valida que el stock origen tenga suficiente cantidad. Si la
transacción   
      deja el stock por debajo de  0 , se detiene de inmediato, se registra el fallo con  log.error  para auditoría y se lanza una excepción controlada  StockInsuficienteException .               
  5. Excepciones Limpias y Respuestas en Formato JSON:                                                                                                                                              
      • GlobalExceptionHandler.java intercepta todos los errores. Ante fallos de JSR 380 ( MethodArgumentNotValidException ), el interceptor recolecta la lista de campos faltantes y retorna un
código HTTP 400 
      Bad Request formateado de manera limpia para que tu cliente frontend (CSR) pueda dibujarlo en pantalla con facilidad.                                                                         
                                                                                                                                                                                                    
  ──────                                                                                                                                                                                            
  ### ⚙️ Propiedades del Entorno                                                                                                                                                                     
                                                                                                                                                                                                    
  En application.properties se han configurado los siguientes elementos clave:                                                                                                                             
                                                                                                                                                                                                    
  • Puerto:  server.port=8082 , alineándose con la llamada del microservicio  ms-ventas .                                                                                                           
  • Esquema de BD:  bookpoint_inventario .                                                                                                                                                          
  • Logs: Habilitados en nivel  INFO  para el rastreo en consola de los ajustes físicos de auditoría.                                                                                               
  ──────                                                                                                                                                                                            
  ### 🔍 Endpoints REST Diseñados para el Negocio                                                                                                                                                   
                                                                                                                                                                                                    
  •  PUT /api/inventario/ajuste : Utilizado por el Encargado de Bodega tras una auditoría física de estantería.                                                                                     
  •  POST /api/inventario/traslado : Ejecuta despachos seguros entre sucursales (ej. Concepción a Temuco).                                                                                          
  •  GET /api/inventario/alertas : Utilizado por el Jefe de Sucursal para ver qué libros están bajo el límite mínimo de reposición.                                                                 
  •  GET /api/inventario/{sucursalId}/producto/{productoId} : Consulta el stock en una ubicación concreta.                                                                                          
  •  GET /api/inventario/check-stock : Endpoint consumido automáticamente por el cliente Feign de  ms-ventas  antes de facturar una compra.

# Plan Frontend (Android) - PoC gRPC vs API REST (v2)

Este plan detalla la implementación del cliente móvil para comparar REST vs gRPC, integrando aprendizajes de la fase de backend.

## 1. Configuración de Entorno (2h)
*   **Project:** Android Studio, Jetpack Compose, Material 3.
*   **Gradle:** Configurar el plugin `com.google.protobuf` y las dependencias de `grpc-kotlin-stub`, `grpc-okhttp` y `retrofit2`.
*   **Protos:** Copiar `protos/schema.proto` a `app/src/main/proto` y compilar.

## 2. Capa de Red y Métricas (4h)
*   **REST Client:** Retrofit + OkHttp. Implementar un `Interceptor` para leer `response.body()?.contentLength()` o contar bytes del `BufferedSource`.
*   **gRPC Client:** Implementar `DataServiceStub`. 
*   **CONFIGURACIÓN CRÍTICA:** Configurar el `ManagedChannel` con `.maxInboundMessageSize(100 * 1024 * 1024)` para evitar el error `RESOURCE_EXHAUSTED`.

## 3. Lógica de Medición de Rendimiento (4h)
*   **Timer 1 (Round-trip):** Tiempo desde el click hasta que los datos están listos en la UI.
*   **Timer 2 (Deserialization):** Medir específicamente cuánto tarda la librería en convertir el stream de bytes en objetos Kotlin (CPU Impact).
*   **Cálculo de Red:** Comparar el tiempo total vs el tiempo que el servidor reporta en sus logs para estimar la latencia de transporte.

## 4. UI y Validación (4h)
*   **UI:** Campos para IP del servidor, selectores de cantidad de datos (count) y botones de test.
*   **Display:** Mostrar una tabla comparativa en pantalla:
    *   Protocolo (REST vs gRPC)
    *   Tamaño (Bytes recibidos)
    *   Tiempo Total (ms)
    *   Tiempo Deserialización (ms)
*   **Prueba de Fuego:** Ejecutar la prueba contra el contenedor Docker en la misma red y validar que gRPC ahorra aprox. 40% en tamaño y tiempo de CPU.

## 5. Verificación
*   Validar que el dispositivo físico puede alcanzar al servidor (reglas de `cleartextTraffic` en `network_security_config.xml`).

![Logo Sudamericano](IMAGENES/image.png)
# **INFORME INTEGRIDAD DE LOS DATOS**
**Asignatura**: ENTERPRISE NETWORKING, SEGURITY AND AUTOMATIÓN

**Profesor**: Perez Ochoa Joaquin Andres

**Estudiante**: Henry Xavier Vega Munzon 

**Fecha**: 30/11/2026

## Inroducción

La seguridad informática garantiza que la informacion este exactamente como esta, completa y libre de modificaciones. La integridad significa proteger la exactitud y la totalidad de la información con la integridad se garantiza que los datos no se alteren o se pierdan accidentalmente ni de forma maliciosa mientrar se guardan o se trasmiten.


## Concepto de Integridad y Principales Amenazas

La integridad de datos garantiza que la información sea precisa, completa y coherente durante todo su ciclo de vida. Evita alteraciones no autorizadas, pérdidas y corrupción de datos. La integridad asegura que los datos no sean alterados, destruidos o perdidos de forma accidental o maliciosa durante su almacenamiento o transmisión.

### Principales amenazas a la integridad

* **Alteración maliciosa:** La alteración maliciosa ocurre cuando una persona entra a un sistema sin permiso (o abusa de su acceso) para cambiar, falsificar o borrar datos a propósito con el fin de engañar o sacar algún beneficio.
* **Corrupción de datos:** La corrupción de datos ocurre cuando la información se daña o cambia de forma accidental mientras se guarda, se lee o se envía, quedando incompleta, ilegible o inutilizable.
* **Ataque de Hombre en el Medio:** Un ataque de hombre en el medio, también conocido como MitM, pasa cuando un atacante se coloca en secreto entre dos personas que están hablando. El atacante puede ver, tomar o cambiar la información que se envía entre ambos sin que nadie se dé cuenta.

## Funciones Hash Criptográficas

Una función hash criptográfica es una operación matemática. Una función hash criptográfica toma cualquier dato y lo convierte en una cadena única de letras y números de longitud fija. Esa cadena única se llama hash o huella digital.

### Propiedades fundamentales:

1. **Determinista:** Para una misma entrada de datos, la función siempre producirá exactamente el mismo resultado hash, sin importar cuántas veces o en qué dispositivo se ejecute el cálculo.
2. **Irreversible:** Es computacionalmente inviable reconstruir o deducir el contenido original a partir únicamente de su valor hash. No es un cifrado que se pueda "descifrar".
3. **Efecto avalancha:** Cualquier cambio mínimo en los datos de entrada (incluso alterar un solo bit, una coma o una mayúscula) genera un valor hash completamente distinto y sin relación aparente con el anterior.

##  Tabla comparativa de algoritmos: MD5, SHA-1 y SHA-256

| Característica | MD5 | SHA-1 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Longitud del hash** | 128 bits (32 caracteres hex) | 160 bits (40 caracteres hex) | 256 bits (64 caracteres hex) |
| **Velocidad de cálculo** | Muy rápida | Rápida | Moderada / Alta |
| **Estado de seguridad** | **Obsoleto / Inseguro** | **Obsoleto / Inseguro** | **Seguro (Estándar actual)** |

### ¿Por qué MD5 y SHA-1 ya no se consideran seguros?

Ambos algoritmos sufren de **vulnerabilidades de colisión**. Una colisión sucede cuando dos archivos distintos generan el mismo valor hash. Con el poder de cómputo hoy, un atacante puede crear un archivo malicioso que tenga el mismo hash MD5 o SHA-1 que un archivo legítimo, engañando a los sistemas de verificación. Por eso, hoy se exige usar la familia SHA-2, como SHA-256, o SHA-3.

## Checksum, HMAC y Firma Digital

* **Checksum (Suma de verificación):** Checksum es un número que se genera con algoritmos simples, por ejemplo CRC32, o con hash básicos sin usar una clave. Checksum solo detecta errores accidentales cuando se transmite o descarga un archivo. Checksum no protege contra atacantes porque cualquier persona puede volver a calcular el checksum después de cambiar el archivo.

* **HMAC (Código de Autenticación de Mensaje basado en Hash):** HMAC combina una función hash segura con una clave secreta compartida entre el emisor y el receptor. HMAC garantiza integridad y autenticación, asegurando que el mensaje no haya sido cambiado y que provenga de alguien que conoce la clave secreta.

* **Firma Digital:** Firma Digital usa criptografía asimétrica. Una clave privada firma, y una clave pública verifica. El emisor crea el hash del documento y lo cifra con su clave privada. Firma Digital brinda integridad, autenticación y no repudio, lo que significa que el autor no puede negar haber firmado el documento.

---

## Certificados Digitales y su Relación con HTTPS

Un certificado digital, que sigue el estándar X.509, es un documento electrónico que emite una Autoridad de Certificación (CA) confiable. El certificado liga la identidad de una organización o sitio web con su clave pública.

En el protocolo HTTPS (HTTP sobre TLS), los certificados digitales cumplen un rol vital:

1. Cuando un usuario entra en un sitio web, el servidor envía su certificado digital.

2. El navegador comprueba que el certificado esté firmado por una CA reconocida, que no haya expirado y que coincida con el dominio que el usuario visita.

3. Cuando el servidor está autenticado, el navegador y el servidor acuerdan una clave de sesión cifrada con TLS. De esta forma, toda la información que se intercambia se mantiene confidencial e íntegra, protegiendo contra ataques de Hombre en el Medio.

---

## Aplicación de la Integridad en Redes

* **Autenticación de rutas en OSPF:** Autenticación de rutas en OSPF permite usar claves compartidas y algoritmos hash, por ejemplo SHA-256, para proteger los paquetes de actualización de rutas. Así, un atacante no puede insertar rutas falsas en los routers y desviar o interceptar el tráfico.

* **IPsec (Internet Protocol Security):** IPsec trabaja en la capa de red, protegiendo paquetes IP. Con protocolos como AH (Authentication Header) o ESP (Encapsulating Security Payload), IPsec añade códigos de autenticación a cada paquete. Así, se verifica que el origen es legítimo y que el contenido no se cambió durante el tránsito.

* **TLS (Transport Layer Security):** TLS funciona en la capa de transporte, asegurando aplicaciones web, correos y mensajería. TLS usa códigos MAC, como HMAC, en cada registro de datos enviado. Si un paquete tiene cualquier alteración, TLS lo descarta de inmediato.

## Conclusión 

La integridad de los datos es un pilar clave de la seguridad de la información, porque asegura que los activos digitales sean exactos, completos y confiables, incluso cuando ocurren fallos técnicos o ataques maliciosos como la interceptación de tráfico, MitM.





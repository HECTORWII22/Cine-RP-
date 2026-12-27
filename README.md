# CineRP

Addon experimental para Minecraft Bedrock.

## Pantallas grandes y canales CH1–CH100

Esta rama documenta la versión experimental de pantalla panorámica y canales independientes.

- Tamaño lógico máximo previsto: 1000 × 1000 bloques.
- Las paredes deben ser planas y tener un bloque de grosor.
- El proyector busca un bloque semilla y agrupa bloques de pantalla conectados.
- Los canales de pantalla son independientes de los canales de audio e iluminación.
- Se contemplan 100 canales de pantalla: CH1 a CH100.
- El canal inicial es CH1. El objeto de control permite cambiar la asignación de canal.
- El proyector debe seleccionar el mismo canal que la pared.

## Limitaciones y pruebas

Esta versión es experimental. El límite lógico de 1000 × 1000 no garantiza que Minecraft Bedrock pueda renderizar una entidad de ese tamaño en todos los dispositivos. La distancia de visión, el culling y el rendimiento dependen del cliente.

Prueba en un mundo de copia y aumenta el tamaño gradualmente: 16 × 16, 64 × 64, 128 × 128 y después tamaños mayores.

## Paquete

El archivo de prueba se entrega como adjunto en la conversación. Este repositorio contiene por ahora la documentación inicial; no se debe considerar una publicación del paquete completo hasta que se suban también sus archivos BP/RP y se prueben en Minecraft.

## FASE 1 — Comprender la amenaza

Las transmisiones sin cifrar pueden ser interceptadas.

- Texto plano → mensaje legible
    
- Texto cifrado → mensaje ilegible
    
- Clave → secreto que controla el cifrado
    
- Algoritmo → transformación matemática


El cifrado simétrico usa **una única clave compartida**.

Si el adversario obtiene la clave → **seguridad comprometida**.

---

## FASE 2 — Preparar el sistema

Verificar que OpenSSL está disponible:

```bash
openssl version
```

![[Pasted image 20260226015547.png]]

Si devuelve una versión, el módulo está activo. En caso de lo contrario habría que descargarlo.

---

## FASE 3 — Crear mensaje sensible

Simular credenciales críticas:

```bash
echo "Credenciales núcleo warp: acceso nivel comandante." > mensaje.txt
cat mensaje.txt
```

El contenido es totalmente legible → **inseguro**.

![[Pasted image 20260226015636.png]]

---

## FASE 4 — Generar clave segura

Generar clave con alta entropía:

```bash
openssl rand -base64 32
```

![[Pasted image 20260226015656.png]]

Guardar la clave **fuera del archivo** (gestor seguro, no en disco plano).

KKcfuI46GDCGxAxwtxD6DqROLTtWMi1Xex7eARFDXFc=

---

## FASE 5 — Cifrado AES-256-CBC

Cifrar el mensaje:

```bash
openssl enc -aes-256-cbc -salt -in mensaje.txt -out mensaje.enc
```

Introducir la clave cuando se solicite.

Verificar resultado:

```bash
cat mensaje.enc
```

Salida ilegible → cifrado activo.

![[Pasted image 20260226020059.png]]

---

## FASE 6 — Intercepción enemiga (sin clave)

Intento de descifrado sin clave correcta:

```bash
openssl enc -aes-256-cbc -d -in mensaje.enc
```

Resultado esperado:

- error de descifrado
    
- datos corruptos

![[Pasted image 20260226020149.png]]

---

## FASE 7 — Descifrado autorizado

Descifrar con la clave correcta:

```bash
openssl enc -aes-256-cbc -d -in mensaje.enc -out mensaje_recuperado.txt
```

Verificar integridad:

```bash
diff mensaje.txt mensaje_recuperado.txt
```

Archivos idénticos → integridad confirmada.

![[Pasted image 20260226020228.png]]

---

## FASE 8 — Cifrado moderno (AES-256-GCM)

Usar cifrado autenticado:

```bash
openssl enc -aes-256-gcm -salt -in mensaje.txt -out mensaje_gcm.enc
```

![[Pasted image 20260226020722.png]]

Características del modo GCM:

- confidencialidad

- integridad

- autenticidad


Si el archivo es alterado, el descifrado falla. En este caso a mi no me deja directamente.

---

## FASE 9 — Análisis técnico

### Cifradores de bloque

- AES → estándar moderno

- DES → obsoleto

- 3DES → en retirada


### Cifradores de flujo

- ChaCha20 → moderno y rápido

- RC4 → inseguro (prohibido)


### Modos de operación

- ECB → inseguro (filtra patrones)

- CBC → clásico

- CTR → moderno

- GCM → cifrado autenticado (recomendado)


---

## FASE 10 — El talón de Aquiles

Para descifrar se necesita:

- archivo cifrado

- clave secreta


Problema crítico:

¿Cómo compartir la clave sin ser interceptada?

Soluciones reales:

- criptografía asimétrica

- Diffie-Hellman

- TLS


El cifrado simétrico **nunca viaja solo**.

---

## FASE 11 — Errores críticos (OWASP)

Fallos frecuentes:

- datos sin cifrar

- uso de ECB

- claves en código fuente

- claves débiles

- reutilización de claves

- no usar cifrado autenticado

- envío de claves por canales inseguros


La criptografía falla por **mala ingeniería**

---

## INFORME FINAL DE MISIÓN

Con esta tarea he aprendido ha:

-  Aplicar cifrado simétrico real

- He usado AES correctamente

-  He verificado resistencias sin clave

-  He entendido intercambio de claves

-  He sabido diferenciar CBC vs GCM

-  Y, por último, he identificado errores criptográficos comunes
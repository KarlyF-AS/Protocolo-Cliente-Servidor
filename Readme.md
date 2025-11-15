# Protocolo C-S
- Para definir el protocolo de comunicación entre el cliente y el servidor, lo que hago es establecer cómo se van a enviar y recibir los mensajes. En mi caso, yo decido usar un protocolo sin estado, es decir, el servidor no recuerda nada entre una operación y otra; cada petición debe traer toda la información necesaria.
- El cliente es siempre quien habla primero. Yo hago que el cliente envíe un mensaje en formato texto indicando la operación y los operandos. El formato que uso es:

```
OPERACION OPERANDO1 OPERANDO2
```
Las operaciones que permito son las básicas (SUMA, RESTA, MULT, DIV), algunas trigonométricas (SIN, COS, TAN) y alguna financiera como INTERES. Por ejemplo, el cliente podría enviar:
```
SUMA 5 7
DIV 10 2
SIN 45
INTERES 1000 3.5
```
El servidor recibe ese texto, lo interpreta, hace el cálculo y me responde con este formato:
```
OK resultado
```
Si ocurre algún problema, debe responder así:
```
ERROR tipoDeError
```
Para terminar la comunicación, el cliente debe escribir "Adios" y el Servidor debe responder "Byee" y automáticamente se cierra la conexión.

---

## Secuencia
```mermaid
sequenceDiagram
    participant Cliente
    participant Servidor

    Cliente->>Servidor: SUMA 5 7
    Servidor-->>Cliente: OK 12

    Cliente->>Servidor: SIN 45
    Servidor-->>Cliente: OK 0.8509

    Cliente->>Servidor: DIV 9 0
    Servidor-->>Cliente: ERROR DivisionPorCero

    Cliente->>Servidor: Adios
    Servidor-->>Cliente: Byee
```
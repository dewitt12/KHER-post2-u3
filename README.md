# Unidad 3 — Post-Contenido 2: Manejo del DEBUG
**Arquitectura de Computadores | Ingeniería de Sistemas | 2026**

---

## Descripción del Laboratorio

En este laboratorio se ensamblan programas directamente en memoria usando el comando `A` del DEBUG, se ejecutan instrucciones paso a paso con el comando `T`, y se registra el estado de los registros y banderas en tablas de traza. También se analiza el comportamiento de un programa con bucle usando el registro `CX` y la instrucción `LOOP`.

---

## Comandos utilizados

| Comando | Descripción |
|---------|-------------|
| `A 100` | Ensamblar instrucciones en memoria a partir de la dirección 0x0100 |
| `U 100 10E` | Desensamblar (listar) instrucciones en el rango indicado |
| `R` | Ver el estado de todos los registros y banderas |
| `R IP` | Ver o modificar el registro IP (Instruction Pointer) |
| `T` | Ejecutar una instrucción y mostrar el estado de los registros (trace) |
| `D CS:100 L0C` | Volcar (dump) el contenido de memoria en hexadecimal |

---

## Parte A — Programa de Suma con Traza Completa

### Programa ensamblado

```asm
-A 100
1357:0100 MOV AX, 000A   ; AX = 10
1357:0103 MOV BX, 0005   ; BX = 5
1357:0106 MOV CX, 0003   ; CX = 3
1357:0109 ADD AX, BX     ; AX = AX + BX = 15
1357:010B ADD AX, CX     ; AX = AX + CX = 18
1357:010D INT 20
```

### Verificación con U

```
-U 100 10E
1357:0100 B80A00    MOV AX,000A
1357:0103 BB0500    MOV BX,0005
1357:0106 B90300    MOV CX,0003
1357:0109 03C3      ADD AX,BX
1357:010B 03C1      ADD AX,CX
1357:010D CD20      INT 20
```

### Checkpoint 1 — Tabla de traza: Programa de suma

> **Verificación esperada:** AX = `0x0012` (18 decimal) al finalizar las instrucciones ADD.

| # | Instrucción ejecutada | AX después | BX después | CX después | IP siguiente | ZF | CF | SF |
|---|----------------------|-----------|-----------|-----------|-------------|----|----|-----|
| 1 | `MOV AX, 000A` | 000A | 0000 | 0000 | 0103 | NZ | NC | PL |
| 2 | `MOV BX, 0005` | 000A | 0005 | 0000 | 0106 | NZ | NC | PL |
| 3 | `MOV CX, 0003` | 000A | 0005 | 0003 | 0109 | NZ | NC | PL |
| 4 | `ADD AX, BX`   | 000F | 0005 | 0003 | 010B | NZ | NC | PL |
| 5 | `ADD AX, CX`   | 0012 | 0005 | 0003 | 010D | NZ | NC | PL |

> 📸 Captura: `capturas/CP1_traza_suma.png`

### Observaciones — Parte A

- Las instrucciones `MOV` no modifican las banderas; los valores de ZF, CF y SF se mantienen en su estado previo.
- La instrucción `ADD AX, BX` (0x000A + 0x0005 = 0x000F) produce un resultado distinto de cero, por eso ZF = NZ (No Zero).
- La instrucción `ADD AX, CX` (0x000F + 0x0003 = 0x0012) tampoco genera acarreo ni resultado negativo, por lo tanto CF = NC y SF = PL.
- El resultado final AX = **0x0012 = 18 decimal**, tal como se esperaba.

---

## Parte B — Programa con Bucle usando LOOP y CX

### Programa ensamblado

```asm
-A 100
1357:0100 MOV AX, 0000   ; Acumulador = 0
1357:0103 MOV CX, 0004   ; Contador de iteraciones = 4
1357:0106 ADD AX, 0002   ; Suma 2 al acumulador ← inicio del bucle
1357:010A LOOP 0106       ; Decrementa CX, salta a 0106 si CX ≠ 0
1357:010C INT 20          ; Terminar (AX debe ser 0x0008 = 8)
```

### Verificación con U

```
-U 100 10D
1357:0100 B80000    MOV AX,0000
1357:0103 B90400    MOV CX,0004
1357:0106 050200    ADD AX,+02
1357:0109 E2FB      LOOP 0106
1357:010B CD20      INT 20
```

### Checkpoint 2 — Tabla de traza: Programa con bucle LOOP

> **Verificación esperada:** AX = `0x0008` (8 decimal) cuando LOOP no salta (CX = `0x0000`).

| # | Iteración | Instrucción ejecutada | AX después | CX después | IP siguiente | ¿LOOP salta? |
|---|-----------|-----------------------|-----------|-----------|-------------|--------------|
| 1 | —         | `MOV AX, 0000`        | 0000      | 0000      | 0103        | —            |
| 2 | —         | `MOV CX, 0004`        | 0000      | 0004      | 0106        | —            |
| 3 | 1         | `ADD AX, 0002`        | 0002      | 0004      | 0109        | —            |
| 4 | 1         | `LOOP 0106`           | 0002      | 0003      | 0106        | ✅ Sí        |
| 5 | 2         | `ADD AX, 0002`        | 0004      | 0003      | 0109        | —            |
| 6 | 2         | `LOOP 0106`           | 0004      | 0002      | 0106        | ✅ Sí        |
| 7 | 3         | `ADD AX, 0002`        | 0006      | 0002      | 0109        | —            |
| 8 | 3         | `LOOP 0106`           | 0006      | 0001      | 0106        | ✅ Sí        |
| 9 | 4         | `ADD AX, 0002`        | 0008      | 0001      | 0109        | —            |
|10 | 4         | `LOOP 0106`           | 0008      | 0000      | 010B        | ❌ No        |
|11 | —         | `INT 20`              | 0008      | 0000      | —           | Fin          |

> 📸 Captura: `capturas/CP2_traza_loop.png`

### Observaciones — Parte B

- `LOOP` combina dos operaciones en una sola instrucción: decrementa CX y evalúa si CX ≠ 0 para saltar.
- Cuando CX llega a 0x0000, LOOP no salta y el programa continúa con la instrucción siguiente (INT 20).
- El resultado final AX = **0x0008 = 8 decimal**, equivalente a sumar 2 exactamente 4 veces.

---

## Parte C — Análisis del Código Máquina

### Volcado de memoria (Paso 8)

```
-D CS:100 L0C
1357:0100  B8 00 00  B9 04 00  05 02 00  E2 FB  CD 20
           ^^^^^^^^  ^^^^^^^^  ^^^^^^^^  ^^^^^  ^^^^^
           MOV AX,0  MOV CX,4  ADD AX,2  LOOP   INT20
```

### Análisis byte a byte

| Dirección | Bytes (hex) | Instrucción | Tamaño |
|-----------|-------------|-------------|--------|
| 0100      | B8 00 00    | `MOV AX, 0000` | 3 bytes |
| 0103      | B9 04 00    | `MOV CX, 0004` | 3 bytes |
| 0106      | 05 02 00    | `ADD AX, 0002` | 3 bytes |
| 0109      | E2 FB       | `LOOP 0106`    | 2 bytes |
| 010B      | CD 20       | `INT 20`       | 2 bytes |

**Total: 13 bytes** para un programa que realiza 4 sumas de forma iterativa.

### Decodificación de LOOP (E2 FB)

- `E2` → opcode de la instrucción `LOOP`
- `FB` → desplazamiento relativo firmado = **−5 en decimal**
- Cálculo: dirección destino (0x0106) − dirección siguiente (0x010B) = **−5 = 0xFB**
- Los saltos cortos del 8086 usan desplazamientos relativos de 8 bits con signo, válidos en un rango de **±127 bytes**.

---

## Estructura del repositorio

```
apellido-post2-u3/
├── README.md
└── capturas/
    ├── CP1_traza_suma.png
    └── CP2_traza_loop.png
```

---

## Historial de commits sugerido

1. `Agrega estructura inicial`
2. `Completa traza suma (CP1)`
3. `Completa traza loop (CP2)`

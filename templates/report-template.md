# [NN] — [Nombre del laboratorio]

| Campo | Valor |
|---|---|
| Fecha | AAAA-MM-DD |
| Tipo | Ataque controlado / Análisis de logs / Triaje de alertas |
| Máquinas | kali, win11-victima, ubuntu-wazuh |
| Snapshot de partida | `sysmon + agente on` |
| Host y usuario afectados | ej.: `win11-victima` · `saidu` |
| Alerta / regla de Wazuh | ID de regla y nivel (0–15). Si no hubo alerta: "Sin alerta" |
| Event IDs | ej.: Windows 4625 · Sysmon 1, 3 |
| Severidad (evaluación propia) | Baja / Media / Alta / Crítica |
| Clasificación | Verdadero positivo / Falso positivo / Verdadero positivo benigno / Falso negativo |
| Estado | 🔄 En progreso / ✅ Completado |

## 1. Objetivo

Qué se busca simular o investigar, y qué debería poder detectar un analista.

**Hipótesis:** qué se espera observar antes de ejecutar el ejercicio (¿se generará una alerta?, ¿qué eventos deberían aparecer?).

## 2. Entorno del laboratorio

Máquinas involucradas, con sus IP y su rol en este ejercicio. Ver [`lab-setup.md`](../lab-setup.md) para el detalle completo.

## 3. Herramientas utilizadas

| Herramienta | Para qué se usó |
|---|---|
| | |

## 4. Proceso de investigación / ejecución

### 4.1 Ejecución (lado atacante)

Comandos ejecutados y por qué.

### 4.2 Detección (lado analista)

Dónde se buscó (dashboard de Wazuh, Visor de eventos, Sysmon), con qué filtros o consultas, y qué apareció. Capturas en `evidencia/`.

### 4.3 Evidencia técnica

El evento o la alerta original, con sus campos relevantes (por ejemplo: `rule.id`, `rule.level`, `data.win.system.eventID`, IP de origen, usuario).

```
Pegar acá el evento, la consulta o el registro original.
```

## 5. Hallazgos

### 5.1 Cronología

| Hora (UTC) | Hora local (UTC-3) | Evento |
|---|---|---|
| | | |

### 5.2 Triaje y clasificación

1. **¿Qué generó la alerta?**
2. **¿Qué comportamiento se observó?**
3. **¿Es una actividad legítima?**
4. **¿Hay evidencia suficiente para clasificarla?**
5. **¿Requiere escalamiento?**

**Clasificación:** Verdadero positivo / Falso positivo / Verdadero positivo benigno / Falso negativo.

**Justificación:** por qué se eligió esa clasificación, basándose en la evidencia.

## 6. Indicadores de Compromiso (IOCs)

| Tipo | Valor | Contexto | Fuente de validación |
|---|---|---|---|
| IP / Hash / Dominio / URL / Archivo / Proceso | | Por qué se considera sospechoso | Cómo se confirmó |

*Solo se registran como IOC los datos asociados a la actividad maliciosa. Si no aplica, explicar por qué.*

## 7. Mapeo a MITRE ATT&CK

| Táctica | Técnica | ID |
|---|---|---|
| | | |

## 8. Conclusión y recomendaciones

- **Acción tomada:** qué decisión se tomó como analista L1 (escalar, recomendar un bloqueo, cerrar como benigno) y por qué.
- **Conclusión:** qué demostró el ejercicio. Si hubo una brecha de detección, explicarla.
- **Recomendaciones:** medidas para prevenir, detectar o mitigar (configuración, políticas, reglas de detección).
- **Qué aprendí:** lo nuevo que me llevo de este laboratorio.# [NN] — [Nombre del laboratorio]

| Campo | Valor |
|---|---|
| Fecha | AAAA-MM-DD |
| Tipo | Ataque controlado / Análisis de logs / Triaje de alertas |
| Máquinas | kali, win11-victima, ubuntu-wazuh |
| Snapshot de partida | `sysmon + agente on` |
| Host y usuario afectados | ej.: `win11-victima` · `saidu` |
| Alerta / regla de Wazuh | ID de regla y nivel (0–15). Si no hubo alerta: "Sin alerta" |
| Event IDs | ej.: Windows 4625 · Sysmon 1, 3 |
| Severidad (evaluación propia) | Baja / Media / Alta / Crítica |
| Clasificación | Verdadero positivo / Falso positivo / Verdadero positivo benigno / Falso negativo |
| Estado | 🔄 En progreso / ✅ Completado |

## 1. Objetivo

Qué se busca simular o investigar, y qué debería poder detectar un analista.

**Hipótesis:** qué se espera observar antes de ejecutar el ejercicio (¿se generará una alerta?, ¿qué eventos deberían aparecer?).

## 2. Entorno del laboratorio

Máquinas involucradas, con sus IP y su rol en este ejercicio. Ver [`lab-setup.md`](../lab-setup.md) para el detalle completo.

## 3. Herramientas utilizadas

| Herramienta | Para qué se usó |
|---|---|
| | |

## 4. Proceso de investigación / ejecución

### 4.1 Ejecución (lado atacante)

Comandos ejecutados y por qué.

### 4.2 Detección (lado analista)

Dónde se buscó (dashboard de Wazuh, Visor de eventos, Sysmon), con qué filtros o consultas, y qué apareció. Capturas en `evidencia/`.

### 4.3 Evidencia técnica

El evento o la alerta original, con sus campos relevantes (por ejemplo: `rule.id`, `rule.level`, `data.win.system.eventID`, IP de origen, usuario).

```
Pegar acá el evento, la consulta o el registro original.
```

## 5. Hallazgos

### 5.1 Cronología

| Hora (UTC) | Hora local (UTC-3) | Evento |
|---|---|---|
| | | |

### 5.2 Triaje y clasificación

1. **¿Qué generó la alerta?**
2. **¿Qué comportamiento se observó?**
3. **¿Es una actividad legítima?**
4. **¿Hay evidencia suficiente para clasificarla?**
5. **¿Requiere escalamiento?**

**Clasificación:** Verdadero positivo / Falso positivo / Verdadero positivo benigno / Falso negativo.

**Justificación:** por qué se eligió esa clasificación, basándose en la evidencia.

## 6. Indicadores de Compromiso (IOCs)

| Tipo | Valor | Contexto | Fuente de validación |
|---|---|---|---|
| IP / Hash / Dominio / URL / Archivo / Proceso | | Por qué se considera sospechoso | Cómo se confirmó |

*Solo se registran como IOC los datos asociados a la actividad maliciosa. Si no aplica, explicar por qué.*

## 7. Mapeo a MITRE ATT&CK

| Táctica | Técnica | ID |
|---|---|---|
| | | |

## 8. Conclusión y recomendaciones

- **Acción tomada:** qué decisión se tomó como analista L1 (escalar, recomendar un bloqueo, cerrar como benigno) y por qué.
- **Conclusión:** qué demostró el ejercicio. Si hubo una brecha de detección, explicarla.
- **Recomendaciones:** medidas para prevenir, detectar o mitigar (configuración, políticas, reglas de detección).
- **Qué aprendí:** lo nuevo que me llevo de este laboratorio.

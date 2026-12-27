# Detección de escaneos de puertos con Suricata y Wazuh

Laboratorio donde conecté un IDS (Suricata) con un SIEM (Wazuh) y escribí mis propias reglas para detectar un escaneo de puertos y darle la prioridad que corresponde.

> Laboratorio personal en máquinas virtuales propias. Los escaneos se hicieron solo contra mis equipos.

## El problema

Wazuh lee registros, pero un escaneo de puertos casi no deja rastro en ellos. Necesitaba algo que mirara la red. Y cuando ya lo detectaba, la alerta quedaba con nivel 3, perdida entre otras 30 del mismo nivel.

## Resultado

| | Antes | Después |
|---|---|---|
| Regla que lo muestra en Wazuh | 86601 (genérica) | 100100 (propia) |
| Nivel | 3 | 7 |
| Título | No dice quién ataca | Muestra IP de origen y de destino |

- Una sola alerta por un escaneo de 1.000 puertos, en vez de cientos repetidas.
- Menos de 2 segundos entre la detección en Suricata y la alerta en Wazuh.
- Una conexión SSH normal no activó la regla.

**Antes:** la alerta del escaneo tiene el mismo nivel que el ruido.

![Alerta con nivel 3 entre el ruido](capturas/04-antes-nivel-3-entre-ruido.png)

**Después:** nivel 7, con atacante y víctima en el título.

![Alerta con nivel 7](capturas/08-despues-nivel-7.png)

## Cómo funciona

```mermaid
flowchart LR
  A["wazuh-lab<br/>nmap"] -->|paquetes SYN| B["wazuh-agente<br/>Suricata"]
  B -->|eve.json| C["Agente de Wazuh"]
  C --> D["Servidor de Wazuh<br/>regla 100100"]
  D --> E["Panel<br/>nivel 7"]
```

| Máquina | Papel | IP |
|---|---|---|
| `wazuh-lab` | Servidor de Wazuh y origen del escaneo | 192.168.45.147 |
| `wazuh-agente` | Suricata 7.0.3 y agente de Wazuh, Ubuntu 24.04 | 192.168.45.148 |

## Qué configuré

**1. El agente lee las alertas de Suricata** ([agente-localfile.xml](reglas/agente-localfile.xml))

Suricata escribe en JSON, así que Wazuh puede leer cada dato por separado: IP, puerto y nombre de la alerta.

**2. Regla de Suricata** ([suricata-local.rules](reglas/suricata-local.rules))

Avisa cuando una misma IP envía 50 paquetes SYN en 10 segundos.

| Opción | Por qué |
|---|---|
| `flags:S,12` | Cuenta solo los intentos de conexión nuevos |
| `track by_src` | Lleva la cuenta por atacante. Con `by_dst`, 50 personas normales conectándose a la vez activarían la alarma |
| `type both` | Avisa una vez por intervalo, para no llenar el panel de alertas iguales |

**3. Regla de Wazuh** ([wazuh-local_rules.xml](reglas/wazuh-local_rules.xml))

Sube la alerta a nivel 7 y la asocia a MITRE ATT&CK T1046 (Network Service Discovery). Elegí 7 porque un escaneo es reconocimiento: alguien busca qué servicios están abiertos, pero todavía no entró. Queda entre un intento de acceso con un usuario que no existe (nivel 5) y una fuerza bruta (nivel 10).

![Regla en Wazuh](capturas/07-regla-en-wazuh.png)

## Cómo lo probé

Desde `wazuh-lab`:

```bash
sudo nmap -sS -p 1-1000 192.168.45.148
```

En `wazuh-agente`:

```bash
sudo grep LAB /var/log/suricata/fast.log
```

![Alerta en Suricata](capturas/03-alerta-en-fast-log.png)

En el panel de Wazuh, con el filtro `rule.id: 100100`.

## Limitaciones

- Un escaneo lento, con menos de 50 intentos en 10 segundos, no activa la regla.
- Suricata está en modo IDS: avisa, pero no bloquea.
- Vigila una sola máquina.
- Todavía falta reducir el ruido de las alertas `SURICATA STREAM`.

## Uso de IA

Me ayudé con IA (Claude) para aprender y avanzar en este proyecto:

- **Con ayuda de la IA:** el script que instaló Suricata, la estructura base de las reglas, las explicaciones y el borrador de este README.
- **Lo que hice yo:** conectar el agente con Suricata, elegir y completar los valores de las dos reglas (qué contar, el umbral y el nivel), lanzar el escaneo y comprobar las alertas.

## Qué aprendí

- Suricata ve IP y puertos, pero no a qué cuenta quieren entrar. Ese dato está en los registros de SSH, y por eso conviene juntar las dos fuentes en un SIEM.
- Una alerta que nadie distingue del ruido sirve de poco. Priorizar es parte de detectar.

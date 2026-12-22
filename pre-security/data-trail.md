# TryHackMe — Data Trail (Pre Security)

- **Estado:** Concluído
- **Caso investigado:** `BR-2047` (data: `11-05-2025`)
- **Evidência-chave recuperada:** `evidence_alias.txt` — Hacker Alias: `GHOST FOX`
- **Métricas finais:** 1 tarefa concluída | +40 pontos | Onda: 2 dias

## Relação hardware x operação
- **Workstation:** processamento pesado (ex.: reparação e análise de vídeo 4K sem bloqueios).
- **Server:** disponibilidade contínua 24/7 (ex.: recolha e consulta de logs de rede).
- **Laptop:** intervenção móvel com bateria própria (ex.: ligação a equipamento danificado na sala de reuniões para recuperação).
- **Dispositivo intermédio / adequado:** evitar sobrealocar máquinas de topo em tarefas leves; usar o equipamento ajustado ao custo computacional.
- **Dispositivo com câmara:** leitura de QR code para obter dados associados ao caso (número de série).

## Resposta a incidente (IoT vs. Embedded)
- Identificar e desligar da rede **3 dispositivos IoT** (função específica + ligação Wi-Fi/rede) para travar movimento lateral.
- Distinguir de **dispositivos embebidos** que não dependem da rede do escritório.

## Vocabulário técnico fixado
- *Footage*: filmagem / gravação
- *Breach*: violação / invasão
- *Visitor record*: registro/log de visitantes
- *Alias*: apelido / identificador
- *Serial number*: número de série

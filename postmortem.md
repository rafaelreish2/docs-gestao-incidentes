# Postmortem — [Nome do Incidente]

> **Canal do incidente:** `#incidente-DD-MM-AA-nome-do-incidente`
> **Data:** DD/MM/AAAA
> **Duração:** HH:MM – HH:MM (Xh Ymin)
> **Severidade:** S1 / S2 / S3
> **Líder do Incidente:** [Nome]
> **Líder de Comunicação:** [Nome]

---

## 1. Resumo

_Descrição breve do que aconteceu, qual sistema foi afetado e qual foi o impacto geral. Deve ser legível por alguém que não participou do incidente._

---

## 2. Impacto

| Métrica | Valor |
|---|---|
| Tempo de indisponibilidade | Xh Ymin |
| Usuários afetados | ~N |
| Serviços afetados | [ex: apostas, pagamentos, login] |
| Estimativa de receita impactada | R$ X |
| SLA violado? | Sim / Não |

---

## 3. Como foi identificado

_Descrever como o incidente foi descoberto: alerta automático (Datadog, Munin), reporte de usuário, time interno, etc. Indicar quem identificou e qual foi o primeiro sinal._

- **Primeiro sinal:** [ex: alerta de erro 500 no Datadog às HH:MM]
- **Identificado por:** [Nome / sistema de monitoramento]
- **Tempo até detecção:** X minutos após início estimado

---

## 4. Causa Raiz

_Explicar **por que** o problema aconteceu, não apenas o que aconteceu. Ir fundo o suficiente para evitar recorrência. Usar a técnica dos "5 Porquês" se necessário._

**Causa raiz identificada:**

> [Descrever a causa fundamental]

**5 Porquês (se aplicável):**

1. Por quê? →
2. Por quê? →
3. Por quê? →
4. Por quê? →
5. Por quê? →

---

## 5. Solução

_Descrever o que foi feito para resolver o incidente. Diferenciar entre a solução paliativa (mitigação imediata) e a solução definitiva, se houver._

**Mitigação imediata:**

> [O que foi feito para parar o sangramento]

**Solução definitiva:**

> [O que resolve o problema de forma permanente — pode ainda estar pendente]

---

## 6. Linha do Tempo

_Registrar os eventos em ordem cronológica. Ser preciso nos horários._

| Horário | Evento |
|---|---|
| HH:MM | Início estimado do incidente |
| HH:MM | Primeiro alerta / detecção |
| HH:MM | Canal no Slack aberto |
| HH:MM | Warroom iniciado |
| HH:MM | [Hipótese X levantada] |
| HH:MM | [Ação Y executada] |
| HH:MM | Solução aplicada |
| HH:MM | Incidente declarado resolvido |

---

## 7. O que demos sorte

_Fatores externos ou circunstâncias favoráveis que ajudaram na resolução e que **não deveríamos depender** no futuro._

- [ ] Ex: Incidente ocorreu fora do horário de pico
- [ ] Ex: Engenheiro responsável pelo sistema estava de plantão
- [ ] Ex: Backup recente estava disponível

---

## 8. O que demos azar

_Fatores que dificultaram a resposta e que estavam fora do nosso controle._

- [ ] Ex: Incidente coincidiu com manutenção de outro sistema
- [ ] Ex: Ferramenta de monitoramento estava com lag
- [ ] Ex: Runbook desatualizado

---

## 9. O que aprendemos

_Aprendizados de processo, cultura ou técnicos que não necessariamente viram uma tarefa, mas devem ser registrados._

- [Aprendizado 1]
- [Aprendizado 2]
- [Aprendizado 3]

---

## 10. Pontos de Ação

_Tarefas concretas para evitar recorrência ou melhorar a resposta a incidentes futuros._

| # | Tarefa | Responsável | Prioridade | Prazo | Status |
|---|---|---|---|---|---|
| 1 | [Descrição da tarefa] | [Nome] | 🔴 Alta | DD/MM | Pendente |
| 2 | [Descrição da tarefa] | [Nome] | 🟡 Média | DD/MM | Pendente |
| 3 | [Descrição da tarefa] | [Nome] | 🟢 Baixa | DD/MM | Pendente |

> **Legenda de prioridade:** 🔴 Alta — deve ser resolvida antes do próximo ciclo | 🟡 Média — próximas 2 semanas | 🟢 Baixa — backlog priorizado

---

## 11. Participantes da Reunião de Postmortem

| Nome | Papel |
|---|---|
| [Nome] | Líder do Incidente |
| [Nome] | Líder de Comunicação |
| [Nome] | [Papel] |

---

_Documento produzido por: [Nome do Líder do Incidente]_
_Data da reunião de postmortem: DD/MM/AAAA_
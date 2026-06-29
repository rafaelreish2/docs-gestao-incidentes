# Gestão de Incidentes — H2

> Este documento define o processo de resposta a incidentes da H2, desde a declaração até o postmortem. O objetivo é garantir uma resposta rápida, coordenada e que gere aprendizado contínuo.

---

## 1. Severidade dos Incidentes

Antes de declarar um incidente, classificar a severidade para calibrar a urgência da resposta.

| Nível | Critério | Exemplo |
|---|---|---|
| 🔴 S1 | Plataforma fora do ar ou impacto crítico em receita | Apostas indisponíveis |
| 🟡 S2 | Degradação severa de funcionalidade core | Lentidão no pagamento |
| 🟢 S3 | Problema isolado ou de baixo impacto | Bug em feature secundária |

---

## 2. Declaração do Incidente

Ao identificar um incidente, as seguintes ações devem ser tomadas **imediatamente**:

- [ ] Abrir canal no Slack no padrão: `#incidente-DD-MM-AA-nome-do-incidente`
- [ ] Criar sala no Teams para o warroom
- [ ] Convidar os principais envolvidos (tech leads, SRE, produto, comunicação)
- [ ] Convidar o responsável pelo **Command Center** de plantão
- [ ] **Eleger o Líder do Incidente**
- [ ] **Eleger o Líder de Comunicação**

### Papéis

**Líder do Incidente**
- Coordena a resposta técnica
- Toma decisões durante o incidente
- Co-responsável por produzir e apresentar o documento de postmortem

**Líder de Comunicação**
- Mantém stakeholders internos e externos informados
- Redige e publica os comunicados de status
- Define a cadência de atualizações conforme a severidade
- Co-responsável por produzir e apresentar o documento de postmortem

**Command Center (plantão)**
- Acompanha o incidente em tempo real
- Apoia na triagem e no acionamento das pessoas certas
- Serve como ponte entre o warroom e as áreas de operação

---

## 3. Durante o Incidente

### Abertura do warroom

- [ ] Compartilhar tela do monitoramento (Datadog, Munin ou similar)
- [ ] Confirmar severidade e ajustar se necessário
- [ ] Atribuir responsáveis para cada frente de investigação
- [ ] Iniciar a linha do tempo no canal do Slack, registrando cada ação com horário

### Cadência de atualizações no Slack

| Severidade | Frequência de update |
|---|---|
| S1 | A cada 15 minutos |
| S2 | A cada 30 minutos |
| S3 | A cada 1 hora ou sob demanda |

### Boas práticas durante o incidente

- Manter o foco na **resolução** — a análise de causa raiz fica para o postmortem
- Registrar no canal todas as hipóteses levantadas e ações testadas, mesmo as que não funcionaram
- Evitar decisões sem comunicar o Líder do Incidente
- Qualquer mudança em produção deve ser informada no canal com horário

---

## 4. Encerramento do Incidente

Quando o incidente estiver resolvido:

- [ ] Declarar oficialmente o fim do incidente no canal do Slack
- [ ] Registrar horário de início, fim e duração total
- [ ] Comunicar a resolução para stakeholders (via Líder de Comunicação)
- [ ] Agendar reunião de postmortem em até **48–72h** após a resolução

---

## 5. Postmortem

O postmortem é obrigatório para incidentes **S1 e S2** e recomendado para S3 com potencial de recorrência.

### Responsabilidades

O **Líder do Incidente** e o **Líder de Comunicação** são co-responsáveis pelo postmortem:

- Produzir o documento de postmortem antes da reunião
- Apresentar a linha do tempo e conduzir a discussão
- Garantir que os pontos de ação tenham responsável e prazo definidos

### Estrutura da reunião

1. Apresentação da linha do tempo
2. Análise da causa raiz
3. Impacto (usuários, receita, SLA)
4. O que funcionou bem na resposta
5. O que pode melhorar
6. Definição e atribuição dos action items

> 📄 Utilizar o **[template de postmortem](./postmortem-template.md)** para produzir o documento.

---

## 6. Ferramentas de Referência

| Ferramenta | Uso |
|---|---|
| Slack | Canal de comunicação do incidente |
| Microsoft Teams | Warroom (reunião em tempo real) |
| Datadog | Monitoramento e alertas |
| Munin | Métricas de infraestrutura |

---

_Última atualização: Junho de 2026_
_Equipe de Tecnologia — H2_
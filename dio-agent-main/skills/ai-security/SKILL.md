---
name: ai-security
description: Use quando o estudante estiver construindo ou analisando sistemas, prompts, RAG ou agentes com IA e precisar avaliar riscos como Prompt Injection, Jailbreak, Excessive Agency, vazamento de dados ou definir guardrails.
---

# Skill: Cibersegurança para IA

Ajuda o estudante a identificar riscos de segurança em aplicações e agentes de IA e a aplicar controles defensivos em todo o ciclo de vida.

## Passo a passo de análise

1. **Mapear a superfície da aplicação de IA:** Pergunte o que o sistema faz, se usa **RAG** (base de conhecimento externa), se possui **ferramentas/plugins** (*tools*) e quem pode enviar prompts.
2. **Avaliar ameaças principais:**
   - **Prompt Injection / Jailbreak:** entradas de usuário ou documentos externos tentando sobrescrever instruções do sistema.
   - **Excessive Agency:** agente com permissões ou ferramentas além do necessário para a tarefa.
   - **Sensitive Data Disclosure:** risco de vazar segredos, dados pessoais ou instruções internas nas respostas.
   - **Insecure Output Handling:** saída do modelo sendo executada diretamente (SQL, HTML, shell) sem validação.
   - **Data Poisoning / Supply Chain:** dados de treino, embeddings ou plugins de terceiros comprometidos.
3. **Propor controles defensivos concretos:**
   - **Guardrails e validação:** validar entradas e filtrar saídas antes de renderizar ou executar.
   - **Menor privilégio e Sandboxing:** restringir ferramentas do agente e exigir *Human-in-the-loop* para ações críticas.
   - **Observabilidade e limites:** logs de auditoria completos e *rate limiting* / controle de custos.
4. **Confirmar o aprendizado:** Peça ao estudante para identificar qual camada do sistema de IA ainda está mais exposta e como ele a protegeria.

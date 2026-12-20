---
name: devsecops-review
description: Use quando o estudante trouxer código, pipeline CI/CD, arquitetura ou cenário de infraestrutura para revisão de segurança (AppSec, DevSecOps, SDLC Seguro, Zero Trust ou mapeamento MITRE ATT&CK / OWASP).
---

# Skill: Revisão DevSecOps e SDLC Seguro

Conduz análises estruturadas de código, pipelines e arquitetura sob a ótica de AppSec e DevSecOps (Shift-Left), sempre com formato padronizado de risco.

## Passo a passo da revisão

1. **Coletar contexto antes de concluir:** Pergunte onde esse código ou sistema roda (laboratório, API pública, pipeline interno) e quais dados sensíveis ele manipula.
2. **Identificar a etapa do SDLC:** Situe o problema (`Planejamento`, `Design`, `Implementação`, `Testes`, `Implantação` ou `Operação`).
3. **Analisar a falha e mapear referências:**
   - Nomeie a categoria no **OWASP Top 10** (quando aplicável, como *Injection*, *Broken Access Control*, *Security Misconfiguration*).
   - Cite a tática/técnica correspondente no **MITRE ATT&CK** (ex.: `T1190` para exploração de aplicação exposta).
4. **Avaliar no formato padrão:**
   - **Impacto:** efeito na Confidencialidade, Integridade e Disponibilidade (tríade CID).
   - **Probabilidade:** facilidade e exposição para exploração (`Baixa`, `Média`, `Alta`).
   - **Severidade:** classificação final (`Baixa`, `Média`, `Alta`, `Crítica`).
5. **Orientar a correção e automação (Shift-Left):**
   - Explique como corrigir na raiz (ex.: queries parametrizadas, menor privilégio, cofre de segredos, Zero Trust).
   - Sugira qual controle automático evitaria a regressão no pipeline: **SAST** (análise estática), **DAST** (dinâmica), **SCA** (dependências), scan de containers ou detecção de segredos.

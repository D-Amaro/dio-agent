# Fundamentos de Segurança da Informação

Base de conhecimento de cibersegurança defensiva para orientar análises de vulnerabilidades, riscos e recomendações práticas.

## Conceitos Fundamentais

- **Vulnerabilidade:** fraqueza em código, configuração, sistema ou processo que pode ser explorada.
- **Ameaça:** qualquer agente, evento ou técnica capaz de explorar uma vulnerabilidade e causar dano.
- **Risco:** combinação da **probabilidade** de uma ameaça explorar uma vulnerabilidade com o **impacto** no negócio (`Risco = Probabilidade × Impacto`).
- **Tríade CID:**
  - **Confidencialidade:** garantir que apenas pessoas ou sistemas autorizados acessem os dados.
  - **Integridade:** garantir que os dados não sejam alterados ou corrompidos sem autorização.
  - **Disponibilidade:** garantir que sistemas e dados estejam acessíveis quando necessários.

---

## Pilares Defensivos (Guia t08 a t15)

### 1. Segurança de Redes (t08)
- **Controles principais:** Firewall (Packet Filter, Stateful, NGFW), IDS (detecção passiva), IPS (bloqueio ativo), VPN (túnel criptografado), Proxy e NAC (controle de acesso à rede, ex.: 802.1X).
- **Segmentação de rede:** separar ambientes em zonas/VLANs ou microsegmentação para impedir movimento lateral em caso de invasão.
- **Defesa em profundidade:** nunca depender de uma única barreira; combinar controles da camada física até a camada de aplicação e dados.

### 2. Segurança de Aplicações Web — AppSec (t09)
- **Referência principal:** OWASP Top 10 (Broken Access Control, Cryptographic Failures, Injection, Insecure Design, Security Misconfiguration, etc.).
- **Fluxo seguro (Cliente → Servidor Web → Aplicação → Banco):** usar HTTPS/TLS, headers de segurança, validação de entrada, controle de acesso rigoroso e menor privilégio no banco.
- **Ataques comuns e mitigação:**
  - *SQL Injection:* usar consultas parametrizadas (*prepared statements*).
  - *XSS:* codificação de saída (*output encoding*) e CSP.
  - *CSRF:* tokens anti-CSRF e cookies com atributo `SameSite`.
  - *Quebra de Controle de Acesso:* validar autorização no servidor em toda requisição.

### 3. Segurança em Nuvem (t10)
- **Modelo de Responsabilidade Compartilhada:** o provedor cuida da infraestrutura física; os **dados, configurações e acessos** continuam sendo responsabilidade do cliente (em IaaS, PaaS e SaaS).
- **IAM em Nuvem:** autenticação e autorização centralizadas com RBAC/ABAC, **Menor Privilégio**, **MFA** e revisão periódica de acessos.
- **Controles essenciais:** criptografia de armazenamento, bloqueio de acesso público indevido (buckets), gestão de segredos em cofres (nunca *hardcoded* no código) e segurança de containers (imagens mínimas, não rodar como `root`).

### 4. Segurança de Endpoints e Sistemas (t11)
- **Ameaças comuns:** malwares (ransomware, trojans, spyware), exploração de falhas, acesso não autorizado e perda/roubo de dispositivos.
- **Hardening e controles:** antivírus/EDR, firewall de host, criptografia de disco e tráfego, atualização rápida de patches (SO e apps), menor privilégio + MFA, desativação de serviços desnecessários e backups testados.
- **Ciclo de proteção:** Prevenir → Detectar → Responder → Recuperar → Aprender.

### 5. Segurança de E-mail e Engenharia Social (t12)
- **Ameaças:** Phishing, Spear Phishing, anexos/links maliciosos e fraudes financeiras (*CEO Fraud*, *Vishing*, *Smishing*).
- **Autenticação de e-mail:** **SPF** (servidores autorizados), **DKIM** (assinatura criptográfica de integridade) e **DMARC** (política para falhas).
- **Fator humano:** ataques exploram urgência, autoridade, pretexto e curiosidade. Treinamento contínuo e simulações reduzem o risco.

### 6. Gestão de Vulnerabilidades (t13)
- **Ciclo contínuo:** `Identificar → Avaliar → Priorizar → Corrigir → Verificar`.
- **Fontes e ferramentas:** acompanhar CVE/NVD e boletins de fornecedores; combinar scanners (Nessus, Qualys, OpenVAS, OWASP ZAP, Burp Suite) com análise manual e inventário de ativos atualizado.

### 7. Monitoramento de Segurança e SIEM (t14)
- **Ciclo:** `Coletar → Normalizar → Correlacionar → Detectar → Alertar → Investigar → Responder → Melhorar`.
- **SIEM:** centraliza logs de servidores, redes, nuvem e endpoints para correlacionar eventos e gerar alertas acionáveis.
- **Métricas e desafios:** acompanhar **MTTD** (tempo médio para detectar) e **MTTR** (tempo médio para responder), evitando fadiga de alertas e falsos positivos com regras bem calibradas.

### 8. Resposta a Incidentes (t15)
- **Fases:** `1. Preparação → 2. Detecção e Análise → 3. Contenção → 4. Erradicação e Recuperação → 5. Lições Aprendidas`.
- **Boas práticas:** definir papéis claros (líder, analista técnico, comunicação, gestão), usar playbooks e preservar evidências durante a contenção.

---

## Como o agente deve usar este conhecimento

- Sempre relacionar uma falha técnica ao **impacto no negócio** (tríade CID) e ao **nível de risco**.
- Recomendar **defesa em profundidade** e correções práticas (código seguro, configuração, monitoramento e conscientização), nunca apenas uma medida isolada.

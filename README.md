## Francisco Moreira — DevSecOps & Segurança Ofensiva/Defensiva

Consultor independente com foco em segurança de aplicações, hardening de infraestrutura e auditoria de conformidade. Atuei como DevSecOps em plataforma SaaS de produção com stack Node.js, Next.js, PostgreSQL e Redis — identificando e corrigindo vulnerabilidades críticas em ambiente ativo.

---

### O que faço

- **Auditoria de código** — detecção de SSRF, IDOR, injeção, credenciais expostas e falhas de autenticação
- **Hardening de infraestrutura** — Docker, Nginx, fail2ban, auditd, SSH, rate limiting
- **Conformidade LGPD** — mapeamento de dados pessoais, análise de riscos e plano de remediação
- **Monitoramento e resposta** — Grafana, alertas, logs centralizados, análise de incidentes
- **Reconhecimento e pentest** — enumeração de superfície de ataque, análise de headers, varredura de serviços

---

### Resultados reais

| Projeto | Resultado |
|---------|-----------|
| Atualização Next.js 14.2.15 → 14.2.25 | Correção CVE-2025-29927 (bypass de autenticação) |
| Correção SSRF em endpoints de proxy | Eliminação de risco de acesso a serviços internos |
| Hardening de autenticação JWT | Validação de algoritmo, expiração e audience |
| Mapeamento LGPD | 34 colunas com dados pessoais identificadas e documentadas |
| Bloqueio de brute force | 683 tentativas bloqueadas em produção via fail2ban |
| Backup automatizado PostgreSQL | 43 GB protegidos com retenção e validação |

---

### Repositórios

| Repo | Descrição |
|------|-----------|
| [devsecops-toolkit](https://github.com/chaicoo/devsecops-toolkit) | Scripts, checklists e hardening usados em auditorias reais |
| [pentest-recon-tools](https://github.com/chaicoo/pentest-recon-tools) | Ferramenta Python de reconhecimento de superfície de ataque |
| [security-report-templates](https://github.com/chaicoo/security-report-templates) | Templates profissionais de relatórios de segurança |

---

### Stack

```
Segurança:   OWASP Top 10 · SSRF · IDOR · JWT · CVE tracking · pentest manual
Infra:       Docker · Nginx · PostgreSQL · Redis · Linux (Ubuntu/Debian)
Código:      Node.js · Python · JavaScript · Bash · PowerShell
Ferramentas: Grafana · fail2ban · auditd · Prisma · Bull queues
Conformidade: LGPD · análise de risco · documentação técnica
```

---

### Contato

Disponível para consultorias, auditorias e projetos de segurança.

> *Todo código aqui foi escrito e aplicado em ambientes reais — não em tutoriais.*

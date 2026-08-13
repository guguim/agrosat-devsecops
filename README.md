#  AgroSat — DevSecOps Module

**Global Solution 2026 — FIAP | Engenharia de Software**  
**Disciplina:** Cibersegurança  
**Tema:** Segurança Cibernética em Soluções Baseadas no Ecossistema Espacial

---

## Sobre o Projeto

O **AgroSat** é um sistema de monitoramento agrícola via satélite que utiliza dados orbitais para analisar produtividade de culturas, prever perdas e apoiar decisões no agronegócio brasileiro. O sistema consome APIs de imagens satelitais (ex: NASA FIRMS, Sentinel Hub), processa dados meteorológicos e expõe resultados via API REST.

**ODS alinhados:** ODS 2 (Fome Zero), ODS 9 (Inovação), ODS 13 (Ação Climática)

---

## Arquitetura do Pipeline

```
[Código Local] → [Commit/Push] → [GitHub Actions CI] → [Scans de Segurança] → [Deploy]
```

---

## Como o DevSecOps foi integrado

### Controle 1 — Gestão de Segredos (GitHub Secrets)

Todas as credenciais sensíveis do AgroSat (chaves de API satelital, credenciais de banco de dados, tokens de autenticação) são armazenadas como **GitHub Secrets** e jamais aparecem no código-fonte.

As variáveis secretas são injetadas no pipeline via `${{ secrets.NOME_DA_VARIAVEL }}` e nunca expostas em logs.

**Secrets configurados:**
- `SATELLITE_API_KEY` — chave da API de imagens satelitais
- `DB_PASSWORD` — senha do banco de dados de telemetria
- `JWT_SECRET` — chave para assinatura de tokens de autenticação

### Controle 2 — Scan de Dependências (SAST)

O workflow de CI executa automaticamente análise de dependências inseguras com `safety` (Python) ou `npm audit` (Node), bloqueando o pipeline em caso de vulnerabilidades críticas.

---

## Estrutura do Repositório

```
agrosat-devsecops/
├── .github/
│   └── workflows/
│       └── devsecops.yml       # Pipeline CI/CD com controles de segurança
├── docs/
│   └── mapeamento-riscos.md    # Tabela de riscos e controles
├── evidencias/
│   └── simulacao-pipeline.md   # Simulação do pipeline DevSecOps
└── README.md
```

---

## Riscos Mapeados

| Risco | Impacto | Controle |
|---|---|---|
| Vazamento de segredos (API keys) | Acesso não autorizado a dados satelitais | GitHub Secrets |
| Dependências inseguras | Exploração de CVEs conhecidas | Scan automatizado no CI |
| Falta de monitoramento | Ataques não detectados | Logs e alertas no pipeline |
| Permissões excessivas | Escalonamento de privilégios | Princípio do menor privilégio |
| Imagem de container vulnerável | Comprometimento dos ambientes | Scan de imagem no CI |

---

## Evidências

Veja a pasta `/evidencias` para prints e logs da simulação do pipeline.

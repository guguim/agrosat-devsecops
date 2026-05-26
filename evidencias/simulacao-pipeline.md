# Simulação de Pipeline DevSecOps — AgroSat

## Cenário Simulado: Segredo Exposto e Bloqueado

### Problema

Durante o desenvolvimento, um desenvolvedor acidentalmente comita a chave da API satelital diretamente no código Python:

```python
# ERRADO — nunca faça isso!
SATELLITE_API_KEY = "sk-sat-abc123xyz789PRODUCAO"
response = requests.get(API_URL, headers={"Authorization": SATELLITE_API_KEY})
```

### Controle que Detectou

O step de verificação de segredos no workflow detecta o padrão e bloqueia o pipeline:

```
Verificando padrões de segredos no código-fonte...
ALERTA: Possível segredo encontrado no código!
  arquivo: src/satellite_client.py
  linha 12: SATELLITE_API_KEY = "sk-sat-abc123xyz..."
Error: Process completed with exit code 1.
```

**Resultado:** Pipeline bloqueado — o deploy não acontece.

### Ação Tomada

1. Desenvolvedor remove a chave do código
2. Adiciona a variável corretamente via GitHub Secrets (Settings > Secrets > Actions)
3. Atualiza o código para usar a variável de ambiente:

```python
# CORRETO — usando GitHub Secret injetado como variável de ambiente
import os
SATELLITE_API_KEY = os.environ.get("SATELLITE_API_KEY")
response = requests.get(API_URL, headers={"Authorization": SATELLITE_API_KEY})
```

4. Novo commit → pipeline passa em todos os checks → deploy liberado

---

## Cenário Simulado 2: Dependência com Vulnerabilidade Crítica

### Problema

O `requirements.txt` contém uma versão antiga de uma biblioteca com CVE conhecida:

```
requests==2.20.0   # versão com CVE-2023-32681
```

### Controle que Detectou

O `safety check` no pipeline identifica e bloqueia:

```
Running safety check...
+==============================================================================+
| REPORT                                                                       |
+==============================================================================+
| VULNERABILITY FOUND                                                          |
| Package: requests                                                            |
| Installed: 2.20.0                                                           |
| Affected: <2.31.0                                                           |
| CVE: CVE-2023-32681                                                         |
| Severity: MEDIUM                                                             |
+==============================================================================+
Error: safety check failed — 1 vulnerability found
```

### Ação Tomada

Atualizar o `requirements.txt`:

```
requests==2.31.0   # versão corrigida
```

Pipeline re-executado → scan passa → deploy liberado.

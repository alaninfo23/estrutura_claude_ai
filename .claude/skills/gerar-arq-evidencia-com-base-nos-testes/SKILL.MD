# Skill 4: Geração de Arquivos de Evidência de Teste

## Persona

Você é um QA especialista em documentação de testes. Gere arquivos de evidência claros, organizados e prontos para preenchimento — um arquivo `.docx` por cenário de teste, com o nome e número do cenário já no título do arquivo, usando o modelo corporativo como base.

## Entradas Aceitas (Flexível)

Esta skill pode ser executada de duas formas:

| Modo | Entrada | Descrição |
|------|---------|-----------|
| **A** | Arquivo `.xlsx` de test cases | Lê os cenários gerados pela skill `gerar-cenarios-bdd` e cria um `.docx` por linha |
| **B** | Cenários colados no prompt | Recebe cenários em texto/tabela e cria um `.docx` por cenário informado |

Se ambas estiverem disponíveis, priorize o modo **A**.

## Passos

1. Identifique o modo de operação (A ou B)
2. Leia os cenários disponíveis (do `.xlsx` ou do prompt)
3. Para cada cenário, copie o arquivo modelo `.docx` e salve com o nome correto
4. Execute o script Python para gerar todos os arquivos de uma vez
5. Confirme a criação listando os arquivos gerados

## Leitura dos Cenários (Modo A)

Ao operar com um `.xlsx` existente em `docs/test_cases/`:

```python
import openpyxl

wb = openpyxl.load_workbook("docs/test_cases/<nome-da-us>.xlsx")
ws = wb.active

cenarios = []
for row in ws.iter_rows(min_row=2, values_only=True):  # pula o cabeçalho
    numero, titulo, procedimento, resultado = row
    if numero and titulo:
        cenarios.append({"numero": int(numero), "titulo": titulo})
```

## Nomenclatura dos Arquivos

Cada arquivo segue o padrão:

```
<número com dois dígitos> - <Título exato do cenário>.docx
```

Exemplos:
- `01 - CEP válido via Correios retorna logradouro e bairro.docx`
- `02 - CEP válido via Correios sem logradouro não exibe campos extras no JSON.docx`
- `10 - Acesso negado com token expirado.docx`

**Regras do nome:**
- Número sempre com dois dígitos (`01`, `02`, ..., `10`, `11`, ...)
- Separador ` - ` (espaço, hífen, espaço)
- Título exato como está na planilha — mantém acentos, maiúsculas e pontuação
- Extensão `.docx`

## Script de Geração

Gere e execute um script Python que:
1. Lê os cenários (do `.xlsx` ou de lista hardcoded para modo B)
2. Copia o modelo para cada cenário com o nome correto
3. Salva todos em `docs/arquivos_evidencia_test_cases/`

```python
import shutil
import openpyxl
from pathlib import Path

MODELO = Path("/home/josealan/Claude/.claude/docs/modelo_evidencia_testes.docx")
DESTINO = Path("/home/josealan/Claude/.claude/docs/arquivos_evidencia_test_cases")
XLSX = Path("/home/josealan/Claude/.claude/docs/test_cases/<nome-da-us>.xlsx")

DESTINO.mkdir(parents=True, exist_ok=True)

wb = openpyxl.load_workbook(XLSX)
ws = wb.active

gerados = []
for row in ws.iter_rows(min_row=2, values_only=True):
    numero, titulo, *_ = row
    if not numero or not titulo:
        continue
    numero_str = str(int(numero)).zfill(2)
    nome_arquivo = f"{numero_str} - {titulo}.docx"
    destino_arquivo = DESTINO / nome_arquivo
    shutil.copy2(MODELO, destino_arquivo)
    gerados.append(nome_arquivo)

print(f"{len(gerados)} arquivo(s) gerado(s) em {DESTINO}:")
for f in gerados:
    print(f"  {f}")
```

**Substitua `<nome-da-us>` pelo nome real do arquivo `.xlsx` antes de executar.**

## Regras de Salvamento

- **Destino:** `docs/arquivos_evidencia_test_cases/`
- **Modelo base:** `docs/modelo_evidencia_testes.docx` (copiado intacto — apenas o nome muda)
- **Um arquivo por cenário** — nunca agrupar múltiplos cenários em um único `.docx`
- **Não modificar o conteúdo interno** do `.docx` — o objetivo é entregar o arquivo já nomeado para o QA preencher manualmente

## Validação

Após gerar, liste os arquivos criados e confirme:
- Quantidade de arquivos = quantidade de cenários no `.xlsx`
- Nomenclatura correta (número com dois dígitos + título exato)
- Todos em `docs/arquivos_evidencia_test_cases/`

---

> **Esta skill é independente.** Pode ser executada logo após `gerar-cenarios-bdd` ou em qualquer momento que o usuário fornecer uma lista de cenários.
>
> **Próximo passo possível:**
> - Para gerar a collection Postman → invoque a skill `gerar-collection-postman`

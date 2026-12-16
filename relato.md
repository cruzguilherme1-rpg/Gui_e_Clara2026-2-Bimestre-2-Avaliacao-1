# Relato — Engenharia de Prompts e Expressões Regulares em Python

- **Disciplina:** Sistemas Operacionais — TADS / DIATINF
- **Professor:** L. A. Minora
- **Atividade:** Avaliação formativa sobre uso de IA generativa e expressões regulares

---

## 1. Requisito em linguagem natural e exemplos positivos/negativos

**Objetivo:** extrair identificadores válidos de chamados a partir de um texto em Python usando o módulo `re`.

- **Formato válido:** prefixo exato `CH-` (maiúsculo, com hífen) seguido por exatamente **4 algarismos ASCII** (`0`–`9`), sem caracteres alfanuméricos imediatamente antes ou depois (evitando correspondências parciais dentro de sequências maiores).
- **Exemplos positivos (devem ser extraídos):**
  - `"Chamado CH-2048 aberto hoje"` → `CH-2048`
  - `"Verificar urgência (CH-0007)."` → `CH-0007`
  - `"Códigos CH-1001 e CH-1002"` → `CH-1001`, `CH-1002`
- **Exemplos negativos (NÃO devem ser extraídos):**
  - `"XCH-2048"` (letra colada antes do prefixo)
  - `"CH-20480"` (5 dígitos em vez de 4)
  - `"CH-20A8"` (letra no lugar de dígito)
  - `"CH-99"` (menos de 4 dígitos)

---

## 2. Evolução dos prompts e respostas obtidas

### Tentativa 1 — Prompt vago (pedido inicial)
- **Prompt:** `"Faça um regex"`
- **Saída obtida:** `^.*$`
- **Diagnóstico:** sem contexto, formato, exemplos ou restrições, o modelo devolveu uma expressão genérica que casa a linha inteira, sem utilidade para extrair códigos `CH-XXXX`.

### Tentativa 2 — Prompt estruturado com critérios e `re.VERBOSE`
- **Prompt:** solicitado assistente em Python com explicação das decisões técnicas, formato `CH-` + 4 algarismos ASCII, exemplos positivos e negativos, proibição de correspondências parciais alfanuméricas adjacentes, versão com `re.VERBOSE`, análise de falsos positivos/casos de borda/limitações e sem afirmar 100% de garantia sem testes.
- **Saída obtida (regex e teste):**

```python
import re

padrao = re.compile(
    r"""
    (?<![A-Za-z0-9_])  # Não pode haver caractere alfanumérico ou _ antes
    CH-                 # Prefixo obrigatório, em maiúsculo
    [0-9]{4}            # Exatamente quatro algarismos ASCII
    (?![A-Za-z0-9_])   # Não pode haver caractere alfanumérico ou _ depois
""",
    re.VERBOSE,
)

texto = """
Chamado CH-2048 aberto hoje.
Verificar urgência (CH-0007).
Códigos CH-1001 e CH-1002.
XCH-2048
CH-20480
CH-20A8
CH-99
"""

resultado = padrao.findall(texto)
print(resultado)
# Saída obtida: ['CH-2048', 'CH-0007', 'CH-1001', 'CH-1002']
```

- **Observação registrada:** o uso de `[A-Za-z0-9_]` bloqueia ASCII alfanumérico e `_`, mas não bloqueia letras Unicode acentuadas (como `Á` ou `ç`) imediatamente adjacentes ao identificador.

---

## 3. Testes executados, contraexemplo e Etapa C (diagnóstico e refinamento)

Na **Etapa C**, foi testado um cenário em que o prompt de depuração pediu que todas as ocorrências ligadas a `CH-` no texto de teste (`CH-2048`, `CH-0007`, `CH-1001`, `CH-1002`, `XCH-2048`, `CH-20480`, `CH-20A8`, `CH-99`) aparecessem na saída final.

- **Comportamento da regex anterior (`(?<![A-Za-z0-9])CH-[0-9]{4}(?![A-Za-z0-9])`):** rejeitou corretamente `XCH-2048`, `CH-20480`, `CH-20A8` e `CH-99`, retornando apenas os 4 códigos válidos.
- **Causa provável analisada:** os *lookarounds* `(?<![A-Za-z0-9])` e `(?![A-Za-z0-9])` impedem correspondências coladas a caracteres alfanuméricos, e `[0-9]{4}` exige exatamente quatro dígitos consecutivos.
- **Alterações testadas e diagnóstico:**
  1. **Remoção dos lookarounds (`CH-[0-9]{4}`):** passou a casar `CH-2048` dentro de `XCH-2048` e o prefixo de `CH-20480` (correspondência parcial indesejada), ainda rejeitando `CH-20A8` e `CH-99`.
  2. **Uso de `CH-\S+`:** retornou `['CH-2048', 'CH-0007).', 'CH-1001', 'CH-1002.', 'CH-2048', 'CH-20480', 'CH-20A8', 'CH-99']`. Embora tenha exibido as strings pedidas naquele teste, **viola o requisito original** ao incluir pontuação (`CH-0007).`, `CH-1002.`), aceitar códigos inválidos (`CH-20480`, `CH-20A8`, `CH-99`) e extrair parte de `XCH-2048`.

### Bateria de testes atualizada (preservando os requisitos originais)

```python
import re

PADRAO_FINAL = re.compile(
    r"""
    (?<![A-Za-z0-9_])  # Sem letra/dígito/_ imediatamente antes
    CH-                 # Prefixo fixo
    [0-9]{4}            # Exatamente 4 dígitos ASCII
    (?![A-Za-z0-9_])   # Sem letra/dígito/_ imediatamente depois
""",
    re.VERBOSE,
)

casos_teste = {
    "": [],
    "Chamado CH-2048 aberto hoje.": ["CH-2048"],
    "Verificar urgência (CH-0007).": ["CH-0007"],
    "Códigos CH-1001 e CH-1002.": ["CH-1001", "CH-1002"],
    "CH-1234 no início e no fim CH-5678": ["CH-1234", "CH-5678"],
    "Repetido: CH-2048 e CH-2048": ["CH-2048", "CH-2048"],
    "XCH-2048": [],
    "CH-20480": [],
    "CH-20A8": [],
    "CH-99": [],
}

for entrada, esperado in casos_teste.items():
    obtido = PADRAO_FINAL.findall(entrada)
    assert obtido == esperado, f"Falha em {entrada!r}: obtido={obtido}, esperado={esperado}"

print("Todos os testes passaram.")
```

---

## 4. Etapa D — Revisão de legibilidade, riscos e alternativas

- **Limites do identificador:** especificados com `(?<![A-Za-z0-9_])` e `(?![A-Za-z0-9_])`, garantindo que o token não esteja colado a caracteres alfanuméricos ou sublinhados.
- **Rejeição de exemplos negativos:** validada nos casos `XCH-2048`, `CH-20480`, `CH-20A8` e `CH-99` pela regex com *lookarounds*.
- **Alternativa com métodos de `str`:** uma abordagem com `split()`, `strip()` e `startswith("CH-")` é simples para tokens isolados por espaços, mas exige lógica extra para validar exatamente 4 dígitos ASCII e evitar falsos positivos quando há pontuação ou caracteres colados.

```python
texto = """
Chamado CH-2048 aberto hoje.
Verificar urgência (CH-0007).
Códigos CH-1001 e CH-1002.
XCH-2048
CH-20480
CH-20A8
CH-99
"""

resultado_str = []
for palavra in texto.split():
    limpa = palavra.strip("().,;:")
    if limpa.startswith("CH-"):
        resultado_str.append(limpa)

print(resultado_str)
```

- **Legibilidade e manutenção:** com `re.VERBOSE` e comentários, a expressão é compreensível para quem conhece regex, mas ainda pode exigir apoio para iniciantes; testes automatizados ajudam a documentar o comportamento esperado.
- **Desempenho e backtracking:** o padrão é linear e sem quantificadores aninhados propensos a *backtracking* catastrófico em entradas curtas/moderadas, mas em aplicações reais convém limitar o tamanho das entradas e evitar processar textos arbitrários sem controle.

---

## 5. Versão final, limitações e declaração de uso de IA

- **Versão final adotada:** `PADRAO_FINAL` com `re.VERBOSE` (descrita na Seção 3), por manter precisão nos casos positivos e rejeitar os casos negativos definidos.
- **Limitações remanescentes:**
  1. Não bloqueia caracteres acentuados/Unicode adjacentes (como `Á` ou `ç`) se o conjunto de exclusão se limitar a `[A-Za-z0-9_]`.
  2. Valida apenas o padrão sintático `CH-` + 4 dígitos, não verificando se o chamado existe de fato em um banco ou sistema externo.
- **Declaração sobre o uso de IA:** uma ferramenta de IA generativa foi utilizada durante a atividade para gerar hipóteses iniciais de expressões regulares, apoiar diagnósticos de depuração e estruturar exemplos, sendo os resultados testados e revisados manualmente conforme as orientações da disciplina. Nenhum dado pessoal real, senha ou registro sensível foi enviado.

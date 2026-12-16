# Relato — Engenharia de Prompts e Expressões Regulares em Python

- **Disciplina:** Sistemas Operacionais — TADS / DIATINF
- **Professor:** L. A. Minora
- **Atividade:** Avaliação formativa sobre uso de IA generativa e expressões regulares
- **Integrantes:** Guilherme da Silva Cruz e Maria Clara Batista Viana Silva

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
- **Prompt estruturado:**
  > `"Você é um assistente de programação que explica suas decisões. Em Python, proponha uma expressão regular para localizar códigos no formato `CH-` seguido de exatamente quatro algarismos ASCII. Não aceite correspondências parciais quando houver letras ou algarismos imediatamente antes ou depois do código. Considere estes exemplos: positivos `CH-2048`, `(CH-0007)`; negativos `XCH-2048`, `CH-20480`, `CH-20A8`. Explique cada parte da regex, apresente uma versão legível com `re.VERBOSE` e sugira pelo menos três casos de borda. Não afirme que a solução está correta sem testá-la."`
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

Ao ampliar os testes com casos de borda sugeridos na atividade, identificamos uma falha real na regex da Tentativa 2 quando letras acentuadas aparecem coladas ao código.

- **Contraexemplo descoberto:** para a entrada `"Código ÁCH-2048 invalidado"`, a regex `(?<![A-Za-z0-9_])CH-[0-9]{4}(?![A-Za-z0-9_])` extraiu `['CH-2048']` indevidamente, quando o esperado era `[]`.
- **Prompt de refinamento:**
  > `"A regex anterior foi (?<![A-Za-z0-9_])CH-[0-9]{4}(?![A-Za-z0-9_]). Para a entrada 'Código ÁCH-2048 invalidado', obtive ['CH-2048'], mas esperava []. O requisito proíbe qualquer letra (inclusive acentuadas Unicode), algarismo ou sublinhado adjacente ao código. Explique a causa provável, proponha a menor alteração necessária e atualize a lista de testes."`
- **Diagnóstico e alteração feita:** o intervalo `[A-Za-z]` contempla apenas letras ASCII sem acento, ignorando caracteres Unicode como `Á` ou `ç`. No Python 3, o metacaractere `\w` já engloba todas as letras Unicode, dígitos e sublinhado (`_`). Substituindo os *lookarounds* por `(?<!\w)` e `(?!\w)`, o padrão passa a bloquear letras acentuadas mantendo `[0-9]{4}` restrito aos algarismos ASCII.

### Bateria de testes atualizada (preservando os requisitos originais)

```python
import re

PADRAO_FINAL = re.compile(
    r"""
    (?<!\w)    # Sem letra (ASCII ou acentuada), dígito ou _ imediatamente antes
    CH-        # Prefixo fixo em maiúsculo
    [0-9]{4}   # Exatamente 4 dígitos ASCII
    (?!\w)     # Sem letra (ASCII ou acentuada), dígito ou _ imediatamente depois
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
    "Código ÁCH-2048 invalidado": [],
    "CH-2048ç": [],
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

- **Limites do identificador:** especificados com `(?<!\w)` e `(?!\w)`, garantindo que o token não esteja colado a caracteres alfanuméricos (ASCII ou Unicode) nem a sublinhados (`_`).
- **Rejeição de exemplos negativos:** validada nos casos `XCH-2048`, `Código ÁCH-2048 invalidado`, `CH-2048ç`, `CH-20480`, `CH-20A8` e `CH-99` pela bateria automatizada com `assert`.
- **Alternativa com métodos de `str`:** uma abordagem usando `split()`, `strip()` e verificações de tamanho/dígitos funciona bem para palavras separadas por espaços, mas exige tratamento manual de pontuação e ainda falha caso um código apareça embutido entre símbolos não previstos ou sem espaços (ex.: `"status:CH-2048/ok"`), cenário em que a regex é mais direta e segura.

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
    if len(limpa)==7 and limpa.startswith("CH-") and limpa[3:].isascii() and limpa[3:].isdigit():
        resultado_str.append(limpa)

print(resultado_str)
#Saída obtida: ['CH-2048', 'CH-0007', 'CH-1001', 'CH-1002']
```

- **Legibilidade e manutenção:** com `re.VERBOSE` e comentários por linha, a expressão fica clara e fácil de manter; os testes automatizados funcionam como documentação executável do comportamento esperado.
- **Desempenho e backtracking:** o padrão executa em tempo linear e não oferece risco de *backtracking* catastrófico (ReDoS), pois possui tamanho fixo (`CH-` = 3 caracteres e `[0-9]{4}` = 4 caracteres) e não utiliza quantificadores abertos ou aninhados (como `*` ou `+`). Ainda assim, em produção recomenda-se limitar o tamanho máximo dos textos analisados.

---

## 5. Versão final, limitações e declaração de uso de IA

- **Versão final adotada e explicação:** `PADRAO_FINAL` com `re.VERBOSE` (descrita na Seção 3), estruturada em quatro partes:
  1. `(?<!\w)`: *lookbehind* negativo que verifica sem consumir caracteres se não há letra, número ou sublinhado imediatamente antes.
  2. `CH-`: exige a correspondência literal exata do prefixo em letras maiúsculas seguido de hífen.
  3. `[0-9]{4}`: exige exatamente quatro algarismos no intervalo ASCII de `0` a `9` (evitando dígitos de outros alfabetos Unicode aceitos por `\d`).
  4. `(?!\w)`: *lookahead* negativo que garante que não exista letra, número ou sublinhado imediatamente após o quarto dígito.
- **Limitações remanescentes:**
  1. Valida apenas o formato sintático (`CH-` + 4 dígitos), não verificando semanticamente se o identificador existe ou está ativo em um banco de dados.
  2. Como `\w` inclui o caractere de sublinhado (`_`), códigos como `ID_CH-2048` são rejeitados; caso o sistema passasse a usar `_` como separador válido, seria necessário ajustar a classe para `[^\W_]`.
- **Declaração sobre o uso de IA:** uma ferramenta de IA generativa foi utilizada durante a atividade para gerar hipóteses iniciais de expressões regulares, apoiar diagnósticos de depuração e estruturar exemplos, sendo todos os resultados testados e revisados manualmente pela dupla conforme as orientações da disciplina. Nenhum dado pessoal real, senha ou registro sensível foi enviado.

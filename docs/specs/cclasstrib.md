# SDD: Consulta offline de cClassTrib (IBS/CBS)

| Campo | Valor |
|---|---|
| Status | **Rascunho para aprovação** (nenhum código implementado) |
| Módulo | `src/mcp_fiscal_brasil/tabelas/` |
| Banco | `tabelas/data/tabelas_fiscais.db` (mesmo SQLite de NCM/CEST) |
| Base legal | LC 214/2025; Informe Técnico 2025.002 (tabelas de classificação do IBS e da CBS) |
| Data | 2026-12-04 |

---

## 1. Objetivo

Permitir que um agente de IA (ou o usuário via CLI/API) **consulte, pesquise e valide** o
código de Classificação Tributária do IBS e da CBS (`cClassTrib`) **sem depender de internet**,
com rastreabilidade da versão oficial da tabela usada em cada resposta.

**Problema de negócio.** Desde 2026 o grupo `IBSCBS` da NF-e/NFC-e/CT-e/NFS-e exige o par
`CST-IBS/CBS` + `cClassTrib`. Um código errado gera rejeição do documento ou, pior, tributação
incorreta aceita pelo fisco e descoberta só na auditoria. Hoje o projeto lê o grupo `IBSCBS`
do XML (`nfe/xml_parser.py`), mas **não tem nenhuma tabela de cClassTrib** para validar o que leu.

**Analogia contábil.** O `cClassTrib` é o "plano de contas" da tributação do consumo: cada
código aponta para um dispositivo da LC 214/2025 e carrega atributos (redução de alíquota,
grupos obrigatórios no XML, documentos em que pode ser usado). Validar a nota sem essa tabela é
como conciliar um razão sem o plano de contas.

## 2. Escopo

### Dentro (MVP)
1. ETL que lê o **arquivo oficial** da tabela cClassTrib e grava no SQLite.
2. Três tools MCP offline: consultar, pesquisar/listar e validar.
3. Metadados de versão (qual informe técnico, data, hash do arquivo) devolvidos em toda resposta.
4. Suporte a vigência (`dIniVig`/`dFimVig`): consulta "na data X".
5. Testes automatizados com fixture própria (sem depender do arquivo oficial no CI).

### Fora (fases seguintes, explicitamente)
| Item | Fase | Motivo do adiamento |
|---|---|---|
| Tabela `cCredPres` (crédito presumido) | 2 | Mesmo padrão de ETL; entra depois que o MVP estabilizar |
| Validar `cClassTrib` dentro de `parse_nfe_xml` / `validar_nfe` | 2 | Depende do MVP; muda contrato de tools existentes |
| Cálculo de IBS/CBS (alíquota × base) | — | Já existe a Calculadora oficial da RFB; risco alto de divergência |
| Sugestão de cClassTrib a partir de NCM/NBS ou descrição (IA) | 3 | Exige base de conhecimento e revisão humana; não é tabela |
| Atualização automática via API da RFB | 3 | Exige rede; o MVP é offline por definição |

## 3. Personas e fluxos

### Fluxo A: consultar um código conhecido
```
Usuário: "O que é o cClassTrib 200003?"
  -> agente chama consultar_cclasstrib(codigo="200003")
  -> loader busca no SQLite a linha vigente na data de hoje
  -> resposta: CST, nome, descrição, artigo LC 214, tipo de alíquota, % redução,
     documentos permitidos, vigência, versão da tabela
```

### Fluxo B: descobrir o código certo
```
Usuário: "Qual cClassTrib uso para venda com redução de 60% em NFC-e?"
  -> agente chama listar_cclasstrib(cst="200", documento="NFCe", texto="60%")
  -> retorna lista resumida (código, nome, % redução) ordenada por código
  -> agente apresenta opções; a decisão final é do usuário (RN08)
```

### Fluxo C: validar o par informado na nota
```
ERP/usuário informa: CST=200, cClassTrib=200003, documento=NFe, data=2026-12-01
  -> agente chama validar_cclasstrib(...)
  -> checa RN01 a RN05 e devolve valido=true/false + lista de erros/alertas
```

## 4. Funcionalidades (contrato das tools)

### 4.1 `consultar_cclasstrib`
| Parâmetro | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `codigo` | str | sim | 6 dígitos; aceita pontuação (`200.003`), que é removida |
| `data_referencia` | str (AAAA-MM-DD) | não | padrão: hoje |

Retorno (`CClassTribResponse`): `cclasstrib`, `cst`, `descricao_cst`, `nome`, `descricao`,
`artigo_lc214`, `tipo_aliquota`, `p_red_ibs`, `p_red_cbs`, `indicadores` (grupos do XML),
`documentos` (lista), `vigencia_inicio`, `vigencia_fim`, `anexo`, `fonte` (bloco de versão).

Erros: formato inválido -> `FiscalValidationError`; não encontrado ou fora de vigência ->
`FiscalValidationError` com mensagem que diz **qual versão da tabela** foi consultada.

### 4.2 `listar_cclasstrib`
| Parâmetro | Tipo | Obrigatório | Regra |
|---|---|---|---|
| `cst` | str | não | 3 dígitos |
| `documento` | str | não | um de: NFe, NFCe, CTe, CTeOS, BPe, NF3e, NFCom, NFSe... (lista vem do banco) |
| `texto` | str | não | busca em nome + descrição; máx. 200 caracteres |
| `data_referencia` | str | não | padrão: hoje |
| `limite` | int | não | padrão 50, máx. 200 |

Pelo menos um filtro é obrigatório (evita despejar a tabela inteira no contexto do LLM).

### 4.3 `validar_cclasstrib`
| Parâmetro | Tipo | Obrigatório |
|---|---|---|
| `cst` | str | sim |
| `cclasstrib` | str | sim |
| `documento` | str | não |
| `data_referencia` | str | não |

Retorno: `valido: bool`, `erros: list[str]`, `alertas: list[str]`, `registro` (o mesmo da 4.1, se existir), `fonte`.

### 4.4 `info_tabela_cclasstrib` (opcional, barata)
Sem parâmetros. Devolve versão, data de publicação, data de carga, quantidade de registros e hash.
Serve para o agente avisar "sua base está na v1.40, a atual pode ser mais nova".

## 5. Dados

### 5.1 Fonte oficial
Arquivo da tabela cClassTrib publicado no **Portal Nacional da NF-e, aba "Documentos" >
"Diversos"** (também espelhado nos portais DF-e via SVRS), junto com o Informe Técnico
2025.002. A tabela é revisada com frequência (houve versões em jan, abr, jun e out/2026).

### 5.2 Colunas esperadas no arquivo oficial (HIPÓTESE, validar na Etapa 0)
> Este SDD foi escrito sem acesso ao arquivo (rede bloqueada no ambiente). Os nomes abaixo
> são os conhecidos das versões publicadas e **devem ser conferidos coluna a coluna** antes do
> código. O ETL usará um mapa `COLUNA_ARQUIVO -> campo_interno`, então ajustar nomes é barato.

| Coluna (arquivo) | Campo interno | Observação |
|---|---|---|
| `CST-IBS/CBS` | `cst` | 3 dígitos |
| `Descrição CST-IBS/CBS` | `descricao_cst` | |
| `cClassTrib` | `cclasstrib` | 6 dígitos; 3 primeiros = CST |
| `Nome cClassTrib` | `nome` | |
| `Descrição cClassTrib` | `descricao` | |
| `LC 214/25` | `artigo_lc214` | dispositivo legal |
| `Tipo de Alíquota` | `tipo_aliquota` | texto do arquivo, sem normalizar no MVP |
| `pRedIBS` / `pRedCBS` | `p_red_ibs` / `p_red_cbs` | percentual de redução |
| `ind_gTribRegular`, `ind_gCredPresOper`, `ind_gMono*`, `ind_gEstornoCred` | tabela `cclasstrib_indicador` | grupos exigidos no XML |
| `ind_NFe`, `ind_NFCe`, `ind_CTe`, ... | tabela `cclasstrib_documento` | um registro por documento permitido |
| `dIniVig` / `dFimVig` | `vig_inicio` / `vig_fim` | `vig_fim` nulo = vigente |
| `Anexo` | `anexo` | anexo da LC, quando houver |

**Decisão de modelagem:** indicadores e documentos ficam em **tabelas filhas (formato longo)**,
não em colunas. Quando a Receita criar um documento novo (já aconteceu), o ETL só insere linhas
e não exige migração de schema.

### 5.3 Schema SQLite (proposta)
```sql
CREATE TABLE IF NOT EXISTS cst_ibscbs (
    cst         TEXT PRIMARY KEY,          -- 3 dígitos
    descricao   TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS cclasstrib (
    cclasstrib     TEXT NOT NULL,          -- 6 dígitos
    vig_inicio     TEXT NOT NULL,          -- ISO AAAA-MM-DD
    vig_fim        TEXT,                   -- NULL = vigente
    cst            TEXT NOT NULL REFERENCES cst_ibscbs(cst),
    nome           TEXT NOT NULL,
    descricao      TEXT NOT NULL,
    artigo_lc214   TEXT,
    tipo_aliquota  TEXT,
    p_red_ibs      REAL,
    p_red_cbs      REAL,
    anexo          TEXT,
    PRIMARY KEY (cclasstrib, vig_inicio)
);

CREATE TABLE IF NOT EXISTS cclasstrib_documento (
    cclasstrib  TEXT NOT NULL,
    vig_inicio  TEXT NOT NULL,
    documento   TEXT NOT NULL,             -- 'NFe', 'NFCe', 'CTe', ...
    PRIMARY KEY (cclasstrib, vig_inicio, documento)
);

CREATE TABLE IF NOT EXISTS cclasstrib_indicador (
    cclasstrib  TEXT NOT NULL,
    vig_inicio  TEXT NOT NULL,
    indicador   TEXT NOT NULL,             -- 'gTribRegular', 'gCredPresOper', ...
    PRIMARY KEY (cclasstrib, vig_inicio, indicador)
);

CREATE TABLE IF NOT EXISTS tabela_versao (
    tabela         TEXT PRIMARY KEY,       -- 'cclasstrib'
    versao_fonte   TEXT NOT NULL,          -- ex.: 'IT 2025.002 v1.71'
    publicada_em   TEXT,
    carregada_em   TEXT NOT NULL,
    sha256_arquivo TEXT NOT NULL,
    registros      INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_cclasstrib_cst ON cclasstrib(cst);
```

A chave composta `(cclasstrib, vig_inicio)` guarda o **histórico**, porque uma nota de março/2026
precisa ser validada contra a regra vigente em março, não contra a de hoje. É a mesma lógica
de "saldo na data-base" da contabilidade.

## 6. Regras de negócio

| ID | Regra | Tipo |
|---|---|---|
| RN01 | `cclasstrib` tem exatamente 6 dígitos numéricos após remover `.`, `-`, espaço | erro |
| RN02 | Os 3 primeiros dígitos do `cclasstrib` devem ser iguais ao `cst` informado | erro |
| RN03 | Deve existir linha com `vig_inicio <= data_referencia` e (`vig_fim` nulo ou `>= data_referencia`) | erro |
| RN04 | Se `documento` foi informado, deve constar em `cclasstrib_documento` | erro |
| RN05 | Se `tipo_aliquota` indica redução e `p_red_*` está vazio (ou o contrário) | alerta (inconsistência da própria tabela, não do usuário) |
| RN06 | Código não encontrado **nunca** é preenchido por inferência; responde "não encontrado na versão X" | princípio |
| RN07 | Toda resposta inclui o bloco `fonte` (versão, data de carga, hash) | auditabilidade |
| RN08 | `listar_cclasstrib` sugere opções; a descrição da tool deixa claro que a escolha é do contribuinte | responsabilidade |
| RN09 | Se `tabela_versao.carregada_em` tiver mais de 90 dias, incluir alerta "tabela possivelmente desatualizada" | alerta |

## 7. Arquitetura (onde cada peça entra)

```
Arquivo oficial (CSV exportado do XLSX)
        |
        v
scripts/build_tabelas_db.py --cclasstrib arquivo.csv --cclasstrib-versao "IT 2025.002 v1.71"
        |  (mapa de colunas, normalização, hash, carga transacional)
        v
tabelas/data/tabelas_fiscais.db  [cst_ibscbs, cclasstrib, *_documento, *_indicador, tabela_versao]
        |
        v
tabelas/loader.py      -> buscar_cclasstrib(), listar_cclasstrib(), info_versao()   (SQL puro)
tabelas/schemas.py     -> CClassTribResponse, CClassTribValidacaoResponse, FonteTabela
tabelas/tools.py       -> regras RN01-RN09 + FiscalValidationError
tabelas/_tools.py      -> registro das 3 ou 4 tools no FastMCP (padrão register(app))
        |
        v
server.py (já chama tabelas_tools.register(app), nada muda)
```

Segue exatamente o padrão já usado por NCM/CEST: camada de dados (`loader`) separada da regra
(`tools`) e do protocolo (`_tools`). Nenhuma dependência nova em runtime.

## 8. Decisões pendentes (preciso do seu OK)

| # | Decisão | Recomendação | Alternativa |
|---|---|---|---|
| D1 | Formato de entrada do ETL | **CSV** (`;`, UTF-8) exportado do XLSX oficial, sem dependência nova | `openpyxl` como dependência `dev` para ler o XLSX direto |
| D2 | Distribuir a tabela completa dentro do pacote? | **Sim**: é dado público, pequeno (centenas de linhas) e o valor do produto é estar offline | Distribuir vazio e exigir que o usuário rode o ETL (pior experiência) |
| D3 | Guardar histórico de versões | **Sim**, via `vig_inicio` (MVP) | Só a versão vigente (mais simples, mas quebra a validação de notas antigas) |
| D4 | Nome da validação | **Tool nova `validar_cclasstrib`** | Estender `validar_cst` (mudaria o contrato de uma tool publicada) |

## 9. Plano de execução (fatias pequenas, um commit cada)

| Etapa | Entrega | Critério de aceite |
|---|---|---|
| 0 | Baixar o arquivo oficial mais recente e conferir as colunas da seção 5.2 | Mapa de colunas confirmado e registrado neste SDD |
| 1 | DDL + função de carga no `build_tabelas_db.py` | `python scripts/build_tabelas_db.py --cclasstrib x.csv` popula as 5 tabelas; rodar 2x não duplica |
| 2 | `loader.py` + testes do loader com fixture CSV de ~10 linhas | busca por código, por vigência, por documento |
| 3 | `schemas.py` + `tools.py` (RN01 a RN09) + testes | cada RN tem ao menos um teste positivo e um negativo |
| 4 | `_tools.py` (registro MCP) + teste de registro | tools aparecem na listagem do servidor |
| 5 | Banco bundled com a tabela oficial + docs (`docs/modules/tabelas.md`, README) | README diz a versão carregada; contagem bate com o arquivo |

## 10. Riscos

| Risco | Impacto | Mitigação |
|---|---|---|
| Tabela oficial muda a cada poucos meses | resposta desatualizada com aparência de certeza | RN07 + RN09 + `info_tabela_cclasstrib`; ETL idempotente para recarga rápida |
| Nomes de colunas mudam entre versões | ETL quebra | mapa de colunas explícito + erro claro listando colunas ausentes |
| LLM "inventar" um cClassTrib plausível | tributação errada | RN06: nunca inferir; a tool devolve erro, não palpite |
| Usuário tratar sugestão como parecer | risco fiscal | RN08 + aviso na descrição da tool |
| Repetir o problema do NCM (README promete, banco tem amostra) | perda de credibilidade | Etapa 5 só fecha com a tabela **completa** e a versão escrita no README |

# Pacote de Replicação — Revisão Sistemática da Literatura (RSL)

**Título do Estudo:** Métricas de Grafos e Otimização Combinatória Aplicadas à Resiliência e Alocação de Recursos em Malhas Rodoviárias: Uma Revisão Sistemática da Literatura

**Autores:**
* **Valter Machado Junior** — Programa de Pós-Graduação em Ciência da Computação (PPGCC), Universidade Tecnológica Federal do Paraná (UTFPR), Campo Mourão – PR, Brasil (`valterjunior@alunos.utfpr.edu.br`)
* **Lucas Rennan Miranda Hrysyk** — Programa de Pós-Graduação em Ciência da Computação (PPGCC), Universidade Tecnológica Federal do Paraná (UTFPR), Campo Mourão – PR, Brasil (`lucashrysyk@alunos.utfpr.edu.br`)

---

## 1. Visão Geral

Este repositório contém o pacote de laboratório e replicação (*replication package*) da Revisão Sistemática da Literatura (RSL) conduzida segundo as diretrizes de Kitchenham e Charters (2007) e relatada conforme o protocolo PRISMA 2020 (Page et al., 2021). O objetivo do estudo é mapear e sintetizar as evidências científicas sobre a integração entre métricas de teoria dos grafos, modelos de simulação de falhas, estatística espacial em rede e modelos de otimização combinatória voltados à resiliência e à alocação de recursos em malhas rodoviárias.

### Questões de Pesquisa

* **QP1:** Quais métricas de teoria dos grafos (por exemplo, intermediação de arestas e centralidades) e modelos de simulação de falhas e de vulnerabilidade são mais utilizados na literatura para identificar gargalos em malhas rodoviárias?
* **QP2:** De que maneira modelos de otimização combinatória (como MCLP e $p$-mediana) e métodos de estatística espacial em rede são combinados para alocar postos de atendimento e equipamentos de segurança em redes viárias?

---

## 2. Estrutura do Repositório

```text
rsl-resiliencia-alocacao-rodovias/
├── 01_protocolo_e_busca/
│   ├── strings_busca_scopus.txt           # String de busca e parâmetros de consulta
│   ├── estudos_referencia.pdf             # Conjunto de controle (QGS — 15 estudos)
│   └── exportacao_bruta/                  # Registros originais exportados das bases
│       └── export_496222ec-c030-43e3-b1f5-9e27194d0575_...
├── 02_triagem_selecao/
│   ├── Rayyan_RSL_457_2026-12-08..csv     # Decisões de triagem (I1-I3, E1-E9) e mapeamento Nível 2
│   └── customizations_log.csv             # Histórico de rótulos e critérios aplicados no Rayyan
├── 03_extracao_e_qualidade/
│   ├── Parsifal_extracao_2026-12-09.xls   # Exportação completa do Parsifal (n = 73 + Berman 2007)
│   └── Tabelas_RSL_2026-12-09.xlsx        # Tabelas de síntese (Tab1 a Tab4) e notas QA usadas no artigo
└── README.md
```

### Descrição dos Diretórios

1. **`01_protocolo_e_busca/`**
   * `strings_busca_scopus.txt`: reúne a string de busca estruturada e os filtros aplicados na base **Scopus** (exportada em 17/11/2026; a string correspondente da **Web of Science Core Collection**, exportada em 15/11/2026, também está documentada no Apêndice A do artigo).
   * `estudos_referencia.pdf`: apresenta o conjunto de controle (*Quasi-Gold Standard* — QGS) composto por 15 estudos de referência indicados por especialista (sensibilidade de $87\%$ no Scopus e $93\%$ na Web of Science), complementado por 2 estudos adicionais de verificação independente (*Snyder e Daskin, 2005*; *Taylor et al., 2006*).
   * `exportacao_bruta/`: armazena a planilha original exportada das bases de dados (`export_496222ec-...`).

2. **`02_triagem_selecao/`**
   * `Rayyan_RSL_457_2026-12-08..csv`: contém os registros da triagem cega realizada no **Rayyan** ($n = 457$ após remoção de 325 duplicatas no Zotero), incluindo a amostra de calibração de $50$ registros entre os dois revisores (concordância bruta de $92\%$ e $\kappa = 0{,}67$), as justificativas de exclusão dos $122$ artigos descartados e os rótulos de classificação do **Nível 2** ($n = 231$ estudos primários mapeados pelo resumo) e das $23$ revisões de contexto.
   * `customizations_log.csv`: registro das customizações de rótulos e motivos de exclusão configurados no ambiente Rayyan.

3. **`03_extracao_e_qualidade/`**
   * `Parsifal_extracao_2026-12-09.xls`: matriz completa de extração exportada do **Parsifal** referente ao núcleo do **Nível 1** ($n = 74$ estudos: $73$ lidos na íntegra e $1$ avaliado pelo resumo com anuência docente, *Berman et al., 2007*), dividida entre **QP1** ($n = 33$) e **QP2** ($n = 41$).
   * `Tabelas_RSL_2026-12-09.xlsx`: abas consolidadas (`Tab1` a `Tab4`) com os cruzamentos quantitativos e a distribuição das notas de avaliação de qualidade (`QA1` a `QA5`) utilizadas nas tabelas e figuras do artigo.

---

## 3. Resumo Quantitativo do Fluxo PRISMA 2020

| Etapa do Fluxo | Quantidade | Observações |
| :--- | :---: | :--- |
| **Registros identificados nas bases** | **782** | Scopus ($377$) + Web of Science ($405$) |
| **Duplicatas removidas (Zotero)** | **325** | — |
| **Registros triados (título e resumo)** | **457** | Triagem no Rayyan ($\kappa = 0{,}67$ na amostra de $n = 50$) |
| **Excluídos na triagem** | **122** | Critérios E1 a E9 |
| **Estudos elegíveis após triagem** | **335** | Divididos em Nível 1 ($81$), Nível 2 ($231$) e Revisões ($23$) |
| **Excluídos na leitura completa (Nível 1)** | **7** | $5$ por texto completo indisponível (E4) e $2$ fora do escopo (I1) |
| **Núcleo com extração e QA (Nível 1)** | **74** | QP1 ($n = 33$) e QP2 ($n = 41$); $73$ na íntegra + $1$ pelo resumo |
| **Mapeados pelo resumo (Nível 2)** | **231** | Classificados por QP, tipo de perturbação, escala da rede e país |
| **Revisões de contexto** | **23** | Utilizadas para fundamentação e posicionamento |

---

## 4. Critérios de Seleção e Avaliação de Qualidade

### Critérios de Inclusão e Exclusão
* **I1:** Trata de redes rodoviárias, ou de redes de transporte ou instalações cujo modelo se aplica ao transporte rodoviário (incluindo regra de fronteira documentada na Seção 3.4 do artigo).
* **I2:** Usa métrica de grafo, modelo de vulnerabilidade ou resiliência, ou modelo de localização ou otimização.
* **I3:** Artigo de periódico ou revisão, em inglês.
* **E1–E9:** Foco exclusivo em outro modo ou infraestrutura (E1); segurança viária sem análise de rede (E2); sem modelo nem métrica (E3); texto completo indisponível (E4); duplicado ou versão anterior (E5–E6); artigo retratado (E7); apenas roteamento sem localização nem análise de rede (E8); sem contexto de disrupção, desastre ou emergência (E9).

### Avaliação da Qualidade (Nível 1, $n = 74$)
Cada estudo do núcleo foi pontuado em cinco questões (`Sim = 1,0`; `Parcial = 0,5`; `Não = 0,0`; nota máxima $= 5{,}0$; nota de corte $= 2{,}5$):
* **QA1:** O objetivo está claramente definido?
* **QA2:** O método é descrito de forma reprodutível?
* **QA3:** O estudo é aplicado a uma rede real ou a uma instância de teste conhecida?
* **QA4:** Os resultados são validados ou comparados com outra abordagem?
* **QA5:** As limitações são discutidas?

---

## 5. Como Citar

Caso utilize os dados ou protocolos deste repositório, por favor cite o artigo correspondente:

```bibtex
@unpublished{machadojunior2026rsl,
  author = {Machado Junior, Valter and Hrysyk, Lucas Rennan Miranda},
  title  = {M{\'e}tricas de Grafos e Otimiza{\c{c}}{\~a}o Combinat{\'o}ria Aplicadas {\`a} Resili{\^e}ncia e Aloca{\c{c}}{\~a}o de Recursos em Malhas Rodovi{\'a}rias: Uma Revis{\~a}o Sistem{\'a}tica da Literatura},
  note   = {Programa de P{\'o}s-Gradua{\c{c}}{\~a}o em Ci{\^e}ncia da Computa{\c{c}}{\~a}o, Universidade Tecnol{\'o}gica Federal do Paran{\'a} (UTFPR), Campo Mour{\~a}o},
  year   = {2026}
}
```

---

## 6. Licença

Os dados e documentos deste pacote de replicação são disponibilizados sob a licença **Creative Commons Attribution 4.0 International (CC BY 4.0)**.
# ENANCIB Open Database

<p align="left">
  <a href="https://doi.org/10.5281/zenodo.23593583"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23593583.svg" alt="Zenodo DOI"></a> <a href="#resumo-técnico"><img src="https://img.shields.io/badge/Status-Completo-brightgreen" alt="Status"></a> <img src="https://img.shields.io/badge/Registros-7595-blue" alt="Registros"> <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-CC_BY--NC--SA_4.0-lightgrey" alt="CC BY-NC-SA 4.0"></a>
</p>

Base de dados aberta com os 7.595 trabalhos apresentados nas 26 edições do Encontro Nacional de Pesquisa e Pós-Graduação em Ciência da Informação (ENANCIB, 1994–2026), unificando o portal oficial da ANCIB, a base histórica BENANCIB/BRAPCI e a Base ABCDM (FCI/UnB).

---

## Resumo Técnico

| Atributo | Valor |
| :--- | :--- |
| **Fonte primária** | Portal OJS ANCIB (2021–2026), BENANCIB/BRAPCI (1994–2019) e Base ABCDM/UnB |
| **Cobertura** | `1994–2026` — `26/26` edições/anos |
| **Registros** | `7595` artigos (`99.9%` com PDF/arquivo, `97.0%` com resumo) |
| **Status** | 🟢 **Completo** (`CI: OK`, 0 duplicados, SHA-256 verificado) |
| **Completude** | Autores `100.0%` · Resumos `97.0%` · Keywords `75.7%` · PDF `99.9%` |
| **Paridade de formatos** | 100% sincronizado (JSON, CSV e SQLite + FTS5) |
| **Preservação** | Hash SHA-256 em [`provenance.json`](provenance.json) · Zenodo: [`10.5281/zenodo.23593583`](https://doi.org/10.5281/zenodo.23593583) |

---

## Cobertura por Ano / Edição

- **Edições / anos catalogados:** `26/26` (`100.0%`)  
- **Lacunas identificadas:** Nenhuma lacuna no período.

`🟢 Presente` · `🔴 Lacuna na fonte` · `⚪ Ano sem edição`

```text
1994–2004 | 🟢 1994(22) 🟢 1995(56) ⚪ 1996(—) 🟢 1997(133) ⚪ 1998(—) ⚪ 1999(—) 🟢 2000(246) ⚪ 2001(—) ⚪ 2002(—) 🟢 2003(139) ⚪ 2004(—)
2005–2015 | 🟢 2005(126) 🟢 2006(106) 🟢 2007(185) 🟢 2008(151) 🟢 2009(198) 🟢 2010(248) 🟢 2011(257) 🟢 2012(315) 🟢 2013(317) 🟢 2014(333) 🟢 2015(296)
2016–2026 | 🟢 2016(386) 🟢 2017(389) 🟢 2018(444) 🟢 2019(489) ⚪ 2020(—) 🟢 2021(342) 🟢 2022(322) 🟢 2023(421) 🟢 2024(479) 🟢 2025(599) 🟢 2026(596)
```

---

## Estrutura dos Dados

Arquivos prontos para uso em `data/`:
- `data/enancib_articles.json` — Matriz completa conforme [`schemas/article.v1.schema.json`](schemas/article.v1.schema.json).
- `data/enancib_articles.csv` — Tabela UTF-8 com BOM (compatível com Excel, R e pandas).
- `data/enancib_articles.sqlite` — Banco SQLite3 com tabela `articles` e índice full-text `articles_fts`.

**Campos principais:** `id`, `doi`, `title`, `authors`, `year`, `abstract`, `keywords`, `url`, `pdf_url`, além de `issue` (edição), `section` (Grupo de Trabalho GT 1–12), `tools`, `data_sources`, `usage_stages`.

---

## Uso Rápido

```python
import pandas as pd
df = pd.read_json("data/enancib_articles.json")
print(len(df), df["year"].min(), df["year"].max())
```

```bash
sqlite3 data/enancib_articles.sqlite "SELECT year, COUNT(*) FROM articles GROUP BY year ORDER BY year;"
```

---

## Notas e Limitações

- Anos marcados com `⚪` (`1996, 1998, 1999, 2001, 2002, 2004, 2020`) correspondem a anos sem edição oficial do evento.
- Cobertura de resumos de `97,0%` (`230` trabalhos históricos sem resumo na fonte original permanecem `null`).
- Trabalhos sem DOI atribuído na fonte mantêm `doi: "N/A"` com identificador canônico próprio (nenhum DOI foi fabricado).
- Acervo completo de PDFs (~3,49 GB) arquivado fora do Git e preservado no pacote do Zenodo.

---

## Citação e Licença

```bibtex
@misc{enancib_open_database_2026,
  author       = {BRAN Org},
  title        = {ENANCIB Open Database},
  year         = {2026},
  publisher    = {BRAN Org},
  doi          = {10.5281/zenodo.23593583},
  url          = {https://doi.org/10.5281/zenodo.23593583}
}
```

**ABNT:** BRAN ORG. **ENANCIB Open Database**. 2026. DOI: 10.5281/zenodo.23593583. Disponível em: `<https://doi.org/10.5281/zenodo.23593583>`.

Dados sob [CC BY-NC-SA 4.0](LICENSE) (uso acadêmico e científico com atribuição); scripts em `scripts/` sob GPL-3.0.

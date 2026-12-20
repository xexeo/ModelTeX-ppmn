# ModelTeX-ppmn

Pacote LaTeX/TikZ para diagramas de proveniência e linhagem da família [ModelTeX](https://github.com/xexeo/ModelTeX). A versão 0.2.0 representa conceitos selecionados do [PPMN 1.0 da OMG](https://www.omg.org/spec/PPMN/1.0) com os símbolos identificados no manual.

[Manual em PDF](docs/manual.pdf) · [Exemplos em PDF](docs/demo.pdf) · [Código dos exemplos](examples/demo.tex)

## Cobertura

| Conceito | Comando |
| --- | --- |
| Entidade rastreada | PPMNEntity |
| Ocorrência de atividade | PPMNActivityOccurrence |
| Parte envolvida | PPMNParty |
| Entrada e saída de uma ocorrência | PPMNInput, PPMNOutput |
| Parte que desempenha a atividade | PPMNPerformer |
| Transição entre ocorrências | PPMNTransition |
| Derivação explícita entre entidades | PPMNDerivedFrom |
| Atribuição de uma entidade a uma parte | PPMNAttributedTo |
| Parte que detém a entidade | PPMNCustody |

A entrada liga a entidade à ocorrência na direção em que os dados fluem. A derivação aponta da entidade derivada para sua fonte. O pacote adota uma notação gráfica própria nesta versão. A verificação dos símbolos gráficos oficiais, a expansão da cadeia de custódia e o intercâmbio de modelos ficam para versões posteriores.

## Instalação e uso

Coloque [modeltex-ppmn.sty](modeltex-ppmn.sty) e [modeltex-base.sty](https://github.com/xexeo/ModelTeX-base/blob/main/modeltex-base.sty) ao lado do documento ou na sua árvore TeX. A versão de ModelTeX-base usada na verificação foi a **0.4.1**.

Carregue o pacote com \usepackage{modeltex-ppmn}. Este trecho declara uma fonte, uma ocorrência e sua saída.

    \begin{ppmndiagram}
      \PPMNEntity{sales}{Registro de vendas}
      \PPMNActivityOccurrence[right=14mm of sales]{merge}{Consolidar}
      \PPMNEntity[right=14mm of merge]{report}{Relatório}
      \PPMNInput{merge.w}{sales.e}
      \PPMNOutput{merge.e}{report.w}
    \end{ppmndiagram}

O [exemplo completo](examples/demo.tex) mostra duas fontes, duas etapas, a equipe responsável e uma vista da linhagem do relatório. O manual descreve a ordem dos argumentos, os estilos TikZ e as opções de roteamento.

## Build

Execute na raiz do repositório. A fonte editável é [modeltex-ppmn.dtx](modeltex-ppmn.dtx). O manual usa fvextra para permitir a quebra de linhas longas.

    latex modeltex-ppmn.ins
    pdflatex -jobname=demo-pdftex examples/demo.tex
    lualatex -jobname=demo-luatex examples/demo.tex
    lualatex modeltex-ppmn.dtx
    lualatex modeltex-ppmn.dtx

Licença [LPPL 1.3c ou posterior](LICENSE.md).

# Organizador de Declaração de Imposto de Renda (Master App)

Planilha desenvolvida no Microsoft Excel com interface estilo aplicativo (dashboard com menu lateral e navegação guiada entre abas) para centralizar, validar e organizar os dados exigidos na declaração anual do Imposto de Renda Pessoa Física (IRPF).
- [Organizador de Declaração de Imposto de Renda.xlsx](./Organizador%20de%20Declara%C3%A7%C3%A3o%20de%20Imposto%20de%20Renda.xlsx)

## Principais Funcionalidades

  - Navegação Estilo App: Menu lateral interativo e botões de ação (<- ANTERIOR e PRÓXIMO ->) que guiam o preenchimento passo a passo.
  - Validação de Dados Integrada: Listas suspensas pré-configuradas com códigos oficiais de instituições financeiras (Febraban/Bacen) e respostas padronizadas (SIM/NÃO), reduzindo erros de digitação.
  - Cálculo Automático de Saldos: Soma instantânea do patrimônio/rendimentos declarados em diferentes bancos.
  - Controle de Comprovantes: Campo dedicado para vincular os nomes ou caminhos dos arquivos PDF anexos (cef.pdf, itaú.pdf, btg.pdf, etc.).
  - Registro Cronológico de Entradas: Tabela estruturada para lançamento mês a mês de holerites e notas bancárias.

## Visão Geral e Telas do Sistema

### 1. Dados do Titular (TÍTULAR)

Tela inicial dedicada ao cadastro completo das informações pessoais e de endereço do contribuinte, incluindo campos específicos para cônjuge, dependência, residência no exterior e histórico de alterações em relação à entrega anterior.

(![Texto](imagens/01-dados-titular.png)) 

### 2. Informe de Rendimentos Bancários (INFORMES)

Seção voltada para o consolidado financeiro por instituição bancária. Conta com seleção automática de bancos via lista suspensa (com dicas de preenchimento), cálculo automático do valor total acumulado e espaço para referência dos comprovantes em PDF.

(![Texto](imagens/02-informe-bancario.png)) 


### 3. Notas Bancárias ou Extrato de Holerites (NOTAS)

Tabela organizada com filtros para o lançamento detalhado de todas as receitas e entradas mensais, categorizadas por Data, Categoria (ex.: Holerite) e Valor.

(![Texto](imagens/03-notas-holerites.png)) 


## Estrutura das Abas

| Aba | Descrição | 
|---|---|
| TÍTULAR |	Formulário com dados cadastrais da pessoa física. |
| INFORMES | Consolidação de saldos e informes por instituição financeira. |
| NOTAS |	Registro tabular das entradas mensais (holerites e extratos). |
| TABELAS | Base auxiliar contendo a lista de códigos e nomes dos bancos para validação de dados. |

## Estrutura das AbasExportar para as Planilhas

### Como Utilizar

1. Faça o download do arquivo .xlsx neste repositório (ou clone o projeto).
2. Abra a planilha no Microsoft Excel (recomendado habilitar macros/conteúdo, caso utilize navegação via VBA).
3. Comece pela aba TÍTULAR, preenchendo os campos destacados em amarelo.
4. Utilize o botão PRÓXIMO -> ou o menu lateral esquerdo para avançar entre INFORMES e NOTAS.
5. Ao finalizar, utilize os dados consolidados para agilizar o preenchimento no Programa Gerador da Declaração (PGD) da Receita Federal.

### Aviso Legal

Os dados exibidos nas capturas de tela são meramente ilustrativos/fictícios. Esta planilha possui caráter estritamente organizacional e não substitui o programa oficial da Receita Federal nem a assessoria de um contador.

# Caderno de Matemática para o ENEM

Um site de estudo que organiza a matemática da prova em um caderno digital: explicações diretas, exemplos do cotidiano, figuras que você pode manipular e exercícios com resolução.

**[Acessar o site](https://enem-matematica-byfulyluiz.vercel.app)**

O projeto nasceu da ideia de tornar os assuntos menos abstratos. Em vez de começar pela fórmula, cada tópico apresenta uma situação concreta e uma visualização para explorar o conceito. A fórmula aparece depois, como uma forma de registrar o que já foi observado.

## Visão geral

- **29 tópicos** distribuídos em quatro áreas de Matemática.
- **122 questões resolvidas**, com três níveis de dificuldade.
- Exemplos ligados a situações do dia a dia.
- Figuras interativas com controles para observar conceitos e relações matemáticas.
- Fórmulas e expressões apresentadas em LaTeX.
- Seção de erros comuns e pegadinhas frequentes nas questões.
- Indicadores de incidência para ajudar a entender o peso dos assuntos no ENEM.
- Matriz de referência com competências e habilidades de Matemática e suas Tecnologias.
- Acompanhamento de acertos salvo localmente no navegador, sem necessidade de conta.

## Imagens do projeto

### Página inicial

![Página inicial do Caderno de Matemática](docs/home.png)

A home organiza os conteúdos por área, mostra o avanço geral e permite escolher por onde começar.

### Um tópico por dentro: porcentagem

![Aula de porcentagem com exemplo e figura interativa](docs/porcentagem.png)

Cada assunto combina explicação, exemplo aplicado e uma visualização que pode ser explorada antes de chegar à fórmula.

### Geometria: áreas e perímetros

![Conteúdo de geometria com representações visuais](docs/geometria.png)

As figuras ajudam a relacionar medidas e formas, tornando mais fácil enxergar o que a questão está pedindo.

### Probabilidade

![Tópico de probabilidade com explicação e exercício](docs/probabilidade.png)

Os tópicos incluem conceitos, exemplos e exercícios para praticar a interpretação e o raciocínio.

### Matriz de referência do ENEM

![Página de competências e habilidades do edital de Matemática](docs/edital.png)

Uma página dedicada às competências e habilidades previstas na matriz de referência, para relacionar os estudos ao conteúdo da prova.

## Como o conteúdo está organizado

| Área | O que reúne |
| --- | --- |
| Números e operações | Frações, razão e proporção, porcentagem, juros, potências e unidades |
| Álgebra e funções | Equações, sistemas, funções, logaritmos e progressões |
| Geometria e trigonometria | Figuras planas, áreas, volumes, semelhança, trigonometria e plano cartesiano |
| Estatística, contagem e probabilidade | Gráficos, tabelas, medidas estatísticas, análise combinatória e probabilidade |

Os tópicos seguem uma estrutura comum, para que o estudante se concentre no conteúdo sem precisar reaprender a navegar a cada aula:

1. Contexto ou exemplo prático.
2. Figura interativa para experimentar a ideia.
3. Explicação em partes curtas, com fórmulas destacadas.
4. Erros comuns e pontos de atenção.
5. Questões em níveis de dificuldade, com resposta e resolução.
6. Indicação de incidência do assunto na prova.

## Decisões de desenvolvimento

- **Interface inspirada em um caderno de estudo.** Papel quadriculado, tipografia editorial, marcações e uma paleta própria por área. O objetivo é dar identidade ao material sem transformar a página em um painel cheio de elementos.
- **Visualizações feitas com React e SVG.** As figuras são componentes do próprio projeto, desenhados para representar o conceito de cada tópico, em vez de depender de um pacote genérico de gráficos.
- **Conteúdo separado da interface.** Os tópicos ficam em módulos TypeScript com estruturas tipadas para texto, seções, figuras e exercícios. Isso facilita manter o padrão e adicionar novos assuntos.
- **Páginas geradas no build.** O projeto usa Next.js com exportação estática. O conteúdo é preparado durante a compilação e publicado como páginas estáticas, sem servidor de aplicação ou banco de dados.
- **Progresso no navegador.** Os acertos são registrados em `localStorage`, sem login. O histórico fica naquele navegador e não sincroniza automaticamente entre dispositivos.

## Tecnologias

- **Next.js 16** — estrutura da aplicação e exportação estática
- **React 19** — interface e componentes
- **TypeScript** — organização e tipagem dos dados e componentes
- **Tailwind CSS 4** — estilos e layout
- **KaTeX** — renderização de fórmulas matemáticas
- **Lucide React** — ícones
- **SVG** — figuras e visualizações interativas
- **localStorage** — registro local de progresso

## Executar localmente

Pré-requisitos: Node.js e npm.

```bash
git clone https://github.com/FulyLuizin/Matematica-ENEM.git
cd Matematica-ENEM
npm install
npm run dev
```

A aplicação fica disponível em [http://localhost:3000](http://localhost:3000).

Para gerar a versão estática:

```bash
npm run build
```

Os arquivos exportados ficam no diretório `out/`.

## Estrutura do projeto

```
src/
  app/                  páginas inicial, edital e tópicos
  data/                 conteúdo dos 29 tópicos e tipos TypeScript
  components/
    viz/                figuras e experiências interativas
    figuras/             ilustrações de apoio ao conteúdo
    Exercicios.tsx       questões, correção e resolução
    Texto.tsx             renderização do texto e fórmulas
  lib/                  áreas, utilitários e registro de progresso
  styles/               estilos globais
docs/                   capturas de tela para esta documentação
```

## Próximos passos

O projeto segue em evolução. Entre as melhorias que quero explorar estão uma revisão focada nas questões erradas, testes automatizados e sincronização do progresso entre dispositivos.

## Sobre

Desenvolvido por **Luiz Felippe Fuly Netto da Silva (Luizin)**.

- [GitHub](https://github.com/FulyLuizin)
- [E-mail](mailto:lfelippenetto@gmail.com)
- [Aplicação publicada](https://enem-matematica-byfulyluiz.vercel.app)

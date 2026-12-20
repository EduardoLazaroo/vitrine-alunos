# Vitrine de Alunos

![Vitrine de Alunos](docs/thumbnail.webp)

Portal estático e responsivo que reúne os projetos web dos estudantes do Ensino Médio com Itinerário Técnico em Desenvolvimento de Sistemas da **Escola Estadual Monsenhor Bicudo**, criado para a Exposição de Tecnologia de 2026.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Custom_Properties-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Contexto: projeto desenvolvido em 2026 para a Mostra Tecnológica da E.E. Monsenhor Bicudo, apresentando à comunidade escolar os sites publicados pelos alunos durante a mostra tecnológica.

## Sobre

Cada estudante da turma publicou um projeto próprio (a maioria hospedada na Vercel). A vitrine organiza esses trabalhos em cards: a frente mostra o nome e uma frase escolhida pelo aluno; ao passar o mouse (ou tocar, no celular) o card gira e revela o link do projeto ou o aviso de que ele ainda está em desenvolvimento.

O site foi feito sem frameworks nem build, para carregar rápido em qualquer dispositivo da escola e ser fácil de atualizar: os dados ficam isolados em `data.js`, e incluir um aluno é só acrescentar um objeto à lista.

## Funcionalidades

- Cards com efeito de giro (flip) que revelam o link do projeto; no celular o giro é por toque.
- Busca em tempo real pelo nome do aluno, ignorando acentos e maiúsculas, com botão para limpar e estado de "nenhum resultado".
- Contadores animados de total de alunos e de projetos com link publicado, com barra de proporção.
- Tema claro/escuro com a preferência salva no `localStorage`.
- Cinco variações de cor de card definidas por aluno em `data.js`.
- Layout responsivo em grid fluido.

## Demonstração

> Nas capturas abaixo os nomes, frases e links dos estudantes foram substituídos por textos genéricos para preservar a privacidade dos alunos.

| Tema escuro | Card virado com o link do projeto |
|---|---|
| ![Tela inicial](docs/screenshots/01-inicio.png) | ![Cards](docs/screenshots/02-cards.png) |

| Tema claro | Busca sem resultado |
|---|---|
| ![Tema claro](docs/screenshots/03-tema-claro.png) | ![Busca sem resultado](docs/screenshots/04-busca-sem-resultado.png) |

**Celular**

![Versão para celular](docs/screenshots/05-mobile.png)

### Arquitetura e distribuição dos cards

| Arquitetura e fluxo | Distribuição por paleta |
|---|---|
| ![Arquitetura](evidencias/arquitetura_vitrine_interacao.png) | ![Distribuição de cards](evidencias/distribuicao_cards_paleta.png) |

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Estrutura | HTML5 semântico |
| Estilo | CSS3 com Custom Properties (temas), Grid e transformações 3D |
| Lógica | JavaScript puro (renderização dos cards, busca, contadores e tema) |
| Dados | `data.js` (lista de alunos, frases, links e cor do card) |
| Deploy | Site estático (Vercel) |

## Estrutura do projeto

```text
vitrine-alunos/
├── index.html                               # Página única
├── styles.css                               # Design system, temas e grid
├── app.js                                   # Renderização, flip, busca, contadores e tema
├── data.js                                  # Cadastro dos alunos
├── favicon.svg
├── evidencias/                              # Diagramas e log de validação
├── docs/screenshots/                        # Capturas usadas neste README
├── APRESENTACAO.md                          # Texto de apresentação do projeto
└── Vitrine_Alunos_Relatorio_Publicacao.docx # Relatório técnico do projeto
```

## Como executar

Não há dependências. Basta abrir o `index.html` no navegador ou servir a pasta:

```bash
git clone https://github.com/EduardoLazaroo/vitrine-alunos.git
cd vitrine-alunos
python3 -m http.server 8000   # abra http://localhost:8000
```

### Adicionando ou editando alunos

Edite o array `ALUNOS_DATA` em `data.js`:

```js
{
    nome: "NOME DO ALUNO",
    descricao: "Frase curta de apresentação (opcional)",
    link: "https://projeto-do-aluno.vercel.app", // ou "#" se ainda não houver
    cor: "card-blue" // card-blue | card-green | card-purple | card-orange | card-red
}
```

Os contadores e a busca se atualizam automaticamente.

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaroo/)

## Licença

Código distribuído sob a licença MIT. Veja [LICENSE](LICENSE). Os nomes e projetos dos estudantes pertencem a seus autores.

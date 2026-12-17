# 🟢 Portfólio Matrix | Felipe Correia

Portfólio pessoal com temática **Matrix**, desenvolvido para apresentar minha trajetória, minhas habilidades e os projetos que construí. Responsivo, animado e feito apenas com tecnologias web, sem frameworks e sem etapa de build.

![HTML5](https://img.shields.io/badge/HTML5-030805?style=for-the-badge&logo=html5&logoColor=00ff66)
![CSS3](https://img.shields.io/badge/CSS3-030805?style=for-the-badge&logo=css&logoColor=00ff66)
![JavaScript](https://img.shields.io/badge/JavaScript-030805?style=for-the-badge&logo=javascript&logoColor=00ff66)

## ✨ Funcionalidades

- 🌧️ Chuva de código animada em `<canvas>`
- 💻 Tela de boot no estilo terminal
- ⌨️ Efeito de digitação nos cargos e de decodificação nos títulos
- 🎞️ Transições e revelação de conteúdo ao rolar a página
- 🗂️ Catálogo de projetos com busca e filtros por categoria
- 🔎 Janela de detalhes com links para o código e para o projeto online
- 📬 Contato por e-mail, GitHub e LinkedIn
- 📱 Layout responsivo para desktop, tablet e celular
- ♿ Suporte à preferência de movimento reduzido (`prefers-reduced-motion`)

## 🚀 Projetos em destaque

| Projeto | Descrição | Acesso | Código |
|---|---|---|---|
| **Projeto A.H.M.A** | TCC: sistema de gestão de hortas com Plantopédia | [Acessar](https://felipecorreia-ti.github.io/Projeto_A.H.M.A/Client) | [Repositório](https://github.com/FelipeCorreia-TI/Projeto_A.H.M.A) |
| **Controle de EPI** | Registro de retirada de equipamentos de proteção | [Acessar](https://matheuscsampaio.github.io/Site-de-Confirma-o-de-EPI/client/) | [Repositório](https://github.com/FelipeCorreia-TI/Site-de-Confirma-o-de-EPI) |
| **Meu QR Code App** | PWA para agilizar a validação de registro em leitor | [Acessar](https://felipecorreia-ti.github.io/Meu_QRCode_APP/Client) | [Repositório](https://github.com/FelipeCorreia-TI/Meu_QRCode_APP) |

## 🛠️ Tecnologias

- **HTML5** para a estrutura
- **CSS3** para estilos, responsividade e animações (Grid, Flexbox, variáveis CSS)
- **JavaScript (Vanilla)** para interações e renderização (Canvas API, Intersection Observer, View Transitions API)
- **Google Fonts**: JetBrains Mono e IBM Plex Sans

## 📁 Estrutura

```text
.
├── img/
├── index.html   # Aplicação completa (HTML, CSS e JavaScript)
└── README.md    # Documentação
```

## ⚙️ Como executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/FelipeCorreia-TI/Portfolio-FelipeCorreia-TI.git
   ```
2. Entre na pasta do projeto:
   ```bash
   cd Portfolio-FelipeCorreia-TI
   ```
3. Abra o `index.html` no navegador ou use a extensão **Live Server** do VS Code.

Não é necessário instalar dependências.

## ✏️ Como personalizar

Os dados do portfólio ficam no objeto `CONFIG`, dentro do `index.html`. Procure por `EDITE AQUI`.

| Chave | O que controla |
|---|---|
| `nome`, `usuario` | Nome e identificador no topo |
| `cargos`, `chamada` | Textos da tela inicial |
| `foto`, `sobre`, `numeros` | Seção "Sobre mim" |
| `habilidades` | Stacks por categoria |
| `trajetoria` | Linha do tempo |
| `projetos` | Cards do catálogo |
| `email`, `redes` | Seção de contato |

### Adicionando um projeto

Inclua um novo objeto na lista `projetos`:

```js
{
  titulo: "Nome do projeto",
  categoria: "Web",
  imagem: "",
  icone: "</>",
  resumo: "Descrição curta exibida no card.",
  descricao: "Descrição completa exibida nos detalhes.",
  tecnologias: ["HTML5", "CSS3", "JavaScript"],
  demo: "https://link-do-projeto.com",
  codigo: "https://github.com/usuario/repositorio"
}
```

> O botão **Acessar projeto** só aparece quando `demo` contém uma URL iniciada por `http://` ou `https://`. Deixe `demo: ""` para projetos que não estão no ar.

## 👤 Autor

**Felipe Correia**

- GitHub: [@FelipeCorreia-TI](https://github.com/FelipeCorreia-TI)
- LinkedIn: [felipecorreiajardim](https://www.linkedin.com/in/felipecorreiajardim)
- E-mail: [felipecorreiadasilvajardim@gmail.com](mailto:felipecorreiadasilvajardim@gmail.com)
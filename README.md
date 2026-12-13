# Portfólio Pessoal — Maria Luiza Portela

Portfólio pessoal desenvolvido para apresentar minha trajetória acadêmica, experiências, competências e projetos na área de tecnologia.

## Sobre o projeto

O site reúne informações sobre minha formação em Sistemas de Informação no Centro de Informática da Universidade Federal de Pernambuco (CIn-UFPE), além de projetos acadêmicos e pessoais desenvolvidos ao longo da graduação.

A proposta é apresentar minhas experiências e habilidades por meio de uma interface responsiva, acessível e visualmente organizada.

## Tecnologias utilizadas

- React
- JavaScript
- HTML5
- CSS3
- Vite
- ESLint

## Funcionalidades

- Apresentação pessoal e acadêmica;
- Exposição de projetos com galerias interativas de imagens;
- Apresentação de experiências e competências;
- Alternância entre os temas claro e escuro;
- Persistência da preferência de tema;
- Layout responsivo;
- Links para redes profissionais e canais de contato.

## Projetos apresentados

- **Sistema de Matrículas:** aplicação web para gerenciamento de matrículas acadêmicas.
- **Clínica Digital — Cadastro e Identidade:** interface de cadastro desenvolvida em parceria com o NUTES.
- **Mapeia:** plataforma GovTech voltada ao monitoramento territorial e à habitação de interesse social.
- **Ouro e Cachaça:** jogo desenvolvido em Python utilizando a biblioteca Pygame.
- **Antro:** sistema de gerenciamento de encomendas para feiras agroecológicas.

## Executando o projeto localmente

### Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- [Node.js 24 LTS](https://nodejs.org/)
- [Git](https://git-scm.com/)
- [Visual Studio Code](https://code.visualstudio.com/)

### 1. Clonar o repositório

Abra o terminal e execute:

```bash
git clone https://github.com/marialportela10/site_pessoal.git
```

### 2. Abrir o projeto no Visual Studio Code

Acesse o diretório do projeto:

```bash
cd site_pessoal/site-pessoal
```

Abra a pasta no Visual Studio Code:

```bash
code .
```

Caso o comando `code` não esteja disponível, abra o Visual Studio Code e selecione **Arquivo > Abrir Pasta**, escolhendo a pasta `site-pessoal`.

### 3. Instalar as dependências

No Visual Studio Code, abra o terminal integrado por meio do menu **Terminal > Novo Terminal**.

Execute:

```bash
npm ci
```

### 4. Iniciar o servidor de desenvolvimento

No terminal integrado, execute:

```bash
npm run dev
```

Acesse o endereço indicado no terminal. Por padrão:

```text
http://localhost:5173
```

O Vite atualizará automaticamente a página conforme alterações forem realizadas no código.

Para encerrar o servidor, pressione `Ctrl + C` no terminal.

## Comandos disponíveis

| Comando | Descrição |
| --- | --- |
| `npm ci` | Instala as dependências do projeto. |
| `npm run dev` | Inicia o servidor de desenvolvimento. |
| `npm run lint` | Verifica a qualidade do código com ESLint. |
| `npm run build` | Gera a versão de produção. |
| `npm run preview` | Permite visualizar a versão de produção localmente. |

## Estrutura do projeto

```text
site_pessoal/
├── README.md
└── site-pessoal/
    ├── public/
    ├── src/
    │   ├── assets/
    │   ├── pages/
    │   │   ├── Home.jsx
    │   │   ├── Portfolio.jsx
    │   │   └── Sobre.jsx
    │   ├── App.jsx
    │   ├── App.css
    │   ├── index.css
    │   └── main.jsx
    ├── index.html
    ├── projetos.html
    ├── sobre.html
    ├── package.json
    └── vite.config.js
```

## Publicação

O projeto está hospedado no servidor do Centro de Informática da UFPE.

Para gerar a versão de produção, execute:

```bash
npm run build
```

Os arquivos gerados estarão disponíveis no diretório `dist/`. Todo o conteúdo desse diretório deve ser transferido para o servidor de hospedagem. Os caminhos relativos permitem a publicação em um subdiretório como `/~mlpp/`. Cada página possui seu próprio HTML; não é necessário configurar fallback de SPA.

## Acesso ao portfólio

[cin.ufpe.br/~mlpp/index.html](https://cin.ufpe.br/~mlpp/index.html)

## Autora

**Maria Luiza de Paula Portela**

Graduanda em Sistemas de Informação — Centro de Informática, Universidade Federal de Pernambuco.

- [GitHub](https://github.com/marialportela10)
- [LinkedIn](https://www.linkedin.com/in/maria-luiza-portela)

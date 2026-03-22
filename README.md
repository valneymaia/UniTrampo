# UniTrampo 🎓💼

**UniTrampo** é uma plataforma de vagas de emprego e marketplace de serviços universitários. O projeto conecta estudantes a oportunidades de trabalho e estágio, além de permitir que divulguem seus serviços freelance para a comunidade acadêmica.

---

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Executar](#como-executar)
- [Como Usar](#como-usar)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

---

## Sobre o Projeto

O **UniTrampo** surgiu da necessidade de centralizar oportunidades de trabalho e serviços voltados ao público universitário. O nome une "Uni" (Universidade) e "Trampo" (gíria brasileira para trabalho), refletindo o espírito informal e acessível da plataforma.

A aplicação é 100% front-end, funciona diretamente no navegador e armazena os dados localmente via `localStorage`, sem necessidade de servidor ou banco de dados externos.

---

## ✨ Funcionalidades

### 🗂️ Vagas
- Listagem de vagas de emprego e estágio
- Cadastro de novas vagas com título, empresa, curso, carga horária e imagem
- Edição e exclusão de vagas existentes
- Ordenação por mais recentes ou mais antigas

### 🛠️ Serviços
- Listagem de serviços oferecidos por estudantes
- Cadastro de serviços com título, nome do estudante, curso, área, horário e imagem
- Edição e exclusão de serviços
- Filtros por curso, área e disponibilidade de horário
- Ordenação por mais recentes ou mais antigas

### 🔍 Busca
- Barra de pesquisa em tempo real para filtrar vagas e serviços

### 📚 Apoio ao Estudante
- Modelos de currículo
- Dicas para entrevistas
- Mentorias e workshops

---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura e marcação semântica |
| **CSS3** | Estilização e design responsivo |
| **JavaScript (Vanilla)** | Lógica da aplicação e manipulação do DOM |
| **LocalStorage API** | Persistência de dados no navegador |

> Nenhuma dependência externa, framework ou biblioteca é necessária.

---

## 📁 Estrutura do Projeto

```
UniTrampo/
├── index.html                  # Aplicação principal (HTML + CSS + JS)
├── logo.png                    # Logotipo do UniTrampo
├── servico-revisao-textos.png  # Imagem de exemplo (serviço)
├── quando-devo-formatar-...jpg # Imagem de exemplo (vaga)
├── .gitignore                  # Arquivos ignorados pelo Git
├── LICENSE                     # Licença MIT
└── README.md                   # Documentação do projeto
```

---

## 🚀 Como Executar

O projeto não requer instalação. Basta abrir o arquivo `index.html` em qualquer navegador moderno.

### Opção 1 — Abrir diretamente no navegador (mais simples)

- **Windows**: No Explorador de Arquivos, dê um duplo clique em `index.html` ou clique com o botão direito → *Abrir com* → seu navegador.
- **macOS / Linux**: Abra o terminal na pasta do projeto e execute:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
```

### Opção 2 — Servidor local com Python (recomendado)

Evita eventuais restrições de segurança do navegador ao carregar recursos locais.

```bash
# Na pasta do projeto:
python -m http.server 8000
```

Acesse [http://localhost:8000](http://localhost:8000) no navegador.

### Opção 3 — Servidor local com Node.js

```bash
# Na pasta do projeto:
npx http-server -p 8000
```

Acesse [http://localhost:8000](http://localhost:8000) no navegador.

---

## 💡 Como Usar

1. **Vagas**: Clique na aba *Vagas* para visualizar ou cadastrar oportunidades de emprego e estágio.
2. **Serviços**: Clique na aba *Serviços* para ver ou anunciar serviços prestados por estudantes.
3. **Busca**: Use a barra de pesquisa no topo para encontrar vagas ou serviços por palavra-chave.
4. **Filtros**: Na seção de serviços, utilize os filtros de curso, área e horário para refinar os resultados.
5. **Adicionar**: Clique em *Adicionar Vaga* ou *Adicionar Serviço* para preencher o formulário e publicar.
6. **Editar / Excluir**: Cada card exibe botões para editar ou remover o item.

> Os dados são salvos automaticamente no `localStorage` do navegador. Ao limpar os dados do navegador, os registros serão removidos.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Siga os passos abaixo:

1. Faça um *fork* do repositório
2. Crie uma branch para sua funcionalidade:
   ```bash
   git checkout -b feature/minha-funcionalidade
   ```
3. Faça suas alterações e realize o commit:
   ```bash
   git commit -m "feat: adiciona minha funcionalidade"
   ```
4. Envie para o seu fork:
   ```bash
   git push origin feature/minha-funcionalidade
   ```
5. Abra um *Pull Request* descrevendo as mudanças

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Consulte o arquivo `LICENSE` para mais detalhes.

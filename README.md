# Entre encontros e despedidas

Site-homenagem estático para Thaynara, Ruth, Claelcia e Morgana. Desenvolvido com HTML5, CSS3 e JavaScript puro, pronto para GitHub Pages.

## 1. Estrutura

```text
entre-encontros-e-despedidas/
├── index.html
├── README.md
├── assets/
│   ├── images/
│   │   └── foto-grupo.jpg  ← adicionar a fotografia real aqui
│   └── icons/
├── css/
│   └── style.css
└── js/
    └── script.js
```

## 2. Adicionar a fotografia do grupo

1. Escolha a fotografia original em boa resolução.
2. Faça uma cópia dela (preserve o arquivo original).
3. Renomeie a cópia exatamente para `foto-grupo.jpg`.
4. Coloque-a em `assets/images/`.
5. Se a imagem estiver em PNG ou WEBP, converta para JPG ou altere o nome do arquivo referenciado no `src` da imagem em `index.html`.

A fotografia é exibida sem filtros ou alterações. O espaço provisório aparece automaticamente enquanto o arquivo ainda não estiver presente.

## 3. Personalizar os textos

Abra `index.html` em um editor de texto ou no Visual Studio Code.

- As quatro mensagens individuais estão dentro dos cartões com a classe `person-card`.
- A narrativa geral está na seção `#historia`.
- A carta final está na seção `#carta`.
- Para alterar nomes ou frases, edite somente o texto entre as tags HTML, preservando as tags e classes.

Não há painel administrativo: as alterações são feitas diretamente nos arquivos e publicadas novamente.

## 4. Testar localmente

**Opção simples:** abra `index.html` diretamente no navegador.

**Opção recomendada:** use o Visual Studio Code com a extensão Live Server:
1. Abra a pasta do projeto no VS Code.
2. Instale a extensão **Live Server**.
3. Clique com o botão direito em `index.html`.
4. Selecione **Open with Live Server**.

O site não precisa de backend, banco de dados, instalação de dependências ou compilação.

## 5. Publicar no GitHub Pages

1. Entre em https://github.com/ e crie uma conta, se ainda não tiver.
2. Clique em **New repository**.
3. Nomeie o repositório `entre-encontros-e-despedidas`.
4. Selecione **Public** e crie o repositório.
5. Na página do repositório, escolha **Add file → Upload files**.
6. Extraia o ZIP no computador e envie o conteúdo da pasta do projeto (o `index.html` deve ficar na raiz do repositório, não dentro de outra pasta).
7. Clique em **Commit changes**.
8. Abra **Settings → Pages**.
9. Em **Build and deployment**, selecione **Deploy from a branch**.
10. Em **Branch**, escolha `main` e a pasta `/ (root)`. Clique em **Save**.
11. Aguarde alguns minutos e atualize a página de configurações do Pages. O GitHub mostrará o endereço público.

O endereço normalmente será:

`https://SEU-USUARIO.github.io/entre-encontros-e-despedidas/`

Troque `SEU-USUARIO` pelo seu nome de usuário do GitHub.

## 6. Atualizar depois

Sempre que quiser alterar textos ou trocar a fotografia:
1. Edite os arquivos localmente.
2. Abra o repositório no GitHub.
3. Envie os arquivos atualizados, mantendo a mesma estrutura de pastas.
4. Faça o commit. O Pages publica a nova versão automaticamente após alguns instantes.

## Observações

- O projeto usa caminhos relativos (`css/style.css`, `js/script.js` e `assets/images/foto-grupo.jpg`), compatíveis com repositórios de projeto no GitHub Pages.
- As fontes são carregadas do Google Fonts. Se não houver conexão, o navegador usa fontes de sistema como alternativa.
- Não há login, rastreamento, banco de dados, áudio ou reprodução automática.
- O site é público: qualquer pessoa com o link poderá acessá-lo. Evite incluir informações privadas ou fotografias sem autorização das pessoas retratadas.
- Para melhor carregamento, prefira uma imagem JPG otimizada, idealmente com até 1,5–2 MB, sem reduzir excessivamente a qualidade.

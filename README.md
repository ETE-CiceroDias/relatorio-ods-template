![Wallpaper Projeto ODS](capa-ods.png)
# Relatório de UX/UI - Projeto de Objetivos de Desenvolvimento Sustentáveis

Bem-vindos ao repositório do nosso projeto! Este documento utiliza LaTeX para estruturar o relatório final e documentar todos os artefatos de Design (Personas, Mapas de Empatia e Jornada do Usuário).

## Estrutura dos Arquivos

* `main.tex`: O arquivo principal com o código do nosso relatório.
* `main.pdf`: O documento final gerado.
* `persona-adalberto.png`: Identidade e perfil do nosso usuário.
* `mapa-empatia.png`: Mapeamento das dores e necessidades.
* `jornada-usuario.png`: O fluxo completo da experiência do usuário.

## Pré-requisitos (O que você precisa instalar)

Para compilar este documento no seu próprio computador sem erros, você precisará instalar três ferramentas essenciais **nesta ordem exata**:

1. **O Motor do LaTeX (MiKTeX):**
   Acesse o site oficial em [miktex.org/download](https://miktex.org/download), baixe o instalador para Windows e faça a instalação padrão (Next > Next > Finish).

   ![Print indicando qual versão do Motor do LaTeX baixar](print-miktex.png)

2. **Strawberry Perl (Apenas para Windows):**
   Necessário para a compilação automática do LaTeX funcionar no VS Code. Acesse [strawberryperl.com](https://strawberryperl.com/), procure o quadro avermelhado no canto inferior direito e clique no link **👉 5.42.2.1 MSI (200.1 MB)**. Faça a instalação padrão.

   ![Print indicando qual versão do Strawberry Perl baixar](print-perl.png)

3. **Visual Studio Code (VS Code):**
   Nosso editor principal. Baixe em [code.visualstudio.com](https://code.visualstudio.com/). Dentro do programa, vá na aba de Extensões e instale a **LaTeX Workshop**.

   ![Print indicando qual versão do *Visual Studio Codebaixar](print-latex.png)

> **⚠️ AVISO IMPORTANTE:** Após instalar o MiKTeX e o Perl, você DEVE reiniciar o seu computador antes de abrir o VS Code, caso contrário o sistema não reconhecerá os comandos!

## Como compilar e visualizar o PDF

1. Clone este repositório para o seu computador.
2. Abra a pasta do projeto no VS Code.
3. Abra o arquivo `main.tex`.
4. Salve o arquivo apertando `Ctrl + S`. A compilação iniciará automaticamente.
5. Para ver o resultado, clique no ícone do LaTeX na barra lateral esquerda e selecione **View LaTeX PDF > View in VS Code tab**.

## Como contribuir

Lembre-se de não alterar o tamanho original das imagens exportadas para não quebrar a compilação do LaTeX. Em caso de dúvidas, abra uma _Issue_ ou chame a professora!
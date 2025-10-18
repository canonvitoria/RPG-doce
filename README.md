# Jogo de Enigma - Projeto de POO

Este é um jogo de aventura e enigma baseado em texto, desenvolvido em JavaScript com Node.js. O jogador deve explorar diferentes salas, coletar ferramentas e interagir com objetos para resolver um quebra-cabeça e encontrar um tesouro escondido.

## 🎯 Objetivo do Jogo

O objetivo principal é encontrar o diamante escondido. Para isso, o jogador precisará explorar o ambiente, encontrar uma pista crucial e usar as ferramentas certas nos objetos corretos para vencer.

## ⚙️ Pré-requisitos

Para rodar este projeto, você precisará ter instalado em sua máquina:
* [Node.js](https://nodejs.org/) (versão 14 ou superior)
* npm (geralmente instalado junto com o Node.js)

## 🚀 Instalação e Configuração

Siga os passos abaixo para preparar o ambiente e instalar as dependências do projeto.

1.  **Abra o Terminal:** Navegue até a pasta onde todos os arquivos `.js` do projeto estão localizados.

2.  **Inicie o Projeto Node.js:** Se você ainda não tiver um arquivo `package.json`, crie um com o seguinte comando:
    ```bash
    npm init -y
    ```

3.  **Habilite os Módulos ES6:** Abra o arquivo `package.json` que foi criado e adicione a seguinte linha dentro do objeto principal para garantir que os comandos `import` e `export` funcionem corretamente:
    ```json
    "type": "module",
    ```

4.  **Instale as Dependências:** O projeto precisa de duas bibliotecas para funcionar. Instale-as com o comando abaixo:
    ```bash
    npm install prompt-sync bycontract
    ```

## ▶️ Como Executar

Com o ambiente configurado e as dependências instaladas, execute o jogo com o seguinte comando no terminal:

```bash
node index.js
```

## 🎮 Como Jogar

O jogo é controlado por comandos de texto digitados diretamente no terminal.

### Comandos Disponíveis

* `pega <ferramenta>`: Pega uma ferramenta da sala atual e a guarda em sua mochila.
    * *Exemplo: `pega martelo`*

* `usa <ferramenta> <objeto>`: Usa uma ferramenta que está na sua mochila em um objeto da sala.
    * *Exemplo: `usa chave armario`*

* `sai <nome_da_sala>`: Move você para uma sala conectada à sala atual.
    * *Exemplo: `sai Cozinha`*

* `inventario`: Mostra a lista de ferramentas que você está carregando na sua mochila.

* `fim`: Encerra o jogo.

### 💡 Solução do Enigma (Walkthrough)

Se precisar de uma ajuda, aqui está o passo a passo para resolver o enigma e vencer o jogo:

1.  No **Hall_de_Entrada**, digite `pega martelo`.
2.  Vá para a sala ao lado com `sai Sala_de_Estar`.
3.  A partir da sala de estar, entre no quarto com `sai Quarto`.
4.  No **Quarto**, pegue a chave com `pega chave`. Você também encontrará um bilhete com a pista "A vida é doce!".
5.  Retorne para a sala anterior com `sai Sala_de_Estar`.
6.  Na **Sala_de_Estar**, use a chave que você pegou para abrir o armário: `usa chave armario`.
7.  Agora, vá para a cozinha com `sai Cozinha`.
8.  Na **Cozinha**, seguindo a pista do bilhete, quebre o pote de açúcar usando o martelo: `usa martelo pote_de_acucar`.
9.  **Parabéns, você encontrou o diamante e venceu o jogo!**
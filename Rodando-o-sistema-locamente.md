# Como rodar o sistema de recebimento e envio de alertas localmente?
### 1. Clone este repositório na sua máquina
### 2. Acesse o respositório, e entre no diretório `frontend`
### 3. No diretório `frontend`, execute o seguinte comando:
```bash
npm i
```
Esse comando instalará todas as dependências do projeto.
### 4. Para rodar o projeto, execute:
```bash
npm run dev
```
Esse comando inicia um servidor local que escuta as mudanças que você faz nos arquivos da pasta `frontend`
### 5. Se tudo deu certo, o projeto estará rodando no endereço `http://localhost:3000`

## Observação
Nosso servidor que envia as mensagens via WhatsApp **não** permite requisições feitas via qualquer origem que não seja https://mc426.web.app. Logo, você não conseguirá enviar mensagens de alerta para os usuários, a não ser que também esteja rodando o servidor do chatbot localmente
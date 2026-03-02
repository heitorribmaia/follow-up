# Smart Follow-Up Worker 🔄

Este projeto é um fluxo de automação construído no **n8n** projetado para reativar contatos e realizar follow-ups de vendas de forma inteligente. Em vez de enviar mensagens engessadas, o sistema lê o histórico do cliente e usa IA para formular abordagens naturais, amigáveis e contextuais.

## 🚀 Como Funciona

O fluxo roda automaticamente a cada 10 minutos para verificar a base de clientes e disparar mensagens de acordo com o tempo de inatividade, seguindo a lógica:
* **Follow-up de 24 horas:** Para contatos recentes que esfriaram.
* **Follow-up de 7 dias:** Uma nova tentativa de reengajamento após uma semana.
* **Follow-up de 14 dias:** Última tentativa programada no ciclo padrão.

### Processo Passo a Passo:
1. **Cron Trigger:** Aciona a automação em intervalos regulares (a cada 10 min).
2. **Leitura de Dados:** Consulta a aba de clientes ativos em uma planilha do Google Sheets.
3. **Filtro Lógico (JavaScript):** Analisa a data e hora do `ultimo_contato`, converte os formatos (suporte a formato BR ou ISO) e verifica quais clientes são elegíveis para receber as mensagens com base nas colunas de controle (`f24h`, `f7d`, `f14d`).
4. **Geração com IA (OpenAI):** O histórico do cliente é enviado ao modelo GPT, que é instruído através de um prompt rigoroso a gerar um texto de retorno leve, sem pressionar o cliente ou listar preços diretamente.
5. **Disparo WhatsApp:** Integração com a Evolution API para realizar o envio real da mensagem via WhatsApp.
6. **Atualização da Base:** Retorna ao Google Sheets para marcar o follow-up como feito e atualizar a data do `ultimo_contato`.

## 🛠️ Tecnologias Utilizadas

* [n8n](https://n8n.io/) - Orquestração do fluxo.
* [Google Sheets](https://workspace.google.com/products/sheets/) - Banco de dados simplificado para controle de leads e histórico.
* [OpenAI API](https://openai.com/) - Geração de texto humanizado baseado em histórico.
* [Evolution API](https://evolution-api.com/) - Disparo das mensagens para o WhatsApp.

## ⚙️ Instalação e Configuração

1. Faça o download ou copie o arquivo `followup-worker.json`.
2. No seu painel do n8n, clique em **Import from File** e selecione o JSON.
3. Configure suas credenciais:
   * **Google Sheets API:** Necessário para ler e atualizar sua planilha de clientes.
   * **OpenAI API:** Insira sua chave para habilitar os nós do Langchain.
   * **Evolution API (HTTP Request):** Substitua `YOUR_EVOLUTION_API_URL` pela URL do seu servidor e adicione a sua `apikey` no header de autenticação.
4. **Estrutura da Planilha:** Certifique-se de que seu Google Sheets possua as seguintes colunas obrigatórias:
   * `telefone`
   * `historico`
   * `ultimo_contato` (Ex: DD/MM/YYYY HH:mm)
   * `status` (deve estar como "ativo" para a automação rodar)
   * `f24h` (Checkbox ou texto TRUE/FALSE)
   * `f7d` (Checkbox ou texto TRUE/FALSE)
   * `f14d` (Checkbox ou texto TRUE/FALSE)
5. Ative o Workflow!
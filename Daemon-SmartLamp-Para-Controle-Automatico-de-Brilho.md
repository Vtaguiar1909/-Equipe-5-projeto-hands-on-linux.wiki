- Uma explicacao curta sobre por que o daemon pode usar tanto o mock quanto o driver real: Porque o mock serve como exemplificação de como funciona a smartlamp utilizando apenas o ambiente linux, não precisando do driver para simular como deve se comportar o smartlamp. 
- Um print do daemon rodando manualmente.
<img width="600" height="300" alt="daemon-manual1" src="https://github.com/user-attachments/assets/ae70fd7e-9369-4111-a3a4-6ec1b72c6d4a" />

- Um print alterando o LDR pelo mock.

<img width="600" height="300" alt="exemplo-funcionamento1" src="https://github.com/user-attachments/assets/1c714d29-c1ee-4bf6-8b0c-3ee0fbea1911" />

- Um print dos logs do systemd ou do servico ativo.
<img width="889" height="367" alt="Screenshot From 2026-05-18 21-24-48" src="https://github.com/user-attachments/assets/24ecdfc0-170c-4f13-9a8f-064e763b190a" />



- A maior dificuldade encontrada foi entender o workflow do projeto, assim como entender como o script de serviço funcionava.
- Vitor Aguiar: desenvolvimento do script para para funções de leitura e escrita, Kamilla: Conversão do LDR para 0-100/implementação do daemon no serviço e teste.


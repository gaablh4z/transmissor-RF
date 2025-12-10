# PROJETO DE IMPLEMENTAÇÃO DA CAMADA DE ENLACE COM MICROCONTROLADORES E MÓDULOS RF

**AUTORES:** HENRIQUE DOS SANTOS SILVA, FILOMENA DAS SILVA SOARES
**VÍDEOTESTE:** https://drive.google.com/drive/folders/1DAnafmOXdIbbKg0OJNtWeHx6tWRQgeNX?usp=drive_link
**DATA:** 10/12/2025

## 1. INTRODUÇÃO E OBJETIVO

A comunicação de dados em meios físicos não guiados, como a radiofrequência, é suscetível a interferências e perdas de pacotes. Conforme proposto, este projeto visa implementar as funções essenciais da Camada de Enlace (Modelo OSI), especificamente o Controle de Enlace e a Detecção de Erros. O sistema é composto por dois microcontroladores (Emissor e Receptor) comunicando-se via módulos RF 433MHz, onde o usuário insere uma sequência lógica via botões e o receptor a exibe via LEDs, com garantia de entrega (confiabilidade).

## 2. ESPECIFICAÇÃO DO HARDWARE (DESIGN E CONSTRUÇÃO)

O projeto físico foi construído utilizando os seguintes componentes, conforme requisitos:

*   **Microcontroladores:** 2x Placas compatíveis com Arduino (Uno/Nano).
*   **Camada Física:** 1x Par de Transmissor/Receptor RF 433MHz (Emissor) e 1x Par RF 433MHz (Receptor) para permitir comunicação bidirecional (Full-Duplex simulado).
*   **Interface de Entrada (Emissor):** 5x Push Buttons (P1, P2, P3 para dados; Reset/Send para controle).
*   **Interface de Saída:**
    *   **Emissor:** 1x LED de Status (L0) para feedback de ACK/NACK.
    *   **Receptor:** 3x LEDs (L1, L2, L3) para exibição da sequência recebida.

**Diagrama de Conexão (Resumo):**

*   **Emissor:** Botões com resistores de pull-up interno; Módulo TX no pino D11; Módulo RX no pino D12.
*   **Receptor:** LEDs nos pinos D4, D5, D6; Módulo RX no pino D11; Módulo TX no pino D12.

## 3. ALGORITMOS E PROTOCOLO (SOFTWARE)

Para atender à solicitação de especificação do algoritmo adotado, foram implementadas as seguintes técnicas no firmware:

### 3.1. Controle de Fluxo: Stop-and-Wait ARQ

Foi adotado o protocolo Stop-and-Wait (Pare e Espere) com retransmissão automática (ARQ).

*   **Funcionamento:** O Emissor envia um pacote e aguarda um tempo determinado (timeout). O próximo pacote só é enviado após a recepção de um sinal de reconhecimento (ACK - 0xAA) vindo do Receptor.
*   **Tratamento de Erros:** Caso o Emissor receba um não-reconhecimento (NACK - 0x55) ou ocorra o estouro do tempo limite, o mesmo pacote é retransmitido até 5 vezes antes de reportar falha.

### 3.2. Detecção de Erros: Checksum

Para garantir a integridade dos dados, cada pacote transmitido inclui um byte final de verificação calculado pela soma aritmética dos bytes de dados:

`Checksum = Σ(Dados[i])` (de i=0 a n)

O Receptor recalcula essa soma ao receber o pacote. Se o valor calculado coincidir com o valor recebido, a integridade é confirmada.

### 3.3. Estrutura do Pacote

Para aumentar a robustez contra duplicações, o pacote foi estruturado da seguinte forma:

`[ DADO_1 | DADO_2 | DADO_3 | ID_MSG | CHECKSUM ]`

O campo `ID_MSG` permite que o Receptor identifique se um pacote é novo ou uma retransmissão de um comando já processado, evitando a repetição indevida da sequência de LEDs.

## 4. DESAFIOS E SOLUÇÕES DE IMPLEMENTAÇÃO

Durante os testes práticos, identificou-se que a latência no acionamento dos LEDs causava timeout no Emissor. Foram aplicadas as seguintes otimizações no código-fonte:

*   **ACK Prioritário:** O código do Receptor foi reestruturado para enviar o sinal de ACK imediatamente após a validação do Checksum, antes de executar a rotina visual de piscar os LEDs.
*   **ACK em Rajada (Burst):** Devido à instabilidade do link RF, o Receptor envia o ACK múltiplas vezes consecutivas para garantir que o Emissor capture a confirmação.
*   **Redução de Baud Rate:** A taxa de transmissão foi ajustada para 500 bps, aumentando significativamente a imunidade a ruídos e o alcance do sinal.

## 5. CONCLUSÃO

O projeto atingiu todos os objetivos propostos. A implementação da Camada de Enlace via software permitiu uma comunicação robusta. O sistema é capaz de detectar erros de transmissão, solicitar retransmissão via NACK, confirmar recebimento via ACK e filtrar pacotes duplicados, demonstrando na prática os conceitos fundamentais de redes de computadores.

Biblioteca feita para comunicação entre Arduínos utilizando os módulos de rádio [nRF24L01](https://www.nordicsemi.com/eng/content/download/2730/34105/file/nRF24L01_Product_Specification_v2_0.pdf), disponíveis na sede da equipe.

O objetivo da biblioteca é trazer para alto nível os comandos necessários para se estabelecer a comunicação entre dispositivos de rádio utilizando diversos protocolos, sem que o usuário precise manipular registradores de baixo nível do nRF24L01 ou se preocupar com a implementação dos protocolos. A operação da biblioteca é bastante orientada a objetos

São três protocolos disponibilizados pela biblioteca:
* Listener ↔ Talker
* Mestre ↔ Escravo
* Servidor ↔ Cliente

### Listener ↔ Talker
Neste protocolo, um dos dispositivos de rádio apenas envia mensagens e o outro apenas recebe, isto é, a comunicação é realizada de forma unilateral. O Listener não é capaz de enviar mensagens para o Talker.

As mensagens enviadas do Talker para o Listener são sempre recebidas sem necessidade de que o usuário programe esse comportamento. É necessário apenas definir o endereço de um buffer onde as mensagens serão armazenadas, e o conteúdo do buffer será atualizado automaticamente a cada nova mensagem do Talker. Dessa forma, o usuário pode utilizar o conteúdo do buffer normalmente em seu código sem precisar manipulá-lo, pois seu conteúdo será sempre aquele da mensagem mais recente.




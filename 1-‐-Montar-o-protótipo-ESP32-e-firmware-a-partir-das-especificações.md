O firmware deve se comunicar pela porta serial do computador e responder os seguintes

comandos:
SET_LED X - onde X representa a intensidade de luminosidade do led entre 0 e 100, qualquer valor fora desse intervalo deve ser ignorado
GET_LED - deve retornar o valor da intensidade atual do led
GET_LDR - deve retornar o valor da leitura do ldr atual

A cada comando recebido o esp deverá escrever na saida do monitor serial se o comando foi executado com sucesso ou se houve algum erro

saidas:
RES SET_LED 1 - quando o valor inserido estiver no intervalo 0 a 100
RES SET_LED -1- qualquer entrada inválida do comando SET_LED
ERR Unknown command. - resposta para qualquer comando inválido
RES GET_LED Y - resposta para o comando GET_LED onde Y é o valor atual do led
RES GET_LDR Z - resposta para o comando GET_LDR onde Z é o valor atual do ldr

O envio de comandos deve ser feito pelo Monitor Serial do Arduino IDE (Ctrl+Shift+M)
O valor de intensidade do led deve iniciar em 10
Normalize o valor de intensidade entre 0 e 255 antes de gravar a informação na porta do LED
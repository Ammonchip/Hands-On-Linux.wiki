## Modificação da função `usb_read_serial()` pare leitura do Led:

- O código implementado dentro da função foi:

```
if (strncmp(usb_in_buffer, "RES GET_LDR", 11) == 0) {
        int ldr_value;
        sscanf(usb_in_buffer + 12, "%d", &ldr_value);
        return ldr_value;   
}else if (strncmp(usb_in_buffer, "RES GET_LED", 11) == 0) {
        int led_value;
        sscanf(usb_in_buffer + 12, "%d", &led_value);
        return led_value;
}
```
- Descrição:
1. Adicionei um `else` para fazer a comparação se os dados são do Led
2. Se for então ler o valor do `buffe usb_in_buffer` a partir da 12° posição, ou seja, apenas o numero inteiro.
3. Retorna `led_value`

## Sysfys

O Sysfs é um sistema de arquivos virtual fornecido pelo kernel do Linux. Ele serve como uma interface para que os usuários possam acessar e, em alguns casos, modificar informações sobre diversos subsistemas do kernel, dispositivos de hardware e seus respectivos drivers.

## Atributos struct kobj_attribute

1. attr: Contém informações básicas sobre o atributo, como o nome e as permissões. É uma estrutura genérica usada para descrever atributos no sysfs.

2. show: Ponteiro para a função que é chamada quando o atributo é lido. Esta função deve preencher o buffer buf com a representação em string do valor do atributo e retornar o número de bytes escritos no buffer.

3. store: Ponteiro para a função que é chamada quando o atributo é escrito. Esta função deve processar os dados fornecidos no buffer buf e atualizar o valor do atributo conforme necessário. Ela deve retornar o número de bytes processados.

**Aluno Responsável:** Thiago Wesley

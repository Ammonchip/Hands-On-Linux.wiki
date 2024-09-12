### Implementação da função `usb_read_serial()`  

- **O código implementado dentro da função foi:**  
```
if (strncmp(usb_in_buffer, "RES GET_LDR", 11) == 0) {
      int ldr_value;
      sscanf(usb_in_buffer + 12, "%d", &ldr_value);
      return ldr_value;
}
```
- **Descrição:**
1. Verifica se a string de resposta do ESP32 é `RES GET_LDR`.
2. Se for então ler o valor do buffe `usb_in_buffer` a partir da 12° posição, ou seja, apenas o numero inteiro.
3. Retorna o valor `ldr_value`.

- **Dificuldades:**
1. Achar a função certa para trabalhar com string em c
2. Saber qual função scan para se usar no espaço do kernel.

**Aluno Responsável:** Thiago Wesley





1) Explicação da necessidade de um resistor:

- O sensor LDR sozinho não gera variação de tensão, apenas variação de resistência conforme a intensidade da luz. Como o ADC do ESP32 mede tensão e não resistência, é necessário utilizar um resistor adicional ligado ao terra, formando um divisor de tensão. Dessa forma, a variação da resistência do LDR provoca uma variação proporcional na tensão de saída, que pode ser medida pelo ADC entre 0 V e a tensão de referência (Vref).

2) Informações coletadas pela serial.

* Luz da sala de aula:
<img width="626" height="223" alt="image" src="https://github.com/user-attachments/assets/483542d2-e403-43cf-9ae7-e19c23481932" />

- Sombra aplicada:
<img width="617" height="259" alt="image" src="https://github.com/user-attachments/assets/6122cddd-65ee-4ee5-9529-eab34d15b5f4" />

3) Dificuldades encontradas:
- Utilização de dois protoboards
- Identificação e mudança de resistor de 100K para 47K.

4) Contribuições:
- Rafael: ajudou na mudança da resistencia.
- Denis: desenvolvimento de firmware e testes.
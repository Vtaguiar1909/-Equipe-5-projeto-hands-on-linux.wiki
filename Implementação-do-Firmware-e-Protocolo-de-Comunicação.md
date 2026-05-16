1) Código-fonte completo do smartlamp.ino.

[main.cpp](https://github.com/user-attachments/files/27825125/main.cpp)

2) Prints do Monitor Serial.
<img width="1920" height="1080" alt="Screenshot_20260515_200007" src="https://github.com/user-attachments/assets/c5d4d018-e7cd-4fea-a307-aa691bc4b629" />
<img width="1920" height="1080" alt="Screenshot_20260515_200136" src="https://github.com/user-attachments/assets/5fc5b5e6-df73-4788-8c2b-26d33e1a7c23" />

3) Explique como você normalizou os valores do LDR (0-4095 para 0-100) e do LED (0-100 para 0-255).

No ESP32, o valor lido pelo LDR vem do conversor ADC em uma faixa de 0 a 4095, onde 0 representa ausência de luz e 4095 representa luminosidade máxima. Para facilitar o uso desses dados em porcentagem, esse valor é normalizado para uma escala de 0 a 100 aplicando uma regra de três simples, ou seja, multiplicando o valor lido por 100 e dividindo por 4095. Assim, por exemplo, uma leitura de 2048 corresponde aproximadamente a 50% de luminosidade. Já para o controle do LED via PWM, o ESP32 trabalha com uma escala de 0 a 255, onde 0 significa LED apagado e 255 brilho máximo. Como o controle desejado está em porcentagem (0 a 100), também é feita uma conversão linear, multiplicando o valor percentual por 255 e dividindo por 100. Dessa forma, 50% de intensidade resulta em um valor próximo de 127 no PWM. Esse processo de normalização permite que sensores e atuadores com escalas diferentes possam ser facilmente integrados de forma proporcional e intuitiva no mesmo sistema.

4) Listar as dificuldades encontradas e as soluções aplicadas.

- Código poluído.
- Limpeza de lixo na serial.
- Regra de tres para conversão.

5) Enumerar as contribuições de cada integrante.

- Denis: Desenvolvimento de Firmware
- Rafael: Teste de integração.

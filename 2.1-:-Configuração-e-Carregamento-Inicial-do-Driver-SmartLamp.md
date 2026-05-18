Para encontrar o VendorID e ProductID foi utilizado o comando lsusb, desta forma conseguimos listar os dispositivos conectados. 
Após isso foi encontrado o seguinte valor: 10c4:ea60

Onde o VendorID é a primeira parte: 10c4
E o ProductID é segunda parte: ea60

Ambos os valores foram colocados em hexadecimal no código.


#define VENDOR_ID   0x10c4
#define PRODUCT_ID  0xea60 

Posteriormente foi adicionado o driver cp210x no blacklist para impedir que o driver padrão seja carregado automaticamente.
desta forma impedimos que o driver padrão seja carregado e adicionamos o nosso. 

A mensagem pode ser vista abaixo:

<img width="571" height="89" alt="21" src="https://github.com/user-attachments/assets/e002abf8-005c-4bfb-a6cb-26767ab1282a" />

Liste os comandos utilizados para compilar, carregar e descarregar o driver (essa seção servirá como referência rápida durante todo o desenvolvimento das próximas tarefas):
    - Comando para compilar o driver: Make
    - Comando para carregar o módulo no kernel: sudo insmod probe_2025.ko 
    - Comando para verificar se o módulo está carregado: lsmod
    - Comando para visualizar os logs do kernel: dmesg -w
    - Comando para descarregar o módulo: sudo rmmod probe_2025

Dificuldades encontradas: Integraćão com a parte de hardware do sistema. 

Ajuda dos integrantes: Denis ajudou cedendo o esp32 para pegar os valores do VendorID e deviceID do dispositivo. 

Autor: Raphael Mello



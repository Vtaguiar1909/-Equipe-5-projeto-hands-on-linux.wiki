- O mocking de desenvolvimento paralelo tem forte importância na simulação unitária de como um componente da pipeline deve se comportar. As funções chamadas pelo kernel, attr_show e attr_store são simuladas de forma que possam correlatar a interoperação entre o firmware e o Driver. 
- Print de escrita em /sys/kernl/smartlamp/ldr:
<img width="636" height="110" alt="Screenshot From 2026-05-12 14-50-55" src="https://github.com/user-attachments/assets/ea9c4d9d-82e7-40ce-83d7-095bad09f0de" />

- Print de leitura em /sys/kernel/smartlamp/ldr:
<img width="643" height="133" alt="Screenshot From 2026-05-12 14-51-12" src="https://github.com/user-attachments/assets/33ebd19e-8679-463c-a5cb-27955471043f" />

- As principais dificuldades encontradas, foram a de leitura do código para entender o fluxo de trabalho e checagem dos módulos correspondentes no kernel.
- Vitor Aguiar: Desenvolvimento das estruturas para mocking dos drivers nas funções attr_show() e attr_store().
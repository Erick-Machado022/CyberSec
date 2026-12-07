# Sistemas Operacionais

## O que é um Sistema Operacional (SO)?

Um SO (sistema operacional) é quem coordena tudo o que acontece em um PC. Ele fica entre o usuário, aplicativos e o hardware do sistema, que atua como um gerenciador invisível que mantém a máquina funcionando.

Sem o SO, cada aplicativo precisaria ter o controle direto sobre o hardware do PC, como CPU, memória, arquivos e dispositivos de segurança. Tudo isso causaria conflitos rapidamente, por isso temos o SO para atuar como organizador central.

---

## Camadas de privilégio

Em um computador atual, existem diferentes partes no sistema que operam em vários níveis de permissão. Alguns componentes podem se comunicar diretamente com o hardware e outros em alguns ambientes mais seguros. Essa separação é intencional para ajudar a prevenir conflitos e problemas de segurança.

Temos duas camadas principais:

### Espaço do Kernel (Kernel Space)

É a área protegida de memória onde roda o núcleo do sistema operacional com privilégios máximos. Ele controla diretamente o hardware e os recursos críticos da máquina, ficando separado do espaço do usuário (User Space), onde ficam os aplicativos comuns.

### Espaço do Usuário (User Space)

Aqui é onde os apps padrão são executados. Aqui os apps são deliberadamente impedidos de acessar o hardware diretamente.

---

## Interfaces do Sistema Operacional

A interação do SO pode ser dividida em duas partes principais: a interface gráfica do usuário (GUI) ou interface de linha de comando (CLI).

### GUI — Interface Gráfica do Usuário

Normalmente é a mais popular de se usar, ela fornece uma representação gráfica das infos que o usuário deseja acessar, por exemplos ícones, pastas.

### CLI — Interface de Linha de Comando

É onde você insere comandos específicos para recuperar ou manipular informações.

Fiz um lab para pegar uma flag de um arquivo, tinha uma GUI mas preferi usar o CLI para aprender comandos Linux. (comandos aprendidos estao na pasta linux/comands)
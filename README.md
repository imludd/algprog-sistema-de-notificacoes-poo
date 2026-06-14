# algprog-sistema-de-notificacoes-poo

Sistema de Notificações

📋 Descrição

Este projeto foi desenvolvido em Java com o objetivo de demonstrar o uso de Interfaces, Polimorfismo, Listas e Programação Orientada a Objetos (POO).

O sistema permite o envio de notificações por diferentes canais de comunicação:

- 📧 E-mail
- 📱 SMS
- 💬 WhatsApp

Cada tipo de notificação possui sua própria implementação para o envio da mensagem, seguindo o contrato definido pela interface "Notificacao".

---

🎯 Objetivo da Atividade

Criar um sistema flexível para envio de notificações utilizando interfaces, permitindo que novos canais de comunicação possam ser adicionados futuramente sem alterar a lógica principal da aplicação.

---

🏗️ Estrutura do Projeto

Interface

Notificacao

Define o comportamento comum para todas as notificações.

void enviar(String mensagem);

Classes Implementadas

📧 NotificacaoEmail

Responsável por enviar mensagens por e-mail.

📱 NotificacaoSms

Responsável por enviar mensagens por SMS.

💬 NotificacaoWhatsApp

Responsável por enviar mensagens por WhatsApp.

🛠️ ServicoNotificacao

Classe responsável por realizar o envio da mensagem utilizando qualquer implementação da interface "Notificacao".

▶️ Main

Classe principal que:

- Exibe o menu de opções.
- Recebe a escolha do usuário.
- Solicita a mensagem.
- Envia a notificação pelo canal selecionado.

---

💻 Tecnologias Utilizadas

- Java
- Programação Orientada a Objetos (POO)
- Interface
- Polimorfismo
- Collections (ArrayList)

---

🚀 Como Executar

1. Compile o arquivo:

javac Main.java

2. Execute o programa:

java Main

---

📌 Exemplo de Uso

=== Sistema de Notificações ===

1 - E-mail 📧
2 - SMS 📱
3 - WhatsApp 💬

Escolha o tipo de notificação: 2

Digite a mensagem:
Sua consulta foi confirmada.

Enviando SMS: Sua consulta foi confirmada.

---

📚 Conceitos Aplicados

- Criação e implementação de interfaces.
- Polimorfismo.
- Encapsulamento de responsabilidades.
- Reutilização de código.
- Utilização de listas para armazenar objetos de diferentes implementações.

---

👨‍💻 Autor

Ludmilla Santos

Graduanda em Ciência da Computação

Desenvolvedora em formação, com interesse em tecnologia, programação e desenvolvimento de software. Este projeto foi desenvolvido como atividade prática para aplicação dos conceitos de Programação Orientada a Objetos em Java.
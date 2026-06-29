# Educational Keylogger

Este repositório contém um exemplo educacional de um *Keylogger* desenvolvido em Python. O projeto tem como objetivo demonstrar, para fins acadêmicos e de conscientização em cibersegurança, como ferramentas simples podem operar e os desafios enfrentados por soluções de antivírus tradicionais na detecção de comportamentos personalizados.

## ⚠️ Aviso Legal (Importante)
Este software é fornecido **estritamente para fins educacionais**. O uso deste código para monitorar dispositivos sem autorização explícita é ilegal e antiético. Não me responsabilizo por qualquer uso indevido. Utilize apenas em máquinas de sua propriedade ou ambientes de laboratório controlados.

## Descrição do Projeto
O script foi desenvolvido utilizando Python 3.x. Ele utiliza a biblioteca `pynput` para capturar eventos de teclado e a biblioteca `requests` para exfiltrar (enviar) os dados coletados para um Webhook configurado.

### Principais Funcionalidades:
- **Captura em Tempo Real:** Monitora as teclas pressionadas pelo usuário.
- **Exfiltração via Webhook:** Envia os dados capturados para um endpoint HTTP configurado.
- **Multithreading:** Executa o envio dos dados em uma thread separada para não bloquear a entrada do usuário.
- **Buffer Dinâmico:** Armazena as teclas antes de enviá-las, reduzindo o tráfego de rede.

## Por que a "baixa detecção"?
Este projeto exemplifica como ferramentas simples, sem uma "assinatura" maliciosa conhecida, podem ser invisíveis para defesas básicas. Antivírus baseados em assinaturas estáticas podem não bloquear o script pois:
1. O código utiliza bibliotecas legítimas e APIs padrão do sistema.
2. O binário gerado é único e não possui histórico de ameaças em bancos de dados globais.
3. Não utiliza técnicas complexas de ofuscação, comportando-se como um script de automação comum.

## Como utilizar (Ambiente de Teste)

### Pré-requisitos
- Python 3.x instalado.
- Bibliotecas necessárias: `pip install pynput requests`

### Configuração
1. Abra o arquivo `keylogger.py`.
2. Altere a variável `WEBHOOK_URL` para o seu endpoint de teste (ex: webhook.site).
3. Execute o script: `python keylogger.py`.

---
*Projeto desenvolvido como parte dos estudos em Ciência da Computação para análise de vulnerabilidades e defesa de endpoints.*

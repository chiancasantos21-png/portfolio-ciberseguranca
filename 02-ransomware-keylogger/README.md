# Estudo de Ransomware e Keylogger — simulações seguras e defesa

## 1. Objetivo

Compreender o funcionamento geral de ransomware e keyloggers, analisar seus riscos e estudar formas de prevenção, detecção e resposta a incidentes. As atividades práticas devem ser limitadas a arquivos de teste e ambientes próprios.

## 2. Limites de segurança

Este projeto não implementa ocultação de processos, captura furtiva de teclas, persistência, envio remoto de dados capturados ou propagação. Esses comportamentos podem causar dano e comprometer a privacidade. A proposta é estudar os conceitos e usar simulações benignas e transparentes.

## 3. Ransomware: funcionamento

Ransomware é uma categoria de malware que impede o acesso a dados ou sistemas, frequentemente por meio de criptografia, e exige pagamento para supostamente restaurar o acesso.

Etapas comuns observadas em incidentes:
1. Acesso inicial por phishing, credenciais comprometidas ou vulnerabilidade.
2. Execução do código malicioso.
3. Identificação de arquivos e recursos acessíveis.
4. Criptografia ou bloqueio de dados.
5. Exibição de uma nota de resgate.
6. Possível tentativa de apagar cópias de segurança ou dificultar a recuperação.

Uma simulação didática deve usar somente arquivos fictícios em uma pasta temporária criada para o exercício. Deve oferecer uma função de restauração e nunca percorrer diretórios pessoais ou unidades inteiras.

## 4. Criptografia e recuperação

Criptografia transforma dados legíveis em conteúdo que depende de uma chave para ser recuperado. Em aplicações legítimas, bibliotecas como `cryptography` oferecem mecanismos de criptografia autenticada. A chave deve ser protegida e não deve ser publicada no GitHub.

Para um exercício seguro:
- criar arquivos de texto sem dados pessoais em uma pasta exclusiva;
- documentar o estado original;
- executar uma demonstração limitada à pasta de laboratório;
- recuperar os arquivos;
- comparar os arquivos recuperados com os originais;
- apagar a pasta de teste ao terminar.

## 5. Keylogger: funcionamento e riscos

Keylogger é um software ou dispositivo que registra teclas digitadas. Pode capturar senhas, mensagens e outras informações privadas. Um keylogger malicioso pode tentar esconder sua execução e transmitir os registros para terceiros.

Neste projeto, o estudo deve ser conceitual e defensivo. Não são fornecidos mecanismos para captura furtiva, ocultação, persistência ou transmissão de teclas.

## 6. Como detectar e se proteger

- Manter sistema operacional, navegador e aplicações atualizados.
- Usar antivírus/EDR e firewall.
- Restringir privilégios administrativos.
- Não abrir anexos ou links inesperados.
- Usar MFA e gerenciador de senhas.
- Manter backups offline ou imutáveis e testar a restauração.
- Monitorar processos, inicialização automática e conexões incomuns.
- Isolar o equipamento suspeito e acionar a equipe responsável.
- Preservar logs e evidências antes de reinstalar ou apagar arquivos.

## 7. Matriz de riscos

| Ameaça | Impacto possível | Medida de defesa |
|---|---|---|
| Ransomware | Indisponibilidade e perda de dados | Backups isolados, EDR, atualização e menor privilégio |
| Keylogger | Roubo de credenciais e privacidade | MFA, proteção de endpoint e análise de processos |
| Phishing | Comprometimento inicial | Treinamento, filtros e verificação de links |
| Exfiltração | Vazamento de informações | Controle de saída, DLP e monitoramento |

## 8. Registro do estudo

| Atividade | Status |
|---|---|
| Estudar o conceito de ransomware | Documentado |
| Estudar criptografia e recuperação | Documentado |
| Implementar simulação local segura | A realizar e registrar |
| Estudar o conceito de keylogger | Documentado |
| Analisar medidas de detecção e prevenção | Documentado |
| Adicionar capturas reais | A realizar |

## 9. Conclusão

O estudo demonstra que ransomware afeta principalmente a disponibilidade e a integridade dos dados, enquanto keyloggers ameaçam a confidencialidade. Backups testados, atualizações, menor privilégio, MFA e monitoramento reduzem o risco e ajudam na recuperação.

## 10. Referências

- Python: https://docs.python.org/3/
- Cryptography: https://cryptography.io/
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
- CISA StopRansomware: https://www.cisa.gov/stopransomware

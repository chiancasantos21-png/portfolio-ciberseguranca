# Auditoria de credenciais em laboratório com Kali Linux e Medusa

## 1. Objetivo

Estudar como credenciais fracas podem comprometer serviços de rede e compreender como ferramentas de auditoria, como o Medusa, são usadas em avaliações autorizadas. O laboratório proposto utiliza Kali Linux e Metasploitable 2 em uma rede virtual isolada.

## 2. Escopo e segurança

- Alvo permitido: máquina Metasploitable 2 pertencente ao laboratório.
- Máquina de análise: Kali Linux.
- Rede: Host-only ou rede interna isolada do VirtualBox.
- Não realizar tentativas contra endereços públicos ou equipamentos de terceiros.
- Não armazenar senhas reais neste repositório.

## 3. Componentes

| Componente | Função |
|---|---|
| Kali Linux | Estação de auditoria e análise |
| Metasploitable 2 | Máquina intencionalmente vulnerável para treinamento |
| Medusa | Ferramenta de auditoria de autenticação |
| Nmap | Identificação de hosts, portas e serviços |
| smbclient | Cliente para interagir com compartilhamentos SMB |

## 4. Conceitos estudados

### Força bruta

Consiste em testar várias combinações de credenciais até encontrar uma que seja aceita. O risco aumenta quando há senhas curtas, previsíveis ou reutilizadas.

### Password spraying

Consiste em testar uma senha comum contra várias contas, em vez de testar muitas senhas contra uma única conta. Pode reduzir a chance de bloqueio em ambientes mal configurados, por isso políticas de autenticação e monitoramento são importantes.

### FTP

FTP é um protocolo de transferência de arquivos. A porta de controle tradicional é TCP/21. FTP sem proteção criptográfica pode expor credenciais e conteúdo em trânsito.

### SMB

SMB é um protocolo de compartilhamento de arquivos, impressoras e outros recursos. Em redes atuais, é comum encontrar SMB sobre TCP/445. A enumeração de contas e o uso de senhas fracas podem aumentar o risco de acesso não autorizado.

### DVWA

Damn Vulnerable Web Application é uma aplicação web deliberadamente vulnerável para treinamento. Seu formulário de login é uma aplicação web, não o serviço FTP. A autenticação web e a autenticação FTP/SMB são mecanismos distintos.

## 5. Registro do laboratório

Preencha com os dados reais do seu ambiente:

| Item | Registro |
|---|---|
| Data do teste | A preencher |
| VirtualBox | A preencher |
| Versão do Kali | A preencher |
| Versão do Metasploitable | A preencher |
| IP do Kali na rede de laboratório | A preencher |
| IP do Metasploitable | `192.168.56.101` (observado anteriormente; confirmar antes de reutilizar) |
| Tipo de rede | Host-only (confirmar configuração atual) |

### Evidência observada até o momento

Durante uma sessão de laboratório, foi estabelecida uma conexão FTP com o host `192.168.56.101` e o servidor apresentou uma mensagem de login bem-sucedido para a conta de laboratório `msfadmin`. Isso demonstra acesso ao serviço FTP, não controle administrativo completo do sistema operacional.

### Testes que ainda precisam de validação

- [ ] Confirmar a configuração atual das interfaces de rede das duas VMs.
- [ ] Registrar a descoberta de serviços e portas com Nmap.
- [ ] Validar a configuração do DVWA e identificar seu endereço correto.
- [ ] Corrigir os parâmetros do teste HTTP no Medusa. Resultados anteriores exibiram avisos `Invalid method`; portanto, as mensagens `SUCCESS` não devem ser tratadas como credenciais confirmadas.
- [ ] Realizar o estudo de SMB no laboratório e validar somente acessos autorizados com `smbclient`.
- [ ] Guardar capturas de tela próprias, sem incluir senhas.

## 6. Interpretação responsável dos resultados

Uma mensagem `SUCCESS` de uma ferramenta não é, isoladamente, prova suficiente de autenticação válida. É necessário compreender o critério usado pelo módulo, observar respostas do serviço e confirmar o acesso por um método independente e autorizado.

Uma conexão FTP bem-sucedida permite interagir com o serviço FTP conforme as permissões da conta. Ela não significa automaticamente que o usuário obteve um terminal ou controle total da máquina.

## 7. Recomendações de mitigação

- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Desabilitar serviços desnecessários.
- Aplicar senhas únicas e robustas.
- Implementar MFA quando disponível.
- Limitar tentativas de autenticação e monitorar falhas.
- Restringir SMB a redes e hosts autorizados.
- Desabilitar SMBv1 quando não for necessário e manter sistemas atualizados.
- Aplicar menor privilégio às contas e compartilhamentos.
- Centralizar e revisar logs de autenticação.

## 8. Conclusão

O laboratório permite compreender a relação entre serviços de rede, autenticação e risco de credenciais fracas. O principal aprendizado é que identificar uma porta aberta, testar uma credencial e obter acesso ao sistema são eventos diferentes. Os resultados devem ser validados antes de serem declarados como sucesso.

## 9. Evidências

Crie a pasta `images/` e adicione apenas capturas reais do seu laboratório. Identifique cada imagem com uma legenda e data. Não inclua senhas, tokens ou dados pessoais.

## 10. Referências

- Kali Linux: https://www.kali.org/
- Medusa: http://www.foofus.net/jmk/medusa/medusa.html
- DVWA: http://www.dvwa.co.uk/
- Nmap: https://nmap.org/book/
- SMB overview (Microsoft): https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview

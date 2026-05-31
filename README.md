Proteção Avançada do Arquivo HOSTS no Windows
Visão Geral
Este projeto fornece scripts PowerShell para aplicar uma camada adicional de proteção ao arquivo hosts do Windows, dificultando alterações não autorizadas por usuários, aplicações e até administradores locais.
O método utilizado combina:
•	Remoção de permissões de escrita.
•	Negação explícita de modificação.
•	Definição do proprietário como TrustedInstaller.
•	Configuração do arquivo como somente leitura.
Importante: Não existe método capaz de impedir permanentemente um administrador local de modificar um arquivo do sistema. Um administrador sempre poderá assumir a posse do arquivo e redefinir as permissões. Este projeto tem como objetivo aumentar significativamente a dificuldade de manipulação indevida.
________________________________________
Localização do Arquivo HOSTS
C:\Windows\System32\drivers\etc\hosts
________________________________________
Script de Bloqueio
Execute o PowerShell como Administrador.
$hostsPath = "$env:SystemRoot\System32\drivers\etc\hosts"

Write-Host "Aplicando bloqueio forte no arquivo hosts..." -ForegroundColor Yellow

# Remove atributo somente leitura temporariamente
attrib -R $hostsPath

# Backup da ACL atual
icacls $hostsPath /save "$env:SystemRoot\System32\drivers\etc\hosts_acl_backup.txt"

# Desativa herança copiando permissões atuais
icacls $hostsPath /inheritance:d

# Remove permissões comuns
icacls $hostsPath /remove:g Users
icacls $hostsPath /remove:g "Authenticated Users"
icacls $hostsPath /remove:g Everyone
icacls $hostsPath /remove:g Administrators

# Garante leitura para SYSTEM e Administrators
icacls $hostsPath /grant:r "SYSTEM:RX"
icacls $hostsPath /grant:r "Administrators:RX"
icacls $hostsPath /grant:r "Users:RX"

# Nega escrita/modificação explicitamente
icacls $hostsPath /deny "Users:W,M"
icacls $hostsPath /deny "Authenticated Users:W,M"
icacls $hostsPath /deny "Administrators:W,M"

# Define TrustedInstaller como proprietário
icacls $hostsPath /setowner "NT SERVICE\TrustedInstaller"

# Marca como somente leitura
attrib +R $hostsPath

Write-Host "Bloqueio aplicado. Administradores não devem conseguir editar diretamente sem tomar posse do arquivo." -ForegroundColor Green
________________________________________
Script de Desbloqueio
Execute o PowerShell como Administrador.
$hostsPath = "$env:SystemRoot\System32\drivers\etc\hosts"

Write-Host "Removendo bloqueio do arquivo hosts..." -ForegroundColor Yellow

# Remove somente leitura
attrib -R $hostsPath

# Toma posse novamente
takeown /f $hostsPath

# Dá controle total para Administrators
icacls $hostsPath /grant Administrators:F

# Remove negações
icacls $hostsPath /remove:d Administrators
icacls $hostsPath /remove:d Users
icacls $hostsPath /remove:d "Authenticated Users"

# Reseta ACL para padrão
icacls $hostsPath /reset

Write-Host "Arquivo hosts desbloqueado." -ForegroundColor Green
________________________________________
Como Funciona
Bloqueio
O script realiza as seguintes ações:
1.	Remove o atributo de somente leitura temporariamente.
2.	Cria um backup das ACLs atuais.
3.	Desabilita herança de permissões.
4.	Remove permissões de escrita dos grupos comuns.
5.	Mantém acesso somente leitura para:
o	SYSTEM
o	Administrators
o	Users
6.	Cria regras explícitas de negação para escrita e modificação.
7.	Define TrustedInstaller como proprietário do arquivo.
8.	Reativa o atributo de somente leitura.
Desbloqueio
O script:
1.	Remove o atributo de somente leitura.
2.	Assume a posse do arquivo.
3.	Concede controle total ao grupo Administrators.
4.	Remove regras de negação.
5.	Restaura as permissões padrão.
________________________________________
Considerações de Segurança
O que este projeto protege
•	Alterações acidentais no arquivo HOSTS.
•	Softwares executados sem privilégios elevados.
•	Scripts maliciosos executados por usuários comuns.
•	Ferramentas que dependem apenas das permissões padrão do Windows.
O que este projeto NÃO protege
•	Administradores locais determinados.
•	Malware executado com privilégios administrativos.
•	Alterações realizadas via boot offline.
•	Ataques com acesso físico ao equipamento.
•	Modificações realizadas por ferramentas que assumam a posse do arquivo.
________________________________________
Recomendação para Ambientes Corporativos
Para proteção adicional, recomenda-se utilizar:
•	Microsoft Defender.
•	Microsoft Defender for Endpoint.
•	AppLocker.
•	Windows Defender Application Control (WDAC).
•	Group Policy (GPO).
•	Soluções EDR/XDR.
•	Monitoramento de integridade de arquivos (FIM).
________________________________________
Aviso
Utilize este projeto por sua própria conta e risco. Recomenda-se testar em ambiente de homologação antes de aplicar em produção.
________________________________________
Licença
MIT License

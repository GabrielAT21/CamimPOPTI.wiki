Procedimento padrão:

1.0 Instalar certificado digital no computador que utilizará para iniciar a instalação do
certificado no sistema. 

1.1 Na pasta ‘\Onedrive\atualização de sistema\CERTIFICADOS DIGITAIS - INSTALAR
NFSe NO PC RECEP’ tem uma pasta certificados digitais, com todos os certificados
disponíveis. Se o posto for na Cidade do Rio de Janeiro, instale o certificado da Operadora e
da Clínica. Se for fora da cidade do Rio de Janeiro, instale somente o Certificado da
Operadora.

1.2 Abra o sistema Camim e clique em cadastro -> certificado digital. Para incluir o
certificado, os campos de configuração devem estar preenchidos corretamente:
”SLLib:libWinCrypt”, “CryptLib: cryWinCrypt”, “HttpLib: httpWinHttp”, “XMLSignLib: xsMsXml”.
Inclua um novo clicando na ‘folhinha’. Todos os demais campos devem ser preenchidos com os
dados da empresa referente ao seu certificado. Notar que se a senha de acesso web ao
notacarioa.com.br for minúscula, é necessário digitar no windows, copiar e colar no sistema.

1.3 Copiar a pasta NFSe que está em \Onedrive\atualização de sistema\Instala NFSe no
PC Recep para C:\camim. Caso não haja a pasta camim, crei uma em c:.

1.4  Abrir CMD em modo ADM. Executar os seguintes comandos: cd \camim\nfse\dll
(Enter). Após digite: instala.bat (Enter). Se a mensagem for 3x “1 arquivo copiado”, o processo
está ok.

1.5 Em sistema -> Cadastro da empresa -> Aba RPS de mensalidade preencha os campos corretamente "Serie NFSe Operadora: qualquer numero que não esteja sendo utilizado
em outra unidade, de preferencia sequencial, "SÉRIE NFSE CLINICA:1" "SÉRIE NFSE
LABORATORIO: 1", "PASTA NFSE EMISSÃO: C:\CAMIM\NFSE\EMISSAO", "PASTA NFSE
XML: C:\CAMIM\NFSE\XML".

1.6 Copiar o arquivo “CertifcadoDigitalO” e as pastas “ArchINI”, “SCHEMAS” que se
encontraM na pasta \Onedrive\atualização de sistema\Instala NFSe para a pasta do servidor.

1.7 Instalar a DLL em cada computador que emitirá a nota, na pasta \Onedrive\atualização
de sistema\Instala NFSe no PC Recep\NFSe, copie a pasta DLL e cole em \C:com computador.
Execute o CMD como administrador e 
Na pasta \OneDrive\Atualização Sistema\INSTALA NFSe NO PC RECEP\NFSe\DLL tem
uma bat chamada instala, que registra as DLLs necessárias no windows para emissão de
NFSe. Copie a pasta NFSe para c:\camim e acesse C:\camim\nfse\dll - Execute a BAT.em CMD
modo ADM.

1.8 O processo para emissão foi concluído, teste a emissão. Como o processo é
relativamente dependente do gestor de TI, em caso de intercorrência, acione o mesmo.

Se necessário verifique o POP completo [POP 17002](https://github.com/GabrielAT21/CamimPOPTI/blob/main/TI-17002-CONFIGURANDO%20SERVIDOR%20DE%20NFSe.pdf)
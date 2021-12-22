Procedimento padrão:

1.0 Considerando que:
1) O sistema do eletrocardiograma já se encontra instalado. (ECG 12S da ECAFIX).
E com nome de usuário e senha de acesso sendo camim minúsculo.
2) O computador esteja em rede e acessando a pasta do servidor.
3) O aparelho de eletrocardiograma esteja funcionando normalmente.
4) Não há outra instalação do mesmo no registro do windows.
5) É necessário que as extensões dos arquivos conhecidos do windows estejam
sendo visualizadas.

1.1 Abra o executar (Windows + R), digite %APPDATA%, tecle enter.

1.2 Abra a pasta postgreSQL.

1.3 Crie um arquivo texto chamado: pgpass.CONF

1.4 Abra o arquivo e digite: *:*:*:*:*

1.5 Salve o Arquivo.

1.7 Vá para pasta: C:\ecg12spc\postgresql\data. Abra o arquivo pg_hba.conf.

1.8 Altere o parâmetro para trust ao invés de md5, salve.

1.9 Vá para pasta C:\ECG12SPC\postgresql\bin. Copie para esta pasta o arquivo conect.ini que fica na pasta do servidor, no mesmo local onde está o "CAMIM.EXE".

1.10 Ainda na pasta C:\ECG12SPC\postgresql\bin, Copie todo o conteúdo da pasta do 
“onedrive\atualização de sistema\Eletrocardiograma.exe e suas DLLs para integração” para a 
pasta C:\ECG12SPC\postgresql\bin.

1.11  Crie atalhos no desktop dos executáveis “camimeletrocardiograma.exe” que leva os
lançamentos de eletrocardiogramas feitos na recepção para o sistema do eletro e o 
“eletrocardiograma.exe” que serve para chamar os pacientes que aguardam para realizar o 
eletrocardiograma.

1.12 Vá para pasta C:\ECG12SPC\postgresql\bin e clique duas vezes em 
pgAdmin3.exe.

1.13 O postgreSQL abrirá com o banco desconectado:

1.14 clique duas vezes em postgresql 8.4 (localhost:5432).

1.15 Clique com botão direito em ‘login roles’ e em nova role de login.

1.16 Preencher nome da role e senha ‘camim’ MINÚSCULO! 

1.17  Na aba role privileges selecione todos os ítens. Clique em ok. Feche o postgre.

1.18 Primeiro execute o camimeletrocardiograma.exe, ele deixa um ícone ao lado do 
relógio. Somente após, abra o programa que roda o eletrocardiograma ECG 12S PC.

Se necessário verifique o POP completo [POP 17001](https://github.com/GabrielAT21/CamimPOPTI/blob/main/TI-17001-INSTALANDO%20INTEGRADOR%20COM%20SISTEMA%20ECG%2012S.pdf)




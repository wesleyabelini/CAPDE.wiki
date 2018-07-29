**CAPDE** é um software de código aberto, qual foi desenvolvido com o intuito de auxiliar no processo de gerenciamento dos servidores, de modo que, facilite o cadastro, capacitação e identificação de servidores devidamente aptos para colaborar em determinada região.
Atualmente disponível para Windows, qual pode ser feito o download da versão mais recente em [Releases](https://github.com/wesleyabelini/CAPDE/releases). Para cada versão do CAPDE, estará disponível um arquivo *.zip que após o download deverá ser descompactado e por fim executado sem que haja a necessidade de instalar. Para que o CAPDE funcione de fato, é necessário que o sistema esteja de acordo com os requisitos de software, qual pode ser conferido abaixo.

## Requisitos de Software

- **Microsoft .NET Framework 4.6.1** (ou superior) - Para mais informações, acesse [Microsoft .NET Framework 4.6.1](https://www.microsoft.com/pt-br/download/details.aspx?id=49982).
- **SQL Server LocalDB** - Download [SQL Server 2017 Express LocalDB](https://go.microsoft.com/fwlink/?LinkID=799012).
- **Google Drive API** -  Consulte abaixo o subitem Backup.

### Backup

> O CAPDE foi desenvolvido para realizar o backup localmente todas as vezes que for finalizado. Após o backup local for realizado, o sistema tenta realizar o upload para o Google Drive, no entanto, é necessário configurar a API para tal tarefa. Para mais informações sobre como realizar o backup no Google Drive, consulte o guia [Habilitando Google Drive Backup](https://github.com/wesleyabelini/CAPDE/wiki/Habilitando-Google-Drive-Backup).

## Licença
O software é distribuído sob [MIT License](https://mit-license.org) - qual pode ser conferida em [LICENSE](https://github.com/wesleyabelini/CAPDE/blob/master/LICENSE).
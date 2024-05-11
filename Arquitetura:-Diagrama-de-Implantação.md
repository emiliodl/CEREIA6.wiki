# Diagrama de Implantação do CliniMatch
![image](https://github.com/emiliodl/CEREIA6/assets/116290320/c3c2c8e8-38c1-4024-bd46-4a968043ec1f)

- **Cliente** (Dispositivo do Usuário):
Aplicação Web Streamlit: Serve como a interface do usuário, construída com Streamlit e acessível via navegadores web ou mobile. Os usuários interagem com o CliniMatch para inserir dados do paciente, visualizar os estudos e contactar a equipe de pesquisa. A comunicação com o servidor é realizada através de HTTPS para assegurar a segurança dos dados.

- **Servidor de Aplicação** (Streamlit Sharing):
Streamlit App Server: Hospeda o aplicativo Streamlit e executa a lógica do backend, tratando de funcionalidades como filtro do estudos clinícos e comunicação com a base de dados, além do registro da recomendação de um dado paciente. A comunicação com o banco de dados é efetuada via TCP/IP, e o servidor fornece uma REST API para processamento de backend complexo.

- **Banco de Dados** (Servidor de Banco de Dados):

Este diagrama ilustra uma arquitetura em três camadas, cada uma isolada e independente, permitindo atualizações e manutenção sem interrupções transversais. A estrutura promove a estabilidade, a escalabilidade e a segurança, essenciais para uma operação ininterrupta e eficiente do CliniMatch.
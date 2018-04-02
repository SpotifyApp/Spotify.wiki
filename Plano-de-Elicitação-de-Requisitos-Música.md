<h1>✅ Elicitação de requisitos de Músicas</h1>
<h3>Histórico de revisão</h3>

Data | Responsável | Versão| Mudança realizada|
--------- | ------| --------| ------------ |
31/03/2018     | Eduardo Júnio |   1.0   |  Primeira versão do plano de elicitação   |
02/04/2018     | Amanda Bezerra |   2.0   |  Segunda versão do plano de elicitação   |


<h2> 🎧 Introdução </h2>

<p align="justify">Esse plano de elicitação foi desenvolvido para a disciplina de Requisitos de software da Universidade de Brasília, campus Gama. Visa obter a maior quantidade de informações a respeito  da "área de música" do Spotify app. Esse artefato faz parte de um conjunto de outros artefatos do módulo 3 (elicitação de requisitos) que foram divididos nas seguintes áreas: usuário, marketing, monetização, música, integração e design.</p> 

<h2> 🎧 Objetivo </h2>

<p align="justify">Esse documento tem como objetivo apresentar as técnicas aplicadas no levantamento de requisitos da parte de música do spotify, focando também na rastreabilidade, afim de identificar a fonte do levantamento dos requisitos e a base para tomada de decisões. As técnicas utilizadas foram: Observação participativa e Storytelling.</p>

<h3> ℹ️ Universo de informação </h3>

As informações foram obtidas a partir das seguintes fontes:
<ul>
  <li>Usuários do Spotify: Eduardo Júnio e Amanda Bezerra</li>
  <li>Observação participativa</li>
  <li>Vídeos de dois usuários utilizando o aplicativo</li>
  <li>Site de informações/documentação do spotify</li>
  <li>Storytelling</li>
</ul>

<h2>🎧 Plano de elicitação</h2>

Optou-se por utilizar as técnicas de Observação  e Storytelling para a elicitação dos requisitos relacionados à área de músicas do spotify. Logo abaixo apresentamos uma breve descrição de cada um. 

<h3>🔍 Observação Participativa</h3>

<p align="justify">A observação é uma técnica que possibilita observar, no próprio ambiente no qual o software será implementado, as tarefas sendo executadas pelos interessados, sem interferir no ambiente. Obtém-se os requisitos com base nas tarefas realizadas pelos interessados.</p>
<p align="justify">Foram capturados vídeos a partir da tela dos usuários Amanda e Eduardo enquanto estes utilizavam o aplicativo e posteriormente foram realizadas análises e anotações para se realizar o levantamento de requisitos.</p>
<p align="justify">Optou-se por organizar as anotações em "interações" que detalham uma determinada interação do usuário com o aplicativo. Para cada interação é listado o que o usuário fez,  anexado um ou mais prints retirados dos vídeos gravados enquanto o usuário realizava a interação e em seguida é feito um levantamento de quais foram as necessidades e ações do usuário observadas durante as interações.</p>

<p align="justify">As anotações realizadas nesta técnica podem ser acessadas [aqui](https://docs.google.com/document/d/129LlsqpO-hPirJ2psny-A67Ms2avZkXURgtzK77imz8/edit)</p>
Os vídeos utilizados durante esta técnica podem ser acessados [aqui](https://drive.google.com/drive/folders/1AO_csKjmjIGtgCR_OSzN0olOFou4VTwR)

<p align="justify">A seguir, está listado todos os requisitos elicitados durante esta técnica:</p>
* Acessar a biblioteca
* Criar playlist
* Excluir playlist
* Renomear playlist
* Seguir playlist
* Acessar lista de playlists
* Reproduzir playlist
* Acessar rádio de uma playlist
* Buscar playlist
* Reproduzir música
* Adicionar música a uma playlist
* Adicionar música à fila de reprodução
* Acessar rádio de uma música
* Salvar música
* Remover música salva
* Buscar música
* Salvar álbuns completos
* Remover álbum salvo
* Acessar lista de álbuns salvo
* Reproduzir um álbum
* Acessar rádio de um álbum
* Buscar álbum
* Visualizar perfil de um artista
* Seguir artista
* Acessar lista de artistas seguidos
* Buscar artista
* Acessar lista de artistas relacionados a um artista
* Seguir podcast
* Acessar lista de podcasts seguidos
* Deixar de seguir podcast
* Acessar lista de episódios de um podcast
* Reproduzir um episódio de podcast
* Acessar lista de episódios de podcast não reproduzidos
* Buscar podcast
* Seguir programadas de vídeos
* Acessar lista de programas seguidos
* Deixar de seguir um programa
* Acessar lista de vídeos de um programa
* Reproduzir um vídeo
* Acessar lista de vídeos não reproduzidos
* Buscar vídeos



<h3>🎭 Storytelling</h3>

<p align="justify">Técnica que se baseia na utilização de histórias em grupos de pessoas, incluindo organizações, como um método de comunicação para que os envolvidos possam compartilhar conhecimento.</p>

* Levantamento do requisito de playlists de músicas nacionais:
![Playlist nacional](https://github.com/Eduardojvr/Spotify/blob/master/imagens/Storytelling.png)
* Levantamento do requisito de Lista de músicas tocadas recentemente
![](https://github.com/Eduardojvr/Spotify/blob/master/imagens/Storytelling2.png)

<p align="justify">A seguir, está listado todos os requisitos elicitados durante esta técnica:</p>
* Músicas regionais
* Músicas nacionais
* Top 50 mais tocadas no mundo
* Top 50 nacionais mais tocadas
* Top virais do país
* Top virais global
* Novidade da semana
* Podcasts de músicas
* Playlists nacionais
* Informações sobre músicas
* Álbuns
* Daily music: playlists automáticas que vão se formando e adaptando a medida que os gostos mudam.
* Autoplay: Quando termina a reprodução de um álbum, uma playlist ou uma seleção de faixas, o Spotify vai tocar automaticamente músicas parecidas para que o som não pare nunca.
*  Lista de músicas tocadas recentemente
* Recomendações de músicas
* Playlist de músicas
* Rádio de músicas
* Playlists Fresh finds: playlist de artistas independentes e emergentes
* Salvar músicas 

<h2>🎧 Moscow (priorização de requisitos)</h2>
A partir das técnicas de elicitação apresentadas anteriormente foi construído o seguinte Moscow:


Must(deve ter)|Should(deveria ter)  |Could(poderia ter)  |Would(seria legal ter)|
---------------- | ---------------| ------------------| ---------------------- |
Playlist de músicas|Lista de músicas tocadas recentemente    |Rádio de músicas   |Recomendações de músicas|
Músicas regionais|Novidade da semana|Daily music|Playlists Fresh finds: playlist de artistas independentes e emergentes|
Informações sobre músicas|Top virais do país|Top 50 mais tocadas no mundo|Autoplay|
Playlists nacionais|Top virais global|Top 50 nacionais mais tocadas    |Podcasts de músicas|
Salvar músicas|||
Álbuns|||



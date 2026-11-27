# Docker do zero: um projeto prático de aprendizagem

## Introdução ao projeto

Monte um pequeno laboratório Docker, reproduzível, que execute um site estático personalizado junto com um banco de dados e uma interface de administração para esse banco. Você vai começar explorando contêineres individualmente e, em seguida, combinar imagens, armazenamento, redes e configurações em um projeto que possa iniciar e interromper de forma confiável.

Não é necessário ter experiência prévia com Docker ou programação. Você vai precisar de um terminal e de um Docker Engine funcionando, como o engine habilitado no Docker Desktop ou o Docker Engine no Linux. Os desafios descrevem resultados, sem instruções passo a passo; use a ajuda integrada do Docker e inspecione o que muda a cada operação.

## Objetivos de aprendizagem

Ao concluir o projeto, você deverá conseguir:

- Explicar a diferença entre uma imagem, um contêiner e um Dockerfile.
- Iniciar, inspecionar, parar, remover e substituir contêineres.
- Publicar uma porta do contêiner e diferenciá-la de uma porta interna do contêiner.
- Criar uma imagem personalizada e explicar a finalidade das principais instruções do Dockerfile.
- Escolher entre uma montagem bind e um volume nomeado para cada tipo de dado.
- Conectar contêineres em uma rede definida pelo usuário e acessá-los usando nomes de serviço.
- Configurar e executar um projeto com vários contêineres usando o Docker Compose.
- Diagnosticar problemas comuns de inicialização, conectividade e persistência usando o status, os logs e a inspeção dos contêineres.

## Requisitos gerais

- Mantenha todos os arquivos do projeto em um diretório e faça com que o laboratório final possa ser reproduzido a partir desses arquivos.
- Prefira imagens oficiais ou bem mantidas. Fixe as versões das imagens em vez de depender de uma versão `latest` não especificada.
- Não inclua credenciais na imagem do site nem faça commit de senhas reais. Use credenciais descartáveis, apenas para o laboratório local.
- Exponha do host somente as portas necessárias. Os outros serviços do laboratório devem conseguir acessar o banco de dados sem expô-lo desnecessariamente ao host.
- Em cada etapa, anote o que observou e responda à breve pergunta de reflexão antes de avançar.
- Antes de qualquer operação que possa remover dados, identifique onde esses dados estão armazenados.

## Etapas

### EX00 — Conheça o ambiente Docker

#### OBJETIVO

Diferenciar o cliente Docker, o Docker Engine, uma imagem e um contêiner em execução.

#### DESAFIO

Use uma imagem pública pequena para executar um contêiner de curta duração e outro de longa duração. Inspecione ambos enquanto existirem e, em seguida, pare e remova o contêiner de longa duração.

#### RESTRIÇÕES

- Ainda não crie uma imagem.
- Observe o contêiner antes e depois que ele encerrar.

#### ENTREGA

Uma breve anotação do laboratório com os nomes ou IDs das imagens e dos contêineres, seus estados durante o ciclo de vida e uma frase explicando a diferença entre uma imagem e um contêiner.

#### VALIDAÇÃO

- Você consegue mostrar que o contêiner de curta duração encerra enquanto a imagem continua disponível.
- Você consegue identificar um contêiner em execução e confirmar que ele foi parado e removido.
- Sua explicação deixa claro que um contêiner é uma instância isolada criada com base em uma imagem, e não a própria imagem.

#### DICAS

Uma imagem não é uma máquina virtual minúscula, por mais que os nomes deem essa impressão.

### EX01 — Execute um contêiner web

#### OBJETIVO

Entender o ciclo de vida de um contêiner e a relação entre uma porta do contêiner e uma porta do host.

#### DESAFIO

Execute um servidor web a partir de uma imagem existente para que a página padrão fique acessível na sua máquina. Pare-o, inicie-o novamente e substitua-o por um contêiner novo.

#### RESTRIÇÕES

- Escolha uma porta do host que não esteja em uso.
- Não altere a imagem nem seus arquivos.

#### ENTREGA

Um breve registro da URL usada, das portas do host e do contêiner envolvidas e do que aconteceu com o contêiner quando você o parou e substituiu.

#### VALIDAÇÃO

- A página padrão do servidor fica acessível pelo host enquanto o contêiner está em execução.
- Você consegue explicar por que a porta escolhida no host pode ser diferente daquela em que o servidor está escutando dentro do contêiner.
- Você consegue diferenciar parar um contêiner de removê-lo.

#### DICAS

Se a página não estiver acessível, confira se o contêiner está em execução antes de sair alterando portas aleatoriamente.

### EX02 — Dê um lugar aos dados

#### OBJETIVO

Escolher e verificar uma forma de armazenamento com o tempo de vida desejado.

#### DESAFIO

Sirva um pequeno arquivo HTML de um diretório do host usando uma montagem bind. Separadamente, use um volume nomeado para um contêiner descartável de banco de dados. Altere o HTML no host e recrie o contêiner do banco; depois, observe quais dados continuam disponíveis.

#### RESTRIÇÕES

- Mantenha o arquivo do site no host; ainda não o inclua em uma imagem.
- Não presuma que excluir um contêiner apaga ou preserva os dados: verifique o resultado.
- Use somente dados de teste descartáveis no banco.

#### ENTREGA

Uma anotação sobre o armazenamento que identifique o caminho no host, o destino da montagem e o volume nomeado, além dos resultados observados após editar o HTML e substituir o contêiner do banco.

#### VALIDAÇÃO

- Uma alteração no arquivo HTML do host aparece no servidor web em execução.
- Os dados de teste do banco continuam disponíveis depois que o contêiner é substituído e o mesmo volume nomeado é reutilizado.
- Você consegue explicar quando uma montagem bind é útil e quando um volume nomeado é mais adequado.

#### DICAS

O sistema de arquivos do contêiner não é o lugar certo para algo que você espera manter depois de substituí-lo.

### EX03 — Crie sua própria imagem

#### OBJETIVO

Usar um Dockerfile para descrever uma imagem personalizada e reproduzível.

#### DESAFIO

Crie um site estático mínimo e um Dockerfile baseado em uma imagem de servidor web. Construa uma imagem que sirva seu site, execute-a e verifique se o resultado não depende de montar o diretório de origem durante a execução.

#### RESTRIÇÕES

- Mantenha o Dockerfile e os arquivos do site no diretório do projeto.
- Use uma versão específica da imagem base.
- Não copie segredos para a imagem.

#### ENTREGA

O arquivo do site, o Dockerfile e uma anotação do laboratório explicando a função da imagem base, da instrução que copia arquivos e do comportamento padrão de inicialização.

#### VALIDAÇÃO

- Um novo contêiner criado a partir da imagem que você construiu serve sua página sem uma montagem bind.
- Depois de alterar a página e reconstruir a imagem, um contêiner novo exibe a versão atualizada do site.
- Você consegue explicar a diferença entre alterar um contêiner em execução e construir uma imagem nova.

#### DICAS

Uma compilação concluída com sucesso não prova que a imagem contém os arquivos que você pretendia incluir.

### EX04 — Conecte serviços pelo nome

#### OBJETIVO

Entender redes de contêineres definidas pelo usuário e a comunicação entre serviços.

#### DESAFIO

Execute um banco de dados descartável e uma interface de administração como contêineres separados em uma rede definida pelo usuário. Conecte a interface ao banco usando o nome de rede do contêiner do banco.

#### RESTRIÇÕES

- O banco de dados e a interface de administração devem estar em contêineres separados.
- Não publique a porta do banco de dados no host.
- Use credenciais descartáveis, somente para o ambiente local.

#### ENTREGA

Um diagrama simples da rede mostrando o host, a interface de administração, o banco de dados, as portas publicadas (se houver) e o nome usado para a conexão com o banco.

#### VALIDAÇÃO

- A interface de administração consegue acessar o banco pelo nome do contêiner ou do serviço.
- O banco não pode ser acessado diretamente por uma porta publicada no host.
- Você consegue explicar a diferença entre o nome de rede de um contêiner e uma porta do host.

#### DICAS

Dentro de um contêiner, `localhost` se refere àquele contêiner. Não é um sinônimo mágico para todas as outras máquinas.

### EX05 — Monte o laboratório de aprendizagem Docker

#### OBJETIVO

Combinar imagens personalizadas, armazenamento persistente, rede entre serviços e configurações em um projeto Compose reproduzível.

#### DESAFIO

Crie um projeto Compose com três serviços: seu site estático personalizado, um banco de dados e uma interface de administração para o banco. Coloque o banco e a interface em uma rede privada do projeto, persista o banco usando um volume nomeado e publique no host somente as portas necessárias do site e da interface. Configure as credenciais descartáveis do banco fora da imagem.

#### RESTRIÇÕES

- Use no site a imagem personalizada da etapa EX03.
- Mantenha os dados do banco em um volume nomeado, não na camada gravável do contêiner.
- Não publique a porta do banco no host.
- Use os nomes dos serviços do Compose para as conexões internas.
- Deixe as configurações necessárias e o procedimento de inicialização claros para alguém que não acompanhou a montagem do projeto.

#### ENTREGA

Um diretório de projeto com o site, o Dockerfile, a configuração do Compose e um README com instruções para iniciar, verificar e limpar o ambiente. Inclua um diagrama curto da arquitetura e uma anotação sobre como resolver um problema que você encontrou.

#### VALIDAÇÃO

- Um clone novo do projeto consegue construir e iniciar todos os serviços usando o fluxo de trabalho do Compose documentado.
- O site e a interface de administração podem ser acessados pelo host nas portas documentadas.
- A interface de administração se conecta ao banco pelo nome do serviço, e a porta do banco não está publicada no host.
- Um registro descartável do banco continua disponível depois que os serviços são parados e recriados com o mesmo volume nomeado.
- Remover o volume nomeado apaga os dados de teste; as instruções de limpeza alertam sobre isso antes de pedir que a pessoa faça a remoção.
- O README explica quais dados ficam na imagem, na montagem bind do host (se usada) e no volume nomeado, e por quê.
- Você consegue diagnosticar um serviço parado de propósito usando o status e os logs, e restaurar o projeto sem reconstruir serviços que não foram afetados.

#### DICAS

O Compose coordena serviços; ele não torna os dados imortais nem faz com que as configurações estejam automaticamente corretas.

## Resultado final do projeto

O laboratório concluído é um pequeno repositório que outra pessoa iniciante consegue construir e executar localmente. Ele demonstra como imagens e contêineres Docker funcionam, como construir uma imagem personalizada, como contêineres se comunicam e como gerenciar dados persistentes e configurações sem expor o banco desnecessariamente.

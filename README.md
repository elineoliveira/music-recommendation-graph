Recomendação de Músicas com Grafos

Este projeto foi desenvolvido como parte do desafio prático do curso de Grafos da DIO. 
O objetivo é demonstrar, de forma simples, como a modelagem em grafos pode ser utilizada para representar relações entre usuários, músicas, artistas e gêneros, permitindo a criação de recomendações baseadas nas preferências de cada pessoa.

Contexto
Sistemas de recomendação são muito utilizados em plataformas digitais, principalmente em serviços de streaming de música e vídeo. Utilizando grafos, é possível representar conexões entre diferentes entidades e explorar essas relações para sugerir novos conteúdos ao usuário.
Neste projeto, foi criado um modelo conceitual simples de recomendação de músicas baseado nas preferências de um usuário.

Modelo do Grafo
O modelo utiliza quatro tipos principais de nós:
Usuário
Música
Artista
Gênero

Os relacionamentos entre esses nós são:
Usuário → GOSTA_DE → Música
Música → CANTADA_POR → Artista
Música → PERTENCE_A → Gênero
Com essa estrutura, é possível identificar padrões de preferência e sugerir novas músicas com base em gênero ou artista relacionado.

Exemplo de Dados
Usuário:
Eli
Músicas:
Tempo Perdido
Metamorfose Ambulante
Evidências
Anna Júlia
Artistas:
Legião Urbana
Raul Seixas
Chitãozinho & Xororó
Los Hermanos
Gêneros:
Rock Nacional
Sertanejo
Exemplo de relação:
Eli gosta de "Tempo Perdido" e "Metamorfose Ambulante", que pertencem ao gênero Rock Nacional.
A partir disso, o sistema pode recomendar outras músicas do mesmo gênero.

Exemplo de Consulta em Cypher
Uma consulta simples de recomendação poderia buscar músicas do mesmo gênero das que o usuário já gosta, mas que ainda não fazem parte da sua lista.
Exemplo de lógica da consulta:
Buscar músicas do mesmo gênero das músicas que o usuário gosta, excluindo aquelas que ele já conhece.

Conclusão
A modelagem com grafos permite representar relações complexas de maneira intuitiva e eficiente. Mesmo em um exemplo simples como este, é possível perceber como as conexões entre usuários, músicas, artistas e gêneros podem ser utilizadas para gerar recomendações relevantes.
Sistemas reais de recomendação utilizam estruturas semelhantes, porém com volumes muito maiores de dados e algoritmos mais sofisticados.

Observação
Este projeto foi desenvolvido utilizando apenas um celular, pois atualmente não possuo computador para realizar os testes completos da modelagem no Neo4j.
Mesmo com essa limitação, a proposta do projeto foi compreender os conceitos fundamentais de grafos e como eles podem ser aplicados em sistemas de recomendação.
Durante o estudo, utilizei ferramentas de inteligência artificial como apoio para compreender os conceitos apresentados no curso e estruturar melhor a documentação do projeto.
O objetivo principal deste trabalho é demonstrar o entendimento conceitual da modelagem em grafos e sua aplicação em cenários de recomendação.

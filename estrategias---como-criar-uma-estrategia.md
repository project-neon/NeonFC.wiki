Estrategias sao modulos dentro do NeonFC cruciais para a tomada de decisao do sistema. Atraves delas nos implementamos os algoritmos e usamos de heuristicas para gerar comportamentos de ataque ou defesa.

Uma estrategia e qualquer classe dentro do NeonFC que herda ```strategy.BaseStrategy.Strategy```. Essa classe haje como um template com os metodos principais de uma estrategia, e sao eles:

* ```__init__``` (construtor): Recebe a match, nome da estrategia (como string). Optativamente podemos passar qual algoritmo de controle esse sistema devera rodar atraves do parametro nominal ```controller``` e seus parametros por ```controller_kwargs``` (por padrao ira rodar o ```SimpleLQR```).

* ```start```: Esse metodo e chamado pelo ```robot.start```. Nele o algoritmo de controle do robo e instanciado e qualquer algoritmo que dependa o objeto ```robot``` devera ser instanciado aqui. Como o start pode ser chamado inumeras vezes durante a partida (principalmente quando o coach tem troca de estrategia dinamica) e importante sempre recriar todos os algoritmos dependentes de ```robot``` nesse metodo.

* ```reset```: metodo adicional para limpar algoritmos caso haja troca de robos na estrategia. nao precisa ser implementado se nao for necessario.

* ```decide```: Esse metodo devera contar a parte responsavel pela tomada de decisao propriamente dita, esse metodo devera sempre retornar uma lista [Vx, Vy]. sendo Vx, Vy as velocidades em coordenadas cartesianas desejadas.

Um exemplo base que pode ser usado de para criar novas estrategias e o [pfScratch](https://github.com/project-neon/NeonFC/blob/master/strategy/tests/pfScratch.py).


```strategy``` geralmente devera implementar um ou mais algoritmos, o uso deles e especifico de cada um.

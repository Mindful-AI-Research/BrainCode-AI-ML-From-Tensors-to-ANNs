# Como as redes neurais aprendem: das células cerebrais aos neurônios artificiais

<br><br>

>[!IMPORTANT]
>
> **A ideia central:** os sinais são recebidos, ponderados, combinados e transformados em uma saída. Durante o treinamento, uma rede neural atualiza seus pesos para que suas previsões se tornem mais precisas.

<br>


A inteligência artificial se inspira na maneira como os neurônios biológicos processam informações. Embora um modelo computacional não seja uma célula cerebral viva, ambos os sistemas podem ser descritos por uma ideia comum e útil: receber sinais, combinar informações e produzir uma saída.

<br><br>

## 1. [Como funciona um neurônio biológico]()

Um neurônio biológico recebe informações por meio de estruturas chamadas **dendritos**. Essas ramificações coletam sinais de outros neurônios e os conduzem até o corpo celular, onde a atividade recebida é integrada.


Quando a entrada combinada é forte o suficiente para atingir um limiar, o neurônio gera um breve evento elétrico conhecido como **potencial de ação**, ou *spike*.

Em uma descrição simplificada, a voltagem do neurônio ultrapassa um limiar de aproximadamente **−55 mV** e depois retorna ao nível de repouso, em torno de **−70 mV**. O impulso elétrico percorre o **axônio**, que leva o sinal para longe do corpo celular. Uma **bainha de mielina** que envolve partes do axônio ajuda o impulso a se propagar mais rapidamente. Nos terminais do axônio, o sinal é transmitido a outras células.

<br><br>

## 2. [Como um neurônio artificial processa informações]()

Um neurônio artificial segue um padrão computacional comparável.

Ele recebe um conjunto de valores de entrada. Cada entrada é multiplicada por um **peso**, que representa a intensidade com que ela contribui para o cálculo. Pesos positivos aumentam o valor combinado; pesos negativos o reduzem.

O neurônio soma essas entradas ponderadas e inclui um **viés** (*bias*), que desloca o valor em que a ativação ocorre. O resultado passa então por uma **função de ativação**, que determina a saída do neurônio.


De forma matemática simplificada:

<br>

*Esta frase marca uma fórmula centralizada:*

$$
z = \sum_{i=1}^{n} w_i x_i + b
$$

$$
y = f(z)
$$

<br>

> *Esta frase contém fórmulas inline:* aqui, $x_i$ representa uma entrada, $w_i$ seu peso, $b$ o viés e $f$ a função de ativação.


<br>

## 3. [Neurônios biológicos e artificiais comparados]()

<br>

| Sistema biológico | Rede neural artificial |
|---|---|
| Os dendritos coletam os sinais recebidos | Os valores de entrada são recebidos |
| As conexões sinápticas variam em intensidade | Os pesos determinam a influência de cada entrada |
| O corpo celular integra a atividade recebida | As entradas ponderadas são somadas e combinadas com um viés |
| Um limiar ajuda a disparar um potencial de ação | Uma função de ativação transforma o valor somado |
| O axônio conduz o impulso adiante | A saída é passada a outro neurônio ou camada |


<br><br>


## 4. [Aprendizado por conexões e escala]()

O cérebro humano contém cerca de **100 bilhões de neurônios**, que interagem por meio de uma imensa rede de conexões.

As redes neurais artificiais usam muitas unidades computacionais para executar operações matemáticas repetidamente. Sistemas modernos conseguem executar grandes quantidades dessas operações em unidades de processamento gráfico (**GPUs**).

O aprendizado ocorre quando os pesos da rede são ajustados durante o treinamento. O modelo compara suas saídas com os resultados desejados e atualiza seus parâmetros para melhorar o desempenho. Esse processo costuma ser comparado ao modo como as conexões biológicas podem se fortalecer ou enfraquecer, embora os mecanismos em cérebros e em sistemas de aprendizado de máquina não sejam os mesmos.

Quanto mais úteis os ajustes, melhor a rede se torna em mapear entradas para as saídas que ela está sendo treinada para produzir.

> **Uma ideia notável:** uma das tecnologias mais poderosas de hoje se inspira em um dos sistemas de processamento de informação mais antigos da natureza: o cérebro humano.


<br><br>


## 5. [Ilustração: um sinal percorrendo um neurônio artificial]()

A ilustração abaixo é uma representação simplificada de um neurônio artificial. Os sinais de entrada são ponderados, combinados com um viés, passados por uma função de ativação e transformados em uma saída.

<br><br>

![Neurônio artificial: sinais de entrada, processamento ponderado e saída](artificial-neuron.svg)



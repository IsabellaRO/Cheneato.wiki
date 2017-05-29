# Cheneato, o robô desenhista!

**Olá visitante da nossa wiki!**

## Introdução

Somos Isabella Oliveira, Lucas Chen e Vitória Camilo, alunos de Engenharia da Computação  
do [Insper](http://insper.edu.br) e desenvolvemos para o projeto final da disciplina de Robótica Computacional,   
a programação em Python de um [Neato](https://www.neatorobotics.com/) que recebe e desenha imagens enviadas à ele, seguindo o caminho dos traços da imagem com uma canetinha acoplada na sua parte inferior.

Nosso robô foi carinhosamente apelidado de Cheneato, juntando o sobrenome de Lucas Chen ao nome da empresa de robótica que desenvolve o modelo que foi utilizado.



![Robô](https://github.com/IsabellaRO/Cheneato/blob/master/imagens/20170515_140205.jpg)


![Desenhos feitos pelo robô](https://github.com/IsabellaRO/Cheneato/blob/master/imagens/20170526_152445.jpg)

## Objetivos

O objetivo principal deste projeto foi aplicar os conhecimentos como a programação de robôs utilizando a biblioteca [Rospy](http://wiki.ros.org/rospy) do [Python](https://www.python.org/), utilização da biblioteca [OpenCV](http://opencv.org/) para edição e tratamento de imagens, programação lógica ([Prolog](https://en.wikipedia.org/wiki/Prolog#Programming_in_Prolog)) utilizada principalmente em inteligências artificiais, conhecimentos em machine learning, adquiridos ao longo do curso, realizando um projeto com um tema mais aberto em relação aos outros do semestre.
Escolhemos então utilizar o robô Neato, já utilizado anteriormente, programando em Python utilizando as a bibliotecas Rospy e OpenCV.

## Resultados

Utilizando os softwares Gazebo e Rviz para simular o robô com o Ubuntu e acertando os dados de coordenadas e orientação do contorno da imagem obtido através de funções da OpenCV e transmitidos ao robô com com os tópicos do ROS, conseguimos boas aproximações dos desenhos. 
Quando tratando do robô físico obter um resultado favorável ficou mais difícil, visto que a posição da caneta (acoplada na parte traseira do Neato) só permitia que ele fizesse curvas formando linhas arredondadas, impossibilitando, por exemplo, que ele traçasse um quadrado. A dificuldade em adequar o tamanho do mapa e a escala dos pontos também foi um obstáculo.

### Imagem de pássaro retirada da internet

![Desenho](https://github.com/IsabellaRO/Cheneato/blob/master/imagens/passaro.jpg)

### Contorno obtido com o código

![Contorno](https://github.com/IsabellaRO/Cheneato/blob/master/imagens/contorno.png)

### Simulador e mapa no software Rviz

![Mapa](https://github.com/IsabellaRO/Cheneato/blob/master/imagens/mapa.png)

## Conclusão

Operar com imagens tiradas da internet foi um grande desafio e trabalhar com o robô real também, mas ficamos contentes em ver os resultados finais da última implementação da função que tratava dos contornos das imagens e o resultado obtido com o simulador.
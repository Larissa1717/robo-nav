ROBÔ AUTÔNOMO DESVIADOR DE OBSTÁCULOS (2WD)
Autora: Larissa Garcia

Protótipo de robô móvel autônomo baseado em Arduino Uno, projetado para detectar obstáculos frontais via sensor ultrassônico e realizar manobras de desvio de forma independente.

SIMULADOR DO PROJETO
Tinkercad: https://www.tinkercad.com/things/invBzOSE0IA/editel?sharecode=Kj92mwuKZbjVXS_dOkEqTM0XBMpRXM-g7xOwKI_o54s

COMO FUNCIONA

Monitoramento: O sensor ultrassônico (HC-SR04) mede continuamente a distância à frente.

Caminho Livre (>= 30 cm): O robô segue em frente com o LED indicador apagado.

Obstáculo Detectado (< 30 cm): O robô acende o LED de alerta, para por 1 segundo, gira para a direita durante 300 ms e retoma a navegação.

MATERIAIS PRINCIPAIS

1x Chassi Robótico 2WD (2 motores DC + roda boba)

1x Arduino Uno R3

1x Driver Ponte H (L293D / L293N)

1x Sensor Ultrassônico HC-SR04

1x Mini Protoboard, interruptor deslizante e suporte para 6 pilhas AA (9V)

DOCUMENTAÇÃO
Consulte a Wiki do repositório para detalhes da montagem mecânica e elétrica, ou acompanhe o progresso na aba Issues.

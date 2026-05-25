# aurora-siger-colony-intelligent-system
# Sistema Colónia Aurora Siger

Sistema inteligente de gerenciamento da colônia espacial Aurora Siger.

---

## O que é

O Sistema Colónia Aurora Siger é um programa que ajuda a gerenciar todos os detalhes da colônia, desde a energia gerada até o clima do planeta. Ele foi criado para tomar decisões automáticas e garantir que a colônia funcione de forma segura.

---

## Como os dados foram organizados

O sistema usa três formas principais para organizar as informações.

A primeira são os dicionários, que funcionam como listas com chave e valor. É como ter uma agenda onde cada informação tem seu próprio nome, como a bateria que guarda 2500 kWh ou o vento que está a 12 m/s.

A segunda são as listas de histórico, que guardam todos os dados passados para análise posterior. Assim é possível ver se a energia está aumentado ou diminuindo com o tempo.

A terceira é a estrutura hierárquica, que organiza os sistemas em níveis. Por exemplo, dentro do sistema energético temos o solar e o eólico, e dentro do solar temos os painéis principais e de reserva. Isso facilita encontrar qualquer informação rapidamente.

---

## Quais regras de decisão foram utilizadas

O sistema segue regras simples para tomar decisões automaticamente.

A regra principal verifica a energia da bateria. Se a bateria está abaixo de 50 kWh, o sistema emite um alerta pedindo para reduzir o consumo. Se a bateria cai abaixo de 30 kWh, ativa o protocolo de emergência.

Outra regra verifica se o consumo está maior que a geração. Se isso acontece, o sistema alerta o operador imediatamente.

O sistema também define prioridades. Em caso de emergência, apenas os sistemas mais importantes ficam ligado, como o suporte à vida e a comunicação. Sistemas não essenciais são desligados automaticamente para economizar energia.

---

## Qual modelo de previsão foi aplicado

O sistema usa regressão linear simples para prever a energia futura.

Para energia eólica, a fórmula é energia igual a 2,5 vezes a velocidade do vento. Se o vento está a 11 metros por segundo, a previsão é de 27,5 kWh.

Para energia solar, a fórmula é energia igual a 0,2 vezes a radiação solar. Se a radiação é de 200 W/m², a previsão é de 40 kWh.

Para consumo, o sistema leva em conta a temperatura. Se a temperatura está acima de zero, o consumo base é de 40 kWh. Se está abaixo de zero, adiciona 1,5 kWh para cada grau negativo. Por exemplo, a -10°C, o consumo previsto é de 55 kWh.

Essas previsões ajudam o operador a se preparar para os próximos dias.

---

## Como o sistema ajuda a melhorar o uso de energia

O sistema ajuda de várias formas.

Ele monitora tudo em tempo real, então qualquer problema é detectado antes de se tornar grave. Se a energia está baixa, o sistema avisa antes que a bateria descargue completamente.

Ele também Toma decisões automaticamente. Não precisa de alguém olhando o tempo todo. Se a energia fica crítica, o sistema já reduz o consumo sozinho.

As previsões permitem planejamento. Se o sistema prevê que vem pouco vento, o operador pode aumentar a geração solar ou economizar energia com antecedência.

A análise de balanceamento mostra se está tendo desperdício ou risco. Quando a geração é maior que o consumo, o sistema sugere guardar a energia extras. Quando o consumo é maior, alerta para redução.

---

## Como usar

É muito simples. basta criar uma instância do sistema e executar com os dados do momento.

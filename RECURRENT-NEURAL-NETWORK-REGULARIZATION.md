<script src='https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML'></script>

##ABSTRACT

우리는 RNN 과 LSTM 을 간단히 구성하는 방법을 제안한다. 현재 신경망에서 가장 성공적이라고 하는 Dropout 은 RNN 이나 LSTM 과는 잘 맞지 않는다. 이 논문에서는 LSTM에 dropout 을 올바르게 적용함으로써 여러가지 작업에서 오버피팅을 잘 억제하는 것을 보인다. 이러한 작업에는 언어모델, 음성인식, 이미지 캡션생성, 기계번역등이 있다.

##1 INTRODUCTION

RNN 은 언어모델 - Mikolov(2012)이나 음석인식, 기계번역과 같은 일들에 놀라운 성과를 이루어냈다. 좋은 인공신경망 작업들에는  좋은 모듈이 필요한 것은 잘 알려진 사실이다. 불행히도 dropout-Srivastava (2013) 가장 강력한 신경망학습 방법은 RNN 과 잘 맞지 않는다. 결과적으로 RNN 을 사용한 프로그램에서는 큰 RNN 구조는 오버피트가 될수 있어서 일부러 작은모델을 사용한다. 현존하는 모듈구성방법은 상대적으로 작은 발전만을 이루었다. 여기서는, 우리는 dropout 이 올바르게 사용되었을때 LSTM 의 오버피팅을 매우 크게 줄일수 있음으로 보이고, 세가지 문제에 대해서 해결을 해보인다.

##2. RELATED WORK

Dropout 은 최근에 소개된 방법으로 매우 성공적인 신경망 학습 방법이다. dropout 은 여러가지 방법을 통해 발전되었다. Bayer의 “marginalized dropout” 과 Wan&Manning 의 “오차없는 결정적근사치 dropout” 이 있다. Bayer 는 기존의 dropout 방법이 RNN 과 잘 맞지 않는데, 여기에는 반복적으로 노이즈가 증폭되어서 학습을 망치기 때문이라고 생각했다. 이작업에서 RNN을 연결하는 과정에서 dropout 을 적용함으로써 이 문제를 해결할 수 있음을 보인다. 결과적으로 RNN 에 dropout 을 활용할 수 있게 되었다.

Pham 역시 이것과 유사한 RNN 을 개발하고 손글씩 인식에 사용하였다. 우리는 이 방법을 재조사하고 여러가지문제에 활용할수 있음을 보인다. 그밖에 이것을 LSTM 에 적용에  Pachitariu & Sahani (2013) 의 연구등이 있다.

장기 기억문제를 해결하기 위한 상당히 많은 RNN 변형모형이 있다. 여기서는 LSTM (가장 대중적인 RNN 변형) 에 dropout 을 올바르게 적용하는 방법을 보이도록 한다. 이 방법은 다른 RNN 모형에도 적용가능하다.

이 논문에서, 다른과 같은 작업을 염두에 둔다 : 언어 모델, 음성 인식, 기계 번역.  언어모델은 Mikolov 에 의해서 RNN 으로 이루어낸 첫번째 성과이다. RNn 은 또한 음석인식과 기계번역에도 활용되는데 이는 언어모델, re-ranking 혹은 phrase modeling 을 활용한 것들이다. 

##3 REGULARIZING RNNS WITH LSTM CELLS

이섹션에서는 LSTM 에 대해서 심도있게 설명하겠다. 이어서 어떻게 구성하는지와 왜 이런 형태가 되었는지에 대해서 이야기하려고 한다.

타임스탬프와 레이어들을 어떻게 표시하는지 살펴보자. n-차원의 상태값을 가지고 있다. 이것을 타임스탬프 t 에 


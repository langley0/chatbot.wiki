# Visual Information Theory
[origin post](http://colah.github.io/posts/2015-09-Visual-Information/)

정보이론은 많은 것을 기술할 수 있게 해주는 언어이다. 특정 사실을 얼마나 확신할 수 있나? A 에 대해서 답할 수 있다면 B 에 대해서도 답할 수 있는가? 어떤 정보가 다른것과 얼마나 비슷한가? 내가 어렸을때는 이런 것들에 대해서 어렴풋하게 생각하곤 했는데, 정보 이론은 이러한 생각들을 구체적인 아이디어로 만들어 주었다. 이런 생각들은 매우 많은 곳에 활용되고 있다. 데이터 압축, 양자역학, 머신러닝 등등.

안타깝게도 사람들은 정보이론을 두려워한다. 나는 그럴 필요가 없다고 생각하는데, 사실 많은 생각들은 그림만으로 설명이 가능하다.

## Visualizing Probability Distributions
정보이론을 본격적으로 하기 전에, 간단한 확률 분포를 어떻게 표현할 수 있을지 살펴보자.

나는 캘리포니아에 살고 있다. 여기는 가끔씩 비가오고, 대부분은 날씨가 맑다. 날씨가 맑은 확률을 75% 라고 하자. 이것을 그림으로 표현하는 것은 쉽다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-1D-rain.png)

나는 대부분 티셔츠를 입고, 가끔씩 코트를 입는다. 이제 내가 코트를 입을 38% 확률로 입는다고 하자. 이것도 역시 그림으로 표현하기 쉽다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-1D-coat.png)

이 둘을 동시에 표현하면? 이 둘이 서로 연관성이 없다면 표현하기 쉽다 - 이경우 독립사건이라고 부른다. 예를 들어 오늘 내가 티셔츠를 입든  레인 코트를 입든, 다음주 날씨와는 관계가 없다. 이것을 각각의 축으로 표현하면 다음과 같이 표현할 수 있다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-2D-independent-rain.png)

세로, 가로 직선이 서로 관통하는 것을 볼 수 있다. 독립사건은 이렇게 표현된다. 내가 코트를 입을 확률은 다음주에 비가 올 확률에 영향을 미치지 않는다. 다르게 말하면, 내가 코트를 입었을때 다음주에 비가 올 확률은  코트를 입을 확률과 비가 올 확률의 곱이다. 이들은 서로 독립적이다.

변수요인들이 서로 연관이 되어 있다면, 특정 부분에서 확률이 증가하고 다른 곳에서 확률이 줄어 들게 된다. 내가 레인코트를 입었을때 현재 비가 오고 있는 경우는 서로 연관성이 있고, 따라서 확률이 좀더 증가한다. 내가 비오는 날 레인코트를 입을 확률은 내가 레인코트를 입은 날이 아닌 다른 날 비가 오는 경우보다 높다고 할 수 있다.

그래프로 그렸을때, 특정 사각형은 추가확률을 받게 된고, 다른 사각형은 확률이 더 낮아지게 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-2D-dependant-rain-squish.png)

이 그림이 명쾌해 보일지는 몰라도, 깊이있는 이해에는 별로 도움이 되지 않는다.

이번에는 날씨와 같은 하나의 변수요인에 집중해보자. 날씨가 맑을 확률과 비가 올 확률에 대해서는 이미 알고 있다. 이 두경우에 대해서 conditional probabilities 조건부 확률 을 알 수 있다. 날씨가 맑고  내가 티셔츠를 입을 확률은 얼마가 되나. 비가 오고 내가 코트를 입을 확률은 얼마가 되나?

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-2D-factored-rain-arrow.png)

비가 올 확률은 25% 이다. 비가 올때 75% 확률로 코트를 입는다. 그렇다면 비가올때 코트를 확률은 25% 곱하기 75% 가 되고 이것은 대략 19%가 된다. 비가 오고 내가 코트를 입을 확률은 비올 확률에 비가 오느날 내가 코트를 입을 확률을 곱한 것과 같다. 이것을 수식으로 쓰면 다음과 같다.

![](http://www.sciweavers.org/download/Tex2Img_1470215771.jpg)

이것은 확률 이론의 가장 기본적인 형태중 하나이다.

![](http://www.sciweavers.org/download/Tex2Img_1470215677.jpg)

우리는 영역을 두가지 경우로 분할해보았다. 우리는 우선 하나는 날씨와 같은 하나의 변수요인에 대한 확률을 살펴보고 그 값을 취했다. 그리고 옷에 대한 또다른 확률을 취해서 첫번째 변수에 대한 조건부 변수로 사용하였다.

어떤 변수를 먼저 취할 것인가는 상관없다. 옷에 대해서 먼저 살펴보고 날씨에 대해서 고려해도 된다. 이것은 비직관적으로 보일수 있는데, 왜냐하면 우리가 일반적으로 날씨가 옷에 대해 영향을 미치지 반대는 말이 안된다고 생각하기 때문이다. 하지만 반대로 해도 논리적으로 성립된다!!

예를 하나 들어보자. 임의로 날짜를 하나 골랐을때, 그날 내가 코트를 입을 확률이 38% 였다. 코트를 입었다는 것은 비가 온다는 의미인가? 아마도, 나는 날씨가 맑은 날보다 비오는 날 코트를 좀더 입었을 것이다. 하지만 비는 캘리포니아에서 거의 오지 않기 때문에, 실제로 비가 왔을 확률은 50% 정도였다고 하자. 비가 오고 그날 내가 코트를 입었을 확률은 내가 코트를 입었을 확률 (38%) 에 코트를 입었을때 비가 왔을 확률 (50%) 를 곱한 결과로 대략 19% 정도가 된다.

![](http://www.sciweavers.org/download/Tex2Img_1470215771.jpg)

이러한 방법으로 똑같은 확률분포를 다른 방법으로 표시할 수 있다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-2D-factored1-clothing-B.png)

레이블이 앞의 다이어그램하고 미묘하게 달라졌다. T셔츠 와 코트는 주변확률 maginal probabilities 이 되었고, 이것은 내가 날씨와 관계없이 옷을 입을 확률을 의미하고 있다. 다르게 표현하면 두개의 날씨 레이블이 생겼고, 각각 T셔츠와 코트를 입을 확률에 대한 조건부 확률을 의미한다.

## Aside: 심슨의 패러독스

확률분포를 그리는 이러한 방법이 실제로 유용한지 궁금해 할 수 있다. 나는 유용하다고 생각한다! 정보이론을 그래픽으로 표현하기 전에 잠깐 시간을 가져보자. 그래서 잠시 화제를 돌려서 심슨의 패러독스에 대해서 알아보자. 심슨의 패러독스 매우 비직관적인 통계결과를 말한다. 이러한 것들은 직관적인 레벨에서는 정말 이해하기 매우 어렵다. 마이클닐슨은 [Reinventing Explanation](http://michaelnielsen.org/reinventing_explanation/) 이라는 좋을 글을 썼는데, 그는 이러한 현상을 여러가지 방법으로 설명하려 하였다. 나 역시 나만의 방법을 사용할 것인데, 직전에 익힌 기술을 한번 써보려고 한다.

신장 결석를 치료하는 두가지 방법이 있다. 환자들중 절반은 A 치료법을 적용하였고, 나머지는 B 를 적용하였다. B 치료법을 받은 환자는 A 치료법을 받은 환자보다 생존률이 더 좋은 것으로 나타났다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/simpson-margin.png)

그러나, 작은 결석을 가진 사람은 A 치료법이 좀더 효과적인 것으로 보였다. 놀라운 것은 큰 결석을 가진 사람도 A 치료법을 받았을 때 좀 더 생존률이 좋은 것으로 나타났다!! 어떻게 이럴 수 있을까?

이 문제의 핵심은 치료과정이 약간 편향되어 있었다는 점이다. A 치료를 받은 환자들은 큰 크기의 결석이 있었고, 반면에 B 치료를 받은 환자들은 작은 크기의 결석을 가지고 있었다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/simpson-participants.png)

결과적으로 작은 결석을 가진 환자들이 더 높은 생존률을 가지고 있었던 것이다. 
이것을 좀더 잘 이해하기 위해서, 우리는 이전에 두개의 다이어그램을 섞어 보겠다. 결과는 3차원 다이어그램으로, 결석의 크기에 따라 구분을 시켜보았다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/simpson-separated-note.png)

이제 크기에 따른 양쪽모두의 경우를 볼 수 있게 뙤었다. A 치료가 B 치료보다 좋다. B 치료는 단지 치료와 상관없이 환자들의 생존률이 높았기 때문에 더 좋아보이는 착시가 된 것이다. 

## Codes

지금까지 확률을 그래픽으로 표현하는 방법을 배웠고, 이제는 정보이론에 대해서 할 차례이다.

내 상상의 친구 Bob 을 소개하려고 한다. Bob 은 동물을 좋아한다. 항상 동물에 대해서 이야기하곤하는데, 사실 그는 4개의 단어밖에 말할줄 모른다. : "dog", "cat", "fish", "bird"

몇주전에 내 상상의 세계가 질렸는지, Bob은 호주로 떠나버렸다. 더군다나 그는 이진법으로만 대화를 하게 되었다. Bob 으로 부터 오는 메시지는 이렇게 생겼다:

![](http://colah.github.io/posts/2015-09-Visual-Information/img/message.png)

대화를 위해서 Bob 과 나는 규칙을 정해서 단어를 bits 에 매핑하였다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-2bit.png)

메시지를 보내려면, Bob 은 각각의 기호(단어) 를 해당하는 비트로 변경하고, 인코딩된 문자열 형태로 연결하면 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/encode-2bit.png)

## Variable-Length Codes

불행히도, 상상속의 호주에 전화를 거는 것은 매우 비싸다. 나는 Bob 에게 메시지를 받으려면 비트당 $5 를 내야한다. 내가 Bob이 얘기하는 것을 좋아한다고 했던가? 파산을 막기 위해서 Bob 과 나는 메시지의 길일을 줄일 수 있는 방법을 연구하여야 했다.

새롭게 알게 된 사실로 Bob 은 사실상 모든 단어를 똑같은 빈도로 이야기하지 않는다. Bob 은 개를 정말 좋아한다. 그래서 언제나 개에 대해서 이야기한다. 가끔 다른 동물에 대해서 이야기 할때가 있는데 - 특별히 그의 개가 쫓아다니는 고양이에 대해서 - 하지만 대부분은 개에 대한 것이다. 단어 빈도를 그래프로 표현해보자.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/DogWordFreq.png)

이전 코드는 얼마나 자주 쓰이는지와 관계없이 2bit 길이를 사용하고 있었다.

이것을 그래픽으로 표현하는 좋은 방법이 있다. 다음 다이어그램에서, 세로축은 각각의 단어에 대한 확률 p(x) 가 되고, 가로축은 인코딩된 데이터의 길이 L(x) 이다. 주의깊게 볼것은 우리가 보내는 인코딩된 데이터의 평균 길이이다 - 이경우는 당연히 2bit 이다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/OldCode.png)

여기서 좀더 머리를 쓰면, 자주 쓰이는 단어들의 인코딩된 코드길이를 짧게 하는 방식으로 가변 길이를의 인코딩을 사용할 수 있다. 핵심은 인코딩된 코드들 사이에서 우선순위를 정하는 것이다 - 어떤 것을 짧게 한다는 것은 다른 것을 길게 한다는 것과 같은 이야기이다. 메시지의 길이를 최종적으로 줄이려면, 모든 인코딩된 결과의 길이를 줄이는 것이 가장 좋다. 하지만 우리는 특별히 가장 많이 쓰이는 것에만 적용해보도록 하겠다. 따라서 이렇게 한 결과는 자주쓰이는 단어 ("dog") 의 인코딩된 결과는 작아지고, 다른 단어 ("cat") 의 인코딩된 결과는 증가하게 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code.png)

이것을 다시 그래픽으로 표현해보자. 가장 일반적으로 인코딩된 단어는 짧아지고, 상대적으로 덜 쓰이는 단어는 늘어나게 된다. 결과적으로 영역의 합은 더 작아지게 되었다. 이것은 인코딩된 결과가 더 작다라는 이야기가 된다. 평균적으로 인코딩데이터의 길이는 이제 1.75bit 이다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/NewCode.png)

(궁금해할것 같아서 그런데: 왜 1은 인코딩결과로 사용하지 않는 것인지? 불행히도 이렇게 하면 인코딩이나 디코딩할때 결과를 특정지을수 없게 된다. 이부분은 나중에 다시 얘기하도록 하겠다)

여기에는 이상적인 한계가 있다. 말하고자 하는 단어를 전달할때, 이러한 분포안에서는, 평균 1.75 bit 이상이 최소한으로 필요하다. 우리가 인코딩을 아무리 잘하려고 해도, 평균 메시지 길이를 이보다 더 줄이는 것은 불가능하다. 우리는 이것을 엔트로피의 이론적 한계라고 부른다 - 이부분은 나중에 자세하게 다루도록 하겠다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/EntropOptimalLengthExample.png)

이러한 한계값을 이해하려 한다면, 가장 중요한 본직은 어떤 정보를 짧게 줄이는 것은 동시에 다른 정보를 길게 만드는 트레이드 오프라는 것을 이해하는 것이다. 이것을 이해했다면, 우리는 최선의 인코딩을 찾을 수 있게 된다.

## The Space of Codewords
1bit는 두개의 코드값 (인코딩된 결과값) 을 가지게 된다: 0 과 1.  2bit 는 4개의 코드값을 가진다: 00, 01, 10, 11. 비트를 하나 더할때마다 표현가능한 코드값은 두배가 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/CodeSpace.png)

다양한 길이의 코드값을 사용하여서 ,어떤 코드값은 좀더 길다고 하자. 단순히 8개의 코드값을 사용한다고 하면 코드들의 길이는 3bit 가 된다. 좀 더 복잡한 경우를 생각해보면, 길이가 2인 코드가 두개 있고, 길이가 3인 코드가 4개 있다고 하자. 각각의 코드값을 얼마나 사용해야 할지 어떻게 결정할까? - 번역이상

Bob 이 메시지를 특정 코드로 인코딩해서 이들을 연결해서 길게 붙힌 것을 떠올려 보자.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/encode.png)

가변 길이의 코드를 사용할 때에는 아주 조심해야 할 문제가 하나 있다. 인코딩된 문자열 전체에서 개별 코드값들을 어떻게 추출해 낼 것인가? 모든 코드값 들이 같은 길이로 구성되어 있다면 매우 쉽다. 문자열을 일정 길이마다 자르면 된다. 하지만 코드값들의 길이가 다르다면, 우리는 내용을 읽어가면서 작업을 해야만 한다.

인코딩된 된 문자열을 디코딩하는 방법이 단지 한가지뿐이고, 따라서 결과또한 유니크하여야 한다. 인코딩된 문자열을 구성하는 코드값들을 특정지을 수 없는 상황은 바라지 않는다. 우리가 "코드값의 끝" 이라는 특별한 기호를 정의하였다면 문제가 좀 더 쉬워질까? 하지만 현실적으로 그런짓을 하지 않는다. 다만 0 과 1을 보낼 뿐이다. 우리는 하나의 문자열을 계속 전달되는 중에도 개별 코드값들을 인식해서 분해하는 과정이 필요하다. 

코드값을 디코딩했을때 결과가 여러개 나오는 하는 것은 어렵지 않다. 예를  들어, 0 과 01 이라는 코드값이 있다고 하자. 이 경우 인코딩된 문자열 0100111 이 있을때, 문자열을 첫번째 코드를 해석하면 0 과 01 둘다 가능하다. 우리가 원하는 코드의 특성은, 어떤 코드를 디코딩했을때, 이것이 더 긴 코드의 일부분인지 혼동되지 않는 것이다. 이렇게 하는 실질적인 방법은 코드가 다른 코드의 프리픽스부분이 되지 않도록 하는 것이다.  

이렇게 코드를 디자인하는 좋은 방법은, 가능한 모든 코드값 영역에서 이런 프릭픽스를 가지게 되는 코드를 제거하는 것이다. 예를 들어 코드 01 을 쓰기로 결정하면, 이것을 프리픽스로 사용하는 다른 코드는 못쓰게 되는 것이다. 따라서 010 이나 011010110 같은 것은 코드를 디코딩하는데 혼동을 주므로 쓰지 못하게 되는 것이다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/CodeSpaceUsed.png)

모든 코드중에 1/4 이 01로 시작을 한다. 따라서 전체 코드중 1/4 은 사용하지 못하게 된다. 이것이 2bit 길이의 특정 코드를 사용하는 대가이다. 바꿔 말하면, 이렇게 빠진 자리를 메꾸기 위해 더 긴 코드들을 사용해야 한다는 것이다. 가변 길이의 코드를 사용할 때는 언제나 이런 트레이드오프가 존재한다. 어떤 코드를 짧게 하면, 사용할 수 있는 코드풀이 줄어들므로, 다른 코드값은 어쩔수 없이 길어지게 된다. 이제부터 이런 트레이드 오프를 잘 하는 방법을 고민해 보자.

##Optimal Encodings

You can think of this like having a limited budget to spend on getting short codewords. We pay for one codeword by sacrificing a fraction of possible codewords.

길이가 0 인 코드에 대한 교환가치는 1, 즉 모든 코드에 대해서이다 - 만약에 길이 0 인 코드를 사용하려고 한다면, 다른  어떤 코드도 추가로 사용할 수 없다. "0" 과 같은 길이 1인 코드에 대한 교환가치는 전체 코드의 1/2 이다. 왜냐하면 전체 코드의 절반이 0 으로 시작하기 때문이다. "01" 과 길이가 2인 코드의 가치는 1/4 이 된다. 전체 코드 집합중에 1/4 이 "01" 로 시작하기 때문이다. 일반화해서, 코드의 가치는 길이가 늘어날수록 지수적으로 감소한다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-costonly.png)

Note that if the cost decays as a (natural) exponential, it is both the height and the area!

전체 메시지를 짧게 하고 싶으면 짧은 코드를 사용하면 된다. 메시지 안에서 각각의 코드가 차지하는 크기는 사용빈도에 코드길이를 곱한 만큼이다. 예를 들어, 50% 빈도로 등장하는 4bit 코드를 보낸다고 할때, 평균 메시지의 길이는 이 코드를 사용하지 않을때보다 2bit 가 더 길어진다. 이것을 사각형으로 그려서 표현 할 수 있다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-lengthcontrib.png)

These two values are related by the length of the codeword. 우리가 사용하는 총량은 코드의 길이를 결정한다. 코드의 길이는 평균 메시지의 길이가 얼마나 증가할지를 결정한다. 이것을 그림으로 표현하면 다음과 같다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-cost.png)

짧은 코드는 평균 메시지의 길이를 줄여주지만 비싸고, 긴 코드값은 평균 메시지의 길이는 늘어나지만 비교적 값이 싸다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-cost-longshort.png)

어떻게 하면 한정된 자원을 효율적으로 쓸수 있을까? 각각의 경우에 코드를 얼마나 사용해야 하는가?

Just like one wants to invest more in tools that one uses regularly, we want to spend more on frequently used codewords.  매우 쉽게 이것을 처리하는 방법이 있다: 예산안에서 이벤트가 얼마나 자주발생하는지 빈도를 세어보는 것이다. 예를 들어, 이벤트가 50% 확률로 발생했다면, 우리는 이것을 위해 코드를 줄이기 위해 50%를 사용하면 된다. 이벤트가 1% 로 발생하면, 전체 코드풀에서 1%의 가치를 지불하면 된다. 이경우에는 코드가 길다고 해서 특별히 신경쓸 필요가 없기 때문이다.

매우 간단하지만, 의외로 잘 동작할 것 같지 않나? 그렇다는 것을 한번 증명해 보겠다. 

다음 증명은 그림을 통해서 어렴풋하게 이해할 수 있을 것이다. 하지만 완전히 이해하려면 시간이 걸릴 것이고, 이부분이 이 글 전체에서 가장 어려운 부분이다. 독자들은 가벼운 마음을 이 증명을 넘기고 다음챕터로 가도 상관없다.

Let’s picture a concrete example where we need to communicate which of two possible events happened. 사건 a 가 발생할 확률은 p(a) 가 되고, 사건 b 가 발생할 확률은 p(b) 가 된다. 이제 위의세 설명한 방법을 사용할 것인데, a 를 짧게 인코딩하게 되면 p(a) 에 대한 부분을 사용하고, b 를 짧게 인코딩하게 되면 p(b) 를 사용하다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/code-auction-balanced-noderivs.png)

비용과 길이는 하나의 경계면을 공유한다. 이게 무슨 의미일까?

코드의 길이를 조금 바꾸었을때 비용과 길이의 비율이 어떻게 바뀌는지 살펴보자. 코드의 길이를 조금 늘리면, 전체 메시지의 길이는 ...
(어려워서 일단 패스)

## Calculating Entropy
메시지의 길이 L 에 대한 비용을 살펴보면 ![](http://www.sciweavers.org/download/Tex2Img_1470290582.jpg) 이 된다. 이것을 뒤집어서 주어진 비용을 주면 메시지의 길이를 구할 수 있다: ![](http://www.sciweavers.org/download/Tex2Img_1470290727.jpg). 코드 x 의 사용빈도를  p(x) 라고 하면, 그 길이는 ![](http://www.sciweavers.org/download/Tex2Img_1470290866.jpg) 이다. 이것이 코드 길이의 최소값이다. 

![](http://colah.github.io/posts/2015-09-Visual-Information/img/entropy-def-notitle.png)

앞에서 메시지를 압축할 때 이론적 한계가 있다고 말했다. 평균적으로 코드들이 분포 p 를 가지고 있다고하자. 메시지의 이론적 최소값은 각각의 코드가 최소길이를 가졌을때가 된다. 이것을 p 의 엔트로피, H(p) 라고 부른다. 우리는 codewords 의 최소값을 알 수 있는데, 다음과 같이 계산한다. 

![](http://www.sciweavers.org/download/Tex2Img_1470291386.jpg)

(종종 엔트로피를 ![](http://www.sciweavers.org/download/Tex2Img_1470291431.jpg) 로 쓰기도 한다. ![](http://www.sciweavers.org/download/Tex2Img_1470291483.jpg) 의 정리를 이용하였다. 나는 처음 버젼이 좀더 직관적이라고 생각하고, 따라서 이것을 처음 것을 사용하도록 하겠다.)

No matter what I do, on average I need to send at least that number of bits if I want to communicate which event occurred.

무엇인가를 전달하는데 필요한 정보의량은 압축에 대해서도 똑같이 적용된다. 하지만 이런 것들을 고려해야하는 다른 이유가 또 있나? 그렇다. 이러한것은 내가 얼마나 정확히 알고 있는지를 서술해주고, 정보를 계측하는 방법을 제공한다.

만약에 무슨일이 일어날지 알고 있다면, 나는 메시지를 보낼 필요가 없다. 두가지 사건이 각각 50% 확률로 발생한다면, 나는 단지 1bit 만 보내면 된다. 만약에 64개의 상황이 똑같은 확률로 발생한다면 나는 6bit 만을 사용하면 된다. 확률을 한쪽에 몰릴수록, 인코딩을 잘 해서 메시지를 더 짧게 만들 수 있다. 확률이 고르게 분포될수록 메시지는 더 길어지게 된다. 

결과가 불확실하면 , 무슨 일이 일었났는지 알기 위해서는 좀더 많은 정보가 필요하다. 
- 역자주) 이건 해석이 필요한데, 발생 빈도가 고를 수록 결과는 좀더 불확실해진다. 만약에 하나의 사건의 발생빈도가 높다면 우리는 결과를 쉽게 예측할수 있고, 불확실성은 떨어진다. 예를 들어 오늘밤 지구가 운석에 충돌할 확률은 0은 아니지만 0에 가깝기 때문에 이것은 99.9% 발생하지 않는다고 이야기 할수 있다. 다른 경우로 주사위를 굴려서 1이 나올지 확신할수 없다. 정확히는 16.6% 만큼 1이 나오는 것을 확신할 수 있다. 결과가 불확실하다는 것은 그런 의미이다.

##Cross-Entropy

호주로 이사하고 얼마 안되어서, Bob 은 Alice (내 상상의 산물중 하나) 와 결혼하였다. 놀랍게도, Alice는 개를 좋아하지 않았다. 그녀는 고양이를 좋아하였다. 그럼에도 불구하고, 그 둘은 동물을 좋아한다는 점과 사용하는 단어가 매우 적다는 공통점을 찾을 수 있었다. 

![](http://colah.github.io/posts/2015-09-Visual-Information/img/DogCatWordFreq.png)

이 둘은 똑같은 단어를 사용하지만, 빈도수가 다르다. Bob은 개에 대해서 주로 이야기하지만 Alice 는 주로 고양에 대해서 이야기한다.

처음에는 Alice는 나에게 Bob 의 code(인코딩 매핑 코드) 를 사용해서 메시지를 보냈다. 불행하게도 그녀의 메시지는 필요이상으로 길어졌다. Bob의 code는 자신의 확률분포도에 맞추어져있었다. Aclies는 다른 확률 분포를 가지고 있기때문에, 그의 code는 최적화가 되지 못했다. Bob이 자신에 맞춘 code 를 사용할 때 평균 codewords 의 길이는 1.75bit 지만 Alice 가 그의 code를 사용하면 2.25bit 가 된다. 둘이 비슷하지 않을 수록 더 나빠지게 된다.

임의의 분포에 맞추어진 최적의 코드를 다른 분포에 사용했을 때, 그 코드에 대한 평균 길이를 크로스-엔트로피 cross-entropy 라고 부른다. 일반적으로 크로스-엔트로피를 이렇게 정의한다.

![](http://www.sciweavers.org/download/Tex2Img_1470297638.jpg)

이경우에는, Bob 의 단어 빈도에 대한 Alice 의 단어 빈도의 크로스-엔트로피가 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/CrossEntropyDef.png)

통화비용을 계속 낮추기 위해, 나는 Alice 에게 자신만의 code 를 사용해달라고 요청했다. 기대한 대로, 이 방법은 그녀의 평균 메시지 길이를 줄이는 효과가 있었다. 하지만 새로운 문제가 발생하였다. Bob 이 종종 Alice 의 코드를 사용하는 것이다. 놀랍게도 Bob 이 Alice 의 code 를 사용하는 것이 그 반대보다 더 나쁜 결과가 나왔다!

이제 네가지 확률을 가지고 있다.

Bob 이 자신의 코드를 사용할때 H(p) = 1.75 bits
Alice 가 Bob의 코드를 사용할때 Hp(q) = 2.25 bits
Alice 가 자신의 코드를 사용할때 H(p) = 1.75 bits
Bob 이 Alice 의 코드를 사용할때 H(p) = 2.375 bits

이것은 보기에 매우 비직관적이다. ![](http://www.sciweavers.org/download/Tex2Img_1470300560.jpg) 이 공식을 봐도 쉽게 알 수 있다. 이들의 상관과계를 알 수 있는 방법이 없을까?

아래의 다이어그램에서, 각각의 도표는 위의4가지 확률을 표현한것이다. 각각의 도표는 이전에 사용한 다이어그램과 똑같은 방법으로 평균 메시지 길이를 표현하였다. 메시지가 똑같은 분포를 가지고 있고, 똑같은 코드를 사용한다면 같은 높이층에 위치하도록 하였다. 이것은 분포와 코드를 같이 볼수 있는 방법중 하나이다.


![](http://colah.github.io/posts/2015-09-Visual-Information/img/CrossEntropyCompare.png)

![](http://www.sciweavers.org/download/Tex2Img_1470300560.jpg). 왜 이렇게 되는지 이해할수 있겠는가? Hq(p) 의 값이 매우 큰 이유는 p 의 경우에 (좌상단) (파랑) 사건이 가장 많은 경우인데, q 의 경우에 (우하단) 는 매우 드문 사건이기 때문이다. 이와는 다르게 q 에서 일반적인 것은 p 에서 보다 덜 일반적인것은 맞는데 엄청나게 드문 케이스까지는 아니다. 그래서 Hp(q) 의 값이 상대적으로 덜 높았던 이유이다.

크로스-엔트로피는 대칭적이지는 않다.
그럼 왜 이런 크로스-엔트로피를 신경써야 하는가? 그것은 크로스-엔트로피가 두개의 다른 확률분포를 비교할수 있는 방법을 제공해주기 때문이다. 분산도 p 와 q 의 차이가 클수록, q 에 대한 p 의 크로스-엔트로피는 p 의 엔트로피보다 더 크게 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/CrossEntropyPQ.png)

같은 원리로 p 가 q 와 차이가 클수록, p 에 대한 q의 크로스-엔트로피는 q 의 엔트로피보다 커지게 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/CrossEntropyQP.png)

재미있는 사실은 엔트로피와 크로스-엔트로피사이에 있는 차이이다. 이 차이의 의미는 우리가 다른 것에 최적화된 코드를 사용했을때 우리가 보내게 되는 메시지가 얼마나 더 길어지는지를 의미한다. 두개의 분산수치가 같다면, 이 차이는 0 이 된다. 두개사이의 차이가 커질수록 엔트로피간의 차이도 같이 커지게 된다.

이차이는 Kullback-Leibler 확산이라고 부르는데 줄여서 KL 확산이라고 부른다. q에 대한 p의 KL 확산은 Dq(p) 라고 정의한다.

![](http://www.sciweavers.org/download/Tex2Img_1470357522.jpg)

KL 확산의 정말 멋진점은 이것이 두 분산도의 차이에 비례한다는 것이다. 따라서 두개의 분산이 얼마나 다른지 측정할 수 있게 된다! (이 말의 의미를 이해했다면, 정보기하학을 이해 할 수 있게 된 것이다)

크로스-엔트로피 와 KL 확산은 머신러닝에서 정말 유용하다. 우리는 어떤 분산도가 다른것과 얼마나 비슷한지 알고 싶을때가 있다. 예를 들어  예측 결과가 실제 자료와 얼마나 비슷한지 알고 싶을때가 있다. KL 확산은 유사도 측정을 하는 좋은 방법이고 그밖에 활용도는 매우 많다.

##Entropy and Multiple Variables

다시 날씨와 옷으로 돌아가자

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-2D-factored1-detail.png)

내 어머니는 다른 부모들처럼, 내가 날씨에 맞는 옷을 입지 않을까 걱정한다. (이런 걱정은 다 이유가 있는데, 나는 겨울에도 가끔 코트를 챙겨가지 않곤 한다.) 어쨌든, 그래서 어머니는 날씨와 내가 무엇을 입었는지 알고 싶어한다. 내가 이러한 정보를 어머니께 보내는데 얼만큼의 비트가 필요할까?

아마도, 이것에 대해서 쉬운 접근은 확률 분포를 1차원으로 만들어보는 것일것이다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/prob-2D-factored1-flat.png)

이제 이러한 확률에 대한 최적의 codewords 를 유추해서 평균 메시지 길이를 계산 할 수 있다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/Hxy-flat.png)

이것을 X-Y 병합(joint) 엔트로피 라고 부르고 다음과 같이 정의한다

![](http://www.sciweavers.org/download/Tex2Img_1470362811.jpg)

이것은 일반적인 엔트로피의 정의와 완전히 같고, 다만 변수가 하나 더 추가되었을 뿐이다.

좀 더 괜찮아 보이는 방법으로는, 이번에는 1차원으로 펴지 말고 code 의 길이를 세번째 차원으로 추가하는 것이다. 이제 엔트로피는 입체적으로 보이게 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/Hxy-3D.png)

어머니가 이미 날씨를 알고 있다고 하자. 뉴스덕분에 말이다. 그러면 이제 내가 전달해야하는 정보는 어떻게 될까?

이경우에는 내가 입고 있는 옷에 대한 정보만큼을 전달하면 될것처럼 보인다. 하지만 나는 좀 더 정보량을 줄이고 싶은데, 내가 입고 있는 옷은 날씨에 의해 어느정도 결정되어버리기 때문이다! 비오는날과 날씨가 좋은 날에 경우를 각각 분리해서 생각해보자.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/HxCy-sep.png)

두가지 경우에, 나는 일반적인 경우에 그다지 정보를 많이 보낼 필요가 없다. 날씨만 봐도 내가 무슨 이야기를 할지 대충 상상할 수 있기 때문이다. 날씨가 맑으면, 나는 [좋은날씨용-code] 라는 것을 사용하면 되고, 날씨가 나쁘면 거기에 최적화된 code 를 사용하면 된다. 양쪽다, 나는 통합용으로 된 code 를 쓰는것보다 더 적은 정보를 전송하게 된다. 내가 어머니에게 보내야 하는 평균 정보량을 측정하려면, 나는 이 두가지 경우를 같이 고려하여야 한다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/HxCy.png)

이것을 조건부 엔트로피 라고 부른다. 방정식은 다음과 같다.

![](http://www.sciweavers.org/download/Tex2Img_1470364319.jpg)

##Mutual Information

이전 글에서, 하나의 변수요인을 알고 있으면 연관된 다른 변수요인에 대해서 더 적은 정보량을 사용해서 전송할 수 있는 것을 보았다.

하나의 막대에 정보량을 표시하는 것도 좋은 방법이다. 서로간에 공유하는 정보가 있다면 이막대에 서로 겹치에 표시된다. 예를 들어, X 와 Y는 일부정보를 공유하고, 따라서 H(X) 와 H(Y) 는 막대에 겹치는 구간이 있다. 마찬가지로 H(X, Y) 는  이 들을 합친 정보이고, 따라서 H(X) 와 H(Y) 의 합이 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/Hxy-info-1.png)

이방법으로 생각을 넓혀나가면, 많은 것들이 쉽에 이해 된다.

예를 들어, 앞에서 X 와 Y 를 한꺼번에 전달하려면(H(X,Y) 병합 엔트로피)  X 에 대한 것만 전달하는 것보다(H(X) - 주변 엔트로피)  더 많은 정보량이 필요하다. 하지만 Y 를 알고 있다면, X 에 대해서 이야기하기 위해 더 적은 정보량만 있으면 된다 (H(X|Y) - 조건부 엔트로피)

![](http://colah.github.io/posts/2015-09-Visual-Information/img/Hxy-overview.png)

말로하면 좀 복잡한데, 위의 막대 그림을 보면 좀 이해하기 쉬을 것이다. H(X|Y) 에 상대가 Y 를 이미 알고 있을때 X 를 알려주기 위해 필요한 정보량이다. 그림으로 표현하면 H(X|Y) 는  H(X) 에서 H(Y) 에 겹치지 않는 영역에 해당한다. 

부등식 ![](http://www.sciweavers.org/download/Tex2Img_1470365349.jpg) 을 다이어그램으로 표현하면 다음과 같다,.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/Hxy-info-4.png)

또다른 등식 H(X,Y) = H(Y) + H(X|Y) 을 보자. X 와 Y 를 동시에 표현하는 정보량은 Y 의 정보량에 Y 를 통하지 않는 X 의 정보량을 더한만큼이다. 

![](http://colah.github.io/posts/2015-09-Visual-Information/img/Hxy-overview-sum.png)

다시 말하지만, 방정식으로 보면 어렵지만 이것을 막대로 표시하면 쉽다.

이 시점에서 우리는 X 와 Y 를 통해 많은 것을 알 수 있다.   각각의 정보량에 해당하는 H(X) 와 H(Y) 가 있다. 이 둘을 합친 정보량인 H(X, Y) 도 있다. 한쪽에는 속하는데 다른쪽에는 속하지 않는 정보량 H(X|Y), H(Y|X) 도 있다. 이들을 이용해서 전체에서 공통된 부분을 표시할 수 도 있다. 이것을 상호 교집합 I(X, Y) 이라고 부른다. 

I(X,Y) = H(X) + H(Y) - H(X,Y)
 
이 정의는 H(X) + H(Y) 가 교집합을 두번 포함하고 있고, H(X,Y) 는 교집합을 한번 포함하고 있기 때문에 성립된다. (앞의 막대 다이어그램을 참조)

교집합을 이용해서 변량(variation of information) 을 구할 수 있다. 변량은 X,Y 가 서로가 공통적으로 가지고 있지 않은 정보들을 의미한다. 이것은 다음과 같이 정의한다

V(X,Y) = H(X,Y) - I(X,Y)

변량은 중요한데, 이것을 이용해서 각각의 집합들의 다름정도를 측정할수 있기 때문이다. 두 정보중 하나를 알고 있을때 다른 것도 알 수 있다면 변량은 0 이되고, 변량 값이 커질수록 각각의 정보들은 서로 독립적이 된다.

이것이 KL 확산과 무슨 관계가 있고, 다름을 측정할 수 있다는 말인가? 생각해보면, KL 확산은 같은 변인(variables) 사용한 두개의 서로 다른 분산에 대해 차이정도를 측정할 수 있게 했다. 이와 달리, 정보변량은 여러 변인들을 모아놓은 분산에 대한 차이를 알수 있게 해준다. KL 확산은 분산들 사이의 차이뿐 아니라, 분산안에 변량의 차이에 대한 것이기도 한다. 

말이 어려운데 .. 다이어그램에 이 설명을 넣어보도록 하겠다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/Hxy-info.png)

##Fractional Bits

정보이론에서 가장 비직관적인 것은 비트을 소숫점 이하로 표시하는 것이다. 이건 상당히 이상한데 비트를 반으로 쪼개는 것이 도대체 무슨 뜻이란 말인가?

간단히 말하면, 어떤 하나의 메시지가 아니라 전체 메시지의 평균 길이에 대한 이야기이다. 전체의 절반은 1bit 를 보내고, 나머지는 절반은 2bit 를 보냈다고 하면 평균 메시지의 bit 값은 1.5bit 가 된다. 평균을 내었을때 0.5 비트가 되는 것은 딱히 이상해 보이진 않는다.

하지만 이 대답은 본질적인 대답이 되지는 않는다. codewords 의 최적의 길이가 소숫점이하값을 가진다면 , 이것은 무슨 말일까?

확률분포의 a 라는 사건이 71%로 발생했다면 다른 사건 b는 29% 로 발생한것이 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/halfbit-ab.png)

이것을 최적화된 code 로 표현하면 a 를 표현하는데 0.5bit 가필요하고 b 는 1.7bit 가 필요하다. 이둘중하나를 codeword로 변화해서 보내려고 한다면, 딱봐도 불가능하다. 비트에 심어 보내려면 정수로 바뀌어야 하고 따라서 당연히 1bit 가 된다.

..하지만 한번에 여러 메시지를 보낸다고 하면, 지금 말하고자 하는 것이 좀더 분명해진다. 이 분산도를 가지는 두가지 사건에 대해서 이야기한다고 해보자. 만약에서 이들이 독립사건이라면 우리는 2bit 를 보내야한다. 

![](http://colah.github.io/posts/2015-09-Visual-Information/img/halfbit-ab2.png)

aa 를 전송하는데 전체 시간의 절반을 소모하고, ab, ba 는 21% 시간동안 , 마지막으로 bb 는 8%의 시간을 차지하게 된다. 이경우에도 이상적인 code 는 소숫점을 포함한 형태가 된다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/halfbit-ab-idealcode.png)

만약에 codeword 의 길이를 정수값으로 바꾸면 아래와 같다.

![](http://colah.github.io/posts/2015-09-Visual-Information/img/halfbit-ab-code.png)

이 code 로는 평균 메시지 길이가 1.8bit 가 된다. 이것은 각각의 사건이 독립적이라고 할때 2bit 보다 작게 된다. 이것을 이용하면, 개별사건을 보내는데 0.9bit 가 소모된다는 것을 알 수 있다. 우리가 한번에 여러개의 사건에 대해서 보낸다면 좀더 작은 결과를 얻을 수 있다. 이 값 n 이 무한에 가까워지면, the overhead due to rounding our code would vanish, 따라서 codeword 의 비트수는 엔트로피에 다가가게 된다.

이론을 확장하면, a에 대해서 이상적인 codeword 의 길이가 0.5 bit 라고 하면 aa 에 대해서는 1bit 가 된다. 소숫점을 포함해서 codeword 의 길이를 더하면 된다. 한번에 여러 사건을 보낸다고 하면 그들의 이상적인 길이를 더하면 된다.

이러한 방법으로 실제로 정보를 보낼때는 정수단위로만 계산한다고 할지라도, 해당정보에 대한 소숫점 bit 값이 의미가 있게 된다. 

(In practice, people use particular coding schemes which are efficient to different extents. Huffman coding, which is basically the kind of code we've sketched out here, doesn't handle fractional bits very gracefully -- you have to group symbols, like we did above, or use more complicated tricks to approach the entropy limit. Arithmetic coding is a bit different, but elegantly handles fractional bits to be asymptotically optimal.)

http://colah.github.io/posts/2015-09-Visual-Information/ 에서 Conclusion 를 이어나가도록 하자.


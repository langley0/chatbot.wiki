Recurrent Neural Networks (RNNs) 에는 마법과 같은 능력이 있다. 내가 [이미지 캡션](http://cs.stanford.edu/people/karpathy/deepimagesent/)을 위해서 처음으로 RN 을 공부하던때가 기억난다. 내 초기 모델을 십여분정도 학습시켰더니 이미지들의 특징을 살려서 꽤 괜찮은 문장들을 만들어 내기 시작했다. 간단한 모델이 만들어내는 뛰어난 결과를 보고나면 이전에 했던 생각들이 단번에 사라지게 된다. 이 것도 그런 경우였다. 이 결과가 왜 충격적이었냐 하면 그때까지는 RNN 을 학습하는것이 매우 어렵다는 것이 상식이었기 때문이다. 1년동안 나는 RNN 을 훈련시키는데 모든 시간을 썼고, 그동안 RNN의 엄청난 힘을 느낄수 있었다. 이 포스트에서 몇가지 마법과 같은 결과를 당신에게 이야기하려고 한다.

어찌되었든, 이 포스트와 함께 나는 [깃헙 코드](https://github.com/karpathy/char-rnn) 를 같이 공개해서 당신이 멀티 레이어 LSTM 을 사용한 단어 기반의 언어학습모델을 사용할 수 있도록 하겠다. 여기에 많은 문장을 입력하면, 한번에 하나의 글자를 만들어가는 식으로 문자을 만들어가게 된다. 일단은 이야기를 진행해 보자 : RNN 이 도대체 무엇인가?

# Recurrent Neural Networks

**Sequences.** 당신이 얼마나 알고 있는지에 따라 다르겠지만 대체로 이런 질문을 가지고 있을 것이다 : _Recurrent Networks 가 왜 이렇게 특별한가?_  Vanilla Neural Networks (또는 Convolutional Networks) 의 핵심적인 한계는 너무 제약사항이 많다는 것이다. 고정크기의 벡터(이미지)를 입력으로 받고 고정크기의 벡터(입력과는 다른 무엇) 를 출력으로 만든다. 그뿐만이 아니라 이 모델은 고정된 작업 파이프라인만(레이어의 수)을 사용할 수 있었다. Recurrent Networks 가 이들과 다른 핵심은 벡터의 묶음(sequences)을 처리할 수 있다는 점이다. 이런 묶음을 입력과 출력, 그리고 대부분의 파이프라인에서 다룰 수 있다. 간단한 예를 들어보겠다.
![](http://karpathy.github.io/assets/rnn/diags.jpeg)
각각의 사각형은 벡터이고 화살표는 함수(e.g. 매트릭스 연산)를 의미한다. 입력벡터는 붉은색이고 출력벡터는 파랑색, 녹색벡터는 RNN 내부 상태를 기록한 것이다. 왼쪽에서부터 1) RNN 모듈이 없는 기본상태, 고정크기의 입력과 출력을 가진다.(e.g 이미지 분류) 2) 시퀀스 출력 (e.g 이미지 캡션은 하나의 이미지와 여러개의 단어로 된 결과를 가진다) 3) 시퀀스 입력 (문장으로 감정 분석을 하는 경우에는 긍정 혹은 부정으로 분류한다) 4) 시퀀스 입력과 시퀀스 출력 ( 기계 번역 : RNN 은 영어로 된 문장을 읽어서 프랑스어를 출력한다) 5) 연속된 시퀀스 입력과 출력 (비디오의 각 프레임을 보고 라벨을 다는 작업). 모든 경우에 정해진 시퀀스의 길이만 사용하는 제약사항은 없다. 왜냐하면 고정된 녹색영역(recurrent transformation)은 원하는 만큼 반복되어서 사용될수 있기 때문이다.

예상했듯이, 반복처리하는 방법은 고정된 연산횟수만을 지원하는 네트워크보다 훨씬 강력하다. 따라서 강력한 인공지능 시스템을 만들고 싶은 경우에 이 쪽을 사용하고 싶어진다. 더군다나 말했다시피, RNN 은 입력벡터와 상태벡터를 미리 결정된 함수를 통해서 조합함으로써 새로운 벡터를 만들수 있다. 프로그래밍적으로 이것은 이미 작성된 코드에 입력데이터와 몇가지 내부 변수를 구현하는 것과 같다. 이러한 이유로 RNN 은 본질적으로 일종의 프로그램이다. 사실 [RNN 은 튜링테스트를 통과했다](http://binds.cs.umass.edu/papers/1995_Siegelmann_Science.pdf) 라는 것은 임의의 프로그램을 시뮬레이션 할수 있다라는 것과 같은 말이다. 어찌되었든 신경망을 공부해갈수록 공부해야할 것이 너무 많으므로, 이것을 다 기억할 필요는 없다.

**Sequential processing in absence of sequences.**  입력과 출력이 가변적인 시퀀스인 경우가 일반적이지 않다고 생각할 수 있다. 하지만 중요한것은 입력과 출력이 고정벡터인 경우도 여기에 해당한다라는 것이다. 예를 들어 아래의 그림은 DeepMind 의 매우 훌륭한 논문 두가지에서 가져온 내용이다. 왼쪽은  recurrent network 의 방법으로 이미지를 살펴보는 식으로 학습된 경우이다. 구체적으로 설명하면 손글씨는 왼쪽에서 오늘쪽으로 읽어나가도록 되어있다([Ba et al.](http://arxiv.org/abs/1412.7755)). 오른쪽은 reucrrent network 로 직접 손글씨 형태의 이미지를 만들고 있다 ([Gregor et al.](http://arxiv.org/abs/1502.04623)):


![](http://karpathy.github.io/assets/rnn/house_read.gif) ![](http://karpathy.github.io/assets/rnn/house_generate.gif)

왼쪽: RNN 은 손글씨를 읽도록 학습한다.  오른쪽 : RNN 이 손글씨를 그리도록 학습한다

데이터가 시퀀스형태가 아니라고 해도, 시퀀셜한 학습을 하기 위한 모델로 학습을 할 수 있다. 당신은 상황에 맞춰서 고정 크기 데이터를 처리할 수 있는 프로그램을 작성하는 법을 배우게 될 것이다.

**RNN Computation**. 어떻게 이것이 동작하는 것을 알 수 있을까? 핵심은 RNN 이 믿을수 없을 정도로 간단한 API 를 사용하기 때문이다: 입력벡터 `x` 에 출력벡터 `y` 가 있다고 하자. 중요한 것은 이 출력 벡터의 내용이 이번에 사용된 입력뿐만이 아니라 이전에 사용된 모든 입력들의 결과가 누적된다라는 점이다. 클래스로 표현하면 RNN API 는 하나의 `step` 함수를 가지게 된다:

    rnn = RNN()
    y = rnn.step(x) # x 는 입력젝터과 y 는 출력벡터이다

RNN 클래스는 `step` 이 호출될 때마다 변하는 내부 상태값을 가지고 있다. 간단한 형태로 표현하면 하나의 히든벡터 `h` 가 된다. 단순한 RNN 함수에서 step 함수의 구현은 다음과 같다.

    class RNN:
        #...
        def step(self, x):
            # 히든상태를 업데이트 한다
            self.h = np.tanh(np.dot(self.W_hh, self.h) + np.dot(self.W_xh, x))
            # 출력값을 구한다
            y = np.dot(self.W_hy, self.h)
            return y

RNN은 세개의 행렬을 `W_hh, W_xh, W_hy` 를 사용한다. 히든상태 `self.h` 는 제로벡터로 초기화된다. `np.tanh` 함수는 `[-1, 1]` 로 매핑해주는 비선형함수로서 사용된다. 이제 어떻게 동작되는지 간단히 설명하겠다. 아크탄젠트 함수안에는 두가지 계산식이 있다. 하나는 이전의 히든 스테이트를 사용한 것이고 하나는 입력값을 사용한 것이다. numpy 라이브러리에서 `np.dot` 은 행렬곱이다. 두 값은 다시 더해져서 아크탄젠트에 의해서 값을 -1과 1사이로 조정되어진 후에 새로운 벡터가 된다. 수학공식에 익숙하다면 히든스테이트를 업데이트 하는 것은 다음과 같다. ![](http://mathurl.com/zymuph2.png)

우리는 RNN 행렬을 랜덤으로 초기화해서 훈련을 통해 우리가 원하는 매트릭스값으로 바꾸어나가게 된다. 이과정에서 로스함수(loss function) 를 통해서 입력`x`를 통해 얻기를 기대했던 출력 `y`의 오차율을 계산하게 된다. 

**Going deep.** RNN 은 신경망이기 때문에 딥러닝의 기술을 사용해서 모델을 적층해나가면 점점 나은 성능을 보인다. 예를 들어 다음과 같이 두개의 레이어를 가진 recurrent network 가 있다고 하자 : 

    y1 = rnn1.step(x)
    y = rnn2.step(y1)

다르게 말하면, 두개의 RNN 이 있는 셈이: 첫번째모듈은 입력을 받아서 두번째 RNN 에게 자신의 출력값을 입력값으로 넘겨준다. 이 두개의 RNN에 대해서 크게 고민하지 않아도 된다. 그냥 단지 벡터를 입력하고 출력해줌과 동시에 몇가지 백프로파게이션을 통해서 값을 조정해주는 것이 다이다.  

**Getting fancy.** 간단히 말해서 실제로 쓰는 모델은 Long Short-Term Memory (LSTM) 이라고 해서 조금 다른 녀석이다. LSTM 은 recurrent network 의 특별한 형태로 강력한 학습모델과 특수한 백프로파게이션을 가지고 있는데, 매우 잘 동작하고 있다. 자세한 것은 이야기하지 않을 것이지만 핵심은 RNN 과 동일하다 (수학적인 부분은 좀 다르다). 이후부터는 RNN 과 LSTM 의 단어를 혼용해서 사용할 것인데, 대부분의 샘플프로그램은 LSTM 을 사용했다는 것을 미리 말해둔다.

#Character-Level Language Models

이제 RNN 이 뭔지, 왜 이렇게 관심이 많은지 그리고 어떻게 작동하는지 알았다. 이제 이것은 재밌는 부분에 응용해볼 것이다 : RNN을 사용한 단어기준의 언어 모델을 학습시킬것이다. RNN 에게 긴 문장을 주고 확률에 근거해서 다음에 등장할 단어를 물을 것이다. 이후에는 새로운 문장을 만드는 것도 해볼 것이다.

예제에서는 우리는 "helo" 라는 네글자의 단어만을 제공받았지만 RNN 에게 "hello" 를 학습시키고 싶다. 이 학습용 데이터는 사실상 4가지의 서로 다른 샘플인 셈이다: 1. "e" 는 확률상 h" 다음에와야 한다  2. "l" 은 "he" 다음에 오게 된다.  3. "l" 은 역시 "hel" 에 이어서 와야한다. 4. "o" 는 "hell" 다음에 온다

1-of-k 인코딩을 통해서 문자들을 벡터로 만들도록 하자 (단어장에서 해당하는 문자를 제외하고는 모두 0 값을 가지게 되는 벡터가 된다). 그리고 나서 `step` 함수를 통해서 RNN 에 학습시키도록 한다. 출력으로 4d 벡터의 시퀀스를 볼수 있다(한글자당 하나의 차원-dimenstion 이 된다). RNN 은 각각의 글자에 다음에 올 글자들을 매칭하게 되는데 다이어그램으로 표현해봤다.
![](http://karpathy.github.io/assets/rnn/charseq.jpeg)
RNN 샘플은 4개의 차원을 가진 벡터를 입력과 출력과 세개의 히든레이어(뉴론)을 가지게 된다. 그림에서 RNN 에 "hell" 이라는 입력을 주게 되었을 때 어떻게 동작하는지를 보여주고 있다. 출력은 RNN 이 다음문자 (쓸수 있는 단어는 'h, e, l, o' 만이다) 를 예측하게 된다. 녹색의 숫자들이 높은 값을 가지고, 붉은 숫자들이 낮은 값을 가지면 우리가 원하는 결과가 나오게 된다.

예제에서, RNN 의 첫번째 스템으로 "h" 라는 글자를 보게되었을때 주어진 가중치는, "h" 에 1.0, "e" 에 2.2 , "l' 에 -3.0 "o" 에 4.1 을 할당한다.  우리가 제공한 학습데이터("hello" 라는 단어) 에 의하면 다음에 와야 할 단어는 "e" 가된다. 따라서 해당글자의 가중치(녹색)는 높이고, 다른 글자들의 가중치(붉은색)는 값을 낮추게 된다. 같은 방법으로 4개의 스텝을 진행한다. RNN 은 미분가능한 함수들로 구성되어져 있기때문에 우리가 원하는 값을 조금 증가시켜서 원하는 결과를 유도해내게 만들 수 있다. 파라미터들이 업데이트 된 이후에 똑같은 입력값을 RNN 에 주게 되면 올바른 글자(첫번째 스텝에서 "e" 에 해당) 에 조금 더 높은 점수 (2.2 대신 2.3) 을 주는 것을 볼 수 있고, 틀린 글자는 조금 낮은 값을 주는 것을 볼 수 있다. 우리가 이 과정을 매우 많이 반복해서 네트워크가 수렴되면 주어진 트레이닝 데이터를 사용해서 항상 올바른 값을 예측하게 할 수 있다.

좀 더 기술적인 설명을 하자면, 우리는 Softmax 함수(일반적으로 cross-entropy 손실로 더 잘 알려진) 를 출력값에 일괄적으로 사용하게 된다. RNN 은 결과를 수렴시키기 위해서 Stochastic Gradient Desecent 를 사용하는데 나는 [RMSProp](http://arxiv.org/abs/1502.04390) 이나 Adam (개별 파라미터별로 학습률을 변화시키는 방법) 을 좀더 선호한다.

첫번째 "l" 글자가 입력되었을때는 원하는 값은 l" 이 되고, 두번째 "l" 이 입력되었을 때에는 "o" 가 된다. 이러한 이유로 RNN 은 입력값만 사용해서 처리할 수 없게 된다. 이문제를 해결하기 위해서는 자신의 recurrent connection 을 사용하여야만 한다. 

테스트를 할때, RNN 에 글자 하나를 입력하고 다음 글자를 얻은 다음에 바로 그것을 다시 입력을 해서 그 다음 글자를 얻게 된다. 이 과정을 반복해서 문장을 얻게 된다. 이제 다른 데이터셋으로 학습을 시켜보고 무슨 일이 일어나는지 보자.

좀 더 정확히 말하자면, 교육적인 목적으로 나는 [Python/numpy를 이용한 글자단위의 RNN 언어 학습 모델](https://gist.github.com/karpathy/d4dee566867f8291f086) 을 작성하였다. 이것은 100라인정도 밖에 안되고, 글보다 코드를 읽는게 편하다면 훨씬 더 유용할 것이다. 이제 샘플을 돌려볼차례인데, 이 코드는 Lua/Torch 기반의 코드보다 훨씬 효율적으로 동작한다.

#Fun with RNNs
다섯가지 샘플을 내가 깃헙에 올린 [코드](https://github.com/karpathy/char-rnn) 를 통해서 학습시켰다. 입력은 문장을 담고 있는 파일 하나이고, RNN 으로 다음 글자를 예측하도록 훈련시켰다.

##Paul Graham generator
모듈이 잘 동작하는지 보기 위해서 작은 영어로 된 데이터셋을 사용해보자. 내가 가장 좋아하는 것은 [폴 그라함 에세이](http://www.paulgraham.com/articles.html) 이다. 이 에세이는 매우 뛰어난 좋은 교훈들을 담고 있지만, 불행히도 폴 그라함은 글을 매우 천천히 쓴다. 우리가 대신에 이런 교훈적은 글들을 필요할때 만들어준다면 굉장한 일이지 않을까? RNN 이 필요한 시점이다.

모든 폴 그라함 에세이는 대략 1M 텍스트 파일로 만들 수 있다. 여기에는 백만개정도의 글자가 들어가게 된다(이것은 매우 작은 사이즈의 데이터이다). 이론 : 512개의 히든노드로 된 두개의 LSTM 레이어 (대략 3백5십만개정도 되는 인자값) 를 훈련시켜보자. -drop out of 0.5 after each layer . 무슨 뜻인지 해석이 안됨 - .  예제들을 100개씩 묶어서 훈련을 시키는데 100개의 글자마다 백프로파게이션을 초기화한다. 이런 설정으로 하나의 TITAN Z GPU 에서 100개묶은 하나당 0.46초 걸린다(이정도라면 50글자의 BPTT 코스트는 는 무시해도 좋을만큼 작아진다)

> The surprised in investors weren’t going to raise money. I’m not the company with the time there are all interesting quickly, don’t have to get off the same programmers. There’s a super-angel round fundraising, why do you can do. If you have a different physical investment are become in people who reduced in a startup with the way to argument the acquirer could see them just that you’re also the founders will part of users’ affords that and an alternation to the idea. [2] Don’t work at first member to see the way kids will seem in advance of a bad successful startup. And if you have to act the big company too.

분명한것은 위의 문장을 폴 그라함의 것으로 곧바로 바꿀 수 는 없다. 하지만 RNN 은 영어라는 언어를 모든 입력값으로부터 배우게 된다(공백, 쉼표를 어디에 찍었는지까지 포함해서 말이다). 나는 특정한 기호까지도 배우게 하고 싶다 (위에 문장에서 [2] 와 같은 것들). 종종 이러한 작업은 > company is a meeting to think to investors< 와 같은 놀라운 결과를 만들어낸다. [여기](http://cs.stanford.edu/people/karpathy/char-rnn/pg.txt) 에 50k 정도의 샘플을 올려놓았다.

*Temperature.* Softmax 함수의 템퍼레이쳐를 조정해보는 방법도 있다. (템퍼레이쳐는 통계학적인 의미로 기대값에 대한 비율로 이 값이 높으면 확률과 무관하게 기대값이 같아지고 이 값이 작으면 기대값의 차이가 심해진다.) 템퍼레이쳐를 1에서 0.5로 낮추게 되면 RNN 은 좀더 좋은 학습결과를 만들지만 샘플에 국한되어 버릴 수가 있다(오버피팅 이야기). 반대로 높은 템퍼레이쳐는 좀더 다양성 있는 결과를 만들지만 그만큼 에러률도 높아진다(스펠링 실수 같은 것들). 조금 다른 이야기지만, 템퍼레이쳐를 0에 근사하게 세팅할수록 좀더 폴그라함 본인에 가까워지게 된다.

>is that they were all the same thing that was a startup is that they were all the same thing that was a startup is that they were all the same thing that was a startup is that they were all the same

이렇게 스타트업에 대해서 무한 반복을 하게 되는 것처럼 말이다. (역자주 - 나름 유머인듯)

##Shakespeare

지금까지 올바른 스펠링으로 단어를 생성할 수 있다는 것을 알았다. 하지만 좀 더 체계화되어 있고 스타일이 분명한 데이터를 사용하면 어떻게 될까? 이것을 확인하기 위해서 세익스피어 작품을 다운로드받아서 하나의 파일(4.4MB)로 합쳐보았다. 이제 512개의 히든노드를 가진 3레이어의 RNN 을 가진 신경망을 학습시킬수 있게 되었다. 이 신경망을 몇시간동안 학습한 결과는 아래와 같다:

    PANDARUS:
    Alas, I think he shall be come approached and the day
    When little srain would be attain'd into being never fed,
    And who is but a chain and subjects of his death,
    I should not sleep.

    Second Senator:
    They are away this miseries, produced upon my soul,
    Breaking and strongly should be buried, when I perish
    The earth and thoughts of many states.

    DUKE VINCENTIO:
    Well, your wit is in the care of side and that.

    Second Lord:
    They would be ruled after this chamber, and
    my fair nues begun out of the fact, to be conveyed,
    Whose noble souls I'll have the heart of the wars.

    Clown:
    Come, sir, I will make did behold your worship.

    VIOLA:
    I'll drink it.

기억해야 할 것이 RNN 은 특정 단어를 기억하는데, 특히 화자의 이름과 그들이 한 말을 연결지어서 한다라는 점이다. 경우에 따라 아래와 같이 독백을 하는 경우도 있다.

    VIOLA:
    Why, Salisbury must find his flesh and thought
    That which I am not aps, not a man and in fire,
    To show the reining of the raven and the wars
    To grace my hand reproach within, and not a fair are hand,
    That Caesar and my goodly father's world;
    When I was heaven of presence and our fleets,
    We spare with hours, but cut thy council I am great,
    Murdered and by thy master's ready there
    My power to give thee but so much as hell:
    Some service in the noble bondman here,
    Would show him to her wine.

    KING LEAR:
    O, if you were a feeble sight, the courtesy of your law,
    Your sight and several breath, will wear the gods
    With his heads, and my hands are wonder'd at the deeds,
    So drop upon your lordship's head, and your opinion
    Shall be against your honour.

나는 이 샘플을 실제 세익스피어와 거의 구분하지 못한다. 세익스피어를 좋아한다면 이 [100,000글자 샘플](http://cs.stanford.edu/people/karpathy/char-rnn/shakespear.txt) 역시 좋아할 것이다.  물론 위의 코드에서 다른 템퍼레이쳐 값을 이용해서 무한히 많은 샘플을 만들어 낼 수 도 있다.

##Wikipedia

LSTM 이 단어와 문장구조를 배울 수 있다는 것을 보았다. 이제 좀더 어려운 마크다운 구조를 학습해 보도록 하자. 실제로 [Hutter Prize](http://prize.hutter1.net/) 의 위키피디아 100MB 데이터를 사용해서 LSTM 을 학습시킬 것이다. [Graves et al](http://arxiv.org/abs/1308.0850) 을 따라서, 나는 처음 96MB 를 트레이닝에 사용하고 나머지는 검증용으로 사용하여 밤새 학습을 시켜보았다. 이제 위키피디아에 대한 샘플을 얻게 되었는데 아래에 재미있는 몇가지를 발췌해놓았다. 첫번째로 마크다운이 출력에 포함된 경우이다:

    Naturalism and decision for the majority of Arab countries' capitalide was grounded
    by the Irish language by [[John Clair]], [[An Imperial Japanese Revolt]], associated 
    with Guangzham's sovereignty. His generals were the powerful ruler of the Portugal 
    in the [[Protestant Immineners]], which could be said to be directly in Cantonese 
    Communication, which followed a ceremony and set inspired prison, training. The 
    emperor travelled back to [[Antioch, Perth, October 25|21]] to note, the Kingdom 
    of Costa Rica, unsuccessful fashioned the [[Thrales]], [[Cynth's Dajoard]], known 
    in western [[Scotland]], near Italy to the conquest of India with the conflict. 
    Copyright was the succession of independence in the slop of Syrian influence that 
    was a famous German movement based on a more popular servicious, non-doctrinal 
    and sexual power post. Many governments recognize the military housing of the 
    [[Civil Liberalization and Infantry Resolution 265 National Party in Hungary]], 
    that is sympathetic to be to the [[Punjab Resolution]]
    (PJS)[http://www.humah.yahoo.com/guardian.
    cfm/7754800786d17551963s89.htm Official economics Adjoint for the Nazism, Montgomery 
    was swear to advance to the resources for those Socialism's rule, 
    was starting to signing a major tripad of aid exile.]]

궁금해 할 것 같아서 이야기하면, 위의 야후 링크는 실제로 없는 것으로, 모델안에서 가상으로 작성된 것이다. 그리고 RNN 이 괄호를 제대로 닫았다라는 점에 주목해야 한다. 그밖에 많은 마크다운 구조를 학습하였는데, 예를 들어 제목이나 리스트 같은 것도 생성해냈다.

    { { cite journal | id=Cerling Nonforest Department|format=Newlymeslated|none } }
    ''www.e-complete''.

    '''See also''': [[List of ethical consent processing]]

    == See also ==
    *[[Iender dome of the ED]]
    *[[Anti-autism]]

    ===[[Religion|Religion]]===
    *[[French Writings]]
    *[[Maria]]
    *[[Revelation]]
    *[[Mount Agamul]]

    == External links==
    * [http://www.biblegateway.nih.gov/entrepre/ Website of the World Festival. The labour of India-county defeats at the Ripper of California Road.]

    ==External links==
    * [http://www.romanology.com/ Constitution of the Netherlands and Hispanic Competition for Bilabial and Commonwealth Industry (Republican Constitution of the Extent of the Netherlands)]

어떤 때는 이상하지만 문법적으로는 옳은 XML 을 만들어 내기도 한다.
    <page>
      <title>Antichrist</title>
      <id>865</id>
      <revision>
        <id>15900676</id>
        <timestamp>2002-08-03T18:14:12Z</timestamp>
        <contributor>
          <username>Paris</username>
          <id>23</id>
        </contributor>
        <minor />
        <comment>Automated conversion</comment>
        <text xml:space="preserve">#REDIRECT [[Christianity]]</text>
      </revision>
    </page>

모델은 완벽하게 타임스탬프, 아이디와 같은 것들을 생성해내었다. 그 형식이 실제와 매우 흡사하고 중첩순서가 올바르게 되었다는 것을 살펴볼 필요가 있다. 여기에 [위키피디아 샘플](http://cs.stanford.edu/people/karpathy/char-rnn/wiki.txt) 이 있으니 관심있으면 살펴보자.

##Algebraic Geometry (Latex)

위의 결과를 통해 이 몬델이 꽤 정확하게 구조를 학습할 수 있다는 것을 알았다. 이것에 감명받은 내 연구실 동료([Justin Johnson](http://cs.stanford.edu/people/jcjohns/)) 와 나는 좀더 구조적인 분야를 시험해보고자 [이 책](http://stacks.math.columbia.edu/_) 에 수학적 부분들을 사용하기로 했다. 우리는 원본 Latex 소스파일 (16MB) 을 다운로드 받아서 다중레이어 LSTM 에 학습시켰다. 놀랍게도 결과 샘플은 라텍스에서 거의다 컴파일이 되었다. 물론 수작업으로 손봐야 했던 것들이 일부 있었긴 했다.

![](http://karpathy.github.io/assets/rnn/latex4.jpeg)
페이크 수학공식. 자세히 보려면 [여기에](http://cs.stanford.edu/people/jcjohns/fake-math/4.pdf)

다른 샘플도 있다.
![](http://karpathy.github.io/assets/rnn/latex3.jpeg)
좀더 그럴싸한 수학공식. 다이어그램 훌륭하다(오른쪽)

위에서 보았겠지만, 가끔씩 Latex 다이어그램을 만들어내지만, 이게 무엇을 의미하는지는 분명하지 않다. 또한 증명을 넘어가는 경우가 있는 것이 너무 좋다(왼쪽 위에 "증명 생략"). 물론 latex 는 꽤 어려운 문법을 사용하기 때문에 나조차도 제대로 사용하지 못한다는 점을 알아둬야 한다. 실제 결과샘플에는 몇가지 문제가 있었는데 아래에 발췌해놓았다.

    \begin{proof}
    We may assume that $\mathcal{I}$ is an abelian sheaf on $\mathcal{C}$.
    \item Given a morphism $\Delta : \mathcal{F} \to \mathcal{I}$
    is an injective and let $\mathfrak q$ be an abelian sheaf on $X$.
    Let $\mathcal{F}$ be a fibered complex. Let $\mathcal{F}$ be a category.
    \begin{enumerate}
    \item \hyperref[setain-construction-phantom]{Lemma}
    \label{lemma-characterize-quasi-finite}
    Let $\mathcal{F}$ be an abelian quasi-coherent sheaf on $\mathcal{C}$.
    Let $\mathcal{F}$ be a coherent $\mathcal{O}_X$-module. Then
    $\mathcal{F}$ is an abelian catenary over $\mathcal{C}$.
    \item The following are equivalent
    \begin{enumerate}
    \item $\mathcal{F}$ is an $\mathcal{O}_X$-module.
    \end{lemma}

이 샘플에는 몇가지 잘못된 점 이 있다. 위의 샘플에서는 `\begin{proof}` 로 시작하지만 `\end{lemma}` 로 끝난다. 이것은 우리가 수작업으로 해결해주어야 했던 것들중 하나이다. 이건 아마도 너무 긴 문장을 사용하기 때문에 앞에서 증명을 하려고 했었는지 명제를 설명하려고 했던 것인지 잊혀졌다고 생각된다. 비슷하게 `\begin{enumerate}` 을 열어놓고 닫는 것을 잊어버렸다. 우리는 이러한 문제들이 좀더 큰 규모의 모델에서는 적게 발생하는 것을 알아내었지만, 그렇다고 완전히 사라지는 것은 아니었다.

##Linux Source Code

나는 이러한 구조화된 데이터중에 극한을 사용하고 싶어졌다. 그래서 코드를 사용하기로 결정했다. 구체적으로 [깃헙에 있는 리눅스 배포판](https://github.com/torvalds/linux) 의 소스코드를 사용하였는데, 이것을 전부 하나의 파일로 합치었다 (474MB C 코드 - 커널만 하려고 했는데 이건 겨우 16MB 밖에 안되었다). 그리고 나서 내 머신의 성능한계까지 사용한 3 레이어 LSTM 에 몇일동안 학습을 시켰다. 이것은 대충 천만개의 파라미터가 사용되었다. 결과는 정말 재미있다:

    /*
     * Increment the size file of the new incorrect UI_FILTER group information
     * of the size generatively.
     */
    static int indicate_policy(void)
    {
      int error;
      if (fd == MARN_EPT) {
        /*
         * The kernel blank will coeld it to userspace.
         */
        if (ss->segment < mem_total)
          unblock_graph_and_set_blocked();
        else
          ret = 1;
        goto bail;
      }
      segaddr = in_SB(in.addr);
      selector = seg / 16;
      setup_works = true;
      for (i = 0; i < blocks; i++) {
        seq = buf[i++];
        bpf = bd->bd.next + i * search;
        if (fd) {
          current = blocked;
        }
      }
      rw->name = "Getjbbregs";
      bprm_self_clearl(&iv->version);
      regs->new = blocks[(BPF_STATS << info->historidac)] | PFMR_CLOBATHINC_SECONDS << 12;
      return segtable;
    }

이 코드는 꽤 잘 만들어진 코드이다. 물론 컴파일 될 것이라고는 생각되지 않지만 이 코드를 계속 보면 어떤 거대한 프로그램의 일부처럼 보이게 된다. RNN 이 이 코드 여기저기에 랜덤하게 주석을 다는 것은 놀라운 결과이다. 또한 문법적인 오류가 거의 없는 것도 훌륭하다. 예제에서 문자열이나 포인터를 제대로 사용하고 있다. 괄호를 열고 닫는 것도 정확하고 인덴트를 넣는 것도 제대로 구현하고 있다. 가장 흔한 에러는 변정의되지 않은 변수를 사용하거나 (`rw`), 변수를 선언하고 사용하지 않거나 (`int error`), 혹은 이상한 값을 리턴하는 경우이다. 몇가지 예제를 더 살펴보자. 여기에 배열에 관한 사용방법을 RNN 이 학습한 것이 있다:

    /*
     * If this error is set, we will need anything right after that BSD.
     */
    static void action_new_function(struct s_stat_info *wb)
    {
      unsigned long flags;
      int lel_idx_bit = e->edd, *sys & ~((unsigned long) *FIRST_COMPAT);
      buf[0] = 0xFFFFFFFF & (bit << 4);
      min(inc, slist->bytes);
      printk(KERN_WARNING "Memory allocated %02x/%02x, "
        "original MLL instead\n"),
        min(min(multi_run - s->len, max) * num_data_in),
        frame_pos, sz + first_seg);
      div_u64_w(val, inb_p);
      spin_unlock(&disk->queue_lock);
      mutex_unlock(&s->sock->mutex);
      mutex_unlock(&func->mutex);
      return disassemble(info->pending_bh);
    }
    
    static void num_serial_settings(struct tty_struct *tty)
    {
      if (tty == tty)
        disable_single_st_p(dev);
      pci_disable_spool(port);
      return 0;
    }
    
    static void do_command(struct seq_file *m, void *v)
    {
      int column = 32 << (cmd[2] & 0x80);
      if (state)
        cmd = (int)(int_state ^ (in_8(&ch->ch_flags) & Cmd) ? 2 : 1);
      else
        seq = 1;
      for (i = 0; i < 16; i++) {
        if (k & (1 << 1))
          pipe = (in_use & UMXTHREAD_UNCCA) +
            ((count & 0x00000000fffffff8) & 0x000000f) << 8;
        if (count == 0)
          sub(pid, ppc_md.kexec_handle, 0x20000000);
        pipe_set_bytes(i, 0);
      }
      /* Free our user pages pointer to place camera if all dash */
      subsystem_info = &of_changes[PAGE_SIZE];
      rek_controls(offset, idx, &soffset);
      /* Now we want to deliberately put it to device */
      control_check_polarity(&context, val, 0);
      for (i = 0; i < COUNTER; i++)
        seq_puts(s, "policy ");
    }

두번째 함수에서 `tty == tty` 를 비교하려고 했던 것을 보면, 항상 true 가 된다. 하지만 `tty` 는 사용되는 스코프안에서 제대로 존재한다! 마지막 함수에서 코드가 아무것도 리턴하지 않는 상황에서 함수가 `void`  이기 때문에 이것은 옳은 코드가 된다. 그러나 처음 두 함수는 void 로 선언해놓고 값을 리턴하고 있다. 이것도 역시 long-term ineraction 에 의해 나타나는 일반적인 문제이다.

때로는 신경망은 파일 전체를 새로 만들기도 하는데, 이것이 또 재미있는 부분이다: 우선 첫번째로 GNU 라이센스를 한자한자 인용하고 include 를 조금 한 다음에 코드를 작성하기 시작한다.

    /*
     *  Copyright (c) 2006-2010, Intel Mobile Communications.  All rights reserved.
     *
     *   This program is free software; you can redistribute it and/or modify it
     * under the terms of the GNU General Public License version 2 as published by
     * the Free Software Foundation.
     *
     *        This program is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     *   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     *
     *  GNU General Public License for more details.
     *
     *   You should have received a copy of the GNU General Public License
     *    along with this program; if not, write to the Free Software Foundation,
     *  Inc., 675 Mass Ave, Cambridge, MA 02139, USA.
     */

    #include <linux/kexec.h>
    #include <linux/errno.h>
    #include <linux/io.h>
    #include <linux/platform_device.h>
    #include <linux/multi.h>
    #include <linux/ckevent.h>

    #include <asm/io.h>
    #include <asm/prom.h>
    #include <asm/e820.h>
    #include <asm/system_info.h>
    #include <asm/setew.h>
    #include <asm/pgproto.h>

    #define REG_PG    vesa_slot_addr_pack
    #define PFM_NOCOMP  AFSR(0, load)
    #define STACK_DDR(type)     (func)

    #define SWAP_ALLOCATE(nr)     (e)
    #define emulate_sigs()  arch_get_unaligned_child()
    #define access_rw(TST)  asm volatile("movd %%esp, %0, %3" : : "r" (0));   \
      if (__type & DO_READ)
    
    static void stat_PC_SEC __read_mostly offsetof(struct seq_argsqueue, \
              pC>[1]);

    static void
    os_prefix(unsigned long sys)
    {
    #ifdef CONFIG_PREEMPT
      PUT_PARAM_RAID(2, sel) = get_state_state();
      set_pid_sum((unsigned long)state, current_state_str(),
               (unsigned long)-1->lr_full; low;
    }

아직도 재미있는 것이 많이 남았는데, 계속하다간 내가 이 포스트의 나머지를 이걸로 다 채울지도 모른다. 그래서 이쯤에서 줄이고 신경망이 만들어낸  [1MB 정도의 리눅스 코드](http://cs.stanford.edu/people/karpathy/char-rnn/linux.txt) 를 남기도록 하겠다

##Generating Baby Names
한가지 더 재미있는것으로 RNN 에 8000명의 아기들의 이름이 담긴 텍스트를 학습시켜보았다(이름은 [여기](http://www.cs.cmu.edu/afs/cs/project/ai-repository/ai/areas/nlp/corpora/names/) 서 가져왔다). RNN 에 학습시킨 결과 새로운 아기 이름을 만들어 낼 수 있었다. 여기에 몇가지 샘플을 놓고 학습용 원본데이터에 없는 것들을 뽑아보았다(90%는 기존에 없던 이름이다)

_Rudi Levette Berice Lussa Hany Mareanne Chrestina Carissy Marylen Hammine Janye Marlise Jacacrie Hendred Romand Charienna Nenotto Ette Dorane Wallen Marly Darine Salina Elvyn Ersia Maralena Minoria Ellia Charmin Antley Nerille Chelon Walmor Evena Jeryly Stachon Charisa Allisa Anatha Cathanie Geetra Alexie Jerin Cassen Herbett Cossie Velen Daurenge Robester Shermond Terisa Licia Roselen Ferine Jayn Lusine Charyanne Sales Sanny Resa Wallon Martine Merus Jelen Candica Wallin Tel Rachene Tarine Ozila Ketia Shanne Arnande Karella Roselina Alessia Chasty Deland Berther Geamar Jackein Mellisand Sagdy Nenc Lessie Rasemy Guen Gavi Milea Anneda Margoris Janin Rodelin Zeanna Elyne Janah Ferzina Susta Pey Castina_



#Understanding what’s going on
학습된 결과가 매우 놀랍다는 것을 알수 있었지만, 그래서 정확히 어떻게 이런 결과가 나온것인지는 모른다. 그 비밀을 간단히 알려주기 위해서 빠르게 두가지 테스트를 해보자.

##The evolution of samples while training

우선 학습시키는 동안에 샘플 텍스트가 어떻게 발전하는지 보면 재미있다. 예제로 나는 LSTM 에 톨스토이의 전쟁과 평화를 학습시키면서 100회반복마다 결과를 만들도록 시켜보았다. 100회때에 만들어진 결과는 뒤죽박죽이었다.

    tyntd-iafhatawiaoihrdemot  lytdws  e ,tfti, astai f ogoh eoase rrranbyne 'nhthnee e 
    plia tklrgd t o idoe ns,smtt   h ne etie h,hregtrs nigtike,aoaenns lng

그래도 단어비슷한것이 빈칸으로 구분되어져 있는 것을 알수있다.예외적으로 빈칸두개가 쓰이는 경우도 있고, 왜 콤마가 빈칸다음에 이어서 나오는지도 미스테리다. 300회 반복학습한 결과 우리는 따옴표를 볼수 있었다.

    "Tmont thithey" fomesscerliund
    Keushey. Thom here
    sheulke, anmerenith ol sivh I lalterthend Bleipile shuwy fil on aseterlome
    coaniogennc Phe lism thond hon at. MeiDimorotion in ther thize."

단어들은 역시 빈칸으로 구분되어지고 문장의 끝에 따옴표를 붙이기 시작하였다. 다음은 500회결과이다.

    we counter. He stutn co des. His stanted out one ofler that concossions and was 
    to gearang reay Jotrets and with fre colt otf paitt thin wall. Which das stimn 

신경망은 간단하면서 자주 쓰이는, "we", "He"m "His" 같은 것들을 사용할 수 있게 되었다. 700회 반복한 결과 좀더 영어스러운 문장이 나오기 시작하였다.

    Aftair fall unsuch that the hall for Prince Velzonski's that me of
    her hearly, and behs to so arwage fiving were to it beloge, pavu say falling misfort 
    how, and Gogition is so overelical and ofter.

1200회반복한 결과 따옴표와 물음표 느낌표를 볼수 있었고, 긴 단어들도 꽤 잘 사용하게 되었다.

    "Kite vouch!" he repeated by her
    door. "But I would be done and quarts, feeling, then, son is people...."

2000회 반복한 결과 드디어 올바른 스펠링, 따옴표 사용법, 이름등을 얻을 수 있었다.

    "Why do what that day," replied Natasha, and wishing to himself the fact the
    princess, Princess Mary was easier, fed in had oftened him.
    Pierre aking his soul came to the packs and drove up his father-in-law women.

이로써 알 수 있는 것은 신경망은 처음에는 단어스러운 무엇인가를 사용한다음에 빠르게 단어를 익혀나갔다. 처음에는 짧은 단어들을 사용하고 종종 긴단어를 사용한다. 여러 단어를 이어서 어떤 주제를 표현하는 것은 한참뒤에 나타나기 시작했다.

##Visualizing the predictions and the “neuron” firings in the RNN

단어예측확률을 이미지화한 것도 흥미롭다. 아래의 이미지에서 우리는 위키 RNN 모델에 정상적인 데이터 (파랑/녹색으로 표시되는) 를 학습시키고 상위 5개의 다음 예측 단어들(붉은색) 을 표시해놓았다. 예측수치는 색(검붉은색 = 매우선호, 흰색 = 선호되지 않음) 으로 표현되어있다. 

입력 문자들(파랑/녹색) 은 RNN 히든레이어에 있는 뉴론에 의해서 반응하는 정도의 차이를 표현한 것이다. 녹색 = 매우 높은 반응, 파랑 = 그렇게 높지 않은 반응 (LSTM 에 대해서 잘 알고 있다면, 이 것들이 히든 벡터에서의 [-1,1] 사이의 값으로, LSTM 에서 아크탄젠트 필터를 통과한 cell state 가 된다). 직관적으로 이해해보자면 , 데이터를 입력하게 되면 RNN의 "뇌" 에 있는 일부 뉴런이 반응하는 것을 보여주는 셈이다. 아래의 네가지 흥미로운 결과를 살펴보자.

![](http://karpathy.github.io/assets/rnn/under1.jpeg)
URL 에 반응하는 뉴런은 하이라이트되어있다. LSTM 은 글자가 URL에 포함되어 있는지 기억하는 것처럼 보인다. 

![](http://karpathy.github.io/assets/rnn/under2.jpeg)
[[]] 마크다운 태그를 보게되면 활성되는 뉴런은 하이라이트 되어있다. 재미있는 것은 뉴런은 "[" 글자를 보게 된다고 바로 반응하지 않고 두번째 "[" 가 오게 되어야 활성화된다는 것이다. 이것은 신경망이 "[" 하나 일때와 두개와 올때를 다르게 인식한다는 것을 보여준다.

![](http://karpathy.github.io/assets/rnn/under3.jpeg)
뉴런이 [[]] 이 반복되는 것을 따라서 안에 내용이 변하는 것을 알수 있다. 다르게 말하면 [[]] 안에 내용을 시간축으로 구분한다는 이야기가 된다. RNN 은 이정보를 [[]] 이 얼마나 빨리, 늦게 등장했냐에 따라서 다르게 인식하는 것일지도 모른다.

![](http://karpathy.github.io/assets/rnn/under4.jpeg)
또다른 국지적 현상이 있다: "www" 에서 첫번째 "w" 가 등장하고 나서 그 다음이 미묘하게 낮은 반응을 보이고 있다. RNN 안의 뉴런들이 "www" 에서 글자들이 어떻게 배치되어 있나 보고, 이것인 URL 의 시작인지 알 수 있게 되는 것이다.

물론, RNN 히든스테이트가 크고, 차원을 넓히고 표현구간을 키우면 조금 더 자연스럽게 보일 것이다. 이 이미지들은 직접 만든 HTML/CSS 자바스크립트로 생성하였고, 자세한 것은 [여기](http://cs.stanford.edu/people/karpathy/viscode.zip) 서 확인할 수 있고 비슷한 작업을 할 수 있게 해놓았다.

(아래 사진 설명. 해석이 잘 안되어서 준비중)
![](http://karpathy.github.io/assets/rnn/pane1.png)

![](http://karpathy.github.io/assets/rnn/pane2.png)

이러한 작업의 멋진 점은 하드코딩을 하지 않는 다는 것이다. 예를 들어 어떤 문장에서 다음 단어를 예측하려고 할때에 현재 상태가 따옴표 안인지 밖인지를 확인할 필요가 있는데, 이때 별도의 코드를 필요로 하지 않는다. 우리는 LSTM 을 여러가지 데이터로 학습을 시켜보았고, 이 것만으로 따옴표의 상태를 추적할 수 있었다. 다르게 말하면 특정 뉴런을 학습시켜가면 점점 따옴표체크 뉴런이 되어 간다는 것이고 , 이것이 최종적으로는 더 좋은 결과를 만들어 낸다. 이것은 딥러닝의 진정한 힘이 어디서 오는지 잘 설명해주고 있다.

#Source Code

당신이 단어 레벨에서 언어를 학습하는 것에 관심이 있을 거라고 생각한다. 실제로 내가 깃헙에 올린 [char-rnn code](https://github.com/karpathy/char-rnn)  를 통해서 테스트를 해볼 수 있다. 이것은 하나의 큰 파일을 사용해서 글자단위로 학습을 하게 된다. 또한 GPU 가 있으면 CPU 보다 10배정도 더 빠르게 할 수 있다. 재미있는 결과가 나오면 공유해주고 혹시나 Torch/Lua 를 사용하는게 힘들면 좀더 간단한 버젼인 [100-lin gist](https://gist.github.com/karpathy/d4dee566867f8291f086) 을 살펴보도록 하자.

_간단한 설명._ 이 코드는 내가 가장 많이 쓰는 딥러닝 프레임워크인 [Torch 7](http://torch.ch/) 으로 작성되어졌다. 나는 몇달전부터 배우기 시작했는데, 쉽지는 않았다 (Torch 프레임워크 코드를 보면서 실제로 어떻게 동작하는지 확인하는데 시간이 제일 많이 걸렸다). 하지만 일단 익숙해지면 쓰기 쉽고 또한 빠르다. Caffe 나 Theano 도 사용해봤는데 다른것보다 구현이나 설계의도는 Torch 가 제일 나은것같다. 내가 생각하는 좋은 프레임워크 기준은 다음과 같다.

1. CPU/GPU 구분없이 텐서(벡터전달)라이브러를 사용할 수 있어야 한다.
2. 스크립터 언어 (Python 이 제일 좋다) 를 사용할 수 있어야 하고 특히 텐서연산이 가능하여야 한다.
3. 학습된 결과를 쉽게 공유할수 있어야 한다(Caffe 를 제외하고는 잘 되어 있지 않다)
4. 컴파일없이 사용할 수 있어야 한다. 현재 딥러닝 트렌드는 좀더 크고 복잡한 네트워크쪽으로 가는 추세이다. 오랫동안 컴파일을 하거나 혹은 개발시간은 치명적일수 있다. 두번쨰는 컴파일을 하는 것 자체가 코드를 바로 바로 고치거나 로그를 다는 것을 방해한다. 처음에 한번 네트워크를 구축하기 위해서 컴파일해야한다정도는 봐줄 수 있다.

#Further Reading

앞으로 딥러닝이 어디로 갈것인지에 대한 이야기 
NLP/Speech
Computer Vision
Inductive Resoning, Memories and Attention
등에 대한 이야기인데 주제와 거리가 멀어서 원본을 직접 보도록

#Conclusion

RNN 에 대해서 배웠고, 어떻게 동작하고 -글자단위로 학습시킨것으로 여러가지 재미있는 결과를 만들어내는 것 - 어디로 갈것인지 살펴보았다. RNN 으로 많은 것이 발전할 수 있다는 것을 알고 있고 인고지능의 핵심이 될것 이라는 것도 알고 있다.

마지막으로 내가 이 포스트의 원본파일을 RNN 으로 학습시켜보았다. 불행히도 46k 글자로는 충분히 RNN 을 훈련시킬수 없었지만 그래도 결과는 있었다. 

    I've the RNN with and works, but the computed with program of the 
    RNN with and the computed of the RNN with with and the code

당연히 이 글은 RNN 이 무엇이고 어떻게 동작하는지에 대한 것이니까, 나름 잘 요약된 것 같지 않나?

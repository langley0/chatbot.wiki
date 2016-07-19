언어학습용으로 인기있는 토크나이징 방법
아래는 원문 번역

***


* 대부분의 문장부호 (쉼표, 느낌표등) 는 인접한 단어와 구분되어진다.
* 큰 따옴표 (") 는 두개의 작은 따옴표로 변환한다 (`` 와 '')
* 동사 축약과 소유격은 형태소단위로 분리한다
예제
 * children's  -->  children 's
 * parents' -->  parents '
 * won't --> wo n't
 * gonna --> gon na
 * I'm --> I ',
이 토큰 방법은 화소를 분석하는데 도움이 되는데, 예를 들어 "I" 는 주격 명사가 되고 "m" 은 메인 동사 절이 되게 된다.
* 하이픈, 빗금, 말줄임표 같은 것에는 너무 민감할지 모르나 가끔 태깅용 표시같은 것으로 쓰이는 경우도 있다. 
* 파싱된 문장은 괄호들은 세개의 문자의 조합으로 바뀐다. 이것은 괄호를 파싱하는데 혼란스럽지 않게 하기 위함이다. 몇가지 POS 태깅으로는 Adwait Ratnaparkhi's [MXPOST](http://www.cis.upenn.edu/~adwait/statnlp.html) 등이 있다.
다시 말하면, POS 파일에서 () [] {} 의 토큰들은
파싱된 파일에서는  -LRB- -RRB- -RSB- -RSB- -LCB- -RCB-  이 된다. 
(각각의 단어들이  (Left|Right) (Round|Square|Curly) Bracket 을 의미한다)


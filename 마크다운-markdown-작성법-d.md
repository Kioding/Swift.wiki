# 1. 마크다운 문법
## 1-1. 헤더 Headers

- '#'의 개수로 표현(최대6)
```
# Heading Test h1
## Heading Test h2
### Heading Test h3
#### Heading Test h4
##### Heading Test h5
###### Heading Test h6
```
- 헤더 Headers 예시
# Heading Test h1
## Heading Test h2
### Heading Test h3
#### Heading Test h4
##### Heading Test h5
###### Heading Test h6


___
## 1-2. Text 속성
- bold체 (굵기)
```
원하는 글씨에 **로 감싸면 된다.
ex) **bold**
```
**bold**  bold

- italic체 (기울기)
```
원하는 글씨에 *로 감싸면 된다.
ex) *italic*
```
*italic*  italic

- strikethrough
```
원하는 글씨에 ~로 감싸면 된다.
ex) ~strikethrough~
```
~strikethrough~

- 인용 Quote
```
'>' 을 적으면 인용문을 쓸 수 있다.
ex) > 인용 Quote
```
> 인용 Quote
___



## 1-3. Line 추가
```
언더스코어(_) 세번 입력하면 라인이 추가된다.
ex) ___
```
___
위 라인이다!
___

## 1-4. 목록
- 목록 1
* '*' 로 만드는 방법
```
'*' 을 앞에 사용한다.
ex) * '*' 로 만드는 방법
```

- 목록 2
- '-' 로 만드는 방법
```
'-' 을 앞에 사용한다.
ex) - '-' 로 만드는 방법
```

- 목록 3
1. first
2. second
3. third
```
앞에 숫자를 붙여 숫자목록을 만들 수 있다.
ex) 1. first
```
___

## 1-5. 링크(Link), 이미지(Image)
- 링크
Click [here](https://www.naver.com/)
```
대괄호 안에 원하는 문구를 넣고 소괄호 안에 원하는 주소를 넣으면 된다.
ex) Click [here](https://www.naver.com/)
```

- 이미지
- ![image description](https://cdn.clien.net/web/api/file/F01/8634002/21fc8dc34127f2.jpg?w=780&h=30000&gif=true)
```
대괄호 안에 원하는 문구를 넣고 소괄호 안에 이미지 주소를 넣으면 된다.
ex) ![image description](https://cdn.clien.net/web/api/file/F01/8634002/21fc8dc34127f2.jpg?w=780&h=30000&gif=true)
```

___

## 1-6. Table
```
|Header|Description|
|--|--| or |:--:|:--:| or |--:|--:| or |:--|:--|
|cell1|cell2|
|cell1|cell2|
|cell1|cell2|
```
|Header|Description|
|:--:|:--:|
|cell1|cell2|
|cell1|cell2|
|cell1|cell2|
'|:--:|:--:|' (가운데 정렬)로 작성함
___

## 1-7. 코드블럭 및 하이라이트
- 강조
- `console.log`('your message')
```
원하는 텍스트를 ` 백틱으로 감싸주면 강조가 된다.
ex) `console.log`('your message')'
```

- 코드블럭
```
이것이 코드블럭이다
```
```
원하는 곳에 '```'으로 감싸주면 코드블럭이 완성된다.
ex)
```

- 코드블럭 언어설정
```ts
`console.log('your message')`
```
```
처음 '```' 뒤에 js, java, kotlin 등을 쓰면 하이라이트가 표시된다.
ex) ```ts
```

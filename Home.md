# Makrdown Wiki Syntax test of GitHub wiki vs Gitlab vs Bitbucket

각 서비스의 wiki-syntax 저장소의 위키에 동시에 올려서 마크다운 문법의 동작 유무를 테스트하기 위해 만든 문서.

* [[john-gruber-markdown]], [[john-gruber-markdown.md]], [john-gruber-markdown](john-gruber-markdown.md)
* [[github-flavored-markdown]]
* [[php-markdown-extra.md]]

## 블럭인용

>>>
이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
>>>

    >>>
    이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
    >>>

>
이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
>

    >
    이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
    >

Nested 인용은 표준과 동일하다.

>첫번째 인용줄
>>두번째 인용줄
>>>세번째 인용줄

    >첫번째 인용줄
    >>두번째 인용줄
    >>>세번째 인용줄
